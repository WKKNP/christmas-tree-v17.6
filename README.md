# Christmas Tree · v17.6

一个**单文件**的 WebGL 圣诞树场景：雪原、星空、层叠针叶、金属彩球、螺旋灯串、顶部金星、礼盒与飘雪。
拖拽旋转 / 滚轮缩放 / 五个开关（雪、灯串、环绕、机位、全屏），桌面与手机自适应。

![预览](preview-desktop.png)

## 在线预览

已发布在 GitHub Pages：

```
https://wkknp.github.io/christmas-tree-v17.6/
```

仓库：https://github.com/WKKNP/christmas-tree-v17.6

## 本地打开

直接双击 `index.html` 即可（需要联网，`three.js` 从 jsDelivr CDN 加载）。

如果浏览器拦截了本地文件里的模块脚本，用任意静态服务器：

```bash
python -m http.server 8000
# 打开 http://127.0.0.1:8000
```

## 部署到 GitHub Pages

### 方式一：脚本（推荐，无需安装 git）

1. 在 GitHub 生成一个 Personal Access Token（classic，勾选 `repo`；或 fine-grained 勾选
   `Contents: Read and write`、`Administration: Read and write`、`Pages: Read and write`）。
2. 运行：

```powershell
.\deploy-github.ps1 -Token "ghp_xxxxxxxx" -Repo "christmas-tree-v17.6"
```

脚本会：创建仓库 → 上传 `index.html` / `README.md` / `.nojekyll` → 开启 GitHub Pages → 打印访问地址。
首次发布通常 30–60 秒后生效。

### 方式二：手动网页上传

1. 新建仓库（Public），名字如 `christmas-tree`。
2. 上传 `index.html` 与 `.nojekyll`（`README.md`、两张 `preview-*.png` 可选）。
3. Settings → Pages → Source 选 `Deploy from a branch` → Branch `main` / `/ (root)` → Save。
4. 等待 Actions 完成，访问 `https://<用户名>.github.io/<仓库名>/`。

### 方式三：git 命令行

```bash
git init
git add index.html .nojekyll README.md preview-desktop.png preview-mobile.png
git commit -m "christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
# 再到 Settings → Pages 选择 main / root
```

## 文件结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全部内容（HTML + CSS + three.js 场景），无构建步骤 |
| `.nojekyll` | 让 Pages 跳过 Jekyll，直接发布静态文件 |
| `deploy-github.ps1` | 调 GitHub REST API 一键建仓 + 上传 + 开 Pages |
| `preview-desktop.png` / `preview-mobile.png` | 桌面与手机截图 |

## 自定义

在 `index.html` 的 module 脚本顶部改常量：

- `TREE_H` / `R0`：树高与最宽半径
- `BASE_Y` / `TIP_Y`：树根与树梢高度
- `GREENS` / `SNOWY`：针叶绿与雪色
- 灯串色板 `warm`、彩球配色 `palette`、机位 `views`

## 技术

three.js r160（CDN importmap）+ UnrealBloom 后处理；树体为 18 层带噪声扰动的圆锥按顶点着色合并成单一网格，
彩球用 InstancedMesh，灯串与飘雪是自定义 ShaderMaterial 点精灵；阴影来自单方向光 + PCFSoft。
