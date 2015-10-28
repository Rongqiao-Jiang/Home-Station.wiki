# Welcome to the Home-Station wiki!

## App name: Home-Station

## Team  
Team members：蒋蓉巧，杜冰，洪艺玲
ProductOwner: 杜冰，洪艺玲
ScrumMaster：蒋蓉巧  

## Short description of the app  
用户可以查找旅游当地爱心居民提供的房间进行预订，住房后可以分享自己的自己的体验。

## Idea Proposal
http://yun.baidu.com/share/link?shareid=3960568991&uk=1245470059

## Product Backlog
 1.作为借宿者，我想了解当地的可借出的民宿条件。
  任务一：借宿者登录进入首页，首页上列举着各种民宿的图文介绍信息,用户可了解当地的可借出的民宿的地址，房东联系方式。
  任务二：可在搜索界面上输入房主的联系方式，或者房源地址，
  任务三：可通过定位搜索。
 2.作为借宿者，我想在旅游目的地预定一间民宿。
  任务四：在信息界面上可以输入房主的联系方式查找房主，进入聊天界面，直接和房主进行预订。
 3.作为借宿者，我想分享我的住房体验。
  任务五：实现拍照功能分享图片。
 4.作为房主，我想了解借宿者的个人情况。
  任务六：个人设置中可填写个人信息包括联系方式，住址。
 5.作为房主，我想及时管理处理我的房间信息。
  任务七：房主用户在个人设置《我的房源》中填写房间的信息

## Architecture &Design
http://yun.baidu.com/share/link?shareid=3990337909&uk=1245470059

## Content
http://pan.baidu.com/s/1mgInsy0

## Sprint Planning and Tasks
  任务一：借宿者登录进入首页，首页上列举着各种民宿的图文介绍信息,用户可了解当地的可借出的民宿的地址，房东联系方式。
(需要做出登录，注册，首页三个界面，实现数据库写入地址、联系方式，图片的插入）
  任务二：可在搜索界面上输入房主的联系方式，或者房源地址，
（需要做出搜索一个界面，连接数据库输入信息）
  任务三：可通过定位搜索。
  任务四：在信息界面上可以输入房主的联系方式查找房主，进入聊天界面，直接和房主进行预订。
（需要做出聊天界面一个，还有数据库输入联系方式）
  任务五：实现拍照功能分享图片。
（需要做出一个分享界面，代码实现拍照功能）
  任务六：个人设置中可填写个人信息包括联系方式，住址。
（需要做出一个个人设置的界面，连接数据库实现填写信息）
  任务七：房主用户在个人设置《我的房源》中填写房间的信息
（通过数据库填写信息）

## Assign each task to a team member向团队成员分配每项任务
 蒋蓉巧：负责做出全部界面
完成任务一，做出注册界面，登录界面，首页的界面；
完成任务二和三，做出搜索界面；
完成任务四，做出聊天界面；
完成任务五，做出分享界面，实现拍照功能；
完成任务六和七，做出个人设置界面。
 杜冰：数据库的连接，做出各种表来提供给信息的填写。
完成任务一，理清思路，需要哪些数据库，构思数据库的表；
完成任务二，做出用户注册和登录的表，实现数据库的连接；
完成任务三和四，做出房源搜索中的周围房屋的表，用手机定位功能来实现定位来查找；
完成任务五和六，个人设置里的界面修改，做出我的收藏里的表，实现数据库的连接，以及添加头像功能；
完成任务七，把整体界面稍微做了修改，以及数据库的调试修改；
 洪艺玲：做出连网功能，可定位搜索，发表文章。

## Estimate the amount of time for each task每个任务的时间估计量
 界面：8周
 数据库：8周
 连网：8周

## Plan for work minimum 计划工作时间
蒋蓉巧：每周完成一个任务。
杜冰：简单的任务一周来完成，复杂的要两周。

## Scrum meetings
 1.what did I accomplished since the last scrume?
 2.What will I do until next scrume?
 3.What obstacle are impeding my progess?
第一次scrum meeting（9月17）第二周
  蒋蓉巧：
  1. 第一周做了需求分析，界面设计。
  2. 下次meeting之前需要编写代码完成任务一，做出注册，登录，首页的界面。
  杜冰：
  1.做了初步的各版块间的功能所在。
  2.查找有关数据库的知识，APP里面需要的数据库很多。
  3.没有了解数据库的知识，不会代码的打写。
第二次scrum meeting（9月24）第三周
  蒋蓉巧：
  1.第二周完成了任务一，做出注册，登录和首页三个界面。
  2.下次meeting之前需要完成任务二三，做出搜索界面。
  3. 一些控件不会用，导致作出来的界面不好看。
  杜冰：
  1.做了用户注册和登录的表，完成了一个数据库的连接。
  2.继续完成下一个数据库的连接，定位搜索。
  3.在注册中，不知道用本地数据库连接还是连接服务器端口。
第三次scrum meeting（10月8）第五周
  蒋蓉巧：
  1.第三、四周完成了任务二三，做出搜索界面。
  2.下次meeting之前需要完成任务四，做出信息界面和聊天界面。
  3. 一些控件不会用，导致作出来的界面不好看。
  杜冰：
  1.做了GPS定位的功能实现
  2.将GPS功能成功导入到所做出的界面里面，实现其功能，要与手机里面的定位系统所连接在一起
  3.不知道如何将此功能与手机里面的定位功能融合在一起，另外还要实现数据库的连接
第四次scrum meeting（10月15）第六周
  蒋蓉巧：
  1.第五周完成了任务四，做出了信息界面和聊天界面两个。
  2.下次meeting之前需要完成任务五，做出分享界面和实现拍照功能。
  3. 一些控件不会用，导致作出来的界面不好看。
杜冰：
  1.把个人设置里的界面做了修改以及设计了我的收藏里的表跟数据库的连接。
  2.下周前完成整个APP里所需要的数据库的连接。
  3.在设计构造表的时候逻辑不太清晰。
第五次scrum meeting（10月22）第七周
  蒋蓉巧：
  1.第六周完成了任务五，做出了做出分享界面和实现拍照功能。
  2.下次meeting之前需要完成任务六七，做出个人设置界面。
  3. 一些控件不会用，导致作出来的界面不好看。
 杜冰：
  1.大致把APP里所需要的数据库的连接弄好了。
  2.调试好，发现其所存在的错误。
  3.不怎么会使用调试。
第六次scrum meeting（10月30）第八周
 蒋蓉巧
1.完成了任务六七，做出了个人界面，根据老师的检查和建议，完善界面，让界面更美观。
3.到今天截止，与原先所定下的任务计划相比，完成了百分之八十，有一个聊天的界面代码写了，但跳转不了，显示不出来，这个问题一直解决不了。

## Demo & Retrospectives
•	Organized in inverse chronological order 
•	Demo & Retrospectives 3
•	Demo & Retrospectives 2
•	Demo & Retrospectives 1
•	…

## Codes Frame
一个界面一个Activity

## Testing
http://pan.baidu.com/s/1i3B7JSD  (任务一测试)
http://pan.baidu.com/s/1kTGn655  (任务二三测试)
http://pan.baidu.com/s/1pJsyJHp  (任务四测试)
http://pan.baidu.com/s/1dDFJKXV  (任务五测试)
http://pan.baidu.com/s/1jGvqK0Q  (任务六七测试)
APP：Home-Station的全面测试：
http://pan.baidu.com/s/1qWkp8ZU

## Process description
 点击进入APP，进入主页面，若是新用户，首先要进行用户注册，注册名、密码不能为空，注册成功之后会有文字提醒，“恭喜你，注册成功”。
 按确定键之后来到登录界面，使用注册过的用户名、密码登录，进入搜素民宿的首页面。按计划首页面应该连接数据库，可实现输入地址来搜索民宿，但做出首页面的效果是只能显示固定的信息，输入相关信息来搜索民宿这一块做得不好。
 点击APP底下的搜索功能图标，跳到搜索界面，点击界面中的定位搜索，调用手机内的定位功能，可以搜索附近的民宿。
 点击APP底下的分享功能图标，来到分享界面，点击拍照按钮，调用手机的摄像头可以实现拍照功能。
 点击APP底下的信息功能图标，按计划应该可以输入房主的联系方式或者姓名可以搜索房主，但是没能实现数据库的连接，只是跳转到罗列了一些用户的姓名和头像的界面，点击头像，也不能跳到聊天界面，这是界面之间的跳转问题没有解决。
 点击APP底下的个人功能图标，界面内有“我的房源”“设置”按钮，原本应该连接数据库来实现填写描述信息，但没能实现。
 对于使用的整个过程，如果使用者不是搜索当下所在地方的民宿，就无法搜索到房源，使用者不能通过信息搜索的功能来找到民宿，搜索功能欠缺，不好用。

## Communications
面对面讨论解决问题，微信讨论，邮箱传文件文档图片。

## Tools
eclipse，github,毕博平台，百度，手机

## NB: 
•	The organization of the wiki is important
•	The English is important
•	The form is important. It must be easy for the reader to go through all the material
•	Create pages if necessary to make the documentation easier to read
•	Please do not use long urls. Use short urls
•	The organization of the wiki can be changed but all the components must be available
•	The size of the images on the wiki must be adapted



 