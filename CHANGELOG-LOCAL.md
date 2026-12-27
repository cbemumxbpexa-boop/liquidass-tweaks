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
## 0.1.2b4 clock-field-today-list

- 诊断日志证实 SpringBoard 已生成有效 field（generation>0, valid=1），滤镜已 attached，但 consumedGeneration 始终为 0；仓库内没有任何消费者写入该确认字段。fieldReady 不再等待无法产生的确认，改按有效字段、generation、owner 和滤镜 attached 判定。
- 对 WGWidgetListItemViewController 增加运行时 hook；布局/出现后扫描其子树并刷新 WGWidgetPlatterView，补充 Today/最左侧页面宿主入口并写入诊断日志。
- 使用源内参考包的类名线索；不改 RWB 白名单默认值，不将参考包二进制直接移植。
- 真机验证必须分别检查锁屏时钟、锁屏左滑和主屏最左侧 widget。

## 0.1.2b5 clock-stretch-today-hosts

- 修复锁屏时钟在下滑时重复套用 presentation/model 缩放、字高被纵向拉伸的问题；字体设计高度固定，随可用空间只做等比缩放。
- 降低时钟玻璃的整块高斯模糊与灰色着色，恢复折射本体。
- 补充 Today/最左侧 Widget 的 WGWidgetListViewController、WGWidgetListScrollView / _WGWidgetListScrollView 运行时入口与 platter 注入日志。
