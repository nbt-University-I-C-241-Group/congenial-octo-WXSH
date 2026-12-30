# v0.2 · 宋盈盈：Unity 3D 沙盘与 Blender 建模

> 本份对应 **v0.2（方案驱动动态产线阶段）**；v0.1 阶段的说明见同目录 `../v0.1/README.md`。

## 认领内容
| 主仓库文件 | 说明 |
|---|---|
| `versions/v0.2/unity/Scripts/` | DIY 方案解析、动态产线、WebGL 桥接、材质分层、设备动画等 C# 脚本 |
| `versions/v0.2/unity/Editor/SandboxBootstrap.cs` | 一键构建 WebGL 并同步产物到 `web/` |
| `versions/v0.2/unity/Shaders/XRayTransparent.shader` | Resources 强制打包透明着色器 |
| `versions/v0.2/unity/Plugins/PlanReceiver.jslib` | WebGL 消息监听、READY 握手与调优回传 |
| `versions/v0.2/unity/Models/Models_build_v3.py` | Blender 5.2 程序化导出 8 类卫生级设备 FBX |
| `versions/v0.2/web/Build/` | WebGL 构建产物（约 50 MB，可选提交或改用 Git LFS） |

## 本份在演进中的位置
- v0.1 的 Unity 场景项目数写死；v0.2 改为方案 JSON 驱动动态生成 N 条产线，支持聚焦与设备 HMI 点击调参；
- 精细设备模型、统一地板空间与公用缓冲罐，为 v0.3 的「空间效率 / 占地 / 跨线共享设备」提供了 3D 物理基础；
- `PLAN / READY / TUNING` 双向通道可继续承载 v0.3 的共享设备占用时序数据。

## 提交方式
把 `versions/v0.2/unity/` 与（可选的）`versions/v0.2/web/Build/` 放入仓库同路径，按下方的推荐 commit message 提交即可。

## 推荐 commit message
```
feat(unity): DIY-driven 3D lines, Blender equipment models and WebGL bridge

- Dynamic N production lines from BIO_SANDBOX_PLAN JSON
- 8 detailed hygienic equipment models with XRay transparent shader
- HMI speed/power tuning with BIO_SANDBOX_TUNING feedback
```
