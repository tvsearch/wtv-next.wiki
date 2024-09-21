Welcome to the wtv-next wiki!

# 下载地址

[https://github.com/tvsearch/wtv-next/releases](https://github.com/tvsearch/wtv-next/releases)

# wtv-next 运行原理图

![image](https://github.com/user-attachments/assets/e4cd9950-5423-4c05-a60a-b5313c17ab87)

# 规则引擎规则

- group 表示分组，后边井号分割的名字表示，将来需要在电视上展示的名称
- name 表示节目更正名称，冒号前面是将来需要在电视上展示的名称，井号部分是搜集来的源可能出现的名称。尽可能需要准确填写，也支持一定范围内的模糊匹配。例如：河北卫视，可以匹配到河北卫视HD、河北卫视超高清，等。

示例如下，可根据具体要求修改

```
group:
  央视台: CCTV-1综合#CCTV-2财经#CCTV-3综艺#CCTV-4中文国际#CCTV-5体育#CCTV-6电影#CCTV-7国防军事#CCTV-8电视剧#CCTV-9纪录#CCTV-10科教#CCTV-11戏曲#CCTV-12社会与法#CCTV-13新闻#CCTV-14少儿#CCTV-15音乐#CCTV-16奥林匹克#CCTV-17农业农村#CCTV-4中文国际美洲#CCTV-4中文国际欧洲#CCTV-4K超高清#CCTV-8K超高清#CCTV-怀旧剧场#CCTV-第一剧场#CCTV-风云剧场#CCTV-风云音乐#CCTV-风云足球#CCTV-兵器科技#CCTV-世界地理#CCTV-女性时尚#CCTV-央视台球#CCTV-电视指南#CCTV-高尔夫网球#CCTV-央视文化精品#CCTV-央视文化精品#CCTV-卫生健康#CCTV-百姓健康#CCTV-发现之旅#CCTV-中学生#CCTV-中学生#CCTV-老故事
  数字频道: CHC动作电影#CHC家庭影院#CHC高清电影
  教育频道: CETV1#CETV2#CETV3#CETV4
  卫视频道: 北京卫视#天津卫视#河北卫视#河南卫视#山东卫视#山东教育卫视#山西卫视#四川卫视#康巴卫视#重庆卫视#贵州卫视#云南卫视#江苏卫视#东方卫视#浙江卫视#江西卫视#安徽卫视#东南卫视#海峡卫视#厦门卫视#湖南卫视#湖北卫视#广东卫视#深圳卫视#大湾区卫视#广西卫视#黑龙江卫视#吉林卫视#延边卫视#辽宁卫视#内蒙古卫视#海南卫视#三沙卫视#陕西卫视#农林卫视#宁夏卫视#甘肃卫视#青海卫视#安多卫视#新疆卫视#兵团卫视#西藏卫视
name:
  CCTV-1综合: CCTV1#CCTV-1
  CCTV-2财经: CCTV2#CCTV-2
  CCTV-4中文国际: CCTV4#CCTV-4
  CCTV-4中文国际美洲: CCTV4美洲#CCTV4中文国际美洲
  CCTV-4中文国际欧洲: CCTV4欧洲#CCTV-4欧洲#CCTV4中文国际欧洲#CCTV4中文国际欧洲
  CCTV-5体育: CCTV5#CCTV-5
  CCTV-6电影: CCTV6#CCTV-6
  CCTV-7国防军事: CCTV7#CCTV-7
  CCTV-8电视剧: CCTV8#CCTV-8
  CCTV-9纪录: CCTV9#CCTV-9
  CCTV-10科教: CCTV10#CCTV-10
  CCTV-11戏曲: CCTV11#CCTV-11
  CCTV-12社会与法: CCTV12#CCTV-12
  CCTV-13新闻: CCTV13#CCTV-13
  CCTV-14少儿: CCTV14#CCTV-14
  CCTV-15音乐: CCTV15#CCTV-15
  CCTV-16奥林匹克: CCTV16#CCTV-16
  CCTV-17农业农村: CCTV17#CCTV-17
  CCTV-4K超高清: CCTV4K#CCTV-4K
  CCTV-8K超高清: CCTV8K#CCTV-8K
  CCTV-怀旧剧场: 怀旧剧场#CCTV怀旧剧场#CCTV-怀旧剧场
  CCTV-第一剧场: 第一剧场#CCTV第一剧场#CCTV-第一剧场
  CCTV-风云剧场: 风云剧场#CCTV风云剧场#CCTV-风云剧
  CCTV-风云音乐: 风云音乐#CCTV风云音乐#CCTV-风云音乐
  CCTV-风云足球: 风云足球#CCTV风云足球#CCTV-风云足球
  CCTV-兵器科技: 兵器科技#CCTV兵器科技#CCTV-兵器科技
  CCTV-世界地理: 世界地理#CCTV世界地理#CCTV-世界地理
  CCTV-女性时尚: 女性时尚#CCTV女性时尚#CCTV-女性时尚
  CCTV-央视台球: 央视台球#CCTV央视台球#CCTV-央视台球
  CCTV-电视指南: 电视指南#CCTV电视指南#CCTV-电视指南
  CCTV-高尔夫网球: 高尔夫网球#CCTV高尔夫网球#CCTV-高尔夫网球
  CCTV-央视文化精品: 央视文化精品#CCTV央视文化精品#CCTV-央视文化精品
  CCTV-卫生健康: 卫生健康#CCTV卫生健康#CCTV-卫生健康
  CCTV-百姓健康: 百姓健康#CHTV百姓健康#CHTV百姓健康频道#百姓健康频道
  CCTV-发现之旅: 发现之旅#CCTV发现之旅#CCTV-发现之旅
  CCTV-中学生: 中学生#CCTV中学生#CCTV-中学生#中央新影中学生
  CCTV-老故事: 老故事#CCTV老故事#CCTV-老故事#中央新影老故事
  CHC动作电影: CHC动作电影#动作电影
  CHC家庭影院: CHC家庭影院#家庭影院
  CHC高清电影: CHC高清电影#高清电影
  CETV1: CETV1#CETV-1#中国教育1#中国教育-1
  CETV2: CETV2#CETV-2#中国教育2#中国教育-2
  CETV3: CETV3#CETV-3#中国教育3#中国教育-3
  CETV4: CETV4#CETV-4#中国教育4#中国教育-4
  北京卫视: 北京卫视
  天津卫视: 天津卫视
  河北卫视: 河北卫视
  河南卫视: 河南卫视
  山东卫视: 山东卫视
  山东教育卫视: 山东教育卫视
  山西卫视: 山西卫视
  四川卫视: 四川卫视
  康巴卫视: 康巴卫视
  重庆卫视: 重庆卫视
  贵州卫视: 贵州卫视
  云南卫视: 云南卫视
  江苏卫视: 江苏卫视
  东方卫视: 东方卫视
  浙江卫视: 浙江卫视
  江西卫视: 江西卫视
  安徽卫视: 安徽卫视
  东南卫视: 东南卫视
  海峡卫视: 海峡卫视
  厦门卫视: 厦门卫视
  湖南卫视: 湖南卫视
  湖北卫视: 湖北卫视
  广东卫视: 广东卫视
  深圳卫视: 深圳卫视
  大湾区卫视: 大湾区卫视
  广西卫视: 广西卫视
  黑龙江卫视: 黑龙江卫视
  吉林卫视: 吉林卫视
  延边卫视: 延边卫视
  辽宁卫视: 辽宁卫视
  内蒙古卫视: 内蒙古卫视
  海南卫视: 海南卫视
  三沙卫视: 三沙卫视
  陕西卫视: 陕西卫视
  农林卫视: 农林卫视
  宁夏卫视: 宁夏卫视
  甘肃卫视: 甘肃卫视
  青海卫视: 青海卫视
  安多卫视: 安多卫视
  新疆卫视: 新疆卫视
  兵团卫视: 兵团卫视
  西藏卫视: 西藏卫视
  湖南电影: 湖南电影
  湖南爱晚: 湖南爱晚
  湖南娱乐: 湖南娱乐
  湖南电视剧: 湖南电视剧
  梅州综合: 梅州-1#梅州综合#梅州1#梅州综合频道#梅州一套#梅州1高清#梅州-1高清
  客家生活: 梅州-2#客家生活#梅州2#梅州客家#梅州二套公共频道#梅州二套#梅州客家生活#梅州2高清#梅州-2高清
```

# 客户端配置教程

## 点击超级配置

![image](https://github.com/user-attachments/assets/b2557a8d-e13b-4255-9f8e-3c62b81c5417)

## 开启搜一搜，输入服务器地址。（不要加最后的斜杠）

![image](https://github.com/user-attachments/assets/07cd3060-21f3-4784-bfb4-63beef5eefe2)

点击验证之后，提示验证成功，左侧出现超级电台和规则引擎两个模块。

![image](https://github.com/user-attachments/assets/62fac006-fe86-448f-b65c-a895ae019036)

> 规则引擎密码在服务器端配置文件（etc/tv.yaml）当中修改，自动生成的链接地址为。 `服务器地址` + `/v1/w/` + `您配置的 PlusKey`

# 超级网关部署教程（宝塔篇）

## 创建一个mysql数据库

![image](https://github.com/user-attachments/assets/2bdd2dd4-fdeb-43f1-8a31-c24f7fc452ad)

在自己的电脑上创建一个`xxx.sql`的文件，写入以下内容并保存

```
/*
 Navicat Premium Data Transfer

 Source Server         : 127.0.0.1
 Source Server Type    : MySQL
 Source Server Version : 50726
 Source Host           : 127.0.0.1:3306
 Source Schema         : wtv

 Target Server Type    : MySQL
 Target Server Version : 50726
 File Encoding         : 65001

 Date: 03/08/2024 11:07:46
*/

SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;

-- ----------------------------
-- Table structure for tvs
-- ----------------------------
DROP TABLE IF EXISTS `tvs`;
CREATE TABLE `tvs`  (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(180) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
  `url` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
  `address` varchar(50) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL COMMENT 'IP所属地址',
  `update_time` datetime(0) NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP(0) COMMENT '更新时间',
  `fail_count` int(255) NOT NULL DEFAULT 0 COMMENT '检测失败次数统计，如果失败次数大于100，表示是失效的源',
  PRIMARY KEY (`id`) USING BTREE,
  UNIQUE INDEX `url_uuid`(`url`) USING BTREE,
  INDEX `address_uni`(`address`) USING BTREE COMMENT '地址栏索引'
) ENGINE = InnoDB AUTO_INCREMENT = 41433722 CHARACTER SET = utf8 COLLATE = utf8_general_ci ROW_FORMAT = Dynamic;

SET FOREIGN_KEY_CHECKS = 1;
```

点击导入，选择`xxx.sql` 文件。

![image](https://github.com/user-attachments/assets/d9b6b3bf-9ee4-40af-9b34-e9e7f755df59)

![image](https://github.com/user-attachments/assets/b50e276c-8004-483b-b3c0-bfa9a89eeaf2)


## 随意找个文件夹放置程序

![image](https://github.com/user-attachments/assets/8bdce774-a7b7-40ca-84bb-63968cee1ca7)

## 同目录上创建 `etc` 文件夹

同时在etc 文件夹下创建`tv.yaml`文件和`rule.yaml`文件

写入如下内容：

```
Name: tv
Host: 0.0.0.0
Port: 7003
Timeout: 100000
# 修改配置需要程序验证服务器，才能生效
Password: "123456" # 主要用于规则引擎修改
PlusKey: "nbplus" # 主要用于播放链接生成

# 修改为自己的数据库，替换下面汉字部分
DB:
  DataSource: 用户名:密码@tcp(127.0.0.1:3306)/数据库名?charset=utf8mb4&parseTime=true&loc=Asia%2FShanghai

# 屏蔽网址
HealthyFilter:
  - "xxx1.com"
  - "xxx2.com"
```

`rule.yaml`文件写入规则引擎示例即可

## 部署程序

![image](https://github.com/user-attachments/assets/9c450757-8c19-49af-ae3e-5963b2e11be8)

![image](https://github.com/user-attachments/assets/11a8873c-344a-4270-ae96-8fb4aaa222c9)

# windows 部署教程

## 下载小皮

下载小皮面板，戳这里[https://public.xp.cn/upgrades/phpStudy_64.zip](https://public.xp.cn/upgrades/phpStudy_64.zip)

或者去官网下载 https://www.xp.cn/php-study

## 创建数据库

![image](https://github.com/user-attachments/assets/5c648fe7-b93f-4fb9-9dd8-c4a7f7a1fee0)

![image](https://github.com/user-attachments/assets/08f6b0f7-03cf-4ec4-b69d-21a2282db310)

![image](https://github.com/user-attachments/assets/b2df0b59-9ed5-40c8-8ddf-11a6367210f2)

点击刚才创建的数据库，导入sql文件。

sql文件和etc配置，均参考宝塔篇 [戳这里](https://github.com/tvsearch/wtv-next/wiki#%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAmysql%E6%95%B0%E6%8D%AE%E5%BA%93)

配置完之后直接点击exe文件启动就行

# FAQ

## 能否进行外网访问

可以外网访问，前提是家里有公网IP或者搭建了内网穿透，这个功能和本软件无关

## 后台自动任务的频率是多少
> 后台自动功能考虑到性能问题，频率较低，大致如下

- 规则更新是2小时一次，如果着急可以自行重启程序
- 节目自动后台检测是5分钟一次，每次检测10个链接
- 自动搜索节目是15分钟一次，每轮100个链接

## 自动生成的链接地址是什么

`http://你的IP:你的端口/v1/tv/w/你设置的名字`

## 目前节目链接支持哪些软件

本程序只在DIYP进行了测试，更多软件后续兼容

## 为什么我的源没有显示出来

1. 只有分组的源可以正常显示，请在后台查看并设置分组
2. 链接必须被检测成功才可以访问

## 用久了就很卡怎么办

后台发现用户在配置了网关的情况下，频繁检测影视、电视节目、黄赌毒等网络链接，因此导致的任何问题，不在软件的维护范围内。

