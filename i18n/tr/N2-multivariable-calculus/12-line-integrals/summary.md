---
title: Özet
source: content/N2-multivariable-calculus/12-line-integrals/summary.md
source_hash: "57686dfa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde bir vektör alanı, her noktaya bir ok koyan $\mathbf{F} \colon U \to \mathbb{R}^n$ dönüşümüdür (@def:vector-field). Akış çizgisi, her anda hızı kendi konumundaki ok olan bir eğridir (@def:flow-line). Kütle çekimi merkezî bir alandır: merkeze doğru yönelir ve uzunluğu yalnızca uzaklığa bağlıdır (@ex:li-gravity).
- Bir eğri, sürekliyse ve bir bölüntünün her parçasında $C^1$ sınıfındaysa parçalı pürüzsüzdür (@def:piecewise-smooth-curve). Yay uzunluğuna göre eğrisel integral $\int_{\boldsymbol{\gamma}} f \, ds = \int_a^b f(\boldsymbol{\gamma}(t)) \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ ifadesidir (@def:line-integral-scalar). Bir çitin alanını ve bir telin kütlesini verir.
- Bir vektör alanının eğrisel integrali $\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_a^b \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$ ifadesidir (@def:line-integral-vector). $\mathbf{F}$ kuvvetinin eğri boyunca yaptığı iştir. $\mathbf{F}$'ye göre doğrusaldır ve eğrinin parçaları üzerinde toplanır (@prop:li-rules). Uçları aynı olan iki yol farklı değerler verebilir (@ex:li-two-paths). $ds$ ile $d\mathbf{r}$'yi karıştırmayın (@pit:li-ds-or-dr).
- Yönü koruyan bir parametre değişimi iki integrali de değiştirmez. Yönü ters çeviren bir değişim $\int \mathbf{F} \cdot d\mathbf{r}$ integralinin işaretini değiştirir, ama $\int f \, ds$ integralinin işaretini değiştirmez (@thm:line-integral-reparametrization). İzi aynı olan iki farklı eğri aynı değeri vermek zorunda değildir (@pit:li-not-reparametrization).
- Gradyan teoremi: $\int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$ (@thm:gradient-theorem). $g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ biçimindeki merkezî bir alan bir gradyandır (@prop:li-central). Potansiyeli olan bir kuvvet için kinetik enerji ile potansiyel enerjinin toplamı sabit kalır (@rem:li-energy).
- Bir alan, bir potansiyel fonksiyonunun gradyanıysa korunumludur (@def:conservative-field). Yol bağlantılı bir açık kümede bu, ancak ve ancak eğrisel integraller yalnızca uçlara bağlıysa ya da her kapalı eğri 0 veriyorsa geçerlidir (@thm:conservative-iff-path-independent). $C^1$ sınıfından korunumlu bir alan kapalıdır: $\partial F_i / \partial x_j = \partial F_j / \partial x_i$ (@prop:li-conservative-closed). Yıldız biçimli bir kümede kapalı bir alan korunumludur ve merkezden başlayan doğru parçaları boyunca alınan integral bir potansiyel verir (@thm:poincare-lemma).
- $\mathbf{A} = (-y, x) / (x^2 + y^2)$ açı alanı, delinmiş düzlemde kapalıdır, ama birim çember boyunca integrali $2\pi$'dir, bu yüzden korunumlu değildir (@prop:angle-form-not-exact). Kümede bir delik varsa kapalı bir alanın korunumlu olması gerekmez (@pit:li-closed-not-enough).
- $w(\boldsymbol{\gamma}, \mathbf{p}) = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \mathbf{A}_{\mathbf{p}} \cdot d\mathbf{r}$ dolanım sayısı, kapalı bir eğrinin $\mathbf{p}$ noktasının çevresinde kaç kez döndüğünü sayar (@def:winding-number). Bir tam sayıdır (@thm:winding-integer). Eğrinin yönü ters çevrilince işaret değiştirir ve eğriden uzaktaki noktalar için 0'dır (@prop:li-winding-rules).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $ds$ | bir eğrinin yay uzunluğu elemanı, hız çarpı dt | @sec:li-integrals |
| $d\mathbf{r}$ | bir eğrinin vektörel doğru elemanı, hız vektörü çarpı dt | @sec:li-integrals |
| $\oint$ | kapalı bir eğri boyunca eğrisel integral | @sec:li-reparametrization |
| $\mathbf{A}$ | orijin çıkarılmış düzlemde (-y, x)/(x^2 + y^2) açı alanı | @sec:li-winding |
| $w(\gamma, \mathbf{p})$ | kapalı bir eğrinin bir nokta etrafındaki dolanım sayısı | @sec:li-winding |
