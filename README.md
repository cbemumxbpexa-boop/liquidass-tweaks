# LiquidAss 二改优化

这是基于 [winaviation-tweaks/liquidass](https://github.com/winaviation-tweaks/liquidass) 的个人二改项目，原插件由 dylv 开发。此仓库不是上游官方仓库；保留上游源码、许可证与作者信息。

## 当前改动

- 锁屏及主屏下拉时钟：继续使用壁纸自适应颜色，并依据时钟颜色亮度加入细微反差描边，改善数字与复杂壁纸之间的辨识度。
- 除该时钟描边逻辑外，当前二改没有主动修改其他插件行为。

详细记录见 [`CHANGELOG-LOCAL.md`](CHANGELOG-LOCAL.md)。

## 构建

GitHub Actions 在 macOS runner 上构建 `rootless`、`rootful`、`roothide` 三种包：

- Actions：[`LiquidAss macOS build`](../../actions/workflows/liquidass-build.yml)
- 构建命令：`./release.sh modern <rootless|rootful|roothide> a3 c1`
- 构建产物以 Actions Artifacts 提供；安装时必须选择与自身越狱环境匹配的包。

## 上游与许可证

- 上游源码：<https://github.com/winaviation-tweaks/liquidass>
- 上游说明备份：[`UPSTREAM-README.md`](UPSTREAM-README.md)
- 许可证：[`LICENSE`](LICENSE)
- 上游 Backboardd 组件是预编译二进制；其源码不在本仓库内，见 [`NOTICES.md`](NOTICES.md)。
