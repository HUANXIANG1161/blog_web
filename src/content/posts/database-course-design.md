---
title: 数据库课设记录
published: 2026-11-22
description: PHP + MySQL旅行分享站
tags:
  - 数据库
category: 记录
draft: false
---

## 题目

实践项目4“集成前端、服务器端及网络数据库设计开发旅行信息分享应用”
基本内容和要求
1）编写客户端应用，能够在旅行前后以及过程中分享旅行信息。
2）对用JSP或PHP开发旅行信息分享Web服务器。
3）用MySQL做旅行信息分享享Web服务器的后台数据库。
4）旅游前的攻略收集和筛选、队伍组建。
5）旅游中的路线云备份和队伍管理。
6）旅游后资源分享和浏览、好友聊天互动等。


原本想抢第一个博客项目的做起来简单我也做过，但是没抢到就留下个这个稍微好做点的。
规模：18 张表，3 个视图，2 个存储过程，6 个触发器。

## 表

- **旅行前**：攻略 `guide`、标签 `tag`、攻略标签 `guide_tag`、收藏 `guide_collect`、行程 `trip`、队伍 `team`、队员 `team_member`
- **旅行中**：路线 `route`、路线版本 `route_version`、路线条目 `route_item`、队伍公告 `team_notice`、私聊 `message`、通知 `notification`
- **旅行后**：资源 `resource`、评论 `comment`、点赞 `like_record`
- **贯穿全程**：用户 `user`、好友 `friendship`

基本第三范式。

## ER 图

一张图塞 18 个表的话字会缩成蚂蚁，所以拆成三张看。字段都省了，要看字段翻报告里的数据字典。

### 攻略与组队（旅行前）

```mermaid
erDiagram
    USER ||--o{ FRIENDSHIP : "好友"
    USER ||--o{ GUIDE : "撰写"
    USER ||--o{ GUIDE_COLLECT : "收藏"
    USER ||--o{ TRIP : "拥有"
    USER ||--o{ TEAM : "担任队长"
    USER ||--o{ TEAM_MEMBER : "加入"
    GUIDE ||--o{ GUIDE_TAG : "拥有"
    TAG ||--o{ GUIDE_TAG : "标记"
    GUIDE ||--o{ GUIDE_COLLECT : "被收藏"
    TRIP ||--|| TEAM : "组建"
    TEAM ||--o{ TEAM_MEMBER : "包含"
```

### 路线与消息（旅行中）

```mermaid
erDiagram
    USER ||--o{ TEAM_NOTICE : "发布"
    USER ||--o{ ROUTE_VERSION : "编辑"
    USER ||--o{ MESSAGE : "收发"
    USER ||--o{ NOTIFICATION : "接收"
    TRIP ||--|| TEAM : "组建"
    TRIP ||--|| ROUTE : "规划"
    TEAM ||--o{ TEAM_NOTICE : "发布"
    ROUTE ||--o{ ROUTE_VERSION : "版本"
    ROUTE_VERSION ||--o{ ROUTE_ITEM : "包含"
```

### 资源与互动（旅行后）

```mermaid
erDiagram
    USER ||--o{ RESOURCE : "上传"
    USER ||--o{ COMMENT : "发表"
    USER ||--o{ LIKE_RECORD : "点赞"
    TRIP ||--o{ RESOURCE : "关联"
    GUIDE ||--o{ COMMENT : "被评论"
    GUIDE ||--o{ LIKE_RECORD : "被点赞"
    RESOURCE ||--o{ COMMENT : "被评论"
    RESOURCE ||--o{ LIKE_RECORD : "被点赞"
    COMMENT ||--o{ COMMENT : "回复"
```

## 几个自认为还行的设计

### 1:1 用 UNIQUE 表达、

一个行程最多组一支队伍、最多规划一条路线。最顺手的写法是在 `trip` 里加 `team_id`、`route_id`，但那样两边互相引用，外键成了环。

改成在子表上放 `trip_id` 加 `UNIQUE`：

```sql
CREATE TABLE `team` (
  `id`      INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `trip_id` INT UNSIGNED NOT NULL,
  -- 其余字段略
  UNIQUE KEY `uk_team_trip` (`trip_id`),
  CONSTRAINT `fk_team_trip`
    FOREIGN KEY (`trip_id`) REFERENCES `trip` (`id`)
);
```

`UNIQUE` 保证一个行程只有一支队伍，外键保证队伍不会指向不存在的行程。

### 评论和点赞：两个可空外键

攻略能评论资源也能评论得分开。

```sql
CREATE TABLE `like_record` (
  `id`          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id`     INT UNSIGNED NOT NULL,
  `guide_id`    INT UNSIGNED DEFAULT NULL,
  `resource_id` INT UNSIGNED DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_like_guide`    (`user_id`, `guide_id`),
  UNIQUE KEY `uk_like_resource` (`user_id`, `resource_id`),
  CONSTRAINT `chk_like_target` CHECK (
    (`guide_id` IS NOT NULL AND `resource_id` IS NULL)
    OR (`guide_id` IS NULL AND `resource_id` IS NOT NULL)
  )
);
```

### 路线拆三张表，版本号顺手当乐观锁

路线要能改、能看历史、能回滚：

- `route`：路线本身，加一个 `current_version` 指向当前版本
- `route_version`：每保存一次插一行，`(route_id, version_no)` 是主键
- `route_item`：某版本下的条目

```sql
CONSTRAINT `fk_route_item_version`
  FOREIGN KEY (`route_id`, `version_no`)
  REFERENCES `route_version` (`route_id`, `version_no`)
  ON DELETE CASCADE
```

保存时一个事务：

```sql
START TRANSACTION;
SELECT `current_version` INTO @v
  FROM `route` WHERE `id` = ? FOR UPDATE;
INSERT INTO `route_version` (`route_id`, `version_no`)
  VALUES (?, @v + 1);
INSERT INTO `route_item` (`route_id`, `version_no`, ...)
  VALUES (?, @v + 1, ...);
UPDATE `route`
   SET `current_version` = @v + 1
 WHERE `id` = ?;
COMMIT;
```


### 冗余计数交给触发器

列表页要显示点赞数、评论数、收藏数，每次跑三个 `COUNT(*)` 子查询，页面一多就难看。所以在 `guide`、`resource` 上各放三个计数列，6 个触发器维护。

```sql
CREATE TRIGGER `trg_like_ad`
AFTER DELETE ON `like_record`
FOR EACH ROW
BEGIN
  UPDATE `guide`
     SET `like_count` =
         IF(`like_count` > 0, `like_count` - 1, 0)
   WHERE `id` = OLD.`guide_id`;
END;
```


## 测试

发待审攻略 → 作者可见 → 管理员审通过 → 游客可见；创建行程 → 组队 → 别人申请 → 队长通过（走存储过程）；路线存 v1/v2 → 历史可查可恢复；资源上传；加好友 → 私聊；后台审核


```sql
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
  ROLLBACK;
  SET p_code = -1;
  SET p_message = '数据库异常，操作已回滚';
END;
```

## 最后
虽然说PHP够都不写，前段时间还出现了个重大漏洞把霓虹那边的网页系统高瘫痪了，但用还是挺好用的学起来也方便，下个压缩包就行了。这次客户端用的是浏览器也是这个道理我不想再碰qt了写起来真麻烦。
写成这个样子应该勉强能交差。

项目地址：https://github.com/HUANXIANG1161/database_project

## 特别鸣谢
我，梁文锋
