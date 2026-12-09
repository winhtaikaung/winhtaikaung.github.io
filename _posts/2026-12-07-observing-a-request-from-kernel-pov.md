---
title:  Observing tcp hand shake of a request with bpf
description: About the reque
author: win
date: 2026-12-07 11:33:00 +0800
categories: [Request, TCP ]
tags: [Request,TCP, bpf,]
pin: true
math: true
mermaid: true
image:
 path: https://images.unsplash.com/photo-1529078155058-5d716f45d604
 alt: data-tables 
 
---

# TCP Handshake တခု ကို bpf tools အသုံးပြု၍ လေ့လာခြင်း 

ကျွန်တော်ကိုယ် တိုင် လဲ အရင်က `curl` နဲ့ပဲဖြစ်ဖြစ်၊ Browser နဲ့ပဲဖြစ်ဖြစ် Server တစ်ခုကို လှမ်းချိတ်လိုက်ရင် App ထဲက `app.get()` ဒါမှမဟုတ် `connection` event ကနေ စတယ်လို့ ထင်တတ်ကြပါတယ်။ တကယ်တော့ အဲဒီမတိုင်ခင်မှာ Network Cable ထဲကနေ Linux Kernel ထဲအထိ အဆင့်ပေါင်းများစွာ ဖြတ်သန်းခဲ့ရပါတယ်။

ဒီလို အသေးစိတ်တွေကို ကိုယ်တိုင် ပြဿနာ မတက်ဖူးသေးဘဲ၊ ကိုယ်တိုင် မကြုံဖူးသေးဘဲ ဘယ်သူမှ ကြိုပြောမပြတတ်ကြပါဘူး။ *Connection* တွေ နှေးတာ၊ Timeout ဖြစ်တာ၊ ဒါမှမဟုတ် Load များလာတဲ့အခါ Connection တွေ Drop ဖြစ်သွားတာမျိုး ကြုံမှသာ "ဪ... အောက်ခြေမှာ ဒါတွေ ဖြစ်နေတာပါလား" ဆိုပြီး သတိထားမိကြတာပါ။

ဒီနေ့တော့ bpf tools ကို သုံးပြီး Port `3001` မှာ Runနေတဲ့ Node.js Backend Server တစ်ခုဆီ Request တစ်ခု ဘယ်လို ရောက်လာလဲ Request ကနေ ဆိုတာထက် Packet တွေ ကို Linux Kernel တခုက ဘယ်လိုmanage လုပ်လဲ ကြည့်ကြမယ်။ 

ဒီ Experiment မှာ သုံးထားတဲ့ Code တွေ ကို AI သုံးပြီး ရေးသားထားပါတယ် ။

---

## Problem of Observability Gap 

ဒီလို မျိုးတွေ ကို သိချင်ပေမယ့် ကျွန်တော်တို့ ကြုံရတဲ့ အဓိက ပြဿနာက Observability Gap ပါ။ အများအားဖြင့် တော့ Request တခုလုပ်တိုင်း TCP Handshake 3 way လုပ်တယ် အဲ့ဒီအတွက် နှေးစေတယ် ဒီလောက်ပဲ အပေါ်ယံပဲ သိတယ် အလုပ်သဘာဝအရလဲ သိဖို့မလို သလိုဖြစ်နေတာလဲ ပါတာကိုး ပြသနာ အများစု က Server Application log တွေ၊ Debnugging Tool တွေက App ဆီ ရောက်ပြီးမှ အလုပ်တွေကို ပြပေးနိုင်ပေမဲ့၊ Network ထဲက Packet တစ်ခုဟာ Linux Kernel ထဲမှာ ဘယ်လို File Descriptor / Socket ဖြစ်လာလဲ၊ SYN Queue နဲ့ Accept Queue တွေမှာ ဘယ်လောက် ကြာနေလဲ၊ ဘယ်နေရာမှာ နှေးနေလဲ ဆိုတာကို သာမာန်ဆို မြင်နိုင်ဖို့ တော့ခက်ပါတယ်။ ဒီနေရာမှာ BPF tools လေးတွေကတော့ kernel ကို Access လုပ်ဖို့ တည်ဆောက်ထားတာဖြစ်လို့ သူတို့ ကိုသုံးပြီး တော့ Probe နဲ့ ကြည့်လို့ရပါတယ်။ 

---

ဒီနေရာမှာ Kernelထဲက  namespaces တွေအကြောင်းကို နည်းနည်းရှင်ိးပြချင်ပါတယ်။ Linux Kernel မှာ သူ့သက်ဆိုင်ရာ Function အလိုက် namespaces တွေခွဲထားပါတယ်။ 
TCP handshake ကတော့ networknamespace မှာ အဓိက လုပ်ဆောင်တာဖြစ်ပြီး ဘာလို့လဲဆိုတော့ Socket listing တွေ Routing Table, Connection Tracking Table တွေ စတဲ့ networking နဲ့ ဆိုင်တာ မှန်သမျှ Kernelကအဲ့ထဲမှာပဲ ကြည့်ပါတယ်။ 

### Request တခု ဘယ်လို ဖြစ်လာလဲ

ကျနော်တို့ ပြောမယ့် ဟာက Network Layer (L4) ကနေ Application Layer L7 ထဲ ကို Request တခုဘယ်လိုရောက်လာလဲ ဆိုတာကိုပြောမှာပါ။ စာတွေရှည်မှာစိုးလို့ Layer 1 - 3 ထဲမှာ ဖြစ် တာတွေတော့ မပြောပြတော့ ဘူး။ 

1. **Cable / Wire ပေါ်က Signal:**  `curl` လိုမျိုး Request ပို့တဲ့  Client ဘက်ကနေ တကယ့် Request မထွက်လာခင်မှာ  TCP `SYN` Packet တစ်ခု ထွက်လာပြီး Network Cable (သို့မဟုတ် Loopback `lo` Interface) ကနေတစ်ဆင့် Server ဘက်ကို ရောက်လာပါတယ်။ ဒီအချိန်မှာ Server ကတော့ port တခုမှာ Listen လုပ်ပြီး တာနဲ့  Epoll မှာ Event Register လုပ်လိုက်ပါတယ်။ ပြီးရင် Epoll ကို  Notify လုပ်ဖို့ ပြောထားတယ်။ 
2. **Kernel Network Stack နဲ့ `softirq`:** Packet ရောက်လာတာနဲ့ Linux Kernel က `softirq` (Software Interrupt) နဲ့ ဖမ်းယူပြီး Network Stack ထဲ ထည့်ပါတယ်။
3. **SYN Queue:** Kernel က ယာယီ Request Socket တစ်ခု ဖန်တီးပြီး **SYN Queue** ထဲ ထည့်ပါတယ်။ ပြီးရင် `SYN-ACK` ပြန်ပို့ပါတယ်။
4. **Accept Queue:** Client ဘက်က နောက်ဆုံး `ACK` ပြန်ပို့လာတဲ့အခါ Kernel က စစ်ဆေးပြီး Connection (`ESTABLISHED`) ဆိုတာနဲ့ **Accept Queue** ထဲ ရွှေ့ပေးလိုက်ပါတယ်။
5. **App ဆီ ရောက်ခြင်း:** Data တွေ ပါလာရင် Receive Buffer (`rcvbuf`) ထဲ ထည့်ပြီး၊ `epoll` ကနေတစ်ဆင့် Node.js Main Thread ကို Connection ကို consume လုပ်လို့ရပြီလို့ Notify လုပ်ပါတယ် ။ အဲဒီနောက်မှ App က `accept()` ခေါ်ပြီး Connection ကို ဆွဲထုတ်ယူပါတယ်။

### What is Epoll

Epoll ဆိုတာက Event Polling System ကိုခေါ်တာပါ။  Kernel ထဲမှာRegister လုပ်ထားသမျှ Event တွေ အကုန်လုံး ကို စောင့်တယ် Eventတခုဖြစ်လာရင် notify လုပ်ပေးပါတယ်။ 
မျက်လုံးထဲ မြင်အောင် ပြောရရင် Register Event ရှိရင် လာပြောမယ် မရှိရင် လာမပြောဘူး။  

### Sequence Diagram 

```mermaid

sequenceDiagram
    autonumber
    actor Client as Client (e.g., curl)
    participant Wire as Network Cable / lo Interface
    participant Kernel as Linux Kernel (Network Stack)
    participant App as Server App (Node.js Main Thread)

    Note over Client,App: Initial State: Server socket is in LISTEN state

    Client->>Wire: 1. Sends TCP SYN packet
    Wire->>Kernel: Packet arrives at NIC / lo interface
    Note right of Kernel: 2. Kernel captures packet via softirq<br/>and passes it to the Network Stack

    Note right of Kernel: 3. Creates temporary request socket<br/>Places in SYN Queue (state: SYN_RECV)
    Kernel-->>Client: Sends SYN-ACK

    Client->>Kernel: 4. Sends final ACK (via Wire / softirq)
    Note right of Kernel: Validates final ACK (tcp_check_req)<br/>Upgrades to ESTABLISHED & moves to Accept Queue

    opt Payload Data Included
        Client->>Kernel: Sends HTTP payload (ACK + PSH)
        Note right of Kernel: 5. Queues data in Receive Buffer (rcvbuf)
    end

    Kernel-->>App: Wakes up Node.js Main Thread via epoll
    App->>Kernel: Calls accept()
    Kernel-->>App: Pops connected socket from Accept Queue
```

### Questions For Interviews
ဒိနေရာမှာ Request တခုလုံး ကို တခါတည်း ပို့တာလားဆိုရင် မှားပါတယ် ဘာလို့လဲဆိုတော့ Request တခုလုံးကို အကြီးအသေးပေါ်မူတည်ပြီး Chunkလေးတွေခွဲ ပို့ပါတယ်။ ဒီ လိုChunkလုပ်တာကို client ဖက်ကလုပ်ပြီးတော့ 
Chunk Size လေးတွေကို တော့ MTU (Maximum Transmission Unit) ပေါ်မှာမူတည်ပြီးတွက်ချက်ပါတယ်။ 


---

## Dissect in Network OSI Layers 

ကျနော် ပြောခဲ့တဲ့ ဒီ Connection လမ်းကြောင်းကို OSI 7 Layers နဲ့ ယှဉ်ကြည့်ရင် ဒီလို မြင်ရပါမယ်။

| OSI Layer | Functions | Log / Traces | Protocol Data Unit |
| --- | --- | --- | --- |
| **Layer 1: Physical** | Electrical / optical signal တွေ Cable ပေါ်မှာ သွားတယ်။ | Packet တွေ စတင် ထွက်ပေါ်လာတဲ့ အခြေခံ လမ်းကြောင်း လို့ပြောလို့ရတယ်။   | ဒီနေရာမှာ bits တွေပဲ 01001001 တွေပဲ သွားနေတာ |
| **Layer 2: Data Link** | Data Frame တွေ တည်ဆောက်ပြီး NIC(Network Interface) ကျနော်ပြထားတဲ့ Log အရဆို (`lo`) ကနေ `softirq` နဲ့ CPU ဆီ ပို့တယ်။ | `lo: softirq on cpu 3` ဆိုပြီး CPU 3 ပေါ်မှာ ဖမ်းယူတာကို တွေ့ရတယ်။ | ဒီနေရာမှာ Frames လို့ခေါ်တယ် ဘာလို့လဲဆိုတော့ Frames က bits မဖြစ်ခင် မရောက်ခင် လိုအပ်တဲ့ Layer 7 - 2 မှာပါတဲ့  information တွေ Encapsulate လုပ်ထားလို့ လို့ပြောလို့ရတယ်။ Layer 2 ကအဓိကကတော့ Node တခုနဲ့ တခုပို့ဖို့ အတွက် အဓိက လုပ်တဲ့ နေရာပဲ။ MAC Address information တွေပါတယ် |
| **Layer 3: Network** | Source နဲ့ Destination IP Address တွေကို ကြည့်ပြီး Routing လုပ်တယ်။ | `IP/TCP` Packet အဖြစ် လမ်းကြောင်း ခွဲပို့တယ်။ | ဒီနေရာမှာတော့ Packet တွေဖြစ်လာပြီ IP,ICMP လိုမျိုး Protocol တွေ အဓိက သုံးကြတယ် |
| **Layer 4: Transport** | TCP က 0 ကနေ 65535 ကြားမှာရှိတဲ့ Port မှာ အလုပ်လုပ်ပါတယ်။  Handshake (`SYN`, `SYN-ACK`, `ACK`)၊ Queue တွေကို ထိန်းချုပ်တယ်။ Client နဲ့ Server ကြား Connection State (`CLOSE` → `SYN_SENT` → `SYN_RECV` → `ESTABLISHED`) ကို ထိန်းတယ်။  | `SYN QUEUE`, `ACCEPT QUEUE` နဲ့ `RECV QUEUE` လို့ Log တွေ မှာမြင်ရမယ်။ ACK PSH  နဲ့ Payload Data တွေ `rcvbuf`  ထဲ ဝင်လာတယ်။ ပြီးရင်တော့ Node.js / Express App ကို `epoll` notify လုပ်တာနဲ့  `accept()` function ကို invoke လုပ်ပြီ Accept Queue ကနေConnection ကို pop လုပ်လိုက်တာကို တွေ့ရမှာဖြစ်တယ် | ဒီနေရာမှာ တော့ TCP ကို Segments လို့ခေါ်ပြီး (UDP) ကိုတော့ Datagrams လို့ခေါ်တယ်  |
| **Layer 5: Session** | ဒီနေရာမှာတော့ RPC လိုမျိုး Application နဲ့ ဆိုင်တဲ့ communication level တွေကို  manage လုပ်တယ် | -  | RPC |
| **Layer 6: Presentation** | TLS Encryption/Decryption ကို manage လုပ်တယ် Data တွေ ကို သေချာFormat ပြန်စီတာမျိူး mime type လိုမျိုး တွေဘာ အမျိူးအစားဆိုဘာဆိုပြီး ပြတာမျိုး လုပ်ပေးတယ် |  |  TLS |
| **Layer 7: Application** | တကယ့် Application တွေကို ဒီ Layer မှာ Serve လုပ်ကြပါတယ်။  | | HTTP, FTP,SSH  |

---

## Lets Get hands on 

ဒီExperiment မှာ Node.js server လေးတခုကို `bpftrace` နဲ့ probe လုပ်ထားတာပါ 

### 1. Run ခဲ့တဲ့ Command များ

```bash
# bpftrace script ကို execute permission ပေးပြီး port 3001 ကို trace လုပ်ခြင်း
sudo chmod +x traces/hand_shake_queue.bt
sudo ./traces/hand_shake_queue.bt 3001

```

```bash
# Port 3001 ရဲ့ queue အခြေအနေကို real-time စောင့်ကြည့်ခြင်း
watch -n 0.1 'ss -lnt sport = :3001'

```

```bash
# User-space network system call (epoll_wait, accept4 စတာတွေ) ကို strace နဲ့ စစ်လို့ရပါတယ်
strace -e trace=network -p <pid>

```

### 2. Detailed `bpftrace` Log (`hand_shake_queue.bt`)

```text
Attaching 16 probes...
Tracing handshake + queues on port 3001... Ctrl-C to stop
SEQ   PRB         +ms         Δus  EVENT
#1    P1       69336     69336079  [CLIENT] CLOSE -> SYN_SENT (Sending SYN)
#2    D2       69336           23  [STACK]  lo: softirq on cpu 3 (node) -> IP/TCP 40626 -> 3001 SYN  len 80
#3    D2       69336            8  [STACK]  lo: softirq on cpu 3 (node) -> IP/TCP 3001 -> 40626 ACK  len 60
#4    P1       69336          448  [CLIENT] CLOSE -> SYN_SENT (Sending SYN)
#5    D2       69336           21  [STACK]  lo: softirq on cpu 3 (node) -> IP/TCP 52718 -> 3001 SYN  len 60
#6    P3       69336            9  [KERNEL] SYN QUEUE -> sending SYN-ACK (tcp_v4_send_synack)
#7    D2       69336            4  [STACK]  lo: softirq on cpu 3 (node) -> IP/TCP 3001 -> 52718 SYN ACK  len 60
#8    P4       69336            5  [CLIENT] SYN_SENT -> ESTABLISHED (Received SYN-ACK, sending ACK)
#9    D2       69336            4  [STACK]  lo: softirq on cpu 3 (node) -> IP/TCP 52718 -> 3001 ACK  len 52
#10   P5       69336            2  [KERNEL] tcp_check_req -> final ACK received, adding to accept queue
#11   P2       69336            3  [SERVER] LISTEN -> SYN_RECV (SYN in SYN queue)
#12   P6       69336            6  [SERVER] SYN_RECV -> ESTABLISHED (Handshake complete, in accept queue)
#13   D2       69336          255  [STACK]  lo: softirq on cpu 3 (node) -> IP/TCP 52718 -> 3001 ACK PSH  len 500
#14   P8       69336           16  [KERNEL] RECV QUEUE <- 448 bytes queued (unread 448, rcvbuf 131072)
#15   D2       69336            4  [STACK]  lo: softirq on cpu 3 (node) -> IP/TCP 3001 -> 52718 ACK  len 52
#16   P7       69337          594  [NODE]   MainThread (pid 19496) popped connection from accept queue 

```

### 3. Simplified Queue Log (`queue.bt`)

```text
------------------------------------------------------------
[1] SYN QUEUE: Kernel received SYN. Sending SYN-ACK.
[2] ACCEPT QUEUE: Final ACK received. Connection moved to Accept Queue.
[3] EPOLL: epoll_wait returned! Popping connection from Accept Queue.
------------------------------------------------------------

```

Log ထဲမှာ ကျွန်တော်တို့ သတိထားမိတဲ့ အချက်က Kernel ဘက်က အလုပ်တွေ (`#6` မှာ `9μs`၊ `#10` မှာ `2μs`) ဟာ Microsecond အနည်းငယ်ပဲ ကြာပေမဲ့، `#16` မှာ Node.js MainThread က Accept Queue ထဲကနေ Connection ဆွဲထုတ်ဖို့ နိုးလာတဲ့ အချိန်က `594μs` ကြာပါတယ်။ ဒါဟာ Kernel က အရမ်းမြန်ပြီး User-space App ဘက်မှာ Context Switch / Event Loop ကြောင့် အချိန်ပိုကြာနိုင်တယ် ဆိုတာကို ပြနေတာပါ။

---

## Configs Good to Know (သိထားသင့်တဲ့ Kernel Config များ)

Traffic များလာတဲ့ Server တွေမှာ Linux Default Limit တွေကြောင့် Connection တွေ Drop ဖြစ်တတ်ပါတယ်။ `sysctl` ကနေ ဒီ Parameter တွေကို ချိန်ညှိထားသင့်ပါတယ်။

| Parameter | Default | High Traffic အတွက် အကြံပြုတန်ဖိုး | ဘာလုပ်ပေးလဲ |
| --- | --- | --- | --- |
| `net.core.somaxconn` | `4096` | `8192` သို့မဟုတ် `16384` | **Accept Queue ရဲ့ အများဆုံး Size** ဖြစ်ပါတယ်။ App ဘက်က `listen(backlog)` ကို ဒီထက် များများ ပေးထားလည်း Kernel က ဒီတန်ဖိုးနဲ့ ကန့်သတ်ထားပါတယ်။ |
| `net.ipv4.tcp_max_syn_backlog` | `1024` | `4096` သို့မဟုတ် `8192` | **SYN Queue** ရဲ့ အများဆုံး Size ဖြစ်ပါတယ်။ Traffic ရုတ်တရက် တက်တာ ဒါမှမဟုတ် SYN flood တွေကို ခံနိုင်ရည် ရှိစေပါတယ်။ |
| `net.ipv4.tcp_rmem` | `4096 87380 6291456` | `4096 87380 16777216` | TCP Receive Buffer ရဲ့ Min, Default, Max Size တွေ ဖြစ်ပါတယ်။ App က `read()` မခေါ်ခင် Data ပိုများများ Buffer ထဲ ထည့်ထားနိုင်အောင် Max ကို တိုးပေးနိုင်ပါတယ်။ |
| `net.ipv4.tcp_tw_reuse` | `0` | `1` | `TIME_WAIT` ဖြစ်နေတဲ့ Socket တွေကို Outgoing Connection အသစ်တွေအတွက် ပြန်သုံးခွင့် ပေးပါတယ်။ |

> **သတိပြုရန် အချက်:** အမှန်တကယ် အသုံးဝင်တဲ့ Accept Queue Size ဟာ `min(app_listen_backlog, net.core.somaxconn)` ဖြစ်ပါတယ်။ ဒါကြောင့် App ထဲမှာ `65535` လို့ ပေးထားပြီး `somaxconn` က `4096` ပဲ ရှိနေရင် `4096` ပဲ ရပါမယ်။

---

## Summary (အနှစ်ချုပ်)

* TCP 3-way Handshake (`SYN` → `SYN-ACK` → `ACK`) တစ်ခုလုံးကို **Linux Kernel** ကပဲ ကိုင်တွယ်ပြီး အဲဒီအချိန်မှာ သင့် Application က အိပ်ပျော်နေတုန်း (မနိုးသေး) ဖြစ်ပါတယ်။
* **SYN Queue** (Half-open connection များ) နဲ့ **Accept Queue** (Handshake ပြီးသွားပြီး `accept()` စောင့်နေသော connection များ) ဆိုပြီး Queue နှစ်ခု သီးခြား ရှိပါတယ်။
* Handshake ပြီးတာနဲ့ Kernel က Accept Queue ထဲ ထည့်ပြီး Event Loop (`epoll` / `libuv`) ကို လှမ်းနှိုးပါတယ်။
* Kernel လုပ်ဆောင်ချက်တွေက Microsecond အနည်းငယ်သာ ကြာပေမဲ့ Application ဘက်က `accept()` ခေါ်ဖို့ နှေးနေရင် Queue ပြည့်ပြီး Connection တွေ Drop ဖြစ်သွားနိုင်ပါတယ်။
* `bpftrace` လို eBPF Tool တွေသုံးခြင်းဖြင့် အောက်ခြေ Kernel အဆင့်မှာ တကယ်ဖြစ်ပျက်နေတဲ့ အခြေအနေကို ရှင်းရှင်းလင်းလင်း မြင်တွေ့နိုင်ပါတယ်။

---

## References (ကိုးကားရန် Link များ)

1. [bpftrace Reference Guide](https://github.com/iovisor/bpftrace/blob/master/docs/reference_guide.md)
2. [Linux Kernel TCP / IP Sysctl Documentation](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt)
3. [RFC 793: Transmission Control Protocol](https://datatracker.ietf.org/doc/html/rfc793)
4. [Brendan Gregg's Linux Performance](https://www.brendangregg.com/linuxperf.html)
5. [Node.js libuv Design Overview](https://docs.libuv.org/en/v1.x/design.html)
6. [Namespaces](https://blog.nginx.org/blog/what-are-namespaces-cgroups-how-do-they-work)