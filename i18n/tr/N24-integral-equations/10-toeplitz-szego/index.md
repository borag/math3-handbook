---
title: Toeplitz operatörleri ve Szegő'nün limit teoremi
source: content/N24-integral-equations/10-toeplitz-szego/index.md
source_hash: "e5a4be3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elemanları yalnızca satır ile sütunun farkına bağlı olan, $n$ boyutlu bir matris alın. Determinantı $n$ ile nasıl büyür? Böyle matrisler, rastgele bir sinyali geçmişinden öngördüğümüzde, bir fark denklemini çözdüğümüzde ve bir mıknatısın birbirinden uzak iki spininin birbirine nasıl bağlı olduğunu sorduğumuzda ortaya çıkar. Matris büyüktür, ama yalnızca bir sayı dizisi içerir.

::: figure fig:tplz-matrix {fig=n24-tplz-matrix width=0.85}
Solda: elemanları $a_{j-k}$ olan bir Toeplitz matrisi. Aynı renkler aynı sayılardır ve köşegene paralel doğrular üzerindedir. İndisi pozitif olan katsayılar köşegenin altındadır. Sağda: elemanları $a_{j+k+1}$ olan bir Hankel matrisi. Eşit sayıları $j + k = \text{sabit}$ doğruları üzerindedir.
:::

Dizi, birim çember üzerindeki bir $a$ fonksiyonunun, sembolün, Fourier katsayılarından oluşur. Gábor Szegő 1915'te $a$'nın geometrik ortalamasının, determinantların üstel büyümesini verdiğini gösterdi. 1952'de, fizikten gelen bir sorudan sonra, öndeki sabit çarpanı buldu. Cevap $\log a$'nın Fourier katsayılarını kullanır.

Bu bölüm iki teoremi de ispatlar. Matrisler sonsuz bir matrisin köşeleridir ve bu, holomorf fonksiyonların bir uzayı, Hardy uzayı, üzerindeki bir operatörün matrisidir. Böylece integral denklemleri, operatörlerin determinantları ve karmaşık fonksiyonlar burada buluşur. Birinci teorem, polinomlarla bir en küçük kareler problemidir. İkincisi, bir operatörün Bölüm 2 anlamında bir determinantıdır. İkisinin arasında operatörlerin kendilerini inceliyoruz: normlarını, çarpımlarını, spektrumlarını ve köşelerinin özdeğerlerini. Son kısım, sıfırları ve sıçramaları olan sembollerde ne olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Toeplitz matrisinin sembolünü bulmak ve determinantlarını bir programla hesaplamak;
- bir fonksiyonun Hardy uzayında olup olmadığına karar vermek ve mutlak değerinin logaritmasının integrallenebilir olduğu olgusunu kullanmak;
- bir Toeplitz operatörünün normunu hesaplamak ve spektrumu için sınırlar vermek;
- $T(ab) = T(a) T(b)$'nin hatasını iki Hankel operatörüyle yazmak ve kompakt olup olmadığına karar vermek;
- determinantların üstel büyümesini sembolün geometrik ortalamasından bulmak;
- büyük bir öz-eşlenik Toeplitz matrisinin özdeğerlerinin nasıl dağıldığını söylemek;
- $e^{-X} e^Y e^X e^{-Y}$'nin determinantını bir izden hesaplamak;
- $D_n / G^n$'nin limitini $\log a$'nın Fourier katsayılarından bulmak;
- sıfırı ya da sıçraması olan bir sembolü tanımak ve $n$'nin hangi kuvvetinin beklendiğini söylemek.

## Ön koşullar

Bölüm 2'den, birim operatör ile iki Hilbert-Schmidt operatörünün çarpımının toplamının determinantı ve bu çarpımın izi (@sec:fdet-trace-class, @prop:fdet-trace, @thm:fdet-trace-class-determinant) gerekir. Bölüm 3-9 gerekmez.

N8'den Parseval eşitliğiyle Fourier katsayıları (@thm:ltwo-riesz-fischer, @thm:ltwo-parseval-fejer), Fejér teoremi ve iyi çekirdekler (@prop:fejr-fejer-formula, @thm:fejr-fejer, @prop:fejr-poisson-good, @thm:fejr-good-kernel) ve mutlak yakınsak Fourier serileri (@thm:fser-absolute-convergence) gerekir. N5'ten kuvvet serileri ve holomorf bir fonksiyonun sıfırları için Jensen formülü (@thm:ent-jensen) gerekir.

N7'den kaydırma (@def:bop-shift, @prop:bop-shift-isometry), spektrum (@def:sptr-spectrum), kompakt operatörler (@prop:fred-ideal, @prop:fred-weak-to-norm), Hilbert eşitsizliği (@thm:bop-hilbert-inequality) ve Hilbert-Schmidt operatörleri (@def:cst-hilbert-schmidt) gerekir. N6'dan integraller için limit teoremleri (@thm:mct-monotone, @thm:mct-fatou, @thm:mct-dominated), Jensen eşitsizliği (@prop:lsp-jensen) ve hemen hemen her yerde yakınsayan alt diziler (@prop:lsp-riesz-subsequence) gerekir. N3'ten Neumann serisi (@prop:cmap-neumann) ve Weierstrass teoremi (@thm:sw-weierstrass) gerekir. A1'den özdeğerlerin toplamı olarak iz (@thm:trace-det-eigenvalues) gerekir.

İki alıştırmanın çözümleri üç teorem daha kullanır: N3'ten Arzelà ve Ascoli teoremi (@thm:asc-arzela-ascoli), N5'ten sinüs için çarpım (@thm:ent-sine-product) ve N8'den Plancherel teoremi (@thm:plch-plancherel).

Bu bölümde çemberin ölçüsü 1'dir, dolayısıyla çember üzerindeki bir integral bir ortalamadır. İç çarpımlar ikinci yerde doğrusaldır. Matrislerin satırları ve sütunları 0 sayısıyla başlar. $L^1$'deki iki fonksiyon, hemen hemen her yerde eşitse eşittir.
