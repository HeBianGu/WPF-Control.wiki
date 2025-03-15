# ShowAction&lt;P, T&gt; 方法
https://github.com/HeBianGu/WPF-Control

显示带操作的对话框



## Definition
**命名空间：** <a href="N_H_Services_Common">H.Services.Common</a>  
**程序集：** H.Services.Common (在 H.Services.Common.dll 中) 版本：1.0.3+58daf524b91f25bbf55d2f64e549e4224fcf9802

**C#**
``` C#
Task<T> ShowAction<P, T>(
	P presenter,
	Action<IDialog> builder = null,
	Func<IDialog, P, T> action = null
)

```



#### 参数
<dl><dt>  P</dt><dd>对话框的呈现者</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.action-1" target="_blank" rel="noopener noreferrer">Action</a>(<a href="T_H_Services_Common_IDialog">IDialog</a>)  (Optional)</dt><dd>对话框构建器</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.func-3" target="_blank" rel="noopener noreferrer">Func</a>(<a href="T_H_Services_Common_IDialog">IDialog</a>, P, T)  (Optional)</dt><dd>对话框操作的委托</dd></dl>

#### 类型参数
<dl><dt /><dd>呈现者的类型</dd><dt /><dd>操作结果的类型</dd></dl>

#### 返回值
<a href="https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(T)  
对话框的操作结果

## 参见


#### 引用
<a href="T_H_Services_Common_IDialogMessageService">IDialogMessageService 接口</a>  
<a href="N_H_Services_Common">H.Services.Common 命名空间</a>  
