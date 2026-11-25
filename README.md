# 曦主题 XITheme

淡白与青薄荷配色的 WordPress 博客主题，WinUI 3 × 液态玻璃界面，模块化小工具，后台设置基于嵌入式 Codestar Framework（CSF）。

![版本](https://img.shields.io/badge/版本-V1.4-2bb39a) ![WordPress](https://img.shields.io/badge/WordPress-5.6%2B-21759b) ![PHP](https://img.shields.io/badge/PHP-7.0%2B-777bb4) ![许可](https://img.shields.io/badge/许可-GPLv2-blue)

![曦主题截图](screenshot.png)

## 下载

前往 [Releases](https://github.com/ximangya/XITheme/releases) 下载最新版安装包 `xi-V1.4.zip`，在 WordPress 后台「外观 → 主题 → 安装主题 → 上传主题」中上传即可。

> 请下载 Releases 里的安装包，而不是 GitHub 自动生成的「Source code」压缩包：后者的目录名不是 `xi`，直接上传会导致主题名称和路径不一致。

## V1.5 更新

- 全站字体新增「粗圆」「宋体」「雅楷」，可在站点美化中切换
- 中文标点改用内置 Noto Sans SC 大陆标点子集，修复自定义字体下逗号、句号等显示在字面中央的问题
- 字体使用范围支持「全部文字」或「仅标题与 LOGO」
- 源泉圆体继续内置按字频切片加载；粗圆、宋体、雅楷使用系统字体并在缺失时自动回落
- 完整变更见 [CHANGELOG.md](CHANGELOG.md)

## V1.4 更新

- 新增「幸运大转盘」页面，首次进入后台自动创建，也可用页面模板手动创建
- 默认地址为 `/wheel/`（固定链接为朴素模式时为 `?page_id=页面ID`），可在菜单里加入导航
- 后台「主题设置 → 幸运大转盘」可自定义标题、副标题、默认选项与颜色、音效、五彩纸屑
- 默认选项按「名称|#颜色」逐行配置，支持 2～24 项
- 服务端密码学随机抽奖，AJAX nonce 校验；前端玻璃转盘、结果弹窗和纸屑动画
- 访客可在页面右侧临时修改选项和颜色，保存在本机浏览器
- 完整变更见 [CHANGELOG.md](CHANGELOG.md)

## V1.3 更新

- 新增小型音乐播放器，可在「站点美化 → 音乐播放器」开关
- 支持上传本地 MP3 或填写在线播放地址，本地文件优先
- 可自定义歌曲名、歌手、封面 / LOGO、默认音量与循环
- 支持 9 种弹出位置和水平 / 垂直偏移，打开网页时弹出
- 可收起为圆形悬浮按钮，播放器资源仅在开启且有音源时加载
- 完整变更见 [CHANGELOG.md](CHANGELOG.md)

## V1.2 更新

- 修复 Junction / 符号链接部署时主题设置页空白、设置分组不显示的问题
- 前台编辑器下拉改为自定义玻璃菜单，深色模式不再出现系统白底菜单
- 修复编辑器描述截断产生的「、…」「，…」等标点问题，统一中文标点写法
- 商城改为发卡网模式：只售线上卡密、软件与下载内容，付款后自动发放
- 头像默认切换 WeAvatar，评论头像懒加载、去掉多余 2x 请求，图片统一异步解码
- 完整变更见 [CHANGELOG.md](CHANGELOG.md)

## V1.1.1 更新

- 修复开启「禁止管理员互相修改资料」后，站长也被限制、无法编辑管理员资料的问题
- 站长现在可以管理管理员与其他站长；管理员之间仍互相禁止修改，管理员也不能修改站长资料
- 完整变更见 [CHANGELOG.md](CHANGELOG.md)

## V1.1 更新

- 新增「站长」用户组与「禁止管理员互相修改资料」开关，切换主题时站长自动恢复为管理员
- 登录弹窗修复多余滚动条与注册表单被裁切的问题，小屏适配更好
- 商城组件改为随总开关隐藏：关闭时不再注册商品菜单、8 个商城区块、购物车与相关小工具
- 完整变更见 [CHANGELOG.md](CHANGELOG.md)

## 主要功能

**界面与外观**
- 淡白 / 青薄荷配色，深浅色一键切换，主题色可自定义（深色模式可单独配色）
- WinUI 3 风格液态玻璃界面，圆角、模糊度可调
- 顶部多功能组件：幻灯片、搜索框、图标卡片、按钮组（7 种样式、6 种点击动作、动效）
- 站点美化：全站字体（系统 / 源泉圆体 / 粗圆 / 宋体 / 雅楷）、LOGO 扫光、动态标题、灵动岛提示、飘落特效、小型音乐播放器、幸运大转盘
- 文章头图、阅读进度条、文章目录、相关文章、面包屑

**内容与编辑**
- 30 个编辑器区块：提醒框、标题、文件下载、折叠框、隐藏内容、选项卡、商品卡片、价格方案、优惠券、购买后可见、步骤、时间轴、视频、音乐、常见问题等
- 前台投稿编辑器（与后台区块同步，支持 `/` 快捷插入、图片拖拽上传、Markdown 快捷输入、本地自动保存）
- 隐藏内容：登录、评论、积分、会员、密码、指定用户组、定时公开
- 代码高亮、行号、一键复制
- AI 文章摘要（自定义接口）、多语言翻译、外链安全跳转

**用户体系**
- 前台弹窗登录 / 注册 / 找回密码，人机验证、邮箱与短信验证码（阿里云、腾讯云、短信宝）
- 第三方登录：QQ、微信、微博、GitHub、Gitee 官方接口，以及彩虹聚合登录
- 用户中心：资料、头像、封面、邮箱、手机、密码、收藏、订单
- 积分、余额、签到、卡密兑换、VIP 会员（两级）
- 权限管理（按用户组）、封号 / 禁言、IP 封禁
- 站长身份组（权限与管理员一致）、可选的「禁止管理员互相修改资料」
- 后台安全入口与应急面板：主题出问题时管理员也能进入后台

**商城（发卡网模式）**
- 只出售线上商品：卡密、软件授权、下载内容，付款后自动发放，不需要发货、运费和收货地址
- 商品：现金 / 积分 / 免费，多规格、卡密库存、限购、限时折扣、会员折扣
- 优惠码、满减活动、积分抵扣、余额支付与在线支付（易支付、支付宝官方）
- 订单：待付款超时关闭、自动发放、库存不足转为「待补卡」、后台补发
- 后台：订单管理、成交统计、导出 CSV、库存预警、商品复制、一键复制商品
- 商城默认开启；关闭时不注册商品菜单、商城区块、购物车与相关小工具，可在「主题设置 → 用户&互动 → 商城系统」切换

**论坛社区**
- 版块、帖子、话题、发帖、版主管理、置顶、每日发帖上限

**性能与 SEO**
- 查询缓存（支持 Redis / Memcached 对象缓存）、精简 WordPress 前台
- SEO 标签、FAQ 结构化数据、头像镜像（默认 WeAvatar，可切 Cravatar / Gravatar / 本地）

## 环境要求

| 项目 | 要求 |
| --- | --- |
| WordPress | 5.6 及以上（已在 7.1.3 测试） |
| PHP | 7.0 及以上（已在 8.5 测试） |
| 推荐 | 开启固定链接；国内站点建议配置 SMTP 发信 |

## 安装与升级

1. 下载 Releases 中的 `xi-V1.4.zip`
2. 后台「外观 → 主题 → 安装主题 → 上传主题」，上传并启用
3. 进入后台「曦主题设置」完成基础配置

升级时直接覆盖主题文件即可，主题设置、商品、订单数据全部保留；数据库结构会在首次访问时自动升级。

## 后台安全入口

启用主题后，在「曦主题设置 → 用户&互动 → 登录注册」中可以看到专属的后台安全入口地址，请妥善保存。前台登录异常、被锁定、误封 IP 或前台无法打开时，访问该地址即可进入后台和应急面板。

后台也无法进入时，可在 `wp-config.php` 中加入下面一行临时开启安全模式，修复后务必删除：

```php
define('XI_SAFE_MODE', true);
```

## 目录结构

```
xi/
├── assets/            前台样式、脚本、字体、第三方库
├── inc/
│   ├── codestar-framework/   后台设置框架（CSF）
│   ├── functions/            功能模块（用户、支付、商城、区块、论坛等）
│   │   └── shop/             商城模块
│   ├── options/              主题设置、文章与用户字段
│   └── widgets/              小工具
├── template-parts/    模板片段
├── functions.php      入口文件（只负责加载 inc/inc.php）
└── style.css          主题信息
```

## 开发

接手开发前先读 [`AGENTS.md`](AGENTS.md)（约定速查），详细文档在 `docs/`：

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)：模块加载顺序、选项与数据模型、模板层级、Ajax / 区块 / 缓存。
- [`docs/DESIGN-SYSTEM.md`](docs/DESIGN-SYSTEM.md)：WinUI 3 × 液态玻璃的令牌、材质分层、控件规范与反模式。
- [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md)：本地 WordPress 开发站、wp-cli、截图验收、打包与排障。

主题无 npm / 无构建步骤，改完 PHP 跑一遍 `php -l` 即可；发布用父目录的 `python build_xi.py` 打包。

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md) 或 [Releases](https://github.com/ximangya/XITheme/releases)。

## 许可

曦主题基于 [GPLv2 或更高版本](LICENSE) 发布。

内置的第三方组件各自遵循其许可：
- [Codestar Framework](https://github.com/Codestar/codestar-framework)：GPLv2
- [Font Awesome 4.7](https://fontawesome.com/v4/)：字体 SIL OFL 1.1、CSS MIT
- [highlight.js](https://highlightjs.org/)：BSD-3-Clause
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)：MIT
- [源泉圆体 GenSenRounded2](https://github.com/ButTaiwan/gensen-font)（ButTaiwan）字体子集：SIL OFL 1.1
- [Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC) 中文标点子集：SIL OFL 1.1

## 作者

曦芒
