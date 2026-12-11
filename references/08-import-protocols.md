# 云口令与导入协议

> 整理自官方帮助文档 `help_auto_import.json`(共 17 条)。原文副本见技能目录 `assets/raw/`。

## 条目索引

1. 首页合集
2. 小程序规则
3. 搜索引擎合集
4. 搜索引擎
5. 网页插件
6. 广告网址拦截
7. 书签规则
8. 书签合集
9. 本地文件
10. 快速播放白名单
11. 嗅探弹窗黑名单
12. 广告拦截订阅
13. 小程序规则订阅
14. 云仓库账号密码设置
15. 更新依赖
16. 剪贴板云口令自动识别
17. 浏览器代理规则

---

## 1. 首页合集

- 标识：home_rule_url
- 示例：海阔视界，小程序合集￥home_rule_url￥https://bbs.fy-sys.cn/rule.json，支持单个规则或者合集规则的json格式

## 2. 小程序规则

- 标识：home_rule
- 示例：海阔视界，小程序规则￥home_rule￥{'title':'VIP'}

## 3. 搜索引擎合集

- 标识：search_engine_url
- 示例：海阔视界，搜索引擎合集￥search_engine_url￥https://bbs.fy-sys.cn/rule

## 4. 搜索引擎

- 标识：search_engine_v2
- 示例：海阔视界，搜索引擎￥search_engine_v2￥{'title':'VIP'}

## 5. 网页插件

- 标识：js_url
- 示例：海阔视界，网页插件￥js_url￥global_movie@https://bbs.fy-sys.cn/rule
- 说明1：@前面的是插件名称，global是全局的意思，可以是别的域名比如k.baidu.com_1_去广告@https://bbs.fy-sys.cn/rule
- 说明2：插件'k.baidu.com_1_去污垢'加载时间会早于'k.baidu.com_2_去牛皮藓'插件，也就是根据域名后的名称排序来加载的

## 6. 广告网址拦截

- 标识：ad_url_rule
- 示例：海阔视界，广告网址拦截￥ad_url_rule￥https://bbs.baidu.cn/rule&&xn--

## 7. 书签规则

- 标识：bookmark
- 示例：海阔视界，书签规则￥bookmark￥{'title':'VIP'}

## 8. 书签合集

- 标识：bookmark_url
- 示例：海阔视界，书签规则￥bookmark_url￥hiker://files/share/share-bookmarks.json

## 9. 本地文件

- 标识：file_url
- 示例：海阔视界，本地文件￥file_url￥hiker://files/a.txt@https://bbs.fy-sys.cn/rule

## 10. 快速播放白名单

- 标识：fast_play_urls
- 示例：海阔视界，快速播放白名单￥fast_play_urls￥https://bbs.fy-sys.cn/rule

## 11. 嗅探弹窗黑名单

- 标识：xt_dialog_rules
- 示例：海阔视界，嗅探弹窗黑名单￥xt_dialog_rules￥bbs.fy-sys.com

## 12. 广告拦截订阅

- 标识：ad_subscribe_url
- 示例：海阔视界，广告拦截订阅￥ad_subscribe_url￥{"urlV2": "https://cdn.jsdelivr.net/gh/qiusunshine/hiker-rules/ad-urls.txt","domBlockRuleUrl": "https://cdn.jsdelivr.net/gh/qiusunshine/hiker-rules/ad-rules.txt"}

## 13. 小程序规则订阅

- 标识：home_sub
- 示例：海阔视界，合集规则订阅￥home_sub￥https://gitee.com/sub.json

## 14. 云仓库账号密码设置

- 标识：publish_account
- 示例：海阔视界，云仓库账号密码设置￥publish_account￥xiaomianao@12345678

## 15. 更新依赖

- 标识：require_url
- 示例：海阔视界，依赖更新￥require_url￥https://xxx.cn/test.js

## 16. 剪贴板云口令自动识别

- 标识：@import=js:
- 用途：从云盘导入规则、更新规则配置文件等
- 写入文件示例：
- 云口令，复制整条口令打开软件即可导入
  https://xxx.cn/test.js@import=js:writeFile('hiker://files/cache/test.js', fetch(input))
- 导入规则示例：即返回获取到的规则口令
- 云口令，复制整条口令打开软件即可导入
  https://xxx.cn/test.json@import=js:fetch(input)
- 注意事项：云口令等中文可以自定义或者不写，@import=js:和前面的换行符中间的内容为input变量的值，可以为任意内容（不能包含换行符）

## 17. 浏览器代理规则

- 标识：web-proxy
- 示例：海阔视界，浏览器代理规则，复制整条口令打开软件就会自动导入￥web-proxy￥{"name": "test", "match": "test"}，后面的内容支持数组

