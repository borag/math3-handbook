---
title: "Bağlantı: doğrusal sistem"
source: content/N9-partial-differential-equations/03-laplace-equation/10-plp-link-c1.md
source_hash: "b2f44d42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir önceki kısmın gevşetmesini C1 cildinin yinelemeli yöntemleriyle karşılaştırır.

## C1'de beş noktalı denklemler {#sec:plp-c1-link link=C1}

C1 aynı denklemleri, $0$ sınır değerleriyle, bir doğrusal sistem olarak ele alır (@eq:itm-five-point). Onu $h^2$ ile çarpıp $Ax = b$ olarak yazıyoruz. O zaman $A$'nın köşegeninde $4$, her komşu çifti için $-1$ vardır; $b$ ise $h^2 f(P)$ sayılarını ve $P$'nin yanındaki sınır değerlerini tutar. $\omega = 1$ ile gevşetme Gauss-Seidel yöntemidir (@def:itm-gauss-seidel), genel bir çarpanla ise ardışık aşırı gevşetmedir (@def:itm-sor). @prop:plp-relax, her simetrik pozitif tanımlı matris için geçerli olan @thm:itm-ostrowski-reich teoreminin bir durumudur. O zaman $J$ enerjimiz, $\frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ artı yalnızca $g$'ye bağlı bir sabittir.

C1 hızı da bulur. Her tarama hatayı yaklaşık olarak bir matrisin $\rho$ spektral yarıçapıyla çarpar. @prop:itm-model-rates gereğince $\omega = 1$ için $\rho = \cos^2(\pi/N)$'dir. Young'ın bir sonucu [@young1954] olan @prop:itm-optimal-omega gereğince en iyi çarpan ve onun spektral yarıçapı şunlardır:
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sin(\pi/N)} , \qquad \rho = \omega_{\mathrm{opt}} - 1 . $$
$N = 32$ için bu, $\omega = 1$ ile $\rho = 0.9904$ verir. En iyi çarpan $1.8215$'tir ve onunla $\rho = 0.8215$'tir. Hatayı $10$'a bölmek, $\omega = 1$ ile yaklaşık $239$, en iyi çarpanla yaklaşık $12$ tarama ister. Aradaki açıklık $N$ ile büyür: tarama sayıları $N^2$ gibi ve $N$ gibi büyür.

::: check chk:plp-c1-link
1. $N = 100$ için $\omega_{\mathrm{opt}}$'u hesaplayın. Yaklaşık kaç tarama hatayı $10$'a böler?
2. Maksimum ilkesi $|E| \le \frac{\tau}{8}$ verir. Bu, $A$ matrisi hakkında hangi ifadeyi dile getirir?
:::
