# TUKA Game System OTA

ESP32 tabanlı **TUKA Game System** firmware ve OTA güncelleme deposu.

## Güncel Sürüm

v1.29 — Build 129
Hafıza oyununun yerine Lazer Savaşı ve Kale Savunması eklendi. 1P CPU veya 2P seçilebilir. Zorluk dört seviyeli ve ortaktır. Her iki oyun da mevcut efektleri kullanır.
Lazer: 5 can. Kısa basıp bırak. Güçlü atış için uçtaki beyaz ışıkları bekle ve bırak. Güçlü atış 2 hasar verir. Atışlar çarpışınca güçleri birbirinden düşer. Turuncu göstergeler dolunca soğumayı bekle.
Kale: 10 can. Turuncu saldırı yeşil alana yaklaştığında bas. Beyaz kalkan kısa süre açık kalır. Yeniden basmak için yeşili bekle. Saldırı sıklığı giderek artar.
Aynı anda son canlar giderse tek canla devam edilir. Enkoder kısa basış duraklatır, uzun basış menüye döner. SD kart değişikliği gerekmez.

## Önceki sürümler

v1.28 — Build 128
- Ana menüde Ayarlar altında Sistem Bilgileri. Enkoder ile sayfa seç, kısa basarak aç. 5/6 Donanım Testi, 6/6 Son Güncelleme. Son güncelleme notları cihazda çalışan sürüme aittir.
- Canlı CPU frekansı, çekirdekler, RAM, Flash, OTA, ağ, pil, çalışma süresi, görevler, ekran ve LED bilgileri. CPU yükü yalnızca FreeRTOS çalışma süresi istatistikleri varsa ölçülür. N/A ölçüm yok demektir. LOOP uygulama döngü hızıdır.
- Testte basılı tutulan oyuncu tuşunun tarafında 6 LED takım renginde yanar. P1 GPIO34 ve P2 GPIO35 için HIGH serbest, LOW basılı. Yanındaki sayı kabul edilen basışlardır. Taraf değişiminde ekrandaki takım rengini izle. Her iki girişte harici 10 kΩ pull-up gerekir.
- Enkoder dönüşü ve kısa tıklamalar, dokunmatik X/Y ve dokunma adedi gösterilir. Ekran testi için renk şeridine dokun. Dokunarak veya kısa basarak renk değiştir. Uzun basarak çık.
- Kaçan buton kenarlarına karşı pin örnekleme ve teniste kısa servis basışları. Hakkında sayfasında daha okunaklı yazı.

## v1.27

v1.27 — Build 127

- Üst çubukta sağda pil ve yüzde, solunda bağlantı simgesi. Ağ bağlantısı yokken kırmızı X, Wi-Fi kapalıyken simge yok.
- Wi-Fi aç/kapat ilk satırda. Otomatik kapatma ve ağ kayıtları korunur.
- Refleks Avı ve Reaksiyon Düellosu için doğru insan vuruşlarında en fazla 200 ms ise övgü anonsu. Normal isabette puan efekti, maç sonunda galibiyet anonsu öncelikli.
- Sürüm ve derleme dosyalarından TEST son eki kaldırıldı. Mevcut SD kart içeriği kullanılır.

## Önceki sürümler

v1.26 TEST — Build 126
- P1/P2 için ilk basış anı korunur. Yeniden basış için 25 ms kararlı bırakma ve ilk basıştan itibaren 45 ms gerekir.
- Hafıza gösterimi 750 ms, aralık 375 ms. Eski kısa süreler ilk geçişte 750 ms olur. 400–1500 ms arasında 50 ms adımla değiştirilebilir.
- Hazır ekranındaki ANONS yazısı kaldırıldı. Sesler korunur.
- Refleks Avı 12 hedefte 6 mavi ve 6 kırmızı kullanır. Aynı renk tekrar edebilir. Uzun dönüşümlü seriler sınırlıdır.
- Gun 0121–0130, Arcade 0131–0140, Retro 0141–0150. SD ek paketinin mp3 klasöründeki 30 dosyayı kartın mevcut /mp3 klasörüne ekle. Aynı numaralar kullanımdaysa önce yedekle. Eski efektler ve anonsları silme. Ses Ayarları > Ses Stili ile seç.

## v1.25

v1.25 TEST — Build 125

- Wi-Fi ayarlarında ikinci sayfada Otomatik WiFi Kapatma. Varsayılan kapalı. Tercih saklanır. Açılıştan 30 saniye sonra Wi-Fi bir kez kapanır, kayıtlı ağlar ve açılış tercihi korunur. 30 saniye geçtikten sonra etkinleştirilirse sonraki açılışta uygulanır. OTA sırasında kapanış ertelenir. Manuel açılan Wi-Fi süre dolduktan sonra açık kalır.
- Bluetooth başlatılmaz. Menülerde 30 saniye işlem yapılmazsa şerit söner ve ekran en fazla %25 olur. Enkoder, dokunma veya oyuncu tuşuyla normal parlaklık ve sırayla menü animasyonu geri gelir. Oyun ekranı ve OTA bu beklemenin dışındadır. Müzik ayarları değişmedi.
- Düşük pil uyarısı %20, ekran tasarrufu %10 altı ve geri dönüş %50 üzeri olarak korundu.
- Kaydırarak değiştirilen ayarlar son değişiklikten 600 ms sonra topluca saklanır. Kaydetme tamamlanmadan enerji kesilirse son değişiklik kaybolabilir.
- Wi-Fi durum kontrolü 50 ms aralıklı. Menü satırları ortak çizim kodunu kullanır. Yardım metinleri ayrı C++ dosyasındadır. Eski ayar dönüştürme kodu korunur.
- Tam ESP32 derlemesi ve fiziksel cihaz testi bekleniyor. Bu pakette hazır BIN yok.

## v1.24

v1.24 TEST — Build 124

- GPIO19 tam parlaklıkta sabit HIGH, diğer seviyelerde 25 kHz / 10 bit PWM. Pin dizilimi değişmedi.
- Ses, genel ayarlar, ekran ve oyun değerlerinde satır güncellemesi. Klavye hareketinde iki tuş çerçevesi ve yazarken önizleme güncellenir.
- Hazır ekranında giriş anonsu sırasındaki iki buton da saklanır. Takım renklerinde 4 piksel çerçeve.
- Pil uyarısı %20 dahil başlar. %20–2 arası yüzde başına bir kez, %1 ve altında 10 saniyede bir. Ses ve spiker açık olmalı. Ekran tasarrufu <%10 ve geri dönüş >%50.
- Mod ve CPU zorluğu tüm oyunlarda ortak kaydedilir. Oyunun ayarlarında Kolay, Normal, Zor veya Deli seçilir. Hazır ekranında bastığın taraf sana ait olur.
- Reaksiyon ve Refleks Avı için tepki süresi, Hız Yarışı ve Halat için basış temposu, Hedef için nişan sapması ayarlanır.
- Hafıza için SOLO veya 1P CPU seçilir. İki renk tuşunu da kullan. Başarılı diziyi CPU tekrarlar. İlk hata yapan kaybeder.
- Hakkında iletişim adresi tuka3d@hotmail.com olarak değişti.
- GitHub BAT, sürüme uygun .ino.bin dosyasını masaüstünde ve build altında arar. Birden fazla aday varsa elle seçim ister.
- 4 MB ESP32 Dev Module için Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS). Eski küçük bölümden ilk geçiş USB ile.

## Önceki sürümler

**v1.23 — Build 123 (USB test)**

- Wi-Fi: 12 ag profili, basarili baglanti sonrasi kalici kayit; eski tek profil aktarimi, en guclu gorunen aga baglanma, basarisinda digerlerini deneme, asenkron tarama.
- Kayitli Aglar: sinyal seviyesi (dBm), yesil bagli / gri gorunmeyen, manuel baglan ve Agi Unut. Wi-Fi ac/kapat kalici.
- 0114 yalniz yeni kayitli olmayan ağa ilk basarili baglanti veya Wi-Fi kapat/ac sonrasi; her baglantida Sistem cevrimici 0041. Tek DFPlayer dolu ise anons siraya alinir. Kullanici 0041 anonsunu onayladi.
- Dokunmatik klavye: EC11 ile karakter, mod, ikon, sil, bosluk, kaydet/baglan ve geri; sari secim cercevesi. Rusca oyuncu adi Kiril, Wi-Fi sifresi Latin. Dil her acilista TR.
- GPIO19 aktif HIGH 5 kHz PWM, ekran parlakligi %10-100 (5 adim), kalici ayar; ekran yonu Duz/Ters, Genel Ayarlar ve Ekran Ayarlarinda.
- Pil <%10: ekran %30; >%50: kaydedilen parlakliga don; %10-50 arasi son durum korunur. Tasarruf durumu reset sonrasinda da hatirlanir.
- Dusuk pil / kritik pil uyarisi ekran basliginda oyun ve klavye dahil; ses uyarisi oyun sirasinda da calar, zorunlu oyun anonslarini kesmez. Mevcut ses/spiker kapatma ayarlari korunur. %9-2 her seviyede bir kez, <=%1 her 10 sn.
- Pil ADC orneklemesi oyun dongusune yayildi; uzun sure butona basmak olcumu engellemez. Mevcut LED serit parlaklik tasarrufu korunur.
- Build 123, GPIO19 disinda pin plani ve v1.22 ayarlari/istatistikleri korunur. GitHub BAT/PS1, README ve kümülatif CHANGELOG dahildir.
- USB test surumu. Tam ESP32 derlemesi ve fiziksel cihaz testi yapilmadi. Secili C++ fonksiyonlari host ortaminda test edildi.

## v1.22 önceki değişiklikler

v1.22 (test)
-----
- 0041–0115 arasındaki 75 MP3 anonsun ölçülen süreleri ANONS_SURELERI.h dosyasına işlendi; ölçüm tablosu CSV olarak eklendi.
- DFPlayer erken bitiş bildirimleri ölçülen süre dolmadan kabul edilmez; zaman aşımı toleransı 500 ms.
- Tek kişilik LED Tenis girişinde oyuncu/CPU anons zinciri ve hazırlık anonsları düzenlendi.
- İki oyuncu hazır olduğunda ortak hazır anonsu için bekleyen durum eklendi.
- Oyuncu hazırlığı sırasında arka plan müziğinin yeniden başlaması engellendi.
- Pil uyarılarında ölçülen süre ve 500 ms tolerans kullanılır.
- PCB pinleri ve mevcut ayarlar korundu. Build 122.
- Anons konuşma içerikleri ve fiziksel cihaz davranışı doğrulanmadı; derleme testi yapılmadı.

## v1.21 önceki değişiklikler

v1.21 (test)
-----
- Sahada denenmis v1.19 kaynak kodu temel alindi; v1.20 ayri tani surumu olarak kaldi.
- Acilis anonsu kaldirildi. Yalniz kararli Wi-Fi baglantisinda 0114 bir kez; acilis muzigi ilk baglanti denemesi sonrasinda.
- Hazirlik: yeni fiziksel birakma/basma, 25 ms filtre, eski kesme olaylari temizlenir. CPU modunda insan tarafini oyuncu secer.
- LED Tenis girisi kisaltildi. Geri sayim sadece hazir oyuncular sonrasinda.
- Her golden sonra yeni servis icin insan (1P) veya gol yiyen taraf (2P) tusuna basmali.
- Top sinirlandirma, tekrar puan engeli, mac sonu LED temizligi tek sefer, kazanan anonsu oncelikli.
- Anons sureleri icin ffprobe araci; gercek 0041-0115 dosyalari yuklenmediginden varsayilan sureler henuz tahmini.
- PCB pinleri, ses numaralari, encoder ayari ve NVS korunur. Diger oyunlarin giris/galibiyet zincirleri kisaltildi.
- Derleme ve donanim testi yapilmadi; USB ile deneme onerilir.

## v1.19 önceki değişiklikler


- Ses komutları tek bir zamanlayıcıdan gönderiliyor. Eski ses durmadan başka profilin ses seviyesi uygulanmıyor; oynatım sırasında gecikmiş volume guard komutları kaldırıldı.
- Oyun efektleri, spiker ve müzik ses seviyeleri bağımsız kalıyor. Pil uyarıları efektler tarafından kesilmiyor.
- **Ayarlar → Genel Ayarlar → Encoder Yönü → Normal / Ters** eklendi. NVS'de kalıcı.
- PCB pinleri ve 0041–0115 anons haritası değişmedi.
- 40 efekt dosyası aktif RMS seviyesine göre dengelendi; kişisel konuşma dosyaları için isteğe bağlı ayrı FFmpeg aracı var.
- Tam firmware derlemesi ve gerçek cihaz testi henüz yapılmadı.

## OTA Adresleri

Manifest:
```text
https://raw.githubusercontent.com/tuka50/tuka-game-update/main/version.json
```

Firmware:
```text
https://raw.githubusercontent.com/tuka50/tuka-game-update/main/firmware/TUKA_GameSystem_latest.bin
```

## Sürüm Geçmişi — En Yeniden Eskiye

```text
v1.22 (test)
-----
- 0041–0115 arasındaki 75 MP3 anonsun ölçülen süreleri ANONS_SURELERI.h dosyasına işlendi; ölçüm tablosu CSV olarak eklendi.
- DFPlayer erken bitiş bildirimleri ölçülen süre dolmadan kabul edilmez; zaman aşımı toleransı 500 ms.
- Tek kişilik LED Tenis girişinde oyuncu/CPU anons zinciri ve hazırlık anonsları düzenlendi.
- İki oyuncu hazır olduğunda ortak hazır anonsu için bekleyen durum eklendi.
- Oyuncu hazırlığı sırasında arka plan müziğinin yeniden başlaması engellendi.
- Pil uyarılarında ölçülen süre ve 500 ms tolerans kullanılır.
- PCB pinleri ve mevcut ayarlar korundu. Build 122.
- Anons konuşma içerikleri ve fiziksel cihaz davranışı doğrulanmadı; derleme testi yapılmadı.

v1.21 (test)
-----
- Sahada denenmis v1.19 kaynak kodu temel alindi; v1.20 ayri tani surumu olarak kaldi.
- Acilis anonsu kaldirildi. Yalniz kararli Wi-Fi baglantisinda 0114 bir kez; acilis muzigi ilk baglanti denemesi sonrasinda.
- Hazirlik: yeni fiziksel birakma/basma, 25 ms filtre, eski kesme olaylari temizlenir. CPU modunda insan tarafini oyuncu secer.
- LED Tenis girisi kisaltildi. Geri sayim sadece hazir oyuncular sonrasinda.
- Her golden sonra yeni servis icin insan (1P) veya gol yiyen taraf (2P) tusuna basmali.
- Top sinirlandirma, tekrar puan engeli, mac sonu LED temizligi tek sefer, kazanan anonsu oncelikli.
- Anons sureleri icin ffprobe araci; gercek 0041-0115 dosyalari yuklenmediginden varsayilan sureler henuz tahmini.
- PCB pinleri, ses numaralari, encoder ayari ve NVS korunur. Diger oyunlarin giris/galibiyet zincirleri kisaltildi.
- Derleme ve donanim testi yapilmadi; USB ile deneme onerilir.

v1.20 (ayrı teşhis sürümü; bu sürümün tabanı değildir)
- DFPlayer zamanlaması, TFT SPI hızı ve seri monitör tanı kayıtları.

v1.19
-----
- DFPlayer ses komutlari tek bir bloklamayan zamanlayiciya alindi (85 ms minimum komut araligi).
- Parca basladiktan sonra tekrar tekrar ses seviyesi yazan volume guard kaldirildi.
- Profil degisiminde eski ses durdurulur, yeni EQ ve ses seviyesi ayarlanir, sonra PLAY gonderilir.
- Ayni profilde degismeyen EQ/volume komutlari tekrarlanmaz; efekt, spiker ve muzik ses ayarlari ayri kalir.
- Pil uyarisi sirasinda efektlerin anonsu ezmesi onlendi; eski ses bitis mesajlari icin gecis filtresi eklendi.
- Anons kuyrugu, yeni kritik zincir ve tekrar oyun durumlari icin duzenlendi.
- Genel Ayarlar: ENCODER YONU (NORMAL/TERS), 4 dil, tukacfg NVS encrev anahtari ile kalici.
- PCB pinleri, ses numaralari 0041-0115 ve mevcut kullanici ayarlari degismedi.
- 0001-0040 efektleri aktif RMS olcumune gore dengelendi; kullanici anonslari icin istege bagli FFmpeg araci eklendi.
- Gercek ESP32 derlemesi ve donanim testi yapilmadi. Kullanici anons MP3'leri mevcut degil.

v1.18
-----
- Nihai PCB pin plani firmware'e uygulandi.
- P1 GPIO34, P2 GPIO35; harici 10K pull-up zorunlu. Firmware INPUT kullanir.
- TFT/Touch SPI: CS32, DC33, MOSI25, SCK26, MISO27, Touch CS14.
- Touch IRQ kaldirildi; polling devam eder.
- Encoder A17, B16, SW4.
- DFPlayer ESP RX21 / TX22; DFPlayer RX hattinda 3.3K seri direnc.
- Pil ADC GPIO36/VP'ye tasindi; 100K/100K + 100nF filtre.
- 0041-0115 yeni konusma/anons haritasi eksiksiz tanimlandi.
- Eski 0041 dusuk pil gongu kaldirildi; 0041 artik acilis karsilamasi.
- Dusuk pil anonslari 0110, kritik pil anonsu 0111 oldu.
- Spiker anons kuyrugu eklendi; coklu anonslar birbirinin ustune binmeden zincirlenir.
- Opsiyonel anonslar oyun akislarina dagitildi:
  oyun tanitimlari, CPU modu, tur gecisleri, iyi/kotu atis, refleks, replay,
  oyun sonu ovgusu, Wi-Fi ve OTA olaylari.
- Refleks Duellosu GO anonsu gorsel zaman olcumunu geciktirmeden seslendirilir.
- Hedef Vurusu Harika Atis / Iska anonslari eklendi.
- Hafiza oyununda Sira Sende / Dogru / Devam / Yanlis / Rekor anonslari eklendi.
- Hiz Yarisi yarida Haydi Daha Hizli anonsu bir kez calar.
- Refleks Avi dogru/erken basma anonslari eklendi.
- Replay: Bir Tur Daha + Yeni Oyun + Tekrar Hazirlan + Haydi Basliyoruz zinciri.
- OTA yeni surum bulundu / tamamlandi ve Wi-Fi baglandi / kesildi anonslari eklendi.
- SD kart icin 0001-0040 SFX dosyalari MP3 olarak pakete hazir eklendi.
- SD kart dogrulama BAT/PowerShell araci eklendi.

v1.17
-----
- GitHub README surum gecmisi ters kronolojik yapildi:
  en yeni surum en ustte, eski surumler alta dogru gider.
- AYARLAR klasorune ayri EKRAN AYARLARI klasoru eklendi.
- Genel Ayarlar sadeleştirildi: Toplam LED, Maks LED Parlaklik, Dil,
  Fabrika Ayari ve Geri.
- EKRAN AYARLARI:
  Ekran Parlaklik durumu, Ekran Yonu 0/180, Touch Kalibrasyonu,
  Touch Durumu ve Geri.
- Mevcut TFT LED/backlight pini 3.3V'a sabit bagli oldugu icin
  Ekran Parlaklik satiri bilgi amaclidir; sahte bir yazilim slider'i eklenmedi.
  Gercek parlaklik ayari icin backlight PWM donanimi gerekir.
- Yardim/Hakkinda govde metni kompakt 1x2 olcege alindi.
  Eski 2x metinden daha dar, standart 1x metinden daha okunakli yuksekliktedir.
- Yardim/Hakkinda metin alani sagdaki scroll oklarindan once bitecek sekilde
  232 px ile sinirlandi; metin artik oklarin altinda kalmaz.
- Kelime bazli satir sarma korunur; kelimeler ortadan bolunmez.
- Yardim satirlarinda AMAC:, ENCODER:, WIFI AYARLARI: gibi
  iki nokta ust uste ile biten baslik kisimlari kirmizi gosterilir.
- Hakkinda ekraninda Ozel Tesekkur / Adil Ozkan bolumu ve aciklamasi
  komple kirmizi gosterilir.
- Touch kalibrasyonu artik EKRAN AYARLARI icinden yapilir ve tamamlandiginda
  yine EKRAN AYARLARI ekranina doner.

v1.16
-----
- LED Tenis MOD secimi OYUN AYARLARI'ndan cikarildi; LED Tenis oyun lobby'sine tasindi.
- LED Tenis oyun ayarlari 11 satira dusuruldu; CPU zorlugu ve diger teknik ayarlar kendi klasorunde kalir.
- YARDIM ve HAKKINDA metinleri Turkce, Ingilizce, Azerbaycan ve Rusca secili dile gore degisir.
- YARDIM ve HAKKINDA yazi boyutu textSize 2 yapildi.
- Uzun metinler kelime ortasindan bolunmeden otomatik satir sarma ile gosterilir.
- YARDIM ve HAKKINDA ekranlarinda encoder/touch ile satir kaydirma eklendi.
- Genel Ayarlar'a MAKS LED PARLAKLIK eklendi; varsayilan %50.
- Maksimum LED parlakligi tukacfg kalici ayar alaninda saklanir ve firmware guncellemesinde korunur.
- Pil %15 altina indiginde global LED parlakligi en fazla %20'ye sinirlanir.
- Dusuk pil LED modu, pil %50 veya ustune cikana kadar aktif kalir; sonra kullanici parlaklik ayari geri gelir.
- Ana menu LED animasyon genisligi aktif LED sayisiyla orantili hale getirildi.
  LED sayisi azalinca animasyon fiziksel olarak daralir.
- DFPlayer icin non-blocking volume guard eklendi.
  Her track/anons/muzik baslangicindan sonra hedef profil ses seviyesi yeniden uygulanir;
  oyun sirasinda sesin kendiliginden yukselmesi hedeflenerek bastirildi.
- Mevcut TFT backlight LED pini dogrudan 3.3V'a bagli oldugu icin sahte bir ekran parlaklik ayari eklenmedi.
  Yazilimla ekran parlakligi ayari icin backlight'in PWM kontrollu transistor/MOSFET uzerinden surulmesi gerekir.

v1.15
-----
- ISTATISTIK AYARLAR klasorunden cikarildi ve ana menuye tasindi.
- Ana menu sirasi: 7 oyun, AYARLAR, ISTATISTIK, YARDIM, HAKKINDA.
- Ana menu oyun ve sistem ikonlari sabit renkli hale getirildi.
- ISTATISTIK ekrani 3 sayfali, daha buyuk ve anlasilir kart tasarimina gecirildi.
- LED Tenis 1P CPU modunda artik insan tarafi sabit P1 degil.
  Baslangic hazir ekraninda ilk hangi fiziksel P1/P2 butonuna basilirsa
  o taraf oyuncu olur, karsi taraf CPU olur.
- CPU sol/P1 veya sag/P2 fiziksel tarafta oynayabilecek sekilde tenis CPU
  hedef, vurus, skor ve istatistik mantigi genellestirildi.
- Oyun lobby satirlari P1 ISIM ve P2 ISIM olarak sadelestirildi.
  Isim klavyesindeki ICON sekmesi korunur; ikon hala bagimsiz secilebilir.
- Ana menuye detayli YARDIM klasoru eklendi:
  7 oyunun her biri, kontroller, menu kullanimi, Wi-Fi/guncelleme ve ses/pil.
- Ana menuye HAKKINDA ekrani eklendi.
  Tunahan Kara iletisim/sosyal medya bilgileri ve Adil Ozkan tesekkur bolumu eklendi.
- YARDIM ve HAKKINDA menulerine grafik ikonlar eklendi.

v1.14
-----
- Ana menu sadeleştirildi: 7 oyun + grafik disli ikonlu AYARLAR klasoru.
- Wi-Fi, Ses, Genel Ayarlar, Temalar, Istatistik ve Guncellemeler AYARLAR klasorune tasindi.
- Ana menudeki her oyunun basina oyuna uygun hafif vektor ikon eklendi.
- Her oyun lobby'sine OYUN AYARLARI klasoru eklendi.
- Oyuna ozel skor, sure, hiz, zorluk ve oyun parametreleri kendi oyun klasorune tasindi.
- LED Tenis oyun ayarlarina mod, CPU zorlugu, hedef skor, baslangic/min hiz,
  kirmizi/sari/yesil bolgeler, bolge/top parlakligi, top rengi ve golge boyu toplandi.
- Genel Ayarlar artik donanim/arayuz odakli: toplam LED, dil, ekran yonu,
  touch kalibrasyonu ve fabrika ayari.
- Kalici ayar sistemi tukacfg Preferences namespace'i ile eklendi.
- Oyun, ses, tema, oyuncu profili, ekran ve LED ayarlari key-value olarak ayri
  NVS alaninda saklanir; Settings struct degisse bile firmware guncellemesinde geri yuklenir.
- LED Tenis 1P CPU / 2P modu da kalici ayara dahil edildi.
- Wi-Fi mevcut ayri Preferences alaninda, touch kalibrasyonu tukatouch alaninda kalir.
- Guncelleme ekranindaki CIHAZI KAPATMAYIN uyarisi buyutuldu ve kirmizi yapildi.
- Acilis ekraninda GAME SYSTEMS yazisi en uste ve buyuk olarak tasindi.
- Acilis progress bar her adimda komple silinmek yerine yalniz yeni dolan bolumu
  ciziyor; yukleme barindaki yanip-sonme/flicker azaltildi.
- Oyun HUD'unda oyuncu isimleri alan uygunsa daha buyuk gosteriliyor.
- Oyun bitisinde kazanan oyuncunun isim + puan paneli animasyonlu hale getirildi.
- Kazanan panelinin altinda P1 KAZANDI / P2 KAZANDI; CPU modunda CPU KAZANDI yazilir.
- AYARLAR alt ekranlarindaki GERI tuslari AYARLAR klasorune doner.
- OYUN AYARLARI geri tusu ilgili oyunun lobby ekranina doner.
- GitHub README artik guncel surum detayinin yaninda ilk prototipten itibaren
  tum kumulatif surum gecmisini de tasir.
- GitHub OTA hazirlama BAT/PowerShell artik kullanicidan yol istemez.
  Masaustunde TUKA_GameSystem_ESP32_v1_14_GITHUB.ino.bin dosyasini otomatik arar.

v1.13
-----
- Touch kalibrasyonu ayri tukatouch Preferences namespace'ine tasindi.
- Touch kaydi magic/version/checksum ile korunur; Settings migration ve fabrika ayari silmez.
- DFPlayer RX checksum ve track-finished parca numarasi eslestirmesi eklendi.
- Eski SFX finish mesajinin yeni anonsu kapatmasi engellendi; anons oncesi RX flush.
- DFPlayer profil komut araliklari artirildi; asiri yakin hit SFX 70ms ile sinirlandi.
- LED Tenis ISR timestamp + onceki gorunen LED icin 90ms temporal grace.
- Tennis hit grace 2 LED -> 3 LED.
- Alt menu sag deger yazilari alan uygunsa textSize 2.
- 0042-0092 spiker sesleri icin temiz referans TXT/CSV eklendi.

v1.12
-----
- Bulut guncelleme menusu Wi-Fi Ayarlari'ndan kaldirildi ve ANA MENU'nun
  en altina GUNCELLEMELER olarak tasindi.
- CLOUD_LOCAL_BUILD 112 oldu. v1.11.1 build111 cihaz, GitHub'a v1.12
  manifest+firmware yuklendiginde bu surumu buluttan gorebilir.
- XPT2046 touch, T_IRQ FALLING interrupt/isrWake durumuna bagimli olmaktan
  cikarildi. T_IRQ kablosu fiziksel olarak kalabilir; okuma normal polling.
- Touch'ta Z basinc, coklu ornek, raw dagilim, stable press ve release guard
  filtreleri korunarak hayalet tiklamaya karsi koruma devam eder.
- Encoder EC11 okuma tam quadrature/detent sistemine gecirildi.
  Deger fiziksel tik tamamlanmadan degismez.
- Yeni oyun baslangicinda DFPlayer hard audio reset + efekt profili.
- Ana menuye donuste DFPlayer/anons/gong/muzik durumlari hard reset edilip
  menu muzigi fiziksel olarak yeniden baslatilir.
- GUNCELLEMELER ekraninda encoder secimi tam ekran redraw yapmaz;
  sadece iki buton yeniden cizilir, flicker azaltildi.
- TEMALAR ekraninda normal encoder gezintisi tam ekran redraw yapmaz;
  eski/yeni satir yeniden cizilir.
- Tema ayarlarina YAZI RENGI eklendi.
- Tema renk listesine SIYAH/BLACK eklendi.
- Alt menu satirlarinda label yazilari uygun alan varsa textSize 2;
  uzun satirlarda otomatik textSize 1 fallback.
- Ayarlar, Ses, Wi-Fi, Oyun Lobby ve Tema satirlari daha okunur hale geldi.
- Ek font dosyalari eklenmedi. Program flash kullanimi zaten yuksek oldugu icin
  font tipi secimi kaynak/flash tasarrufu amaciyla bu surumde bilerek atlandi.
- Settings version 8; v1.11.1 SettingsV7 ayarlari korunarak migrate edilir.

v1.11.1
-------
- Arduino derleme hatasi duzeltildi:
  mbedtls_sha256_starts_ret / update_ret / finish_ret kullanimi,
  kullanicinin kurulu ESP32-mbedTLS surumunde mevcut olmadigi icin
  mbedtls_sha256_starts / update / finish fonksiyonlarina gecildi.
- GitHub Raw bulut OTA mantigi degismedi.
- CLOUD_LOCAL_BUILD bilincli olarak 111 birakildi; GitHub'daki mevcut
  build 111 manifesti bu surumde de "SISTEM GUNCEL" olarak gorunur.
- SHA-256 firmware dogrulamasi korunur.

v1.11
-----
- Cloudflare Pages tabanli "Buluttan OTA" guncelleme sistemi eklendi.
- Wi-Fi Ayarlari menusune GUNCELLEME KONTROL eklendi.
- Cihaz version.json manifestini HTTPS ile kontrol eder.
- Manifest build numarasi cihazdaki CLOUD_LOCAL_BUILD degerinden buyukse
  yeni surum olarak gosterilir.
- Guncelleme ekrani mevcut/yeni surum ve kisa degisiklik notlarini gosterir.
- Firmware .bin dosyasi cihaz tarafindan indirilip aktif olmayan OTA
  uygulama bolumune yazilir.
- Firmware SHA-256 hash'i cihazda hesaplanir ve manifestteki degerle
  karsilastirilir; uyusmazsa Update.end yapilmaz.
- Firmware boyutu OTA alanindan buyukse indirme/yazma reddedilir.
- Indirme/yazma yuzdesi TFT'de progress bar ile gosterilir.
- Basarili guncellemeden sonra ESP32 otomatik yeniden baslar.
- Mevcut Arduino IDE Wi-Fi OTA sistemi de korunur.
- Cloudflare adresi bir kez CLOUD_MANIFEST_URL sabitine yazilir.
- Windows icin HAZIRLA_GUNCELLEME.ps1 araci eklendi:
  .bin'i kopyalar, SHA-256 ve boyutu hesaplar, version.json hazirlar.

v1.11 - GITHUB RAW GECISI
-------------------------
- Turkiye'de pages.dev erisim problemi nedeniyle Cloudflare Pages terk edildi.
- OTA manifest adresi GitHub Raw olarak sabitlendi:
  https://raw.githubusercontent.com/tuka50/tuka-game-update/main/version.json
- Firmware URL:
  https://raw.githubusercontent.com/tuka50/tuka-game-update/main/firmware/TUKA_GameSystem_latest.bin
- GitHub'a ozel Windows firmware/manifest hazirlama araci eklendi.

v1.10
-----
- Oyundan cikinca menu muzigi bazen susuyordu:
  DFPlayer/bayrak durumu sifirlanip menu muzigi zorla yeniden baslatiliyor.
- Pil sarjdayken 100% / -- dalgalanmasi:
  4.20-6.10V yuksek ADC sicrama araligi dolu pil olarak clamp edilir;
  tek gecersiz olcum son gecerli yuzdeyi silmez.
- Tum menu encoder navigasyonu wrap yerine clamp:
  en altta asagi cevirince en altta, en ustte yukari cevirince en ustte.
- Ses Ayarlari:
  SPIKER ANONSU ACIK/KAPALI
  SPIKER SESI 0-30
- Spiker volume normal efekt volume'dan ayrildi.
- Wi-Fi encoder hareketinde tam ekran redraw yerine satir bazli redraw;
  flicker/titreme azaltildi.
- Hedef Vurusu hareketli top/cursor aktif takim renginde.
- Side Swap renk hesabina dahil.
- Settings version 7; v1.9.1 ayarlari SettingsV6 migrasyonuyla korunur.

SES DOSYA HARITASI
------------------
/mp3/0001-0040 : 4 stil x 10 oyun/SFX
/mp3/0041      : dusuk pil gongu
/mp3/0042-0092 : Suno spiker anonslari
/05/001...     : menu/background muzikleri

DONANIM OZETI
-------------
P1 GPIO32
P2 GPIO33
WS2812 DATA GPIO13
Encoder A/B GPIO21/22
Encoder SW GPIO27
TFT SCK/MOSI/MISO GPIO18/23/19
TFT CS/DC GPIO25/26
Touch CS GPIO14
Touch IRQ GPIO34
DFPlayer RX/TX GPIO16/17
Pil ADC GPIO35, 100K/100K bolucu

v1.9.1
------
- AnnouncerAction ve AudioProfile enum sirasi nedeniyle olusan derleme hatasi
  duzeltildi.
- Tipler fonksiyonlardan onceye alindi ve acik prototype eklendi.

v1.9
----
- Suno kadin spiker anonslari 0042-0092 entegre edildi.
- Oyuna BASLAT deyince oyun hemen hareket etmez; oyuncularin hazir olmasini bekler.
- 2P: P1/P2 birer kez basar; 1P/CPU: yalniz insan oyuncu.
- Baslangic anonsu bittikten sonra oyun fiziksel olarak baslar.
- DFPlayer anons state-machine + timeout fallback.
- Pil 15-ornek median + IIR filtre.
- Buton basisi sonrasi ADC olcumu kisa sure ertelendi.
- Uygun alt menulerde sag-alt GERI.

v1.8
----
- XPT2046 T_IRQ -> GPIO34.
- Hayalet touch icin IRQ + Z basinc + coklu ornek + koordinat dagilim filtresi.
- Press stable / release guard.
- Touch kalibrasyonu IRQ kontrollu.
- OTA sifresi [yerel OTA sifresi].

v1.7
----
- Oyun sonu HAZIR/tekrar sistemi.
- Oyun alanina dokun = direkt tekrar.
- 2P: kendi butonuna cift bas = HAZIR; iki taraf hazir = tekrar.
- 1P modlarda tek oyuncunun cift basisi yeterli.
- Dusuk pil gongu /mp3/0041.
- %9-%2 her yeni yuzdede bir gong; %1 altinda 10 saniyede bir.
- HIZ YARISI / HALAT CEKME kontrollu oyun sesleri.
- REFLEKS AVI cue sesi.

v1.6
----
- Wi-Fi encoder kontrolu ana loop'a alindi.
- Wi-Fi GERI tuslari.
- Ses menusu SIRADAKI SARKI.
- Temalar: Modern, Windows 98, Atari, Neon Cyber, Midnight,
  Retro Amber, Matrix, Arcade 80s.
- Tema vurgu/baslik renkleri.
- GPIO35 ile 1S 18650 pil yuzdesi.
- Ust baslikta pil ikonu/yuzdesi.

v1.5.1
------
- Arduino auto-prototype kaynakli ButtonEvents/GameId/HitZone/SfxCategory
  derleme hatalari duzeltildi.
- Enum/struct ve Kiril katmani yeniden siralandi.
- Acik fonksiyon prototype'lari eklendi.

v1.5
----
- Gercek Kiril Rusca.
- Hafif 5x7 Kiril fontu.
- Rusca oyuncu adi klavyesi.
- UTF-8 icin oyuncu isim buffer'i genisletildi.
- Her reboot/reset/acilista dil TURKCE'ye doner.

v1.4
----
- Wi-Fi parolasi varsayilan gorunur + goster/gizle.
- Klavyeye geri/sil/space/baglan.
- Touch 5 ornek ortalama.
- Oyun adlari Turkce varsayilan.
- Dil: TR / EN / AZ / RU.
- Ekran yonu 0/180.
- Touch kalibrasyon/rotasyon uyumu.

v1.3
----
- Wi-Fi ayarlari ve ag tarama.
- SSID secimi ve Wi-Fi parola klavyesi.
- Wi-Fi bilgileri ayri Preferences alaninda.
- OTA guncelleme.
- Hostname: TUKA-GAME.
- Ilk OTA sifresi: tukaota.
- TFT OTA ilerleme ekrani.
- DFPlayer profil/komut zamanlamasi iyilestirmeleri.

v1.2
----
- Ana menu touch oklar.
- Mavi/kirmizi taraf degistirme (side swap).
- Oyuncu isimleri ve ikonlari.
- Touch isim klavyesi: ABC/abc/123/sembol/ikon.
- HUD'da oyuncu isimleri.

v1.1
----
- Gercek Arduino IDE'de derlenen ilk ESP32 surumu.
- Encoder yonu duzeltildi.
- Menu secim cercevesi izi duzeltildi.
- Touch ayar/ses menu kontrolu ve sayfa ok tuslari.
- Splash yaklasik 4 saniye.
- Oyun sonu encoder kisa bas = tekrar.
- Oyun lobby'leri.
- HIZ YARISI ve REFLEKS AVI eklendi.
- Buton debounce ~7 ms.
- LED Tenis vurus toleransi iyilestirildi.

v1.0 - ESP32 YENIDEN YAZIM
---------------------------
- ESP32-WROOM-32 DevKit mimarisine gecildi.
- P1 GPIO32, P2 GPIO33 interrupt.
- WS2812 GPIO13.
- Encoder GPIO21/22, SW GPIO27.
- ILI9341 + XPT2046 ortak SPI.
- DFPlayer UART2 GPIO16/17.
- Delay'siz oyun dongusu ve yavaslatilmis TFT HUD.
- Ilk oyunlar: LED Tenis, Refleks Duellosu, Halat Cekme, Hedef Vurusu,
  Hafiza 2-Tus.
- Preferences tabanli ayar saklama.

PROTOTIP DONEMI - ESP8266 / NODEMCU (v1.0 ONCESI)
--------------------------------------------------
- 144 WS2812B LED serit uzerinde LED Tenis prototipi.
- Iki oyuncu butonu, TFT, encoder ve DFPlayer Mini.
- Kirmizi/sari/yesil vurus bolgeleri.
- CPU modu, top izi, parlaklik, top rengi, skor ve ses ayarlari.
- TFT flicker, encoder yonu ve buton gecikmeleri ilk prototipte ele alindi.
- Oyun icinde topa vuruldugunda beklemeden karsi yone donme ana hedef oldu.
```


### v1.23 - OTA bolum tablosu duzeltmesi
- ESP32 4 MB Flash: Tools > Partition Scheme > Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS).
- Uygulama/OTA bolumu: 1.966.080 bayt (0x1E0000). GitHub hazirlama siniri buna gore guncellendi.
- Ilk gecis USB ile yapilmalidir. Eski 1.310.720 baytlik OTA bolumu bu firmware'i alamaz.
- Kaynak INO, anonslar ve surum/build (1.23/123) degismedi. Tam derleme ve Windows BAT testi yapilmadi.

v1.28 Build 128 — Font düzeltmesi: FreeSans isteğe bağlıdır. Bulunamazsa Hakkında ekranı 2x yerleşik yazı tipini kullanır.
