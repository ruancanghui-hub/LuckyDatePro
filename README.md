# 吉辰万年历 · 法务与支持站点

本目录为 App Store 所需的公开网页，发布到 [ruancanghui-hub/LuckyDatePro](https://github.com/ruancanghui-hub/LuckyDatePro) 后，通过 GitHub Pages 提供 HTTPS 访问。

## 页面清单

| 文件 | 用途 |
|------|------|
| `index.html` | 支持首页（Support URL） |
| `privacy.html` | 隐私政策（中文，Privacy Policy URL） |
| `terms.html` | 用户协议（中文） |
| `privacy-en.html` | Privacy Policy (English) |
| `terms-en.html` | Terms of Service (English) |

## 发布到 GitHub Pages

在**本目录**执行（仓库当前为空，首次推送）：

```bash
cd legal-site
git init
git add .
git commit -m "Add legal and support pages for App Store."
git branch -M main
git remote add origin https://github.com/ruancanghui-hub/LuckyDatePro.git
git push -u origin main
```

然后在 GitHub 仓库：

1. **Settings → Pages**
2. **Source**：Deploy from a branch
3. **Branch**：`main` / **Folder**：`/ (root)`
4. 保存后等待 1–3 分钟

## 上线后的 URL（App Store Connect 填写）

| 字段 | URL |
|------|-----|
| **Support URL** | `https://ruancanghui-hub.github.io/LuckyDatePro/` |
| **Privacy Policy URL** | `https://ruancanghui-hub.github.io/LuckyDatePro/privacy.html` |
| Marketing URL（可选） | 同上 Support URL |

## 与 App 内文案同步

应用内 Markdown 源文件位于：

- `source/src/assets/legal/privacy_zh.md`
- `source/src/assets/legal/privacy_en.md`
- `source/src/assets/legal/terms_zh.md`
- `source/src/assets/legal/terms_en.md`

更新政策时，请**同时修改** App 内 Markdown 与本目录 HTML，保持日期与内容一致。

## 联系邮箱

`ruancanghui@163.com`（Support 与隐私咨询）
