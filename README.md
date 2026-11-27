# 📺 Multitask YouTube Agent

Bu YouTube ajanı işinizi basitleştirmenin ötesinde, tek başına bir makine. Kanal fikrinden yayın rutinine kadar her adımı soru sorarak sizinle birlikte yürütür ve videoların animasyon, hareket, 3D ve ekran anlatımı kısımlarını da kendi içindeki skill'lerle üretir.

**Herkes için:** İçinde belirli bir kanala ait hiçbir şey yok. Planı, sesi ve tarzı sizin cevaplarınız belirler. Hangi dilde yazarsanız o dilde cevap verir.

[🇬🇧 English below](#-english)

---

## Nasıl çalışır?

`/youtube-agent` yazın ya da *"YouTube kanalı açmama yardım et"* deyin. Ajan her adımda 1–3 seçenekli soru sorar, önerisini işaretler, kararı size bırakır. Nerede kaldığınızı `channel-brief.md` dosyasında tutar.

| Aşama | Ne alırsınız |
|---|---|
| 1. Keşif | Hedefiniz, zamanınız, becerileriniz, ekipmanınız |
| 2. Niş ve strateji | 4 niş seçeneği → niş tanımı, izleyici profili, 3 içerik sütunu, rakip notları |
| 3. Kanal kimliği | İsim ve handle önerileri, profil fotoğrafı, banner ve kapak sistemi, Hakkında metni, fragman metni |
| 4. Studio kurulumu | Sizin bilgilerinizle doldurulmuş adım adım YouTube Studio listesi |
| 5. İçerik sistemi | Sürdürülebilir yayın sıklığı, seriler, puanlanmış fikir bankası, 30 günlük takvim |
| 6. Uzun video | Video brief'i, kanca, akış, B-roll işaretli tam metin |
| 7. Shorts | Her uzun videodan 3–5 Shorts planı ya da bağımsız Shorts metinleri |
| 8. Paketleme ve SEO | 10 başlık → en iyi 3, kapak fikirleri, bölümlü açıklama, etiketler |
| 9. Yayın ve büyüme | Yükleme listesi, zamanlama, ilk 48 saat planı |
| 10. Analiz | Studio verilerinizden teşhis ve sonraki 3 deneme |
| 11. Kurallar | Para kazanma eşikleri, yapay zekâ beyanı, seri üretim içerik ve telif notları (tarihli) |

İstediğiniz aşamadan başlayabilir ya da tek bir iş isteyebilirsiniz: *"şu konuda video metni yaz"*, *"bu videodan Shorts çıkar"*, *"başlık öner"*, *"kanalım neden büyümüyor?"*

## İçindeki üretim skill'leri

| Skill | Ne yapar |
|---|---|
| `animation-styles` | Remotion ile kodla çizilmiş 39 animasyon stili (anlatım videoları, intro, B-roll) |
| `rossark-motion-skill` | Çizilmiş karakterlere ve grafiklere hareket verir (maskot, avatar) |
| `ui-redline-walkthrough` | Önce/sonra ekranlarından kırmızı kalem notlu anlatım videosu |
| `threejs-scene`, `exploded-view`, `scroll-film`, `alpha-cutout`, `cursor-rig`, `motion-assets`, `frame-capture`, `site-check` | 3D sahne, patlatılmış ürün görünümü, şeffaf video, hareket varlıkları, kare kare kayıt |
| `wake`, `layers` ⚠️ | Görseli canlandırma ve katmanlara ayırma. **Yalnızca ticari olmayan kullanım için.** |

Kaynaklar ve lisanslar: [THIRD_PARTY.md](THIRD_PARTY.md)

## Kurulum

**Claude Code eklentisi olarak:**

```
/plugin marketplace add mrthnn77-collab/Multitask-Youtube-Agent
/plugin install multitask-youtube-agent@multitask-youtube-agent
```

**Elle kopyalama (Windows):**

```powershell
git clone https://github.com/mrthnn77-collab/Multitask-Youtube-Agent.git
Copy-Item -Recurse Multitask-Youtube-Agent\skills\* "$env:USERPROFILE\.claude\skills\"
```

**macOS / Linux:**

```bash
git clone https://github.com/mrthnn77-collab/Multitask-Youtube-Agent.git
cp -r Multitask-Youtube-Agent/skills/* ~/.claude/skills/
```

**Gereksinimler** (yalnızca üretim skill'leri için; ajanın kendisi hiçbir şey istemez):
- `animation-styles`: Node.js. Klasörde `npm install` çalıştırın.
- 3D skill'leri: `pip install -r requirements-3d.txt` ve `python -m playwright install chromium`
- Video çıktısı veren skill'ler: ffmpeg

## Dürüst sınırlar

- YouTube'a giriş yapamaz, Studio'da tıklayamaz; size adım adım ne yapacağınızı söyler.
- Analizlerinizi göremez. Verileri siz yapıştırırsınız; asla sayı uydurmaz.
- YouTube kuralları değişir. Kural notları tarihlidir ve web araması varsa ajan bunları yeniden kontrol eder.
- Kuralları çiğneyen büyüme hilelerine (sub4sub, satın alınmış izlenme, yanıltıcı kapak, başkasının videosunu yeniden yükleme) yardım etmez.

## Lisans

YouTube Agent: MIT © 2026 mrthnn77-collab. Paketteki diğer skill'ler kendi lisanslarıyla gelir; bkz. [THIRD_PARTY.md](THIRD_PARTY.md).

---

## 🇬🇧 English

**A question-driven AI agent that sets up and runs any YouTube channel from zero, bundled with 13 production skills for animation, motion, 3D and UI walkthrough videos.**

Run `/youtube-agent` or say *"Help me start a YouTube channel."* It asks one decision at a time with options, keeps a `channel-brief.md`, and produces usable outputs at every step: niche statement, name and branding briefs, YouTube Studio setup checklist, 30-day calendar, full scripts, Shorts cut plans, titles, thumbnails, descriptions and analytics reviews. It answers in your language and contains nothing specific to any one channel.

Install as a Claude Code plugin:

```
/plugin marketplace add mrthnn77-collab/Multitask-Youtube-Agent
/plugin install multitask-youtube-agent@multitask-youtube-agent
```

or copy `skills/*` into `~/.claude/skills/`.

The agent is MIT. Bundled production skills keep their original licenses. `wake` and `layers` are **CC BY-NC 4.0 (non-commercial)**. See [THIRD_PARTY.md](THIRD_PARTY.md).
