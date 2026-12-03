# DPanel 飞牛 / Fygo 安装包

`package/` 是 FPK 源码目录，包含 `manifest`、`app/`、`cmd/`、`config/`、`wizard/` 和图标。根目录的 `fnpack` 和 `locales/` 只用于构建，不会放进 FPK。

打包器只读取 `package/app/server/dpanel`，不下载二进制。GitHub Actions 按当前 tag 从 `donknap/dpanel` 的 Release 依次下载 `dpanel-ce-gnu-amd64` 和 `dpanel-ce-gnu-arm64` 到这个位置，每个架构各打一次中英文包。

本地打包需要官方 `fnpack` 和 `jq`（1.6+）。不传 `VERSION` 时生成测试包，自动使用 `--nosign`，无需证书：

```sh
cp /path/to/dpanel-ce-gnu-amd64 package/app/server/dpanel
./fnpack build ./package
```

不传 `VERSION` 时，测试包的 `manifest.version` 固定为 `1.0.0`。文件名不随版本或签名方式改变；在同一目录重复构建会覆盖同架构的同名包。

**只要提供 `VERSION`（命令行或环境变量），就是正式签名包**，本地和 Actions 规则相同。先用官方 `fnpack cert import` 导入签名证书，再执行：

```sh
./fnpack build ./package VERSION=v1.11.3 OS_MIN_VERSION=1.1.31
```

正式产物保持 `dpanel-<arch>.fpk`（中文）和 `dpanel-fygo-<arch>.fpk`（英文）。版本可带前缀 `v`，最低系统版本默认 `1.1.31`。不需要额外签名开关。

和群晖 `sypack` 一样，包源码目录可省略，默认取当前目录；产物始终写到执行命令时的当前目录。要输出到 `dist/`，可以从仓库根目录执行 `mkdir -p dist && (cd dist && ../fnpack build ../package)`。

`./fnpack` 在临时目录生成 `manifest` 和 `wizard/{install,uninstall}`，再调用 PATH 里的官方 `fnpack build`；可用 `FNPACK_BIN` 指定官方程序路径。源文件不会被构建改写。

`fnpack` 内置 `template "$json" < 输入文件 > 输出文件`。它只把 `{{key}}` 换成所给 JSON 对象中同名键的值，不读取 Shell 同名变量、不按文件格式转义，也不递归展开。缺键则报错。打包时 JSON 由 `locales/<语言>.json` 加上版本、最低系统版本和平台组成。
