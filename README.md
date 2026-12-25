# Kül Yutmaz

Arkadaşlarla tarayıcıdan oynanan blöf bilgi oyunu (en çok 8 kişi).

- Soru gelir, herkes inandırıcı bir sahte cevap yazar. Sahteler gerçek cevapla karışır, herkes doğruyu arar.
- Doğruyu bulmak 1 puan, sahtene kanan her kişi 2 puan.
- Joker: oyun başına 3 hak, her turda ilk basan alır. Oyun sahteyi oyuncunun yerine yazar, kanan kişi başına 1 puan.
- 3 ve daha fazla kişi oynarken, yazarı dışında herkes aynı sahteyi işaretlerse yazarına 2 puan daha. Joker sahtesi bunu getirmez.

Oda mesajları herkese açık MQTT sunucuları (EMQX, HiveMQ, Mosquitto) üzerinden, oda koduyla şifrelenerek taşınır; hesap gerekmez. Oyunu oda sahibinin tarayıcısı yönetir; doğru cevap, seçimler bitene kadar oyunculara gönderilmez. `sorular.json` şifrelidir, oda kurmak için kurucu kodu gerekir.
