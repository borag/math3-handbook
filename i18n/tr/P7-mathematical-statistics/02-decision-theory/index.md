---
title: "Karar teorisi: risk, kabul edilebilirlik, Bayes kuralları ve minimaks kurallar"
source: content/P7-mathematical-statistics/02-decision-theory/index.md
source_hash: "f5d2336b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tura gelme olasılığı $p$ bilinmeyen bir madenî para on atışta $X$ kez tura gösteriyor. $p$'nin alışılmış kestirimi $X/10$'dur. Bir başkası $(X + 1.58)/13.16$'dır; bu, turaların payını $\frac12$'ye doğru çeker. @fig:dcsn-two-risks ikisinin hata kareler ortalamasını gösteriyor. Hiçbir eğri bütün $p$ değerleri için ötekinin altında kalmaz. Öyleyse hangi kestirim daha iyidir?

::: figure fig:dcsn-two-risks {fig=p7-dcsn-two-risks width=0.8}
On atıştan sonra $p$ tura olasılığının iki kestiriminin hata kareler ortalamaları. Eğri $X/10$'a aittir. En büyük değeri $0.025$'tir. $0.01443$ yüksekliğindeki yatay doğru $(X + \frac12 \sqrt{10})/(10 + \sqrt{10})$'a aittir. İkisi $p = 0.1749$ ve $p = 0.8251$ için eşittir (noktalar).
:::

Bu bölüm “en iyi” sözüne üç anlam verir. Kabul edilebilir bir kural için, her yerde en az onun kadar iyi olup bir yerde ondan daha iyi olan başka bir kural yoktur. Bir Bayes kuralının ortalama hatası, parametrenin verilmiş bir önsel dağılımı için en küçüktür. Bir minimaks kuralın ise en büyük hatası en küçüktür.

Bölümde bir sürpriz de var. Üç ya da daha çok normal değişkenin ortalamaları için, toplam kare hata sayılıyorsa, gözlemlerin kendileri kabul edilebilir bir kestirim değildir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kestirimin ya da bir testin riskini hesaplamak ve onu yeterli bir istatistikle iyileştirmek;
- sonsal dağılımdan bir Bayes kuralı bulmak ve onun ne zaman kabul edilebilir olduğunu söylemek;
- bir kuralın minimaks ya da kabul edilebilir olduğunu önsellerle ispatlamak;
- bir büzme kuralının riskini Stein özdeşliğiyle hesaplamak ve böyle bir kuralı veriler üzerinde kullanmak;
- iki dağılım arasındaki bir testin risk kümesini çizmek ve ondan bir minimaks kural okumak;
- bir konum parametresinin en iyi eşdeğişken kestiricisini bulmak;
- en elverişsiz bir önseli tekrarlanan bir oyunla, hata için bir sınırla birlikte hesaplamak.

## Ön koşullar

Bölüm 1: @def:smod-sufficient, @prop:smod-simulate, @lem:smod-regular-vector. P2: @def:conj-bayes-estimator, @thm:conj-beta-binomial, @thm:conj-normal-normal, @prop:conj-posterior-median, @prop:nlm-noncentral-mean. P1: @lem:lln-hoeffding-lemma. P3: @thm:cexp-disintegration, @prop:cexp-best-predictor. N6: @thm:fub-tonelli, @thm:fub-fubini, @thm:mct-dominated, @thm:ldiff-ftc. N7: @thm:hahn-separation-open. N2: @thm:bolzano-weierstrass-rn.

Bu bölümde $\pi$ bir önsel dağılımdır; bir yoğunluk formülünde argümansız yazılan $\pi$ ise $3.14159\ldots$ sayısıdır. Normal bir ortalamanın boyutu $d$'dir. $\mathbf{1}_d$ birim matristir ve $\varphi_0$, $N(0, 1)$'in yoğunluğudur. Bir vektörün uzunluğu $\lvert x \rvert$'tir.

Programlar `examples/P7/risk/` klasöründedir.
