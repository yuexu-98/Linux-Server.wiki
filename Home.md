

### `man` -> bash: /usr/bin/man: No such file or directory
- Solution: Fixed by installing man with apt-get:` apt-get install man`


### GitHub: Error in the HTTP2 framing layer
```bash
root@8c91fd42e8d1:/home/Linux-Server# git push origin main
......
fatal: unable to access 'https://github.com/yuexu-98/Linux-Server.git/': Error in the HTTP2 framing layer
```
- Solution: 看网络情况多试几次
- Possible Reason: 修改host文件