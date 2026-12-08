# Overtone Release Notes / 弦外更新日志

## iOS + Apple Watch

### 简体中文

- 点按播放页的大封面可打开歌词，再点歌词页封面即可返回。当前歌曲没有歌词时，歌词按钮会置灰。
- 专辑列表中的长歌名会换行，曲目行也会随之增高。
- 按原顺序播放整张专辑时会跳过自动混音，保留曲目之间原有的衔接。切换为随机播放后会使用你的自动混音设置。
- 修复了 Siri 播放建议的媒体类型和中英文本地化。系统查询可续播内容时，弦外会提供当前曲目信息。

### English

- Tap the large cover in Now Playing to open lyrics, then tap the cover in the lyrics view to return. The lyrics button dims when a track has no lyrics.
- Album track rows now grow to give long titles room to wrap onto a second line.
- Playing a full album in order preserves its original transitions. Shuffle playback follows your AutoMix setting.
- Fixed the media type and English and Simplified Chinese text for Siri playback suggestions. Overtone now provides track details when Siri asks what it can resume.

## macOS

### 简体中文

- 增加了菜单栏歌词，可在歌词设置的「扩展」页开启。当前一句显示在菜单栏，跟随演唱逐字扫光，也能显示罗马音，并支持自定义字号、宽度、对齐方式，以及在暂停时只显示图标
- 菜单栏歌词会显示在每块显示器的菜单栏上，并避开刘海摄像头区域；关闭「显示器具有单独的空间」时只显示在有菜单栏的显示器上。菜单栏的「逐字动效」开关可以单独关闭扫光，同一句内拖动进度后也会继续绘制
- 增加了「按日语读音对齐」选项，按系统词典的读音把罗马音对齐到每个词，例如「魂」整体对齐到 tamashii。修复了带末尾空格的逐字歌词在此模式下丢失逐字高亮的问题
- 修复了「恢复默认设置」没有一并重置「按日语读音对齐」的问题
- 设置页改为分组表单，每项设置下方补上了说明文字
- 修复了菜单栏在歌词页关闭「显示发音（罗马音）」后仍显示罗马音的问题
- 修复了外接显示器上应用失焦时，菜单栏歌词水平位置跳动的问题。现在会记住每块屏幕在活动时显示的位置
- 修复了对唱和和声歌词让菜单栏歌词上下偏移、超出菜单栏的问题。菜单栏现在只显示主唱那一句
- 修复了全屏播放页中收藏与更多按钮的圆形背景小于图标的问题
- 修复了歌曲刚开始播放时，当前歌词停在顶部而不在播放页焦点位置的问题
- 新出现的一句歌词会逐词依次滑入
- 本版本由 RichardLiuda 维护的衍生分支发布，更新检查与「关于」页指向新仓库
- 同步上游 MeloX 与弦外的全部桌面端改动，并跟随桌面端独立版本号

### English

- Added menu bar lyrics, enabled on the Extensions page of Lyrics settings. The current line follows the karaoke sweep, can show its romanization, and supports its own font size, width, and alignment, as well as collapsing to an icon while paused
- Menu bar lyrics appear on every display's menu bar and stay clear of the camera notch. With "Displays have separate Spaces" off they show only on the display that has a menu bar. The menu bar's own word-by-word switch can turn the sweep off, and seeking within a line keeps the line drawing
- Added "Align by reading", which places romanization under each Japanese word using the system dictionary's reading, so 魂 aligns as a whole to tamashii. Fixed timed lyrics with a trailing space losing their word highlighting in this mode
- Fixed "Restore Defaults" not resetting Align by reading
- Settings pages now use grouped forms with an explanation under each option
- Fixed the menu bar still showing romanization after the lyrics page turned pronunciation off
- Fixed the menu bar lyric shifting horizontally on an external display when another app took focus. Each display now keeps the position it showed while it was active
- Fixed duet and background-vocal lines pushing the menu bar lyric off centre and out of the bar. The menu bar now shows the lead vocal alone
- Fixed the favorite and more buttons drawing their circular background smaller than the glyph in the full-screen player
- Fixed the current lyric resting at the top of the viewport instead of the playback focus position when a song starts
- A newly shown lyric now enters word by word
- This build is published from RichardLiuda's fork, and update checks and the About page now point to the new repository
- Synced every desktop change from MeloX and Overtone, with the desktop app keeping its own version number
