# cumacs使用说明

## 预备部分
1. 安装Emacs [下载](https://www.gnu.org/software/emacs/)
2. 下载cumacs  [下载](https://github.com/napfy/cumacs/archive/master.zip)
3. 安装字体(可选) 可以选择fonts目录下的开源字体文件，也可以自行安装和设置自己喜欢的字体。

`(set-face-font 'default (font-spec :family "Fira Code" :size 16));英文字体`

`(set-fontset-font t 'han (font-spec :family "SourceHanSerifSC-Regular" :size 16));思源中文字体`

4. 了解Emacs基础操作 进入Emacs,然后通过顶部的帮助菜单选择Emacs tutorial，这里可以选择中文。
5. 心理准备 你将踏上使用Emacs的不归路，请保护好你的左手小拇指和Ctrl键。:)
6. MacOS用户强烈建议使用brew cask install emacs-mac命令进行安装。该版本兼容性最佳。

## 安装
找到你的.emacs 启动文件,加入一行

`(load-library "~/cumacs/cumacs.el") ;如果你的cumacs目录在你的用户目录中，可以直接使用这行代码`

## 快捷键
说明：C指的是Ctrl键，M指的是Alt键，S指的是Shift键，escape是Esc键，SPC是空格键，RET是回车键。横线(-)代表将它左右两边的按键一起按下（如果出现多组按键，就按照从左到右的顺序依次按下）。出于对操作感受与使用习惯的综合考虑，cumacs的默认配置只做了个别按键的调整，Emacs的常用快捷键设置没有做任何更改。


### cumacs设置的快捷键
- 快捷菜单 <kbd>M-\`</kbd> 
- 打开文件 <kbd>C-x C-f</kbd>
- 打开最近的文件 <kbd>C-x C-r</kbd>
- 切换Buffer <kbd>C-x b</kbd>
- Buffer快速切换 <kbd>C-c b</kbd>
- 关掉当前的窗口和Buffer <kbd>C-M-x</kbd>
- 项目内即时文件查找 <kbd>C-c f</kbd>
- 项目内即时grep查找 <kbd>C-c g</kbd>
- grep查找 <kbd>C-c r</kbd>
- 项目内正则表达式搜索 <kbd>C-c C-g</kbd>
- 设置选中标记 <kbd>C-\`</kbd>
- 切换到另一个窗口 <kbd>C-o</kbd>
- 切换回上一个窗口 <kbd>C-S-o</kbd>
- 切换到指定窗口 <kbd>M-o</kbd>
- 当前文件目录树 <kbd>F8</kbd>
- 大纲浏览和切换 <kbd>C-c i</kbd>
- 光标快速定位 <kbd>C-c j</kbd>
- 切换显示代码结构列表 <kbd>F9</kbd>
- 多行编辑模式 <kbd>C-M-></kbd>
- 标记所有相同 <kbd>C-M-<</kbd>
- 标记上一处相同 <kbd>C-<</kbd>
- 标记下一处相同 <kbd>C-></kbd>
- 注释当前行 <kbd>C-;</kbd>
- 注释或取消注释 <kbd>C-c m</kbd>
- 全屏切换 <kbd>F11</kbd>
- 文字放大 <kbd>M-+</kbd>
- 文字缩小 <kbd>M--</kbd>

### cuamcs不会使用的快捷键 ###

<kbd>C-SPC</kbd> <kbd>M-TAB</kbd> <kbd>C-z</kbd>
这样将不影响一些Windwos用户的使用体验，cumacs将尽可能不选用系统预定义的快捷键。(Mac系统除外)
不过如果某些package功能使用到了这些快捷键，建议您自行设置其调用关系。

## 基础开发及运维工具 ##

### git ###

### markdown ###

### docker ###

## 编程语言及环境支持 ##

### Web 前端开发 ###

### Node Javascript 开发 ###

### Rust 开发 ###
#### 设置 CARGO_HOME PATH
- export CARGO_HOME="$HOME/.cargo"
- export PATH="$PATH:$CARGO_HOME/bin"

### Go 开发 ###
#### 设置 GOROOT GOPATH PATH
#### 安装 gopls
- go get golang.org/x/tools/gopls@latest
- GO111MODULE=on go get golang.org/x/tools/gopls@latest
#### 安装 godlv
- go get -u github.com/go-delve/delve/cmd/dlv
### Python 开发 ###
