### 1.Bash环境配置文件:
login-shell会先读取配置文件/etc/profile文件,这是系统整体的配置文件，不要随意改动。之后会加载使用者自定定义的配置，分别是~/.bash_profile 或 ~/.bash_login 或 ~/.profile：属于使用者个人配置，加载优先级从高到低。如果~/.bash_profile文件存在。将不会再加载~/.bash_login和~/.profile文件。


### 2.变量的取用
可以利用 `echo` 这个命令来取用变量， 但是变量在被取用时，前面必须要加上美元符号($)才行，举例来说，要知道PATH的内容`echo $PATH` 。

### 3.变量配置
 变量与变量内容以一个等号(=)来连结,等号两边不能直接接空格符,变量内容若有空格符可使用双引号"或单引号'将变量内容结合起来。
 变量名称只能是英文字母与数字，但是开头字符不能是数字。

#### 3.1 在变量的配置当中,单引号与双引号的区别:
双引号仍然可以保持变量的内容，而单引号仅能是一般字符，而不会有特殊符号.
MYPATH="my path is $PATH"
执行结果: my path is /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
结果会正常打印出系统的PATH变量。

MYPATH2='my path is $PATH'
执行结果: my path is $PATH
结果不会正常打印出系统的PATH变量,因为单引号内的特殊字符则仅为一般字符。

#### 3.2 在一串命令中,还需要借由其它命令提供信息，可以使用反单引号`命令`或 $(命令)。例如想要取得核心版本的配置：
 - `version=$(uname -r)`
 -  `version=`\`uname -r\``
 - echo $version .  可得16.4.0
 -  特别注意: 命令执行的过程中，`` 反单引号会先运行，而且运行的结果将作为外部的输入信息, 而且反单引号的内容将会当作linux命令来执行，并不是普通的字符串。


#### 3.3 变量累加
PATH=$PATH:$HOME/bin
PATH="$PATH":$HOME/bin
PATH=${PATH}:$HOME/bin


#### 3.4该变量需要在其他子程序运行，则需要以 export 来使变量变成环境变量：
`export mypath=$PATH:$HOME/bin`


### 4.取消变量的方法为使用
`unset version`





