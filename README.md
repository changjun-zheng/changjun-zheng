<div align="center">

<!-- Animated Header (Typing Mode from awesome-github-profile-readme) -->
<a href="https://github.com/changjun-zheng">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3200&pause=1000&color=2F81F7&center=true&vCenter=true&multiline=true&repeat=true&width=720&height=85&lines=Hi%2C+I'm+Changjun+Zheng+(%E5%B0%8F%E5%B0%8F%E6%94%BE%E8%88%9F)+%F0%9F%91%8B;Java+Backend+%C3%97+AI+Agent+Engineering+%7C+%E7%94%A8+Java+%E6%8A%8A+Agent+%E8%B7%91%E8%B5%B7%E6%9D%A5" alt="Typing SVG" />
</a>

<p>
  <strong>2028 届软件工程本科生 · Java 后端开发 × AI Agent 落地实践者</strong><br/>
  <sub>不吹不编，用代码、实验与真实踩坑验证每一条技术结论 · 每天进步一点点</sub>
</p>

<!-- Social & Profile Badges -->
<p>
  <a href="https://blog.csdn.net/UnmooredBoat" target="_blank">
    <img src="https://img.shields.io/badge/CSDN-%E5%B0%8F%E5%B0%8F%E6%94%BE%E8%88%9F-FC5531?style=for-the-badge&logo=bookstack&logoColor=white" alt="CSDN Blog" />
  </a>
  <a href="https://github.com/changjun-zheng?tab=repositories" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Projects" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=changjun-zheng&label=PROFILE+VIEWS&color=2F81F7&style=for-the-badge" alt="Profile Views" />
  <!-- 如需展示邮箱 / 掘金 / 个人站点，取消下方注释并替换链接即可 -->
  <!--
  <a href="mailto:your-email@example.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  -->
</p>

</div>

---

## 👨‍💻 About Me

```java
public class ChangjunZheng {
    String role      = "Java Backend Developer & AI Agent Builder";
    String education = "B.E. in Software Engineering (Class of 2028), Chongqing";
    String focus[]   = { "Java 21 / Spring Boot", "RAG & AI Agent (Spring AI / LangChain4j)", "DDD & ArchGuard" };
    String building  = "JobPilot (RAG/Agent Copilot) & 360+ Notes Local Vector KB";
    String principle = "Verify everything with runnable code and reproducible experiments.";
}
```

- 🔭 **当前深耕**：以 **Java 21 + Spring 生态** 为主线，探索 **AI Agent / RAG 在 Java 后端的工程化落地**（Spring AI、LangChain4j、MCP、Ollama、Chroma）。
- 🧱 **工程习惯**：偏好清晰的分层与可验证的架构约束（DDD 四层 + ArchUnit 守护测试 + CI 检查），坚持源码研读与最小可复现实验。
- 📚 **知识沉淀**：持续维护 **360+ 篇** Obsidian 技术知识库（覆盖 Java 基础、Spring、数据库中间件、微服务与 AI Agent），并自建了基于 **Chroma + Ollama (`bge-m3`)** 的本地向量检索与增量索引流水线。
- ✍️ **技术输出**：在 [CSDN · 小小放舟](https://blog.csdn.net/UnmooredBoat) 记录 Java 后端源码实验、并发与事务边界分析以及 AI 工程踩坑实录。

---

## 🚀 Featured Projects

| 项目 | 定位与核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| **[JobPilot](https://github.com/changjun-zheng/JobPilot)** | 面向求职流程的 AI Copilot 后端。已跑通 **RAG 最小闭环**（文档导入 → 切分 → 向量化 → 检索 → 引用问答 → 关键词降级），并在仓库内置架构边界静态检查脚本与 Git Hook。 | `Java 21` `Spring Boot 4` `Spring AI 2` `Ollama` `Chroma` `MyBatis-Plus` `MySQL` `Redis` |
| **[Campus-Link](https://github.com/changjun-zheng/Campus-Link)** | 面向计算机专业学生的垂直技术交流论坛。按企业研发流程文档化推进，采用 **模块化单体 + DDD 四层架构**，通过 **ArchUnit 守护测试** 强制校验分层与权限边界，支持 MySQL ngram 中文全文检索与内容治理闭环。 | `Java 21` `Spring Boot 4` `MySQL 8` `Redis 7` `Vue 3` `TypeScript` `ArchUnit` |
| **[SpruceMall](https://github.com/changjun-zheng/SpruceMall)** | B2C 线上零售与经营管理平台后端（多模块聚合）。实现管理端/用户端双域 JWT 认证、Redis 缓存一致性、订单状态机与超时调度、WebSocket 实时推送、AOP 公共字段自动填充及 Spring AI 接入。 | `Java 21` `Spring Boot 3` `MyBatis` `Redis` `Spring AI` `WebSocket` `OSS` |
| **[hailang-study-automation](https://github.com/changjun-zheng/hailang-study-automation)** | 零依赖 Node.js CDP + 油猴面板自动化辅助工具，附平台进度记账机制实测分析。 | `JavaScript` `Node.js` `CDP` `Tampermonkey` |

---

## 🌱 Open Source Contributions

持续参与开源社区的文档修正、边界 Bug 修复与跨平台（Windows）兼容性改进：

- **[langchain4j/langchain4j#6470](https://github.com/langchain4j/langchain4j/pull/6470)** — 修正 Chroma 文档连接地址（`127.0.0.1` 替代 `localhost`），避免 Windows 双栈环境下的连接失败问题。
- **[dromara/Sa-Token#997](https://github.com/dromara/Sa-Token/pull/997)** — 修复 SSO 模式 2 示例在配置 `context-path` 时链接与重定向路径丢失的问题。
- **[nageoffer/ragent#173](https://github.com/nageoffer/ragent/pull/173)** — 修复意图树单节点删除时未拒绝仍存在子节点父节点的边界缺陷。
- **[RMvdesi/obsidian-prism#241](https://github.com/RMvdesi/obsidian-prism/pull/241)** & **[#385](https://github.com/RMvdesi/obsidian-prism/pull/385)** — 修复 Windows 非 UTF-8 控制台编码探测问题，并限制测试并发度解决 Windows 安装器 E2E 偶发抖动。

---

## 🛠️ Tech Stack

### Backend & JVM
<p>
  <img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Cloud" />
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/MyBatis--Plus-2B3A42?style=flat-square" alt="MyBatis-Plus" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven" />
</p>

### AI Agent & RAG
<p>
  <img src="https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring AI" />
  <img src="https://img.shields.io/badge/LangChain4j-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain4j" />
  <img src="https://img.shields.io/badge/MCP-111111?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Chroma-FF6F00?style=flat-square" alt="Chroma" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
</p>

### Database, Middleware & Infra
<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" alt="Elasticsearch" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" alt="RabbitMQ" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

---

## ✍️ Selected Technical Writing

基于 Java 21 / Spring 6 独立实验验证的源码与原理笔记（持续更新中）：

- 📖 [Spring 循环依赖：三级缓存与提前暴露边界](https://blog.csdn.net/UnmooredBoat/article/details/172030807) — 覆盖单例 setter、构造器、prototype、AOP 与 `@Lazy` 五组独立实验
- 📖 [ThreadLocal 用户上下文：线程复用与清理边界](https://blog.csdn.net/UnmooredBoat/article/details/172003947) — 基于单线程池实验验证上下文污染与清理时机

---

## 📊 GitHub Analytics

<div align="center">

<a href="https://github.com/changjun-zheng">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=changjun-zheng&show_icons=true&hide_border=true&theme=transparent&title_color=2F81F7&icon_color=2F81F7&text_color=7D8590" alt="GitHub Stats" />
</a>
<a href="https://github.com/changjun-zheng">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=changjun-zheng&layout=compact&hide_border=true&theme=transparent&title_color=2F81F7&text_color=7D8590" alt="Top Languages" />
</a>

<br/>

<a href="https://github.com/changjun-zheng">
  <img src="https://streak-stats.demolab.com?user=changjun-zheng&theme=transparent&hide_border=true&ring=2F81F7&fire=2F81F7&currStreakLabel=2F81F7&sideLabels=7D8590&dates=7D8590&currStreakNum=2F81F7&sideNums=2F81F7" alt="GitHub Streak" />
</a>

</div>

---

<div align="center">
  <sub>⭐️ Thanks for visiting! Feel free to open an issue or reach out if you're also exploring <b>Java × AI Agent</b>.</sub>
</div>
