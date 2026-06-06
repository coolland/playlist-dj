# playlist-dj

Spotify playlist'ini **armonik (Camelot) + BPM** mantığıyla yeniden sıralayan ve
**Last.fm** üzerinden benzer şarkı önerileri toplayan bir Python aracı.

Spotify, `audio-features` ve `recommendations` uçlarını yeni uygulamalar için
27 Kasım 2024'te kapattığından; BPM/tonalite verisi **GetSongBPM**'den, benzer
şarkı önerileri **Last.fm**'den alınır.

## Kurulum

```bash
pip install -r requirements.txt
```

Üç ücretsiz API anahtarı gerekir:

- **Spotify Developer** — https://developer.spotify.com/dashboard
  (Redirect URI: `http://127.0.0.1:8888/callback`)
- **GetSongBPM** — https://getsongbpm.com/api
- **Last.fm** — https://www.last.fm/api/account/create

Anahtarları ortam değişkeni olarak verin (asla koda yazıp commit etmeyin).
Değişken adları için `.env.example` dosyasına bakın.

## Kullanım

```bash
# Salt analiz — hiçbir şeyi değiştirmez, önerilen sırayı basar:
python playlist_dj.py --playlist PLAYLIST_ID

# Benzer şarkı önerileriyle birlikte:
python playlist_dj.py --playlist PLAYLIST_ID --recommend

# Yeni sırayı playlist'e YAZ (önce yedek alır, onay ister):
python playlist_dj.py --playlist PLAYLIST_ID --apply
```

## Veri kaynakları ve atıf (Credits)

Bu araç aşağıdaki ücretsiz servislerin verisini kullanır:

- Tempo ve tonalite verisi: <a href="https://getsongbpm.com" rel="noopener" target="_blank">GetSongBPM</a>
- Benzer şarkı verisi: <a href="https://www.last.fm/api" rel="noopener" target="_blank">Last.fm API</a>
- Playlist ve parça verisi: <a href="https://developer.spotify.com/documentation/web-api" rel="noopener" target="_blank">Spotify Web API</a>

## Lisans

Kişisel kullanım. Üçüncü taraf API'lerinin kendi kullanım şartlarına tabidir.
