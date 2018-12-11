Welcome to the GitLearning wiki!  
  
Git 在台灣網路上的資源還算豐富,  因此直接參考網路上的中文資料  
(個人覺得網路上的資料還比買來的書讓人淺顯易懂)  
首先可以先參考[Git新手入門教學](https://kopu.chat/2017/01/18/git%E6%96%B0%E6%89%8B%E5%85%A5%E9%96%80%E6%95%99%E5%AD%B8-part-1/)  
裡面寫的蠻詳盡的  
[25個Git進階技巧](https://www.imooc.com/article/1089)正在閱讀中    
  
這邊只是我自己學習做的筆記  
  
**[架設簡易的Git Server](https://github.com/killelder/GitLearning/wiki/GitServer)**  
  
幾個基本名詞  
**Repository (數據庫)**  
用來保存歷史程式碼, 文件等等  
**Local (本地端)**  
個人開發的機台  
**Remote(遠端)**  
共用的伺服器  
  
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
  
有兩個方式, 第一個是SSH連線, 要設置公鑰  
比較簡單的方式是, 使用HTTPS的方式下載(預設是SSH)  
這樣會變成  
> git clone https://github.com/killelder/Kled_MachineLearning_Note.git  
  
Unpacking objects: 100% (4/4), done.  
  
### SSH解法  
使用SSH方式下載必須要有SSH key  
出現這個問題是因為沒有在github帳號添加SSH key  
解決方法如下  
> ssh-keygen -t rsa -C "username" (注：username為你git上的用户名)  
  
然後會出現  
Enter file in which to save the key : (儲存key的地方)  
Enter passphrase (empty for no passphrase):  
Enter same passphrase again:  
這時候只要一直按enter到key的圖像產生  
The key's randomart image is:  
  
去剛剛儲存key的地方打開id_rsa.pub  
然後把整個文件複製到github->Setting->SSH Key->New SSH Key  
這時候再使用SSH clone就成功了  
  
## 開始使用Git  
幾個簡單基本的指令git init, git add, git commit......就先暫時不說  
這幾個概念也都是比較好了解的  
以下進入幾個我比較想知道的技巧或我覺得好用的  
  
### 當add了以後想移出暫存區的話  
若該檔案不在repository內 :  
> git rm –cached 檔案名稱  
  
若檔案已經在repository內 :  
> git reset HEAD 檔案名稱  
  
下面是[Git新手入門Part2的部分](https://kopu.chat/2017/01/18/git%E6%96%B0%E6%89%8B%E5%85%A5%E9%96%80%E6%95%99%E5%AD%B8-part-2/)  
## 推送程式碼至Remote端(Push/Pull)  
如果要直接把local端的repo上傳到GitHub上面, 要先在GitHub上面建一個根本地端同樣名字的project  
> git remote add origin https://github.com/xxxx/xxx.git  
> git push -u origin master  
  
### 如果同時Remote上面的commit跟我們Local的commit有衝突  
進行git pull的時候  
就會出現  
Auto-merging  
CONFLICT (content): Merge conflict in  
Automatic merge failed; fix conflicts and then commit the result.  
  
此時automerge失敗, 必須自己走動merge  
然後再一次git add, git commit  
最後git push  
  
## 切換(checkout), 開分支(branch), 融合(merge)  
git 另外一個特點就是可以建立branch, 讓某個branch獨立開發某種功能  
待開發完成再回去主線  
master就是主幹線  
建立branch的方式很簡單  
> git branch xxx  
  
上面的方式是根據現在最新的commit去開啟一個支線  
如果想要從指定的點去開啟branch的話就要  
> git checkout xxxxxxxxxxxxxx  
> git branch xxxx  
  
上面都只是建立branch, 還沒有切換過去那個branch  
所以必須要  
> git checkout branchname  
  
要看現在所有的branch  
> git branch -a  
  
當不想要這條branch  
> git branch -d branchname  
  
當branch 開發完成之後想要merge回去master  
先切到master, 再下merge  
> git checkout master  
> git merge branchname  
  
如果此時發生衝突了, 就跟push/pull那邊講得一樣, 解決以後再重新merge就可以成功  
  
因為commit 是一串亂碼太難記得了, 所以git可以使用tag來幫助我們更快找到要的commit
> git tag "tagname" "commitname"  
  
要切換就使用  
> git checkout "tagname"  
  
要移除tag就使用  
> git tag -d "tagname"  
  
git reset  
是讓repo回到某一個節點的狀態  
git reset --soft  
把reset過程中的修改拿出來放再暫存區  
git reset --mixed  
把reset過程中的修改放到未add的狀態  
git reset --hard  
直接捨棄掉reset過程中的檔案  
  
## Reset後想要救回來怎麼辦  
參考[不小心使用Reset救的回來嗎](https://gitbook.tw/chapters/using-git/restore-hard-reset-commit.html)  
reset過後, 那些東西並不是真的完全消失了,  
如果記得之前最後的commit ID, 直接git reset ID回去就好  
如果不記得可以參考  
> git reflog  
  
裡面有紀錄HEAD的移動, 這樣就可以找到最後的commit ID, reset回去  
  
## Git grep  
找關鍵字  
> git grep -e "string1" -e "string2" commit xxxxx  
> git grep -r "string1" --and \(-e "string2" -e "string3" \) commit xxxxx  
  
## Git blame  
要找哪一行最後是誰改的  
> git blame startline, endline filename  
  
## 暫存還沒commit的檔案  
這功能是為了改code改到一半, 還沒有要上到commit的時候  
卻有其他比較急的工作要先做, 所以先把改到一半的檔案暫存起來  
> git stash save  
> git stash pop  
  
當進行pop以後, 暫存的東西就不在了  
  
## 清理Git資料庫  
> git gc --xxxx  
  
--aggressive : 仔細檢查  
--auto : git會先判斷要不要清理  
--no-prune : 不要清理掉檔案, 只要做整理就好  
  
## 另外一個fatal error, buffer設定不夠大  
git pull下來發生  
> git pull early eof unpack-objects failed  
  
嘗試刪除後重新用git clone也發生error  
> fatal: error in sideband demultiplexer  
  
從這篇[stackoverflow解答](https://stackoverflow.com/questions/6842687/the-remote-end-hung-up-unexpectedly-while-git-cloning)  
把postbuffer size調大就可以了  
> git config --global http.postBuffer 1048576000  
  