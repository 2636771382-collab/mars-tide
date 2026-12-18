> **[火星乐园 2.0 · 南京完整版 R6.2.1](https://github.com/2636771382-collab/mars-playground)** 已上线。下方海湾社区版保留独立离线下载。
>
> **[在线进场](https://mars-tide-live.cloudy-chime-9938.chatgpt.site/)　·　[安卓下载](https://mars-tide-live.cloudy-chime-9938.chatgpt.site/Mars-Nanjing-R6.2.1.apk)　·　[电脑版离线下载](https://mars-tide-live.cloudy-chime-9938.chatgpt.site/Mars-Nanjing-PC-R6.2.1.zip)　·　[SHA-256 校验](https://mars-tide-live.cloudy-chime-9938.chatgpt.site/SHA256SUMS.txt)**

# 火星乐园 · 潮汐现场

在海上的长廊看日落，坐一圈摩天轮，或用自己的歌排一场演出。独立社区版 1.0，可单人离线玩。这个海湾是为社区版设计的原创场景。

**[下载海湾版离线分享包](https://github.com/2636771382-collab/mars-tide/raw/refs/heads/main/Mars-Tide-Offline.zip)　·　[校验值](SHA256SUMS.txt)**

## 怎么玩

- 本页海湾版通过离线分享包游玩。解压后电脑用新版 Chrome 或 Edge 打开 Mars-Tide.html，安卓可以安装 Mars-Tide.apk。APK 支持 Android 8 及以上，建议更新系统 WebView。无需账号，也不需要联网获取额外资源。
- 左下摇杆移动，拖动画面转向。点「降落」步行，点「飞行」后可以升降。地图里选择「摩天轮站台」，到站后点「乘坐摩天轮」。在「•••」切换天色、天气或拍照。电脑使用 WASD，Shift 加速，F 切换飞行，Q / E 降升，H 隐藏操作栏。
- 点「导演台」→「载入潮汐序曲」→「播放」。也可选择自己的音频、视频、图片和 LRC。在「投屏」选择主台八屏或副台，输入文字或选素材，点「应用」。在「编排」编辑灯光、烟花、镜头等事件。「运镜」内可选择机位，录制取决于设备编码支持。
- 首选 WebGL。若浏览器禁用 WebGL，会自动进入轻量模式，使用简化的舞台、灯海、舱体和屏幕绘制。环屏、台面与水幕的独立媒体图层需 WebGL。

## 原有玩家

这是独立应用，安卓包名为 org.marsplayground.tide。请保留原应用和存档。演出可以在原版导演台导出工程 JSON，再在本版导演台导入，并重新选择同名媒体。场景不同，旧机位需要重新调整。园区存档仅留在原应用，勿用作演出工程或公开上传。

## 隐私与分享

程序在本机处理媒体。工程 JSON 记录文件名、文字、编排和机位，分享前请自行检查。勾选「记住照片」时，会在当前浏览器本地保存缩小副本。未授权的歌曲、图像和录制内容请勿传播。APK 不声明网络权限。安装前可对照校验文件检查来源。

## 构建

完整源码在 [Mars-Tide-Source.zip](Mars-Tide-Source.zip)，解压后进入 mars-tide 文件夹。

使用 Node.js 22 或更新版本。在根目录执行以下命令，首次安装依赖需要联网。

```sh
npm ci
npm run build
npm test
```

构建产物 dist/index.html 可独立打开。若要架设下载站，可将分享包、安装包和源码包放在与 index.html 同一级目录。不要上传任何外部私有项目目录或密钥。

安卓构建需要 Linux、JDK 21、Android SDK 35、Build Tools 35.0.0、zip。配置 ANDROID_HOME，并通过环境变量 MARS_STORE 和 MARS_PASS 提供自己的外部签名库路径及口令，再运行 `bash android/build.sh`。自行签名时请改用自己的包名，避免与原应用冲突。

代码以 [MIT](LICENSE) 提供。Three.js 使用[单独的 MIT 声明](THREE-LICENSE.txt)。本项目没有演出方或艺人的官方授权或隶属关系。用户导入的音乐、图片和其他媒体不属于项目许可范围。

