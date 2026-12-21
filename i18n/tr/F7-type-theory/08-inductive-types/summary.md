---
title: Özet
source: content/F7-type-theory/08-inductive-types/summary.md
source_hash: "3cf9fd25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- T sistemi, basit tipli hesaba sayıları ve her tipte bir $R_A$ özyineleyicisini ekler (@def:indt-system-t, @fig:indt-system-t). Terimleri güçlü normalleşendir (@thm:indt-system-t-sn) ve Peano aritmetiğinin tam olduğunu ispatladığı fonksiyonları tanımlar (@thm:indt-system-t-pa).
- Bir bildirim; oluşum, giriş, eleme ve hesaplama kurallarını verir (@def:indt-declaration, @fig:indt-opening). Özyineleyicinin her kurucu için bir küçük öncülü, her özyinelemeli argüman için bir hipotezi ve değere bağlı olabilen bir motifi vardır (@def:indt-recursor, @fig:indt-recursor). ι-kuralları tipi korur (@thm:indt-recursor-type). Her özyinelemeli argümanın tipi $T\,\vec{p}$ olduğunda, $n$ kurucudan oluşan bir değer $n$ ι-adımı alır (@prop:indt-iota, @fig:indt-iota). `Prop` içine giden özyineleyici ise tümevarımdır (@prop:indt-induction).
- Negatif bir kurucu, normal biçimi olmayan bir terim verir. `Prop` içinde ise `False` ispatı verir (@thm:indt-negative, @fig:indt-negative). Bu yüzden bildirimler kesin pozitif olmalıdır (@def:indt-positive).
- W-tipleri, iyi temelli ağaçların tipleridir (@def:indt-w-type, @fig:indt-w-tree). Fonksiyon genişlemesi farkıyla ℕ'yi, listeleri ve ağaçları içerirler (@prop:indt-nat-w) ve başlangıç cebirleridir (@thm:indt-w-initial).
- Ailelerin, kurucuların belirlediği indisleri vardır (@def:indt-family, @fig:indt-families). Yapılar, izdüşümleri özyineleyiciden gelen tek kuruculu tiplerdir (@prop:indt-projection).
- Lean, yapısal özyinelemeyi `brecOn` ile derler (@prop:indt-compile, @fig:indt-compile). İyi temelli özyinelemeyi ise `Acc` ve `WellFounded.fix` ile derler; bunun denklemi bir teoremdir (@prop:indt-acc, @fig:indt-acc).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R_A$ | T sisteminin $A$ tipindeki özyineleyicisi | @sec:indt-system-t |
| $\underline{k}$ | T sisteminde $k$'nin sayı terimi | @sec:indt-system-t |
| $T.\mathrm{rec}$ | bir $T$ tümevarımsal tipinin özyineleyicisi | @sec:indt-recursor |
| $M_c$ | bir $c$ kurucusunun küçük öncülü | @sec:indt-recursor |
| $\mathrm{W}_{a : A}\,B\,a$ | $A$ etiketlerinden ve $B$ dallarından oluşan W-tipi | @sec:indt-w-types |
| $\mathrm{sup}\,a\,f$ | $a$ etiketli bir W-ağacının düğümü | @sec:indt-w-types |
| $b_l$ | $l$'nin kuyruklarındaki değerlerin tablosu | @sec:indt-compile |
