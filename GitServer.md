## Git Daemon建立Git Server  
### Server端  
1. 使用linux system  
2. 安裝/設定samba  
3. 安裝git  
4. 設定SSH key權限  
  
## 建立純Git公資料庫  
> git init --bare --shared  

## Git 連結方式  
可以參考[Git-協議](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols)  
### HTTPS協議  
現在最流行的方式, 可以加密身分進行驗證  
但是設置有點棘手  
不適合自己內部架設使用  

### SSH協議  
SSH很簡單架設同時擁有權限管制的能力  
> git clone ssh://[user]@[ip]/[path]  

### Git協議  
Git協議最快最簡單, 沒有權限的設定  
> git daemon --export-all --enable=receive-pack &  
  
export-all 代表全部的git repo都開放給知道IP連結的人使用  
--enable=receive-pack 代表可以讓其他人修改  
  
### Client端  
1. Client使用  
> git clone git://IP/folder1/folder2  
  
2. 建立一個branch  
> git branch mymaster  
> git checkout mymaster  
  
3. push之前需要先pull remote端的origin的master branch  
> git pull origin master  
  
這時候可能會發生conflict, 進行merge完, commit以後  

4. 最後一步 
> git push -u origin mymaster  
  
但這個時候我hang住了, 查了一下解法  
[Git Push Not working for git:// protocol servers](https://github.com/git-for-windows/git/issues/907)  
可以再設置  
> git config --global sendpack.sideband false  
  
這樣就可以push成功了  
但還會遇到另一個問題  
```
[11316] error: To squelch this message and still keep the default behaviour, set
[11316] error: 'receive.denyCurrentBranch' configuration variable to 'refuse'.
[14744] error: refusing to update checked out branch: refs/heads/master
[14744] error: By default, updating the current branch in a non-bare repository
[14744] error: is denied, because it will make the index and work tree inconsistent
[14744] error: with what you pushed, and will require 'git reset --hard' to match
[14744] error: the work tree to HEAD.
[14744] error:
[14744] error: You can set 'receive.denyCurrentBranch' configuration variable to
[14744] error: 'ignore' or 'warn' in the remote repository to allow pushing into
[14744] error: its current branch; however, this is not recommended unless you
[14744] error: arranged to update its work tree to match what you pushed in some
[14744] error: other way.
[14744] error:
[14744] error: To squelch this message and still keep the default behaviour, set
[14744] error: 'receive.denyCurrentBranch' configuration variable to 'refuse'.
```
在Server端設置  
> git config receive.denyCurrentBranch ignore  
  
就可以解決這個問題了, 但詳細造成這個原因我還不太懂, 好像是branch打架?  
