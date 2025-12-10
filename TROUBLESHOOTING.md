# GitHub Pages 部署问题排查指南

## 已修复的问题

1. ✅ **添加了 `index.html`** - GitHub Pages 需要入口文件
2. ✅ **修复了 JSON 文件路径** - 自动适配 GitHub Pages 的路径结构
3. ✅ **添加了 `.nojekyll` 文件** - 防止 Jekyll 处理导致的问题

## 如何检查网站是否正常

### 1. 确认 GitHub Pages 已启用

访问仓库设置：https://github.com/nina510/longcovid-test-retrievers/settings/pages

确认：
- ✅ Source 设置为 "Deploy from a branch"
- ✅ Branch 设置为 "main"
- ✅ Folder 设置为 "/ (root)"
- ✅ 显示绿色的 "Your site is live at..." 消息

### 2. 访问网站

等待 1-2 分钟后，尝试访问：

**主页面（自动重定向）：**
- https://nina510.github.io/longcovid-test-retrievers/

**直接访问：**
- https://nina510.github.io/longcovid-test-retrievers/compare_results.html

### 3. 如果仍然无法访问

#### 检查浏览器控制台

1. 打开网站
2. 按 F12 打开开发者工具
3. 查看 Console 标签页的错误信息
4. 查看 Network 标签页，检查 JSON 文件是否成功加载

#### 常见错误及解决方案

**错误 1: 404 Not Found**
- 原因：GitHub Pages 还未部署完成
- 解决：等待 2-5 分钟后再试

**错误 2: Failed to fetch JSON**
- 原因：JSON 文件路径错误或文件不存在
- 解决：检查 Network 标签页，确认 JSON 文件的完整 URL

**错误 3: CORS 错误**
- 原因：跨域问题（通常不会在 GitHub Pages 上发生）
- 解决：确认使用的是 GitHub Pages 的 URL，不是直接访问文件

**错误 4: 页面空白**
- 原因：JavaScript 错误
- 解决：查看浏览器控制台的错误信息

### 4. 验证文件是否在仓库中

访问以下 URL 确认文件存在：

- https://github.com/nina510/longcovid-test-retrievers/blob/main/compare_results.html
- https://github.com/nina510/longcovid-test-retrievers/blob/main/naive_rag_retriever_comparison_results.json
- https://github.com/nina510/longcovid-test-retrievers/blob/main/index.html

### 5. 强制刷新

如果网站已更新但显示旧版本：
- Windows/Linux: Ctrl + F5
- Mac: Cmd + Shift + R

## 测试本地版本

如果想在本地测试：

```bash
cd /home/yw28498/specialty-chatbot/RAG/deploy-to-github
python3 -m http.server 8000
```

然后访问：http://localhost:8000/compare_results.html

## 联系支持

如果以上方法都无法解决问题，请提供：
1. 浏览器控制台的完整错误信息
2. Network 标签页中失败的请求详情
3. 访问的完整 URL

