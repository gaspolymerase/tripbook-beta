# Tripbook 旅书 · Mac 试用版

Tripbook 是一本旅行手账：排每天的行程、收藏小红书和 Instagram 上看到的地点、AA 记账，还能存下旅途中的拍立得。这是给朋友们试用的 Mac 版。

试用版不连服务器。AI 功能直接调用你 Mac 上已经登录的 **Claude Code** 或 **Codex**，用的是你自己的订阅额度。行程、照片和账本都只保存在你自己的 Mac 上。

## 下载

到右边的 [Releases](../../releases/latest) 下载 `Tripbook-<版本>-mac.zip`。

- 需要 macOS 14 或更新的系统，Apple 芯片和 Intel 芯片的 Mac 都能用。
- 每个版本都附了 SHA-256 校验值，可以用 `shasum -a 256 Tripbook-*.zip` 核对。

## 安装

1. 双击 zip 解压，把 **Tripbook** 拖进"应用程序"文件夹。
2. 第一次打开时，macOS 会提示"无法验证开发者"。这是因为试用版还没有经过 Apple 公证，并不是 App 有问题。按下面的步骤放行一次：
   1. 点"完成"关掉提示。
   2. 打开 **系统设置 → 隐私与安全性**，往下滚动到"安全性"。
   3. 在 Tripbook 那一行点 **仍要打开**，输入开机密码。
   4. 再打开一次 Tripbook，点 **打开**。

   以后再打开就不会提示了。如果你习惯用终端，也可以运行下面这行，效果一样：

   ```bash
   xattr -dr com.apple.quarantine /Applications/Tripbook.app
   ```

3. 打开后书架是空的。点 **先看看示例旅程**，会加入一段做好的京都旅程，可以先逛一圈。也可以点 **新旅程** 建你自己的。

## 打开 AI 功能

AI 能帮你：把帖子里提到的地点找出来、推荐地点、自动排每天的行程、查门票和开放时间、告诉你坐哪条线换乘、给出出发前的准备建议，还能发现动漫和电影的取景地。

下面两个选一个装好并登录。

**Claude Code**（Claude Pro 或 Max 会员）

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude
```

第一次运行 `claude` 时会打开浏览器，用你的 Claude 账号登录。

**Codex**（ChatGPT 会员）

```bash
npm install -g @openai/codex
codex login
```

Codex 的支持是照官方文档写的，还没有实际测过。遇到问题请告诉我们。

装好以后，打开 Tripbook，菜单栏选 **Tripbook → 设置… → AI**：

- 显示"可以用了"就行了。
- 如果显示"未安装"，点 **重新查找**。
- "使用"一栏可以选自动、Claude Code、Codex，或者不使用。

**说明**

- 每用一次 AI 功能，都会算进你自己订阅的用量。
- 回答通常要等几秒到一分多钟，查整个城市的"发现"最慢。
- Tripbook 给 AI 的只有这个功能需要的内容，比如地点名、日期、你粘贴的帖子文字。AI 在一个空文件夹里运行，不能执行命令、读你的文件或上网。
- AI 给出的票价、开放时间和换乘信息可能不准，出发前请再核对一次。

## 试用版暂时没有的

- 账号登录、多设备同步、邀请朋友一起编辑。
- 自动换城市封面图（会用维基百科的图片代替）。

## 卸载

把"应用程序"里的 Tripbook 移到废纸篓。想连数据一起删掉，再删除这两个文件夹：

- `~/Library/Application Support/app.tripbook.mac`
- `~/Library/Caches/app.tripbook.mac`

## 反馈

用着哪里不顺手、哪里出错了，欢迎在这个仓库开 [Issue](../../issues)，截图越多越好。
