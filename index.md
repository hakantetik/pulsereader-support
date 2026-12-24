---
title: PulseScreen Support
---

# PulseScreen Support

[English](#english) | [Türkçe](#türkçe) | [Privacy Policy / Gizlilik Politikası](privacy.html) | [Version History / Sürüm Geçmişi](versions.html)

## English

### What is PulseScreen?

PulseScreen is an iPhone and iPad app that shows your live heart rate. It reads the heart rate from a Garmin watch with **Broadcast Heart Rate** turned on, or from any standard Bluetooth heart rate strap (Bluetooth Low Energy Heart Rate Service).

It shows 5 heart rate zones in Garmin-style colors, a live chart, min / average / max, estimated active calories, and keeps a history of your sessions with notes. You can export a session as a CSV file for Excel, and sync your history through your own iCloud. The app is available in English, Türkçe, Español, Deutsch, Français, Italiano and 简体中文. There is no account, no ads and no tracking, and the app is free.

PulseScreen is an independent app, not affiliated with or endorsed by Garmin. It is not a medical device.

### How to use it

1. On your watch, turn on Broadcast Heart Rate (the app has a step-by-step Help screen for your watch model), or put on a Bluetooth heart rate strap.
2. Open PulseScreen and allow Bluetooth access when asked.
3. Tap your device in the list. Your heart rate, zone and estimated calories update live.
4. Tap **Pause** to take a break and **Resume** to go on; total and active time are shown separately. Tap **End** to save the session to History. Add an optional note, and export a CSV from the session if you wish.
5. In **Settings**, enter your birth year, sex and resting heart rate, choose the max heart rate formula and zone method, and enter your weight (required for calories; VO₂max is optional).

### FAQ

**The app cannot find my watch.**
- Make sure Broadcast Heart Rate is turned on and shows as active on the watch. The menu name depends on the model and language (usually Health & Wellness > Wrist Heart Rate > Broadcast Heart Rate). The Help screen in the app lists the steps.
- Allow Bluetooth for PulseScreen in Settings > Privacy & Security > Bluetooth.
- A watch that is already connected to the Garmin Connect app can stay connected to it; PulseScreen also asks your iPhone or iPad for connected heart rate devices. If it still does not show up, turn Broadcast Heart Rate off and on again, then restart the scan in the app.

**It says there is no contact / the heart rate shows nothing.**
The watch or strap sends a value only when it has skin contact. With no contact, or a heart rate of 0, no sample is recorded. Tighten the watch above the wrist bone, moisten the strap electrodes, and make sure the sensor is not paused.

**Why is there no HRV (RMSSD)?**
RMSSD is shown only if your device sends beat-to-beat (RR) intervals. Many watches broadcast only the heart rate, so no value is shown rather than a made-up one.

**Are the calories exact?**
No, they are estimates of active calories; resting energy is not included. If you enter your VO₂max, the estimate uses your heart rate reserve (resting and max heart rate; Swain & Leutholtz, 1997) and your weight. Without VO₂max it uses the Keytel et al. (2005) formula (heart rate, weight, age and sex) minus resting energy. Calories are not counted below Zone 1 heart rate. Treat them as a rough guide.

**Why are my calories lower since version 1.1?**
Earlier versions included the energy you would burn at rest. From 1.1 on, only active calories are shown, so the same workout gives a lower, more realistic number. Sessions already in History keep their old values.

**How does iCloud sync work? Can I turn it off?**
Your session history and your settings (such as age, weight, VO₂max and zones) sync between your devices signed in to the same Apple ID, using your own private iCloud storage. The developer cannot see it. You can turn sync off in Settings > Sync (the change applies the next time you open the app). With sync off, history and settings stay only on that device.

**How do I export a CSV for Excel?**
Open a session in History and use the export (share) button. The file uses semicolons as separators and UTF-8 with a byte order mark, so Excel opens it directly.

**Which language is used?**
By default your device language if it is supported (English, Türkçe, Español, Deutsch, Français, Italiano, 简体中文), otherwise English. You can change it in Settings > Language; it applies the next time you open the app.

**Does it work with Apple Health?**
No, PulseScreen does not use Apple Health.

### Contact

Questions, bug reports, ideas: **hakantetik@gmail.com**. You can also use Settings > Send feedback in the app, which prepares an email for you (device information and the last session CSV are optional, and you see them before sending).

Privacy: [Privacy Policy](privacy.html)

---

## Türkçe

### PulseScreen nedir?

PulseScreen, canlı nabzınızı gösteren bir iPhone ve iPad uygulamasıdır. Nabzı, **Nabzı Yayınla** özelliği açık bir Garmin saatten ya da standart bir Bluetooth nabız bandından (Bluetooth Low Energy Heart Rate Service) okur.

Garmin tarzı renklerle 5 nabız bölgesi, canlı grafik, min / ortalama / maks, tahmini aktif kalori gösterir; oturumlarınızı notlarla birlikte geçmişte saklar. Oturumu Excel için CSV olarak dışa aktarabilir, geçmişinizi kendi iCloud'unuz üzerinden eşitleyebilirsiniz. Uygulama English, Türkçe, Español, Deutsch, Français, Italiano ve 简体中文 dillerindedir. Hesap, reklam ve izleme yoktur; uygulama ücretsizdir.

PulseScreen bağımsız bir uygulamadır; Garmin ile bağlantılı değildir, Garmin tarafından onaylanmamıştır. Tıbbi cihaz değildir.

### Nasıl kullanılır

1. Saatinizde Nabzı Yayınla'yı açın (uygulamada saat modelinize göre adım adım Yardım ekranı vardır) ya da bir Bluetooth nabız bandı takın.
2. PulseScreen'ı açın, istenince Bluetooth iznini verin.
3. Listeden cihazınıza dokunun. Nabzınız, bölgeniz ve tahmini kalori canlı güncellenir.
4. Ara vermek için **Duraklat**'a, sürdürmek için **Devam et**'e dokunun; toplam ve aktif süre ayrı gösterilir. Oturumu Geçmiş'e kaydetmek için **Sonlandır**'a dokunun. İsterseniz not ekleyin; oturumdan CSV dışa aktarabilirsiniz.
5. **Ayarlar**'da doğum yılı, cinsiyet ve dinlenme nabzını girin, maks nabız formülünü ve bölge yöntemini seçin; kilonuzu girin (kalori için gerekli; VO₂maks isteğe bağlı).

### Sık sorulan sorular

**Uygulama saatimi bulamıyor.**
- Saatte Nabzı Yayınla'nın açık ve etkin olduğundan emin olun. Menü adı model ve dile göre değişir; uygulamadaki Yardım ekranı adımları gösterir.
- Ayarlar > Gizlilik ve Güvenlik > Bluetooth'ta PulseScreen'a izin verin.
- Garmin Connect uygulamasına bağlı bir saat ona bağlı kalabilir; PulseScreen iPhone veya iPad'inize zaten bağlı nabız cihazlarını da sorgular. Yine de görünmezse Nabzı Yayınla'yı kapatıp açın ve uygulamada taramayı yeniden başlatın.

**Temas yok diyor / nabız görünmüyor.**
Saat veya bant yalnızca cilt teması varken değer gönderir. Temas yoksa ya da nabız 0 ise örnek kaydedilmez. Saati bilek kemiğinin üstünde sıkın, bant elektrotlarını nemlendirin, sensörün duraklatılmadığından emin olun.

**HRV (RMSSD) neden yok?**
RMSSD yalnızca cihazınız atımlar arası (RR) aralık gönderiyorsa gösterilir. Birçok saat yalnızca nabzı yayınlar; uydurma değer göstermek yerine hiçbir şey gösterilmez.

**Kaloriler kesin mi?**
Hayır, bunlar aktif kalori tahminidir; dinlenme enerjisi dahil değildir. VO₂maks girdiyseniz tahmin, nabız rezervinize (dinlenme ve maks nabız; Swain ve Leutholtz, 1997) ve kilonuza dayanır. Girmediyseniz Keytel ve ark. (2005) formülünden (nabız, kilo, yaş ve cinsiyet) dinlenme enerjisi çıkarılır. Bölge 1 nabzının altında kalori sayılmaz. Yaklaşık bir gösterge olarak düşünün.

**1.1 sürümünden beri kalorim neden daha düşük?**
Önceki sürümler dinlenirken de harcayacağınız enerjiyi içeriyordu. 1.1'den itibaren yalnızca aktif kalori gösterilir; aynı antrenmanda daha düşük, daha gerçekçi bir değer görürsünüz. Geçmişteki eski oturumların değerleri değişmez.

**iCloud eşitleme nasıl çalışır? Kapatabilir miyim?**
Oturum geçmişiniz ve ayarlarınız (yaş, kilo, VO₂maks, bölgeler gibi), aynı Apple Kimliği ile oturum açmış cihazlarınız arasında kendi özel iCloud alanınızla eşitlenir. Geliştirici göremez. Ayarlar > Eşitleme'den kapatabilirsiniz (değişiklik uygulamayı bir sonraki açışınızda geçerli olur). Kapalıyken geçmiş ve ayarlar yalnızca o cihazda kalır.

**Excel için CSV'yi nasıl alırım?**
Geçmiş'te bir oturumu açın ve dışa aktar (paylaş) düğmesini kullanın. Dosya noktalı virgülle ayrılmış, UTF-8 BOM'ludur; Excel doğrudan açar.

**Hangi dil kullanılır?**
Cihaz diliniz destekleniyorsa o, değilse İngilizce. Ayarlar > Dil'den değiştirebilirsiniz; uygulamayı bir sonraki açışınızda geçerli olur.

**Apple Sağlık ile çalışır mı?**
Hayır, PulseScreen Apple Sağlık'ı kullanmaz.

### İletişim

Soru, hata bildirimi, öneri: **hakantetik@gmail.com**. Uygulamada Ayarlar > Geri bildirim gönder ile hazır bir e-posta da oluşturabilirsiniz (cihaz bilgisi ve son oturum CSV'si isteğe bağlıdır, göndermeden önce görürsünüz).

Gizlilik: [Gizlilik Politikası](privacy.html)

---

<small>Garmin, fēnix, epix, Enduro, quatix, tactix, MARQ, Descent, Forerunner, Instinct, Venu, vívoactive, Approach, D2 and HRM-Pro are trademarks of Garmin Ltd. or its subsidiaries. Polar and Wahoo TICKR are trademarks of their respective owners. PulseScreen is an independent app and is not affiliated with or endorsed by these companies.</small>

<small>Garmin, fēnix, epix, Enduro, quatix, tactix, MARQ, Descent, Forerunner, Instinct, Venu, vívoactive, Approach, D2 ve HRM-Pro, Garmin Ltd. veya bağlı şirketlerinin ticari markalarıdır. Polar ve Wahoo TICKR, ilgili sahiplerinin ticari markalarıdır. PulseScreen bağımsız bir uygulamadır; bu şirketlerle bağlantılı değildir ve onlar tarafından onaylanmamıştır.</small>
