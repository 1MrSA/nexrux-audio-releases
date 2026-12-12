<p align="center">
  <img src="assets/nexrux-audio-logo.svg" alt="NEXRUX AUDIO" width="520">
</p>

<p align="center">
  <b>Your GoXLR and every Windows app in one mixer.</b><br>
  <b>جهاز GoXLR وكل برامج Windows في مكسر واحد.</b>
</p>

<p align="center">
  <a href="https://github.com/1MrSA/nexrux-audio-releases/releases/latest/download/NEXRUX-AUDIO-Setup.exe"><b>⬇ Download for Windows — تحميل لنظام Windows</b></a>
  <br>
  <a href="https://github.com/1MrSA/nexrux-audio-releases/releases/latest"><img alt="latest version" src="https://img.shields.io/github/v/release/1MrSA/nexrux-audio-releases?label=latest&color=43f2fb&labelColor=05060c"></a>
  <img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-8b5cf6?labelColor=05060c">
</p>

<p align="center"><img src="assets/screenshots/dashboard.png" alt="NEXRUX AUDIO dashboard" width="900"></p>

---

## English

NEXRUX AUDIO is a Windows desktop app for the **TC-Helicon GoXLR**. It controls the device (faders,
mic, routing, effects, sampler, lighting, profiles) and the audio of your Windows apps from one window,
and from your phone on your home network. It updates itself from this page.

### Highlights
- **Mixer**: the GoXLR channels and Windows apps (Discord, games, browser, music…) on the same faders.
- **First Run setup** (10 steps): Basic, Default, Advanced or Restore from a backup. Your first profile is
  built from your own choices; mic type, 48 V phantom power and gain always need your confirmation.
- **Microphone studio**, **voice effects**, **sampler**, **routing** with feedback protection,
  **RGB and scribble displays**.
- **Windows sound devices**: sets System / Chat / Chat Mic as Windows defaults if you want, never the
  stream mix as your microphone unless you choose it.
- **Phone remote**: a mobile page on your own Wi-Fi, paired by QR code, encrypted, no internet port opened.
- **Bluetooth phone audio**, **full backup and restore** (`.nexrux-backup`), Arabic and English.
- **Starts with Windows** in the system tray; the audio engine keeps running when the window is closed.
- **Signed updates** inside the app (Stable or Beta channel); your profiles and settings are kept.
- **Headphone Studio (1.1.0)**: an EQ for each GoXLR playback channel (System, Game, Chat, Music, Sample)
  and an All Channels layer: bass/mid/treble, 10 and 31 bands, parametric, presets, AutoEQ import.
  It runs inside Windows on the channel itself: no relay, no extra delay, the faders keep working.

### Compatible devices
| Device | Status |
|---|---|
| GoXLR (full size) | Supported, tested on real hardware (including Headphone Studio) |
| GoXLR Mini | Supported by the program (detected by its USB id, Headphone Studio included), **not yet tested on a real device** |
| White / limited-edition models | Same hardware as above, **not tested separately** |

### System requirements
- Windows 10 or 11, 64-bit (tested on Windows 11).
- The **TC-Helicon GoXLR driver** (see below). Tested with driver 5.57.0.
- WebView2 (already in Windows 11; the installer adds it on Windows 10 if missing).

### Install
1. Download **NEXRUX-AUDIO-Setup.exe** with the button above.
2. Run it. It installs for your Windows user only (no administrator rights needed).
3. Windows SmartScreen may say *"Windows protected your PC"* because the installer is new and not
   signed with a paid certificate: click **More info → Run anyway**. You can check the file against the
   SHA-256 on the release page.
4. The **First Run setup** opens: pick your language, connect the GoXLR and follow the steps.

**Close the official GoXLR App** while you use NEXRUX AUDIO (only one program can control the device).
NEXRUX AUDIO never removes it; the setup can stop it from starting with Windows if you want.

### Headphone Studio (optional)
The direct EQ uses **Equalizer APO 1.4.2**, a free open-source program (GNU GPL v2, by Jonas Thedering)
that NEXRUX AUDIO carries unmodified, so no separate download is needed. Nothing is installed unless you ask:
1. Open **Headphone Studio** (or **Settings → Headphone Studio component**) and click **Enable Headphone Studio**.
2. NEXRUX AUDIO checks the installer's fingerprint and runs it. Windows asks for administrator rights; the
   installer is not code-signed by its author, so Windows may warn — that is expected.
3. In the **Device Selector** window, tick only the GoXLR playback channels: **System, Game, Chat, Music,
   Sample** (not the microphone, Chat Mic or Broadcast Stream Mix), then OK. The sound stops for a few seconds.
4. Pick a channel tab, switch it on and shape the sound. No PC restart; the GoXLR driver, firmware, routing
   and faders are not changed.

Good to know: a channel's EQ is heard on your headphones **and** reaches the stream mix if that channel is
routed to the stream. Physical inputs (mic, Line In, Console) are not processed. After reinstalling the GoXLR
driver, use **Repair** in the same settings section. **Restore original audio settings** and **Remove the
component** are there too.

### The GoXLR driver
The GoXLR needs TC-Helicon's own USB audio driver. It is **not included** in this download (TC-Helicon's
licence does not allow passing it on). NEXRUX AUDIO checks for it in **Settings → GoXLR Driver** and in
the first-run setup, and can download it **from TC-Helicon's official site** and verify its signature
before running it. You can also install it yourself from tc-helicon.com.

### Phone control
On the PC: **Phone → Allow phones on my network → On**, then **Pair a phone** and scan the QR code with
the phone (same Wi-Fi). The browser warns once about the certificate (made on your PC); compare the
fingerprint shown in the pairing window. You can then add the page to your home screen.

### Updates
NEXRUX AUDIO checks this page automatically and shows the release notes when a new version is out
(**Updates** page). Updates are signed: a changed or damaged download is refused and nothing is
installed. Profiles, settings, the driver and "start with Windows" are kept.

### Problems and questions
Open an [issue](https://github.com/1MrSA/nexrux-audio-releases/issues/new/choose). Please give your
Windows version, the NEXRUX AUDIO version (Settings → About) and your GoXLR model. Do not post
personal data.

---

## العربية

**NEXRUX AUDIO** برنامج لنظام Windows للتحكم بجهاز **GoXLR** من TC-Helicon:
- يتحكم بالجهاز نفسه: السلايدات والمايك والتوجيه والمؤثرات والسامبلر والإضاءة والبروفايلات.
- ويتحكم بأصوات برامج Windows، كلها من نافذة واحدة.
- يمكنك التحكم به من جوالك داخل شبكة منزلك.
- يحدّث نفسه من هذه الصفحة.

### أبرز المميزات
- **المكسر:** قنوات GoXLR وبرامج Windows (Discord والألعاب والمتصفح والموسيقى…) على نفس السلايدات.
- **الإعداد الأول (10 مراحل):** بأربع طرق: أساسي، أو قياسي، أو متقدم، أو استعادة نسخة احتياطية.
  - يُبنى أول بروفايل من اختياراتك أنت.
  - نوع المايك و48V والكسب لا تتغير إلا بتأكيدك.
- **استوديو المايك**، و**مؤثرات الصوت**، و**السامبلر**، و**التوجيه** مع الحماية من الصدى، و**الإضاءة والشاشات**.
- **أجهزة الصوت في Windows:**
  - يضبط System وChat وChat Mic كأجهزة افتراضية إن أردت.
  - لا يجعل مزيج البث مايكًا افتراضيًا إلا باختيارك.
- **التحكم من الجوال:**
  - داخل شبكة الواي فاي الخاصة بك، بالإقران عبر رمز QR.
  - الاتصال مشفّر، ولا يُفتح أي منفذ للإنترنت.
- **صوت الجوال عبر Bluetooth**، و**نسخ احتياطي واستعادة كاملة** (`.nexrux-backup`)، وواجهة عربية وإنجليزية.
- **يبدأ مع Windows** مصغرًا في منطقة الإشعارات، ويبقى المحرك يعمل عند إغلاق النافذة.
- **تحديثات موقّعة** من داخل البرنامج (قناة مستقرة أو تجريبية)، مع الحفاظ على بروفايلاتك وإعداداتك.
- **استوديو السماعات (1.1.0):** EQ لكل قناة تشغيل في GoXLR (System وGame وChat وMusic وSample) وطبقة لكل القنوات:
  - Bass/Mid/Treble، و10 و31 نطاقًا، وEQ بارامتري، وإعدادات جاهزة، واستيراد AutoEQ.
  - يعمل داخل Windows على القناة نفسها: بلا مرحّل، وبلا تأخير إضافي، وتبقى السلايدات تعمل.

### الأجهزة المتوافقة
| الجهاز | الحالة |
|---|---|
| GoXLR (الحجم الكامل) | مدعوم ومجرَّب على جهاز حقيقي (ومعه استوديو السماعات) |
| GoXLR Mini | مدعوم في البرنامج (يُتعرَّف عليه بمعرّف USB، ومعه استوديو السماعات)، **ولم يُجرَّب بعد على جهاز حقيقي** |
| الموديلات البيضاء والإصدارات الخاصة | نفس العتاد السابق، **ولم تُجرَّب بشكل منفصل** |

### المتطلبات
- Windows 10 أو 11 بنظام 64 بت (جُرِّب على Windows 11).
- **تعريف GoXLR من TC-Helicon** (انظر أدناه). جُرِّب مع التعريف 5.57.0.
- WebView2: موجود في Windows 11، ويضيفه المثبّت على Windows 10 إن لم يكن موجودًا.

### التثبيت
1. حمّل **NEXRUX-AUDIO-Setup.exe** من الزر أعلى الصفحة.
2. شغّله. يُثبَّت لحساب Windows الخاص بك فقط، ولا يحتاج صلاحيات المسؤول.
3. قد تظهر رسالة SmartScreen «Windows protected your PC»:
   - السبب أن المثبّت جديد وغير موقّع بشهادة مدفوعة.
   - اضغط **More info ← Run anyway**.
   - يمكنك التحقق من الملف ببصمة SHA-256 المنشورة في صفحة الإصدار.
4. يفتح **الإعداد الأول**: اختر اللغة، ووصّل جهاز GoXLR، واتبع الخطوات.

**أغلق برنامج GoXLR الرسمي** أثناء استخدام NEXRUX AUDIO، فلا يتحكم بالجهاز إلا برنامج واحد في كل مرة.
- لا يحذف NEXRUX AUDIO البرنامج الرسمي أبدًا.
- يستطيع الإعداد الأول إيقاف تشغيله مع Windows إن أردت.

### استوديو السماعات (اختياري)
يعتمد الـ EQ المباشر على **Equalizer APO 1.4.2**، وهو برنامج مجاني مفتوح المصدر (رخصة GNU GPL v2، من تطوير Jonas Thedering).
يرفقه NEXRUX AUDIO دون تعديل، فلا تحتاج إلى تنزيله بنفسك. ولا يُثبَّت شيء إلا بطلبك:
1. افتح **استوديو السماعات** (أو **الإعدادات ← مكوّن استوديو السماعات**)، واضغط **تفعيل استوديو السماعات**.
2. يتحقق البرنامج من بصمة المثبّت ثم يشغّله:
   - يطلب Windows صلاحيات المسؤول.
   - المثبّت غير موقّع رقميًا من مطوره، فقد يحذّرك Windows. هذا متوقع.
3. في نافذة **Device Selector**، اختر قنوات تشغيل GoXLR فقط: **System وGame وChat وMusic وSample**.
   - لا تختر المايك أو Chat Mic أو Broadcast Stream Mix.
   - اضغط OK. يتوقف الصوت بضع ثوانٍ.
4. اختر تبويب قناة، وفعّلها، واضبط الصوت.
   - لا يحتاج الكمبيوتر إلى إعادة تشغيل.
   - لا يتغير تعريف GoXLR ولا الـ Firmware ولا التوجيه ولا السلايدات.

معلومات مهمة:
- تسمع EQ القناة في السماعة، **ويصل أيضًا** إلى مزيج البث إذا كانت القناة موجّهة إلى البث.
- المداخل الفيزيائية (المايك وLine In وConsole) لا تُعالج.
- بعد إعادة تثبيت تعريف GoXLR، استخدم **الإصلاح** في نفس قسم الإعدادات.
- في القسم نفسه: **استعادة إعدادات الصوت الأصلية** و**إزالة المكوّن**.

### تعريف GoXLR
- يحتاج الجهاز إلى تعريف الصوت الخاص بـ TC-Helicon.
- التعريف **غير مرفق** بهذا التحميل، لأن ترخيص TC-Helicon لا يسمح بإعادة توزيعه.
- يفحص البرنامج وجود التعريف في **الإعدادات ← تعريف GoXLR** وفي الإعداد الأول.
- يمكنه تنزيل التعريف **من موقع TC-Helicon الرسمي**، والتحقق من توقيعه قبل تشغيله.
- يمكنك أيضًا تثبيته بنفسك من tc-helicon.com.

### التحكم من الجوال
1. في الكمبيوتر: **الجوال ← السماح للجوالات على شبكتي ← تشغيل**.
2. اضغط **إقران جوال**، وامسح رمز QR بالجوال وهو على نفس الواي فاي.
3. يحذّرك المتصفح مرة واحدة من الشهادة، لأنها صُنعت على جهازك. قارن البصمة الظاهرة في نافذة الإقران ثم تابع.
4. يمكنك بعدها إضافة الصفحة إلى الشاشة الرئيسية.

### التحديثات
يفحص البرنامج هذه الصفحة تلقائيًا، ويعرض سجل التغييرات عند صدور نسخة جديدة في صفحة **التحديثات**.
- التحديثات موقّعة. إذا كان الملف المنزَّل معدّلًا أو تالفًا يُرفض، ولا يُثبَّت شيء.
- تبقى كما هي: البروفايلات، والإعدادات، والتعريف، والتشغيل مع Windows.

### المشكلات والاستفسارات
- افتح [بلاغًا (Issue)](https://github.com/1MrSA/nexrux-audio-releases/issues/new/choose).
- اذكر فيه: إصدار Windows، وإصدار NEXRUX AUDIO (الإعدادات ← حول)، وموديل جهاز GoXLR.
- لا تنشر بيانات شخصية.

---

## Screenshots — صور

| | |
|---|---|
| ![First Run setup](assets/screenshots/setup.png) | ![Mixer](assets/screenshots/mixer.png) |
| ![Microphone](assets/screenshots/mic.png) | ![Routing](assets/screenshots/routing.png) |
| ![Effects](assets/screenshots/effects.png) | ![Lighting](assets/screenshots/lighting.png) |
| ![Settings (Arabic)](assets/screenshots/settings-ar.png) | <img src="assets/screenshots/phone.jpg" alt="Phone" width="260"> |

<sub>Pictures taken with the built-in simulated GoXLR on a clean installation (no personal data).
الصور مأخوذة بجهاز GoXLR المحاكى المدمج في البرنامج، على تثبيت نظيف بلا بيانات شخصية.</sub>

---

## Legal — قانوني

- NEXRUX AUDIO is **independent software**. It is **not made, endorsed or supported by TC-Helicon or
  Music Tribe**. GoXLR, GoXLR Mini, TC-Helicon and Music Tribe are trademarks of their owners.
- NEXRUX AUDIO برنامج **مستقل**، **ولا تصنعه شركة TC-Helicon أو Music Tribe ولا تتبناه ولا تدعمه**.
  أسماء GoXLR وGoXLR Mini وTC-Helicon وMusic Tribe علامات تجارية لأصحابها.
- Free to download and use. This repository holds the Windows releases and update files only.
- Third-party components (GoXLR Utility daemon — MIT, Music Tribe resources, fonts — OFL 1.1, Tauri and
  Rust / JavaScript packages) and their licences: [NOTICE.md](NOTICE.md) and
  `NEXRUX-AUDIO-LICENSES.txt` attached to every release (also installed with the program).
- The TC-Helicon GoXLR driver is never distributed here.
