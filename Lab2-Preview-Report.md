# Lab2 Preview Report 
### Topics
* Booting process of an embedded system board
* OS kernel and file system 

### Booting process of an embedded system board
* **Introduction**  
  一開始我們要先下載並更新U-boot到這次實驗要用的板子上Nitrogen6X，而當中的步驟呢，就要先下載檔案，解壓縮，把當中的檔案複製到SD卡上，接著把SD卡插入板子中，其中要注意的是，在放檔案進SD卡前要先分割SD卡的區域，再接下來就是用RS-232 to USB來連接電腦跟板子，再過來就消除之前U-boot的紀錄，並新增新的U-boot，跟設定好U-boot的網路。
* **Related parts of our lab**  
   這可以說是這堂實驗課的基本，要是沒有事先把這些程式安裝並設定好，在這之後的實驗中必定會狀況百出，導致之後無法在時間內做完實驗，因此必須先確保整個流程的正確性，以防留下後患。
* **Questions about the topic or our lab**
    目前沒有任何問題。
*

### OS kernel and file system
* **Introduction**  
  首先還是先下載檔案和解壓縮，並把檔案複製到SD卡上，一樣要記得在SD卡上分割出16MB的fat並記得要把lba那格打勾，接著一樣把SD卡插進板子上，此時如果你的板子啟動成功就會出現"nitrogen6x login"，登錄成功後就是要設定板子的IP位子跟GATE，並確認是否連線成功，全部完成後可以試著用RAMDISK來登錄看看，基本上是差不多，只是要安裝一些東西而已。
* **Related parts of our lab**  
   之後的課程中會需要用到遠程操控的東西，因此必須要先安裝這些東西來為未來的實驗來鋪設。
* **Questions about the topic or our lab**
     目前沒有任何問題。
*