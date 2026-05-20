# DMIT BBR 怎么开启：三分钟搞定拥塞控制，附 CN2 GIA 套餐全览与提速实战

买了 DMIT 的 VPS，线路是真不错——CN2 GIA 双向、CMIN2、联通 AS9929，这些你在别家同价位很少能凑齐。

问题是，光有好线路，不开 BBR，带宽跑不满。丢包率一高，你的连接就开始抖，梯子断，SSH 卡。这篇文章就一件事：把 DMIT BBR 开启的完整步骤说清楚，同时顺手整理一下 DMIT 当前的套餐，帮你判断值不值得买。

---

## 什么是 BBR？为什么 DMIT 上开它尤其有用

BBR（Bottleneck Bandwidth and Round-trip time）是 Google 开源的 TCP 拥塞控制算法，从 Linux 内核 4.9 开始内置，但默认不一定开启。

它做的事情说简单也简单：改变 TCP 怎么判断"网络拥塞了"。传统算法（比如 CUBIC）靠的是丢包才开始降速，丢包了才踩刹车。BBR 不等丢包，而是主动探测带宽和延迟，保持吞吐量在最优区间，少排队、少积压。

这对 DMIT 用户来说特别实际。CN2 GIA 线路延迟低没错，但跨太平洋的物理距离是固定的，晚高峰时段中间节点的拥堵依然存在。开了 BBR，体感最明显的两个变化：传输大文件时速度更稳，以及搭梯子用流媒体时缓冲减少。

不开白不开，而且操作本身就是两条命令的事。

---

## DMIT BBR 开启前的准备：确认你的内核版本

DMIT 的 VPS 全线使用 KVM 虚拟化，这一点很重要——KVM 支持自定义内核，也就是说 BBR 在这里可以直接用。OpenVZ 架构的机器另说，DMIT 不是 OpenVZ，不用担心。

SSH 登录你的 DMIT VPS 之后，先跑这个：

bash
uname -r


看到类似 `5.10.0-28-amd64` 或者 `6.1.0-21-amd64` 这样的输出，说明内核在 4.9 以上，BBR 模块已经在里面了，直接开就行。

如果版本确实低于 4.9（这在 DMIT 的系统镜像上基本碰不到，他们提供的 Debian 11/12 和 Ubuntu 20.04/22.04 默认内核都够），那需要先升级内核，步骤会稍微复杂一点，后面会说。

---

## DMIT BBR 开启：正式步骤

### 方法一：现代系统直接启用（推荐）

适合 Debian 10+、Ubuntu 18.04+，这也是 DMIT 后台最常见的系统选项。

**第 1 步：检查 BBR 是否已经跑起来了**

bash
sysctl net.ipv4.tcp_congestion_control


如果输出是 `net.ipv4.tcp_congestion_control = bbr`，恭喜，已经开了，下面不用看了。

如果输出是 `cubic`，继续往下。

**第 2 步：写入 BBR 配置**

bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf


**第 3 步：让配置生效**

bash
sysctl -p


**第 4 步：验证**

bash
lsmod | grep bbr


有输出（类似 `tcp_bbr   ...`）说明模块已加载，BBR 跑起来了。再确认一遍：

bash
sysctl net.ipv4.tcp_congestion_control
sysctl net.core.default_qdisc


两行分别输出 `bbr` 和 `fq`，就彻底没问题了。

---

### 方法二：内核版本低于 4.9 时先升级内核

DMIT 的系统模板基本不会碰到这种情况，但如果你用的是老 Debian 或者自己重装过系统，可能遇到。

这里用 Debian 为例：

**第 1 步：更新系统**

bash
apt update && apt upgrade -y


**第 2 步：安装更新内核**

bash
apt install linux-image-amd64 -y


**第 3 步：更新 GRUB 并重启**

bash
update-grub
reboot


重启后 `uname -r` 确认新内核版本，然后按方法一开启 BBR。

---

### 开启后实测感受说两句

我自己用 DMIT 洛杉矶 Premium 套餐，开 BBR 前后对比过。长连接传文件的时候，速度的稳定性明显变好——不是峰值变高了，而是不再那么容易出现几秒钟降到很低然后又爬上来的情况。延迟本身 BBR 改变不了，ping 值该多少还是多少，但实际用起来的"卡感"少了一些。

说实话，如果你买的是 Tier 1 这种国际线路，BBR 的改善感可能一般。但 CN2 GIA 和 CMIN2 这些优化线路配合 BBR，效果确实能感受到。

---

## BBR 和 FQ 是什么关系？

`net.core.default_qdisc=fq` 里的 fq 是 Fair Queue（公平队列调度器），和 BBR 是配套使用的。

BBR 本身是拥塞控制算法，决定"发多少数据"；FQ 是队列调度器，决定"怎么排队发出去"。两个配合，发包节奏更均匀，不容易出现突发大包把缓冲区打爆的情况。所以标准做法是两个一起写，不要单独开 BBR 而忽略 FQ 这行。

---

## DMIT 套餐对比：买之前先看这张表

买 VPS 开 BBR 是一回事，买哪个套餐是另一回事。DMIT 产品线不少，第一次进官网确实容易看晕。

👉 [查看 DMIT 所有套餐与当前价格](https://www.dmit.io/aff.php?aff=13832)

三个机房，三条线路，下面依次说。

---

### 洛杉矶（LAX）— 主力机房

#### Premium 线路（LAX.Pro）— 三网 CN2 GIA 优化

| 套餐 | CPU | 内存 | 存储 | 流量 | 带宽 | 价格 |
|------|-----|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1000GB | 1Gbps | $37.99/季 |
| Pocket | 2核 | 2GB | 40GB SSD | 1500GB | 4Gbps | $56.70/季 |
| STARTER | 2核 | 2GB | 80GB SSD | 3000GB | 10Gbps | $38.90/月 |
| MINI | 4核 | 4GB | 80GB SSD | 5000GB | 10Gbps | $76.90/月 |
| MICRO | 4核 | 4GB | 160GB SSD | 7000GB | 10Gbps | $99.90/月 |
| MEDIUM | 6核 | 8GB | 160GB SSD | 15000GB | 10Gbps | $219.90/月 |
| LARGE | 8核 | 16GB | 320GB SSD | 25000GB | 10Gbps | $2759.40/半年 |
| GIANT | 12核 | 24GB | 640GB SSD | 50000GB | 10Gbps | $839.90/月 |

👉 [选择 LAX Premium 套餐](https://www.dmit.io/aff.php?aff=13832&pid=100)

#### Eyeball 线路（LAX.EB）— CMIN2 性价比之选

| 套餐 | CPU | 内存 | 存储 | 流量 | 带宽 | 价格 |
|------|-----|------|------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1500GB | 2Gbps | $37.99/季 |
| Pocket | 2核 | 2GB | 40GB SSD | 3000GB | 4Gbps | $56.70/季 |
| STARTER | 2核 | 2GB | 80GB SSD | 5000GB | 10Gbps | $38.90/月 |
| MINI | 4核 | 4GB | 80GB SSD | 10000GB | 10Gbps | $76.90/月 |
| MICRO | 4核 | 4GB | 160GB SSD | 14000GB | 10Gbps | $99.90/月 |
| MEDIUM | 6核 | 8GB | 160GB SSD | 30000GB | 10Gbps | $219.90/月 |

👉 [选择 LAX Eyeball 套餐](https://www.dmit.io/aff.php?aff=13832&pid=189)

#### Tier 1 线路（LAX.T1）— 国际线路，价格最低

纯国际路由，不含中国优化。预算紧、用途不涉及回国的，可以从这里入手。WEE 年付套餐 $36.9/年，配置够跑个小站或者做测试用。

👉 [查看 LAX Tier 1 套餐](https://www.dmit.io/aff.php?aff=13832)

---

### 香港（HKG）— 延迟最低，价格最贵

香港机房对国内用户最直观的优势就是延迟——洛杉矶 ping 国内大概 150-160ms，香港能低到 30-50ms 左右。但价格也贵不少，Premium 系列的 TINY 套餐 $39.90/月，同样配置在洛杉矶算下来也就十几块钱。

如果你的应用对延迟特别敏感（比如实时同步、游戏、低延迟 API 调用），香港值。纯粹搭梯子看流媒体，洛杉矶够了。

👉 [查看香港 HKG 套餐](https://www.dmit.io/aff.php?aff=13832)

---

### 东京（TYO）— 亚太场景的另一个选择

东京机房线路用的是 CN2 GIA + AS9929 + CMI 组合，和香港 Premium 定位类似。对日本 IP 有需求、或者需要覆盖日本/东南亚用户的，东京是自然选择。价格介于洛杉矶和香港之间。

👉 [查看东京 TYO 套餐](https://www.dmit.io/aff.php?aff=13832)

---

## 怎么选套餐：一个简单判断框架

预算够、对国内访问质量要求高 → **洛杉矶 Premium（LAX.Pro）**，三网双向 CN2 GIA，配合 BBR 使用效果最稳。

预算有限但还想要点中国优化 → **洛杉矶 Eyeball（LAX.EB）**，CMIN2 线路，同等价格流量给得更多。

不需要国内优化、想要最便宜的入门方案 → **洛杉矶 Tier 1（LAX.T1）**，年付 $36.9 起步，适合轻量用途。

延迟要求极高，预算不限 → **香港 Premium（HKG.Pro）**，延迟最低，价格也最高。

---

## 常见问题

**Q：DMIT 的 VPS 默认有没有开 BBR？**

A：不一定，要看系统镜像。Ubuntu 22.04 和 Debian 12 有时候是开的，有时候不是。最稳的做法是按上面的步骤检查一下，确认输出是 bbr 再放心用。

**Q：开 BBR 需要重启 VPS 吗？**

A：不需要。`sysctl -p` 直接生效，不用重启。内核版本本来就低、需要升级内核的情况才需要重启。

**Q：BBR 和 BBR Plus、BBR2 有什么区别，DMIT 上用哪个？**

A：原版 BBR 已经够用。BBR Plus 是第三方改版，BBR2 还在开发阶段，生产环境用原版最稳。DMIT 的 KVM 架构支持这些，但没必要折腾改版，原版开起来就行。

**Q：流量超限后 DMIT 会怎么处理？**

A：不会直接停机。超出月度流量限额后，会限速到 1-50Mbps 不等（具体看套餐），不是断网。这个政策对很多人来说比直接暂停服务友好。

**Q：DMIT 支持什么付款方式？**

A：支付宝、微信、PayPal 都支持，国内用户付款没有门槛。

---

## 最后说两句

DMIT BBR 开启这件事本身不难，三四条命令的事。难的是弄清楚为什么要开，以及开完之后验证它确实跑起来了。

买 DMIT 的人大多看中的是线路。CN2 GIA 的钱没有浪费在 VPS 性能上，而是实实在在用在了网络资源上。这种情况下，BBR 是把这条线路的潜力进一步释放出来的操作——不开，相当于买了辆好车一直堵在停车场里。

套餐方面，热门的 LAX.Pro TINY 和 Pocket 库存不稳定，看到有货就入手。LAX.EB 系列相对好买，流量给得也更大，性价比用户的主要选择。

👉 [前往 DMIT 查看当前有货套餐](https://www.dmit.io/aff.php?aff=13832)
