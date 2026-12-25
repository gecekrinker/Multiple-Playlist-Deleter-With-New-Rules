# Multiple Playlist Deleter (2026 Güncel Fork)

Spotify'da birden fazla çalma listesini tek seferde seçip silmeye yarayan **[Markkop/Multiple-Playlist-deleter](https://github.com/Markkop/Multiple-Playlist-deleter)** projesinin güncel ve çalışır hâlidir.

> **Not:** Bu araç yalnızca seçtiğin çalma listelerini siler; **Beğenilen Şarkılar**, takip edilen sanatçılar ve kayıtlı albümlere dokunmaz.

## Orijinal Projeye Göre Yapılan Düzeltmeler

Spotify'ın **Şubat 2026** Web API güncellemesi sonrasında orijinal depo çalışmaz hâle geldiği için `src/pages/index.tsx` dosyasında şu değişiklikler yapıldı:

* **Yeni silme ucu:** Kaldırılan `DELETE /playlists/{id}/followers` (`spotifyApi.unfollowPlaylist`) yerine güncel `DELETE /v1/me/library?uris=...` ucu kullanıldı.
* **Toplu (batch) silme:** `429 API rate limit exceeded` hatasını önlemek için silme istekleri tek tek değil, Spotify'ın desteklediği **40'arlı paketler** hâlinde gönderiliyor.
* **Rate limit koruması:** `429` yanıtı alınırsa `Retry-After` başlığına göre otomatik beklenip tekrar deneniyor; paketler arasına 1 saniye gecikme eklendi.
* **Redirect URI:** Spotify artık `localhost` kabul etmediği için kurulumda `http://127.0.0.1:3000/` kullanılıyor.

## Kurulum

### 1. Spotify Developer Uygulaması Oluştur
1. [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) adresine girip **Create app** butonuna tıkla.
2. **Redirect URIs** alanına tam olarak şunu ekle (sondaki `/` dahil):
   ```text
   [http://127.0.0.1:3000/](http://127.0.0.1:3000/)
   ```
3. Sözleşmeyi onaylayıp kaydet, ardından **Settings** bölümünden **Client ID** ve **Client Secret** bilgilerini kopyala.

### 2. Projeyi İndir ve Bağımlılıkları Kur
```bash
git clone [https://github.com/gecekrinker/Multiple-Playlist-deleter.git](https://github.com/gecekrinker/Multiple-Playlist-deleter.git)
cd Multiple-Playlist-deleter
npm install
```

### 3. `.env.local` Dosyasını Oluştur
Projenin ana klasöründe `.env.local` adında bir dosya oluştur ve kendi bilgilerini **alt alta**, tırnaksız ve `=` etrafında boşluk olmadan yapıştır:

```env
SPOTIFY_CLIENT_ID=kendi_client_id_bilgin
SPOTIFY_CLIENT_SECRET=kendi_client_secret_bilgin
SPOTIFY_REDIRECT_URI=[http://127.0.0.1:3000/](http://127.0.0.1:3000/)
```

*(Windows'ta Not Defteri kullanıyorsan dosya adının `.env.local.txt` olarak kaydedilmediğinden emin ol.)*

### 4. Uygulamayı Çalıştır
```bash
npm run dev
```

Tarayıcıda **`http://127.0.0.1:3000`** adresini aç:
1. **Authorize Multiple Playlist Deleter** butonuna tıklayıp Spotify girişini onayla.
2. **Load Playlists** ile çalma listelerini getir.
3. Silmek istediğin listeleri seç (masaüstünde fareyle tıklayıp sürükleyerek çoklu seçim yapabilirsin) ve **Delete Selected Playlists** butonuna bas.

## Güvenlik ve Kurtarma Notları
* İşin bittiğinde Spotify Developer Dashboard'dan oluşturduğun uygulamayı silebilir veya **Client Secret** anahtarını **Rotate** ederek yenileyebilirsin.
* Yanlışlıkla bir çalma listesini silersen, Spotify'ın hesap ayarlarındaki **Çalma listelerini kurtar** bölümünden sınırlı bir süre içinde geri getirebilirsin.

## Lisans ve Teşekkür
Bu proje [Markkop/Multiple-Playlist-deleter](https://github.com/Markkop/Multiple-Playlist-deleter) deposunun fork'udur.
