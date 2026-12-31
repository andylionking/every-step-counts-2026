# 2026–2027 · Every Step Counts
### 每一步都算数

[**Play in your browser**](https://andylionking.github.io/every-step-counts-2026/)　·　[Walk through December](https://andylionking.github.io/every-step-counts-2026/#december)　·　[Winter solstice](https://andylionking.github.io/every-step-counts-2026/#solstice)

![Lumi on the sky road at dawn](lumi.jpg)

A blue butterfly waits above a road of floating stones. Choose Lumi or Rowan, walk through a year of illustrated memories, and leave a handwritten mark on the one you want to remember.

**Play offline** · Download `index.html` and open the saved file in a WebGL 2 browser. Chrome or Edge with hardware acceleration works well. The game includes its artwork, fonts, music and voices. Opening an event’s source takes you to an external site.

**Visit the winter solstice** · On the character screen, select **? → Winter solstice · Starship 16**. Four AI announcements and a launch share the same stretch of sky. Look for the large painted rocket on your left. Select **Walk through December** to start at the beginning of the month instead. Press **R** to start walking from either preview. On the standalone file or a static site, append `#solstice` or `#december` to the game URL before loading it.

The road covers **67 events** across all twelve months of 2026. Among them are 46 AI stories and five Starship flights. The last 27 stones stand closer together as December speeds up. [Sources and dates](SOURCES.md) explain the selections and the time zones around the solstice.

## Beyond the gate · 2027

Each time the game loads, one of four cities awaits you. Explore Meridian Bay, Pearl Strait, Eden Heights or Helios Arc. Look over the cliff to follow the riverside tram. Press **V** to turn to the next district, **F** to face the skyline again, or **H** for an unobstructed view.

**[Visit the New Year’s Wish Wall](https://andylionking.github.io/every-step-counts-2026/?wishes=1#2027)** · After the reveal, tap the hologram or press **E**. Leave a wish or a drawing for someone arriving in another city. All four cities share the same public wall on GitHub Pages. Use a nickname and leave out private information. You can withdraw your own wish using the same browser. Offline wishes stay on this device.

每次载入，门后的终点会从子午湾、星珠海峡、云森城和日曜星环中随机选取一座。抵达后，点击悬崖上的全息面板或按 **E** 写下新年祝福。在线版四城共用一面公开祝福墙。按 **V** 转向其他街区，按 **F** 回正，按 **H** 隐藏界面和投影。离线版只在本机保存祝福，可点击「前往在线祝福墙」参与公开留言。

## Two ways to travel

- **Story Path** · Press **E** or select a nearby stone. Read its story and choose **Build the next stretch** to raise the road ahead. The blue butterfly guides you to the next unread stone.
- **Free Walk** · Start with the whole road open. The traveler walks automatically. Select the butterfly or press **R** to pause and resume. The two modes save separate positions and share your reading history.
- **Revisit a memory** · In either mode, press **B** or tap the curved arrow to turn around. Walk back with **W** and press **E**, or click a painted stone. Press **J** to revisit a stop from your journal. Free Walk remembers the stones you passed even if you skipped them. Reading a stone again keeps your unlocked path and signatures.
- **Sign a stone** · Select **Leave a message**, enter a nickname, write a message or draw a mark, then choose **Sign the stone**. Use a playful signature and keep personal information private.
- **At the gate** · Walk up to the door and press **E**. Save the ending for your own journey.

| Action | Controls |
| --- | --- |
| Walk, run, jump | WASD or arrow keys, hold Shift, Space |
| Look around, zoom | Drag, scroll |
| Turn around, face forward | B or the curved arrow, F |
| Read or interact | E or click |
| Auto-walk, travel journal | R, J |
| Reset camera, hide or show controls | F, H |
| Mute, close a panel or open help | M, Esc |
| Touch | Move with the left stick, drag on the right to look, tap to jump or interact |

**Portraits and light** · Choose **View in 3D → Portrait** to inspect a traveler before you start. Drag to turn the model or adjust camera height, double-click to reset, and select the current pose to cycle through four expressions and movements. The sky follows your local clock. Tap the clock to preview dawn, daylight, sunset or night.

**Sound and language** · Click or press a key to start the audio. The game opens in English. The language control also switches subsequent dialogue between English and Mandarin. Each traveler has seven lines per language. The **?** panel includes independent music, voice and effects levels and optional captions. The original score, effects and fictional voices were made with Sound and mixed to the camera cues.

## Where your notes live

| Edition | Progress | Messages and signatures |
| --- | --- | --- |
| [Official GitHub Pages game](https://andylionking.github.io/every-step-counts-2026/) | This browser | Public to all players on the same stone |
| Downloaded HTML or another static host | This browser | This browser only |
| Local server | This browser | Shared by browsers connecting to this server on the same computer |
| Trusted LAN | Each player's browser | Everyone with a valid invitation to this server |

On the official site, select **Leave a message** and then **Post publicly**. Your nickname, text and drawing will be public. Use a doodle and avoid personal information. The board refreshes automatically. **Earlier notes** loads 30 more at a time. To withdraw a note, choose **Remove my note** and confirm in the same browser. Clearing its site data removes your ability to withdraw that note but does not delete public messages.

A static host needs only `index.html`. Clearing browser data, moving a saved file or changing browsers can separate you from your progress and private notes. **Start over** resets both routes on this browser and keeps submitted notes. Offline notes stay separate from server notes.

For shared notes, extract the **Windows x64** package and run `Start-LAN.cmd`. Leave its window open. Give friends on the same trusted network the full private address, including the invitation after `#`. Use the **?** menu for previews so the invitation stays intact. Players travel independently and see one another’s contributions on the same stone. The host stores the notes in `save/ink.sqlite`. Stop the server before making a backup. Restarting replaces the invitation. `Start-Local.cmd` limits access to this computer.

The LAN server uses HTTP. Keep its port off the public internet, and keep the invitation and the save directory private. The source edition includes build instructions in `BUILD.md`.

## 中文说明

双击 `index.html` 即可游玩，建议使用开启硬件加速的 Chrome 或 Edge。游戏默认英文，点右上角 **EN** 切换中文。字体、插画、音乐和配音都已内嵌，查看事件的外部来源时才需要联网。

**直达冬至**　选角页点 **问号 → 冬至 · 星舰第 16 飞**，按 **R** 前行。沿途有 Kimi、Claude、GPT 和 Voxtral 的模型动态，左侧大石碑记录星舰升空。选择「漫步十二月」可从月初开始看。独立文件和静态网页也支持在打开前给网址加上 `#solstice` 或 `#december`。局域网玩家请使用问号菜单，以保留邀请串。

全年 67 件大事中有 46 条 AI 进展和五次星舰飞行。12 月的 27 块碑在路边错落排列。每条记录的链接及冬至前后的时区说明见[逐碑来源](SOURCES.md)。

### 选择旅人和路线

- **查看模型**　选角页展示手绘立绘。点「查看模型」进入实时三维场景。点「面部特写」拉近镜头，左右拖动旋转，上下拖动改变俯仰角，双击复位。名字两侧的箭头切换角色，点动作名依次查看待机、奔跑、惊喜和微笑。
- **故事模式**　按 E 或点附近的碑，阅读后点「铺开下一段路」。点蓝蝶可跟随它到下一块碑。直接关闭阅读页会保留未读状态。
- **漫游通关**　整条路已经铺好，出发后自动前进。点蝴蝶或按 R 暂停或继续。两种模式各自保存位置，共用已读记录。
- **折返回看**　两种模式都能按 B 或点右下角的回转箭头转身，按 W 沿原路走回去。点石碑或按 E 重读，按 J 打开旅人手记可直接回到之前的事件。漫游时走过但没读的石碑也会保留。重复阅读不重复计数，已铺的路和签名都保留。按 F 恢复朝向大门的视角。
- **留言与签名**　在阅读页点「留言与签名」，输入昵称后可写留言、画签名，或两者都写。点「刻在石碑上」提交。请用昵称与涂鸦，避免留下私人联系方式或真实签名。
- **推门**　走到路的尽头，按 E 或点「推开大门」。

| 操作 | 键鼠与触屏 |
| --- | --- |
| 移动、奔跑、跳跃 | WASD 或方向键、按住 Shift、空格 |
| 视角、缩放 | 拖动、滚轮 |
| 交互、自动前进、手记 | E 或点击、R、J |
| 复位视角、隐藏或显示界面 | F、H |
| 静音、返回或打开帮助 | M、Esc |
| 触屏 | 左下摇杆移动，右侧拖动视角，点按跳跃与交互 |

### 光线与声音

天空默认跟随设备本地时间。点时钟可预览清晨、白昼、晚霞或星夜。重新打开游戏后恢复本地时间。游戏目标为每秒 30 帧，后台标签页暂停绘制。实际 GPU 占用随显卡、设备电源状态、浏览器和其他应用而变。

首次点击或按键后开始播放音乐。两位旅人各有七段英语和七段普通话台词。切换语言后，后续语音也会切换。点问号可分别调节音乐、配音、音效，并开启对白字幕。原创配乐、环境音效与虚构角色配音由 Sound 生成并经剪辑混音，口型由对白的音量变化驱动。

### 存档与共享

- [GitHub 在线版](https://andylionking.github.io/every-step-counts-2026/)中，点「公开留言」后，所有玩家都能看到同一块碑上的昵称、文字和手绘图案。请用昵称和涂鸦，不要填写真实签名或私人信息。页面会自动刷新，点「查看更早留言」每次加载 30 条。可在原浏览器点击「撤回我的留言」并确认。清理网站数据后会失去撤回凭据，公开留言仍会保留。
- 下载的独立 HTML 或其他自建静态网站把进度、留言保存在当前浏览器。换浏览器、移动文件、清理网站数据或使用隐私窗口都可能影响存档。离线留言不会自动送往共享服务。「重新启程」会清除两条路线的进度，保留已提交的留言。
- Windows x64 用户解压整个便携包，双击 `Start-LAN.cmd`，保留命令窗口。把窗口中的内网地址连同 `#` 后的邀请串完整发给同一可信局域网的朋友。若有多个地址，选择与其他玩家处于同一网段的地址。127.0.0.1 仅供本机访问。各自独立行走，打开同一块碑时可以看到彼此的留言和笔迹。
- `Start-Local.cmd` 仅监听本机。同一目录的本机版、局域网版共用 `save/ink.sqlite`。先按 Ctrl+C 停止服务再备份。每次重启服务都会更换邀请串。
- 共享服务使用 HTTP，持有有效链接的人可以读写留言。请勿将端口映射到公网或公开邀请串及留言库。网络隔离和防火墙可能影响连接，程序不会更改防火墙。

## Credits and references · 参考与许可

The face meshes, proportions and base expressions derive from VRoid Project’s [female](https://handy.moe/3d/base-female/) and [male](https://handy.moe/3d/base-male/) bases. Both source files carry CC0 notices. The game adds custom sculpting, animated eyelids, iris shading, hair and accessories. Engine and font notices are embedded in the HTML and included in `LICENSES.txt` in the packages. The Windows edition includes Node.js 22.18.0 and its license in `runtime/LICENSE`.

两位旅人的身体比例、面部网格和基础表情源于 VRoid Project 的 CC0 素体。游戏重新塑造了五官和头型，加入动态眼睑、虹膜着色和独立发束。露米的花饰、珍珠流苏和罗盘胸针取自选人页的立绘设计。

女主轮廓参考 [Nilcat 的三视图](https://sketchfab.com/3d-models/tony2024-3a1dc68bfb7e4275a775d20438f7548a)，男主五官和比例参考 [CSGraphicArt 的展示](https://sketchfab.com/3d-models/vroid-shioh-victorian-militaly-officer-outfit-65b55b7003e54c1aa4322eeb8a2d739f)。美术和动作设计参考 [GDC 公开演讲](https://www.youtube.com/watch?v=-JFyAdI_rO8) 和 [开发者访谈](https://genshin.hoyoverse.com/en/news/detail/8642)。
