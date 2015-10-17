Welcome to the Home-Station wiki!

App name
  Home-Station
Team 
•	Team members
•	Pictures, emails and roles
Scrum的三个角色分配：
  Team members：蒋蓉巧，杜冰，洪艺玲
  ProductOwner: 杜冰，洪艺玲
  ScrumMaster：蒋蓉巧

Short description of the app
•	In good English (not technical)
•	Do not use words such as design, textboxes, screens, pages etc
用户可以查找旅游当地爱心居民提供的房间进行预订，住房后可以分享自己的自己的体验。
Idea Proposal
•	Link
1.What is the name of the app you want to develop? (Tentative name)
  Home-Station
2.What is the app you want to develop? (Description in less than 250 words)
    开发一款找民宿的APP，功能:登录后可通过定位功能找到附近的民宿或目标的位置的民宿情况，用户可以通过查找找到房主与房主沟通交 流，用户住房过后可以通过分享功能发表自己的住房体验，用户也可以设置自己的个人信息。
3.What is your 140-character pitch for this app?

4.What is/are the problem/s you want to solve?
    资金有限的旅行爱好者该如何找到免费的住处。
5.Who are the users you are targeting?
  旅行爱好者。
6.How will this app solve the tackled problem/s? Please provide a vision statement.
  用户可通过该应用程序所提供的功能找到爱心房主提供的民宿。爱心房主是旅游当地的居民，有着良好的人缘关系。旅游爱好者到旅游地，住酒店的费用太高，希望能够节省经费，同时也能体验当地的生活，找民宿的最佳的选择，出门在外，总希望遇到一些好心人，而在这里提供房源的房主就是爱心人士。
7.What are the major features of the app?
 主要功能：根据定位搜索房源；找房主预定民宿，个人住宿体验的分享，个人信息的展示。
8.How is this app unique?
 独一无二算不上，该APP的一些功能跟市面上的app的功能是雷同的，只是开发该应用程序的目标是明确的，具有公益性的。
9.What are the risks associated with the development of this app? Why wouldn’t it be delivered completely, on time and on budget? Identify 4 to 6 risks that are relevant in your case.
 
10.What similar apps exist on the market? (at least 5 apps)
 类似的应用程序有【去哪儿】，【艺龙】，【携程】，【airbnb】，【爱旅途】，这些应用程序主要功能是找房，需要支付。

Product Backlog
•	Link to the issues labelled by ‘Product Backlog’
Backlog item
 作为旅游者，我想了解当地的可借出的民宿条件。
  作为旅游爱好者，我想在旅游目的地预定一间民宿。
  作为借宿者，我想在入住之前和房主交流沟通，加强了解对方。
  作为借宿的旅游者，我想分享我的住房体验。
  作为房主，我想了解借宿者的个人情况。
  作为房主，我想及时管理处理我的房间信息。

Architecture &Design
•	Links to all the architecture and design artifacts. Initial design and iterations on the designs should be present
Content
•	Link to the content (questionnaire, pictures, links etc…)
•	This may be in GitHub issues and labelled as Content
•	We need to have access to all the content in one click!
Scrums
•	Organized in inverse chronological order with the names of the developer who submitted the scrum and the date it was submitted
•	Sprint 1
•	Spring 2
•	Sprint 3
Sprint Planning
My Sprint Goal
  There are six ser stories.  The list of user stories as follows:
  作为旅游者，我想了解当地的可借出的民宿条件。
  作为旅游爱好者，我想在旅游目的地预定一间民宿。
  作为借宿者，我想在入住之前和房主交流沟通，加强了解对方。
  作为借宿的旅游者，我想分享我的住房体验。
  作为房主，我想了解借宿者的个人情况。
  作为房主，我想及时管理处理我的房间信息。
  Label each story of the Product Backlog with the Sprint 2 label
  首页lable:旅游用户者一登录就进入首页，首页上列举着各种民宿的图文介绍信息,用户可了解当地的可借出的民宿条件。
  发现lable:旅游用户通过定位搜索民宿找到房主，可跟房主进行交流，并确定预定。
  分享lable：借宿者可以通过发表图片、文章信息来分享自己的住房体验。
  信息lable:借宿者和欲借宿者，借宿者和房主，房主和欲借宿者之间可以添加对方为好友后进行交流。
  我的lable:用户可设置自己的个人信息。房主还可以通过个人信息来管理自己的房源借出情况，是未借出状态还是已借出状态，包括借出时 间
Tasks
Decompose each User Story into tasks 每个用户的故事分解成任务
         作为旅游者，我想了解当地的可借出的民宿条件。task：房主用户在个人设置《我的房源》中填写房间的信息，任务是连接数据库实现信息的填写，图片的上传。
       作为旅游爱好者，我想在旅游目的地预定一间民宿。task：连网定位功能，实现搜索。
      作为借宿者，我想在入住之前和房主交流沟通，加强了解对方。task：好友之间信息聊天，要实现数据库的连接，信息的编写可实现发送。
作为借宿的旅游者，我想分享我的住房体验。task：发文发图，也是涉及到数据库，连网。
  作为房主，我想了解借宿者的个人情况。task：信息填写，用数据库来实现。
  作为房主，我想及时管理处理我的房间信息。task：信息填写，用数据库来实现。
Assign each task to a team member向团队成员分配每项任务
 蒋蓉巧：做出全部界面，初步有10个界面。
      杜冰：数据库的连接，做出各种表来提供给信息的填写。
     洪艺玲：做出连网功能，可定位搜索，发表文章。
Estimate the amount of time for each task每个任务的时间估计量
 界面：2周
 数据库：4周
 连网：2周
Plan for work minimum 计划工作时间
蒋蓉巧：一周时间内设计出界面和学习Android开发的界面布局的各种方法，第二周要开始写代码实现，测试做出来的初步按APP。

…

Demo & Retrospectives
•	Organized in inverse chronological order 
•	Demo & Retrospectives 3
•	Demo & Retrospectives 2
•	Demo & Retrospectives 1
•	…
Testing
•	Link to bug reports organized by sprint
o	Sprint 1
o	Sprint 2
o	Sprint 2
o	…
•	Reports on testing
Process description
•	Reflection on the process used during the project (to be done at the end of the semester)
Communications
•	Description of all the team communication (chats, face-to-face meetings, SMS, social networks…) 
Calendar 
•	Link
Tools
•	List of tools for the project organized by Project Management, Technical and Communications tools
•	List all the tools

NB: 
•	The organization of the wiki is important
•	The English is important
•	The form is important. It must be easy for the reader to go through all the material
•	Create pages if necessary to make the documentation easier to read
•	Please do not use long urls. Use short urls
•	The organization of the wiki can be changed but all the components must be available
•	The size of the images on the wiki must be adapted



 
