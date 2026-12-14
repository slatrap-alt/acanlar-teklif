# Samsun Bilgi İşlem Müdürlüğü — Tamir Bakım Atölyesi Servis Paneli

Yazıcı, tarayıcı, monitör ve bilgisayar tamirlerini **seri numarasıyla** takip eden web paneli.
Kurulum gerektirmez: GitHub Pages'te açılır, kayıtlar Firebase Firestore'da (`oykum-6de70` projesi) tutulur.
Aynı hesapla giriş yapan herkes aynı kayıtları anlık görür.

## Firestore'daki yeni tablolar (koleksiyonlar)

| Koleksiyon | İçerik |
|---|---|
| `atolye_birimler` | Cihaz sahibi müdürlük / birim / kişiler |
| `atolye_cihazlar` | Cihazlar — belge kimliği seri numarasıdır, aynı seri iki kez kaydedilemez |
| `atolye_servisler` | Servis kayıtları + durum/not geçmişi (`log`) |
| `atolye_ayarlar` | `genel` (atölye bilgileri) ve `sayac` (servis numarası) |

## İlk kurulum (bir kez)

1. **Adres:** Panel bu deponun GitHub Pages sitesinde `atolye/` klasöründen açılır.
   Panel `https://slatrap-alt.github.io/acanlar-teklif/atolye/` adresinde açılır.
2. **Firestore kuralı (bir kez, yönetici yapar):** Panele kendi hesabınızla ilk girişte, ekranda sizin kullanıcı kimliğinizle
   hazırlanmış kural bloğu çıkar. "Kuralı kopyala" deyip [Firebase konsolu → Firestore → Kurallar](https://console.firebase.google.com/project/oykum-6de70/firestore/rules)
   sayfasında, diğer kuralları silmeden `match /databases/{database}/documents {` satırının altına yapıştırın ve **Yayınla**'ya basın.
   Daha önce eklenmiş `atolye_…` satırları varsa önce silin.
3. **Kullanıcı eklemek:** Panelde *Ayarlar → Kullanıcılar → Kullanıcı ekle*. Arkadaşınız kendi e-posta/şifresiyle girer.
   Bu hesaplar yalnızca atölye panelini görür; yetkisi *Yetkiyi kaldır* ile anında alınır.

> Güvenlik: Kurala göre atölye verilerine sadece yönetici (siz) ve *atolye_yetkililer* listesindeki hesaplar erişir.
> Diğer programlarınızın kuralları `request.auth != null` şeklindeyse, yeni açılan hesaplar o verilere de erişebilir;
> o kuralları kendi kullanıcı kimliğinizle sınırlandırın.

## Özellikler

- **Raporlar ekranı:** tarih aralığı (bu ay, geçen ay, son 3 ay, bu yıl…), durum, cihaz türü, birim ve teslim durumuna göre filtre; özet + liste; **Yazdır / PDF** ve Excel çıktısı
- **Teslim durumu:** Tamir edildi-çalışıyor, kısmen onarıldı, arıza bulunamadı, onarılamadı, yetkili servise gönderildi, hurdaya ayrılması uygun + "test edildi" işareti
- **Gelişteki fiziksel durum** (çizik, kırık vb.)
- **Dış servis takibi:** firma, gönderim/dönüş tarihi, takip no; "Dış Serviste" durumu
- **Garanti bitiş tarihi:** garantili cihaz gelince uyarı
- **Teknik rapor / hurda tespit tutanağı:** tek tuşla, imza alanlarıyla (imza isimleri Ayarlar'dan)
- Logo; panelde, servis formunda ve raporlarda
- Ayrı kullanıcı hesapları (Ayarlar → Kullanıcılar)

- Seri numarası okutunca cihaz tanınır; daha önce kaç kez geldiği ve sahibi otomatik gelir
- Durum akışı: Teslim Alındı → İnceleniyor → Parça Bekleniyor → Tamir Ediliyor → Hazır → Teslim Edildi (+ İptal)
- Her durum değişikliği ve not, tarih ve kullanıcıyla işlem geçmişine yazılır
- Cihaz sayfasında tüm tamir geçmişi zaman çizelgesi olarak
- A4 servis formu yazdırma (teslim eden / teslim alan imzalı)
- Excel (CSV) ve tam JSON yedek indirme
- İnternet kısa süre giderse çalışmaya devam eder, bağlantı gelince eşitler
