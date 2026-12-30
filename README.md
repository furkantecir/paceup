<p align="center">
  <img src="./assets/icon-128.png" alt="PaceUp Logo" width="84" height="84" />
</p>

<h1 align="center">PaceUp</h1>

<p align="center">
  <strong>HTML5 video oynatıcıları için hassas oynatma hızı kontrolü (0.25x – 50x)</strong><br/>
  <em>Precision HTML5 video playback speed control (0.25x – 50x) for Firefox &amp; Chromium</em>
</p>

<p align="center">
  <a href="https://addons.mozilla.org/firefox/addon/paceup/">
    <img src="https://img.shields.io/badge/FIREFOX-ADD--ONS-FF7139?style=for-the-badge&logo=firefox-browser&logoColor=white" alt="Firefox Add-ons" />
  </a>
  <a href="./PRIVACY_POLICY.md">
    <img src="https://img.shields.io/badge/PRIVACY-ZERO%20DATA-151821?style=for-the-badge" alt="Zero Data Collection" />
  </a>
  <a href="./CHANGELOG.md">
    <img src="https://img.shields.io/badge/VERSION-1.0.0-242832?style=for-the-badge" alt="Version 1.0.0" />
  </a>
</p>

<p align="center">
  <img src="./assets/uygulama.png" alt="PaceUp Arayüz Görünümü" width="332" />
</p>

---

## PaceUp Nedir?

**PaceUp**, çevrimiçi eğitim platformları ve standart HTML5 video oynatıcıları için geliştirilmiş hafif, hızlı ve koyu tema odaklı (dark-first) bir tarayıcı eklentisidir.

Zaman çizelgesi atlama (time skip) veya kare manipülasyonu yapmadan yalnızca tarayıcının yerleşik `HTMLMediaElement.playbackRate` motorunu kullanır; uygulanan hızı doğrudan video elementinden okuyarak kullanıcıya her zaman gerçek hızı gösterir.

---

## Öne Çıkan Özellikler

- **Hassas Hız Kontrolü (`0.25x` – `50x`):** Hızlı seçim butonları (`0.5x`–`16x`), `±0.25x` ince ayar, tek tık `1x` sıfırlama ve özel ondalıklı hız girişi.
- **Gerçek Hız Doğrulaması:** Tarayıcı bir hızı sınırlandırır veya reddederse sahte başarı göstermez; gerçek `playbackRate` değerini ve tarayıcı uyarısını açıkça bildirir.
- **Site Bazlı Hız Hafızası:** Bir eğitim sitesinde `8x` çalışırken YouTube veya diğer siteler `1x` olarak kalır; her alan adı kendi ayarını bağımsız saklar.
- **Sekme Sesini Kapatma:** Ek izin istemeden sekme sesini tarayıcı düzeyinde kapatır; sıradaki videoya geçilse veya sayfa yenilense bile ses açılmaz.
- **Dinamik, SPA ve Çoklu Iframe Desteği:** Sayfa yenilenmeden değişen videoları, açık Shadow DOM oynatıcılarını ve gömülü iframe'leri otomatik algılar.
- **Canlı Araç Çubuğu Rozeti (Badge):** Aktif videonun gerçek hızını eklenti ikonu üzerinde anlık gösterir.
- **Türkçe & İngilizce Arayüz (`TR` / `EN`):** Tarayıcı dilini otomatik tanır, üst bardan tek tıkla dil değiştirilebilir.
- **Klavye Kısayolları:** Yazı alanlarında (`input`, `textarea`) otomatik devre dışı kalan güvenli kısayollar.
- **Sıfır Veri Toplama:** %100 yerel çalışır; harici sunucu, analitik veya takip kodu içermez.

---

## Kurulum / Installation

### Mozilla Firefox (Önerilen)
Yukarıdaki **Firefox Add-ons** butonuna tıklayarak doğrudan Mozilla Add-ons üzerinden yükleyebilirsiniz. *(Firefox 140+)*

### Chrome & Microsoft Edge
Chromium Manifest V3 paketi (`paceup-chromium-1.0.0.zip`) [Releases](https://github.com/furkantecir/paceup/releases) sayfasından indirilebilir.

---

## Klavye Kısayolları / Keyboard Shortcuts

| İşlem / Action | Varsayılan Kısayol |
| :--- | :--- |
| Hızı artır (`+0.25x`) | `Alt + Shift + Up` |
| Hızı azalt (`−0.25x`) | `Alt + Shift + Down` |
| `1x` hızına sıfırla | `Alt + Shift + R` |

Kısayollar Firefox'ta `about:addons` → Dişli ikonu → **Eklenti Kısayollarını Yönet** bölümünden özelleştirilebilir.

---

## Tarayıcı Hız Sınırları / Browser Limits

| Tarayıcı Motoru | Desteklenen Üst Hız | Ses Davranışı |
| :--- | :--- | :--- |
| **Firefox (Gecko)** | Standart HTML5 videoda **`50x`** | Firefox `0.25x`–`4x` dışında sesi otomatik susturur; video sessiz oynatılmaya devam eder. |
| **Chrome / Edge (Blink)** | **`16x`** (`>16x` için `NotSupportedError`) | PaceUp tarayıcı sınırını yakalar ve mevcut gerçek hızı koruyarak kullanıcıyı bilgilendirir. |
| **Canlı `MediaStream`** | Tarayıcı tarafından `1x` sabitlenir | Gerçek `1x` değeri olduğu gibi yansıtılır. |

---

## Gizlilik ve İzinler / Privacy & Permissions

PaceUp **hiçbir kişisel veri toplamaz** ve harici ağ isteği yapmaz.

- **Gizlilik Politikası:** [PRIVACY_POLICY.md](./PRIVACY_POLICY.md)
- **İzinler:** Yalnızca `storage` (yerel tercihler) ve `activeTab` (aktif sekme durumu ve sekme susturma).

---

## Sürüm Geçmişi ve Geri Bildirim

- **Değişiklik Günlüğü:** [CHANGELOG.md](./CHANGELOG.md)
- **Hata Bildirimi / Öneri:** [GitHub Issues](https://github.com/furkantecir/paceup/issues)
