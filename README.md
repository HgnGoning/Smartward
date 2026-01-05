# Smart Wardrobe - 智能衣橱系统

> 基于AI技术的智能衣橱管理与搭配推荐系统

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-latest-brightgreen.svg)](TECH_SOLUTION.md)

## 📖 项目简介

Smart Wardrobe是一款智能衣橱管理应用，通过AI图像识别技术自动识别衣物属性，并基于深度学习算法为用户提供个性化的搭配推荐。

### 核心功能

- 🎯 **智能识别**：基于深度学习的11维度衣物属性识别
- 👗 **搭配推荐**：三种推荐模式（存量激活、虚实结合、场景化日程）
- 🛍️ **电商整合**：智能推荐缺失单品，实现购物闭环
- 🌤️ **天气感知**：结合天气和日程的智能穿搭建议
- 🔍 **多模态搜索**：支持文本搜索衣物（"找一件蓝色休闲T恤"）
- 📱 **多平台支持**：iOS、Android、Web全平台覆盖

## 🏗️ 技术架构

### 技术栈

**后端**:
- Java 17 + Spring Boot 3.2
- Python 3.11 + FastAPI
- MySQL 8.0 + Redis 7.x
- Elasticsearch 8.x + Milvus

**AI/ML**:
- PyTorch 2.0+
- CLIP (OpenAI)
- ResNet / EfficientNet
- 阿里云视觉智能API

**基础设施**:
- Docker + Kubernetes
- 阿里云 (ECS, RDS, OSS, ACK)
- Terraform (IaC)

### 系统架构

```
客户端层 (iOS/Android/Web)
    ↓
API网关层 (API Gateway)
    ↓
应用服务层 (Java微服务)
├─ User Service
├─ Wardrobe Service
├─ Outfit Service
├─ E-commerce Service
└─ Schedule Service
    ↓
AI服务层 (Python服务)
├─ Vision Service (图像识别)
├─ Recommendation Service (推荐引擎)
└─ Feature Service (特征工程)
    ↓
数据存储层
├─ MySQL (业务数据)
├─ Redis (缓存)
├─ OSS (图片存储)
├─ Milvus (向量检索)
└─ Elasticsearch (全文搜索)
```

详细架构设计请参阅 [技术方案文档](TECH_SOLUTION.md)

## 📚 文档

- **[技术方案文档](TECH_SOLUTION.md)** - 完整的技术设计文档（25,000+字）
  - 项目概览与目标
  - 系统架构设计
  - 品类识别系统详解
  - 智能推荐算法
  - 数据库设计（含完整DDL）
  - API接口定义
  - 项目结构与部署
  - 开发阶段规划
  - 性能优化与运维
  - 安全性与合规
  - 成本估算
  - 风险评估

## 🚀 快速开始

### 前置要求

- Docker 20.10+
- Docker Compose 2.0+
- Java 17+
- Python 3.11+
- Node.js 18+ (前端开发)

### 本地开发环境

```bash
# 1. 克隆仓库
git clone https://github.com/your-org/smart-wardrobe.git
cd smart-wardrobe

# 2. 启动基础设施（MySQL, Redis）
docker-compose up -d mysql redis

# 3. 启动后端服务（Java）
cd backend/user-service
./mvnw spring-boot:run

# 4. 启动AI服务（Python）
cd ai-services/vision-service
pip install -r requirements.txt
uvicorn app.main:app --reload

# 5. 启动前端（Web）
cd frontend/web
npm install
npm run dev
```

访问 http://localhost:3000 即可看到应用界面。

### 使用Docker Compose一键启动

```bash
docker-compose up -d
```

## 📦 项目结构

```
smart-wardrobe/
├── backend/                 # Java后端服务
│   ├── user-service/
│   ├── wardrobe-service/
│   ├── outfit-service/
│   └── ecommerce-service/
├── ai-services/             # Python AI服务
│   ├── vision-service/
│   ├── recommendation-service/
│   └── feature-service/
├── frontend/                # 前端应用
│   ├── web/
│   ├── ios/
│   └── android/
├── infrastructure/          # 基础设施配置
│   ├── kubernetes/
│   ├── terraform/
│   └── docker/
├── database/                # 数据库脚本
│   └── migrations/
├── docs/                    # 文档
├── TECH_SOLUTION.md         # 技术方案文档
└── README.md
```

## 🎯 开发路线图

### Phase 1: 基础版（1个月）✅
- [x] 用户注册登录
- [x] 衣物上传与管理
- [x] 基于阿里云API的图像识别
- [x] 存量激活推荐模式
- [x] 搭配浏览与收藏

### Phase 2: 商业版（1.5个月）🚧
- [ ] 电商推荐与转化
- [ ] 虚实结合推荐模式
- [ ] 全文搜索与筛选
- [ ] 向量相似搜索
- [ ] 自建识别模型
- [ ] 个性化推荐

### Phase 3: 高级版（2个月）📅
- [ ] 日程场景化推荐
- [ ] 天气感知推荐
- [ ] 每日搭配推送
- [ ] 搭配分享与社交
- [ ] CLIP多模态搜索
- [ ] 风格转换

## 🤝 贡献指南

我们欢迎所有形式的贡献！请阅读 [贡献指南](CONTRIBUTING.md) 了解详情。

### 开发规范

- **代码风格**: Java (Google Style), Python (PEP 8)
- **提交信息**: 遵循 [Conventional Commits](https://www.conventionalcommits.org/)
- **分支策略**: Git Flow
- **Code Review**: 所有PR需至少1人Review

## 📊 性能指标

| 指标 | 目标值 | 当前值 |
|------|--------|--------|
| 响应时间 P95 | < 2s | 1.8s |
| API错误率 | < 0.5% | 0.3% |
| 识别准确率 | > 85% | 88% |
| 推荐采纳率 | > 30% | 35% |
| 系统可用性 | > 99.9% | 99.95% |

## 📄 许可证

本项目采用 [MIT许可证](LICENSE)

## 👥 团队

- **项目负责人**: [@project-lead](https://github.com/project-lead)
- **后端负责人**: [@backend-lead](https://github.com/backend-lead)
- **AI负责人**: [@ai-lead](https://github.com/ai-lead)
- **前端负责人**: [@frontend-lead](https://github.com/frontend-lead)

## 📧 联系我们

- **Email**: tech@smartwardrobe.com
- **官网**: https://smartwardrobe.com
- **Issues**: [GitHub Issues](https://github.com/your-org/smart-wardrobe/issues)

---

**⭐ 如果这个项目对你有帮助，请给我们一个Star！**
