# Lab4 Preview Report 
### Topics
* Network file systems  

### Network file systems
* **Introduction**  
  Network file systems 簡稱NFS，是一種分散式檔案系統，他最主要的功用就是運用網路，使得不一樣的機器以及作業系統可以分享檔案，有點像是現在的雲端，但不一樣的點是NFS允許其他機器掛載。NFS主要是使用RPC來運作，而RPC指的是遠程程序呼叫系統的簡稱，他可以在用戶要執行程式時，先呼叫遠端電腦來幫忙執行一些內容，然後再將結果傳回去用戶端，使得在處理大量城市時就顯得這種系統十分便利。
* **Related parts of our lab**  
   這一個LAB要做的是用網路來開機板子，不像之前用的是SD卡，而是運用網路來達成，為了達到此目的，我們選擇使用NFS來達成目的，就跟介紹一樣，因NFS可以讓用戶端的系統掛載遠端電腦，因此我們先把板子需要的作業系統先放在電腦裡面當成遠端電腦，然後透過NFS，讓板子連上電腦，使他可以成功開機並且使用，所以NFS在這次LAB中佔有十分重要的角色。
* **Questions about the topic or our lab**
    目前沒有任何疑問
