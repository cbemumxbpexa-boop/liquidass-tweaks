# 本地二改记录

## 0.1.2b1 clock-glass-zh-hans

- 修复玻璃取样未就绪时的不透明备用填充；降低描边强度。
- 补全简体中文本地化；包版本递增以允许覆盖升级。
## 0.1.2b2 widget-rendering

- SpringBoard widget 背景策略 hooks 不再只在 iOS 17 激活；iOS 18+ 允许在可用私有 selector 存在时尝试透明背景 policy / 安全的页面填充。
- 保留 RWB 在 chronod / WidgetRenderer 中移除受支持 widget 自绘背景的逻辑。
- iOS 27 SDK 尚未核验；使用运行时 selector 防护，不宣称调用了 iOS 27 专属 API。真机验证仍必需。
