首先而言，我们的直播源来源很广，但真正能在电视上使用的很少。运营商少量的IPTV直播源根本满足不了广大发烧朋友的胃口，有市场必然是有需求。其中不乏github、[恩山无线](https://www.right.com.cn/forum/forum-182-1.html)、[pixman](https://pixman.io/)、[老伙计](https://laoguy.com/)、等各路PHP/Python代理大神的贡献。还有这个老牌的IPTV科普网站：[黑鸟博客](https://guihet.com/)。

![github插图](https://github.com/user-attachments/assets/907ff4f0-dac1-4dca-97c4-85fb1873902b)
![恩山无线插图](https://github.com/user-attachments/assets/e7492d09-9e63-4fbc-a777-eb6d291c5dc0)

其次，可用的播放器是很多。例如：iptvpro、diyp、骆驼壳子、txbox众多分支等...

总结以上两点、不缺源、不缺播放器，差的就是一款既有好的直播源、又可以稳定观看直播源的App，所有收到不少建议，为何不做一款直播APP呢。

我最终放弃了直播App的开发，原因大致有以下几点。

1. 可玩性太差，软件的目标是“可折腾”，一个成熟的App不存在折腾特质，只会让人躺平，生活没有乐趣。
2. 法律风险太大，电视直播是需要明文的许可证才可进行。
3. 市场上做播放器的很多，生态很强，跑路的很多。今天换源，明天换播放器，已经没有信任可言。
4. 方便可节省精力，主打适配主流软件，而不是二次开发。
5. 综合个人对软件生态的积累，做自己擅长的部分。

那么，wtv 是演进过程是怎样的呢？

众所周知，很多网上流传的IPTV都是来自电信、移动、联通、广电等。这些IPTV很大一部分只能在运营商的大局域网当中播放，例如，在联通抓取的直播源到了移动这里就很可能不能播放了，也可能出现卡顿，少部分可以流畅播放。

那么，当一个网上冲浪的网页，拿到别人分享的直播源之后，很可能在自己的局域网当中是无法播放的。

于是，网上出现了一种工具，就是直播流检测工具。当然，wtv最早也是加入这个检测工具的红海家庭，推出了wtv 检测工具。这个名字的来源很简单，来自“watch tv”的缩写，中文名可以叫做：看电视。

到此为止，视频直播源、视频空壳播放软件、视频检测已经齐活了。

对于视频检测软件不是很满意，在很早之前就收到网友的留言，能否在检测完直播流之后，将这些直播流自动分组、生成一个直链，配置到diyp当中就行，最好这个链接是不要变了。

我们知道一个事实，网上搜索来的直播源，名称是千奇百怪。例如：cctv1、cctv-1、CCTV1综合等这些名字，如何在电视上都展示成`CCTV-1综合`这样标准的名字。还有一个，怎么排除那些容易失效的酒店源、看两天就变成广告的直播源、自动将速度快的直播源放到播放列表的前面。

要解决这些问题，并不是一个容易的事情，如何才能有一个万能的东西。**自动搜源、自动检测源、自动排序、自动剔除失效源/广告源**，接下来，就是`wtv server`这个系统要解决的问题。

在某一个阳光不怎么明媚的下午，突然想明白了一些问题。分组、节目名称、乱七八糟的名称，这句话连续想了几遍，迸发出一些思绪来。

计算机语言里面有个伟大的发明，就是正则表达式。对其乱七八糟的字符串，正则表达式处理起来总是游刃有余。于是，**规则引擎**诞生了。规则引擎是这个行当里面一个伟大的进步，规则引擎的大体思路就是利用正则表达式，将乱七八糟的名称映射出真正的名称。以至于在后来，整个wtv的核心都在围绕规则引擎在进行。包括直播源分组、搜索直播源、EPG节目指南、节目图标。

## wtv后台截图

![image](https://github.com/user-attachments/assets/76f1120d-30dd-4895-ae45-34689eb3af47)
![image](https://github.com/user-attachments/assets/77c7e568-b8a2-4197-8a96-a91de72570ba)
![image](https://github.com/user-attachments/assets/037499fc-156e-4a88-8389-4951c8c411aa)
![image](https://github.com/user-attachments/assets/af207328-fefb-4b42-a248-8ce1f9496958)
![image](https://github.com/user-attachments/assets/b3f3d0d2-b09c-448e-9618-51dd373dda40)

## 配合DIYP效果

设置节目接口

![image](https://github.com/user-attachments/assets/c490f526-c089-4775-a38a-8ffe5a95280b)

设置EPG 接口

![image](https://github.com/user-attachments/assets/0733991f-4a67-4218-b0fa-afb31e420284)

展示

![image](https://github.com/user-attachments/assets/049124c4-b695-4ecf-b012-d9bce6bddb46)

![image](https://github.com/user-attachments/assets/3fe22af9-0f12-4a13-96e0-59e24fec1a17)

## 配合TVBOX效果

![image](https://github.com/user-attachments/assets/0db609ce-c2c1-4c95-8d76-02e0ecf7e803)

