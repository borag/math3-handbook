---
title: Eşlenik gradyanlar ve Chebyshev sınırı
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/index.md
source_hash: "101fab1d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:cgm-opening, Bölüm 9'daki model problem üzerinde eşlenik gradyan yöntemini üç ızgara için gösteriyor. Her adımda hata, C1'deki $2\sigma^k$ sınırının altında kalır ve bir süre sonra sınırdan daha hızlı düşer. Bu bölüm, bu sınırın koşul sayısının verebileceği en iyi sınır olduğunu ispatlar ve yöntemin neden yine de sınırdan daha hızlı yakınsadığını açıklar.

::: figure fig:cgm-opening {fig=c3-cgm-opening width=0.85}
CG hatasının enerji normu, ilk değerine bölünmüş olarak, $m \times m$ ızgarasının 5 noktalı sisteminde $m = 15$, $31$ ve $63$ için (sürekli çizgi), @cor:cgm-kappa-bound içindeki $2/(\sigma^k + \sigma^{-k})$ sınırlarıyla birlikte (kesikli çizgi). Hatalar $10^{-6}$ değerine 42, 83 ve 166. adımlarda, $2\sigma^k$ sınırları ise 74, 148 ve 296. adımlarda ulaşır.
:::

C1, eşlenik gradyan yöntemini ilk hata sınırıyla birlikte vermişti ve A2, bu yöntemin hatayı enerji normunda en küçük yaptığını ispatlamıştı. Burada yöntemi Bölüm 10'daki Lanczos sürecinden türetiyoruz. Chebyshev min-max teoremini en iyi sabitiyle ve tek minimizörüyle ispatlıyoruz ve onu bir adım sayısına dönüştürüyoruz. Sonra sınırın görmediği şeylere bakıyoruz: aykırı değerler, kümeler, süperlineer evre ve yuvarlamanın etkisi. Son kısım, en küçük kareler problemlerini CGLS ve LSQR ile çözer. Programlar `examples/C3/cg/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- CG'yi Lanczos sürecinden ve bir $L D L^{\mathsf T}$ ayrışımından türetmek ve doğrultularının neden eşlenik olduğunu açıklamak;
- ölçeklenmiş Chebyshev polinomunun bir aralıkta min-max problemini çözdüğünü ispatlamak ve $2 / (\sigma^k + \sigma^{-k})$ sınırını türetmek;
- adım sayısını $\kappa$ değerinden öngörmek ve aykırı değerlerin ile kümelerin bunu nasıl değiştirdiğini söylemek;
- kayan noktalı aritmetikte CG'nin neden daha fazla adıma ihtiyaç duyduğunu açıklamak ve çalışma sırasında hatayı kestirmek;
- en küçük kareler problemlerini CGLS ve LSQR ile çözmek ve yakınsama hızlarını söylemek.

## Ön koşullar

C1'den: [[conjugate-gradient|eşlenik gradyan yöntemi]] ve onun polinom biçimi (@prop:itm-cg-polynomial, @cor:itm-cg-distinct, @thm:itm-cg-chebyshev), en dik iniş (@sec:itm-descent) ve Chebyshev polinomları (@def:bap-chebyshev-t, @eq:bap-chebyshev-outside). A2'den: [[krylov-subspace|Krylov alt uzayı]] ve CG'nin optimalliği (@def:nla-krylov-subspace, @thm:nla-cg-optimal). Bölüm 9'dan: model problem (@sec:cit-opening) ve Chebyshev hızlandırması (@thm:cit-chebyshev-semi). Bölüm 10'dan: [[lanczos-iteration|Lanczos süreci]] (@def:arn-lanczos), Ritz değerleri (@def:arn-ritz) ve Paige teoremi (@thm:arn-paige). Bölüm 5'ten: [[golub-kahan-bidiagonalization|Golub-Kahan iki köşegenleştirmesi]] (@thm:svdc-golub-kahan).
