# 📺 Multitask YouTube Agent

More than a helper — a full YouTube operator. It walks you from channel idea to a weekly publishing routine by asking questions, and produces the animation, motion, 3D and screen-walkthrough parts of your videos with its built-in skills.

**For everyone:** nothing in it belongs to one specific channel. Your answers decide the plan, the voice and the style. It replies in whatever language you write in.

[🇹🇷 Türkçe açıklama aşağıda](#-türkçe)

---

## How it works

Type `/youtube-agent` or say *"Help me start a YouTube channel."* Each step asks 1–3 multiple-choice questions, marks its recommendation and leaves the decision to you. It remembers where you left off in `channel-brief.md`.

| Phase | You get |
|---|---|
| 1. Discovery | Your goal, time, skills, gear, comfort on camera |
| 2. Niche & strategy | 4 niche options → niche statement, viewer profile, 3 content pillars, competitor notes |
| 3. Channel identity | Name + handle shortlist, avatar, banner and thumbnail system, About text, trailer script |
| 4. Studio setup | Step-by-step YouTube Studio checklist with your values filled in |
| 5. Content system | Sustainable cadence, series, scored idea bank, 30-day calendar |
| 6. Long-form | Video brief, hook, outline, full script with B-roll markers |
| 7. Shorts | 3–5 Shorts cut plans from each long video, or standalone scripts |
| 8. Packaging & SEO | 10 titles → top 3, thumbnail concepts, description with chapters, tags |
| 9. Publishing & growth | Upload checklist, scheduling, first-48-hours plan |
| 10. Analytics | Diagnosis from your Studio numbers + next 3 experiments |
| 11. Policies | Monetization thresholds, AI disclosure, inauthentic-content and copyright notes (dated) |

Start at any phase or ask for one job: *"write a script about…"*, *"make Shorts from this video"*, *"suggest titles"*, *"why isn't my channel growing?"*

## Built-in production skills

| Skill | What it does |
|---|---|
| `animation-styles` | 39 animation styles drawn in code with Remotion (explainers, intros, B-roll) |
| `rossark-motion-skill` | Brings drawn characters and charts to life (mascot, avatar) |
| `ui-redline-walkthrough` | Before/after walkthrough videos with red-ink notes |
| `threejs-scene`, `exploded-view`, `scroll-film`, `alpha-cutout`, `cursor-rig`, `motion-assets`, `frame-capture`, `site-check` | 3D scenes, exploded product views, transparent video, motion assets, frame-exact recording |
| `wake`, `layers` ⚠️ | Animate a still image, split an image into layers. **Non-commercial use only.** |

Sources and licenses: [THIRD_PARTY.md](THIRD_PARTY.md)

## Install

**As a Claude Code plugin:**

```
/plugin marketplace add mrthnn77-collab/Multitask-Youtube-Agent
/plugin install multitask-youtube-agent@multitask-youtube-agent
```

**Manual (Windows):**

```powershell
git clone https://github.com/mrthnn77-collab/Multitask-Youtube-Agent.git
Copy-Item -Recurse Multitask-Youtube-Agent\skills\* "$env:USERPROFILE\.claude\skills\"
```

**macOS / Linux:**

```bash
git clone https://github.com/mrthnn77-collab/Multitask-Youtube-Agent.git
cp -r Multitask-Youtube-Agent/skills/* ~/.claude/skills/
```

**Requirements** (production skills only; the agent itself needs nothing): Node.js for `animation-styles` (`npm install` in its folder), `pip install -r requirements-3d.txt` and `python -m playwright install chromium` for the 3D skills, ffmpeg for video output.

## Honest limits

- It can't log into YouTube or click in Studio; it tells you the exact steps.
- It can't see your analytics. You paste the numbers; it never makes them up.
- YouTube rules change. Policy notes are dated and re-checked with web search when available.
- No rule-breaking growth hacks (sub4sub, bought views, misleading thumbnails, re-uploads).

## License

YouTube Agent: MIT © 2026 mrthnn77-collab. Bundled skills keep their own licenses; see [THIRD_PARTY.md](THIRD_PARTY.md).

---

## 🇹🇷 Türkçe

Bu YouTube ajanı işinizi basitleştirmenin ötesinde, tek başına bir makine. Kanal fikrinden yayın rutinine kadar her adımı soru sorarak sizinle birlikte yürütür ve videoların animasyon, hareket, 3D ve ekran anlatımı kısımlarını da kendi içindeki skill'lerle üretir.

**Herkes için:** İçinde belirli bir kanala ait hiçbir şey yok. Planı, sesi ve tarzı sizin cevaplarınız belirler. Hangi dilde yazarsanız o dilde cevap verir.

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
