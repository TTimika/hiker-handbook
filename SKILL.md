---
name: turrit-handbook
description: "海阔视界(Turrit / HikerView)官方帮助文档整理手册:首页/搜索/二级列表规则语法、选择器与替换词、col_type 显示样式全表、JS 引擎 API(fetch/parseDom/存储/任务等)、hiker:// 链接路由、#xxx# 页面标识、网页桥 fy_bridge_app、云口令/订阅/小程序包导入协议。当需要编写、调试、审查海阔视界或嗅觉浏览器的小程序规则,或查询视界任意 API、路由、样式与分享格式时使用。"
agent_created: true
user-invocable: true
version: 1.0.0
---

# 海阔视界 / Turrit 开发手册

本技能由官方帮助文档 10 篇(`help_*.json`,共约 320 条)整理而来,原文副本见 `assets/raw/`。

- 用途:**写规则前先读本页速查;需要细节时按下方索引打开 `references/` 对应文件。**
- 适用:海阔视界(HikerView)、嗅觉浏览器的小程序规则编写 / 调试 / 审查,以及 API、路由、样式、导入口令与分享格式查询。
- 出口:实战写作工作流(站点抓取、样本、交付验收)见 `haikuo-miniapp-v2` 技能;本手册负责“官方怎么规定的”。

## 参考文件索引

| 文件 | 内容 |
| --- | --- |
| `references/01-home-and-search-rules.md` | 首页/搜索解析规则:链接替换词、链接增强、POST、参数 JS 处理、选择器语法、动态解析、预加载、多线路、图片解密等 |
| `references/02-secondary-and-nesting.md` | 二级列表规则、深层嵌套、动态解析秘籍($工具)、子页面 |
| `references/03-col-types.md` | 显示样式 col_type 全表(53 条,含 extra 属性) |
| `references/04-link-routes.md` | 链接路由:hiker://、toast://、x5Rule://、video://、弹窗路由、文件路由等(47 条) |
| `references/05-page-tags.md` | 页面与链接标识 `#xxx#` 全表(24 条) |
| `references/06-js-api.md` | JS 引擎 API 参考(86 条:fetch、parseDom、存储、require、任务、XPath、代理服务器……) |
| `references/07-web-bridge.md` | 网页桥 `fy_bridge_app` API(32 条) |
| `references/08-import-protocols.md` | 云口令与导入协议(home_rule、search_engine_v2、js_url、home_sub……) |
| `references/09-package-and-subscribe.md` | 小程序包、合集包、订阅、外部唤起 JS、弹幕搜索 |
| `references/10-open-apis.md` | 开放接口:投屏、WebDAV、EPUB、Python、广告订阅 |
| `references/11-usage-tips.md` | 使用技巧与文档入口(悬浮按钮、投屏技巧等) |

## 核心速查

### 三个解析规则

| 规则 | 格式 | 示例 |
| --- | --- | --- |
| 首页 | `列表;标题;图片;描述;链接` | `body&&#post-list&&li;a&&title;img&&src;.index-intro&&Text;a&&href` |
| 搜索 | `列表;标题;链接;描述;详情;图片`(前三个必选,后三个可省/用 `*` 占位) | `.list-content&&.u-movie;h2&&Text;a&&href;.pingfen&&Text;.meta&&Text;img&&data-original` |
| 二级列表 | `列表;标题;图片;描述;链接;显示样式`,可多级嵌套 `==>` | `body&&.stui-pannel__head&&li;a&&Text;*;*;*==>body&&.stui-content__playlist,fyIndex&&li;a&&Text;*;*;a&&href;text_3` |

- 纯 JS 规则:`js:` 开头 + `setHomeResult` / `setSearchResult` / `setResult` / `setPreResult` / `setError`。
- 二级列表链接写 `*` 继承上一级;`fyIndex` 为点击位置占位;最末级才允许 `@lazyRule=`。

### 选择器语法速查

- `&&` 取子元素,`#id` / `.class` / tag 定位;`Text` 取文字、`Html` 取含标签文本、其余默认取属性。
- `--` 排除;`,n` 取第 n 个子元素(负数为倒取,如 `a,-1&&href`);`||` 或语法 `body&&#app||#app2&&Text`。
- 支持 jsoup 原生选择器,如 `body img[src$=.png]&&src`。
- `+` 拼接多个结果:`a,0&&title+'--'+a,1&&title`。
- 后缀 `.js:` 再处理:`a&&href.js:'https://x.com?id='+input.split('?from')[0]`。
- 动态解析:`链接@lazyRule=规则`(`&&` 写作中文 `＆＆＆＆`);纯 JS 用 `@lazyRule=.js:input`。
- 请求增强:`,get;GBK;{User-Agent@Windows&&Cookie@id}`(分号 `;` 中文写作 `；`)。

### 链接替换词

- `fyclass` 分类 / `fyarea` 地区 / `fyyear` 年代 / `fysort` 排序 / `fyAll` 通用(不能与其它混用)/ `fypage` 页数。
- 等差页数:`fypage@-1@*20@` 代表 0,20,40 递增;页数规则不可放最末尾(末尾加 `?_t=0` 之类无效字符串)。
- 首页例外:`http://a.com/fypage.html[firstPage=http://a.com/]`。

### JS 引擎要点(Rhino 环境)

- 网络:`fetch` / `post` / `fetchPC` / `postPC` / `batchFetch(bf)` / `fetchCookie` / `request` / `requireCache(rc)`;options 支持 `headers`、`body`、`method`、`withHeaders`、`withStatusCode`、`redirect:false`、`timeout`、`inputStream`、`toHex`、`dns`、`rejectCoding`。
- 解析:`parseDom(pd)`、`parseDomForHtml(pdfh)`、`parseDomForArray(pdfa)`、`xpath` / `xpathArray(xpa)`。
- 变量:`MY_URL`、`MY_HOME`、`MY_RULE`、`MY_PAGE`、`MY_TYPE`、`MY_KEYWORD`、`MY_PARAMS`、`MY_CLASS_NAME/URL`、`MOBILE_UA`、`PC_UA`、`MY_NAME`。
- 存储:`putVar` / `getVar` / `setItem` / `getItem`(私有)、`setPublicItem` / `getPublicItem`(公开)、`saveFile` / `readFile` / `deleteFile`(私有文件)、`globalMap0` / `storage0`(对象存储)。
- 模块:`require`(顶层 eval)、`requirejs` / `require('a')`(CommonJS)、`$.require`($工具)。
- 常用工具:`$.toString`、`$(url).lazyRule/.rule/.x5Rule/.input/.image`、`batchExecute(be)`、`syncExecute`、`registerTask`、`startProxyServer`、`loadJavaClass`、`md5`、`rc4`、`getCryptoJS()`、`convertBase64Image`、`createQRCode`、`shareDirectory`、`publishRule`。
- 调试:`log()`、`setError()`(`error`)、`showLoading/hideLoading`、`toast()`、`confirm({...})`、`showSelectOptions({...})`。

### 常用链接路由

- 提示/交互:`toast://文本`、`copy://内容.js:'...'`、`confirm://提示.js:'...'`、`input://{...}`、`select://{...}`。
- 应用内:`hiker://home@规则名`、`hiker://search?s=测试&rule=海阔视界`、`hiker://history|collection|download|setting|debug|explore|localMedia`、`hiker://explore?path=...`、`hiker://webRule`。
- 打开方式:`web://`、`x5://`、`x5Play://`、`x5WebView://`、`javascript:`(彩蛋)、`webRule://链接@JS`、`x5Rule://链接@JS`、`video://`(自动提取)、`pics://图1&&图2`。
- 文件:`download://`、`share://`、`editFile://`、`openFile://`、`fileSelect://log(input)`。
- 导入:`rule://` + base64 完整口令;`海阔视界...` 开头字符串直接识别为口令。

### 页面标识 `#xxx#`(请求时自动删除)

- 记录与刷新:`#noHistory#`、`#noRecordHistory#`、`#noRefresh#`、`#memoryPage#`。
- 主题:`#fullTheme#`、`#immersiveTheme#`、`#readTheme#`、`#gameTheme#`、`#background#`。
- 缓存与预加载:`#autoCache#`、`#cacheOnly#`、`#pre#`、`#noPre#`。
- 识别纠正:`#isVideo=true#`、`#ignoreVideo=true#`、`#isMusic=true#`、`#ignoreMusic=true#`、`#ignoreImg=true#`、`#ignoreM3U8#`。
- 播放:`#concat#`(分段连播)、`#fastPlayMode##threads=10#`(极速播放)。
- 其它:`#noLoading#`、`#autoPage#`、`#originalSize#`、`#noCookie#`、`#checkMetadata=false#`。

### 网页桥 `fy_bridge_app`(= `fba`)速查

- 播放/显示:`playVideo(url)`、`playVideos(json字符串)`、`showPic(url)`、`saveImage(urls, path)`。
- 请求:`request(url, {...})`、`requestAsync(url, param, key, callback)`、`getCookie(url)`、`getUa()`、`getHeaderUrl(url)`。
- 页面:`setWebTitle`、`setWebUa`、`setAppBarColor`、`refreshPage(true)`、`newPage`、`open(json字符串)`、`refreshX5Desc`。
- 变量:`putVar` / `getVar` / `clearVar`(与规则 JS 共享)。
- 规则:`importRule(口令)`、`parseLazyRule(url)`、`parseLazyRuleAsync`、`parseDomForHtml`、`isVideoOrMusic`、`clearM3u8Ad`、`executeWebRule`。
- 注意:`javascript:` 模式下先 `eval(fy_bridge_app.getInternalJs())` 才能用 request 等方法。

### 导入口令(复制整条打开软件即导入)

格式:`海阔视界，名称￥标识￥内容`。常用标识:

| 标识 | 用途 |
| --- | --- |
| `home_rule` | 单个小程序规则(JSON 对象) |
| `home_rule_url` | 小程序规则/合集直链 |
| `search_engine_v2` | 搜索引擎 |
| `search_engine_url` | 搜索引擎合集 |
| `js_url` | 网页插件(`global_xxx@地址`、`域名_序号_名称@地址`) |
| `ad_url_rule` / `ad_subscribe_url` | 广告网址拦截 / 拦截订阅 |
| `bookmark` / `bookmark_url` | 书签 / 书签合集 |
| `file_url` | 本地文件(`hiker://files/a.txt@地址`) |
| `fast_play_urls` / `xt_dialog_rules` | 快速播放白名单 / 嗅探弹窗黑名单 |
| `home_sub` | 小程序规则订阅 |
| `publish_account` | 云仓库账号密码 |
| `require_url` | 更新依赖 |
| `web-proxy` | 浏览器代理规则 |
| `@import=js:` | 剪贴板云口令自动识别(执行 JS 导入) |

### 小程序包与分享

- 小程序包:`.hk小程序.zip` = `rule.json` + `libs.zip`(require 依赖)+ `data.zip` / `data2.zip`(规则数据)+ `require.json`。
- 合集包:`.hk合集.zip` / `.hkpkg`,可含 `.hiker` / `.txt` 规则 / `.hk小程序.zip` / `.json` 聚合 / `.hkshell`(COPY 指令脚本,支持 `js:` 开头)。
- 分享:`shareDirectory(path, name)`;订阅:`home_sub` 地址需直接返回规则合集数组,可写 `js:` 规则动态返回。

## 使用提示

- 本手册条目按帮助原文整理;示例中的域名均为文档演示用。
- `@lazyRule=` / `@rule=` 规则串中,`&&` 需写作中文 `＆＆＆＆`,`;` 写作 `；`,`?` 写作 `？`(按上下文)。
- 功能随版本演进(如 `webRule://` 被推荐替代 `x5Rule://`),遇到与版本不符时以 App 实测为准,并以 `references/11-usage-tips.md` 中的在线文档入口复核。
