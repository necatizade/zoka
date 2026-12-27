# Zoka

Arkadaşlarla tarayıcıdan oynanan blöf bilgi oyunu (en çok 8 kişi).

- Soru gelir, herkes inandırıcı bir sahte cevap yazar. Sahteler gerçek cevapla karışır, herkes doğruyu arar.
- Doğruyu bulmak 1 puan, sahtene kanan her kişi 2 puan.
- 1-3 kişi oynarken şık sayısı 5'ten azsa kalanını oyun kendi sahteleriyle tamamlar. 4 ve daha fazla kişide bunu yalnız oda sahibi ayarlardan açtıysa yapar; kapalıyken kimse yazmadıysa doğrudan doğru cevap gösterilir.
- Doğru cevabı ya da başka birinin yazdığı sahteyi yazan aynı uyarıyı görür: "Başka bir cevap yaz". Hangisi olduğu söylenmez.
- 3 ve daha fazla kişi oynarken, yazarı dışında herkes aynı sahteyi işaretlerse yazarına 2 puan daha.
- Yazma süresi 20, 25 ya da 30 saniye. Herkes bitirince süre beklenmez; bitiren, oyalananı dürtebilir.

Oda mesajları herkese açık MQTT sunucuları (EMQX, HiveMQ, Mosquitto) üzerinden, oda koduyla şifrelenerek taşınır; hesap gerekmez. Oyunu oda sahibinin tarayıcısı yönetir; doğru cevap, seçimler bitene kadar oyunculara gönderilmez. `sorular.json` şifrelidir, oda kurmak için kurucu kodu gerekir.

Çizimler, sesler ve müzik bu oyun için kodla üretildi; hazır dosya kullanılmadı.
