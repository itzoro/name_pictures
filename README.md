# 儿童识字小报生成器 🎨

一个基于AI的儿童识字小报生成工具，帮助5-9岁的儿童通过有趣的图文结合方式学习汉字和词汇。

![Preview](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## ✨ 功能特点

- 🔑 **API密钥管理**：安全的本地存储，支持Nano Banana Pro API
- 📚 **智能词汇生成**：根据场景自动生成15-20个适合儿童的词汇
- 🎯 **词汇预览**：可视化展示词汇，支持重新生成
- 🖼️ **AI图像生成**：集成Nano Banana Pro API生成高质量识字小报
- 📥 **便捷下载**：一键下载生成的图片
- 📱 **响应式设计**：完美适配电脑、平板和手机

## 🚀 快速开始

### 在线使用

直接打开 `index.html` 文件即可在浏览器中使用，无需安装任何依赖。

### 获取API密钥

1. 访问 [Nano Banana Pro API Key管理页面](https://kie.ai/api-key)
2. 注册/登录账号
3. 获取您的API密钥
4. 在应用中输入密钥并保存

## 📖 使用指南

### 步骤1：设置API密钥
- 在应用顶部输入您的Nano Banana Pro API密钥
- 点击"保存密钥"按钮

### 步骤2：创建小报内容
- 输入场景主题（如：超市、医院、公园、学校）
- 输入小报标题（如：走进超市、快乐的医院）
- 点击"生成词汇"

### 步骤3：预览和调整词汇
- 查看自动生成的词汇列表
- 可以点击"重新生成词汇"获取不同的组合
- 满意后点击"确认并生成海报"

### 步骤4：生成和下载
- 等待AI生成识字小报（通常需要30-60秒）
- 生成完成后点击"下载图片"保存到本地

## 🎨 支持的场景

应用预设了4个常见场景的完整词汇库：

| 场景 | 核心词汇 | 示例 |
|------|----------|------|
| 🛒 超市 | 收银员、货架、购物车、商品、价格标签 | 苹果、牛奶、面包、蔬菜 |
| 🏥 医院 | 医生、护士、病床、药方、体温计 | 听诊器、针筒、药片、纱布 |
| 🌳 公园 | 小朋友、滑梯、秋千、长椅、垃圾桶 | 气球、风筝、足球、水壶 |
| 🏫 学校 | 老师、学生、黑板、课桌、椅子 | 书本、铅笔、橡皮、尺子 |

对于其他自定义场景，系统会生成通用的儿童词汇。

## 🛠️ 技术实现

### 核心技术栈
- **前端**：纯HTML5 + CSS3 + JavaScript (ES6+)
- **API集成**：Nano Banana Pro 图像生成API
- **存储**：localStorage（本地存储API密钥）

### 项目结构
```
namePictures/
├── index.html              # 主应用文件（包含所有代码）
├── aiDocs/                 # 文档目录
│   ├── prompt.md          # AI提示词模板
│   └── api-nanobranana.md # API文档
├── README.md              # 项目说明文档
└── .claude/               # Claude配置文件
```

### 关键组件

1. **VocabularyGenerator** - 词汇生成器
   - 管理场景词汇库
   - 随机生成词汇组合
   - 支持自定义场景扩展

2. **PromptBuilder** - 提示词构建器
   - 基于prompt.md模板
   - 自动替换变量
   - 生成优化的AI提示词

3. **NanoBananaClient** - API客户端
   - 任务创建和管理
   - 状态轮询
   - 错误处理

## 📝 自定义扩展

### 添加新场景

在 `index.html` 的 `VOCABULARY_DATABASE` 对象中添加新场景：

```javascript
const VOCABULARY_DATABASE = {
    // 现有场景...
    '动物园': {
        core: [
            { chinese: '饲养员', pinyin: 'sì yǎng yuán', category: 'person' },
            { chinese: '猴子', pinyin: 'hóu zi', category: 'person' },
            // 更多词汇...
        ],
        items: [
            { chinese: '香蕉', pinyin: 'xiāng jiāo', category: 'object' },
            // 更多词汇...
        ],
        environment: [
            { chinese: '围栏', pinyin: 'wéi lán', category: 'facility' },
            // 更多词汇...
        ]
    }
};
```

### 自定义提示词模板

修改 `PROMPT_TEMPLATE` 变量来调整生成效果：
- 画风参数
- 布局要求
- 文字样式
- 颜色方案

## 🔒 隐私和安全

- API密钥仅存储在浏览器本地（localStorage）
- 不会上传或分享任何用户数据
- 不会收集个人信息
- 图片生成请求直接发送到Nano Banana Pro API

## ⚠️ 注意事项

1. **API使用限制**
   - 请遵守Nano Banana Pro API的使用条款
   - 注意API调用频率限制
   - 生成大量图片可能产生费用

2. **生成时间**
   - 图片生成需要30-60秒
   - 请耐心等待，不要重复点击
   - 网络状况可能影响生成速度

3. **内容审核**
   - 生成的内容由AI创作
   - 建议教师或家长审核后使用
   - 如有不合适内容，请重新生成

## 🤝 贡献指南

欢迎提交Issue和Pull Request来改进这个项目：

1. Fork 这个仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

- [Nano Banana Pro](https://kie.ai/) - 提供强大的图像生成API
- 所有为儿童教育贡献的开发者和教育工作者

## 📞 联系方式

如果您有任何问题或建议，欢迎：
- 提交 [Issue](https://github.com/yourusername/namePictures/issues)
- 发送邮件至：your-email@example.com

---

⭐ 如果这个项目对您有帮助，请给它一个星标！