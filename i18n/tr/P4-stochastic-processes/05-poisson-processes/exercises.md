---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/05-poisson-processes/exercises.md
source_hash: "31fbdd3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ppp-clarke-three {level=1}
Clarke'ın $576$ sayısını bağımsız $\operatorname{Poisson}(0.9323)$ değişkenleri olarak modelleyin. $3$ isabet alan karelerin beklenen sayısını ve bunun standart sapmasını bulun. Gözlenen $35$ sayısı ortalamadan kaç standart sapma uzaktadır?
:::

::: exercise exr:ppp-quake-month {level=1}
Büyük depremler, hızı yılda $15.2$ olan bir Poisson süreci oluştursun. Bir ayda hiç deprem olmaması olasılığını, $90$ günde hiç olmaması olasılığını ve gün cinsinden ortalama boşluğu bulun.
:::

::: exercise exr:ppp-sum {level=1}
$(N_t)$ ve $(N'_t)$, doğru üzerinde, hızları $\lambda$ ve $\lambda'$ olan bağımsız Poisson süreçleri olsun. $(N_t + N'_t)$'nin hızı $\lambda + \lambda'$ olan bir Poisson süreci olduğunu tanımdan gösterin. $N_1 + N'_1 = n$ verildiğinde $N_1$'in dağılımı nedir?
:::

::: exercise exr:ppp-conditional {level=2}
@prop:ppp-conditional önermesinin bir karşıtı. $\kappa$ sonlu olsun ve $\kappa$ verildiğinde $\kappa$ nokta bağımsız ve $\mu$ dağılımlı olsun. $0 < p = \mu(A) < 1$, $q = 1 - p$ ve $x \in [0, 1]$ için $H(x) = \mathbb{E}[(1 - x)^\kappa]$ olsun.

1. $\mathbb{E}[(1 - x)^{N(A)} (1 - y)^{N(A^c)}] = H(px + qy)$ olduğunu gösterin.
2. $N(A)$ ve $N(A^c)$ bağımsız olsun. $u \in [0, p]$ ve $v \in [0, q]$ için $H(u + v) = H(u) H(v)$ olduğunu gösterin. Buradan $\kappa$'nın Poisson dağılımlı olduğunu çıkarın.
:::

::: exercise exr:ppp-thinning {level=2}
@prop:ppp-thinning önermesini, @thm:ppp-existence teoreminin ispatında kurulan süreç için, sayılardan ispatlayın. Önce $\Lambda(S) < \infty$ olsun ve $(X_i, \varepsilon_i)$ ikililerinin $S \times \{0, 1\}$ üzerinde bağımsız ve ortak bir dağılımlı olduğunu gösterin.
:::

::: exercise exr:ppp-polar {level=2}
$N$, $\mathbb{R}^2$ üzerinde hızı $\lambda$ olan homojen bir süreç olsun.

1. Başlangıç noktasına uzaklıkların yoğunluğunun $2 \pi \lambda r \, dr$ olduğunu ve açıların $[0, 2\pi)$ üzerinde bağımsız düzgün işaretler olduğunu gösterin.
2. Bunu, bir dairedeki noktalardan uzaklıklarının sırasıyla örnek almak için kullanın.
3. $\mathbb{R}^3$'te, en yakın noktaya uzaklığın dağılımını ve ortalamasını bulun.
:::

::: exercise exr:ppp-time-change {level=2}
@prop:ppp-time-change önermesinin 1. maddesini ispatlayın. $0 < y < m(\infty)$ için $g(y) = \min\{t : m(t) \ge y\}$'yi kullanın. Sonra ilk $T_1$ noktasının dağılımını bulun.
:::

::: exercise exr:ppp-compound-sum {level=2}
$(X_t)$, $\mathbb{E}[\xi_1^2] < \infty$ olan bir bileşik Poisson süreci olsun.

1. @thm:ppp-campbell ile $\operatorname{Cov}(X_s, X_t) = \lambda \min(s, t) \, \mathbb{E}[\xi_1^2]$ olduğunu gösterin.
2. $X_t$'nin ortalamasını ve varyansını, $N_t$'ye koşullayarak, yeniden bulun.
3. @ex:ppp-ruin örneğindeki hasarlar için, bir yılın toplamının ortalamasını ve standart sapmasını ve $X_6$ ile $X_{12}$'nin korelasyonunu bulun.
:::

::: exercise exr:ppp-largest {level=2}
Dağılım fonksiyonu $F$ olan hasarlar $\lambda$ hızıyla geliyor. $t$ anına kadarki en büyük hasarın $\exp(-\lambda t (1 - F(y)))$ olasılıkla en çok $y \ge 0$ olduğunu gösterin. @ex:ppp-ruin örneğindeki hasarlar için, bir yılın en büyük hasarının medyanını bulun.
:::

::: exercise exr:ppp-gamma {level=2}
@ex:ppp-gamma örneğindeki $(X_t)$ süreci için $\varphi_t(u) = \mathbb{E}[e^{iuX_t}]$, $t > 0$, olsun.

1. $\varphi_t'(u) = \frac{it}{1 - iu} \varphi_t(u)$ ve $\varphi_t(0) = 1$ olduğunu gösterin.
2. $\operatorname{Gamma}(t, 1)$'in karakteristik fonksiyonunun aynı denklemi çözdüğünü gösterin. $X_t$'nin dağılımını çıkarın.
:::

::: exercise exr:ppp-coal-year {level=2 compute=true}
Kömür verisine, değişimi $1852, \ldots, 1962$ yıllarından birinin başında olan iki düzeyli bir hız uydurun. @eq:ppp-profile formülünü kullanın. En iyi yılı, iki hızı ve sabit bir hıza göre kazancı verin ve @ex:ppp-coal ile karşılaştırın. Kazancı en iyi kazançtan en çok $2$ farklı olan yılları listeleyin.
:::

::: exercise exr:ppp-existence {level=3}
$\mathbb{R}$ üzerindeki her Poisson nokta sürecini $[0, \infty)$ üzerindeki homojen süreçten kurun: Lebesgue ölçüsünü σ-sonlu $\Lambda$ ölçüsüne gönderen ölçülebilir bir $g \colon [0, \Lambda(\mathbb{R})) \to \mathbb{R}$ bulun. Kütlesi sonlu olan parçalar üzerinde kuantil fonksiyonlarını (@thm:quantile-transform) kullanın.
:::

::: exercise exr:ppp-lines {level=3}
$p \in \mathbb{R}$ ve $\theta \in [0, \pi)$ için $\ell(p, \theta)$, $\{x : x_1 \cos\theta + x_2 \sin\theta = p\}$ doğrusu olsun. $(p, \theta)$ ikilileri, yoğunluğu $\lambda \, dp \, d\theta$ olan bir Poisson nokta süreci oluştursun.

1. Merkezi başlangıç noktasında ve yarıçapı $r$ olan bir daireyle kesişen doğruların sayısının dağılımını bulun.
2. @thm:ppp-mapping ile, doğruların dağılımının ötelemeler altında değişmediğini gösterin.
3. Uzunluğu $L$ olan bir doğru parçasını kesen doğruların sayısının dağılımının $\operatorname{Poisson}(2 \lambda L)$ olduğunu gösterin.
:::

::: exercise exr:ppp-size-bias {level=3}
$N$, $\Lambda(S) < \infty$ olan bir Poisson nokta süreci, $B$ bir Borel kümesi ve $g \colon S \times \mathbb{N} \to [0, \infty)$ ölçülebilir olsun.

1. @thm:ppp-campbell teoreminin 1. maddesini $\mathbb{E}\big[\sum_i g(X_i, N(B))\big] = \int \mathbb{E}\big[g(x, N(B) + \mathbf{1}_B(x))\big] \, \Lambda(dx)$ eşitliğine genişletin.
2. Londra'ya düşen bir isabeti rastgele seçin. Modelin onun karesinde, $\mathbb{E}[N(B)^2] / \mathbb{E}[N(B)]$ oranı anlamında, $1 + \lambda \approx 1.93$ isabet öngördüğünü gösterin. Clarke'ın tablosuyla karşılaştırın. Son sınıf tek bir karedir ve toplam $537$ isabet onun sayısını verir.
:::

::: exercise exr:ppp-lundberg {level=3}
Hasarların dağılımı, $(0, \infty)$ üzerinde, ortalaması $\mu$ olan herhangi bir dağılım olsun ve $c > \lambda \mu$ olsun. Bir $R > 0$ için $\lambda (\mathbb{E}[e^{R \xi_1}] - 1) = cR$ olduğunu varsayın.

1. Böyle en çok bir $R$ olduğunu gösterin.
2. İflas olasılığının en çok $e^{-Ru}$ olduğunu gösterin.
3. Hepsi $1$'e eşit olan hasarlar için, $\lambda = 1$ ve $c = 1.25$ ile, $R$'yi bulun. $u = 5$ için sınırı @ex:ppp-ruin ile karşılaştırın.
:::

::: exercise exr:ppp-kingman {level=4 source=kingman1993}
Kingman'ın kitabı genel uzaylar üzerindeki Poisson süreçlerini ele alır. $(S, \mathcal{S})$ ölçülebilir bir uzay ve $\Lambda$ onun üzerinde σ-sonlu bir ölçü olsun. Bir Poisson sürecini @eq:ppp-counts sayılarıyla ve $\mathcal{B}(S)$ yerine $\mathcal{S}$ olmak üzere @def:ppp-poisson tanımının iki özelliğiyle tanımlayın.

1. @thm:ppp-existence teoreminin ispatının hangi adımları hiç değişmeden geçerlidir?
2. $\{(x, y) : x = y\}$ köşegeni $\mathcal{S} \otimes \mathcal{S}$'ye ait olsun ve $\Lambda$'nın hiçbir $\{x\}$ atomu olmasın. Adım 1 ve 2'deki sürecin noktalarının hemen hemen kesin olarak birbirinden farklı olduğunu gösterin.
3. $\mathcal{S}$, $\mathbb{R}$'nin sayılabilir alt kümelerinden ve onların tümleyenlerinden oluşsun. Köşegenin $\mathcal{S} \otimes \mathcal{S}$'de olmadığını gösterin.
:::

::: exercise exr:ppp-horse-kicks {level=4 source=bortkiewicz1898}
Bortkiewicz, Prusya ordusunda at tekmesinden ölümleri kolorduya ve yıla göre verir. $20$ yıl boyunca on kolordu için, yani $200$ kolordu-yıl için, $0, 1, 2, 3, 4$ ölümlü olanların sayıları $109, 65, 22, 3, 1$'dir.

1. Aynı ortalamalı Poisson dağılımıyla karşılaştırın.
2. $j$ kolordusunun yılda kendi $r_j$ hızı olduğunu ve bir kolordu-yılın rastgele çekildiğini varsayın. Sayısının varyansının, ortalama ile hızların varyansının toplamı olduğunu gösterin.
3. Örneklem varyansı hızların yayılımı hakkında ne söyler?
4. Kaynağı okuyun ve kolorduların toplamlarını bulun. Bu bölümün hangi teoremi onların dağılımını verir ve 3. maddeye ne eklerler?
:::

::: exercise exr:ppp-lean-sum {level=2 lean=true}
Mathlib'de iki Poisson dağılımının evrişimi `ProbabilityTheory.poissonMeasure_conv_poissonMeasure` olarak vardır. @lem:ppp-poisson-sum lemmasını iki değişken için ispatlayın.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} [IsProbabilityMeasure P]
    {X Y : Ω → ℕ} (a b : NNReal) (hX : Measurable X) (hY : Measurable Y)
    (hXY : IndepFun X Y P) (ha : P.map X = poissonMeasure a)
    (hb : P.map Y = poissonMeasure b) :
    P.map (X + Y) = poissonMeasure (a + b) := by
  sorry
```
:::
