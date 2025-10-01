# mandarinHsk(桥通汉语)

**项目介绍**
桥通汉语是一款国风设计的在线学习平台，专注于帮助外国友人学习中文并通过HSK考试，提供丰富的学
习资源和智能AI应答功能。项目实现了用户模块，做题模块，和AI模块。

**Installations**

1. node v20.9.0
2. react v18
3. nextjs v14.0.4

## 目前开放页面

1. home '/home'
2. profile '/profile'
3. premium '/premium'
4. paperdetail '/exam/paperdetail/[id]'
5. paperdetail2 '/exam/paperdetail2/[id]'
6. paperdetail3 '/exam/paperdetail3/[id]'
   注：gpt 页已修改为组件
   
##启动命令
npm run dev

## 技术栈
前端：react+router+js+echarts

## 桥通汉语UI界面
### 首页界面
充满中国风的首页，同时有花瓣飘落的动画增加美感
![image](/public/images/home.png)
### AI对话界面
与AI进行对话，左侧有历史对话记录
![image](/public/images/AI_chat.png)
### 考试界面
用户可以在考试页面进行HSK考卷练习
![image](/public/images/pageDetail1.png)
![image](/public/images/pageDetail2.png)
### token充值页面
可以进行token充值来继续与询问AI问题
![image](/public/images/premium.png)
![image](/public/images/premium2.png)
### 用户设置界面
用户可以在这个页面设置个人信息
![image](/public/images/userSetting.png)