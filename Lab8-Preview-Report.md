# Lab8 Preview Report 
### Topics
* Linux device driver 
* GPIO and I2C 

### Linux device driver
* **Introduction**  
  Linux device driver是介於實體設備和程式間的一個橋樑，他記本上是屬於kernel，根據其類型，又可以分成3種，分別是「character device driver」、「block device driver」、「network device driver」，這三個的主要判別方法就是data傳輸的方法，首先是「character device driver」跟「block device driver」，他們兩個傳輸data的方法都是用硬體傳送，不過前者傳送時data的數量是不固定的，而後者傳送時卻會一次傳送固定數量的data過去硬體，相較於前面兩者，「network device driver」則是使用網路這個媒介來運輸data，也因此叫做「network device driver」。
  另外就device driver又分成兩種，分別是「virtual device driver」跟「physical device driver」，前者主要是透過system call來跟硬體乎動，而後者則是透過I/O port來存取並控制實體硬體裝置。
* **Related parts of our lab**  
 本實驗室用的是「character device driver」的scull，藉由透過使用device driver，使我們更了解硬體跟程式間到底是怎麼形成互動的。
* **Questions about the topic or our lab**  
  目前沒有喔。

### GPIO and I2C
* **Introduction**  
 GPIO全名是「General Purpose I/O」，顧名思義就是透過input output腳來執行訊號的輸入與輸出，一般來說I/O腳的定義都是數位的，也就是一朝0跟1來進行輸入跟輸出。
 I2C全名為「Inter-Integrated Circuit」，是一種串列通訊匯流排，I2C在傳送資料的過程中會有3種型態，分別是開始信號、結束信號跟應答信號，其判讀依據是根據SDA(串列資料線)跟SCL(串列時鐘線)的不同，其功能主要是用來提申傳輸的速度。
* **Related parts of our lab**  
   因為這堂課會需要用到跟其他硬體設備做連結，傳輸資料到設備上讓他執行我們所要的指令，因此為了好好的完成我們的指令，傳輸速度跟傳輸方法都是需要學的，以便之後如果出現了甚麼問題，才有辦法找到。
* **Questions about the topic or our lab**
 目前沒有問題。   