许可证
本项目仅用于学习交流，遵循 MIT License。
联系方式
邮箱：1272538377@qq.com 联系人：孟润泽
项目地址：https://github.com/Meng666-gif/Dormitory-Management-System.git
致谢
感谢天津天狮学院计算机学院老师的指导，以及所有为项目提供帮助的同学。
开发与部署建议
开发建议
后端开发：遵循RESTful规范，接口统一返回格式
前端开发：组件化开发，避免代码冗余
代码规范：使用阿里巴巴Java开发手册，ESLint规范前端代码
版本控制：每次完成功能模块后及时commit，写清晰的提交信息
生产环境部署
后端：打包成jar文件，使用Docker部署
前端：build后生成dist文件夹，部署到Nginx
数据库：定期备份，开启binlog日志
 贡献指南
欢迎提交Issue和Pull Request来完善项目！
Fork 本仓库
创建特性分支 (git checkout -b feature/AmazingFeature)
提交更改 (git commit -m 'Add some AmazingFeature')
推送到分支 (git push origin feature/AmazingFeature)
开启 Pull Request
后端技术
框架：Spring Boot 2.7.x
数据库：MySQL 8.0
缓存：Redis 6.x
持久层：MyBatis Plus
安全：Spring Security + JWT
API文档：Swagger
构建工具：Maven
前端技术
框架：Vue.js 2.6.x / Vue 3.x
UI组件：Element UI / Element Plus
路由：Vue Router
状态管理：Vuex / Pinia
HTTP请求：Axios
构建工具：Webpack / Vite
开发环境
JDK：11 或更高
Node.js：14.x 或更高
IDE：IntelliJ IDEA + VS Code
✨ 核心功能模块
1. 学生住宿管理
学生信息录入与批量导入
宿舍分配与调寝管理
住宿历史记录查询
床位可视化展示
2. 报修维修系统
在线报修申请（支持图片上传）
工单自动派单与状态跟踪
维修评价与反馈
报修数据统计分析
3. 访客登记管理
访客线上预约与审批
进出门禁扫码登记
访客记录查询与统计
黑名单管理
4. 卫生检查评比
检查标准自定义配置
移动端扫码打分
卫生成绩排名公示
历史数据趋势分析
5. 系统权限管理
基于RBAC的多角色权限控制
管理员、辅导员、学生三端分离
操作日志审计
6. 数据统计报表
住宿率统计（楼栋/楼层/房间维度）
报修类型分布分析
访客来源地统计
导出Excel报表


后端启动步骤
# 1. 进入后端目录
cd backend

# 2. 配置数据库
# 修改 src/main/resources/application.yml
# 填写你的MySQL和Redis连接信息
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/dormitory_system?useSSL=false&serverTimezone=UTC
    username: root
    password: your_password
  redis:
    host: localhost
    port: 6379

# 3. 导入数据库
# 执行 docs/sql/dormitory_system.sql

# 4. 运行项目
mvn clean install
java -jar target/dormitory-system-1.0.0.jar
前端启动步骤
# 1. 进入前端目录
cd frontend

# 2. 安装依赖
npm install

# 3. 配置API地址
# 修改 src/api/config.js
export const baseURL = 'http://localhost:8080/api'

# 4. 启动开发服务器
npm run serve

# 5. 打包生产环境
npm run build使用说明
初始账号
管理员：admin / 123456
测试学生：student001 / 123456
辅导员：counselor001 / 123456
登录地址
前端页面：http://localhost:8081
Swagger文档：http://localhost:8080/swagger-ui.html

 
