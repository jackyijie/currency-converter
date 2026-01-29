# GitHub Pages 部署指南

## 步骤1：创建GitHub仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角的 "+" → "New repository"
3. 填写信息：
   - Repository name: `currency-converter`（或任何你喜欢的名字）
   - Description: 三货币实时汇率计算器
   - 选择 "Public"（公开仓库）
   - ✅ 勾选 "Add a README file"（或者不勾选，我们已经有README了）
4. 点击 "Create repository"

## 步骤2：上传文件

### 方法A：通过网页上传（最简单）

1. 在你创建的仓库页面，点击 "Add file" → "Upload files"
2. 将以下文件拖拽上传：
   - `index.html`
   - `README.md`
   - `.gitignore`
3. 在下方输入提交信息：`Initial commit`
4. 点击 "Commit changes"

### 方法B：使用Git命令行

```bash
# 初始化本地仓库
git init

# 添加文件
git add .

# 提交
git commit -m "Initial commit"

# 连接远程仓库（替换YOUR_USERNAME和REPO_NAME）
git remote add origin https://github.com/YOUR_USERNAME/currency-converter.git

# 推送到GitHub
git branch -M main
git push -u origin main
```

## 步骤3：启用GitHub Pages

1. 在仓库页面，点击 "Settings"（设置）
2. 在左侧菜单找到 "Pages"
3. 在 "Source" 下拉菜单中选择：
   - Branch: `main`
   - Folder: `/ (root)`
4. 点击 "Save"
5. 等待几分钟，页面会显示你的网站地址：
   ```
   https://YOUR_USERNAME.github.io/currency-converter/
   ```

## 步骤4：访问你的页面

在浏览器或手机访问：
```
https://YOUR_USERNAME.github.io/currency-converter/
```

**注意**：首次部署可能需要等待1-5分钟才能访问。

## 更新页面

如果你想修改页面内容：

1. 修改 `index.html` 文件
2. 通过网页上传新文件（会覆盖旧文件）
3. 或使用Git命令：
   ```bash
   git add index.html
   git commit -m "Update converter"
   git push
   ```
4. 等待1-2分钟，刷新页面即可看到更新

## 故障排查

- **页面404错误**：检查文件名是否为 `index.html`
- **页面不更新**：清除浏览器缓存或使用无痕模式
- **汇率API错误**：这是正常的，页面会自动尝试备用API

## 分享链接

部署成功后，你可以：
- 把链接发给朋友使用
- 添加到手机主屏幕（像App一样）
- 发送到微信/邮件随时查看

---

如有问题，欢迎查看 [GitHub Pages 官方文档](https://docs.github.com/en/pages)
