修改boot.zip, 将自己的boot.img压缩后上传替换运行即可

构建完成后，在 Actions 运行详情的摘要或 Artifacts 中分别下载 `new-boot.img` 和 `dtbo.img`，两者均为独立镜像文件。原有 `Kernel.zip` 继续提供 `Image` 和 `dtbo.img`，它不是 Recovery 安装包，不能直接用 `adb sideload` 安装。

当前编译工作流会在生成内核配置后关闭 `CONFIG_MODULE_SIG`（同时关闭 `MODULE_SIG_FORCE`、`MODULE_SIG_ALL`），与所提供的 OS1.0.6.0 官方内核的模块签名策略保持一致。模块加载、模块版本校验和 KSU 配置不作修改。编译前后均检查该设置，并额外上传最终的 `kernel.config`。此项修改需要重新运行 **Build K40 Kernel → Run workflow** 完整编译；仅运行导出工作流、复用旧内核不会生效。关闭签名校验不能保证驱动接口兼容，也不代表已经解决卡开机动画的问题。

如果已经编译成功，但旧构建没有导出 `new-boot.img`：运行 **Actions → Export Boot Images → Run workflow**，填写原构建的运行 ID（运行链接中 `/runs/` 后面的数字）及包含 `Kernel.zip` 的产物名称。这个工作流会复用已有内核，并使用原构建提交中的 `boot.zip` 重新打包，无需重新编译。完成后同样提供两个镜像的下载链接及 SHA-256 校验值。原构建产物必须尚未过期。

如果要换用另一份官方 boot 底包，先更新仓库根目录的 `boot.zip`，再将导出工作流的 `boot_source` 选择为 `current-commit`。`image_name` 可填写 `boot_ksu.img`。默认的 `original-build` 仍使用原构建当时的 boot 底包。更换底包不会改变已编译的内核版本，也不会自动适配新的系统版本。

测试库：
```
#支持关闭KSU
https://github.com/LowTension/BAALAM_android_kernel_xiaomi_sm8250

https://github.com/fumirul/kernel_xiaomi_alioth

#不支持关闭KSU
https://github.com/zfdx123/kernel_xiaomi_alioth

# 当前是 https://github.com/zfdx123/kernel_xiaomi_alioth.git
