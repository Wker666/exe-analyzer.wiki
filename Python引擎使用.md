# python插件使用
为了能够使用更加强大的调试功能，exe_analyzer引入了python引擎作为支持，以此控制程序的整个执行流程，监控异常事件以及断点相关操作。

本Wiki将会带领您学会完整的使用exe-analyzer的python引擎使用

## 基础环境
exe-analyzer使用的是`python-3.12.7`版本，所以最好的情况是同样的在机器上装对应版本的python，这样会保证调用相关支持库的时候不会出现奇怪的问题。

### 选择python功能
如果想要使用python插件有两种方式：
1. `-f`参数：指定为1，代表使用python插件功能
2. `-j`参数：在-j参数中的启动文件中设置func变量为1

### python加载
在启动exe-analyzer时有两种方式指定python路径：
1. `-l`参数：指定python的路径
2. `-j`参数：在-j参数中的启动文件中设置pythonhome变量为python路径

### python文件
在启动exe-analyzer时有两种方式指定想要运行的python文件路径：
1. `-m`参数：指定python文件路径
2. `-j`参数：在-j参数中的启动文件中设置mainfile变量为python路径

### 调试器选择
exe-analyzer目前提供了三种调试功能：
1. Windows API Debugger： 调试方式启动指定程序
2. Windows API Debugger： 附加的方式调试指定PID程序
3. VEH Debugger： 附加的方式调试指定PID程序

其对应了启动参数中的`-d`参数，以及`-j`参数中的debug变量值

### DbgConst.py
此文件中包含了exe-analyzer中的公开常量，比如返回值和参数的相关属性常量

### DbgModule.pyi
此文件只是为了防止IDE报错所产生的声明文件，其中会包含最新版本的调试器方法

## python回调
想要更好的控制整个程序的执行，需要对exe-analyzer的回调函数有一个清楚的认知。
回调函数共有12个，其中包含了调试器的生命周期以及各种事件的处理
```python
def main_loop(version: float) -> int:...
def enter_dbg(dbg: int, pi: Dict, process_name: str, dbg_name: str) -> int:...
def exit_dbg(dbg: int) -> int:...
def create_process_callback(dbg: int, create_process_debug_info: Dict) -> int:...
def load_dll_callback(dbg: int, load_dll_debug_info: Dict) -> int:...
def unload_dll_callback(dbg: int, unload_dll_debug_info: Dict) -> int:...
def create_thread_callback(dbg: int, create_thread_debug_info: Dict) -> int:...
def exit_thread_callback(dbg: int, exit_thread_debug_info: Dict) -> int:...
def output_string_callback(dbg: int, debug_string: Dict) -> int:...
def exit_process_callback(dbg: int, exit_process_debug_info: Dict) -> int:...
def unknow_exception_callback(dbg: int,ctx: Dict,exception: Dict) -> int:...
def bp_callback(dbg: int, bp: Dict, ctx: Dict) -> int:...
```

### 调试线程
exe-analyzer一共使用两个线程
1. 主线程：主线程会调用`main_loop`回调，注意`main_loop`不应该在被调试进程退出前返回，否则会由于调试线程的等待而导致阻塞
2. 调试线程：被调试进程的异常事件以及调试器生命周期

### `main_loop`
`main_loop`是由exe-analyzer的主线程调用的方法，这个方法不应该提前返回，应该在`exit_dbg`方法时进行返回。
```python
def main_loop(version: float)
```
tips： 此方法建议编写为长期阻塞的方法，比如窗口的消息循环，socket的等待。

#### 参数
* version: 当前调试器版本

#### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `enter_dbg`
`enter_dbg`方法是调试器创建完毕之后所调用的方法，此时说明被调试进程已经进入调试状态
```python
def enter_dbg(dbg: int, pi: Dict, process_name: str, dbg_name: str) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* pi： 进程信息字典，其中包含hProcess，hThread，dwProcessId，dwThreadId
* process_name： 进程启动方式
  * START_DBG_PROCESS="START_PRO"： Windows API启动进程的方式启动
  * ACTIVE_DBG_PROCESS="ACTIVE_PRO"： Windows API附加进程的方式启动
  * VEH_PROCESS="VEH_PRO"： VEH附加进程的方式启动
* dbg_name： 调试器附加方式
  * WINDOWS_API_DBG="WIN_API_DBG"： Windows API调试器
  * VEH_DBG="VEH_DBG"： VEH调试器

之后版本会包含更多调试器，例如VT，server等。

#### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `exit_dbg`
`enter_dbg`方法是调试器退出时所调用的方法，此时说明被调试进程已经退出
```python
def exit_dbg(dbg: int) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `create_process_callback`
当Windows API Debugger触发`CREATE_PROCESS_DEBUG_EVENT`事件时回调
```python
def create_process_callback(dbg: int, create_process_debug_info: Dict) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* create_process_debug_info： 进程创建信息（仅介绍常用属性）：
  * hFile： 文件句柄
  * hProcess： 进程句柄
  * hThread： 线程句柄
  * lpBaseOfImage： 模块基地址
  * dwDebugInfoFileOffset
  * nDebugInfoSize
  * lpThreadLocalBase： TLS基地址
  * lpStartAddress： EOP
  * lpImageName
  * fUnicode

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `exit_process_callback`
当Windows API Debugger触发`EXIT_PROCESS_DEBUG_EVENT`事件时回调
```python
def exit_process_callback(dbg: int, exit_process_debug_info: Dict) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* exit_process_debug_info： 进程退出信息：
  * dwExitCode： 退出值

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `load_dll_callback`
当Windows API Debugger触发`LOAD_DLL_DEBUG_EVENT`事件时回调
```python
def load_dll_callback(dbg: int, load_dll_debug_info: Dict) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* load_dll_debug_info： DLL加载信息（仅介绍常用属性）：
  * hFile： 文件句柄
  * lpBaseOfDll： 模块基地址
  * dwDebugInfoFileOffset
  * nDebugInfoSize
  * lpImageName： 镜像名称
  * fUnicode

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `unload_dll_callback`
当Windows API Debugger触发`UNLOAD_DLL_DEBUG_EVENT`事件时回调
```python
def unload_dll_callback(dbg: int, unload_dll_debug_info: Dict) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* unload_dll_debug_info： DLL卸载信息：
  * lpBaseOfDll： 模块基地址

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `create_thread_callback`
当Windows API Debugger触发`CREATE_THREAD_DEBUG_EVENT`事件时回调
```python
def create_thread_callback(dbg: int, create_thread_debug_info: Dict) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* create_thread_debug_info： 线程加载信息：
  * hThread： 线程句柄
  * lpThreadLocalBase： TLS基地址
  * lpStartAddress： 线程EOP

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `exit_thread_callback`
当Windows API Debugger触发`EXIT_THREAD_DEBUG_EVENT`事件时回调
```python
def exit_thread_callback(dbg: int, exit_thread_debug_info: Dict) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* exit_thread_debug_info： 线程加载信息：
  * dwExitCode： 线程退出值

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `output_string_callback`
当Windows API Debugger触发`OUTPUT_DEBUG_STRING_EVENT`事件时回调
```python
def output_string_callback(dbg: int, debug_string: Dict) -> int:...
```

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* debug_string： 调试信息：
  * debugString： 调试字符串

##### 返回值
DbgConst中CALLBACK系列的常量，必须返回，但是目前版本没有使用

### `unknow_exception_callback`
当出现不可预期以及Windows调试器异常时触发
```python
def unknow_exception_callback(dbg: int,ctx: Dict,exception: Dict) -> int:...
```
此回调会出现如下三种情况时被调用：
1. Windows API Debugger 启动进程时ntdll的int3断点
2. Windows API Debugger 附加进程时DbgBreakPoint时被调用
3. 一些代码中的int3以及未知需要修复的异常

#### 参数
* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* ctx： 寄存器信息
* exception： 异常信息
  * ExceptionRecord： 调试记录
    * ExceptionCode： 错误码
    * ExceptionFlags
    * ExceptionAddress： 异常地址
    * NumberParameters
    * ExceptionInformation： 异常中的特殊信息
  * dwFirstChance： 计数

#### 返回值
DbgConst中CALLBACK系列的常量，必须返回
* CALLBACK_TYPE_NONE： 继续运行
* CALLBACK_TYPE_IGNORE_AFTER： 内部值，当前版本与CALLBACK_TYPE_NONE相同
* CALLBACK_TYPE_SINGLE_INTO_STEP： 单步步入
* CALLBACK_TYPE_SINGLE_STEP_STEP： 单步步过

### `bp_callback`
当出现断点命中时会被调用
```python
def bp_callback(dbg: int, bp: Dict, ctx: Dict) -> int:...
```

#### 参数
{'address': 140703075013824, 'one_time': False, 'type': 0, 'accessType': 3, 'length': 8, 'originalByte': 72, 'index': 32767, 'oldProtection': 4043623616}

* dbg： 调试器对象，通过调试器对象可以调用DbgModule中的方法
* bp： 断点信息
  * 如果为not bp，则说明此处为单步步入
  * address：断点地址
    * 软件断点以及硬件断点的执行断点为当前执行位置，内存断点以及硬件断点的内存断点为设置的内存监测位置
  * one_time： 是否时临时断点，如果此处为真，则说明为单步步过
  * type： 断点类型
    * BREAKPOINT_TYPE_SOFTWARE = 0： 软件断点
    * BREAKPOINT_TYPE_HARDWARE = 1： 硬件断点
    * BREAKPOINT_TYPE_MEMORY = 2： 内存断点
    * BREAKPOINT_TYPE_NONE = 3： 当前版本暂时保留
  * accessType： 断点属性
    * 此值为内存断点和硬件断点设置
    * ACCESS_TYPE_EXECUTE = 0： 执行断点
    * ACCESS_TYPE_WRITE = 1： 内存写入断点
    * ACCESS_TYPE_READWRITE = 2： 内存读取断点
    * ACCESS_TYPE_NONE = 3： 当前版本暂时保留
  * length： 断点长度
    * 此值为内存断点和硬件断点设置
    * 硬件断点为1，2，4，8
    * 内存断点随意设置
  * originalByte： 仅软件断点有用
    * 原始的指令值
  * index： 仅硬件断点有用
    * 硬件断点编号
  * oldProtection： 仅内存断点有用
    * 原始内存页属性
* ctx： 寄存器信息

#### 返回值
DbgConst中CALLBACK系列的常量，必须返回
* CALLBACK_TYPE_NONE： 继续运行
* CALLBACK_TYPE_IGNORE_AFTER： 内部值，当前版本与CALLBACK_TYPE_NONE相同
* CALLBACK_TYPE_SINGLE_INTO_STEP： 单步步入
* CALLBACK_TYPE_SINGLE_STEP_STEP： 单步步过

## DbgModule函数
DbgModule中的函数是为了可以更好的控制调试器行为，其中包含了断点相关操作以及内存相关的属性设置。
```python
def get_app(dbg: int) -> str: ...
def suspend_thread(dbg: int,thread_id: int) -> bool: ...
def resume_thread(dbg: int,thread_id: int) -> bool: ...
def allocate_mem(dbg: int,size: int,allocation_type: int,protect: int) -> Tuple[bool, int]: ...
def free_mem(dbg: int,address: int,size: int,free_type: int) -> bool: ...
def create_thread(dbg: int,address: int,params: int,creation_flags: int) -> Tuple[int, int]: ...
def read_mem(dbg: int,address: int,buffer:bytearray) -> Tuple[bool, int]: ...
def write_mem(dbg: int,address: int,buffer:bytearray) -> Tuple[bool, int]: ...

def remove_bp(dbg: int,bp: Dict) -> bool: ...
def set_bp_one_time(dbg: int,bp: Dict,enabled: bool) -> bool: ...
def add_soft_bp(dbg: int,address: int) -> Tuple[bool, Dict]: ...
def add_hard_bp(dbg: int,address: int,access_type: int,size: int) -> Tuple[bool, Dict]: ...
def add_mem_bp(dbg: int,address: int,access_type: int,size: int) -> Tuple[bool, Dict]: ...

# 下面这四个将会帮助刷新调试器信息
def get_iats(dbg: int) -> Dict[int,str]: ...
def get_threads(dbg: int) -> list: ...
def virtual_query(dbg: int) -> list: ...
def get_modules(dbg: int) -> Dict[str,Dict]: ...
```

### `get_app`
获取当前调试程序的名称
```python
def get_app(dbg: int) -> str: ...
```

#### 参数
* dbg： 调试器对象

#### 返回值
被调试进程名称

### `suspend_thread`
暂停指定线程
```python
def suspend_thread(dbg: int,thread_id: int) -> bool: ...
```

#### 参数
* dbg： 调试器对象
* thread_id： 线程id

#### 返回值
暂停是否成功

### `resume_thread`
恢复指定线程
```python
def resume_thread(dbg: int,thread_id: int) -> bool: ...
```

#### 参数
* dbg： 调试器对象
* thread_id： 线程id

#### 返回值
暂停是否成功

### `allocate_mem`
被调试进程中申请内存
```python
def allocate_mem(dbg: int,size: int,allocation_type: int,protect: int) -> Tuple[bool, int]: ...
```

#### 参数
* dbg： 调试器对象
* size： 申请的内存大小
* allocation_type： 申请类型
* protect： 内存保护类型

#### 返回值
创建是否成功，以及创建的内存大小

### `free_mem`
被调试进程中释放申请的内存
```python
def free_mem(dbg: int,address: int,size: int,free_type: int) -> bool: ...
```

#### 参数
* dbg： 调试器对象
* address： 释放的内存地址
* size： 申请的内存大小
* free_type： 释放类型，见微软官方文档，此处存在坑

#### 返回值
释放是否成功

### `create_thread`
指定地址创建线程
```python
def create_thread(dbg: int,address: int,params: int,creation_flags: int) -> Tuple[int, int]: ...
```

#### 参数
* dbg： 调试器对象
* address： 线程的起始执行地址
* params： 参数
* creation_flags： 线程创建类型

#### 返回值
线程句柄以及线程ID

### `read_mem`
读取指定内存到bytearray
```python
def read_mem(dbg: int,address: int,buffer:bytearray) -> Tuple[bool, int]: ...
```

#### 参数
* dbg： 调试器对象
* address： 需要读取的内存地址
* buffer： bytearray类型的字节数组，传入之前需指定bytearray的大小，例如 `bytearray(0x100)`

#### 返回值
是否读取成功以及读取的具体大小

### `write_mem`
写入bytearray数据到指定内存
```python
def write_mem(dbg: int,address: int,buffer:bytearray) -> Tuple[bool, int]: ...
```

#### 参数
* dbg： 调试器对象
* address： 需要写入的内存地址
* buffer： bytearray类型的字节数组，传入之前需指定bytearray的大小，例如 `bytearray(0x100)`，并写入需要写到内存地址的数据

#### 返回值
是否写入成功以及写入的具体大小

### `get_iats`
获取IAT输入表，帮助VEH调试器刷新IAT信息
```python
def get_iats(dbg: int) -> Dict[int,str]: ...
```

#### 参数
* dbg： 调试器对象

#### 返回值
地址以及函数名称的映射，名称为dll!name

### `get_threads`
获取当前线程列表，帮助VEH调试器刷新线程列表
```python
def get_threads(dbg: int) -> list: ...
```

#### 参数
* dbg： 调试器对象

#### 返回值
线程ID列表

### `virtual_query`
获取当前内存状态信息，帮助VEH调试器刷新内存区域信息
```python
def virtual_query(dbg: int) -> list: ...
```

#### 参数
* dbg： 调试器对象

#### 返回值
内存区域信息，元组列表，每组中有三个元素，（内存起始地址，内存大小，内存属性）

### `get_modules`
获取当前模块信息列表，帮助VEH调试器刷新模块信息
```python
def get_modules(dbg: int) -> Dict[str,Dict]: ...
```

#### 参数
* dbg： 调试器对象

#### 返回值
模块信息列表，字典类型
键名： 模块名称
键值：
* baseAddress：模块地址
* size：模块大小
* 模块内存信息列表（存储虚拟内存信息）
  * baseAddress： 虚拟内存起始地址
  * size：虚拟内存大小
  * protection： 虚拟内存保护属性

### `add_soft_bp`
添加软件断点
```python
def add_soft_bp(dbg: int,address: int) -> Tuple[bool, Dict]: ...
```

#### 参数
* dbg： 调试器对象
* address: 软件断点地址

#### 返回值
是否设置成功，以及断点对象

### `add_hard_bp`
添加硬件断点
```python
def add_hard_bp(dbg: int,address: int,access_type: int,size: int) -> Tuple[bool, Dict]: ...
```
VEH调试器不建议设置硬件断点，因为无法做到实时监控线程创建和销毁，回漏掉之后创建的线程。

#### 参数
* dbg： 调试器对象
* address: 硬件断点地址
* accessType： 断点属性
  * ACCESS_TYPE_EXECUTE = 0： 执行断点
  * ACCESS_TYPE_WRITE = 1： 内存写入断点
  * ACCESS_TYPE_READWRITE = 2： 内存读取断点
  * ACCESS_TYPE_NONE = 3： 当前版本暂时保留
* length： 断点长度
  * 硬件断点为1，2，4，8

#### 返回值
是否设置成功，以及断点对象

### `add_mem_bp`
添加内存断点
```python
def add_mem_bp(dbg: int,address: int,access_type: int,size: int) -> Tuple[bool, Dict]: ...
```

#### 参数
* dbg： 调试器对象
* address: 内存断点地址
* accessType： 断点属性
  * ACCESS_TYPE_EXECUTE = 0： 执行断点
  * ACCESS_TYPE_WRITE = 1： 内存写入断点
  * ACCESS_TYPE_READWRITE = 2： 内存读取断点
  * ACCESS_TYPE_NONE = 3： 当前版本暂时保留
* length： 内存断点长度

#### 返回值
是否设置成功，以及断点对象

### `remove_bp`
删除断点
```python
def remove_bp(dbg: int,bp: Dict) -> bool: ...
```
**注意**： 如果在`bp_callback`期间删除当前触发的断点时，不应该被调用，应该调用`set_bp_one_time`将其设置为临时断点！！！

#### 参数
* dbg： 调试器对象
* bp： 添加断点时返回的断点对象

#### 返回值
是否删除成功

### `set_bp_one_time`
设置断点为一次性
```python
def set_bp_one_time(dbg: int,bp: Dict,enabled: bool) -> bool: ...
```
**注意**： 如果在`bp_callback`期间删除当前触发的断点时，不应该调用`remove_bp`，应该调用`set_bp_one_time`将其设置为临时断点！！！

#### 参数
* dbg： 调试器对象
* bp： 添加断点时返回的断点对象
* enabled： 是否临时对象

#### 返回值
是否设置成功

## 要点注意

1. 任何断点不得重复设置，否则会出现不可预计的后果
2. veh暂不支持CFG
3. veh无法做到及时刷新iat 内存区域 模块等信息
4. veh不建议使用硬件断点的，因为无法及时更新新添加的线程
5. main_loop不要结束，如果结束将会无法回调其他函数
