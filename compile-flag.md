
### -DPREALLOCATE=1

### -mcmodel=?

	* medany
	* medlow  (default)

	ref link: https://blog.csdn.net/zoomdy/article/details/100699108

### -ffast-math

	ref link: https://blog.csdn.net/zjujoe/article/details/2604157

### -fno-common

### -fno-builtin-printf

### -nostdlib

### -nostartfiles

### -l?

	* lm  libm.a数学库
	* lc  libc.a
	* lz libz 压缩库
	* lpthread
	* lrt    real time 
    * lgcc libgcc.a

### -I -L -T

	给编译器添加自定义的头文件路径

	比如，头文件 myinclude  -Imyinclude

	
	给编译器添加额外的搜索库的路径

	-T指定链接描述文件定义的符号值（地址）
	

