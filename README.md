# dsh-pin-top

> Forked from [MingGH/dsh-pin-top](https://github.com/MingGH/dsh-pin-top).
> 本 fork 跟进当前 DSH 版本的兼容性（上游 `engines.dsh` 仍限制在 0.2.x，装不上 DSH 0.3），
> 并补充安装说明。原始代码与设计归原作者所有，见 [LICENSE](LICENSE)。

[English](README.en.md) | 中文

DSH（DeepSeek Harness）插件：把官方置顶的会话汇总成侧边栏独立分区，再加 macOS 式颜色标签与工作区导航按钮。

![侧边栏置顶区](docs/screenshots/pinned-section.png)

1. **置顶会话汇总**：读取官方 `pinnedSessionIds`，把置顶会话收进侧边栏顶部独立分区，每会话一行，点一下直接打开。置顶与取消置顶仍走官方的右键菜单项和悬停图钉，本插件不另存一份置顶状态。
2. **颜色标签**：右键任意会话选色，自动置顶（调用官方 `pinSession`），行底色与圆点跟着变色。
3. **标题栏三按钮**：定位当前会话、全部收起、全部展开。

三块互不依赖：服务缺失时只降级对应功能，不会让宿主启动失败。

## 颜色标签

右键任意会话行 →「标签颜色 ▸」：

![标签颜色菜单](docs/screenshots/color-menu.png)

选色后行首变圆点、行底色同色淡染：

![选色后的置顶行](docs/screenshots/color-picked.png)

- 七种 macOS 系统色，深色主题自动换 dark 变体；当前颜色前带 ✓。
- 选色即置顶；「无颜色」只清色不动置顶；行尾「取消置顶」只取消置顶、不删颜色。
- 置顶行行首在空闲时显示颜色圆点，忙碌 / 待处理 / 未读完成时显示宿主同款状态指示；内置会话行时间左侧也有同色圆点。
- 颜色存 `~/.dsh/pin-top/labels.json`，由 Host 半边经 `GET/POST /pin-top/labels` 读写，走宿主连接鉴权。

## 定位、收起与展开

![工作区标题栏三按钮](docs/screenshots/header-buttons.png)

- **◎ 定位**：滚动到当前会话；被折叠挡住时只展开它自己的分组链，不选中、不打开。
- **⤓⤒ 全部收起** / **⤒⤓ 全部展开**：直接点击宿主自己的分组行，展开状态与宿主持久化完全一致。

![三个按钮的图标](docs/header-glyphs.png)

（左：定位；中：全部收起；右：全部展开。按代码坐标渲染，实际跟随主题前景色。）

## 安装

### 先选对 profile

DSH 的插件装在 **profile** 里，而**不同的启动方式读不同的 profile**。装错 profile 的表现是：命令没有报错，插件页却看不到这一项，插件也完全不生效。

| 你的启动方式 | profile | 说明 |
| --- | --- | --- |
| 双击「DeepSeek Harness.app」（桌面端） | `desktop` | 桌面 App 读 `~/.dsh/profiles/desktop` |
| `dsh --profile web`、或从浏览器访问 Web UI | `web` | 读 `~/.dsh/profiles/web` |

两种都用就装两次 —— 两个 profile 各装一遍。不要指望一次安装同时覆盖两者。

```sh
# Web 端（dsh --profile web / 浏览器访问）
dsh plugin --profile web add github:xiaohaoxing/dsh-pin-top#v2.6.0

# 桌面端（macOS；Windows 换成 $env:LOCALAPPDATA\...\resources\runtime\cli\bin\dsh.cmd）
"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" \
  plugin --profile desktop add github:xiaohaoxing/dsh-pin-top#v2.6.0
```

或在「插件」页 →「添加插件」粘贴 `github:xiaohaoxing/dsh-pin-top#v2.6.0`：

![添加插件](docs/screenshots/install-dialog.png)

### `add` 只装包，不会自动启用

`add` 只把包写进 profile 的 `dependencies` 并装进 `node_modules`，**不会**加进 `dsh.profile.bundles`。插件页按 `bundles` 渲染，所以没加进去时**插件页连这一行都不会出现**，也就没有开关可点。

装完必须做**两件事**：

1. **启用**：重启 DSH，到「插件」页把 `dsh-pin-top` 开关打开。
   命令行等价做法（DSH 必须已退出）：

   ```sh
   node -e '
   const fs=require("fs");
   const f=process.env.HOME+"/.dsh/profiles/web/package.json";   // 桌面端改成 desktop
   const p=JSON.parse(fs.readFileSync(f,"utf8"));
   const b=p.dsh.profile.bundles;
   if(b.indexOf("dsh-pin-top")===-1) b.push("dsh-pin-top");
   fs.writeFileSync(f, JSON.stringify(p,null,2)+"\n");
   console.log("bundles:", b.join(", "));
   '
   ```

2. **重启 DSH**。配置在启动时读取，改完不重启不会生效；即使改对了，运行中的实例仍在用旧配置。

### 确认装好了

```sh
# 依赖、启用、落盘三处都在，才算真的装好
grep -c "dsh-pin-top" ~/.dsh/profiles/desktop/package.json   # 期望 2（dependencies + bundles）
ls ~/.dsh/profiles/desktop/node_modules/dsh-pin-top          # 目录存在
```

界面自检：侧边栏「工作区」那一行右侧出现 **◎ ⤓ ⤒** 三个图标（在标题栏那一行，不在页面最顶部）。若装了却看不到，先用路由确认插件是否加载：

```sh
curl -s http://127.0.0.1:<当前 GUI 端口>/pin-top/labels -w "\nHTTP %{http_code}\n"
```

`403 forbidden` = 已加载（正常，连接鉴权在拦）；`404` = 没加载，回到上面的启用与重启两步。

更新 = `remove` 旧版再 `add` 新版本号；卸载 = `remove dsh-pin-top`。
本地调试用 `add file:<仓库路径>`，或用 `plugin_manager` `install_bundle`（target = 仓库根目录）。

## 开发

```sh
node _test/smoke.mjs     # 256 项断言
node --check client.js
node --check index.js
```

```
package.json          # bundle 清单（dsh.bundle.patch + dsh.client）
cordis.patch.yml      # 插入一行 Host 行
index.js              # Host 半边：颜色存储 + /pin-top/labels 路由
client.js             # Client 半边：置顶区、颜色菜单、标题栏按钮、样式、zh/en 词典
locale/{zh,en}.json   # 展示元数据
icon.svg
docs/                 # README 截图
_test/smoke.mjs       # 离线冒烟测试
```

外观参数集中在 `client.js` 顶部的 `TUNING`（行高、间距、底色浓度、折叠上限、菜单位置等），改完存盘即热更新。

## 已知边界

- 每个会话一种颜色，存本地、不跨机同步。
- 置顶区最多 `maxVisible + 2` 行（默认 6），超出折叠为「还有 N 个置顶…」。
- 窄栏模式下小标题与控制行隐藏，置顶行只剩图标。
- 词典只有 zh / en。

## 反馈问题

- **上游代码本身的问题** → [上游仓库 issues](https://github.com/MingGH/dsh-pin-top/issues)。
- **本 fork 特有的问题**（如 DSH 0.3 兼容、安装说明）→ [本仓库 issues](https://github.com/xiaohaoxing/dsh-pin-top/issues)。

## 变更记录

| 版本 | 变化 |
| --- | --- |
| 1.0 | 侧边栏「置顶」分区，一次点击打开 |
| 1.1 | 行尾图钉与宿主置顶徽标同形，悬停出现斜线 |
| 2.0 | macOS 式颜色标签，选色即置顶 |
| 2.1 | 「无颜色」提到首位、整行可右键、Shift+F10 |
| 2.2 | 标题栏三按钮：定位 / 全部收起 / 全部展开 |
| 2.3 | 兼容 DSH 0.3：`engines.dsh` 放宽为 `^0.3.0-rc.2`（此前 `<0.3.0-0` 会拒装 0.3 全系列） |
| 2.4 | 文档：写明 desktop / web 两个 profile 的区别，以及 `add` 只装包不启用 |
| 2.5 | 文档：标注上游来源与维护关系，分清问题该提给上游还是本仓库 |
| 2.6 | 修复 DSH 0.3.0-rc.x 上颜色标签一律 403（改用 `admit` + `connection.authentication`，兼容旧 `requestRejection`） |

## License

MIT
