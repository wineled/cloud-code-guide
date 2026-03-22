# Cloud Code 完全学习手册

> 整理自 Google Cloud Code 官方文档，供随时查阅
> 更新时间：2026-03-22

---

## 什么是 Cloud Code？

Cloud Code 是 Google 推出的 IDE 扩展，帮助开发者更快速地在 Google Cloud 平台上构建、部署应用。支持 VS Code 和 JetBrains 全家桶。

**一句话总结：让云开发像本地开发一样简单。**

---

## 支持的语言

- Go
- Java
- Node.js
- Python
- .NET Core

---

## 支持的 IDE

| IDE | 插件安装地址 |
|-----|------------|
| VS Code | [Cloud Code - VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=GoogleCloudTools.cloudcode) |
| IntelliJ / GoLand / PyCharm 等 | [Cloud Code for JetBrains - Marketplace](https://plugins.jetbrains.com/plugin/12299-cloud-code) |
| Cloud Shell | 内置，无需安装 |

---

## 核心功能一览

### 1. Kubernetes 开发

**这是 Cloud Code 最强大的功能。**

```
- 从模板快速创建 K8s 应用（只需几分钟）
- 智能 YAML 补全（自动补全、资源验证）
- 免配置的本地调试（直接 attached 到集群）
- 一键部署到任意 K8s 集群
- 减少配置切换，专注业务代码
```

**关键命令：**
- `Cloud Code: New Application` → 选择 K8s 模板
- `Cloud Code: Deploy` → 一键部署
- `Cloud Code: Debug` → 启动调试模式

**YAML 智能补全示例：**
```yaml
# 输入 apiVersion: 会自动提示 apps/v1
# 输入 kind: 会智能过滤可用的资源类型
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app   # 自动检查命名冲突
```

---

### 2. Cloud Run 开发

用于无服务器容器部署，类似于 FaaS/Serverless。

```
- 从模板创建 Cloud Run 服务
- 内置 Cloud Run Explorer（查看所有服务）
- 本地模拟器（无需上传即可本地调试）
- 日志实时流式查看
- 一键部署到生产环境
```

**部署流程：**
1. 右键项目 → `Cloud Code: Deploy to Cloud Run`
2. 选择区域和配置
3. 自动构建镜像并部署
4. 获取公开 URL

---

### 3. Cloud Functions 开发

Google 的无服务器函数（FaaS），支持 HTTP 触发和后台触发。

```
- 查看、下载、部署、测试函数
- 修改代码后无需离开 IDE
- 支持本地触发测试
- 查看函数日志
```

**常用操作：**
```bash
# 本地测试函数
functions-framework --target=FUNCTION_NAME

# 部署函数（通过 Cloud Code UI 操作）
# 右键函数文件夹 → Deploy to Cloud Functions
```

---

### 4. Cloud APIs 库浏览器

在 IDE 内浏览、启用、集成 Google Cloud API。

```
- 查看所有可用 Cloud API
- 一键启用所需 API
- 自动安装客户端库
- 查看 API 文档
- 无需离开 IDE 即可完成集成
```

**访问方式：** VS Code 左侧边栏 → Cloud Code → Cloud APIs

---

### 5. Secret Manager（密钥管理）

安全管理敏感信息（如数据库密码、API Key）。

```
- 在 IDE 内创建、查看、更新密钥
- 密钥不写入代码库
- 运行时从 Secret Manager 读取
- 支持版本管理
```

**使用示例：**
```python
from google.cloud import secretmanager

client = secretmanager.SecretManagerServiceClient()
name = "projects/PROJECT/secrets/SECRET_NAME/versions/latest"
response = client.access_secret_version(name=name)
password = response.payload.data.decode("UTF-8")
```

---

### 6. Cloud Build 支持

Google 的 CI/CD 服务，Cloud Code 深度集成。

```
- 提交代码自动触发构建
- 构建日志实时查看
- 构建失败自动定位问题
```

---

### 7. Compute Engine 虚拟机管理

在 IDE 内直接操作 GCE 虚拟机。

```
- 浏览所有 VM 实例和属性
- 直接 SSH 连接到 VM
- 本地文件上传到 VM
```

**访问方式：** Cloud Code → Compute Engine Explorer

---

### 8. Apigee API 开发

用于 API 代理开发和测试。

```
- 本地运行 Apigee 模拟器
- 快速迭代构建和测试
- 不影响线上应用
```

---

## 安装指南（VS Code）

### 步骤 1：安装扩展

1. 打开 VS Code
2. 按 `Ctrl+Shift+X` 打开扩展市场
3. 搜索 **"Cloud Code"**
4. 点击安装（由 Google 发布）

### 步骤 2：安装依赖

Cloud Code 需要以下工具：

| 工具 | 用途 | 安装方式 |
|------|------|---------|
| Docker | 构建容器镜像 | [官网下载](https://docker.com) |
| kubectl | 操作 Kubernetes | `gcloud components install kubectl` |
| Skaffold | 持续开发工具 | `gcloud components install skaffold` |
| Minikube | 本地 K8s（可选） | [官网下载](https://minikube.sigs.k8s.io) |

### 步骤 3：认证

```bash
# 方法一：通过 gcloud
gcloud auth application-default login

# 方法二：在 VS Code 中
# 首次使用 Cloud Code 时会提示登录 Google 账号
# 按提示完成 OAuth 授权即可
```

### 步骤 4：验证安装

VS Code 左侧边栏出现 **Cloud Code** 图标即表示安装成功。

---

## 快速开始示例（Kubernetes）

### 创建新应用

1. `Ctrl+Shift+P` 打开命令面板
2. 输入 `Cloud Code: New Application`
3. 选择 `Kubernetes` 模板
4. 选择语言（推荐 Python/Go/Node.js）
5. 选择具体模板（如 Python Flask / Go Gin）
6. 选择保存位置

### 目录结构

```
my-app/
├── app.py              # 你的应用代码
├── requirements.txt    # Python 依赖
├── Dockerfile          # 容器构建文件（自动生成）
├── kubernetes-manifests/   # K8s 配置文件
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── skaffold.yaml      # Skaffold 配置
└── .vscode/           # VS Code 调试配置
```

### 本地运行

```bash
# 通过 skaffold 本地运行
skaffold dev

# 或通过 Cloud Code UI
# 右键 skaffold.yaml → Run on Kubernetes (Minikube)
```

### 部署到集群

```bash
# 一键部署（Cloud Code 自动构建 + 推送 + 部署）
skaffold deploy

# Cloud Code UI：点击 "Deploy" 按钮
```

### 调试

```bash
# 启动调试模式（自动 attached 到 K8s pod）
skaffold debug

# Cloud Code 会自动配置 debug 端口映射
# 在代码中打断点，即可像本地一样调试
```

---

## skaffold.yaml 核心配置

`skaffold.yaml` 是 Cloud Code 的核心配置文件：

```yaml
apiVersion: skaffold/v4beta9
kind: Config
build:
  artifacts:
    - image: gcr.io/PROJECT_ID/my-app
      docker:
        dockerfile: Dockerfile
deploy:
  kubectl:
    manifests:
      - kubernetes-manifests/*.yaml
```

---

## Cloud Code 快捷命令

在 VS Code 中按 `Ctrl+Shift+P`，输入以下命令：

| 命令 | 功能 |
|------|------|
| `Cloud Code: New Application` | 创建新应用 |
| `Cloud Code: Deploy` | 部署当前应用 |
| `Cloud Code: Run on Kubernetes` | 在 K8s 运行 |
| `Cloud Code: Debug on Kubernetes` | 在 K8s 调试 |
| `Cloud Code: View Logs` | 查看运行日志 |
| `Cloud Code: Open Dashboard` | 打开 Cloud 仪表盘 |
| `Cloud Code: Manage Cloud APIs` | 管理 Cloud API |

---

## 常见问题

### Q: Docker 没装？
**A:** 从 [docker.com](https://docker.com) 下载安装，安装后运行 `docker login` 确认。

### Q: kubectl 报认证错误？
**A:** 运行 `gcloud container clusters get-credentials CLUSTER_NAME --region=REGION`

### Q: 部署到 Cloud Run 报权限错误？
**A:** 在 Google Cloud Console 给账号添加 `Cloud Run Admin` 角色。

### Q: Minikube 和 Docker 冲突？
**A:** 启动 Minikube 前确保 Docker Desktop 未在后台占用资源，或用 `minikube start --driver=docker` 解决。

---

## 学习路径建议

```
第1步：安装 Cloud Code + Docker（30分钟）
    ↓
第2步：用模板创建一个 K8s 应用并本地运行（1小时）
    ↓
第3步：部署到 GKE（Google Kubernetes Engine）（30分钟）
    ↓
第4步：学习 Secret Manager + Cloud APIs（1小时）
    ↓
第5步：进阶 Cloud Run + Cloud Functions（2小时）
    ↓
第6步：搭建完整的 CI/CD 流程（Cloud Build）
```

---

## 参考资源

| 资源 | 链接 |
|------|------|
| 官方文档 | https://cloud.google.com/code/docs |
| VS Code 扩展 | https://marketplace.visualstudio.com/items?itemName=GoogleCloudTools.cloudcode |
| JetBrains 插件 | https://plugins.jetbrains.com/plugin/12299-cloud-code |
| GitHub | https://github.com/GoogleCloudPlatform/cloud-code-vscode |
| Slack 社区 | #cloud-code (Google Cloud Community) |
| Cloud Code 示例仓库 | https://cloud.google.com/code/docs/vscode/set-up-sample-repo |

---

## 附录：Cloud Code 与常见工具对比

| 场景 | 传统方式 | Cloud Code 方式 |
|------|---------|----------------|
| 编写 K8s YAML | 手动查文档，容易出错 | 智能补全 + 实时验证 |
| 本地调试 K8s 应用 | 端口转发 + 手动 attached | 一键调试，自动配置 |
| 部署服务 | docker build → push → kubectl apply | 一键部署 |
| 管理密钥 | 写在代码或环境变量 | Secret Manager 集成 |
| 切换集群 | 手动 kubectl config use-context | 内置集群选择器 |

---

> 本手册由 OpenClaw AI 整理自 Google Cloud Code 官方文档
> GitHub: wineled / cloud-code-guide
