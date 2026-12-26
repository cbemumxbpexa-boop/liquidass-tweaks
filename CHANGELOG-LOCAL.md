# 本地二改记录

## 0.1.2b clock-contrast（基于上游当前源码）

- 保持原有壁纸自适应时钟颜色。
- 对当前时钟颜色计算感知亮度；浅色时钟增加低透明度深色描边，深色时钟增加低透明度浅色描边。
- 改动位置：`Hooks/Clock/Layout.inc`。
- 未更改设置页、其他 Hook 或默认开关。
- 编译状态：GitHub macOS Actions 的 rootless、rootful、roothide 三个构建均成功。
- 设备验证状态：尚未安装验证，需根据用户越狱类型选包并观察实际观感。
