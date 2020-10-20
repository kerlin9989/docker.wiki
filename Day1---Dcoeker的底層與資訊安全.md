### Docekr定義
Docker設計出來是為了保護 " **1  "個Process**

- 這一個Process在運作時，共用Docker Host的Kernel;
- Docker是局部隔離; 雖然程式隔離，但kernel共用。
- **Kernel共用**；所以一旦Docker的Process被控制就產生Host Kernel被攻陷的危機; 所以**安全需要多著墨;** 也是Docker要學的重點之一。
- 雖然我們在學Docker但是最後，最後我們要Dockerless - Podman ，因為過多的daemon等同資安負擔
( 背景程式，windows 稱service；linux 稱 daemon)

完全隔離(Virtualization):

- Virtual Box, KVM

局部隔離(Container):

- Docker

---

### SETUID 所產生的資安漏洞

- SETUID是賦予某支程式在執行的時候的權限是**以檔案擁有者的權限執行**
- 今天我這支setuid的執行檔，假如我有組合語言能力修改這支執行檔的machine code; 就等同我有root權限
- 所以我們不樂見自己的Linux系統有任何的setuid程式
- 換言之，只要有任何一個Linux user被攻陷；又有系統裡又有setuid的程式；哪就成嚴重破口。
- 檢查看看我們的linux裡面有什麼程式被設定成setuid然後owner又是root?
- 台灣常見的破口，都從網站應用系統進入；尤其喜歡用FRAME WORK的只要被找到漏洞的；

### Capabilities 所產生的資安漏洞

- Linux檔案系統以外，還有一套Capabilities
- 資安漏洞劇本; setcap Python 程式擁有設定uid的能力;
運行os.setuid(0);os.system("/bin/bash")
**Then, you're root now!(俗稱越獄)**
- 變更根目錄路徑的應用
    - 誘捕駭客，當我們發現系統就是很怪時;我們可以建立一個假的根目錄，等待駭客再次進來收集他更改整個系統的檔案資訊

---

### UNSHARE指令
- namespace可以把一個程式做隔離
- 如同一開始所提到，container技術為的是保護一個程序; 也就是把一個程序隔離出來；
docker公司的container技術，其實就是用Linux的name space做出來的
- 任何一台Linux啟動，一定會啟動一個Name space; "**default** name space"
- 現在外面在說不要再用ifconfig這個命令，因為這個命令只能看到default network name space裡面的網路卡資訊; 來取代它的是ip這個命令

### Docker的一些小眉角
- Docker Guest OS 的process 1一定不能被kill(因為他被設計耳朵關掉)
- Docker檔案系統，直接存在Host OS的檔案目錄;換言之，如果我們找到這個目錄；就可以直接塞東西進去到container裡面；為了避免檔案系統被竄改而使用者不知道；Docker會做Digest摘要演算， 來看檔案是否被改變。所以Docker在執行，CPU要夠強。
---

### 虛擬化分三種

- **全虛擬（Full Virtualization）**
    - GuestOS所有的資源都是藉由模擬出來，這樣導致效能低落；因為都需要經過一層的轉譯;
    - 比方你的實體網卡為Intel e1000，但在全虛擬狀態下就變成REALTEK螃蟹卡。
    - Guest的全部資源完全ISOLATION

- **半虛擬（Para-Virtualization）**
    - Guest OS清楚了解，自己是在虛擬環境;(Kernel修正支援的)；

- **直接存取實體資源的技術**
    - CPU VTX-X
    - 周邊裝置 IOMMU
    - 網路 SR-IOU
- **作業系統層虛擬化 （OS-Virtualization）**
    - Docker公司的container技術

![https://github.com/kerlin9989/docker/blob/main/IMG/FVPV.png?raw=true](https://github.com/kerlin9989/docker/blob/main/IMG/FVPV.png?raw=true)

---

### 參考來源

[Virtualization related notes](https://www.peterdavehello.org/2015/03/virtualization-related-notes/?amp)

[AMD(IOMMU) / Intel (VT-d)](http://benjr.tw/3610)

[Virtualization](https://honkai.pixnet.net/blog/post/159199784)

---

### 課堂上的問答
Q: exe被設定成SETUID，駭客只要奪取資料並修改就可以；

- 同學答:  檔案可以設定READ ONLY

- 老師答: 不需要從檔案層級，從DISK DRIVER 下手； 這樣就不被檔案層級

- 權限read only 限制。

Q:建議家庭伺服器主機規格
- CPU 24 CORE /128GB MEMORY UPPER

Q:openstack與k8s差異在哪

- openstack的出生是為了管虛擬機器，k8s是為了管container

---

### 關於同學提到的KEYWORD

SDN 

電磁彈 ， 法拉第屏障(銀行)

---

### 老師額外提到的關鍵字

[Windows Sysinternals](https://docs.microsoft.com/en-us/sysinternals/)以前專門攻擊微軟的駭客所寫的
- MS service Server/Workstation ; Port 445 大多病毒從這進來，關閉這個服務;微軟也一直拔除不了這個遺憾。

軟體驗收
- 成功案例: 南山人壽，請印度公司驗收(印度軟體強項);


GO語言優點

- 擁有C的速度、Python的簡潔、Java物件

- 編譯完後，不需要有相依檔案;因為編譯後，他會自己去LINK到這支主程式





