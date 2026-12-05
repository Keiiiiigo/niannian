# 念念 Niannian

记下亲友的生日、纪念日和喜好，到日子轻轻提醒一次的 Mac / Windows 桌面应用。

## 能做什么

- 给每个人记生日、纪念日，公历、农历都支持，还能顺手记下对方喜欢什么。
- 每个日子选一种提醒方式：系统通知，或导出到日历。
- 提醒时间自己定，可以提前几天、在几点提醒。
- 资料只存在本机，不联网、不需要账号；可以导出备份、恢复到另一台电脑。
- 关闭窗口后继续在菜单栏/托盘驻留，提醒照常运行。

## 安装

当前是 v0.1.3 试用版，有 Apple 芯片 Mac、Intel Mac 和 Windows 三个安装包，在 [Releases](https://github.com/Keiiiiigo/niannian/releases) 下载，安装步骤写在发布页里。Intel 版只在 Apple 芯片 Mac 上用 Rosetta 转译测过，Windows 版还没在 Windows 上运行过。

也可以从源码构建（需要 Node.js 22.12 及以上）：

```bash
git clone https://github.com/Keiiiiigo/niannian.git
cd niannian/app
npm ci
npm run build
npm start
```

打包命令：`npm run pack:mac` / `npm run pack:mac:intel` / `npm run pack:win`，安装包生成在 `app/release/`，不进仓库。

## 使用

1. 添加一位亲友，填上生日或纪念日，选公历还是农历。
2. 给这个日子选提醒方式和提醒时间。
3. 到日子时，系统会发通知，或在设置里把日子导出成日历文件，自己打开确认导入。

提醒说明：系统通知需要程序留在菜单栏/托盘运行，完全退出、关机或休眠时不承诺准时提醒；日历导出是一次性快照，之后改资料不会自动更新外部日程。

## 开发

```bash
cd app
npm run typecheck
npm test
npm run test:desktop
```

- `app/src/main/`：Electron 主进程；`app/src/shared/`：日期、日历等共享逻辑；`app/src/renderer/`：React 界面。
- 详细方案、进度和验证见 [docs/](docs/)。

## 许可证

[MIT](LICENSE)。
