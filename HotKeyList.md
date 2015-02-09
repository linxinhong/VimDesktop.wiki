###vimd热键语法

####1、普通热键：
* "1"、"9"、"a"、"z"、"."、";" 等单个的数字、字母、符号等。
* 普通热键区分大小写，"a"与"A"是两个不同的热键。后者等同于"<s-a>"
* 热键会受CapsLock键的影响。

####2、特殊热键：
* "\<f1\>"、"\<esc\>"、"\<c-s\>"、"\<a-f2\>"、"\<s-esc\>"、"\<w-r\>"等由一对尖括号"\<\>"括起来的热键。
* "\<c-s\>"代表"Ctrl+s"，除了"\<c-"之外，还有"\<lc-"和"\<rc-"，分别代表"左ctrl"和"右ctrl"
* "\<a-f2\>"代表"Alt+F2"，同样了，也支持左右Alt的区分。"\<la-"、"\<ra-"。
* "\<s-esc\>"代表"Shift+Esc"，支持Shfit区别。"\<ls-"、"\<rs-"
* "\<w-r\>"代表"Win+r"。注意\<w-r\>只有一个热键。没有左右。
* 不支持 ctrl+alt+z 等二个以上的组合热键。

####3、Vimd支持连续热键。
* 例子1:单类型热键组合 "gw"、"10j"、"gw..c"、"\<c-w\>\<c-j\>"、"\]\]"
* 例子2:混合热键组合 "\<tab\>\<c-d\>Tn"、"\<w-tab\>np"
* 例子3:注意大小写问题 "T" 等同于 "\<s-t\>"

####4、其它热键：

热键|说明
----|----
AppsKey|菜单键。这是调用右键上下文菜单的按键。
Tab|Tab 键
Enter|回车键
Space|空格键
Home|Home 键
End|End 键
CapsLock|大小写锁定键
ScroollLock|滚动锁定键
Up|向上方向键
Down|向下方向键
Left|向左方向键
Right|向右方向键
PgUp|向上翻页键
PgDn|向下翻页键
BS|退格键
ESC|退出键
Insert|插入改写切换键
Delete|删除键
LT|左尖括号键"<"
RT|右尖括号键">"

* 以上使用时必须加上尖括号，如\<AppsKey\>、\<Down\>、\<LT\>等。

####5、ahk热键语法
* "ctrl & s"、"alt & 1"的ahk热键形式请看[KeyList](http://ahkcn.github.io/docs/KeyList.htm)
* Send使用的"+s","!1"的ahk热键形式请看[Send](http://ahkcn.github.io/docs/commands/Send.htm)
