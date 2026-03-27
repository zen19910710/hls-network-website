# HLS Network Technology 官网 - 部署说明

## 项目文件

- `index.html` - 首页
- `products.html` - 产品展示页
- `style.css` - 样式文件
- `vercel.json` - Vercel 配置

## 部署到 Vercel

### 方法一：使用 Vercel CLI（推荐）

1. **登录 Vercel**
   ```bash
   vercel login
   ```
   在浏览器中完成登录

2. **部署项目**
   ```bash
   cd /Users/linzequn/.openclaw/workspace/hls-network-website
   vercel --prod
   ```

3. **确认部署**
   首次部署需要确认项目名称，输入 `y` 确认

### 方法二：通过 Vercel 官网

1. 访问 https://vercel.com
2. 点击 "Add New Project"
3. 选择 "Import Git Repository"
4. 选择本地仓库或上传文件
5. 点击 "Deploy"

### 方法三：拖拽部署

1. 访问 https://vercel.com/new
2. 将项目文件夹拖拽到上传区域
3. 等待部署完成

## 访问网站

部署完成后，Vercel 会提供访问 URL，格式为：
`https://hls-network-website.vercel.app`

## 自定义域名（可选）

如需使用自定义域名：
1. 在 Vercel 项目设置中添加域名
2. 配置 DNS 记录
3. 等待 SSL 证书签发

---

**项目创建时间**: 2026-03-27
**公司名称**: HLS Network Technology Co., Ltd
