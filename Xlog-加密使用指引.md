## 注意
1. 如果不想使用加密模块或者环境配置不成功，public key 参数设置为空字符即可，解密脚本使用 [decode_mars_nocrypt_log_file.py](https://github.com/Tencent/mars/blob/master/mars/log/crypt/decode_mars_nocrypt_log_file.py), 但这样日志会只压缩不加密。
2. 同步日志考虑到效率问题，不使用加密。也不建议给线上用户开启同步日志，推荐所有 release 版本异步模式日志。
------------------
在这之前先确保自己机器安装了python2.7x的版本
### Windows
1. python 版本要求： 2.7.12 （实测2.7.0版本会报错）
[64位下载链接地址](https://www.python.org/ftp/python/2.7.12/python-2.7.12.amd64.msi)。
请注意区分python版本是32位还是64位，如果windows系统为64位，则请下载64位python版本。同时请配置python的环境变量，可参考：http://www.cnblogs.com/dangeal/p/5455005.html

2. 下载安装 [openssl windows](http://slproweb.com/products/Win32OpenSSL.html)，注意区分自己机器Win32还是Win64。
[64位请直接点击下载](http://slproweb.com/download/Win64OpenSSL-1_1_0f.exe)<br>
[32位点击下载](http://slproweb.com/download/Win32OpenSSL-1_1_0f.exe)

3. 下载安装[python setuptools 工具](https://pypi.python.org/packages/a9/23/720c7558ba6ad3e0f5ad01e0d6ea2288b486da32f053c73e259f7c392042/setuptools-36.0.1.zip#md5=430eb106788183eefe9f444a300007f0) ,解压之后在终端进入到解压的当前目录中：使用命令：<br>
	```python setup.py install```  
4. 下载安装[python Pip工具](https://pypi.python.org/packages/11/b6/abcb525026a4be042b486df43905d6893fb04f05aac21c32c638e939e447/pip-9.0.1.tar.gz.asc)
解压之后，在终端进入到解压目录的pip目录下，使用命令:
	```python setup.py install``` 进行安装 

5. 下载 [pyelliptic1.5.7](https://github.com/yann2192/pyelliptic/releases/tag/1.5.7) 解压后在终端进入到执行：	```python setup.py install``` 安装pyelliptic1.5.7

### OS X
1. 下载 [pyelliptic1.5.7](https://github.com/yann2192/pyelliptic/releases/tag/1.5.7)
2.  解压执行：```python setup.py install``` 安装 pyelliptic1.5.7  注：如果没权限```sudo python setup.py install```
### Linux/Unix
1. 安装 openssl。如已安装忽略此步骤。
2. 下载 [pyelliptic1.5.7](https://github.com/yann2192/pyelliptic/releases/tag/1.5.7)
3. 解压执行：```python setup.py install``` 安装 pyelliptic1.5.7


在 mars\log\crypt 下执行``` python gen_key.py``` 如果能生成成功则表示配置成功。
``` python gen_key.py```会生成private key 和public key,把pulic key作为appender_open 函数参数设置进去，private key务必保存在安全的位置，防止泄露。并把这两个key设置到 mars\log\crypt 中 [decode_mars_crypt_log_file.py](https://github.com/Tencent/mars/blob/master/mars/log/crypt/decode_mars_crypt_log_file.py)脚本中。

### 常见问题
1. 如果遇到 error: unpack requires a string argument of length 8。 请试着把python版本换成2.7.10以后的版本，但注意还是2.7x版本。

2. 来自 [yaowenqiang issue 的提醒](https://github.com/Tencent/mars/issues/501):
pyelliptic1.5.7 不支持 openssl 1.1 版本，会报以下错误：
    > AttributeError: /usr/lib/x86_64-linux-gnu/libcrypto.so.1.1: undefined symbol: ECDH_OpenSSL

     可以安装下面这个打补丁的版本

    > pip install https://github.com/mfranciszkiewicz/pyelliptic/archive/1.5.10.tar.gz#egg=pyelliptic

