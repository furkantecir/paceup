# Privacy Policy — PaceUp

**Effective Date:** December 30, 2026  
**Version:** 1.0.0  
**Developer:** Furkan Tecir (`furkantecir`)

---

## Summary

**PaceUp does not collect, transmit, sell, or share any personal data.**

Everything PaceUp does runs strictly locally inside your browser. The extension makes **no external network requests**, uses **no analytics or telemetry**, and includes **no third-party tracking scripts or SDKs**.

---

## 1. Data We Collect

**None.**

PaceUp explicitly declares `"data_collection_permissions": { "required": ["none"] }` in its Firefox Manifest V3 configuration. We do **not** collect:

- Personal or account information
- Website credentials, passwords, cookies, or authentication tokens
- Browsing history or visited URLs
- Video titles, watch history, or course progress
- Device identifiers, IP addresses, or usage analytics

---

## 2. Local Browser Storage

To remember your preferences across page reloads and browser restarts, PaceUp stores the following settings **strictly locally** on your device using your browser's native storage API (`browser.storage.local` / `chrome.storage.local`):

- Per-site preferred playback speed and auto-apply toggle (stored by hostname only, e.g., `example.com`)
- Interface language preference (`auto`, `TR`, or `EN`)
- Keyboard shortcut configuration and step size
- Temporary in-memory/session frame coordination state (`storage.session`), automatically cleared when the browser closes

This data never leaves your browser and can be cleared at any time by uninstalling PaceUp or clearing extension storage in your browser settings.

---

## 3. Permissions Justification

PaceUp requests only the minimum permissions required to function:

| Permission | Purpose |
| :--- | :--- |
| `storage` | Saves your local playback speed, per-site preferences, and language selection on your device. |
| `activeTab` | Reads active tab metadata and toggles native browser tab mute (`tabs.update({ muted })`) only when you interact with the extension. |
| Content scripts (`http://*/*`, `https://*/*`) | Detects HTML5 `<video>` elements inside webpages and embedded player iframes to apply your chosen `playbackRate`. |

---

## 4. Third-Party Services

PaceUp does not integrate with any third-party analytics, advertising, or cloud services.

---

## 5. Changes to This Policy

If future versions of PaceUp introduce any changes that affect privacy or permissions, this document will be updated alongside the release notes before publication.

---

## 6. Contact

For questions, support, or privacy inquiries, please open an issue on the official PaceUp repository:  
**https://github.com/furkantecir/paceup/issues**

---

## Gizlilik Politikası Özeti (Türkçe)

**PaceUp hiçbir kişisel verinizi toplamaz, sunuculara göndermez veya üçüncü taraflarla paylaşmaz.**

- Tüm işlemler yalnızca tarayıcınızın içinde yerel olarak çalışır; harici sunucu bağlantısı, analitik veya izleme kodu yoktur.
- Site bazlı hız tercihleri, otomatik uygulama ayarı, dil seçimi (`TR`/`EN`) ve kısayollar yalnızca tarayıcınızın yerel deposunda (`storage.local`) saklanır.
- Çerezler, şifreler, oturum anahtarları (token) veya tarama geçmişi kesinlikle okunmaz ve saklanmaz.
- Eklentiyi kaldırdığınızda tüm yerel ayarlar tarayıcı tarafından otomatik olarak silinir.
