# 天津大学CSAPP复习网页

面向天津大学《计算机系统基础（一）、（二）》的非官方学生复习工具。考试范围以当学期教师通知为准。

## 直接使用

在 GitHub 点击 **Code → Download ZIP**，解压后用 Chrome 或 Edge 打开 [index.html](index.html)。也可以单独下载该文件的原始版本。无需注册或安装依赖，离线即可做题，打开外部实验链接需要联网。学习记录仅保存在本地浏览器，请勿上传个人备份。

首页点击“按课堂重点练习”，切换基础一或基础二。先做一组题，简答对照评分点自评。回首页时优先提示重练，再推荐未完成题目。按每道题最近一次的结果统计，不能用这个数字预测成绩。

旧网站、文件版和不同端口的网站可能使用不同的浏览器存储。需要迁移时，先在原版设置中导出 JSON，备份新版后再导入。建议先完成正在进行的旧版考试。新版几套模拟卷调整了部分题目，旧报告按旧作答记录理解。避免直接清除浏览器数据。

## 内容依据

两份课堂录音整理并列第一，按课程分别使用。下一层依次是课件、教学实验、往年题、教材。没有按来源虚构百分比。基础一第二至七章对应网站 13、2、3、4、6、7，第一章绪论不进训练。基础二第 8–12 章按每章一道简答模拟，只练单选、填空、简答。题型比例、时长与分数是练习设置。普通自由题库仍保留多选和判断。星号内容只需识别概念，录音不明确处不据此扩大排除范围。

| 课堂资料 | 训练入口 |
| --- | --- |
| 计算机系统课程期末复习重点整理.docx | 工具、整数浮点、机器级表示、流水线、存储层次、链接 |
| 计算机系统基础2划重点.md | 地址翻译、fork、Socket、线程、I/O、分配器 |
| 25 份课件 | 卡片标注文件序号及重点页段，按 PDF 页面顺序。地址翻译第 22 页的 0x03D4 用于逐级查表练习 |
| https://gitee.com/tjuics | lab2 位操作、lab3 调试、proxylab 代理与并发。Shell 和 malloc 结合本地实验说明。未逐项核验全部远端仓库 |
| 往年卷 | 第 6–8 题汇编与符号分类用作问法参考。旧版 x86-32 不覆盖本次的 x86-64 约定 |
| CS:APP | 站内 13 章含补充工具章，保留精讲、公式、旧卷供查阅 |

本次新增 8 道填空与 1 道工具简答，更新 5 套精准卷，保留 9 套归档卷。专项题 248 道，其中 164 道核心。12 组课堂训练从已有和新增试题中选取，包含部分模考简答，想保留首次模考体验可先做卷。未接入智慧树，未逐题重审全书归档内容。

## 源码与运行

下载并解压 [tju-csapp-review-source.zip](tju-csapp-review-source.zip)，其中包含完整源码、测试及 docs 目录。

安装 Node.js 24 和 npm。在解压目录运行 npm ci，之后 npm run dev，按终端地址访问。npm test 运行测试，npm run build 构建 dist，npm run preview 预览。构建后使用 Python 3 执行 python scripts/offline.py docs/index.html 可生成离线版。浏览器验收可设置 PLAYWRIGHT_CHROMIUM_EXECUTABLE 指向 Chrome，执行 node scripts/roadmap.mjs docs/index.html。其他页面验收需要预先启动网站，设置 UI_BASE_URL 后运行 npm run test:ui-2026。

- src/data/lessons.ts 定义每组训练的来源、章号、题目顺序。
- src/data/syllabus.json 保存题目范围与判定理由。questions、chapters、summaries 保存题库、精讲和总结。exams.json 定义试卷。
- src/components/Roadmap.tsx 与 src/pages/PracticePage.tsx 负责课程切换、组题、自评和重练。
- src/lib 与 src/store 负责判分、进度、备份与恢复。
- tests 与 scripts 保存测试和离线构建工具。源码包不含依赖目录、原始课程资料或历史题库生成脚本。

## GitHub Pages

在 Settings → Pages 选择从 main 分支的根目录发布。单文件版采用哈希路由。修改源码后请重新构建并提交 docs/index.html。

欢迎提交 Issue，注明题号、推导和预期结果。请勿附带个人信息或未公开教学资料。

