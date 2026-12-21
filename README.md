# 为什么我的舞蹈视频总是卡住，我该怎么办？

## 绪言

我是一个偶尔会去pypydance跳舞的人，我曾不止一次听到或者遇到朋友无法加载pypydance的舞蹈视频，或者视频在中途卡顿。还有一些玩家进入世界后是一个黑色的房间，提示你需要打开“允许访问不信任的网址”，即使你已经打开了但是还是无法进入世界。如果你是一名来自中国大陆的玩家，这样的情况格外显著，也非常影响你的舞蹈体验。

首先我要说明的是，这不是你的问题，也不是pypydance的问题，这个问题是多重因素导致的。在我刚开始尝试在这个世界跳舞的时候，这样的问题每时每刻都在发生。我花费了数月的时间去研究问题的原因，寻找更稳定的解决方案，虽然我并不是这方面的专家，我也不能保证我的结论和方法是正确的，但是我认为我应该把这些分享出来，如果其中某种方法能够帮你改善这种情况，哪怕只有一点点也是值得的。

**我很高兴看到了一些同样热爱舞蹈的玩家愿意将自己制作的工具开源来帮助其他人，也希望这篇文章能够帮你排除一些跳舞路上的阻碍，祝你玩得开心！**

## 第一章、Pypydance是如何加载视频的

如果想要了解问题出在哪里，我们需要知道pypydance是如何加载视频的，或者说vrchat是如何加载视频的。

### 1.加载曲包

在你进入世界时，pypydance会尝试从服务器请求一份曲包，pypydance会 GET请求 `https://api.pypy.dance/bundle` 获取一份曲包文件，这份曲包以json格式响应，包含了各种语言对应的本地化翻译以及pypydance全部的歌曲信息，之后按照分组把所有歌曲显示在你的点歌面板上。

**当这个请求因为网络等问题超时或者加载失败（加载速度过慢也可能），就会出现进入黑色房间的情况，提示你打开“允许访问受限的地址”**

在这个曲包的 `songs` 数组里，存储所有歌曲的信息，格式例如

```json
{
  "i": 3294,
  "g": 4,
  "v": 0.32,
  "n": "[Dancing Ghoul] 마지막처럼 (AS IF IT'S YOUR LAST) - BLACKPINK (블랙핑크)",
  "e": 212,
  "o": ["https://www.youtube.com/watch?v=4f5HfHMyQu8"],
  "t": ["category:just_dance_fan_made", "genre:k_pop", "artist:blackpink"]
}
```

其中 `n` 为歌曲名称， `i` 为歌曲id，`o`为视频的来源（有的视频没有o），`e`为视频时长(秒)

### 2. 获取可播放的地址

当房间内有视频播放时，pypydance会将视频发送给vrchat自带的yt-dlp.exe来获取可播放的链接。

> **yt-dlp 是什么？**  
> 它是一个用来解析视频地址的程序。VRChat 默认自带一个经过魔改的版本，放在：  
> `C:\Users\$USERNAME\AppData\LocalLow\VRChat\VRChat\Tools`  
> 它的工作很简单：你给它一个链接和格式参数，它返回一个 VRChat 能播放的视频链接。之后 VRChat 会检查这个链接是否合法，再交给内置的 UnityPlayer 或 AVPro 播放。yt-dlp 主要用于解析 YouTube 视频。

#### pypydance 获取视频的完整流程

1. pypydance 根据视频 ID 请求 API，获取播放地址。  
   例如视频 ID 是 `2048`，就会 GET 请求：  
   `http://api.pypy.dance/video?id=2048`
2. 这个 API 会用 **302 重定向**把你转到播放地址。
3. pypydance 的视频主要有两种来源：
   - 存储在 pypydance 自己的 CDN 服务器上
   - 引用 YouTube 源
4. 对 yt-dlp 来说，这两种来源都能解析出可播放地址：
   - CDN 视频 → 返回 CDN 地址
   - YouTube 视频 → 解析出 googlevideo 地址

#### CDN视频

假设id为`2048`，请求 `http://api.pypy.dance/video?id=2048`这个链接会使用302重定向到 `http://cdn.pypy.dance/n_5lxHc58tg.mp4`，这是一个存储在cdn上的视频。

> `n_5lxHc58tg.mp4`为文件名，不难发现`n_5lxHc58tg`是这个视频的原youtube视频编号（大部分都是youtube编号，少数来自B站的BV号或者其他名称）

但访问 http://cdn.pypy.dance/n_5lxHc58tg.mp4 并不一定就是最终地址。因为 pypydance 有多个 CDN，并且会根据你所在的国家或地区，用 301 重定向把你转到其他 CDN。

pypydance 主要有以下几个 CDN，括号里是它们的服务商：

- cdn.pypy.dance（Cloudflare CDN）
- 806bb815.cdn.pypy.dance（韩国 / 首尔 / kt.com）
- 703d8929.cdn.pypy.dance（韩国 / 首尔/ skbroadband.com）
- dance.judy.moe（中国 / 台湾 / 台北 / cht.com.tw）

分流规则大致如下（可能有误）：

- 日本、韩国 → 806bb815.cdn.pypy.dance 或 703d8929.cdn.pypy.dance
- 台湾 → dance.judy.moe
- 其他国家或地区 → cdn.pypy.dance

_注：如果你使用代理进行连接，会根据你的代理地区分流_

#### Youtube视频

假设id为`3597`，请求 `http://api.pypy.dance/video?id=3597`这个链接会使用302重定向到 `https://www.youtube.com/watch?v=EGFV9EI3T6k`，这是一个引用的youtube视频源。在拿到youtube源后，yt-dlp会尝试解析这个视频，包括下载页面，获取PO Token，完成js挑战等，最后获取到一个可播放的googlevideo视频，**你可能必须使用网络代理才能完成这个操作，同时随着youtube反爬措施的升级，异常的操作、机房IP代理等因素可能会被判定为机器人从而失败，而且完成这个解析通常要耗费更长时间**

#### pypydance各CDN在国内的访问质量 (tcping 2026/12/21)

1. cdn.pypy.dance
![cdn.pypy.dance](imgs/tcping-cdn-cf.png)

2. 806bb815.cdn.pypy.dance
![806bb815.cdn.pypy.dance](imgs/tcping-cdn-kt.png)

3. 703d8929.cdn.pypy.dance
![703d8929.cdn.pypy.dance](imgs/tcping-cdn-sk.png)

4. dance.judy.moe
![dance.judy.moe](imgs/tcping-cdn-jd.png)


### 3.其他信息

- **封面**：pypydance通过api获取视频封面 例如 `https://api.pypy.dance/thumb?id=2048`
- **速率限制**：cdn.pypy.dance存在速率限制，每分钟60次，超过会被临时禁制访问，这个速率配置似乎是使用了cloudflare的速率限制，其他的cdn没有配置速率限制
- **CDN协议**：pypydance的所有cdn仅支持http协议，api支持https协议

## 第二章、问题出在哪里？

pypydance的无论是 `api.pypy.dance` 还是 `cdn.pypy.dance` 都使用了 cloudflare，绝大多数网络问题出现在这里。
cloudflare作为一家撑起半个互联网的网络公司，在全球有超级多的计算中心，但是在中国大陆没有。按照上一章pypydance如何加载视频的分析来看，中国大陆的用户访问的服务全都是cloudflare的（api使用cloudflare，cdn不符合分流标准仍然使用cloudflare），但是cloudflare在中国大陆的访问质量并不是很好，为什么会这样？

Cloudflare 使用一种叫 Anycast 的技术。简单说就是：同一个 IP 对应多个入口。正常情况下，Cloudflare 会根据你的位置，把你分配到最近的数据中心。每一个数据中心都使用IATA三字地区码来标注，例如 SJC（圣何塞） SEA（西雅图） ICN（首尔） NRT（东京）HKG（香港），假设你位于日本，给你分配到NRT，位于香港分配到HKG，一切都看起来很好。

[What is Anycast DNS? | How Anycast works with DNS](https://www.cloudflare.com/learning/dns/what-is-anycast-dns/)

但是当你位于中国大陆，不同运营商的线路不同，这个分配往往会跨越很远（你在北京，却给你分配到SJC美国圣何塞的CDN），甚至有的时候为你分配的ip被墙，被污染，所以就出现了用了cdn比不用还慢，减速cdn了属于是。

[移动、电信、联通宽带，访问Cloudflare得到是美国CDN节点，而不是东京、香港这样的低延迟节点？](https://www.zhihu.com/question/1974240160632811566)

对于三大运营商来说，电信、联通一般都是分配到美国或者欧洲的节点，移动可能会分配到香港的节点，但是近年来也开始分配到美国或者欧洲。对于你来说，你的视频请求需要漂洋过海，经过一系列路由的转发，面对长途中各种不确定因素，速度会变慢，延迟会变高，甚至根本加载不出来。这不是你的问题（当然有的宽带线路质量好，即使绕道美国也能凭借力大砖飞达到不错的速度）。

**总结：pypydance 的 API 和 CDN 都走 Cloudflare，但中国大陆三大运营商的线路常被分配到美国或欧洲节点，甚至分配到被墙或被污染的 IP，导致请求漂洋过海、延迟高、速度慢甚至加载失败——这主要是 Cloudflare 分流和线路问题，不一定是你的网络问题。**

## 第三章、如何解决？

### （一）使用代理（第一推荐）

使用代理是最直接最简单的解决办法，通过代理绕过运营商的路线分配，就近使用cloudflare的算力中心。
VRChat内置的UnityPlayer和AVPro是默认使用系统代理的，一般 香港/新加坡/韩国/日本 的代理节点的速度都不错。不过注意cdn.pypy.dance的分流措施会根据你的代理而变化，如果你使用日本或者韩国的代理，请确保你的代理访问其他cdn（特别是806bb815.cdn.pypy.dance）的速度也不错。

通常你不需要使用IP质量非常好的代理，因为那样会增加你跳舞的成本，你的代理只需要能够以差不多的速度访问cloudflare就可用了。使用你的代理访问 `https://speed.cloudflare.com/` 进行测速，查看cloudflare为你分配的机房位置和上下行速度。香港/新加坡都临近cloudflare的机房（HKG/SIN），而日本/韩国临近pypydance的cdn源站，两者基本可以保证你的稳定（前提是你的代理是稳定的，如果动不动就坏的话还是换一个吧）。

推荐配置的规则，以clash-verge为例

```yaml
- "DOMAIN-SUFFIX,806bb815.cdn.pypy.dance, 代理（最好是日韩节点）"
- "DOMAIN-SUFFIX,703d8929.cdn.pypy.dance, 代理（最好是日韩节点）"
- "DOMAIN-SUFFIX,api.pypy.dance, 代理（香港/新加坡/日本/韩国等）"
# ↓ 这个写在带有前缀的cdn后面不然就先匹配了
- "DOMAIN-SUFFIX,cdn.pypy.dance, 代理（香港/新加坡/日本/韩国等）"
- "DOMAIN-SUFFIX,dance.judy.moe, 代理（最好是台湾节点）"
```

### （二）换源 （第二推荐）
替换视频源在某些情况下可以解决加载问题，第一章我们说到pypydance有多个cdn，这些cdn上的视频内容是一致的，如果cdn.pypy.dance对于你的访问质量较差，而其他cdn的速度可以接受，在本地实现换源是很好的方案。

如果你并不清楚你访问其他cdn的速度如何，可以分别访问
- [http://806bb815.cdn.pypy.dance/9J4QexXpgY4.mp4](http://806bb815.cdn.pypy.dance/9J4QexXpgY4.mp4)
- [http://703d8929.cdn.pypy.dance/9J4QexXpgY4.mp4](http://703d8929.cdn.pypy.dance/9J4QexXpgY4.mp4)
- [http://dance.judy.moe/9J4QexXpgY4.mp4](http://dance.judy.moe/9J4QexXpgY4.mp4)
视频是否能够加载？播放是否卡顿？拖动是否卡顿？如果允许可以测试下载速度查看峰值带宽和平均带宽，使用网络测试软件例如Reqable测试解析时间，首字节时间等。选择出对你来说速度不错的CDN。
![Reqable](imgs/reqable.png)

如果你找到了一个访问质量稳定的CDN，如何替换？按照分流规则中国大陆并不会分配到这些CDN，不过既然是你的设备，你自然有办法可以控制！

#### 使用Hosts偷梁换柱
之前说过，hosts可以让一个域名解析到我们指定的IP地址，从而让VRChat与我们指定的地址建立连接，我们可以把cdn.pypy.dance的地址解析到其他cdn的地址，正巧的是（806bb815.cdn.pypy.dance，703d8929.cdn.pypy.dance，dance.judy.moe）都是使用A记录指向唯一的公网ipv4地址，分别如下:

- 806bb815.cdn.pypy.dance: 221.150.69.181
- 703d8929.cdn.pypy.dance: 61.255.192.152
- dance.judy.moe: 125.228.118.93

*以上解析记录截止到撰写日期，并不代表不会变化，如果你要使用这种方案，请先查看解析地址，使用`https://www.itdog.cn/tcping`查看一个域名在全国的解析情况，例如`https://www.itdog.cn/tcping/806bb815.cdn.pypy.dance`*

因为cdn.pypy.dance和其他cdn的协议，端口，路径完全一样，所以通过修改hosts的方式就可以绕开cdn.pypy.dance的分流，直接与这三个cdn中的某一个建立连接。
例如经过你的测试 `806bb815.cdn.pypy.dance` 对于你来说访问质量不错，那么查找其ipv4地址为 `221.150.69.181`
在hosts文件 (`C:\Windows\System32\drivers\etc\hosts`) 追加
```text
221.150.69.181 cdn.pypy.dance
```
这样vrchat访问`http://cdn.pypy.dance/...mp4`时，实际握手的是`221.150.69.181:80`，即访问`http://806bb815.cdn.pypy.dance/...mp4`，实现偷梁换柱。

**优点：简单易操作。 缺点：hosts是全局的，使用浏览器等访问cdn.pypy.dance时实际上访问的也是其他cdn（不过这确实也没什么对吧）**

#### 使用mitmproxy拦截并转发

mitmproxy是一个本地抓包和网络分析工具，支持Python脚本，可以捕获VRChat的流量然后修改，从而实现更可控的换源。

> [!IMPORTANT]
> 这种方法需要你掌握一些网络知识和编程能力，你需要为mitmproxy安装证书来支持https，这种方案也不可避免会让整个系统的网络请求速度受影响，所以除非你要制作自动化程序，不建议这种方案。

```py
from urllib.parse import urlsplit, urlunsplit
from mitmproxy import ctx, http

MIRROR_CDN_PYPY = "http://806bb815.cdn.pypy.dance"

def configure(updated) -> None:
    if ctx.options.connection_strategy != "lazy":
        ctx.options.connection_strategy = "lazy"

def request(flow: http.HTTPFlow) -> None:
    host = flow.request.pretty_host
    if host == "cdn.pypy.dance":
        handle_pypydance_cdn(flow)

def redirect(flow: http.HTTPFlow, url: str) -> None:
    flow.response = http.Response.make(302, b"", {"Location": url})

def handle_pypydance_cdn(flow: http.HTTPFlow) -> None:
    r = flow.request
    src = r.url
    dst = mirror_url(src, MIRROR_CDN_PYPY)
    redirect(flow, dst)
```
*以上代码仅供参考，你需要安装mitmproxy库，使用*
```bash
pip install mitmproxy
```

#### 借助Better-VRChat-Ytdlp配置视频规则

VRChat使用其自带的yt-dlp.exe处理视频，如果对这个yt-dlp进行修改，就可以实现换源，这种方案是仅VRChat有效，不会影响到设备上的其他程序，是一种精细化的处理方案，查看: [Better-VRChat-Ytdlp](https://github.com/kiyonya/better-vrchat-ytdlp)

配置 `ytdlp-config.yaml` :
```yaml
rules:
    direct:
        - '*://cdn.pypy.dance/*'
        - '*://806bb815.cdn.pypy.dance/*'
    # ...
    override:
        '*://cdn.pypy.dance/*': http://806bb815.cdn.pypy.dance${path}${query}
    # ...
```


### （三）进行Cloudflare IP优选 + Hosts

Cloudflare IP优选简单来说就是从 Cloudflare 公网 IP 段中挑出对你线路最快的节点，Cloudflare公开了自己的公网IP地址段，查看 [Cloudflare IP Ranges](https://www.cloudflare.com/ips/)，这个范围是巨大的，所以我们需要借助工具来帮忙筛选，筛选后的ip通过hosts覆盖的方式优化访问。

> 什么是Hosts覆盖？
> 电脑并不知道 cdn.pypy.dance 这样的域名对应的是什么IP地址，需要进行dns查询，查询到的ip地址可能是线路质量不好的。hosts文件是系统自带的一张ip/域名映射表，在hosts里面的域名会使用hosts里写好的ip，绕过dns解析。所以我们可以挑选出质量较好的ip，写入hosts文件，这样当VRChat访问pypydance相关域名的时候就会访问质量较好的ip，优化访问速度和延迟。Windows设备的hosts文件位于 `C:\Windows\System32\drivers\etc`

#### 使用 Cloudflare Speed Test

Cloudflare Speed Test（https://github.com/XIU2/CloudflareSpeedTest）是一个自选优选 IP和测试 Cloudflare CDN 延迟和速度的工具，使用这个工具测试出对于你延迟和速度最好的ip，**具体使用方式查看项目文档**。

1. 进行测试

```text
IP 地址           已发送  已接收  丢包率  平均延迟  下载速度(MB/s)  地区码
104.27.200.69     4      4       0.00   146.23    28.64          LAX
172.67.60.78      4      4       0.00   139.82    15.02          SEA
104.25.140.153    4      4       0.00   146.49    14.90          SJC
104.27.192.65     4      4       0.00   140.28    14.07          LAX
172.67.62.214     4      4       0.00   139.29    12.71          LAX
104.27.207.5      4      4       0.00   145.92    11.95          LAX
172.67.54.193     4      4       0.00   146.71    11.55          LAX
104.22.66.8       4      4       0.00   147.42    11.11          SEA
104.27.197.63     4      4       0.00   131.29    10.26          FRA
172.67.58.91      4      4       0.00   140.19    9.14           SJC
```

例如你的测试结果是这样的，那么`104.27.200.69`为质量较好的IP，

2. 修改hosts
   我们在hosts文件末尾追加`104.27.200.69`和对应的主机名（使用记事本打开即可）

```text
104.27.200.69 api.pypy.dance
104.27.200.69 cdn.pypy.dance
```

之后保存（可能会因为记事本没有管理员权限而保存失败，请使用管理员权限）

3. 刷新dns缓存

```bat
ipconfig /flushdns
```

**这个方法并非是一劳永逸，IP的质量并不是固定的，Cloudflare以及你的运营商会根据流量状态动态调整，在晚高峰部分IP的质量会出现明显下降，当这个IP速度变慢或者无法访问时，你需要重复上述步骤测试出一个新的可用IP，这种方式除了加速pypydance以外也可以用来加速其他使用Cloudflare的网站**

### （四）使用VRChat-DanceAssistant
[VRChat-DanceAssistant（https://github.com/oreochromis/VRChat-DanceAssistant）](https://github.com/oreochromis/VRChat-DanceAssistant)
VRChat-DanceAssistant支持为 PyPyDance、WannaDance和DuDu FitDance跳舞房提供本地视频缓存、队列预加载和永久曲库管理，详细查看[使用教程](https://github.com/oreochromis/VRChat-DanceAssistant/blob/main/%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B.md)和[介绍视频](https://www.bilibili.com/video/BV1t8pS6LEb6/) 

VRChat-DanceAssistant内置了Cloudflare 优选IP测试，同时支持队列预加载，在绝大多数情况下可以满足需求
*注：VRChat-DanceAssistant通过hosts方式将VRCHAT的请求解析到本地服务器，利用设备80端口，80端口为HTTP，通常会被占用，需要结束对应进程*
![VRChat-DanceAssistant 优选IP测试](imgs/VRChat-DanceAssistant.png)

### （五）EO/ESA边缘加速 + 本地代理转发

> [!IMPORTANT]
> 这种方式需要你有一定的建站经验，可能还需要你拥有可以被解析的域名

这种方案是利用腾讯云EdgeOne加速Cloudflare CDN，腾讯云EdgeOne提供免费计划，通过EdgeOne对pypydance的服务进行加速，如果你的域名已经备案，可以使用国内的边缘节点大幅提升加速效果。

[EdgeOne 免费计划](https://edgeone.ai/zh/get-free-plan)

1. 在EdgeOne绑定你的域名，使用CNAME接入EdgeOne，在你的域名DNS添加EO的TXT解析记录，等待EO验证。

2. 添加一条域名
![EO 配置](imgs/EO.png)

- Domain name 填写希望解析的名称 例如 `pypydance-cdn.example.com`
- Origin settings 填写源站 即 `cdn.pypy.dance`
- Origin protocol 填写HTTP (cdn.pypy.dance仅支持http)
- Origin HOST header 选择自定义，填写 `cdn.pypy.dance` （填写源站的主机名）

3. 添加CNAME解析
通过你的域名DNS提供商添加 `pypydance-cdn.example.com` 的 CNAME记录到 EO 提供的值，例如 `pypydance-cdn.example.com.dnse3.com`，等待解析生效。

4. （可选）为`pypydance-cdn.example.com`配置TLS证书

5. 使用 mitmproxy 镜像，代码参考 [使用mitmproxy拦截并转发](#使用mitmproxy拦截并转发)。

*你可以按照同样原理加速`api.pypy.dance`或者其他舞蹈房*

### （六）本地化存储
将pypydance的视频存储在本地磁盘，运行一个本地服务器，视频从本地磁盘读取，这是目前最稳定的解决方案，同时也是成本最高的。

#### 关于VRChat公开房间域名白名单阻止加载本地视频的解决方法
当位于公开房间/群组公开房间时，VRChat为了确保安全，仅加载VRChat内置的和地图作者要求的域名，来自其他域名的视频并不会被加载，也就是域名白名单。

VRChat会通过 `--exp-allow` 和 `--wild-allow` 参数将地图白名单和官方白名单传递给yt-dlp，目前已知的官方白名单如下：

```text
.facebook.com
.nicovideo.jp
.twitch.tv
.vimeo.com
.youku.com
.youtube.com
.v-market.work
.vrcdn.live
.vrcdn.video
.furality.online
.xr-marketplace.com
.uroom.online
.vket.chat
.poly.jp
.vazar.jp
.catsudon.net
.fbcdn.net
.sndcdn.com
.ttvnw.net
.twitchcdn.net
.jtvnw.net
.googlevideo.com
.mixcloud.com
.midcircuitcdn.com
.hyperbeam.com
.hyperbeam.dev
.vrcdn.cloud
.topaz.chat
.virtualokinawa-on-demand.contents.work
.yizmarkia.com
.sa-vrc-media.com
.gugenka-media.com
.nci-system.com
.v-inc.jp
.gugenka-media.jp
.github.io
.vazarapi.com
.disbridge.com
```

但是如果你使用本地化存储，你的服务器大概是 `http://localhost:...` 或者 `http://127.0.0.1:...`，显然 `localhost` `127.0.0.1` 不在白名单上，本地方式会失效。

但是 **VRChat的检查是顾头不顾腚的**，他只会检查域名的主机名是否匹配，对于协议端口则不会检查，我们只需要用一个处于官方白名单的根域名，起一个大概率不会冲突的名字，在本地hosts将这个域名指向127.0.0.1即可

`.topaz.chat` 位于白名单 那么 `this-is-a-fake-domain.topaz.chat` VRChat也会判定为在白名单， `this-is-a-fake-domain.topaz.chat:11451` 也会判定在白名单 

假设你的本地服务器运行在 `http://127.0.0.1:40960`
在 hosts 里追加
``` text
127.0.0.1 this-is-a-fake-domain.topaz.chat
```
之后使用 Better-VRChat-Ytdlp 配置覆写规则
```yaml
rules:
    override:
        http://127.0.0.1:40960/*: http://this-is-a-fake-domain.topaz.chat:${port}${path}${query}
```
VRChat拿到的链接 `http://this-is-a-fake-domain.topaz.chat:40960/file/dxtDrwlWY20.mp4`，检查主机名符合 `.topaz.chat` 判定通过，之后交给视频播放器，视频播放器使用本地hosts解析后就变成了 `http://127.0.0.1:40960/file/dxtDrwlWY20.mp4`，从而绕过VRChat的公开房白名单，加载了本地的文件。

## LICENSE
本文档基于 MIT 协议开源