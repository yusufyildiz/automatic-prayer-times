# Changelog

## 2.3.0

### Eklendi
- Vakit başına ses seviyesi: `number.ezan_ogle_ses`, `number.ezan_ikindi_ses`, `number.ezan_aksam_ses`,
  `number.ezan_yatsi_ses` (`number.ezan_sabah_ses` zaten vardı). Ayarlanmamış vakit genel sesi (`number.ezan_ses`) kullanır;
  entity her zaman o vaktin etkin sesini gösterir.

## 2.2.0

### Eklendi
- `number.ezan_ses` ve `number.ezan_sabah_ses` (%0–100): ses seviyesi HA'dan (ör. aile tableti) çalışırken
  değiştirilebilir. Ayarlanınca `volume` / `fajr_volume` seçeneklerinin yerine geçer ve `/data/state.json`'da saklanır.

## 2.1.0

### Eklendi
- Vakit başına ses dosyası (makam): `ogle_audio_file`, `ikindi_audio_file`, `aksam_audio_file`, `yatsi_audio_file`.
  Eski sürümdeki `audioFiles` ayarının karşılığı. Cuma öğlesinde `friday_audio_file` önceliklidir.
- Ramazan modu geri geldi: `ramadan`, iftar ve sahur uyarıları (dosya, kaç dk önce, ses seviyesi).
  Eski sürümden farkı: sahur uyarısı sabah ezanına değil **imsaka** göre zamanlanır.

## 2.0.0

İlk Home Assistant add-on sürümü (önceki sürüm: Raspberry Pi üzerinde systemd servisi).

### Eklendi
- Home Assistant add-on paketi (`config.yaml`, Dockerfile, çeviriler, watchdog).
- Çıkış modları: `media_player` (HA medya oynatıcısı, `media-source`) ve `local` (PulseAudio).
- MQTT discovery: vakit sensörleri (timestamp), `sensor.ezan_sonraki_vakit`, `sensor.ezan_sonraki_ezan`,
  `sensor.ezan_son_calan`, `switch.ezan_sustur` + vakit bazında susturma, `button.ezan_test`, `button.ezan_durdur`.
- İmsak ezanı (sabah ezanından ayrı, varsayılan kapalı).
- Ezan sonrası hoparlörün önceki ses seviyesini geri yükleme.
- Diyanet konum sayfasından vakit okuma (Excel endpoint'i artık HTML döndürüyor, abdus.dev API'si hata veriyor).
- Günlük vakit yenileme (03:00) ve önbellekle birleştirme.

### Düzeltildi
- Yılbaşı: vakitler her çekişte üzerine yazılıyordu ve "gelecek yıl" ön-çekimi aslında içinde bulunulan yılı çekiyordu.
  Bu yüzden 1 Ocak'ta veri kalmıyordu. Artık veriler birleştiriliyor, 30 günlük tablo da yılı aşıyor.
- O güne ait veri yoksa dünkü zamanlamalar silinmiyor ve ezan dünkü saatlerle çalmaya devam ediyordu.
- "Bugün" süreç saat dilimine göre seçiliyordu. Artık ayarlanan saat dilimi kullanılıyor.
- Yeniden başlatmada aynı ezan tekrar çalabiliyordu. Çalan ezanlar artık `/data/state.json`'a kaydediliyor.
- Susturma durumu yeniden başlatmada kayboluyordu. Artık kalıcı.

### Kaldırıldı
- Web dashboard, HTTPS/PWA ve REST API. Ayarlar artık HA arayüzünden yapılıyor, durum entity'lerden izleniyor.
- castv2 ile doğrudan Google Cast bağlantısı. Yerine `media_player` modu geldi.
- Ramazan iftar/sahur uyarıları. Aynı iş `sensor.ezan_aksam` ve `sensor.ezan_imsak` ile HA otomasyonu olarak yapılabilir.
