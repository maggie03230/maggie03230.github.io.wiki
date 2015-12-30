转自：http://blog.csdn.net/zhanggang807/article/details/36025845  

列出现有的地址：  
```
$ git remote -v  

rigin  https://github.com/USERNAME/REPOSITORY.git (fetch)  
origin  https://github.com/USERNAME/REPOSITORY.git (push)
```
修改：  
`$ git remote set-url origin git@github.com:username/repository2.git  `

再 `$ git remote -v`  一下就可以看到地址变化啦~