---
title: math3-lean'in düzeni
source: content/F4-formal-mathematics/11-math3-lean/01-m3l-layout.md
source_hash: "3b48befd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`tamnd/math3-lean` deposu, adı `Math3` olan tek bir Lake paketidir [@math3lean2026]. Bu bölüm, kitabın bu basımının sabitlediği commit'i kullanır: v0.2.8 etiketi, Lean ve Mathlib v4.36.0 ile. Bu commit'te paketin kitaba bağlı 1398 bildirimi vardır.

## Kütüphaneler

Bir Lake paketi dosyalarını kütüphanelere böler. `lakefile.toml` dosyası bunları sıralar. İşte A1 kütüphanesi ve alıştırmaların kütüphanesiyle birlikte başlangıcı.

```toml
name = "Math3"
version = "0.2.0"
defaultTargets = ["Math3Core", "F1", "A1", "A2", "N1", "N2", "D1", "P1", "S1", "S11", "S23"]

[leanOptions]
autoImplicit = false
relaxedAutoImplicit = false

[[require]]
name = "mathlib"
git = "https://github.com/leanprover-community/mathlib4"
rev = "v4.36.0"

[[lean_lib]]
name = "A1"
roots = ["Math3.A1"]
globs = ["Math3.A1.*"]

[[lean_lib]]
name = "Exercises"
roots = ["Math3.Exercises"]
globs = ["Math3.Exercises.*"]
```

Düzen birkaç kuralı izler.

- Lean içeren her cilt tek bir kütüphanedir ve adı cildin kodudur. Dosyaları `Math3/<code>/` altındadır, her bölüm için bir dosya, örneğin `Math3/A1/Ch06LinearMaps.lean`. Bildirimleri `Math3.<code>` ad alanındadır, örneğin `Math3.A1.Orthogonal`.
- `Math3Core` kütüphanesi iki ya da daha fazla cildin ihtiyaç duyduğu şeyleri tutar, tek bir cildin matematiğinden hiçbir şey tutmaz. Sabitlenmiş commit'te Kısım 11.2'deki `book` özniteliğini tutar. Core yalnızca Lean ve Mathlib'i içe aktarır.
- `Exercises` kütüphanesi kitabın alıştırmalarını Lean'de tutar, her biri `sorry` içeren bir taslakla. `Solutions` kütüphanesi bunların her biri için bir ispat tutar. Başka hiçbir kütüphane bu ikisini içe aktarmaz.
- `Math3Test` kütüphanesi testleri tutar ve üç program (`bookexport`, `checkaxioms` ve `checkimports`) Kısım 11.3'teki denetimleri yapar.

`autoImplicit = false` seçeneği, Lean'in dosyanın bildirmediği bir değişkeni reddetmesini sağlar. Bu kitabın Lean listeleri aynı seçenekle çalışır.

## Ciltlerin çizgesi

Bir cilt yalnızca ihtiyaç duyduğu ciltleri içe aktarabilir. Bunların hangileri olduğunu `volumes.json` dosyası söyler. Her cilt, serinin yol haritasındaki gibi, ön koşullarını `requires` alanında adlandırır.

```json
{ "code": "A2", "title": "Advanced Linear Algebra", "level": "undergraduate", "year": 1, "requires": ["A1", "N1"] },
{ "code": "P1", "title": "Probability", "level": "undergraduate", "year": 1, "requires": ["N1", "D1"] },
```

P1'in bir dosyası N1 ve D1 modüllerini, ayrıca N1 ve D1'in gerektirdiği F1 modüllerini içe aktarabilir. A1 modüllerini içe aktaramaz. @fig:m3l-libraries içindeki resim çizgeyi sabitlenmiş commit'te çizer. Bu, Kısım 5.3'teki içe aktarma çizgesidir; dosyalar yerine ciltler düzeyindedir.

::: figure fig:m3l-libraries {fig=f4-m3l-libraries width=1.0}
math3-lean'in sabitlenmiş commit'teki kütüphaneleri. Bir ok, bir ciltten `volumes.json` içinde gerektirdiği her cilde gider. Her cilt Core'u içe aktarır ve Core yalnızca Lean ve Mathlib'i içe aktarır. Exercises ciltleri içe aktarır ve Solutions Exercises'ı içe aktarır. Kesikli kutu bu cilttir: `volumes.json` içindeki girdisi F1 ve A1'i gerektirecek, ama sabitlenmiş commit'te henüz kütüphanesi yoktur.
:::

Bu cildin, F4'ün, sabitlenmiş commit'te kütüphanesi yoktur. Tanımları Lean'in kendisi hakkındadır ve bağlar yerine gerekçeler taşır (Kısım 11.5).

::: check chk:m3l-layout
1. N1, Bölüm 3'teki bir teoremin Lean biçimini hangi dosyada ve hangi ad alanında beklersiniz?
2. N2'nin bir dosyası F1'in bir modülünü içe aktarabilir mi? @fig:m3l-libraries içindeki resmi kullanın.
3. Hiçbir ana kütüphane neden `Exercises` kütüphanesini içe aktarmaz?
:::
