# 部署指南

## 方式一：Node.js 代理（推荐）

### 1. 在服务器上安装依赖

```bash
cd /path/to/aiTranslator
npm init -y
npm install express node-fetch@2 cors
```

> `node-fetch@2` 是为了 CommonJS 兼容，新版本是 ESM。

### 2. 修改 translator.html 的设置

打开 `translator.html`，在设置面板中：

- **Ollama 地址留空**：空字符串表示走同源代理 `/api/chat`，不需要跨域
- 如果 Ollama 在另一台服务器上，填那台服务器的地址

### 3. 启动代理服务

```bash
node proxy-server.js
```

现在通过 `http://你的服务器IP:3000` 访问即可。

### 4. 配置反向代理（可选，推荐）

用 Nginx 绑定域名和 HTTPS：

```nginx
server {
    listen 80;
    server_name translate.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

然后用 certbot 配置 HTTPS。

---

## 方式二：Nginx 直接托管 + 反向代理 Ollama

如果服务器上已经装了 Ollama，不需要 Node.js：

```nginx
server {
    listen 80;
    server_name translate.yourdomain.com;

    # 托管静态页面
    root /path/to/aiTranslator;
    index translator.html;

    # 代理 Ollama API（同源，不跨域）
    location /api/ {
        proxy_pass http://127.0.0.1:11434/api/;
        proxy_set_header Host $host;
    }
}
```

注意需要把 `translator.html` 中 Ollama 地址留空，设置面板里填 `/api`（相对路径）或留空。

---

## 方式三：Docker（最省心）

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install express node-fetch@2 cors
COPY . .
EXPOSE 3000
CMD ["node", "proxy-server.js"]
```

构建和运行：

```bash
docker build -t translate-ai .
docker run -d -p 3000:3000 --add-host host.docker.internal:host-gateway translate-ai
```

如果 Ollama 在宿主机上，Docker 内通过 `http://host.docker.internal:11434` 访问。设置面板里填这个地址。

---

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PORT` | `3000` | 服务端口 |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama 后端地址 |

---

## 注意事项

1. **安全**：以上所有方案都没加认证，建议用 Nginx + HTTPS + Basic Auth 保护页面（或在 proxy-server.js 里加 token 校验）
2. **Ollama 模型大小**：确保服务器有足够显存/内存运行模型
3. **同步 translator.html**：每次修改本地的 HTML 后，需要手动同步到服务器，或者用 git 管理
4. **搜索引擎**：如需避免被搜索引擎索引，在 `<head>` 里加 `<meta name="robots" content="noindex">`
