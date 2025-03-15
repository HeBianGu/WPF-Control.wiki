# IDialog 接口
https://github.com/HeBianGu/WPF-Control

\[缺少 "T:H.Services.Common.IDialog" 的 &lt;summary&gt; 文档\]



## Definition
**命名空间：** <a href="N_H_Services_Common">H.Services.Common</a>  
**程序集：** H.Services.Common (在 H.Services.Common.dll 中) 版本：1.0.3+58daf524b91f25bbf55d2f64e549e4224fcf9802

**C#**
``` C#
public interface IDialog : ILayoutable, 
	ICancelable, ITransitionHostable
```

<table><tr><td><strong>Implements</strong></td><td><a href="T_H_Services_Common_ICancelable">ICancelable</a>, <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>, <a href="T_H_Services_Common_ITransitionHostable">ITransitionHostable</a></td></tr>
</table>



## 属性
<table>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_Background">Background</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_BorderBrush">BorderBrush</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_BorderThickness">BorderThickness</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_IDialog_CanSumit">CanSumit</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Services_Common_IDialog_DialogButton">DialogButton</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Services_Common_IDialog_DialogResult">DialogResult</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_Height">Height</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_HorizontalAlignment">HorizontalAlignment</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_HorizontalContentAlignment">HorizontalContentAlignment</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_IDialog_Icon">Icon</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Services_Common_ICancelable_IsCancel">IsCancel</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ICancelable">ICancelable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_IsEnabled">IsEnabled</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_Margin">Margin</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_MinHeight">MinHeight</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_MinWidth">MinWidth</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_Opacity">Opacity</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_IDialog_Owner">Owner</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_Padding">Padding</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_IDialog_Title">Title</a></td>
<td> </td></tr>
<tr>
<td><a href="P_H_Services_Common_ITransitionHostable_Transitionable">Transitionable</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ITransitionHostable">ITransitionHostable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_VerticalAlignment">VerticalAlignment</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_VerticalContentAlignment">VerticalContentAlignment</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
<tr>
<td><a href="P_H_Services_Common_ILayoutable_Width">Width</a></td>
<td><br />(继承自 <a href="T_H_Services_Common_ILayoutable">ILayoutable</a>。)</td></tr>
</table>

## 方法
<table>
<tr>
<td><a href="M_H_Services_Common_IDialog_Close">Close</a></td>
<td> </td></tr>
<tr>
<td><a href="M_H_Services_Common_IDialog_Sumit">Sumit</a></td>
<td> </td></tr>
</table>

## 扩展方法
<table>
<tr>
<td><a href="M_H_Services_Common_DialogExtension_Cancel">Cancel</a></td>
<td><br />(由 <a href="T_H_Services_Common_DialogExtension">DialogExtension</a> 定义。)</td></tr>
<tr>
<td><a href="M_H_Services_Common_DialogExtension_Close">Close</a></td>
<td><br />(由 <a href="T_H_Services_Common_DialogExtension">DialogExtension</a> 定义。)</td></tr>
<tr>
<td><a href="M_H_Services_Common_TransitionHostableExtensions_Close">Close</a></td>
<td><br />(由 <a href="T_H_Services_Common_TransitionHostableExtensions">TransitionHostableExtensions</a> 定义。)</td></tr>
<tr>
<td><a href="M_H_Services_Common_LayoutableExtension_CopyTo">CopyTo</a></td>
<td><br />(由 <a href="T_H_Services_Common_LayoutableExtension">LayoutableExtension</a> 定义。)</td></tr>
<tr>
<td><a href="M_H_Services_Common_DialogExtension_Error">Error</a></td>
<td><br />(由 <a href="T_H_Services_Common_DialogExtension">DialogExtension</a> 定义。)</td></tr>
<tr>
<td><a href="M_H_Services_Common_TransitionHostableExtensions_Show">Show</a></td>
<td><br />(由 <a href="T_H_Services_Common_TransitionHostableExtensions">TransitionHostableExtensions</a> 定义。)</td></tr>
<tr>
<td><a href="M_H_Services_Common_DialogExtension_Success">Success</a></td>
<td><br />(由 <a href="T_H_Services_Common_DialogExtension">DialogExtension</a> 定义。)</td></tr>
<tr>
<td><a href="M_H_Services_Common_DialogExtension_Sumit">Sumit</a></td>
<td><br />(由 <a href="T_H_Services_Common_DialogExtension">DialogExtension</a> 定义。)</td></tr>
</table>

## 参见


#### 引用
<a href="N_H_Services_Common">H.Services.Common 命名空间</a>  
