# Privacy

DeskLens runs entirely on your PC.

- **Your screen and webcam never leave your computer through DeskLens.** The picture goes only to the DeskLens camera on your PC. What happens next is up to the app you pick it in (Discord, Zoom, Teams…), the same as with any webcam.
- **Webcam effects** (background blur, removal or picture, face tracking) run on your PC with Google's MediaPipe model that ships inside DeskLens. Nothing is downloaded or sent for them; MediaPipe's own usage logging to Google is switched off and blocked. A background picture you choose is copied to `%APPDATA%\DeskLens\webcam-background` and stays there.
- **No account, no ads, no analytics, no tracking.**
- **The only network request** is the update check: DeskLens asks GitHub (`github.com/kloody60/DeskLens-Releases`) whether a newer version exists, on launch and every 30 minutes, and downloads it from there. GitHub sees your IP address like for any download.
- **What is stored on your PC:** your settings in `%APPDATA%\DeskLens\settings.json` and a copy of the camera driver in `%LOCALAPPDATA%\DeskLens\driver`. Uninstalling removes the camera and the driver copy. Settings stay so a reinstall remembers them; delete the folder to remove them too.

---

<div dir="rtl">

## الخصوصية

- DeskLens يشتغل كله على جهازك. **صورة شاشتك وكاميرتك ما تطلع من جهازك عن طريق DeskLens**، تروح بس لكاميرا DeskLens على جهازك، وبعدها البرنامج اللي تختاره (ديسكورد، زوم…) يتعامل معها مثل أي كاميرا.
- تأثيرات الكاميرا (ضبابية الخلفية أو إزالتها أو تغييرها، وتتبّع الوجه) تشتغل على جهازك بنموذج MediaPipe من قوقل اللي داخل البرنامج. ما ينزّل شي ولا يرسل شي، وإحصائيات الاستخدام حقت MediaPipe مقفلة وممنوعة. صورة الخلفية اللي تختارها تنحفظ في `%APPDATA%\DeskLens\webcam-background` بس.
- ما فيه حساب ولا إعلانات ولا تتبع ولا إحصائيات.
- **الاتصال الوحيد بالإنترنت** هو البحث عن تحديثات من GitHub، عند الفتح وكل 30 دقيقة.
- الإعدادات محفوظة في `%APPDATA%\DeskLens\settings.json`. إلغاء التثبيت يشيل الكاميرا وملفات التعريف.

</div>
