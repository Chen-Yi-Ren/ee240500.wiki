# Lab6 Preview Report 
### Topics
* Root file system build tools (do not limited to Linux or Yocto) 

### Root file system build tools (do not limited to Linux or Yocto)
* **Introduction**  
 要安裝root file system時，一開始的步驟都是要陷下載並安裝BusyBox，而他的裡面就是有很多很多個library，許多Linux所需的功能都需要從中取得，接著就是要通過NFS來mount root file system，而之所以使用NFS則是因為我們可以藉由NFS來調整並保留整個file system，不過事前就要先設定好host 和 target 的網路環境，接下來就要build image，而這段時間會非常的漫長，需要耐心的等候，再來就是要使用Yocto-build images，不過在使用前必須先確認裡面東西是否都齊全，有無缺漏，最後就把新的kernel跟root file systems安裝上去，並別忘了在最後記得將一些package放上去，並且測試一下，才能確認是否安裝完成喔。
而選擇Yocto則是因為它有助於自動化封裝檔案、代碼的下載、配置、編譯以及包裝，所以因為它的種種好處，所以使用這程式。
* **Related parts of our lab**  
 因為root file system是一個系統的根本，沒了他裡面系統檔案的管理將會變得很沒效率，因此必須要學會安裝root file system，之後我們才會知道要怎麼用才可以將一個file system 建立起來。  
* **Questions about the topic or our lab**
 他本來不是有內建一個root file system，但為甚麼要重新安裝一個新的?  其中的區別是?   