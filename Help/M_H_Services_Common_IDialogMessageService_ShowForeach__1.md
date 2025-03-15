# ShowForeach&lt;T&gt; 方法
https://github.com/HeBianGu/WPF-Control

显示循环对话框



## Definition
**命名空间：** <a href="N_H_Services_Common">H.Services.Common</a>  
**程序集：** H.Services.Common (在 H.Services.Common.dll 中) 版本：1.0.3+58daf524b91f25bbf55d2f64e549e4224fcf9802

**C#**
``` C#
Task<bool> ShowForeach<T>(
	Func<IEnumerable<T>> getList,
	Func<T, Tuple<bool, string>> itemAction,
	Action<IDialog> build = null
)

```



#### 参数
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.func-1" target="_blank" rel="noopener noreferrer">Func</a>(<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">IEnumerable</a>(T))</dt><dd>获取列表的委托</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.func-2" target="_blank" rel="noopener noreferrer">Func</a>(T, <a href="https://learn.microsoft.com/dotnet/api/system.tuple-2" target="_blank" rel="noopener noreferrer">Tuple</a>(<a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>, <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>))</dt><dd>列表项操作的委托</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.action-1" target="_blank" rel="noopener noreferrer">Action</a>(<a href="T_H_Services_Common_IDialog">IDialog</a>)  (Optional)</dt><dd>对话框构建器</dd></dl>

#### 类型参数
<dl><dt /><dd>列表项的类型</dd></dl>

#### 返回值
<a href="https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>)  
对话框的操作结果

## 参见


#### 引用
<a href="T_H_Services_Common_IDialogMessageService">IDialogMessageService 接口</a>  
<a href="N_H_Services_Common">H.Services.Common 命名空间</a>  
