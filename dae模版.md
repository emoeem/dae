# dae模版

```undefined
########################
# 全局配置
########################
global {
    # 日志
    log_level: info

    ########################
    # 网络接口
    ########################
    lan_interface: eth0
    wan_interface: auto
    auto_config_kernel_parameter: true

    ########################
    # 连接策略（非常关键）
    ########################
    # 国内用户必须用 domain++
    dial_mode: domain++
    sniffing_timeout: 0

    ########################
    # 节点健康检查（只测“能否出国”）
    ########################
    tcp_check_url: "https://www.cloudflare.com/cdn-cgi/trace"
    tcp_check_http_method: GET

    check_interval: 90s
    check_tolerance: 300ms
}

########################
# 订阅
########################
subscription {
    airport: "https://你的订阅地址"
}

########################
# DNS（防污染）
########################
dns {
    ipversion_prefer: 4

    upstream {
        alidns:  "https://dns.alidns.com/dns-query"
        tencent: "https://doh.pub/dns-query"
    }

    routing {

        ########################
        # DNS 请求阶段
        ########################
        request {

            # 广告
            qname(geosite:category-ads-all) -> reject

            # 国内域名
            qname(geosite:cn) -> alidns

            # 其他
            fallback: tencent
        }

        ########################
        # DNS 响应阶段（防污染）
        ########################
        response {

            # 非国内域名却返回中国 IP
            ip(geoip:cn) && !qname(geosite:cn) -> tencent

            fallback: alidns
        }
    }
}

########################
# 节点分组
########################
group {

    # 主代理组（自动）
    proxy {
        policy: min_moving_avg
        tcp_check_url: "https://www.cloudflare.com/cdn-cgi/trace"
    }

    # 稳定组（IEPL / 专线）
    stable {
        filter: name(keyword: IEPL)
        policy: fixed(0)
    }

    # AI 专用（示例：新加坡）
    ai {
        filter: name(keyword: 新加坡)
        policy: min_moving_avg
    }
}

########################
# 路由规则
########################
routing {

    ########################
    # 系统组件直连（防环路）
    ########################
    pname(NetworkManager, dnsmasq, systemd-resolved) -> must_direct

    ########################
    # 本地 / 私有 / 多播
    ########################
    dip(geoip:private) -> direct
    dip(224.0.0.0/3, 'ff00::/8') -> direct

    ########################
    # DNS 本身必须直连
    ########################
    dip(223.5.5.5, 119.29.29.29) -> must_direct
    domain(dns.alidns.com, doh.pub) -> must_direct

    ########################
    # 国内直连
    ########################
    domain(geosite:cn) -> direct
    dip(geoip:cn) -> direct

    ########################
    # GitHub / CDN 稳定
    ########################
    domain(suffix:github.com) -> stable
    domain(suffix:githubusercontent.com) -> stable
    domain(suffix:githubassets.com) -> stable
    domain(suffix:jsdelivr.net) -> stable

    ########################
    # AI 服务
    ########################
    domain(suffix:openai.com) -> ai
    domain(suffix:claude.ai) -> ai

    ########################
    # QUIC 策略（核心）
    ########################
    # UDP 443 不进代理：
    # 国内 = HTTP/3
    # 国外 = 自动回退 TCP
    l4proto(udp) && dport(443) -> direct

    ########################
    # 最终兜底
    ########################
    fallback: proxy
}

```

‍

‍

‍

# 一、全局配置 `global {}` —— dae 的“性格”

```dae
global {
    log_level: info
```

### ① `log_level: info`

- ​`info`​ \= 日常使用最合适
- ​`debug` 会刷屏、影响性能
- 出问题再临时改成 `debug`

---

```dae
    lan_interface: eth0
    wan_interface: auto
    auto_config_kernel_parameter: true
```

### ② 网卡设置

- ​`lan_interface: eth0`

  - dae 监听 **内网入口**
  - 填你路由器 / 主机的 LAN 网卡
- ​`wan_interface: auto`

  - dae 自动识别出口网卡
  - 防止 PPPoE / WireGuard 变化导致断流
- ​`auto_config_kernel_parameter: true`

  - 自动调内核参数（`rp_filter`​, `ip_forward` 等）
  - **99% 的人都应该开启**

---

```dae
    dial_mode: domain++
    sniffing_timeout: 0
```

### ③ dial\_mode（最关键）

|模式|含义|结果|
| ------| ----------------| ------------|
|​`ip`|只看 IP|国内会误判|
|​`domain`|域名优先|不够稳|
|​**​`domain++`​** |域名 + IP 回退|**大陆最佳**|

👉 **为什么必须 domain++？**

- 中国网络：

  - DNS 污染
  - CDN IP 混乱
- ​`domain++`​ \=  
   **“能用域名就用，实在不行才看 IP”**

---

```dae
    tcp_check_url: "https://www.cloudflare.com/cdn-cgi/trace"
```

### ④ 节点健康检查

- **只测：能不能稳定出国**
- ​`cdn-cgi/trace`：

  - 快
  - 不重定向
  - 不依赖复杂 TLS

❌ 不测百度 / 163  
✅ 因为你选节点是为了「翻」

---

# 二、订阅 `subscription {}`

```dae
subscription {
    airport: "https://你的订阅地址"
}
```

- dae 会自动拉取节点
- ​`airport` 只是名字，可以随便改
- 一个订阅 → 多个节点 → 后面用 `group` 管

---

# 三、DNS —— **防污染核心**

```dae
dns {
    ipversion_prefer: 4
```

### ① 强制 IPv4

- 国内 IPv6 很多节点不稳定
- CF / GFW 对 IPv6 更容易出问题

---

```dae
    upstream {
        alidns:  "https://dns.alidns.com/dns-query"
        tencent: "https://doh.pub/dns-query"
    }
```

### ② 上游 DNS 选择

- **只用国内 DoH**
- 优点：

  - 快
  - 不被墙
  - 不容易被 TCP reset

---

## DNS 请求阶段

```dae
request {
    qname(geosite:category-ads-all) -> reject
```

### ③ DNS 层广告拦截

- 广告域名 **直接不解析**
- 比 HTTP 阶段拦截更干净

---

```dae
    qname(geosite:cn) -> alidns
```

### ④ 国内域名 → 国内 DNS

- 避免走 CF 造成：

  - 慢
  - IP 不匹配

---

```dae
    fallback: tencent
```

### ⑤ 其他域名

- 用国内 DoH
- **不是翻墙用的 DNS**

---

## DNS 响应阶段（防污染）

```dae
ip(geoip:cn) && !qname(geosite:cn) -> tencent
```

### ⑥ 反污染规则（非常重要）

含义是：

> **如果一个“国外域名”却返回了“中国 IP”→ 认为被污染**

然后：

- 用备用 DNS 重查

---

# 四、节点分组 `group {}`

```dae
proxy {
    policy: min_moving_avg
}
```

### ① 主代理组

- 自动选：

  - 延迟低
  - 抖动小
- **不是最快，是最稳**

---

```dae
stable {
    filter: name(keyword: IEPL)
    policy: fixed(0)
}
```

### ② 稳定组

- 适合：

  - GitHub
  - 更新
  - 长连接
- ​`fixed(0)`​ \= 固定第一个

---

```dae
ai {
    filter: name(keyword: 新加坡)
}
```

### ③ AI 专用

- 新加坡：

  - 对 OpenAI / Claude 延迟低
  - 稳定性好

---

# 五、路由规则（最重要）

## ① 防止自杀式循环

```dae
pname(NetworkManager, dnsmasq, systemd-resolved) -> must_direct
```

👉 防止 dae 把 **系统 DNS 自己代理自己**

---

## ② 本地直连

```dae
dip(geoip:private) -> direct
```

- 192.168.x.x
- 10.x.x.x

---

## ③ DNS 本身直连

```dae
domain(dns.alidns.com, doh.pub) -> must_direct
```

👉 **DNS 再进代理**  **=**  **死循环**

---

## ④ 国内直连（核心）

```dae
domain(geosite:cn) -> direct
dip(geoip:cn) -> direct
```

👉 保证：

- 百度不卡
- 国内 APP 不慢

---

## ⑤ GitHub 稳定策略

```dae
domain(suffix:github.com) -> stable
```

- 不追求速度
- 追求：

  - clone 不断
  - CI 不掉

---

## ⑥ AI 分流

```dae
domain(suffix:openai.com) -> ai
```

- AI 和普通网页 **分组**
- 防止被普通流量拖慢

---

## ⑦ QUIC 策略

```dae
l4proto(udp) && dport(443) -> direct
```

### 这句在干什么？

- **禁止 UDP 443 进代理**

效果：

|场景|结果|
| ----------| -----------------------------|
|国内网站|HTTP/3（快）|
|国外网站|QUIC 被阻断 → 自动退回 TCP|

👉 **这是最稳的“国内 QUIC + 国外 TCP”方案**

---

## ⑧ 最终兜底

```dae
fallback: proxy
```

- 前面没命中的
- 全部走代理

---
