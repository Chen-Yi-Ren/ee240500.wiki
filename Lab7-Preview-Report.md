# Lab7 Preview Report 
### Topics
* Source code debugger 
* System emulator (e.g., QEMU) 

### Source code debugger
* **Introduction**  
  這是用來偵測程式碼是否有出錯，並可以用來協助發現錯誤地方的程式，而在linuux系統中常見的除錯器有兩種，分別是「GDB」和「DBX」，在我們的實驗中用的是「GDB」，GDB的全名是 GNU Debugger，是具有可以支援多種語言的免費除錯軟體，當要編譯程式時，要加上-g的選項，然後他共有三種選項，分別是-g1、-g2、-g3，數字愈大，除錯的級別就愈高，另外他還有一個優點就是它具有移攜性，在很多類Unix的系統中，他都可以被使用；接著另一種除錯軟體是「DBX」，雖然它的優點跟「GDB」很相似，但是在網上找了一下資料後，發現他的普及度好像沒有比GDB高，因此就先不介紹。
* **Related parts of our lab**  
   當我們要寫程式的時候，程式難免會出現錯誤，這時如果沒有一個好的除錯軟體的話，這樣子要找到一個bug可能需要耗費許多的時間，或甚至找不到，因此我們要安裝跟學這個除錯軟體來幫助我們，並提申我們的工作效率。
* **Questions about the topic or our lab**
    目前沒有問題。

### System emulator (e.g., QEMU)
* **Introduction**  
  這是一種模擬處理器的軟體，透過模擬其他平台，就能夠執行其平台上的軟體，而我們在這堂課使用的是QEMU，相較於其他的模擬軟體(例如：Bochs)，他擁有跨平台的特性跟接近真實硬體的模擬速度，所以我們的lab就使用他。
* **Related parts of our lab**  
   因為我們要在板子上跑程式，為了減少板子出錯的機率，我們先在QEMU上模擬板子跑程式了內容，然後如果出現Bug的話，再利用GDB來DEBUG，有了這一步驟後，就可以先驗證程式的正確性，之後把程式訂正後放在板子，如果還出現BUG的話，就可以從非程式方面的地方開始找哪裡出了錯誤，因此對於我們驗可說是非常有用。
* **Questions about the topic or our lab**
 目前沒有問題。