# NCTKGS — NovaCast Türk Kanalları Güncelleme Sistemi

Gerçek uydu alıcılarındaki **TKGS** mantığından ilham alınarak tüm uyumlu IPTV oynatıcılar için hazırlanan, tek parça ve otomatik güncellenebilen Türkçe kanal listesi altyapısı.

## İçerik
- `nctkgs_list.m3u8`: Ulusal, Haber, Spor, Çocuk, Belgesel & Kültür, Müzik, Uluslararası ve Yerel kategorilerinden oluşan, doğrulanmış ve aktif yayınları içeren tek dosya M3U8 oynatma listesi.
- **EPG Desteği:** Kanal kimlikleri (`tvg-id`), **Open-EPG** (`turkey.xml.gz`) ve `iptv-epg.org` (`epg-tr.xml.gz`) XMLTV yayın akışı rehberleriyle birebir eşleşecek şekilde düzenlenmiştir.
- **Otomatik Doğrulama:** Liste, Python tabanlı paralel kontrol betikleriyle taranarak ölü (404) ve erişilemeyen bağlantılardan arındırılır.

## Kurulum
1. Depodaki `nctkgs_list.m3u8` dosyasının GitHub **Raw** bağlantısını kopyalayın.
2. Kullandığınız IPTV oynatıcıda (VLC, Kodi, TiviMate, Televizo, OTT Navigator vb.) **Oynatma Listesi / Kaynak Ekle (M3U URL)** bölümüne yapıştırın.
3. EPG rehber bağlantısını otomatik tanımazsa liste başlığındaki `x-tvg-url` adresini oynatıcının EPG ayarlarına ekleyin ve otomatik güncelleme aralığını (**Her 6 Saatte Bir** veya **Açılışta Güncelle**) aktif edin.

## Not
- Yalnızca açık ve ücretsiz yayın akışları temel alınmıştır; şifreli veya abonelik gerektiren yayınlar listede yer almaz.
- Yayın linkleri kaynak sunucular tarafından değiştirildiğinde liste güncellenir.
- Geliştirici: `novalang-dev`
