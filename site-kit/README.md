# Kayıp Eşya Bürosu: Kıyıbükü / Lost & Found Desk — Site Kit

> **Türkçe:** Bu klasör, Kayıp Eşya Bürosu: Kıyıbükü (sürüm 3.0.0) için eksiksiz ve doğru bir internet sayfası kuracak yapay zekâ veya tasarımcı içindir. Önce bu dosyayı okuyun, ardından `content/copy-tr.json` ve `content/copy-en.json` metinlerini ve `assets/` içindeki gerçek oyun görsellerini kullanın. Türkçe sayfada **Kayıp Eşya Bürosu: Kıyıbükü**, İngilizce sayfada **Lost & Found Desk** adını kullanın.
>
> **English:** This folder is for an AI or designer building a complete, accurate website for Lost & Found Desk (version 3.0.0). Read this file first, then use the ready-to-render copy in `content/copy-tr.json` and `content/copy-en.json` together with the real game artwork in `assets/`. Use **Kayıp Eşya Bürosu: Kıyıbükü** on the Turkish site and **Lost & Found Desk** everywhere in English.

This kit was updated on 1 January 2027 from game version 3.0.0 (commit `92e99303`), the version submitted to both stores. It supersedes the kit from 30 December 2026 (commit `eda72a31`). All paths below are relative to `site-kit/`. Later story details are marked as spoilers.

## Contents

1. [Brief for the website builder](#1-brief-for-the-website-builder)
2. [Visual identity and design system](#2-visual-identity-and-design-system)
3. [Gameplay loop and controls](#3-gameplay-loop-and-controls)
4. [All 12 chapters and 36 shifts](#4-all-12-chapters-and-36-shifts)
5. [Characters](#5-characters)
6. [Daily Shift and Endless Shift](#6-daily-shift-and-endless-shift)
7. [Collections, decorations, and sound](#7-collections-decorations-and-sound)
8. [Store, privacy, and platform facts](#8-store-privacy-and-platform-facts)
9. [Asset manifest](#9-asset-manifest)

---

## 1. Brief for the website builder

### What the game is

Kıyıbükü is a cozy Turkish coastal town. The player is the new clerk who takes over the lost-and-found desk that Mr. Rasim ran for forty years. Visitors describe missing belongings, and the player reads the clues, inspects items and their tags, asks questions, and decides whether to return an item. It is a casual matching and deduction puzzle for iOS and Android, fully available in Turkish and English. The tone is warm, gently funny, and neighborly; the puzzle pressure comes from similar-looking objects, dishonest claims, and occasional timed rushes. The story has **12 handcrafted chapters and 36 shifts**, alongside replayable **Daily Shift** (00:00 UTC reset, medals and streaks) and **Endless Shift**. Players collect **41 Soft Clay items**, earn **24 badges**, and buy **office decorations** with coins earned in play.

### How to use this folder

- `README.md`: the complete game reference, design system, and asset manifest.
- `content/copy-tr.json`, `content/copy-en.json`: identically structured, ready-to-render copy. Both contain `hero`, `branding`, `valueProps`, `howItWorks`, `chapters` (with nested `shifts`), `modes`, `characters`, `collection` (badges, album with themed sets, decorations, sound), `newFeatures`, `screenshots`, `privacy`, `faq`, `download`, `footer`, and `store`. These marketing texts are written for the website; chapter titles, shift texts, names, and game rules come from the game itself.
- `assets/`: real game visuals. Character, item, and badge files have transparent backgrounds.

### Recommended site architecture

A single responsive landing page works best. Add a visible **TR / EN** toggle in the header, mirroring the game's own language switch. Switching must change text, localized screenshots, the feature graphic, alt text, the document `<html lang>`, and page metadata. Remember the visitor's choice locally; separate `/tr/` and `/en/` routes with `hreflang` links are also fine. Use Turkish-aware casing (`i → İ`, `ı → I`) and fonts with full Turkish glyph support.

Suggested order:

1. **Header:** app icon, localized title, section links, TR/EN toggle.
2. **Hero:** localized title, "İpucunu dinle, sahibini bul" / "Listen for the clue, find the owner", the office scene with a character and a few items, and the localized title or gameplay screenshot.
3. **Value props:** four feature cards and a strip of content counts.
4. **How it works (`#how-to-play`):** the counter loop as five basic steps, followed by advanced mechanics.
5. **Chapters (`#chapters`):** 12 selectable chapter tabs or a timeline; show the three shifts of the selected chapter and change the background to match.
6. **Characters (`#characters`):** accessible carousel with portraits and short descriptions.
7. **Modes (`#modes`):** Story, Daily Shift, Endless Shift, with all six Endless cards showing pros and cons, the six synergies, and the live personal-best tracker.
8. **Collection (`#collection`):** item gallery, five themed sets, decorations, and 24 badges. Use `newFeatures` for a separate section here or after Modes, including thank-you letters and shift-summary notes.
9. **Free and private:** the guarantee, linked to the privacy policy.
10. **FAQ (`#faq`) and download CTA.**
11. **Footer:** support, privacy, and contact links.

### Publishing constraints

- The game is **not publicly released** as of 1 January 2027. Use "coming soon" wording until the stores actually list it. Do not invent release dates.
- Do not invent reviews, ratings, download numbers, awards, prices, or features.
- Keep the ending out of the hero and default chapter view. Hide `spoiler: true` content behind an optional disclosure or omit it.
- Both the new website and this kit are static content. If you build the website inside this GitHub Pages repository, preserve the existing `privacy/`, `support/`, `oyna/`, and `oyna/onizleme/` folders. The existing `oyna/` page serves an older web version (2.0); do not present it as the 3.0.0 game, and do not promote `oyna/onizleme/`.
- Match the game's privacy promise: no analytics, tracking pixels, advertising, or unnecessary cookies. Self-host fonts where practical.

---

## 2. Visual identity and design system

**Soft Clay** (the game's "direction C"): a handmade miniature world of rounded, matte clay and vinyl shapes. The office has warm plaster walls, honey-colored wooden shelves, a counter with a red heart, a brass desk bell, paper tags, a notice board, and windows looking onto the town. Outside are the ferry pier, the market, the school, the park, and the fairground.

**App icon.** Use the current icon, `assets/branding/icon-512.png`: a 3D Soft Clay brass reception bell and magnifying glass (**Zil ve büyüteç**), with a cream luggage tag and a key on red twine. Use it for the header, favicon, and download section in place of any older icon.

### Colors

The primary website palette below is the newer menu palette from the game's `src/css/screens.css` (`.ks-root`). The second palette is the original counter palette from `src/css/base.css` (`:root`). Pick one as the main system and use the other sparingly; either is authentic.

| Role | CSS token | Hex |
|---|---|---|
| Background | `--ks-cream` | `#FFF6EA` |
| Surface / parchment | `--ks-parch` | `#F6E9D4` |
| Deeper surface | `--ks-deep` | `#EAD6B7` |
| Light card | `--ks-white` | `#FFFDF9` |
| Main text / ink | `--ks-ink` | `#3B2618` |
| Secondary text | `--ks-soft` | `#6B4F3A` |
| Muted text | `--ks-muted` | `#8E7159` |
| Border / edge | `--ks-edge` | `#D9BE98` |
| Primary teal | `--ks-teal` | `#2F7A73` |
| Teal light | `--ks-teal-l` | `#499E96` |
| Teal dark | `--ks-teal-d` | `#1E544F` |
| Brass / primary accent | `--ks-brass` | `#D49E3A` |
| Brass light | `--ks-brass-l` | `#F0C86E` |
| Brass dark | `--ks-brass-d` | `#8E6216` |
| Coral / warning | `--ks-coral` | `#C85A3F` |
| Coral light | `--ks-coral-l` | `#E27A5E` |
| Coral dark | `--ks-coral-d` | `#943A24` |
| Sage / success | `--ks-sage` | `#5E9876` |
| Sage dark | `--ks-sage-d` | `#3F7054` |
| Wood | `--ks-wood` | `#7B5434` |

Original counter palette:

| Role | CSS token | Value |
|---|---|---|
| Background | `--cream` | `#F5EBD8` |
| Paper | `--paper` | `#E8D9BE` |
| Ink | `--ink` | `#3D2B1F` |
| Soft ink | `--ink-soft` | `#5C4033` |
| Teal | `--teal` | `#3D6B6B` |
| Mustard (primary button) | `--mustard` | `#C4A35A` |
| Brick | `--brick` | `#A85A44` |
| Sage | `--sage` | `#7A8F6E` |
| Blush | `--blush` | `#C99A8A` |
| Off-white | `--white` | `#FFF8EE` |
| Wall | `--wall` | `#EDE2C8` |
| Day sky | `--sky-day` | `#A8C8D8` |
| Rain sky | `--sky-rain` | `#7A8A9A` |
| Sun | `--sky-sun` | `#F0D090` |
| Kraft paper | `--kraft`, `--kraft-deep` | `#F3E6CE`, `#E6D2B2` |
| Parchment | `--keb-parchment`, `--keb-parchment-deep` | `#FBF4E6`, `#EFE3CA` |
| Clay edges | `--clay-edge`, `--clay-edge-strong` | `#C4A78B`, `#9D7A5C` |
| Night cubby | `--keb-night-cubby` | `#3A2E24` |
| Overlay | `--keb-scrim` | `rgba(45,31,22,.52)` |

Use dark brown text on cream, parchment, and brass. Check contrast whenever using muted brown for small text; reserve `#8E7159` for large or nonessential text.

### Typography

- **Headings:** `"Fraunces", "Bitter", Georgia, "Times New Roman", serif` — a warm, slightly old-fashioned shop-sign and ledger voice.
- **Buttons, navigation, labels:** `"Fredoka", "Nunito", ui-rounded, "SF Pro Rounded", -apple-system, sans-serif`.
- **Body:** `"Nunito", "Plus Jakarta Sans", ui-rounded, "SF Pro Rounded", -apple-system, sans-serif`.
- No font files are included in this kit. If you bundle these fonts, use appropriately licensed copies.

### Lighting, texture, and components

- Day scenes use soft morning light from the left window, with warm highlights and brown contact shadows. The rainy scene is cooler and grayer. The night scene is dim blue-brown with an orange pool of desk-lamp light (`#FFB060` rim light in the game).
- The game overlays an extremely subtle paper grain. A similarly faint texture is enough for the website.
- Card depth from the game: `box-shadow: inset 0 1.5px 0 rgba(255,255,255,.85), 0 3px 0 #D6B88E, 0 6px 12px rgba(92,62,38,.12);`.
- Counter buttons: mustard `#C4A35A` background, `#3D2B1F` text, 2.5px solid `#3D2B1F` border, 14px radius, shadow `3px 3px 0 rgba(61,43,31,.2)`; on press they move 2px down and right. Secondary buttons are teal with off-white text.
- Focus ring: 3px solid `#D49E3A`, offset 2px.
- Motion: clay pop `cubic-bezier(.22, 1.28, .36, 1)`, paper settle `cubic-bezier(.2, .82, .24, 1)`, gentle out `cubic-bezier(.16, 1, .3, 1)`. Respect `prefers-reduced-motion`.
- Layered hero: stack `office-day-back.webp`, a character portrait, and `office-day-front.webp` (transparent above the counter) so the visitor stands behind the counter. Keep all three layers the same size and aligned.
- Useful motifs: luggage tags, ledger pages, rubber stamps, speech bubbles, and festival bunting.

### No generic AI look

The website should feel like a small, specific coastal-town office that someone has tended for years.

- Use only the supplied game artwork. Do not replace characters or items with newly generated images, stock photos, or generic 3D blobs.
- Write concrete sentences about the duck-handled umbrella, the ferry at 07:30, Ahmet's simits, and Nermin's embroidered handkerchief. Avoid empty marketing phrases such as "immersive journey", "unlock a world of possibilities", or "next-level experience".
- Avoid purple-blue gradients, neon glows, glassmorphism, floating sparkles everywhere, and rows of identical icon cards.
- Let the layout vary: a ledger-like chapter list, a shelf for the item gallery, a pinned notice-board for badges.
- Use decorative emoji sparingly or not at all. Do not stretch, recolor, or heavily crop the artwork.

---

## 3. Gameplay loop and controls

**Screen layout.** The game is portrait-oriented. The top bar shows the chapter and shift, patience (**Sabır / Patience**), and coins (**Jeton / Coins**). The visitor stands behind the office counter, with a speech bubble below. Under that are the action buttons and the shelf cubbies. Temporary notes and closing messages float over the scene just below the shift label and fade out without moving anything else.

**Exact buttons.** Use these names in website copy:

| Turkish | English | Purpose |
|---|---|---|
| **Soru sor** | **Ask** | Get another clue |
| **Teslim Et** | **Give** | Hand over the selected item |
| **Burada yok** | **Not Here** | Decline: the item is missing or the visitor is an impostor |
| **Rafa Koy** | **Back to Shelf** | Put the selected item back |
| **Defter** | **Ledger** | Compare a receipt or ID with the office record (from Chapter 3) |
| **Lamba** | **Lamp** | Light the shelf at night |
| **Onar** | **Fix** | Repair a damaged item |
| **Telefon** | **Phone** | Phone controls |

Do not label the decline action with outdated names such as "Reddet" or "Reject". Controls are tap and drag.

### A visit to the counter

**1. A visitor arrives / Ziyaretçi gelir.** Someone from Kıyıbükü steps up to the counter and describes what they lost. Read the description in the speech bubble.

> TR: Kıyıbükü'nden biri tezgâhın karşısına gelir ve kaybettiği eşyayı anlatır. Konuşma balonundaki tarifi oku.

**2. Inspect the shelf and tags / Rafı ve etiketleri incele.** Tap an item and compare its color, pattern, small details, and found-location tag with the description.

> TR: Bir eşyaya dokun; rengini, desenini, küçük ayrıntılarını ve eşyanın nerede bulunduğunu gösteren etiketini tarifle karşılaştır.

**3. Ask (Free) / Soru sor (Ücretsiz).** If the description is unclear, tap «Ask». The first question to each visitor is free; the second costs 1 patience and halves the tip. You cannot ask a second question when only 1 patience remains.

> TR: Tarif belirsizse «Soru sor» düğmesine dokun. Her ziyaretçiye ilk soru ücretsizdir; ikinci soru 1 sabır götürür ve bahşişi yarıya indirir. Son sabırdayken ikinci soru sorulamaz.

**4. Give / Not Here / Teslim Et / Burada yok.** Select the right item and tap «Give», or drag it straight to the visitor for a Quick Hand bonus. If the item is not on the shelf or the visitor contradicts themselves, use «Not Here».

> TR: Doğru eşyayı seçip «Teslim Et» de ya da eşyayı doğrudan ziyaretçiye sürükle; hızlı sürükleme Hızlı El bonusu verir. Eşya rafta yoksa veya ziyaretçinin anlattıkları çelişiyorsa «Burada yok» düğmesini kullan.

**5. Storage — Chapter 2 / Depo — Bölüm 2.** Tap an item in the delivery crate, then place it in the cubby for where it was found. Each cubby holds 3 items; you can take back or swap items. Correctly sorted cubbies light up later to make searching easier.

> TR: Gelen kutudaki eşyaya dokun, sonra bulunduğu yere ait göze yerleştir. Her göz 3 eşya alır; dolu bir gözdeki eşyayı geri alabilir veya başka eşyayla değiştirebilirsin. Doğru yerleştirilen göz daha sonra ararken parlar.

**6. Ledger — Chapter 3 / Defter — Bölüm 3.** Open the «Ledger» and compare the record number, name, item, place, and time on the receipt or ID with the office record. The Ledger is not used in Chapters 1–2.

> TR: «Defter» düğmesini açıp fiş veya kimlikteki kayıt numarasını, adı, eşyayı, yeri ve zamanı bürodaki kayıtla karşılaştır. Defter Bölüm 1 ve 2'de kullanılmaz.

**7. Dual Claim — Chapter 3 / İkili İddia — Bölüm 3.** Two neighbors claim the same item. Compare both descriptions with a small detail on the item and choose the true owner. A correct decision pays 12 coins; a wrong one costs 2 patience.

> TR: İki komşu aynı eşyayı ister. İki tarifi eşyadaki küçük ayrıntıyla karşılaştır ve gerçek sahibini seç. Doğru karar 12 jeton verir; yanlış karar 2 sabır götürür.

**8. Ferry Rush — Chapter 2 / Vapur Yoğunluğu — Bölüm 2.** Cem announces that the ferry has docked: coins are doubled for 20 seconds (combined multiplier capped at 3.5). Three correct deliveries during the rush earn 15 bonus coins. Serving an Impatient VIP within 10 seconds pays 15 bonus coins.

> TR: Cem vapurun yanaştığını duyurur: 20 saniye boyunca jetonlar iki katıdır (birleşik çarpan en çok 3,5). Vapur sırasında 3 doğru teslim 15 bonus jeton kazandırır. Aceleci VIP yolculara 10 saniye içinde teslim etmek 15 bonus jeton verir.

**9. Fever streaks and tips / Ateş serisi ve bahşişler.** Three correct decisions in a row start Fever I (×1.5), five start Fever II (×2), and seven start Fever III / Legend! (×2.5). Fast deliveries earn tips: 8 coins within the first 35% of the tip window, 6 within the first 50%, and 3 before it ends. A wrong decision resets the streak.

> TR: Art arda 3 doğru kararda Ateş I (×1,5), 5'te Ateş II (×2), 7'de Ateş III / Efsane! (×2,5) başlar. Hızlı teslimler bahşiş kazandırır: bahşiş süresinin ilk %35'inde 8, %50'sine kadar 6, süre bitmeden 3 jeton. Yanlış karar ateş serisini sıfırlar.

**10. Patience and the end of a shift / Sabır ve vardiya sonu.** Giving the wrong item, or choosing «Not Here» for an honest visitor whose item is on the shelf, costs 1 patience. When patience runs out, the shift is lost and you keep half the coins earned in it. A completed shift earns 3 stars with every visitor served correctly and no mistakes, 2 stars with up to 2 mistakes, and 1 star otherwise. A flawless shift pays 25 bonus coins.

> TR: Yanlış teslim veya eşyası rafta duran dürüst bir ziyaretçiye «Burada yok» demek 1 sabır götürür. Sabır biterse vardiya kaybedilir ve o vardiyada kazanılan jetonların yarısı kalır. Tamamlanan vardiya, doğru hizmet sayısı tamsa ve hata yoksa 3 yıldız, en çok 2 hatayla 2 yıldız, daha fazla hatayla 1 yıldız alır. Hatasız vardiya 25 bonus jeton verir.

**11. Decorate the office / Büroyu süsle.** Use coins earned in play to decorate: preview any of the 20 basic office decorations in the office, then buy it if you like it. Returned item types are added to the 41-card album.

> TR: Oyunda kazandığın jetonlarla 20 temel ofis dekorundan birini önce büroda önizle, beğenirsen satın al. İade edilen eşya türleri 41 kartlık albüme eklenir.

Additional notes:

- An honest visitor whose item is not on the shelf is still honest. Declining that claim correctly earns progress toward the **Honest Answer / Dürüst Cevap** badge.
- Tricksters can appear after the very first visitor. Catching one with **Burada yok / Not Here** shows **YAKALANDI! +10 / CAUGHT! +10**.
- Dragging the correct item straight to the visitor gives **Hızlı El +2 / Quick Hand +2**; from Fever II the drag bonus is +4.
- In Chapter 1, the closing bell can ring for the last visitors, giving ×1.5 coins.
- Useful clues are color (12 colors), pattern (plain, striped, polka-dot, plaid), a distinctive detail, and the found-location and time on the tag.

### Screen adaptation and end-of-shift notes

- The lower shelves use a dynamic layout. Square shelf cubbies are sized and centered within the available shelf area, respecting the device safe areas. The layout recalculates when the screen changes and when the game resumes.
- Version 3.0.0 was checked on 4 iPhone sizes (402×874, 390×844, 430×932, 375×667) and 5 Android sizes (360×640, 360×800, 412×915, 360×840, 600×960). When temporary notes appeared and disappeared, the scene and shelves shifted by **0 px**. Android targets SDK 36 and includes a compact layout for small screens with three-button navigation.
- **Honest shift-summary notes.** At the end of a shift, a short encouraging note is calculated from the actual results. It distinguishes incorrect deliveries from unserved visitors, explains what a two-star shift needs for three stars, and compares Endless Shift deliveries with the previous personal best. Turkish and English website copy for all six additions is in `newFeatures` in each content JSON.

---

## 4. All 12 chapters and 36 shifts

**12 chapters × 3 shifts = 36 story shifts.** Chapter 1 is open from the start. Completing all three shifts of a chapter unlocks the next one; chapters are **not** locked by reputation. Within a chapter, shifts unlock in order and completed shifts can be replayed.

Shift 1 is **Isınma / Warm-up**, shift 2 **Yoğunlaşma / Rush**, and shift 3 **Bölüm Finali / Chapter Finale**. A warm-up shift has one fewer visitor than usual (minimum 5), one extra patience, fewer items on the shelf, and 20 extra seconds in timed shifts. Shifts unlock in order, and completed shifts can be replayed.

The story runs from autumn through winter and spring to the summer fair. Seasons below are the current localized values. The older base chapter data contains different season labels; use the values here.

| # | Türkçe bölüm | English chapter | Place TR / EN | Season TR / EN |
|---|---|---|---|---|
| 1 | İlk Tezgâh | First Shift | Kasaba bürosu / Town Office | Sonbahar / Autumn |
| 2 | Vapur İskelesi | Ferry Pier | İskele / The Pier | Sonbahar / Autumn |
| 3 | Pazar Günü | Market Day | Pazar yeri / Market Square | Sonbahar / Autumn |
| 4 | Okul Bahçesi | Schoolyard | Okul / Hill School | Sonbahar sonu / Late Autumn |
| 5 | Gece Mesaisi | Night Shift | Büro / The Office | Kış / Winter |
| 6 | Unutkanlar | Fuzzy Memories | Kasaba / Around Town | Kış / Winter |
| 7 | Telefon Nöbeti | Phone Desk | Büro / The Office | Kış / Winter |
| 8 | Onarım Köşesi | Fix-It Corner | Atölye / The Workshop | İlkbahar başı / Early Spring |
| 9 | Kayıp Dostlar | Stray Friends | Park / Town Park | İlkbahar / Spring |
| 10 | Turist Sezonu | Tourist Season | Sahil / The Coast | Yaz / Summer |
| 11 | Yoğun Saat | Rush Hour | Merkez / Town Center | Yaz / Summer |
| 12 | Festival Finali | Fairground Finale | Panayır / The Fairground | Yaz / Summer |

### Chapter 1 — İlk Tezgâh / First Shift

**Intro:** First Morning. Mr. Rasim's desk is yours now. Read the tags, hand over the right piece—a whole town learns to trust a new clerk on day one.

**Giriş:** İlk Sabah. Rasim Bey'in tezgâhı artık senin. Etiketleri dikkatle oku, doğru eşyayı uzat; kasabanın yeni memuruna güveni ilk günden kurulur.

**Mechanic:** Basic matching and tag inspection. Compare the visitor's description with each shelf item's color, pattern, details, and tag. Tricksters may appear after the first visitor.

**Mekanik:** Temel eşleştirme ve etiket inceleme. Ziyaretçinin tarifini raftaki eşyanın rengi, deseni, ayrıntısı ve etiketiyle karşılaştır. İlk ziyaretçiden sonra düzenbazlar gelebilir.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#1) | Kepenkler Açılıyor | Opening the Shutters | Old Rasim's ledger sits open on the counter—take your time reading the tags and returning each keepsake. |
| 2 (#2) | Sabah Koşuşturması | Morning Rush | Ahmet dropped his wallet in the bakery rush, and every small tag detail now counts twice as fast. |
| 3 (#3) | Salı Yağmurunun Emaneti | Tuesday's Rainy Keepsake | Auntie Nermin is looking for her mother's duck-handled umbrella—your first real test behind the desk. |

### Chapter 2 — Vapur İskelesi / Ferry Pier

**Intro:** Rain at the Pier. The morning ferry docked in a downpour, and the crate is brimming. Sort things into the right cubbies before the crowd piles up.

**Giriş:** Yağmurlu İskele. Sabah vapuru sağanakla yanaştı, emanet kasası ağzına kadar dolu. Eşyaları önce kendi gözlerine ayır ki yolcular beklerken karışmasın.

**Mechanic:** Storage, ferry rushes, and Impatient VIPs unlock. Before serving visitors, sort the delivery crate into cubbies by where each item was found; each cubby holds 3 items.

**Mekanik:** Depo, vapur yoğunluğu ve Aceleci VIP açılır. Servise başlamadan önce gelen kutudaki eşyaları, bulundukları yere göre her biri 3 eşya alan gözlere yerleştir.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#4) | İlk Vapur Dalgası | First Ferry Wave | Rain has hit the pier—tuck incoming items neatly into the tight cubbies before the counter jams up. |
| 2 (#5) | Düdük Sesinde Telaş | Racing the Ferry Horn | Ahmet's cap washed onto the shelves in the squall—clear space fast before Cem calls the next ferry. |
| 3 (#6) | Lacivert Atkı ve Bir Soru | The Navy Scarf | Mr. Kemal is coming for his mother's knit scarf—and quietly asking about a missing letter. |

### Chapter 3 — Pazar Günü / Market Day

**Intro:** Market Rush. Everyone sounds certain on market morning. Never hand an item across the counter until its claim slip matches your ledger.

**Giriş:** Pazar Kalabalığı. Pazar sabahı tezgâhın önü hareketli, herkes eşyasından emin konuşuyor. Defterdeki kayıtla fişi karşılaştırmadan kimseye teslim etme.

**Mechanic:** The Ledger and Dual Claims unlock. Compare a visitor's receipt or ID with the office record. When two people claim the same item, choose the owner whose description matches.

**Mekanik:** Defter ve İkili İddia açılır. Ziyaretçinin fişini veya kimliğini bürodaki kayıtla karşılaştır. İki kişi aynı eşyayı istediğinde tarife uyan gerçek sahibi seç.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#7) | Tezgâhlar Kurulurken | Stalls Going Up | Sunny market morning—check every claim slip and ID against the ledger before handing anything over. |
| 2 (#8) | Pazar Kalabalığı | Midday Market Bustle | Look-alike slips and hurried claims are piling up—verify the ledger stamp before a single item leaves. |
| 3 (#9) | Karışan Gözlükler | The Mixed-Up Glasses | Rushing without his specs, Mr. Kemal is eyeing the wrong frames—trust your ledger and stay sharp. |

### Chapter 4 — Okul Bahçesi / Schoolyard

**Intro:** After the Bell. School's out and the counter is full of kids with half-remembered clues. Ask patiently—one small detail brings the match right out.

**Giriş:** Zil Çaldı. Okul çıkışı tezgâh miniklerle doldu, tarifleri yarım yamalak. Sabırla soru sor; bir küçük ipucuyla aradıkları eşya hemen ortaya çıkar.

**Mechanic:** After school, children give vague descriptions. The clue still names the type of item but may leave out its color. Use «Ask» to learn the missing detail.

**Mekanik:** Okul çıkışında çocuklar eşyalarını belirsiz tarif eder; tarifte eşyanın türü kalır ama renk söylenmeyebilir. «Soru sor» ile eksik ayrıntıyı öğren.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#10) | Teneffüs Zili | Recess Bell | Kids are dashing in from the autumn yard with half-finished clues—be patient and ask the right question. |
| 2 (#11) | Çanta Çanta Karışıklık | Backpack Mix-Up | The dismissal bell brings a chorus of vague descriptions—pin down colors and patterns before picking. |
| 3 (#12) | Parka Giden Oyuncak | The Wooden Toy | Auntie Nermin is hunting for the little wooden toy she bought for Can—find the sweetest keepsake of the day. |

### Chapter 5 — Gece Mesaisi / Night Shift

**Intro:** By Lamplight. Winter dusk fell early and the shelves sit in shadow. Flip the desk lamp on first so dark colors and fine marks stay clear.

**Giriş:** Fener Işığında. Kış akşamı erken indi, raflar gölgede kaldı. Önce masa lambasını aç ki koyu renklerle ince detaylar birbirine karışmasın.

**Mechanic:** The shelves are dim on a winter night. Switch on the desk lamp to distinguish dark colors and small details.

**Mekanik:** Kış gecesinde raf loştur. Masa lambasını açarak koyu renkleri ve küçük ayrıntıları görünür kıl.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#13) | Kış Akşamı Lambası | Winter Desk Lamp | A chilly winter night has settled over Kıyıbükü—colors blur in the dim shelves until you flick the lamp on. |
| 2 (#14) | Son Vapurun Gölgeleri | Last Ferry Shadows | Late commuters are ducking in from the dark—sweep the lamp across every detail before you hand it over. |
| 3 (#15) | Gece Otobüsüne Yetiş | Catching the Night Bus | Ahmet needs his bag before the night bus pulls out—keep the beam steady and earn two warm simits. |

### Chapter 6 — Unutkanlar / Fuzzy Memories

**Intro:** South-Wind Fog. The warm sea wind has everyone mixing up a detail or two today. If something sounds off, ask once—the real clue comes right out.

**Giriş:** Lodos Dalgınlığı. Bugün komşuların hafızası biraz karışık, bir ayrıntıyı yanlış söyleyebilirler. Şüphelenirsen soru sor; doğru detay hemen açığa çıkar.

**Mechanic:** Neighbors may misremember one detail. That does not necessarily make them tricksters: the first question corrects the faulty clue.

**Mekanik:** Komşular bir ayrıntıyı yanlış hatırlayabilir. Bu, ziyaretçinin mutlaka düzenbaz olduğu anlamına gelmez: ilk soru yanlış hatırlanan ipucunu düzeltir.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#16) | Dalgın Sabah | A Hazy Morning | Memories are running foggy this crisp morning—if a detail sounds off, ask once to set it straight. |
| 2 (#17) | Çelişkili Tarifler | Tangled Recollections | Auntie Nermin stops by with warm pastries while stories get tangled—dig a little deeper to spot the truth. |
| 3 (#18) | Pullu Krem Zarf | The Stamped Envelope | Mr. Kemal is back with an apology and a proper slip—time to reunite him with his daughter's lost letter. |

### Chapter 7 — Telefon Nöbeti / Phone Desk

**Intro:** Busy Lines. Rain won't quit, so neighbors are calling ahead. Pick up the phone, set their item aside, and keep it ready for when they walk in.

**Giriş:** Hatlar Meşgul. Yağmur dinmiyor, kasabalılar eşyasını telefondan ayırtıyor. Zil çalınca tarifi dinle, eşyayı kenara ayır; sahibi az sonra kapıdadır.

**Mechanic:** The office phone rings. Set aside the item the caller describes, then hand it over when its owner comes to the desk later.

**Mekanik:** Büro telefonu çalar. Arayanın tarif ettiği eşyayı rafta ayır ve sahibi daha sonra kapıdan geldiğinde ona teslim et.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#19) | Ahize İlk Kez Çalıyor | First Ring on the Line | The desk phone won't stop ringing in the winter rain—set aside each caller's item and tag it cleanly. |
| 2 (#20) | Hatlar Karışmadan | Keeping Lines Clear | Callers and walk-ins are overlapping—keep every reserved item straight until its owner steps inside. |
| 3 (#21) | Akşamüstü Randevusu | Late-Afternoon Pickups | Everyone who phoned ahead is arriving at once—match each caller to the keepsake you held for them. |

### Chapter 8 — Onarım Köşesi / Fix-It Corner

**Intro:** Rıza's Bench. A few items took a beating on the road, so Master Rıza left his toolkit here. Patch up damaged pieces before handoff for happy neighbors.

**Giriş:** Rıza Usta'nın Köşesi. Bazı eşyalar yolda hırpalanmış ama Rıza Usta tamir takımını tezgâha bıraktı. Hasarlı olanı hızla onarıp teslim et, hem komşun hem kasan sevinsin.

**Mechanic:** Master Rıza's repair corner. Tap the 2–3 damaged spots to repair an item before handing it over; a completed repair pays 6–7 bonus coins.

**Mekanik:** Rıza Usta'nın tamir köşesi. Hasarlı eşyadaki 2–3 kırık noktaya dokunarak eşyayı teslimden önce onar; onarım 6–7 bonus jeton verir.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#22) | Rıza Usta'nın Tezgâhı | Master Rıza's Bench | The fix-it corner is open—mend loose clasps and straps before handover to earn a neat coin bonus. |
| 2 (#23) | Tornavida ve Tempo | Wrenches at Full Speed | Scuffed keepsakes are arriving back-to-back—keep your repair rhythm brisk without missing shelf details. |
| 3 (#24) | Fırın Kepenginin Anahtarı | The Bakery Shutter Key | Ahmet's spare bakery shutter key turned up by Rıza's bench—patch it up so the ovens open on time. |

### Chapter 9 — Kayıp Dostlar / Stray Friends

**Intro:** Shelf Guest. Spring is here, and the park's tabby is napping in the warm cubbies again. Shoo him gently—sometimes a pet's owner peeks in too.

**Giriş:** Rafta Misafir Var. Bahar geldi, parkın sarman kedisi yine sıcak gözlerde uyukluyor. Nazikçe indirip eşyaları koru; bazen meraklı sahibi de kapıdan başını uzatır.

**Mechanic:** The park's tabby cat sits in cubbies or knocks items; tap it to shoo it away gently. One visitor looks for a lost cat named Pamuk by describing the item it was last sleeping on.

**Mekanik:** Parkın sarman kedisi gözlere oturur veya eşyalara çarpar; dokunarak nazikçe kışkışla. Bir ziyaretçi de Pamuk adlı kayıp kedisini, en son üzerinde uyuduğu eşyayı tarif ederek arar.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#25) | Raflarda Patiler | Paws on the Shelves | Spring sunshine lured the park cat indoors again—gently shoo the little loafer off the shelf cubbies. |
| 2 (#26) | Parktan Gelen İhbarlar | Calls from the Park | Stray collars and curious paws are keeping the desk lively—spot the right item before the cat claims it. |
| 3 (#27) | Emanet Getiren Kemal | Kemal's Turn to Help | With his daughter's letter safe in his pocket, Mr. Kemal now brings strays in—wrap the park shift strong. |

### Chapter 10 — Turist Sezonu / Tourist Season

**Intro:** Summer Guests. The coast is lively, and visitors are trying out phrasebook Turkish with quick sketches. Catch a word or two and send them off smiling.

**Giriş:** Yaz Misafirleri. Sahil cıvıl cıvıl, yabancı konuklar kısa İngilizce sözlerle ve resimlerle eşyasını arıyor. Birkaç kelimeyi kap, misafirleri gülümseterek uğurla.

**Mechanic:** Summer tourists arrive: Emma, Marco, Sofia, Liam, Clara, and Jonas. Combine their short clues with small picture hints.

**Mekanik:** Yaz turistleri gelir: Emma, Marco, Sofia, Liam, Clara ve Jonas. Kısa ipuçlarını küçük resim ipuçlarıyla birlikte kullan.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#28) | Sahile İlk Misafirler | First Coast Visitors | Summer sun has filled Kıyıbükü's shore—read the phrasebook hints and little sketches to help visitors out. |
| 2 (#29) | İskele Kartpostalı | Postcards at the Pier | Sunhats, shades, and beach bags are pouring in—bridge the language gap with a sharp eye and a smile. |
| 3 (#30) | Gün Batımı Kafilesi | Sunset Ferry Crowd | The last wave of travelers is racing for the sunset ferry—send them home with a fond Kıyıbükü memory. |

### Chapter 11 — Yoğun Saat / Rush Hour

**Intro:** Fairground Eve. The square is packed, the line spills outside, and the clock is ticking. Mr. Kemal is holding the door—stay quick and sharp at the desk.

**Giriş:** Panayır Arifesi. Meydan tıklım tıklım, kuyruk kapıdan taşıyor ve saat ilerliyor. Kemal Bey dışarıda sırayı tutuyor; sen tezgâhta hızlı ve isabetli kal.

**Mechanic:** A timed queue with several waiting visitors begins. Tap a visitor in the queue to switch to them. The shift is lost if time runs out.

**Mekanik:** Birden fazla ziyaretçinin beklediği zamanlı kuyruk başlar. Kuyruktaki bir ziyaretçiye dokunarak ona geçebilirsin. Süre biterse vardiya kaybedilir.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#31) | Merkezde Tempo Artıyor | Picking Up the Pace | Town center is buzzing on fairground eve—keep your cool and clear multiple lines before the clock runs down. |
| 2 (#32) | Güllü Yelpaze Telaşı | The Red-Rose Fan | Auntie Nermin is frantic over her red-rose fan as the queue stretches—Mr. Kemal steps in to steady the line. |
| 3 (#33) | Panayır Arifesi Nöbeti | Fairground Eve Watch | Mr. Kemal is managing the door while whispers of an old 1998-B slip circulate—finish rush hour spotless. |

### Chapter 12 — Festival Finali / Fairground Finale

**Intro:** Kıyıbükü Fair. Banners are up and the whole town is out. Return the festival keepsakes—and watch out for that slick stranger chasing an old slip.

**Giriş:** Kıyıbükü Panayırı. Flamalar asıldı, bütün kasaba meydanda! Panayır eşyalarını sahiplerine kavuştur; ama gözün açık olsun, eski fiş peşindeki uyanık bugün deneyecek.

**Mechanic:** The Kıyıbükü fair: themed items and decorations, a timed queue, and, in the final shift, a last trickster carrying a fake receipt.

**Mekanik:** Kıyıbükü panayırı: temalı eşyalar ve süsler, zamanlı kuyruk ve son vardiyada sahte fişle gelen son düzenbaz.

| Shift | Türkçe vardiya | English shift | Brief (EN) |
|---|---|---|---|
| 1 (#34) | Panayır Işıkları Yanıyor | Fairground Lights Up | The Kıyıbükü fair is live and Ahmet brought wildflowers—put every skill to work for the festive crowd. |
| 2 (#35) | Meydanda Büyük Kalabalık | Peak of the Fair | **Spoiler:** Fairground keepsakes, double claims, and rumors of a flipped-stamp slip collide—keep your eyes wide open. |
| 3 (#36) | Büyük Final ve Mektup | Grand Finale & the Letter | **Spoiler:** Mr. Tarık arrives with the forged 1998-B slip—catch his bluff, hear the square cheer, and claim Auntie Nermin's letter. |

Full Turkish shift briefs are in `content/copy-tr.json` under `chapters[].shifts[]`.

### Festival finale (spoiler)

Only in Chapter 12, Shift 3, Mr. Tarık (Tarık Bey) tries to claim the Old Pier Medallion with a fake 1998-B receipt whose stamp is reversed. The player must refuse him. After the finale, Auntie Nermin leaves a thank-you letter ending: “You're Kıyıbükü's memory now.” / «Kıyıbükü'nün hafızası artık sizsiniz.» Festival-themed items are the fan, shawl, evil-eye charm, simit, tea glass, candle, and ball.

---

## 5. Characters

| Türkçe | English | Personality and role | Portrait |
|---|---|---|---|
| Nermin Teyze | Auntie Nermin | A warm, generous neighbor who searches for her mother's duck-handled umbrella, a toy bought for her grandson Can, her handkerchief, and a rose-patterned fan. She leaves a warm pastry on the counter. | `assets/characters/nermin.webp` |
| Simitçi Ahmet | Ahmet the Simit Seller | A simit seller always rushing somewhere. He looks for his wallet, cap, spare bakery key, and bag, and shows his thanks with simits and wildflowers. | `assets/characters/ahmet.webp` |
| Kemal Bey | Mr. Kemal | A polite, slightly absent-minded gentleman in glasses. He treasures the navy scarf his mother knit; after recovering his daughter's lost letter, he starts bringing found items to the office and helps organize the queue. | `assets/characters/kemal.webp` |
| Rasim Bey | Mr. Rasim | The previous clerk, who spent forty years at the Kıyıbükü lost-and-found office. The player takes over his counter and finds his notes on the desk. This kit contains no separate portrait of him. | — |
| Rıza Usta | Master Rıza | A repairman of few words. He leaves his toolkit on the counter in Chapter 8 and carves a small wooden bird as a thank-you. | `assets/characters/riza.webp` |
| Cem | Cem | Works at the pier ticket booth and announces arriving ferries. | `assets/characters/cem.webp` |
| Hasan Amca | Uncle Hasan | An older neighbor who visits the library; he leaves a tasseled wooden bookmark as thanks. | `assets/characters/hasan.webp` |
| Hatice Teyze | Auntie Hatice | Auntie Nermin's neighbor and a tailor for forty years, she checks every stitch of her belongings. | `assets/characters/hatice.webp` |
| Can | Can | Auntie Nermin's grandson. He jumps for joy when his item is found and leaves behind a paper airplane. | `assets/characters/can.webp` |
| Selim Amca | Uncle Selim | A loud-voiced market stallholder who leaves a handful of fresh walnuts as thanks. | — |
| Deniz | Deniz | A young sailor who stops by the office during the summer crowds. | — |
| Oğuz | Oğuz | A reporter who admires the tidy office and gives the clerk a pocket magnifying glass for old tags. | — |
| Tarık Bey | Mr. Tarık | **Spoiler:** The trickster who arrives in the festival finale with a fake 1998-B receipt. The stamp on his receipt is reversed. | — |

**Chapter 10 tourists:** Emma, Marco, Sofia, Liam, Clara, and Jonas are dedicated summer travelers and honest visitors; neighborhood regulars are never tourists. In Turkish mode they speak simple English. In English mode their opening lines are short English phrases. Both modes provide a small picture hint. Example: “Excuse me — blue camera? Thank you!”

Other neighbors include Elif (paints beach pebbles), Zeynep (a student), Merve (leaves dried linden tea), Mrs. Ayşe / Ayşe Hanım (makes rose jam), Ms. Fulya / Fulya Hanım, and Melis.

### Main character stories (spoilers)

Nermin, Ahmet, and Kemal each have five story beats, 15 in total. Completing all 15 earns the Neighborhood Stories badge.

**Auntie Nermin**

- Chapter 1, Shift 3: Her mother's umbrella, left at the pier on a rainy Tuesday. She walked out praising the new clerk to Hatice.
- Chapter 4, Shift 3: Auntie Nermin came hunting for her grandson's wooden toy and left chatting about taking Can to the park.
- Chapter 7, Shift 3: She practically knows the shelves by heart now. She left a warm pastry for her handkerchief and smiled at Kemal.
- Chapter 11, Shift 2: She panicked over her red-rose fan on fairground eve. Once it was safe, she sighed: 'Now I can enjoy the square.'
- Chapter 12, Shift 3: Auntie Nermin's handwritten letter sits on the desk. The last line reads: 'You're Kıyıbükü's memory now.'

**Ahmet the Simit Seller**

- Chapter 2, Shift 2: Ahmet the Simit Seller's buckled wallet with an old photo tucked inside. 'That's my bread money—thanks!' he called, sprinting.
- Chapter 5, Shift 3: Ahmet dropped his cap rushing hot simits to the stormy pier. He grabbed it and waved to Cem at the ferry horn.
- Chapter 8, Shift 3: His spare bakery shutter key came out of Rıza's corner good as new. 'Couldn't have opened without you!' he laughed.
- Chapter 10, Shift 3: Ahmet grabbed his bag just before the night bus left—still making time to leave two crisp simits on the counter.
- Chapter 12, Shift 3: On fairground morning Ahmet showed up with potted wildflowers. 'You saved me all year—this desk earned these.'

**Mr. Kemal**

- Chapter 2, Shift 3: Mr. Kemal held his mother's knit navy scarf close, then asked softly if his daughter's lost letter had turned up.
- Chapter 3, Shift 3: Rushing without his glasses, Mr. Kemal claimed the wrong pair. He left embarrassed, still hunting for that letter.
- Chapter 6, Shift 3: Mr. Kemal returned with an apology and a proper slip. The stamped cream envelope was hers: 'I'm a friend here now.'
- Chapter 9, Shift 3: Mr. Kemal picked up his old navy book and dropped off a stray item he found outside. The letter stayed in his pocket.
- Chapter 11, Shift 3: Mr. Kemal kept the fairground-eve line moving. 'This desk gave me back my daughter's letter,' he told the crowd.

The Turkish versions of these stories are in `content/copy-tr.json`.

---

## 6. Daily Shift and Endless Shift

These repeatable modes are available before the end of the story. **Daily Shift unlocks after Chapter 2. Endless Shift unlocks after Chapter 4.** Both remain playable after Chapter 12.

### Daily Shift / Günlük Vardiya

Resets every day at **00:00 UTC** (03:00 in Türkiye, UTC+3).

- Each day's shift is generated on the device from a fixed seed based on the UTC date, so everyone plays the same shift, even offline.
- There are 7 visitors and 8 or 9 items on the shelf. You normally start with 4 patience.
- Your first run sets the official score.
- Later runs are practice; only a better medal pays the difference.
- Complete the Daily Shift on consecutive days to grow your streak. The Daily Shift resets every day at 00:00 UTC.
- Each day uses one of 10 daily modifiers. On Sundays, a second modifier from a different group is added.
- A 3-day streak pays 40 bonus coins; a 7-day streak pays 120.

Score: `correct × 100 + dayCoins × 4 + maxStreak × 25 + (wrong = 0 ? 150 : 0) + patienceLeft × 30`. A lost shift gives no medal.

| Medal | Türkçe | Condition | Coins |
|---|---|---|---|
| Bronze | Bronz | Complete the shift without meeting the gold or silver conditions | 25 |
| Silver | Gümüş | At most 1 mistake and at least 850 points | 50 |
| Gold | Altın | No mistakes and at least 1150 points | 85 |

A flawless completed day is also recorded as perfect; 10 different perfect days earn a separate badge.

Daily modifiers (separate from the six Endless Shift cards):

| Türkçe | English | Effect |
|---|---|---|
| Lodos Vapur Günü | Gale Ferry Day | The ferry docks twice; clearing it pays +20 coins. |
| İki İddia Tek Masa | Double Claim Desk | Two Double Claims today; each fair call pays +18 coins. |
| Sisli Etiketler | Foggy Tags | Found tags take a moment to clear; trust details and questions. |
| Aceleci İskele | Rush Pier | Two rushed passengers arrive; on-time handoffs pay +22 coins. |
| Unutkan Kasaba | Forgetful Town | Two neighbors misremember; the first question fixes it, Good Question +5. |
| Gece Feneri | Night Lantern | The shelf is dim; with the lamp on, Quick Hand pays +4 coins. |
| Altın Kapanış | Golden Closing | The last 3 visitors pay 1.75x coins. |
| Keskin Dedektif | Sharp Detective | Start with 3 patience; each caught trickster gives +20 coins and +1 patience. |
| Sahil Ziyaretçileri | Coast Visitors | Two summer visitors drop by; a right handoff pays +15 coins. |
| Usta Tezgâhı | Craft Bench | Two items need mending; a clean repair pays +8 coins. |

### Endless Shift / Sonsuz Mesai

- Each wave gets a little harder.
- Cards bring both a perk and a cost.
- Your best is the farthest wave you reach.
- Each wave has 5 visitors. After a wave, choose one of 3 different cards offered from a deck of 6. Cards not yet picked in this run are preferred; the card you just picked is not offered again immediately.
- Chosen cards and their effects accumulate for the rest of the run. Each distinct card applies once, even if picked again. A new run starts with no cards.
- The shelf has 7 items in wave 1, 8 in wave 2, and 9 from wave 3 onward (Tea Break can add one). Difficulty rises as the waves continue.

| Card | Kart | Advantage (EN / TR) | Cost (EN / TR) |
|---|---|---|---|
| Ferry Express | Vapur Ekspresi | Every handoff pays +25% coins / Tüm teslimler +%25 jeton | A ferry rush is certain next wave / Sonraki dalgada vapur kesin gelir |
| Tea Break | Çay Molası | +1 patience, up to 5 / +1 sabır, en çok 5 | One extra shelf slot next wave / Sonraki dalgada rafa +1 göz |
| VIP Favor | VIP Hatırı | Rushed passenger reward +25 coins / Aceleci yolcu ödülü +25 jeton | 70% chance of a rushed passenger / %70 olasılıkla aceleci yolcu gelir |
| Sharp Eye | Keskin Göz | Catching a trickster pays +20 coins / Düzenbaz yakalama +20 jeton | One extra trickster in the wave / Dalgada +1 düzenbaz |
| Twin Confrontation | İkili Yüzleşme | A fair Double Claim call pays +22 coins / Doğru İkili İddia kararı +22 jeton | A Double Claim is certain next wave / Sonraki dalgada İkili İddia kesin |
| Quick Counter | Hızlı Tezgâh | Quick Hand +5 coins, 1.5x at closing / Hızlı El +5 jeton, kapanışta ×1,5 | Patience does not refill / Sabır yenilenmez |

Tea Break adds an extra shelf slot, giving the player more items to search through. Quick Counter pays ×1.5 for the last two visitors.

### Endless card synergies / Birleşimler

Six pairs of Endless Shift cards unlock a named synergy when both cards are held in the same run. Draft cards display a label when they would complete a synergy. Unlocking one plays a stamp and bell sound and shows a floating celebration banner. Discovered synergies are recorded in **Albüm → Birleşimler / Album → Synergies**; undiscovered ones show only a hint there.

| Synergy (TR / EN) | Required cards (TR / EN) | Effect (EN / TR) |
|---|---|---|
| Başdedektif / Master Detective | Keskin Göz + İkili Yüzleşme / Sharp Eye + Twin Confrontation | Catching a trickster and a fair Double Claim call each pay +10 more coins. / Düzenbaz yakalama ve doğru İkili İddia kararı +10 jeton daha. |
| İskele Karşılaması / Pier Welcome | Vapur Ekspresi + VIP Hatırı / Ferry Express + VIP Favor | Rushed passenger reward and ferry clearing bonus +10 coins. / Aceleci yolcu ödülü ve vapur temizleme bonusu +10 jeton. |
| Çaylı Tezgâh / Tea at the Counter | Çay Molası + Hızlı Tezgâh / Tea Break + Quick Counter | A glass of tea revives you: Quick Counter no longer stops patience from refilling. / Bir bardak çay yorgunluğu alır: Hızlı Tezgâh'ın sabır yenilenmeme bedeli kalkar. |
| Sakin Göz / Calm Eye | Keskin Göz + Çay Molası / Sharp Eye + Tea Break | Start every wave with +1 patience (up to 5). / Her dalgaya +1 sabırla başlarsın (en çok 5). |
| Çevik İskele / Swift Pier | Vapur Ekspresi + Hızlı Tezgâh / Ferry Express + Quick Counter | Quick Hand bonus pays +3 more coins. / Hızlı El bonusu +3 jeton daha. |
| Hatırlı Karar / Gracious Call | İkili Yüzleşme + VIP Hatırı / Twin Confrontation + VIP Favor | A fair Double Claim call and the rushed passenger reward pay +8 coins. / Doğru İkili İddia kararı ve aceleci yolcu ödülü +8 jeton. |

### Live personal best / Kişisel rekor

During Endless Shift, a small indicator counts down the deliveries needed to beat the personal best for deliveries in a run (**Rekora X / X to Best**). Beating it shows **Yeni Rekor! / New Best!** and rings the bell. It does not move the gameplay layout and works fully offline. The separate farthest-wave record remains, as do the optional platform leaderboards.

Delivery milestones within a run: 10 deliveries → 20 coins, 25 deliveries → 40 coins, 50 deliveries → 75 coins, 75 deliveries → 100 coins, 100 deliveries → 150 coins.

---

## 7. Collections, decorations, and sound

### 24 achievements / badges — 965 points

Google Play has 13 incremental and 11 standard achievements. On Apple Game Center, each achievement is a single entry.

| # | Türkçe | English | Requirement | TR | Points | Play type | In-game reward |
|---|---|---|---|---|---|---|---|
| 1 | İlk Mesai | First Shift | Finish your first shift. | İlk vardiyanı tamamla. | 25 | Standard | +10 coins |
| 2 | Kasabanın Yarısı | Halfway Home | Finish 6 chapters. | 6 bölümü bitir. | 25 | Standard | +30 coins |
| 3 | Festival Finali | Festival Finale | Finish chapter 12. | 12. bölümü bitir. | 60 | Standard | Title: Festival Clerk |
| 4 | Mahallenin Hikâyesi | Neighborhood Stories | Complete every story of Nermin, Ahmet and Kemal. | Nermin, Ahmet ve Kemal'in tüm hikâyelerini tamamla. | 60 | Incremental (15) | Title: Festival Clerk |
| 5 | Yıldızlı Büro | Star Office | Earn 3 stars in all 12 chapters. | 12 bölümün hepsinde 3 yıldız al. | 60 | Incremental (12) | Title: Festival Clerk |
| 6 | Yerinde Soru | Good Question | Earn the Good Question bonus. | Gerekli bir soruyla “İyi soru” bonusu kazan. | 25 | Standard | +10 coins |
| 7 | Dikkatli Kulak | Careful Ear | Earn the Good Question bonus 25 times. | 25 kez “İyi soru” bonusu kazan. | 40 | Incremental (25) | +40 coins |
| 8 | Düzenbaz Avcısı | Trickster Catcher | Catch 10 tricksters. | 10 sahtekârı yakala. | 40 | Incremental (10) | Title: Festival Clerk |
| 9 | Gerçek Sahibi | Rightful Owner | Pick the true owner in a Dual Claim without a mistake. | Bir İkili İddia'da gerçek sahibi hiç yanılmadan seç. | 25 | Standard | +15 coins |
| 10 | Efsane Seri | Legendary Streak | Reach Fever III. | Ateş III seviyesine ulaş. | 40 | Standard | +25 coins |
| 11 | Kusursuz Mesai | Perfect Shift | Finish a shift with no mistakes and no lost patience. | Bir vardiyayı hiç hata ve sabır kaybı olmadan bitir. | 40 | Standard | +25 coins |
| 12 | Dürüst Cevap | Honest Answer | Correctly say an item was not on the shelf. | Rafta olmayan eşyayı doğru şekilde “burada yok” diye bildir. | 25 | Standard | +10 coins |
| 13 | Bugünün Vardiyası | Today's Shift | Finish your first Daily Shift. | İlk Günlük Vardiyanı tamamla. | 25 | Standard | +15 coins |
| 14 | Bir Haftalık Düzen | One Good Week | Play the Daily Shift 7 days in a row. | 7 gün üst üste Günlük Vardiya yap. | 40 | Incremental (7) | Title: Festival Clerk |
| 15 | Ayın Memuru | Clerk of the Month | Play the Daily Shift 30 days in a row. | 30 gün üst üste Günlük Vardiya yap. | 60 | Incremental (30) | Title: Festival Clerk |
| 16 | On Kusursuz Gün | Ten Perfect Days | Finish the Daily Shift flawlessly on 10 different days. | 10 farklı günde Günlük Vardiya'yı kusursuz bitir. | 60 | Incremental (10) | Title: Festival Clerk |
| 17 | Yarım Albüm | Half the Album | Fill half of the album. | Albümün yarısını doldur. | 25 | Incremental (21) | +20 coins |
| 18 | Tam Albüm | Full Album | Add all 41 item types to the album. | 41 eşya türünün hepsini albüme ekle. | 60 | Incremental (41) | Title: Festival Clerk |
| 19 | İlk Süs | First Decoration | Buy your first office decoration. | Bürona ilk dekoru al. | 25 | Standard | +10 coins |
| 20 | Sıcacık Büro | Cozy Office | Buy all 20 basic office decorations. | Dükkândaki 20 temel dekorun hepsini al. | 40 | Incremental (20) | Title: Festival Clerk |
| 21 | Onuncu Tur | Tenth Round | Reach round 10 in Endless Shift. | Sonsuz Mesai'de 10. tura ulaş. | 25 | Incremental (10) | +30 coins |
| 22 | Gece Nöbeti | Night Watch | Reach round 20 in Endless Shift. | Sonsuz Mesai'de 20. tura ulaş. | 40 | Incremental (20) | Title: Festival Clerk |
| 23 | Her Havaya Hazır | Ready for Any Weather | Win a wave with each of the 6 Endless Shift cards. | 6 Sonsuz Mesai kartının her biriyle en az bir dalga kazan. | 60 | Incremental (6) | Title: Festival Clerk |
| 24 | Hızlı Tezgâh, Temiz İş | Quick Counter, Clean Work | Finish a Quick Counter wave with no mistakes. | “Hızlı Tezgâh” kartıyla bir dalgayı yanlışsız bitir. | 40 | Standard | +40 coins |

### 41 album cards / Albüm

Each item type is one album card. Cards you have not found appear locked; found cards tell the item's story. The 15 stories of Nermin, Ahmet, and Kemal are also collected as story arcs.

şemsiye (umbrella), cüzdan (wallet), anahtarlık (keychain), şapka (hat), eldiven (gloves), kitap (book), oyuncak ayı (teddy bear), gözlük (glasses), atkı (scarf), telefon kılıfı (phone case), tespih (prayer beads), nazarlık (evil-eye charm), termos (thermos), çay seti (tea set), kol saati (watch), bere (beanie), sırt çantası (backpack), çocuk ayakkabısı (kids' shoes), kulaklık (headphones), kalemlik (pencil case), fotoğraf makinesi (camera), mektup (letter), yelpaze (fan), emzik (pacifier), cep radyo (pocket radio), simit, çay bardağı (tea glass), mendil (handkerchief), el çantası (handbag), oyuncak araba (toy car), bisküvi kutusu (biscuit tin), anahtar (key), kart / kimlik (ID card), saksı (flowerpot), top (ball), mum (candle), güneş gözlüğü (sunglasses), el feneri (flashlight), bisiklet kilidi (bike lock), şal (shawl), cep telefonu (phone).

All 41 collectible items use Soft Clay artwork; this kit includes separate image files for 16 of them.

### 5 themed album sets / Setler

**Albüm → Setler / Album → Sets** groups 25 items into five sets of five. Each set shows its progress and its fixed reward in advance. Completing a set awards the coins once and unlocks a short story. A hint explains where missing items can appear: in every chapter from Chapter 1 onward, and in Daily Shift and Endless Shift. The stories are in `collection.album.sets` in both content files.

| Set (TR / EN) | Items (TR / EN) | Fixed reward |
|---|---|---|
| Vapur İskelesi / Ferry Pier | şemsiye, şapka, el çantası, el feneri, bisiklet kilidi / umbrella, hat, handbag, flashlight, bike lock | +25 coins and the set story |
| Çay Köşesi / Tea Corner | çay seti, çay bardağı, termos, bisküvi kutusu, simit / tea set, tea glass, thermos, biscuit tin, simit | +25 coins and the set story |
| Sahil Yürüyüşü / Coastal Walk | güneş gözlüğü, yelpaze, şal, fotoğraf makinesi, mendil / sunglasses, fan, shawl, camera, handkerchief | +30 coins and the set story |
| Eski Çarşı / Old Bazaar | tespih, nazarlık, cüzdan, anahtar, anahtarlık / prayer beads, evil-eye charm, wallet, key, keychain | +30 coins and the set story |
| Okul Bahçesi / School Yard | oyuncak ayı, oyuncak araba, kalemlik, top, çocuk ayakkabısı / teddy bear, toy car, pencil case, ball, kids' shoes | +30 coins and the set story |

### Thank-you letters / Mektuplar

When the player correctly returns an item to a Kıyıbükü town neighbor, that neighbor leaves a thank-you letter on the next day. Each eligible neighbor sends one letter; tricksters and summer tourists do not send these letters. The **Mektup / Mail** badge on the home screen opens the letters.

Letters use the **device's local calendar date**, unlike Daily Shift, which resets at 00:00 UTC. If the player returns several days later, the letter is still waiting. There are no push notifications, timers, countdowns, expiry dates, or gameplay gates. Received letters are kept permanently in **Albüm → Mektuplar / Album → Letters**, unless the player resets their progress.

### 20 office decorations / Ofis Dekoru

Decorations are bought with coins earned through gameplay. Tapping a decoration previews it in the office before purchase. The list below is the 20 basic shop decorations; the game also has additional gift and story decorations.

| Türkçe | English | Description | Price (coins) |
|---|---|---|---|
| Saksı Bitkisi | Potted Plant | A touch of green by the desk | 30 |
| Eski Radyo | Old Radio | A crackly radio on the shelf | 50 |
| Kedi Yatağı | Cat Bed | The cat naps here, sometimes | 70 |
| Kasaba Posteri | Town Poster | A poster hung on the wall | 40 |
| Masa Lambası | Desk Lamp | A warm glow | 55 |
| Duvar Saati Süsü | Wall Clock Trim | An extra pendulum ornament | 45 |
| Vazo Çiçek | Vase of Flowers | Fresh flowers on the desk | 35 |
| Eski Defterler | Old Notebooks | A stack of books by the shelf | 40 |
| Çay Fincanı | Tea Cup | A steaming cup of tea | 25 |
| Perde | Curtain | A lace curtain at the window | 60 |
| Küçük Halı | Small Rug | A kilim in front of the desk | 80 |
| Duvar Aynası | Wall Mirror | A round mirror | 65 |
| Kasaba Bayrağı | Town Flag | A festive flag | 55 |
| Karton Kutu | Cardboard Box | A corner for storage | 20 |
| Mumluk | Candle Holder | Evening light | 45 |
| Yağlıboya | Oil Painting | A view of the town | 90 |
| Şef Rozeti | Chief Badge | A badge hung on the wall | 100 |
| Tezgâh Zili | Desk Bell | Ding! | 50 |
| Askılık | Coat Rack | Beside the door | 70 |
| Misafir Terliği | Guest Slippers | By the doorway | 30 |

### Sound

The game uses recorded organic foley: a brass bell, turning paper pages, a heavy stamp, wooden shelves, coins clinking on ceramic, and items being picked up, inspected, and put down. Ambience loops evoke a coastal ferry, a night harbor breeze, and rain on the window. Music changes between daytime, night, and rain, with additional layers for Fever streaks; the menu has its own theme.

Settings include separate controls for music, counter sounds, and ambience, plus haptics, reduced motion, large text, and instant Turkish/English switching. No audio files are included in this kit. Do not autoplay audio on the website.

---

## 8. Store, privacy, and platform facts

- **Free:** 100% free, 0 ads, 0 in-app purchases, 0 tracking or analytics. Coins are earned only through gameplay.
- **Offline:** fully playable offline, with no custom game server and no game database. No game account is required. Progress is saved only on the device and can be reset from Office Settings.
- **Optional platform services:** Apple Game Center on iOS and Google Play Games Services on Android provide 24 achievements and 3 leaderboards: **Günlük Vardiya / Daily Shift**, **Sonsuz Mesai / Endless Shift**, and **En Uzun Seri / Longest Streak (Best Streak)**. Only Apple or Google processes that achievement and leaderboard data. The entire game can be played without these services.
- **Version:** 3.0.0. **Source commit:** `92e99303`. **Languages:** Turkish and English. **Genre:** Puzzle. Google Play content rating: PEGI 3 / Everyone.
- **Android:** Android 7.0 or later (min SDK 24), targeting SDK 36.

| Item | Value |
|---|---|
| Turkish store title | **Kayıp Eşya Bürosu: Kıyıbükü** |
| English / global store title | **Lost & Found Desk** |
| App Store App ID | `6853811289` |
| App Store status (1 January 2027) | iOS **3.0.0 (Build 3003): Waiting for Review**. Available internally on TestFlight. Release is manual; not public until approved and released. |
| App Store URL (after release) | https://apps.apple.com/app/id6853811289 |
| Google Play status (1 January 2027) | Android **3.0.0 (versionCode 3001): Closed Testing (Alpha) In Review**. Not publicly live until the production rollout. |
| Google Play package | `com.kayipesya.burosu` |
| Google Play URL (after release) | https://play.google.com/store/apps/details?id=com.kayipesya.burosu |
| iOS bundle ID | `com.kayipesya.burosu` |
| Support | https://brkkaraca.github.io/kayip-esya-burosu-site/support/ |
| Privacy policy | https://brkkaraca.github.io/kayip-esya-burosu-site/privacy/ |
| Contact email | iletisim@burakkaraca.com.tr |
| App icon | `assets/branding/icon-512.png` (bell and magnifying glass) |

Activate the store listing links only once the corresponding listing is public. Full store descriptions, subtitles, promotional text, and keywords are in the `store` object of each content JSON. `appStore.description` matches the description submitted to the App Store, and `googlePlay.fullDescription` is the Google Play listing text. Both describe the core game in general terms. For the website, use the expanded `websiteDescription` field, which also covers all six new features.

### Türkçe özet

Kayıp Eşya Bürosu: Kıyıbükü, Türkçe ve İngilizce oynanan ücretsiz bir kayıp eşya bulmacasıdır. Oyuncu, Rasim Bey'in kırk yıllık tezgâhını devralır; ziyaretçileri dinler, raftaki eşyaları ve etiketleri inceler, gerekirse **Soru sor** der, doğru eşyayı **Teslim Et** ile verir veya **Burada yok** düğmesini kullanır. 12 bölüm ve 36 vardiya vardır. Günlük Vardiya 2. bölümden, Sonsuz Mesai 4. bölümden sonra açılır. Oyun tamamen ücretsiz, reklamsız ve çevrimdışıdır; uygulama içi satın alma ve takip içermez.

3.0.0 sürümünde Sonsuz Mesai'nin her dalgasından sonra 3 karttan biri seçilir; farklı kartların etkileri koşu boyunca birikir ve uygun iki kart eşleştiğinde bir birleşim açılır (6 birleşim; ör. **Keskin Göz + İkili Yüzleşme → Başdedektif**). Oyun sırasında kişisel rekor gösterilir, vardiya sonunda gerçek sonuçlara dayanan kısa bir not çıkar. Eşyasını teslim ettiğin mahalleliler ertesi gün teşekkür mektubu bırakır. Albümde 41 eşya, 5 temalı set (Vapur İskelesi, Çay Köşesi, Sahil Yürüyüşü, Eski Çarşı, Okul Bahçesi), birleşimler ve mektuplar bulunur; ayrıca 24 rozet ve 20 temel ofis dekoru vardır. Raflar iPhone ve Android ekranlarına uyum sağlar.

1 Ocak 2027 itibarıyla iOS sürümü **3.0.0 (3003)** App Store'da inceleme bekliyor; Android sürümü **3.0.0 (3001)** Google Play Kapalı test - Alpha'da incelemede. Oyun henüz iki mağazada da herkese açık yayımlanmadı.

---

## 9. Asset manifest

Every file under `assets/` is listed here. The four new PNG screenshots (numbered 06 and 07) show the final 3.0.0 game (commit `92e99303`). `tr/06-gameplay-v3.png` was resized to half its original pixel dimensions for the web; all four are compressed PNGs. Prefer these for the features they show. Each new screenshot exists in only one language: use only the matching language's screenshots on each localized page, and preserve each image's aspect ratio.

The earlier ten screenshots retain their original 1080×1920 resolution and are compressed as WebP. The earlier gameplay screenshots (`03-gameplay`) were captured from commit `1800ab3f`; the other eight earlier screenshots come from `a6e06f24`. `05-album-shop` keeps its original filename but actually shows the **office decoration shop**, not the album. Coin balances and progress in the screenshots are sample play states.

Character portraits and item sprites were composited from the game's current layered artwork. Backgrounds combine the scene and its counter, except for the two separate day layers. The chapter backgrounds suggested in the JSON are editorial pairings for the website.

| Path | Dimensions | Depicts | Recommended placement |
|---|---|---|---|
| `assets/branding/icon-512.png` | 512×512 | App icon: a 3D soft clay brass reception bell and a wooden-handled magnifying glass, with a cream luggage tag and a brass key tied with red twine, on a sage-to-cream background. | Header logo, favicon, Download CTA |
| `assets/branding/feature-graphic-tr.png` | 1024×500 | Turkish store banner with the office building, two characters, and the title Kayıp Eşya Bürosu. | Hero alternative (TR), Download CTA, OG/Social Share (TR) |
| `assets/branding/feature-graphic-en.png` | 1024×500 | English store banner with the office building, two characters, and the title Lost & Found Desk. | Hero alternative (EN), Download CTA, OG/Social Share (EN) |
| `assets/screenshots/tr/01-title.webp` | 1080×1920 | TR: Title screen showing the striped-awning lost-and-found office and main menu. | Hero, Download CTA |
| `assets/screenshots/tr/02-map-shifts.webp` | 1080×1920 | TR: Chapter map with the Chapter 1 panel open, showing its three shifts. | Gameplay Walkthrough, Chapter section |
| `assets/screenshots/tr/03-gameplay.webp` | 1080×1920 | TR: Chapter 1 gameplay: a visitor describes a lost ID card above a shelf of items, with Ask, Give, and Not Here buttons. | Hero, Gameplay Walkthrough |
| `assets/screenshots/tr/04-summary-badge.webp` | 1080×1920 | TR: End-of-shift summary for a three-star perfect shift, with the office seal. | Feature Cards, Gameplay Walkthrough |
| `assets/screenshots/tr/05-album-shop.webp` | 1080×1920 | TR: Office decoration shop with an office preview, owned potted plant, old radio, and cat bed. Despite the filename, this is Office Decor. | Feature Cards, Collection section |
| `assets/screenshots/en/01-title.webp` | 1080×1920 | EN: Title screen showing the striped-awning lost-and-found office and main menu. | Hero, Download CTA |
| `assets/screenshots/en/02-map-shifts.webp` | 1080×1920 | EN: Chapter map with the Chapter 1 panel open, showing its three shifts. | Gameplay Walkthrough, Chapter section |
| `assets/screenshots/en/03-gameplay.webp` | 1080×1920 | EN: Chapter 1 gameplay: a visitor describes a lost ID card above a shelf of items, with Ask, Give, and Not Here buttons. | Hero, Gameplay Walkthrough |
| `assets/screenshots/en/04-summary-badge.webp` | 1080×1920 | EN: End-of-shift summary for a three-star perfect shift, with the office seal. | Feature Cards, Gameplay Walkthrough |
| `assets/screenshots/en/05-album-shop.webp` | 1080×1920 | EN: Office decoration shop with an office preview, owned potted plant, old radio, and cat bed. Despite the filename, this is Office Decor. | Feature Cards, Collection section |
| `assets/screenshots/tr/06-gameplay-v3.png` | 603×1311 | TR: Current Chapter 1 gameplay on iPhone 16 Pro (402×874 pt). Deniz describes a lost blue teddy bear; the temporary note has disappeared, and six stable shelf cubbies fill the area above the bottom safe area. | Hero and Gameplay Walkthrough (TR); preferred over tr/03-gameplay.webp |
| `assets/screenshots/tr/07-endless-draft-synergies.png` | 402×874 | TR: Endless Shift three-card draft on iPhone 16 Pro. VIP Hatırı, İkili Yüzleşme, and Çay Molası are offered; the last two show labels for the Başdedektif and Sakin Göz synergies. | Modes and new-features section (TR) |
| `assets/screenshots/en/06-home-mail.png` | 402×874 | EN: Home screen on iPhone 16 Pro with the Lost & Found Desk office, the Mail badge for thank-you letters, and the TR/EN language switch. | Hero and new-features section (EN) |
| `assets/screenshots/en/07-album-sets.png` | 360×640 | EN: Album → Sets on a compact 360×640 Android screen. Ferry Pier is 1/5, with silhouettes, an availability hint, and a fixed reward; Tea Corner below is 5/5. | Collection and new-features section (EN) |
| `assets/characters/nermin.webp` | 768×768 | Auntie Nermin smiling, with dark hair in a bun and a burgundy cardigan. | Hero, Character Carousel |
| `assets/characters/ahmet.webp` | 768×768 | Ahmet smiling in a brown flat cap and green jacket, holding a sesame simit. | Hero, Character Carousel |
| `assets/characters/kemal.webp` | 768×768 | Mr. Kemal, gray-haired with round glasses and a mustache, wearing a navy blazer. | Character Carousel |
| `assets/characters/riza.webp` | 768×768 | Master Rıza smiling in an orange work shirt. | Character Carousel |
| `assets/characters/cem.webp` | 768×768 | Cem in a teal work jacket. | Character Carousel |
| `assets/characters/hasan.webp` | 768×768 | Uncle Hasan, gray-haired and bearded, in a green shirt. | Character Carousel |
| `assets/characters/hatice.webp` | 768×768 | Auntie Hatice smiling, wearing a green floral headscarf and a light green cardigan. | Character Carousel |
| `assets/characters/can.webp` | 768×768 | Can, a smiling boy with dark hair and a blue T-shirt. | Character Carousel |
| `assets/characters/t_emma.webp` | 768×768 | Tourist Emma smiling in a straw sun hat and yellow top. | Character Carousel, Chapter 10 |
| `assets/characters/t_marco.webp` | 768×768 | Tourist Marco smiling in a rust-colored shirt, with a camera around his neck. | Character Carousel, Chapter 10 |
| `assets/items/semsiye.webp` | 512×512 | Clay item sprite: red umbrella with a duck-head handle (TR: şemsiye). | Hero, Item Gallery |
| `assets/items/cuzdan.webp` | 512×512 | Clay item sprite: brown wallet with metal corners (TR: cüzdan). | Character Carousel, Item Gallery |
| `assets/items/atki.webp` | 512×512 | Clay item sprite: navy scarf with tassels (TR: atkı). | Character Carousel, Item Gallery |
| `assets/items/mektup.webp` | 512×512 | Clay item sprite: cream envelope with a postage stamp (TR: mektup). | Character Carousel, Item Gallery |
| `assets/items/yelpaze.webp` | 512×512 | Clay item sprite: red fan decorated with roses (TR: yelpaze). | Character Carousel, Item Gallery |
| `assets/items/nazarlik.webp` | 512×512 | Clay item sprite: blue evil-eye charm with beads (TR: nazarlık). | Hero, Item Gallery |
| `assets/items/tespih.webp` | 512×512 | Clay item sprite: brown prayer beads (TR: tespih). | Item Gallery |
| `assets/items/caybardagi.webp` | 512×512 | Clay item sprite: full glass of steaming tea (TR: çay bardağı). | Hero, Item Gallery |
| `assets/items/simit.webp` | 512×512 | Clay item sprite: sesame simit (TR: simit). | Item Gallery |
| `assets/items/termos.webp` | 512×512 | Clay item sprite: green thermos with a handle (TR: termos). | Item Gallery |
| `assets/items/gozluk.webp` | 512×512 | Clay item sprite: brown glasses (TR: gözlük). | Item Gallery |
| `assets/items/anahtar.webp` | 512×512 | Clay item sprite: key with a yellow head (TR: anahtar). | Item Gallery |
| `assets/items/foto.webp` | 512×512 | Clay item sprite: orange camera (TR: fotoğraf makinesi). | Item Gallery |
| `assets/items/mendil.webp` | 512×512 | Clay item sprite: cream handkerchief with embroidered flowers (TR: mendil). | Item Gallery |
| `assets/items/radyocik.webp` | 512×512 | Clay item sprite: blue pocket radio (TR: cep radyo). | Item Gallery |
| `assets/items/saksi.webp` | 512×512 | Clay item sprite: orange flowerpot filled with soil (TR: saksı). | Item Gallery |
| `assets/backgrounds/office-day.webp` | 780×800 | Warm daytime office with sunlight from the left window. | Hero, Chapter 1 |
| `assets/backgrounds/office-day-back.webp` | 780×800 | Daytime office background layer without the counter. | Hero layered composition (bottom layer) |
| `assets/backgrounds/office-day-front.webp` | 780×800 | Transparent daytime foreground layer containing the counter and foreground objects. | Hero layered composition (top layer, above characters) |
| `assets/backgrounds/office-rainy.webp` | 780×800 | Dim gray office during rain. | Chapter 2, Chapter 7 |
| `assets/backgrounds/office-market.webp` | 780×800 | Office with a patterned market cloth and a fruit basket on the counter. | Chapter 3, Chapter 11 |
| `assets/backgrounds/office-school.webp` | 780×800 | Office with an open book and a small toy on the counter. | Chapter 4 |
| `assets/backgrounds/office-night.webp` | 780×800 | Dark winter night office lit by the desk lamp. | Chapter 5, Feature Cards |
| `assets/backgrounds/office-workshop.webp` | 780×800 | Office with repair tools, wood shavings, and a red toolbox. | Chapter 8 |
| `assets/backgrounds/office-park.webp` | 780×800 | Office with a flower basket on the counter and greenery outside. | Chapter 9 |
| `assets/backgrounds/office-tourist.webp` | 780×800 | Sunny office with postcards and a travel suitcase. | Chapter 10 |
| `assets/backgrounds/office-festival.webp` | 780×800 | Office decorated with colorful lanterns and festival bunting. | Chapter 12, Download CTA |
| `assets/badges/keb_ach_st_first_shift.webp` | 256×256 | Achievement badge **İlk Mesai / First Shift**: stamp on orange. | Feature Cards, badge gallery |
| `assets/badges/keb_ach_st_half_town.webp` | 256×256 | Achievement badge **Kasabanın Yarısı / Halfway Home**: houses on blue. | Badge gallery |
| `assets/badges/keb_ach_st_festival_finale.webp` | 256×256 | Achievement badge **Festival Finali / Festival Finale**: bunting and lantern on purple. | Badge gallery |
| `assets/badges/keb_ach_st_arcs_all.webp` | 256×256 | Achievement badge **Mahallenin Hikâyesi / Neighborhood Stories**: open book under houses on green. | Badge gallery |
| `assets/badges/keb_ach_st_three_star_all.webp` | 256×256 | Achievement badge **Yıldızlı Büro / Star Office**: crown on yellow. | Badge gallery |
| `assets/badges/keb_ach_dt_good_ask.webp` | 256×256 | Achievement badge **Yerinde Soru / Good Question**: magnifying glass on red. | Badge gallery |
| `assets/badges/keb_ach_dt_good_ask_25.webp` | 256×256 | Achievement badge **Dikkatli Kulak / Careful Ear**: ear on pink. | Badge gallery |
| `assets/badges/keb_ach_dt_trickster_10.webp` | 256×256 | Achievement badge **Düzenbaz Avcısı / Trickster Catcher**: shield with a check mark on purple. | Badge gallery |
| `assets/badges/keb_ach_dt_dual_clean.webp` | 256×256 | Achievement badge **Gerçek Sahibi / Rightful Owner**: scales on orange. | Badge gallery |
| `assets/badges/keb_ach_dt_fever3.webp` | 256×256 | Achievement badge **Efsane Seri / Legendary Streak**: flame on red. | Badge gallery |
| `assets/badges/keb_ach_dt_perfect_shift.webp` | 256×256 | Achievement badge **Kusursuz Mesai / Perfect Shift**: star on yellow. | Feature Cards, badge gallery |
| `assets/badges/keb_ach_dt_honest_missing.webp` | 256×256 | Achievement badge **Dürüst Cevap / Honest Answer**: speech bubble with a check mark on teal. | Badge gallery |
| `assets/badges/keb_ach_dy_first_daily.webp` | 256×256 | Achievement badge **Bugünün Vardiyası / Today's Shift**: ticket on orange. | Badge gallery |
| `assets/badges/keb_ach_dy_streak_7.webp` | 256×256 | Achievement badge **Bir Haftalık Düzen / One Good Week**: calendar on green. | Badge gallery |
| `assets/badges/keb_ach_dy_streak_30.webp` | 256×256 | Achievement badge **Ayın Memuru / Clerk of the Month**: stopwatch on blue. | Badge gallery |
| `assets/badges/keb_ach_dy_perfect_10.webp` | 256×256 | Achievement badge **On Kusursuz Gün / Ten Perfect Days**: sun on yellow. | Badge gallery |
| `assets/badges/keb_ach_al_album_half.webp` | 256×256 | Achievement badge **Yarım Albüm / Half the Album**: open book on red. | Badge gallery |
| `assets/badges/keb_ach_al_album_full.webp` | 256×256 | Achievement badge **Tam Albüm / Full Album**: open book on blue. | Badge gallery |
| `assets/badges/keb_ach_al_decor_first.webp` | 256×256 | Achievement badge **İlk Süs / First Decoration**: potted plant on green. | Badge gallery |
| `assets/badges/keb_ach_al_decor_all.webp` | 256×256 | Achievement badge **Sıcacık Büro / Cozy Office**: house on green. | Badge gallery |
| `assets/badges/keb_ach_en_round_10.webp` | 256×256 | Achievement badge **Onuncu Tur / Tenth Round**: infinity symbol on navy. | Badge gallery |
| `assets/badges/keb_ach_en_round_20.webp` | 256×256 | Achievement badge **Gece Nöbeti / Night Watch**: crescent moon on navy. | Badge gallery |
| `assets/badges/keb_ach_en_modifiers_all.webp` | 256×256 | Achievement badge **Her Havaya Hazır / Ready for Any Weather**: umbrella and sun on orange. | Badge gallery |
| `assets/badges/keb_ach_en_hard_clean.webp` | 256×256 | Achievement badge **Hızlı Tezgâh, Temiz İş / Quick Counter, Clean Work**: hourglass on teal. | Badge gallery |

The feature graphics are 1024×500. If a social platform requires exactly 1200×630, place the original on a cream canvas rather than stretching it.
