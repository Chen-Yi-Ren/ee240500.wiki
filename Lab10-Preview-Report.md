# Lab10 Preview Report 
### Topics
* Motor controls with microcontrollers 
* Compass sensors

### Motor controls with microcontrollers
* **Introduction**  
 顧名思義，這就是利用microcontrollers來控制馬達的一種方式，英文稱為「Intelligent Motor Controller」， 他利用微處理器來將馬達旋轉的力矩跟其負載互相配合，以此來減少作功，引此當馬達要做長時間的運作下，就可以有效地節省能源，也會減少許多無用的作功(例如：樂、噪音)。
* **Related parts of our lab**  
   在這一次的lab中，我們要開始使用馬達，因此我們要先知道其中的運作原理，來理解為何這個東西是這樣運作的。
* **Questions about the topic or our lab**
 目前沒有喔。   

### Compass sensors
* **Introduction**  
  Compass sensors中文是叫做電子羅盤，大體來說可以分為兩種，一種是平面電子羅盤，另一種是三維電子羅盤，兩者的差異就是三維電子羅盤內有加裝傾角感測器，因此如果有傾斜的情形發生的話，三圍電子羅盤就會進行計算，不會使得水平方向的數值受到影響，然而平面電子羅盤就會因為傾斜的緣故而導致數值產生錯誤。
  而他所依靠的原理就是利用地磁場的變化，以三維電子羅盤為例，他主要是由三維磁阻感測器、雙軸傾角感測器跟MCU所組成的，就由偵測到的磁場強度經過分析跟加以放大後，我們就可以得知目前的位子。
* **Related parts of our lab**  
   本次實驗中我們用的是HMC5883L的compass sensor，他是屬於三維電子羅盤，我們利用它來幫我們做讀取三維空間的資料，感覺有點像之前的三軸加速器，但不同的是偵測的方式，有了空間的資料後，我們之後就可以依據這股資料來完成我們final project要做的事。
* **Questions about the topic or our lab**
 目前沒有問題   