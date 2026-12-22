# MECHANICA · 单级圆柱齿轮减速器交互式爆炸图

**在线体验（GitHub Pages）：<https://bsssf586.github.io/gearbox-exploded-view/>**

一个不需要构建、不依赖 CDN 的 Three.js 机械交互网页。打开就是一台完整的单级圆柱齿轮减速器；点击按钮或拖动滑杆，28 个独立 `THREE.Group` 会按各自的拆装方向散开或收回。

![爆炸视图](docs/exploded.png)

| 装配状态 | 移动端爆炸视图 |
| --- | --- |
| ![装配状态](docs/assembled.png) | ![移动端](docs/mobile.png) |

## 功能

- **28 个独立零件 Group，100% 由 Three.js 几何体代码生成**，没有外部模型、贴图或运行时下载。每个零件都有独立的装配位置、爆炸位移与缓动进度；全部 28 个零件都有非零且互不相同的位移矢量（28/28），不是整体平移。
- **爆炸 / 收回动画**：点击主按钮（或按 `Space`）在 0% 与 100% 之间切换，使用时间归一化 + 缓动函数，收回后每个零件精确回到原位。相机同时自动适配装配和爆炸两种构图。
- **任意位置滑杆**：拖动 `0–100%` 滑杆可把拆解停在任意中间姿态；也可直接点零件卡或左侧零件索引来高亮定位。
- **拾取、高亮与名称**：悬浮零件时出现名称标签并高亮，点击后右侧检视卡显示中文名、英文名、编号、类别、材质、说明和拆解方向。标签、零件索引和 3D 模型三者联动。
- **视角操作**：左键拖拽旋转、滚轮缩放、右键拖拽平移；`R` 重置视角；`Esc` 取消选择；可开启缓慢自动旋转。移动端支持单指旋转、双指缩放/平移与点击选中。
- **纯本地、离线可用**：固定使用 Three.js **r128** 与同版本 OrbitControls，文件放在 `vendor/` 中，页面没有任何外部网络请求，直接双击 `index.html` 也能运行。
- **响应式界面**：桌面三栏工作台；窄屏自动重排为「模型 → 控制 → 检视」的单列布局，适配手机。

## 零件清单（28 个独立 Group）

| 分类 | 数量 | 零件 |
| --- | ---: | --- |
| 壳体 | 2 | 下箱体、上箱盖 |
| 传动件 | 4 | 输入轴、输出轴、小齿轮（20 齿）、大齿轮（40 齿，传动比 2:1） |
| 支承与密封 | 8 | 输入轴前/后轴承、输出轴前/后轴承（4 个深沟球轴承，含内外圈与滚珠）、输入轴前/后端盖、输出轴前/后端盖 |
| 连接与紧固 | 12 | 输入轴平键、输出轴平键、箱盖螺栓 01–10 |
| 附件 | 2 | 通气器、放油螺塞 |
| **合计** | **28** | |

拆解方向按装配关系设计：上箱盖向上抬起；下箱体向下并略向后退出；齿轮向各自的前下方/后下方分离；轴组沿轴向前伸；轴承、端盖沿各自轴线从箱体座孔中滑出；平键、通气器、螺塞与每颗箱盖螺栓也都有自己的小位移。

## 文件结构

```text
.
├─ index.html                 # 页面结构、样式与无障碍标签
├─ main.js                    # 全部零件建模、装配、爆炸、动画、拾取、标注逻辑
├─ favicon.svg                # 本地矢量图标
├─ .nojekyll                  # 让 GitHub Pages 原样托管静态文件
├─ README.md
├─ docs/                      # README 截图（不参与运行）
│  ├─ assembled.png
│  ├─ exploded.png
│  └─ mobile.png
└─ vendor/
   ├─ three.min.js            # Three.js r128（MIT，固定版本、本地文件）
   ├─ OrbitControls.js        # r128 配套 OrbitControls（MIT）
   └─ LICENSE-three.txt       # Three.js MIT 许可
```

运行只需要 `index.html`、`main.js`、`favicon.svg` 和 `vendor/`。

## 本地运行

任选其一：

1. **直接打开**：双击 `index.html`（已通过 `file://` 自动化检查）。
2. **本地静态服务器**（可选）：

   ```powershell
   cd reducer-exploded
   python -m http.server 8080
   # 浏览器打开 http://localhost:8080/
   ```

无需 `npm install`、无需构建、无需联网。Three.js 与 OrbitControls 都是相对路径加载的本地经典脚本，兼容直接用文件协议打开。

## 操作一览

| 操作 | 桌面端 | 移动端 |
| --- | --- | --- |
| 拆开 / 收回 | 点击「展开全部零件 / 收回全部零件」，或按 `Space` | 点击主按钮 |
| 停在中间状态 | 拖动拆解进度滑杆 | 拖动拆解进度滑杆 |
| 旋转视角 | 左键拖拽 | 单指拖拽 |
| 缩放 / 平移 | 滚轮 / 右键拖拽 | 双指捏合 / 双指拖动 |
| 高亮并查看名称 | 悬浮或点击 3D 零件；也可点悬浮名称、零件索引 | 点击 3D 零件、名称标签或零件索引 |
| 显示/隐藏 6 个主件名称标签 | 左侧「显示名称标签」开关 | 控制面板中同名开关 |
| 自动旋转 | 左侧「自动旋转视角」开关 | 控制面板中同名开关 |
| 重置视角 / 取消选择 | `R` / `Esc`，或「重置视角」按钮 | 「重置视角」按钮 |

## 实现说明

- **只用 Three.js 内置几何建模**：`BoxGeometry`、`CylinderGeometry`、`TorusGeometry`、`LatheGeometry`、`ExtrudeGeometry`、`Shape`、`BufferGeometry` 等组合出箱体、加强筋、轴承内外圈与滚珠、直齿轮渐开线形状近似轮廓、带法兰端盖、六角螺栓、吊耳等。没有 `.glb`、`.obj`、`.gltf` 或外部纹理。
- **独立 Group 数据模型**：`registerPart({ id, name, home, offset, group, ... })` 为每个零件保存装配原点 `home` 与拆解位移 `offset`；每一帧按 `group.position = home + offset * easedProgress` 更新，所以滑杆到任意百分比都沿自己的线性路径移动。
- **动画**：按钮切换使用约 1.3 s 的时间归一化动画（`now - animation.start`）与缓动函数；`prefers-reduced-motion` 下会缩短动效。滑杆输入直接写入进度并禁用按钮动画抢占。
- **相机自动构图**：启动时采样每个零件在装配与爆炸两个状态下的包围盒角点，用投影反馈迭代算出合适相机半径，让整台减速器在画布中留白均衡；用户第一次拖拽/缩放后切换到手动视角，点「重置视角」或 `R` 恢复。
- **拾取**：`THREE.Raycaster` 命中每个零件的网格并映射到所属 `partId`；悬浮/选中时用橙色自发光高亮该零件的材质，侧栏与悬浮标签由同一份模型数据驱动。
- **无外部依赖风险**：`vendor/three.min.js` 为本地压缩文件；Three.js 使用 MIT 许可，许可文本保留在 `vendor/LICENSE-three.txt`。

### 验收记录

在 Chromium（1600×1000 桌面与 390×844 移动视口）上完成自动验收：

- **28 / 28 个零件**独立注册，**28 / 28 个零件**具有非零且互不相同的爆炸位移；滑杆任一百分比下都满足 `位置 = home + 自身 offset × 进度`（误差 < 0.002）。
- 按钮第一次点击以缓动动画从 0 → 1 散开，第二次点击从 1 → 0 收回并精确复位；中途可看到中间帧。
- 拖动滑杆、点击/悬浮 3D 拾取、标签/索引联动、显示标签开关、左键旋转、滚轮缩放、重置视角、自动旋转、`Esc` 清空选择全部通过。
- 直接双击 `index.html` 的 `file://` 打开方式通过；页面无外部请求、无控制台错误或未捕获异常；桌面与 390 px 移动端均无横向溢出，移动端触摸点击与单指旋转通过。

## 免费部署到 GitHub Pages（无需服务器和域名）

### 1. 新建 Public 仓库

登录 GitHub → 右上角 **+** → **New repository** → Repository name 填 `gearbox-exploded-view` → 选择 **Public** → 不要勾选 “Add a README file”/`.gitignore`/license（保持空仓库）→ **Create repository**。

> 仓库必须为 Public；GitHub Pages 免费版不支持从私有仓库发布站点。

### 2. 上传或推送代码

方式 A（Git 命令行，在本项目目录中执行）：

```powershell
git init
git branch -M main
git add .
git commit -m "feat: add interactive reducer exploded view"
git remote add origin https://github.com/bsssf586/gearbox-exploded-view.git
git push -u origin main
```

若已经配置过远程，改用 `git remote set-url origin ...`。推送时正常登录自己的 GitHub 账号即可。

方式 B（网页上传）：打开新建的空仓库 → **uploading an existing file** → 把 `index.html`、`main.js`、`favicon.svg`、`.nojekyll`、`README.md`、`docs/` 和 `vendor/` 一起拖进去（保留 `vendor/` 的目录结构）→ 底部填写提交说明 → **Commit changes**。请确认 `index.html` 位于仓库根目录。

### 3. 开启 GitHub Pages

1. 打开仓库页 → 顶部 **Settings**。
2. 左侧 **Pages**。
3. **Build and deployment** → **Source** 选择 **Deploy from a branch**。
4. **Branch** 选择 **main**，目录选 **/ (root)**，点击 **Save**。
5. 等待约 1–3 分钟（首次构建可能略久），刷新 **Settings → Pages**，顶部会出现 “Your site is live at …”。

公开地址：

**<https://bsssf586.github.io/gearbox-exploded-view/>**

（项目站点的格式为 `https://<用户名>.github.io/<仓库名>/`。本仓库已经启用 Pages，如果修改了代码，只需再次 `git push` 到 `main`，Pages 会自动重新发布，通常 1–2 分钟后生效。）

### 4. 常见问题

- **404**：确认仓库为 Public、`index.html` 在根目录、Pages 的 Branch 是 `main` 且目录是 `/ (root)`，并等待构建完成；刚推送后 DNS/边缘缓存可能还要几分钟。
- **看到旧版本**：强制刷新（`Ctrl+F5`）或稍等片刻，也可在仓库 **Actions** 中查看 `pages build and deployment` 是否成功。
- **样式/脚本没加载**：确认 `vendor/` 目录和文件已一起提交，不要只上传 `index.html`；所有资源使用相对路径，仓库名改变时站点路径会自动适配。
- **移动端**：页面在 390 px 宽度下自动变为单列布局，先看到 3D 模型，再向下是拆解控制与零件检视。

## 许可

本项目代码为原创示例，可自由用于学习、课程展示与二次修改；Three.js 与 OrbitControls 遵循仓库内 `vendor/LICENSE-three.txt` 中的 MIT 许可。
