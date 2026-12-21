# Veri Envanteri ve Yapay Zekâ Kullanımı

## 1. Veri Envanteri

| Veri | Nerede Saklanıyor | Neden | Başkaları Görüyor mu |
| --- | --- | --- | --- |
| E-posta | Firebase (Authentication) | Hesap oluşturma ve giriş yapma | Hayır |
| Kullanıcı kimliği (uid) | Firebase (Authentication ve Firestore) | İncelemelerin sahibini belirleme ve silme yetkisini kontrol etme | Hayır |
| Kitap incelemeleri (kitap adı, puan, yorum, tarih) | Firebase (Firestore) | Kitap Kulübü akışında paylaşma | Evet (giriş yapmış kullanıcılar görür; sahip kimliği gösterilmez) |
| Yerel kitaplar | Telefon (Room) | Kullanıcının kendi kitaplığını saklama | Hayır |
| Seçili tür / tercihler | Telefon (DataStore) | Kullanıcı filtre ve görünüm tercihlerini hatırlama | Hayır |

## 2. Yapay Zekâ Kullanımı

- **Araç:** Gemini
- **Adım:** Hata ayıklama ve proje yapılandırması
- **Amaç:** Gradle/Firebase bağımlılık hatalarının sebebini bulmak, `Inceleme.kt`, `KitapBulEkrani.kt`, `ListeEkrani.kt` ve `KitapligimNavHost.kt` dosyalarındaki hataları gidermek ve ödev gereksinimlerini kontrol etmek.
