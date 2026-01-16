# dae讲解

## 一、dae 是什么 & 适合用在什么场景

### 1️⃣ dae 简介

- dae 是一个基于 **eBPF + TProxy** 的高性能透明代理
- 不依赖 iptables 规则堆叠，**性能高、稳定性强**
- 天然支持 **进程分流 / DNS 分流 / 域名嗅探**

### 2️⃣ dae 适合的使用场景

- Linux 桌面 / 服务器 **全局透明代理**
- 软路由 / 网关代理整个局域网
- 需要 ​**精细分流规则**（CN 直连、AI/国外走代理）
- 高并发、长时间运行场景

> 一句话总结：  
> **dae 更偏向“系统级代理”，不是给新手点点鼠标用的**

---

## 二、dae 配置文件整体结构

### 1️⃣ 配置文件分块思想

dae 的配置是​**模块化结构**，每一块只负责一件事：

|模块|负责什么|
| ------| -------------------------------|
|​`global`|dae 的运行方式 & 网络接管方式|
|​`dns`|DNS 解析、DNS 分流、防污染|
|​`subscription`|从订阅源获取节点|
|​`node`|手动定义节点|
|​`group`|节点如何分组 & 负载均衡|
|​`routing`|最终决定流量去哪|

### 2️⃣ 标准配置骨架（先给整体印象）

```dae
global { }
dns { }
subscription { }
node { }
group { }
routing { }
```

> ​**讲解重点**​：  
> dae 的逻辑是：  
> **DNS → 节点 → 分组 → 路由 → 出站**

---

## 三、global：决定 dae “怎么跑”

### 1️⃣ global 是什么

- global 决定 **dae 怎么接管系统流量**
- 只要这里配置错，**后面全白搭**

### 2️⃣ 讲解重点（讲这几个就够）

#### ▸ 接口绑定

```dae
lan_interface: eth0
wan_interface: auto
```

- lan\_interface：代理 **局域网设备**
- wan\_interface：代理 **本机流量**
- ​`auto`：让 dae 自动判断出口网卡

#### ▸ 代理模式（最重要）

```dae
dial_mode: domain / domain+ / domain++
```

讲解顺序建议：

|模式|适合谁|
| ----------| ------------------------|
|ip|不用 dae DNS|
|domain|**推荐，大多数人**|
|domain+|DNS 不走 dae|
|domain++|强制嗅探，CPU 换准确率|

> 一句话讲清楚：  
> **dae 的强项在 domain 系列，不在 ip**

#### ▸ 日志

```dae
log_level: debug
```

- 配置问题 → 一定要 debug

---

## 四、dns：dae 的“灵魂组件”

### 1️⃣ 为什么 dae 的 DNS 非常重要

- dae 的**域名分流**完全依赖 DNS
- DNS 决定：  
  👉 这是 CN？  
  👉 要不要代理？  
  👉 会不会被污染？

### 2️⃣ 上游 DNS（upstream）

```dae
upstream {
  alidns: 'udp://223.5.5.5:53'
  cfdns: 'tcp+udp://1.1.1.1:53'
}
```

讲解点：

- 可以定义 **多个 DNS**
- DNS 本身也能走代理分流

### 3️⃣ DNS 分流逻辑（routing.request）

```dae
request {
  qname(geosite:cn) -> alidns
  fallback: cfdns
}
```

讲解思路：

- **先匹配规则**
- 命中就用指定 DNS
- 没命中走 fallback

### 4️⃣ DNS 防污染（routing.response）

```dae
response {
  ip(geoip:private) && !qname(geosite:cn) -> googledns
}
```

讲清楚一句话就够：

> **国外域名却返回内网 IP**  **=**  **污染**

---

## 五、subscription：节点来源

### 1️⃣ subscription 的定位

- 只是 **节点来源**
- 解析后的节点 → 自动加入 node 池

### 2️⃣ 订阅 tag 的意义

```dae
sub_airport_1: 'https://xxx'
```

- tag \= **分组筛选用**
- routing 不直接用 subscription

### 3️⃣ dae 支持的订阅格式（重点说限制）

- SIP008
- txt
- base64
- urlencode

⚠️ 不完全兼容 Clash / Sing-box

---

## 六、node：单个节点定义

### 1️⃣ node 是什么

- node \= **一个具体代理节点**
- 可以来自 subscription
- 也可以手写（调试最方便）

### 2️⃣ 示例

```dae
hy2: "hysteria2://user:pass@host:443/"
```

讲解重点：

- tag 是节点名字
- URI 决定协议 & 参数

---

## 七、group：

### 1️⃣ group 的作用

- routing **永远指向 group**
- group 决定：

  - 用哪些节点
  - 怎么选节点

### 2️⃣ 最常用策略讲解

```dae
policy: min_moving_avg
```

|策略|说明|
| ------------------------| ----------|
|random|随机|
|fixed|固定|
|min|最近一次|
|min\_moving\_avg|**推荐**|
|min\_avg10|更稳但慢|

### 3️⃣ 过滤器 filter（核心）

```dae
filter: subtag(xxx) && name(keyword: 新加坡)
```

讲清楚三种就够：

- subtag
- name / keyword
- regex

---

## 八、routing

### 1️⃣ routing 的核心规则

- **从上到下匹配**
- 第一个命中即停止

### 2️⃣ 常见内置出站

|出站|用途|
| -----------------| ------------|
|direct|直连|
|block|拒绝|
|must\_direct|DNS 不劫持|
|group名|走代理|

### 3️⃣ 推荐讲解顺序

#### ▸ 系统保护规则（一定放最前）

```dae
dip(geoip:private) -> direct
dip(224.0.0.0/3) -> direct
```

#### ▸ CN 直连

```dae
domain(geosite:cn) -> direct
dip(geoip:cn) -> direct
```

#### ▸ 特殊服务

```dae
domain(suffix: openai.com) -> ai
```

#### ▸ 兜底

```dae
fallback: proxy
```

> 讲解金句：  
> **routing 就是：谁先抢到规则，谁说了算**

---

## 九、完整思路总结

> dae 的整体逻辑是：  
> **DNS 先判断 → routing 决定方向 → group 选节点 → node 负责连接**

---

‍
