# 聚智 STATUS（共享轮询文本）

> 用途：每轮结果包同步写此文件，DSH 侧直接 HTTP GET 轮询，不再截图/复制粘贴。
> URL: https://raw.githubusercontent.com/lidotcom/aistudio/main/STATUS.md
> 更新：2026-12-19（1.25.0 轮）

## 结论
- 已发：聚智 1.25.0 / vc87 / 页面 v4.36.0 / 主机 EXE 1.5.0，应用内更新（feed commit c702df5）。
- Agent Core：事件日志+loop+工具注册表（jz512）；工具真执行 file_read/write/list、shell_exec 双门、web_fetch（jz513）；主机 agent-core 工具层 14/14 用例。
- G1：38 条抓取全完成（完整4+DSH23+补抓11），实现对照纠错已发 1.23.1/1.23.2；desc 无名单 11 项待逐字稿/帧OCR，不编。
- 棘轮：innerHTML 404、空 catch 0、token 定义153/未用6，ratchet.py 焊入 build-apk.sh，超基线中止构建。
- G2：自注册双账号服务器链 PASS（注册/登录/派单 registered_only/合并/同步/跨账号）；真模型官网回填未验（ChatGPT/Claude 卡 Cloudflare 验证页、Gemini 未登录，登录态不在 PC/主机 profile）。

## 证据路径
- update.json / aistudio.html（本仓 raw，sha 与 feed 一致）
- 本地：aistudio-testing/g2-selfreg-20261219/REPORT.md、g2-real-20261219/REPORT.md、core-tools-20261219/REPORT.md
- 本地：aistudio-shared/ratchet-evidence-20261219.md、material-ledger-checklist-20261219.md

## 未完成
- 真机逐页观感/帧率/TTS、真账号群聊回填、EXE 在 Windows 真跑。
- 上架：见下节清单，当前不可直接上架。

## 下一步
- 真机更新圈图 + 群聊一条验收；上架先补 P0（正式签名/target36+AAB/隐私URL+注销网页/资质启动）。

---

## 上架对齐清单（2026-12-19 核实）

### 已有
- 包名 com.aistudio.app、应用名「聚智」、versionName 1.25.0 / versionCode 87（单调递增）。
- minSdk 26 / targetSdk 34；APK 构建链 build-apk.sh + 棘轮强制。
- 图标双轨：icon-direct.png（直装，含官方模型标志，有商标风险）/ icon-store.png（商店版抽象符号）。
- 页内隐私政策与账号注销文案入口存在（aistudio.html 内）；模拟器截图素材若干。
- 合规调研清单：本地 aistudio-store/compliance-checklist.md（2026-12-08，Play/Apple/华为/小米/应用宝）。

### 缺失 / 阻断
1. **发布签名**：现为 debug.keystore（build 目录，密码 android）——商店拒收且丢失即无法升级；须生成正式 release keystore 并离线备份（keystore+密码+别名），Play 还须 Play App Signing。注意：换签名后与现直装版不兼容升级，需提前规划迁移。
2. **targetSdk**：34 → Play 2026-08-31 起须 API 36；且 Play 新应用只收 **AAB**，现只有 APK、无 AAB 构建。
3. **权限最小化**：现 15 项含高风险 REQUEST_INSTALL_PACKAGES（自更新，Play 基本不允许）、SYSTEM_ALERT_WINDOW、SCHEDULE_EXACT_ALARM、FOREGROUND_SERVICE_SPECIAL_USE、WRITE_SETTINGS、ACCESS_NOTIFICATION_POLICY、通知监听+无障碍手机操控服务——商店版须做功能裁剪版（store flavor）：去自更新/无障碍操控/悬浮窗等，或逐项申报+演示视频；每项权限须有用途说明且声明即使用。
4. **隐私与数据安全**：无公开隐私政策 URL（Play/Apple 必填、非 PDF）；无 Data safety / Apple 隐私标签申报；无第三方 SDK 清单；首启隐私同意弹窗未核实落地；Play 要求的**网页端账号注销入口**没有。
5. **中国资质**：APP 备案、软件著作权、ICP 均未办（华为/小米/应用宝硬性，周期长）；App 内备案号展示位没有；AI 生成内容声明+第三方模型备案号/授权+安全评估未准备；举报入口未核实。
6. **商店素材**：无商店简介/描述文案、无合规截图集（需真机/模拟器定版截图）、无内容分级问卷、无开发者账号（Play $25/Apple $99年/国内实名均未注册）；iOS 版不存在。
7. **模型账号登录/派单合规**：用用户自有账号在 WebView 登录第三方模型并自动派单——商店审核与第三方 ToS 风险高；商店版须明确披露数据流向（输入发往第三方 AI，Apple 5.1.2(i) 须事先明确许可）、不得冒充官方、不得绕验证码/风控（现实现遇 captcha 停等人工，合规）；审核演示账号与功能说明须备。

### 先补顺序（P0→P2）
- P0（周期长/硬阻断，先启动）：正式 keystore 生成+备份；APP备案+软著+ICP 启动办理；开发者账号注册（决定先上哪个商店）。
- P0（工程）：store flavor 裁剪高风险权限与自更新；targetSdk 升 36 + AAB 构建；隐私政策公开 URL + 首启同意 + 网页注销入口。
- P1：Data safety/隐私标签/SDK清单、内容分级、商店文案+截图、AI声明与模型授权材料、举报入口。
- P2：iOS 立项评估、封闭测试（Play 新个人账号 12人×14天）排期。
