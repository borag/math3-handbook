---
title: "Yansız kestirim ve Cramér-Rao alt sınırı"
source: content/P7-mathematical-statistics/03-unbiased-estimation/index.md
source_hash: "b6e7f37e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir detektör on saniyede $36$ parçacık saydı ve her saniyede en az bir tane gördü. Sonraki saniyede hiç parçacık olmama olasılığı ne kadardır? Şimdiye kadar sessiz saniyelerin oranı $0$'dır. Hızı $3.6$ olan bir Poisson dağılımı $e^{-3.6} = 0.0273$ verir. Üçüncü bir kestirim olan $0.9^{36} = 0.0225$ yansızdır. @fig:unbi-silent-second, deney tekrarlanırsa üç kestirimin nasıl değiştiğini gösteriyor.

::: figure fig:unbi-silent-second {fig=p7-unbi-silent-second width=1.0 panels=2}
Sessiz bir saniyenin olasılığı $e^{-3.6}$'nın (kesikli çizgi) üç kestiriminin, hızı $3.6$ olan on Poisson sayımı için dağılımları. (a) Sessiz saniyelerin oranı. $0.758$ olasılıkla $0$'dır. (b) Sayımların toplamı $S$ için $e^{-S/10}$ (gri, içi boş noktalar) ve $0.9^S$ (siyah noktalar) kestirimleri.
:::

Bu bölüm en iyi yansız kestirimleri bulur ve bir varyansın en fazla ne kadar küçük olabileceğini sorar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- en iyi yansız kestiriciyi bulmak ya da böyle bir kestiricinin olmadığını göstermek;
- bir modeldeki ve bir istatistikteki bilgiyi hesaplamak;
- birden çok parametre için Cramér-Rao alt sınırını ispatlamak ve bir rahatsız edici parametrenin bedelini hesaplamak;
- bir varyansı türev kullanmadan, her kestiricinin hatasını ise bir önselle alttan sınırlamak;
- bir U-istatistiğinin varyansını hesaplamak;
- partiler arasındaki varyansı kestirmek.

## Ön koşullar

Bölüm 1: @eq:smod-counts, @thm:smod-factorization, @def:smod-exponential, @thm:smod-cumulants, @thm:smod-full-rank-complete, @eq:smod-power-family, @thm:smod-order-complete. Bölüm 2: @def:dcsn-risk, @lem:dcsn-jensen, @thm:dcsn-rao-blackwell, @sec:dcsn-computing. P2: @thm:pest-lehmann-scheffe, @thm:mle-cramer-rao, @thm:sdist-normal-sample, @thm:boot-jackknife-bias. P1: @thm:cauchy-schwarz-expectation. P3: @thm:cexp-properties. N6: @thm:fub-tonelli, @thm:fub-fubini, @thm:ldiff-ftc, @thm:lsp-projection. N1: @cor:ps-uniqueness. D1: @thm:hockey-stick.

Vektörler sütundur ve $a^{\mathsf T}$, $a$'nın devriğidir. Simetrik matrisler için $A \ge B$, $A - B$'nin pozitif yarı tanımlı olduğu anlamına gelir. Bir $\psi$ dönüşümünün kısmi türevlerinin matrisi $\dot\psi$'dir; $\psi$'nin her bileşenine bir satır karşılık gelir. Bu bölümde $\pi$, $3.14159\ldots$ sayısıdır ve önsel yoğunluk $w$ ile gösterilir.

Programlar `examples/P7/bounds/` klasöründedir.
