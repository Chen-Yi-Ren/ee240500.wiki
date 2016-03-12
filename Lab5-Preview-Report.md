# Lab5 Preview Report 
### Topics
* SSH 
* Web framework like ruby on rails, django, etc.

### SSH
* **Introduction**  
 SSH是secure shell的簡稱，它的功能主要是安全的連線主機跟板子，為甚麼說安全的連線呢，因為當資料在運輸的時候，他會先將連線的封包進行加密動作，之後再進行資料的傳輸，因此相較於一般的連線，這種作法將會安全許多，不用擔心會有其他人來盜取，而他主要的運行模式就是會先從server那用「公鑰」進行加密，然後檔案壓縮到個人電腦，再用「私鑰」進行解密，由於公鑰是開放的，因此每個人的能取得，將資訊上傳，但私鑰則是只能自己留著，用來保護自己的主機，此外由於在傳輸過程中檔案會進行壓縮，因此傳輸速度上也會比一般的傳輸軟體要快上一點。
* **Related parts of our lab**  
   在此實驗中，我們會用 Ethernet 來登錄板子而不適用 $ sudo kermit -c 來進去，因此為了確保資料的安全，我們使用SSH來協助我們完成，另外SSH也比使用 kermit 有更大的靈活性，之後就可以少接一條線，來維持桌上的整潔性。
* **Questions about the topic or our lab**
    FRDM-KL25Z只能用windows來更新嗎?

### Web framework like ruby on rails, django, etc.
* **Introduction**  
  他是一種電腦的軟體框架，可以用來協助許多網路程式、及網站的開發，這可以減少共通性開發網頁時的工作負荷。
  他有許多種的程式軟體，例如PHP、Javascript、Python、Ruby、Java，其中ruby on rails就是屬於Ruby，django是屬於Python。
  Ruby on rails的優點就是以自然、簡潔、快速為特色，而且是物件導向的程式設計，並將MVC分離開發，簡化了許多繁複的步驟。
  Django主要是簡化網站的內容，用少少的code來完成網站的建議。
* **Related parts of our lab**  
   因為要在板子上建立httpd server，因此會需要用到一些基本的web framework 的程式語言，因此要先知道這些東西是在處理甚麼的。
* **Questions about the topic or our lab**
     不管甚麼程式語言都可以運用在板子上嗎?還是只有特定的幾種?