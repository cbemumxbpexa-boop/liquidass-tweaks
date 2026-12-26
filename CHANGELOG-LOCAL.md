# 本地二改记录

## 0.1.2b1 clock-glass-zh-hans

- 修复玻璃取样未就绪时的不透明备用填充；降低描边强度。
- 补全简体中文本地化；包版本递增以允许覆盖升级。
## 0.1.2b2 widget-rendering

- SpringBoard widget 背景策略 hooks 不再只在 iOS 17 激活；iOS 18+ 允许在可用私有 selector 存在时尝试透明背景 policy / 安全的页面填充。
- 保留 RWB 在 chronod / WidgetRenderer 中移除受支持 widget 自绘背景的逻辑。
## 0.1.2b3 clock-field-today-widgets

- 时钟 field 未就绪时，在有限的低帧率窗口内继续轮询；Backboardd 冷启动注册自定义滤镜后可切入玻璃层，不再因 350ms 初始窗口过早永久停留在原生时钟。
- 只在运行时存在 `WGWidgetPlatterView` 时启用 legacy Today View platter 玻璃钩子；桌面主屏现代 WidgetKit 逻辑保持原样。
- 设备验证仍需在 iOS 17.3.1 真机确认；对其他系统以运行时类检测降级。
