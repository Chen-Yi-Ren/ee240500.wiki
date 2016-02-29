# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains
* **Introduction**  
  Cross-compiler 簡單來說就是一種跨平台使用的編譯程式，可以使得我們在電腦輸入的指令，經過cross-compiler後，形成另一個平台系統的指令，而通常這種經過cross-compiler的指令都只能被另一個平台的編譯器處理，而這個的好處就是就是要加快編譯的時間，如果全都由某一方的編譯器處理的話，想必會累積大部分的資源來處理，這樣反而會使得系統變得更慢，所以才運用cross-compiler。
  而toolchain則是指軟體開發中的工具，由於是一個連一個的使用，所以被稱作toolchainl；因此cross-compiler tool chain 就是指cross-compiler的一連串工具包。
* **Related parts of our lab**  
   在我們的實驗中，我們會運用到兩個不同的平台，為了提申兩者間的資料處理速度，因此就運用了這個程式，來協助我們之後的實驗進行速度。
* **Questions about the topic or our lab**
 為甚麼在安裝GCC時，還要安裝G++?
 G++的功用是甚麼?

###CMake
* **Introduction**  
  CMake 是 cross platform make 的縮寫，它是跨平台的自動化建構系統，而它的功能是產生標準的建構檔，因此使用者將更容易地把程式建構於不同的平台上。
* **Related parts of our lab**  
 同樣的，我們的實驗中會運用到不同的平台， 所以應用CMAKE，系統將會執行得更有效率，協助實驗的完成。 
* **Questions about the topic or our lab**
 no question