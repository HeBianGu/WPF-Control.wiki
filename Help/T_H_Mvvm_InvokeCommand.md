# InvokeCommand 类
https://github.com/HeBianGu/WPF-Control

<blockquote><strong>注意：此 API 现在已过时。</strong></blockquote>


\[缺少 "T:H.Mvvm.InvokeCommand" 的 &lt;summary&gt; 文档\]



## Definition
**命名空间：** <a href="N_H_Mvvm">H.Mvvm</a>  
**程序集：** H.Mvvm (在 H.Mvvm.dll 中) 版本：1.0.3+58daf524b91f25bbf55d2f64e549e4224fcf9802

**C#**
``` C#
[ObsoleteAttribute]
public class InvokeCommand : ICommand, 
	INotifyPropertyChanged, IInvokeCommand
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  InvokeCommand</td></tr>
<tr><td><strong>Implements</strong></td><td><a href="T_H_Mvvm_IInvokeCommand">IInvokeCommand</a>, <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged" target="_blank" rel="noopener noreferrer">INotifyPropertyChanged</a>, <a href="https://learn.microsoft.com/dotnet/api/system.windows.input.icommand" target="_blank" rel="noopener noreferrer">ICommand</a></td></tr>
</table>



## 构造函数
<table>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand__ctor">InvokeCommand(Action(Object))</a></td>
<td>初始化 InvokeCommand 类的一个新实例</td></tr>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand__ctor_2">InvokeCommand(Action(IInvokeCommand, Object))</a></td>
<td>初始化 InvokeCommand 类的一个新实例</td></tr>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand__ctor_1">InvokeCommand(Action(Object), Predicate(Object))</a></td>
<td>初始化 InvokeCommand 类的一个新实例</td></tr>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand__ctor_3">InvokeCommand(Action(IInvokeCommand, Object), Func(IInvokeCommand, Object, Boolean))</a></td>
<td>初始化 InvokeCommand 类的一个新实例</td></tr>
</table>

## 属性
<table>
<tr>
<td><a href="P_H_Mvvm_InvokeCommand_IsBusy">IsBusy</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Mvvm_InvokeCommand_IsEnabled">IsEnabled</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Mvvm_InvokeCommand_IsIndeterminate">IsIndeterminate</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Mvvm_InvokeCommand_IsVisible">IsVisible</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Mvvm_InvokeCommand_Message">Message</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Mvvm_InvokeCommand_Name">Name</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Mvvm_InvokeCommand_Percent">Percent</a></td>
<td> </td></tr>
</table>

## 方法
<table>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand_CanExecute">CanExecute</a></td>
<td> </td></tr>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand_Execute">Execute</a></td>
<td>执行命令</td></tr>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand_RaisePropertyChanged">RaisePropertyChanged</a></td>
<td> </td></tr>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand_Refresh">Refresh</a></td>
<td>刷新命令可执行状态 (会调用CanExecute方法)</td></tr>
</table>

## 事件
<table>
<tr>
<td><a href="E_H_Mvvm_InvokeCommand_CanExecuteChanged">CanExecuteChanged</a></td>
<td> </td></tr>
<tr>
<td><a href="E_H_Mvvm_InvokeCommand_PropertyChanged">PropertyChanged</a></td>
<td> </td></tr>
</table>

## 运算符
<table>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand_op_Implicit">Implicit(Action(Object) to InvokeCommand)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_H_Mvvm_InvokeCommand_op_Implicit_1">Implicit(Action(IInvokeCommand, Object) to InvokeCommand)</a></td>
<td> </td></tr>
</table>

## 参见


#### 引用
<a href="N_H_Mvvm">H.Mvvm 命名空间</a>  
