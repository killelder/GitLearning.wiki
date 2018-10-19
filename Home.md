Welcome to the GitLearning wiki!  
  
Git 在台灣網路上的資源還算豐富,  因此直接參考網路上的中文資料  
(個人覺得網路上的資料還比買來的書讓人淺顯易懂)  
首先可以先參考[Git新手入門教學](https://kopu.chat/2017/01/18/git%E6%96%B0%E6%89%8B%E5%85%A5%E9%96%80%E6%95%99%E5%AD%B8-part-1/)  
裡面寫的蠻詳盡的  
  
這邊只是我自己學習做的筆記  
  
## 設定Git  
> git --version  
> git config --global user.name "xxxxx"  
> git config --global user.email "xxxx@xxx.xxx"  
  
上面是設定身分, 就是當你把code推播出去的時候, 大家才知道這段code是誰推上去的  
global是對整台電腦全域變數做設定, 所以之後git init的時候自動會帶入這個參數  
  
可以使用下面cmd查看  
> git config --list  
  
## 下載專案  
從網誌上看到只要下  
> git clone git@github.com:killelder/Kled_MachineLearning_Note.git  
  
這時因為user name和mail跟github上面設置的不一樣, 出現了下面的error message  
Warning: Permanently added 'github.com,192.30.253.112' (RSA) to the list of known hosts.  
git@github.com: Permission denied (publickey).  
fatal: Could not read from remote repository.  
  
Please make sure you have the correct access rights  
and the repository exists.  
  
有兩個方式, 第一個是要設置公鑰甚麼的(這邊我研究完再回來寫)  
比較簡單的方式是, 使用HTTPS的方式下載(預設是SSH)  
這樣會變成  
> git clone https://github.com/killelder/Kled_MachineLearning_Note.git  
  
Unpacking objects: 100% (4/4), done.  
