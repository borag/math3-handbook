---
title: Özet
source: content/F1-proofs/03-proofs/summary.md
source_hash: "ee3b5f1d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İspat, sonlu bir önerme zinciridir. Her önerme bir aksiyom, bir tanım, daha önce ispatlanmış bir teorem ya da bir hipotezdir. Ya da daha önceki önermelerden bir mantık kuralıyla çıkar (@def:proof). Örnekler bir ispat değildir.
- Bir $n$ tam sayısı, bir $k$ tam sayısı için $n = 2k$ ise çifttir, $n = 2k + 1$ ise tektir (@def:even, @def:odd). Her tam sayı ya çifttir ya tektir ve hiçbir tam sayı ikisi birden değildir (@prop:even-or-odd).
- “$P$ ise $Q$” önermesinin doğrudan ispatı $P$'yi varsayar, tanımları açar ve $Q$'ya ulaşır. İki tek tam sayının toplamı çifttir (@prop:sum-of-odds-even), çarpımları ise tektir (@prop:pf-odd-product).
- Karşıt tersle ispat, “$Q$ değilse $P$ değildir” önermesini ispatlar. Bu yöntem, $n^2$'nin yalnızca $n$ çift olduğunda çift olduğunu gösterir (@prop:square-even-iff).
- Çelişkiyle ispat, önermenin değillemesini varsayar ve yanlış bir önermeye ulaşır. Bu yöntem, hiçbir rasyonel sayının karesinin 2 olmadığını ve dolayısıyla $\sqrt2$'nin irrasyonel olduğunu gösterir (@thm:no-rational-square-two).
- Durumlara ayırarak ispat, hükmü her durumda ispatlar ve durumlar bütün olasılıkları kapsamalıdır. Tüketme yoluyla ispat, sonlu sayıda durumu tek tek kontrol eder.
- Tek bir karşı örnek, “her ... için” biçimindeki bir önermeyi çürütür. Karşı örnek hipotezi sağlamalı ve hükmü sağlamamalıdır. $n^2 + n + 41$ formülü, $n$ için 0'dan 39'a kadar asal sayılar verir ve $n = 40$ için bozulur.
- Lean'de `intro` keyfî bir nesneyi ya da bir hipotezi alır, `rcases` bir tanık çıkarır ya da durumlara ayırır, `exact` bir hedefi kapatır, `apply` bir teoremi kullanır ve `by_contra` çelişkiyle ispatı başlatır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Q}$ | rasyonel sayılar | @sec:proof-by-contradiction |
