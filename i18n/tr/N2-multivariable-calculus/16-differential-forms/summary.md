---
title: Özet
source: content/N2-multivariable-calculus/16-differential-forms/summary.md
source_hash: "607d69f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bu cildin dört teoremi, yani eğrisel integraller için analizin temel teoremi, Green teoremi, Stokes teoremi ve Gauss teoremi, tek bir biçime sahiptir: $\int_{\partial M} \omega = \int_M d\omega$ (@eq:df-stokes-general).
- $U$ açık kümesi üzerindeki bir 1-form, her noktada vektörler üzerinde doğrusal bir fonksiyon verir: $\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$ (@def:differential-1-form). Bir fonksiyonun diferansiyeli $df = \sum_i \partial_i f \, dx_i$ 1-formudur. Bir 1-formun bir eğri boyunca integrali @eq:df-line-integral ile alınır ve $\int_{\boldsymbol{\gamma}} df = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$ olur.
- $k$-form, artan $I$ listeleri üzerinden alınan $\sum_I a_I \, dx_I$ toplamıdır (@def:k-form). $dx_I$ formunun $k$ vektör üzerindeki değeri bir $k \times k$ determinanttır, yani işaretli bir hacimdir (@eq:df-dx-list). Kama çarpımı çift doğrusal ve birleşmelidir. İki 1-formun yeri değişince işaret değiştirir, bu yüzden bir 1-form $\alpha$ için $\alpha \wedge \alpha = 0$ olur (@prop:df-wedge-rules).
- Dış türev $d(a \, dx_I) = da \wedge dx_I$ ile tanımlanır (@def:exterior-derivative). Uzayda gradyanı, rotasyoneli ve diverjansı verir (@eq:df-grad-curl-div). Dış türev, @eq:df-d-product çarpım kuralını ve $d(d\omega) = 0$ eşitliğini (@thm:d-squared-zero) sağlar. Bu eşitlik $\operatorname{curl} \nabla f = \mathbf{0}$ ve $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ sonuçlarını içerir.
- Bir form, $d\omega = 0$ ise kapalı, $\omega = d\eta$ ise tamdır (@def:closed-form, @def:exact-form). Her tam form kapalıdır.
- $\boldsymbol{\varphi}^{*} \omega$ geri çekmesi, katsayılarda $\boldsymbol{\varphi}$'yi ve $dy_i$ yerine $d\varphi_i$'yi koyar (@def:pullback-form). Kama çarpımıyla ve $d$ ile değişmelidir (@thm:pullback-commutes-d). En yüksek dereceli formlarda Jacobi determinantıyla çarpar (@eq:df-pullback-det). Bu, değişken değiştirme formülünü formların diliyle verir (@eq:df-cov-forms).
- Tekil bir $k$-küp, $[0, 1]^k$ üzerinde tanımlı pürüzsüz bir $c$ dönüşümüdür ve $\int_c \omega = \int_{[0,1]^k} c^{*} \omega$ olur (@def:singular-cube, @def:integral-form-cube). $\partial c$ sınırı, $2k$ yüzün $(-1)^{i + \alpha}$ işaretleriyle oluşan zinciridir (@eq:df-cube-boundary).
- Küp zincirleri için Stokes teoremi: $\int_{\partial c} \omega = \int_c d\omega$ (@thm:stokes-cube). İspat yalnızca Fubini teoremini, analizin temel teoremini ve geri çekmeyi kullanır.
- Poincaré lemması: yıldız biçimli bir açık küme üzerinde her kapalı form tamdır. Koni operatörü $K$, $d\eta = \omega$ olan bir $\eta$ formu verir (@thm:poincare-lemma-forms, @eq:df-homotopy-formula). Delikli kümelerde lemma bozulur: delinmiş düzlemdeki $d\theta$ açı formu ve delinmiş uzaydaki ters kare alanının akı formu kapalıdır ama tam değildir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $dx_{i}$ | bir vektörü $i$. koordinatına götüren 1-form, yani $dx_i$; artan bir $I$ listesi için $dx_I$, $I$ içindeki $i$ değerleri için $dx_i$ formlarının kama çarpımıdır | @sec:df-one-forms |
| $\alpha \wedge \beta$ | iki diferansiyel formun kama çarpımı | @sec:df-k-forms |
| $d\omega$ | bir $\omega$ diferansiyel formunun dış türevi | @sec:df-exterior-derivative |
| $\boldsymbol{\varphi}^{*} \omega$ | bir $\omega$ diferansiyel formunun bir $\boldsymbol{\varphi}$ pürüzsüz dönüşümüyle geri çekmesi | @sec:df-pullback |
| $\partial A$ | bir $A$ tekil küpünün sınırı, yani yüzlerinin $(-1)^{i + \alpha}$ işaretleriyle oluşan zinciri | @sec:df-stokes-cubes |
