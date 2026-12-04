# 基于SpringBoot+Vue的校园食堂食品留样与追溯系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校师生与后勤食安监管人员的校园食堂食品留样与追溯平台，针对纸质台账核验难、48小时留样与克重监管滞后、冷链温控预警不及时及食材到餐盘溯源割裂等痛点，将食材批次、档口菜品、双人留样、冷链柜控、合规销毁、食安巡检与师生反馈整合到前后端分离工程中，构建“溯源—留样—温控—销毁—公示”的闭环。

系统采用 Spring Boot 2.7 + MyBatis-Plus + MySQL 与 Vue 3 + TypeScript + Element Plus 架构，通过 JWT 与路由守卫隔离师生/游客（USER）与食安管理员（ADMIN）：师生可穿透查询全链路溯源并提交留样复核；管理端自动校验 125g 克重规范、强拦截未满 48h 提前销毁并联动 0～4℃ 超温告警，配合 ECharts 看板统计合规率，适合作为毕设与课设参考。

## 主要功能模块

- **统一认证与双端分流**：支持师生账号登录注册与游客免登录浏览，基于 JWT 令牌与路由守卫隔离前台阳光餐饮门户与食安监管后台
- **食安首页与快捷溯源**：提供全局追溯码与菜品名称检索、热门标签直达、核心留样制度指标卡、在运冷链柜实时温控公示及在售菜品卡片
- **全链路菜品溯源查询**：输入追溯码、留样编号或菜品名即可四步穿透核验食材采购批次与检疫报告、档口许可证、48h 留样克重及处置与巡检记录
- **留样台账公开检索**：支持按关键词、食堂、餐次与留样状态多维筛选公示台账，提供留样实拍图高清预览并一键跳转对应全链路溯源详情
- **食安反馈与留样复核**：登录师生可关联食堂档口、菜品与留样编号提交投诉建议或留样复核申请并上传现场凭证图，实时跟踪待受理至已办结回复
- **食安公告与个人中心**：按食安通告、留样规范与抽检公示分类检索置顶公告并统计浏览量；师生可在个人中心上传头像、维护院系资料与修改密码
- **食安监管 ECharts 看板**：实时统计累计留样数、克重合规率、留样冷藏中、到期应销毁与待处理反馈 KPI，环形图与柱状图对比留样状态及各食堂执行量
- **食堂基础档案管理**：维护食堂档口编码、许可证号与营业状态，登记食材采购批次与检疫/农残证明，支持菜品多选关联食材批次与过敏原提示
- **留样台账与 48h 状态流转**：留样登记自动生成留样编号与追溯码、推算 48 小时到期时间并占用留样柜格位，查询时自动同步超期记录为到期应销毁并校验 125g 克重
- **冷链柜控与超温告警**：管理留样柜目标温度、双锁方式与格位容量，录入实测温度时自动比对 0.0℃～4.0℃ 安全区间并在超温时触发异常告警状态
- **销毁处置与防提前销毁校验**：支持到期合规销毁、抽检送验与异常封存登记并上传凭证图；提交到期合规销毁时强制校验满 48 小时，成功后自动释放留样柜格位
- **食安巡检与系统治理**：录入日常巡检与留样核查评分及整改措施并联动更新留样柜实测温度，同时支持管理员审核回复反馈、发布公告及启停用户账号

## 技术架构

- **后端**：Spring Boot 2.7 + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E5%B8%88%E7%94%9F%E9%A6%96%E9%A1%B5.png" alt="师生首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E8%8F%9C%E5%93%81%E6%BA%AF%E6%BA%90.png" alt="菜品溯源" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E7%95%99%E6%A0%B7%E5%85%AC%E7%A4%BA.png" alt="留样公示" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E9%A3%9F%E5%AE%89%E5%8F%8D%E9%A6%88.png" alt="食安反馈" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E7%AE%A1%E7%90%86%E5%91%98%E7%9C%8B%E6%9D%BF.png" alt="管理员看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E7%95%99%E6%A0%B7%E5%8F%B0%E8%B4%A6%E7%AE%A1%E7%90%86.png" alt="留样台账管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E7%95%99%E6%A0%B7%E6%9F%9C%E6%8E%A7%E7%AE%A1%E7%90%86.png" alt="留样柜控管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/canteensampletrace/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
