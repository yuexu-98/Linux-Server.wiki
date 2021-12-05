[TOC]

### Issue: # man -> bash: /usr/bin/man: No such file or directory
- Fixed by installing man with apt-get:` apt-get install man`


### GitHub: Error in the HTTP2 framing layer
```bash
    root@8c91fd42e8d1:/home/Linux-Server# git push origin main
    Username for 'https://github.com': yuexu-98
    Password for 'https://yuexu-98@github.com': 
    fatal: unable to access 'https://github.com/yuexu-98/Linux-Server.git/': Error in the HTTP2 framing layer
```
- Solution: 看网络情况多试几次
- Possible Reason: 修改host文件