---
title: Özet
source: content/P5-information-theory/05-source-coding/summary.md
source_hash: "da616214"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sonlu bir kod ancak ve ancak hiçbir kalan bir kod kelimesi değilse tek türlü çözülebilir (@thm:srcd-sardinas-patterson).
- Bir önek kodunun uzunlukları $\sum_x D^{-\ell_x} \le 1$ eşitsizliğini sağlar ve böyle her liste bir önek koduna aittir (@thm:srcd-kraft). Tek türlü çözülebilen bütün kodlar aynı eşitsizliği sağlar (@thm:srcd-mcmillan).
- Ortalama uzunluk en az $H_D(X)$'tir ve iki harfin olasılığı pozitifse $H_D(X) + 1$'den azıyla bir kod vardır (@thm:srcd-entropy-bound). Yanlış bir dağılımın maliyeti, bir bit farkıyla, ıraksamasıdır (@prop:srcd-wrong-law).
- Durağan bir kaynağın blokları için kodlar entropi oranına ulaşır (@cor:srcd-blocks).
- Hiçbir kod $2^{-c}$'nin üstünde bir olasılıkla $\log(1/p(x)) - c$'den daha kısa değildir (@thm:srcd-competitive).
- Huffman kodu en az olası $D$ harfi tekrar tekrar birleştirir ve ortalama uzunluğu en küçüktür (@thm:srcd-huffman). $D > 2$ için alfabe önce olasılığı 0 olan harflerle doldurulur.
- $[0, 1)$ içinde uzunluğu $p$ olan bir parça, $\lceil \log(1/p) \rceil + 1$ bitlik bir kelimenin aralığını içerir. Bu, Shannon-Fano-Elias kodunu (@thm:srcd-elias) ve bütün bir metnin aritmetik kodunu (@thm:srcd-arithmetic) verir.
- Sayımların toplamı en çok $T_0$ kalıyorsa $w$ bitlik tam sayılar harf başına en çok $\log \frac1{1 - T_0 \, 2^{1-w}}$ bit kaybettirir (@thm:srcd-finite-precision). Sol uç kesindir; bunun için bir elde, bir birler dizisi boyunca ilerler.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c(x)$, $\ell_x$ | $x$ harfinin kod kelimesi ve onun uzunluğu | @sec:srcd-codes |
| $D$ | basamakların sayısı | @sec:srcd-codes |
| $J(u)$ | $[0, 1)$ içinde basamakları $u$ kelimesiyle başlayan sayıların aralığı | @sec:srcd-kraft |
| $H_D(X)$ | $D$ tabanındaki entropi, $H(X)/\log D$'ye eşittir | @sec:srcd-bounds |
| $L$, $L_n$ | bir kodun ortalama uzunluğu ve $n$ harflik bloklar için bunun en küçüğü | @sec:srcd-bounds |
| $F(x)$, $I(x)$ | $x$'ten önceki olasılıkların toplamı ve $x$'in $[0, 1)$ içindeki parçası | @sec:srcd-elias |
| $w$, $A$ | yazmacın bit sayısı ve içindeki genişlik | @sec:srcd-precision |
| $c_a$, $C_a$, $T$ | $a$ harfinin sayımı, $a$'dan önceki sayımların toplamı ve bütün sayımların toplamı | @sec:srcd-precision |
