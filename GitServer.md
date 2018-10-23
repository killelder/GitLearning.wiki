## Git Daemon建立Git Server  
### Server端  
1. 啟動Git Bash程式  
2. 切換到git資料夾下  
3. 執行  
> git daemon --export-all --enable=receive-pack  
  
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