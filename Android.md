soluna 在 Android 上使用 NativeActivity 运行，直接从 APK 中读取 Lua 脚本和游戏资源。

支持 Android 10 及以上版本，需要 OpenGL ES 3.1，支持 `arm64-v8a` 和 `x86_64` 两种架构。

## 构建环境

目前支持在 Linux x86-64 上构建 APK。

需要安装 GCC、G++、Ninja、JDK 17、`flock`、`zip` 和 Android SDK Command-line Tools。

设置环境变量 `ANDROID_HOME` 指向 Android SDK 目录，安装以下组件：

```sh
"$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --install \
  'ndk;28.2.13676358' \
  'platforms;android-35' \
  'build-tools;35.0.0' \
  'platform-tools'
```

## 构建示例

在 soluna 仓库根目录执行：

```sh
git submodule update --init --recursive
bin/luamake-bin/bin/linux/luamake apk
```

生成的 APK 位于 `build/android/release/soluna-android.apk`。

使用 adb 安装到设备或模拟器：

```sh
"$ANDROID_HOME/platform-tools/adb" install -r build/android/release/soluna-android.apk
```

运行后可以用手指拖动旋转的方块。

也可以从 [Nightly Releases](https://github.com/cloudwu/soluna/releases/tag/nightly) 下载预编译的 APK。

## 打包自己的游戏

复制 `test/android/sample` 目录作为项目模板。

```
mygame/
├── AndroidManifest.xml
├── res/
└── package/
    ├── main.game
    └── main.lua
```

* `AndroidManifest.xml` 为应用清单，修改其中的包名和应用名称，保留 `org.soluna.SolunaActivity` 和 `android:extractNativeLibs="true"`。
* `res/` 存放 Android 资源，如应用图标等。
* `package/` 存放游戏文件，打包后其内容位于 APK 根目录。需要包含 `main.game`，不要使用 `package/res/` 目录。

在 soluna 仓库根目录执行：

```sh
luamake -android_project /path/to/mygame apk
```

可以使用 `-apkdir` 指定 APK 的输出目录：

```sh
luamake -android_project /path/to/mygame -apkdir /path/to/output apk
```

## 原生扩展

每个原生扩展都需要分别编译 `arm64-v8a` 和 `x86_64` 两个版本，放入 `package/lib/` 下对应的目录。

例如，扩展模块 `sample` 的目录结构如下：

```
package/
├── main.game
├── main.lua
└── lib/
    ├── arm64-v8a/
    │   └── libsample.so
    └── x86_64/
        └── libsample.so
```

打包时会检查扩展库的架构及完整性。

## 签名

默认使用本地生成的调试密钥签名。

* 设置环境变量 `ANDROID_DEBUG_KEYSTORE` 可以复用已有的调试密钥。
* 使用 `luamake -android_unsigned 1 apk` 可以生成未签名的 APK，供自行签名。

Nightly 每次构建使用新的调试密钥，安装新版前需要卸载旧版。卸载会清除应用数据。

## GitHub Actions

在 Ubuntu x86-64 上使用 soluna 的 GitHub Action，设置 `target: android` 即可构建示例 APK。

```yaml
- uses: ./soluna/.github/actions/soluna
  id: soluna
  with:
    soluna_path: soluna
    target: android
```

通过 `${{ steps.soluna.outputs.SOLUNA_PATH }}` 获取生成的 APK 路径。

## 相关链接

* [Android 示例](https://github.com/cloudwu/soluna/tree/master/test/android/sample)
* [APK 打包脚本](https://github.com/cloudwu/soluna/blob/master/script/build_android.lua)
* [启动器图标](https://github.com/cloudwu/soluna/blob/master/test/android/sample/launcher_icon.svg)，原始设计来自 [yuchanns](https://github.com/cloudwu/soluna/discussions/61)。