Welcome to the soluna wiki! [google translate this page into English](https://github-com.translate.goog/cloudwu/soluna/wiki?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=zh-CN&_x_tr_pto=wapp)

soluna 是一个基于 [sokol](https://github.com/floooh/sokol) 的 2D 游戏引擎。它以 Lua 为编程语言，整合了 [ltask](https://github.com/cloudwu/ltask) 作为多线程框架。sokol + lua 是其名字的由来。

# 构建

soluna 目前支持 Windows/macOS/Linux ，可以使用 [luamake](https://github.com/actboy168/luamake) 构建各个平台的版本。在 Windows 平台，也可以使用 GNU Make 构建：默认使用 mingw 环境，可以用 `make CC=cl` 切换为 msvc 环境。

在构建完毕后，引擎所有相关代码和资源都会打包到一个执行文件中，没有额外的数据文件依赖。你也可以直接下载[预编译版本](https://github.com/cloudwu/soluna/releases/tag/nightly)。

# 使用

执行引擎执行文件可以运行游戏。

游戏由若干 lua 代码文件和相关的资产文件（如数据、图片等）构成。可以是一个本地目录，也可以是一个 zip 包。引擎运行时，默认检查当前目录下是否有 `main.zip` ，若有则将其作为需要启动的游戏；若没有则将当前目录作为游戏所在地。也可以从命令行传入 zip 包文件名改变需要启动的游戏，或传入一个游戏环境文件指定游戏。

## 游戏环境

游戏环境指游戏运行的若干配置，其默认值在 [src/data/settingdefault.dl](https://github.com/cloudwu/soluna/blob/master/src/data/settingdefault.dl) 被打包到引擎执行文件中。可以在游戏包中放入一个环境文件 `main.game` 覆盖这些默认配置。或在命令行中指定游戏环境文件名。

也可以在命令行中通过 key=value 指定需要改写的配置项。

### entry

入口文件名是游戏启动时第一个被加载运行的 lua 代码文件。默认为 main.lua ，即引擎默认会在游戏包中查找名为 main.lua 的文件运行它。如果引擎在运行时找不到这个 entry （入口）文件，则会报告 `Can't load entry main.lua` 并退出。

如果命令行指定 `soluna test/window.game` 启动，则会以 `test/window.game` 为环境启动游戏（并将当前目录设定为 test）。因为在 [test/window.game](https://github.com/cloudwu/soluna/blob/master/test/window.game) 中指定了 `entry:window.lua` ，所以 [test/window.lua](https://github.com/cloudwu/soluna/blob/master/test/window.lua) 就成为了游戏入口。

也可以通过命令行指定 `soluna entry=test/window.lua` 也可以以它为入口文件启动游戏。这里的命令行参数 `entry=test/window.lua` 指将 `entry` 的默认值 `main.lua` 修改为 `test/window.lua`

