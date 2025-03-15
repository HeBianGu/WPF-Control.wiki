# RelayCommand 类
https://github.com/HeBianGu/WPF-Control

\[缺少 "T:H.Mvvm.RelayCommand" 的 &lt;summary&gt; 文档\]



## Definition
**命名空间：** <a href="N_H_Mvvm">H.Mvvm</a>  
**程序集：** H.Mvvm (在 H.Mvvm.dll 中) 版本：1.0.3+58daf524b91f25bbf55d2f64e549e4224fcf9802

**C#**
``` C#
public class RelayCommand : CommandBase
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  <a href="T_H_Mvvm_CommandBase">CommandBase</a>  →  RelayCommand</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_H_Mvvm_DisplayCommand">H.Mvvm.DisplayCommand</a></td></tr>
</table>



## 构造函数
<table>
<tr>
<td><a href="M_H_Mvvm_RelayCommand__ctor">RelayCommand(Action(Object))</a></td>
<td>初始化 RelayCommand 类的一个新实例</td></tr>
<tr>
<td><a href="M_H_Mvvm_RelayCommand__ctor_1">RelayCommand(Action(Object), Predicate(Object))</a></td>
<td>初始化 RelayCommand 类的一个新实例</td></tr>
</table>

## 方法
<table>
<tr>
<td><a href="M_H_Mvvm_RelayCommand_CanExecute">CanExecute</a></td>
<td><br />(重写 <a href="M_H_Mvvm_CommandBase_CanExecute">CommandBase.CanExecute(Object)</a>)</td></tr>
<tr>
<td><a href="M_H_Mvvm_RelayCommand_Execute">Execute</a></td>
<td><br />(重写 <a href="M_H_Mvvm_CommandBase_Execute">CommandBase.Execute(Object)</a>)</td></tr>
</table>

## 事件
<table>
<tr>
<td><a href="E_H_Mvvm_CommandBase_CanExecuteChanged">CanExecuteChanged</a></td>
<td><br />(继承自 <a href="T_H_Mvvm_CommandBase">CommandBase</a>。)</td></tr>
</table>

## 参见


#### 引用
<a href="N_H_Mvvm">H.Mvvm 命名空间</a>  
