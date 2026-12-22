---
title: Çözümler
source: content/N2-multivariable-calculus/02-open-sets-continuity/solutions.md
source_hash: "cb08aac6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:top-open-sets
1. Küme, $x = 0$ doğru parçası çıkarılmış açık disktir. Küme açıktır: açık disk ile $\{x \ne 0\}$ açık kümesinin kesişimidir. Kapalı değildir, çünkü $(1/k, 0)$ noktaları kümededir ve limitleri olan $(0, 0)$ kümede değildir.
2. İçi boştur, çünkü doğru parçasının bir noktası çevresindeki her yuvar $y \ne 0$ olan noktalar içerir. Kapanışı $[0, 1] \times \{0\}$ kümesidir, sınırı da $[0, 1] \times \{0\}$ kümesidir.
:::

::: answer chk:top-sequences
1. Koordinatlar $1/2$'ye ve $1$'e yakınsar, bu yüzden @prop:coordinatewise-convergence gereğince limit $(1/2, 1)$ olur.
2. $(1 - 1/k, 0)$ noktaları disktedir ve diskte olmayan $(1, 0)$ noktasına yakınsar. @prop:top-closed-sequences gereğince disk kapalı değildir.
:::

::: answer chk:top-compact
Kare kapalı ve sınırlıdır, bu yüzden kompakttır. Doğru sınırlı değildir. İçi dolu $x^2 + 4y^2 \le 4$ elipsi kapalıdır ve $\overline{B}(\mathbf{0}, 2)$ içinde yer alır, bu yüzden kompakttır. $\{1/k\}$ kümesi sınırlıdır ama kapalı değildir, çünkü yığılma noktası olan 0 kümede yoktur, bu yüzden kompakt değildir.
:::

::: answer chk:top-continuity
1. $\{(x, y) : x \ne y\}$ kümesinde, iki polinomun oranı olarak.
2. Hayır. $x$ ekseninde değer 1'dir, $y$ ekseninde ise $-1$'dir.
:::

::: answer chk:top-extreme
1. $[0, 1]^2$ üzerinde en büyük değer $f(1, 1) = 2$'dir. Açık karede $f < 2$'dir ama $f$, 2'ye istediğimiz kadar yakın değerler alır, bu yüzden en büyük değer yoktur.
2. Evet: $|\sin(x + y) - \sin(u + v)| \le |x - u| + |y - v| \le \sqrt 2 \, \lVert (x, y) - (u, v) \rVert$, bu yüzden $\delta = \varepsilon / \sqrt 2$ işe yarar.
:::

::: answer chk:top-connected
1. Küme dışbükeydir: $y_1 > x_1^2$ ve $y_2 > x_2^2$ ise $t \mapsto t^2$ fonksiyonunun dışbükeyliği gereğince $(1 - s)(x_1, y_1) + s(x_2, y_2)$ noktası $(1 - s)y_1 + s y_2 > (1 - s)x_1^2 + s x_2^2 \ge \big((1 - s)x_1 + s x_2\big)^2$ eşitsizliğini sağlar. Dolayısıyla yol bağlantılıdır.
2. Hayır. $x^2 - y^2$ fonksiyonu süreklidir, $(1, 0)$ noktasında $1$, $(0, 1)$ noktasında $-1$ değerini alır ama küme üzerinde hiçbir zaman 0 olmaz.
:::

## Alıştırmalar

::: solution exr:top-open-closed-practice
1. Ne açıktır ne kapalıdır. $(1, 0)$ noktası kümededir ama çevresindeki her yuvar $y < 0$ olan noktalar içerir. $(1/k, 1)$ noktaları kümededir ve kümede olmayan $(0, 1)$ noktasına yakınsar. Sınırlı olmadığı için kompakt değildir.
2. Sürekli bir fonksiyonun $\{x^2 + y^2 = 1\}$ düzey kümesi olarak kapalıdır, açık değildir. Sınırlıdır, bu yüzden kompakttır.
3. Kapalıdır, açık değildir. $\mathbb{Z}^2$ dışındaki her $\mathbf{p}$ noktasının $\mathbb{Z}^2$'nin en yakın noktasına uzaklığı pozitif bir $r$ sayısıdır ve $B(\mathbf{p}, r)$ yuvarı $\mathbb{Z}^2$ ile kesişmez. Sınırlı olmadığı için kompakt değildir.
4. $\{0 < x\} \cap \{x < 1\}$ olarak açıktır. Kapalı değildir, kompakt değildir.
5. $\{x + y + z \le 1\}$, $\{x \ge 0\}$, $\{y \ge 0\}$ ve $\{z \ge 0\}$ kapalı kümelerinin kesişimi olarak kapalıdır. Her koordinat $[0, 1]$ içindedir, bu yüzden küme sınırlıdır ve kompakttır. Açık değildir.
:::

::: solution exr:top-interior-practice
1. Küme açıktır, bu yüzden içi kendisidir. Kapanışı kapalı birim disktir, sınırı ise birim çember ile orijinin birleşimidir.
2. İçi $\{y > 0\}$ yarı düzlemidir, çünkü orijin çevresindeki her yuvar $y < 0$ olan noktalar içerir. Kapanışı $\{y \ge 0\}$ kümesidir, sınırı $x$ eksenidir.
3. İçi boştur. Kapanışı, kümenin orijinle birleşimidir, çünkü $(1/k, 0) \to (0, 0)$ ve kümenin dışındaki öbür her noktanın kümeyle kesişmeyen bir yuvarı vardır. Sınırı kapanışın kendisidir.
:::

::: solution exr:top-sequence-practice
1. $(0, e)$, çünkü N1'den $(1 + 1/k)^k \to e$.
2. $(0, 0, 1)$, çünkü $|\sin k / k| \le 1/k$.
3. $\cos(\pi k) = (-1)^k$, bu yüzden ilk koordinatın limiti yoktur ve dizinin de limiti yoktur. Çift terimler $(1, 0)$'a, tek terimler $(-1, 0)$'a yakınsar.
:::

::: solution exr:top-continuity-practice
1. $x^2 + y^2 \ne 1$ olan noktalar kümesinde, yani birim çemberi çıkarılmış düzlemde.
2. Fonksiyon $(1, 2)$ noktasında süreklidir, bu yüzden limit $(2 - 2)/3 = 0$ olur.
3. $x = r\cos\theta$ ve $y = r\sin\theta$ ile oran $r \cos^3\theta$ olur ve mutlak değeri en çok $r = \lVert (x, y) \rVert$ kadardır. Dolayısıyla $\delta = \varepsilon$ işe yarar.
:::

::: solution exr:top-connected-practice
1. Dışbükeydir, bu yüzden yol bağlantılıdır.
2. Dışbükey değildir: $(1, 0)$ ve $(0, 1)$ noktalarının orta noktası $(1/2, 1/2)$ kümede değildir. Yol bağlantılıdır: her nokta kendi ekseni boyunca orijine birleştirilir.
3. Ne dışbükeydir ne yol bağlantılıdır. $f(x, y) = x$ fonksiyonu hiperbol üzerinde $1$ ve $-1$ değerlerini alır ama 0 değerini almaz, çünkü $xy = 1$ olduğundan $x \ne 0$ olmak zorundadır.
4. Dışbükey değildir: $(-2, 0)$ noktasından $(2, 0)$ noktasına giden doğru parçası orijinden geçer. Yol bağlantılıdır: @sec:top-connected kısmındaki dairesel halkada olduğu gibi ışınlar boyunca ve 2 yarıçaplı çember boyunca gidin.
:::

::: solution exr:top-closure-ball
$\lVert \mathbf{x} - \mathbf{a} \rVert \le r$ olsun ve $0 \le t < 1$ için $\mathbf{x}_t = \mathbf{a} + t(\mathbf{x} - \mathbf{a})$ alalım. O zaman $\lVert \mathbf{x}_t - \mathbf{a} \rVert = t \lVert \mathbf{x} - \mathbf{a} \rVert < r$ olur, yani $\mathbf{x}_t \in B(\mathbf{a}, r)$ ve $t \to 1$ iken $\lVert \mathbf{x}_t - \mathbf{x} \rVert = (1 - t)\lVert \mathbf{x} - \mathbf{a} \rVert \to 0$ olur. Dolayısıyla $\mathbf{x}$, yuvarın noktalarının bir limitidir ve @prop:top-closed-sequences gereğince yuvarın kapanışındadır. Böylece $\overline{B}(\mathbf{a}, r)$ kapanışın içindedir. Tersine, $\overline{B}(\mathbf{a}, r)$ kapalıdır ve $B(\mathbf{a}, r)$'yi içerir, bu yüzden @prop:top-interior-closure gereğince kapanışı içerir. Açık yuvar açıktır, bu yüzden içi kendisidir ve sınırı $\overline{B}(\mathbf{a}, r) \setminus B(\mathbf{a}, r)$ kümesi, yani küredir.
:::

::: solution exr:top-unions-fail
1. $F_k = [1/k, 1]$. Birleşim $(0, 1]$ aralığıdır ve kapalı değildir.
2. $U_k = B(\mathbf{0}, 1/k)$. Kesişim $\{\mathbf{0}\}$ kümesidir ve açık değildir.
3. Birleşim $B(\mathbf{0}, 1)$ açık yuvarıdır: $\lVert \mathbf{x} \rVert < 1$ olan her nokta için büyük $k$ değerlerinde $\lVert \mathbf{x} \rVert \le 1 - 1/k$ olur ve $\lVert \mathbf{x} \rVert \ge 1$ olan hiçbir nokta birleşimde değildir. Dolayısıyla açıktır, kapalı değildir.
:::

::: solution exr:top-limits-two-var
1. Limit yoktur. $y = mx$ doğrusu üzerinde değer $m / (1 + m^2)$ olur ve $m$'ye bağlıdır.
2. Limit 0'dır, çünkü $x^2 \le x^2 + y^2$ eşitsizliği $0 \le x^2 y^2 / (x^2 + y^2) \le y^2$ verir.
3. Limit yoktur. Eksenler üzerinde değer 0'dır, $y = x^2$ parabolü üzerinde ise $x^4 / (2x^4) = 1/2$ olur.
4. Limit 1'dir. $t = x^2 + y^2$ alın; o zaman $t \to 0$ ve $t \to 0$ iken $(\sin t)/t \to 1$ olur.
:::

::: solution exr:top-extension
$r = \lVert (x, y) \rVert$ ile $|x|^3 \le r x^2$ ve $|y|^3 \le r y^2$ olur, bu yüzden $|f(x, y)| \le r (x^2 + y^2) / r^2 = r$ elde ederiz. Dolayısıyla orijindeki limit 0'dır. $f(0, 0) = 0$ ile fonksiyon orijinde süreklidir ve öbür noktalarda iki polinomun oranı olarak süreklidir. @ex:top-limit-along-lines örneğindeki fonksiyonun orijinde limiti yoktur, bu yüzden orijinde verilen hiçbir değer onu orada sürekli yapmaz.
:::

::: solution exr:top-graph-closed
1. $h(x, y) = y - g(x)$ fonksiyonu @prop:top-continuity-rules gereğince $\mathbb{R}^2$ üzerinde süreklidir ve grafik, @prop:top-preimages gereğince kapalı olan $h^{-1}(\{0\})$ kümesidir.
2. Bölge $h^{-1}\big((0, \infty)\big)$ kümesidir ve açıktır.
3. $x \ne 0$ için $g(x) = 1/x$ ve $g(0) = 0$ olsun. Grafik, $xy = 1$ hiperbolü ile orijinin birleşimidir. Bu iki kapalı kümenin birleşimi olduğu için kapalıdır.
:::

::: solution exr:top-uniform-practice
1. Ters üçgen eşitsizliği gereğince $\big| \lVert \mathbf{x} \rVert - \lVert \mathbf{y} \rVert \big| \le \lVert \mathbf{x} - \mathbf{y} \rVert$ olur, bu yüzden $\delta = \varepsilon$ işe yarar.
2. $k \ge 2$ için $\mathbf{x}_k = (1/k, 0)$ ve $\mathbf{y}_k = (1/(k + 1), 0)$ alın. Aralarındaki uzaklık 0'a yakınsar ama $f(\mathbf{y}_k) - f(\mathbf{x}_k) = (k + 1)^2 - k^2 = 2k + 1 \ge 1$ olur. Dolayısıyla $\varepsilon = 1$ için hiçbir $\delta$ işe yaramaz.
3. Evet. Dairesel halka kapalı ve sınırlıdır, bu yüzden kompakttır ve $f$ onun üzerinde süreklidir. @thm:uniform-continuity-rn gereğince orada düzgün süreklidir.
:::

::: solution exr:top-compact-lean
Mathlib iki ifadeyi de her has metrik uzay için ispatlar ve `EuclideanSpace ℝ (Fin 2)` böyle bir uzaydır:

```lean
example (a : EuclideanSpace ℝ (Fin 2)) (r : ℝ) :
    IsCompact (Metric.closedBall a r) :=
  isCompact_closedBall a r

example (K : Set (EuclideanSpace ℝ (Fin 2)))
    (hc : IsClosed K) (hb : Bornology.IsBounded K) : IsCompact K :=
  Metric.isCompact_of_isClosed_isBounded hc hb
```

Her kapalı yuvar kompaktsa metrik uzaya has denir, bu yüzden birinci ifade tanımın kendisidir. İkinci ifade, sınırlı bir küme bir kapalı yuvarın içinde kaldığı için çıkar. Mathlib, sonlu boyutlu her gerçek normlu uzayın has olduğunu ispatlar ve ispat, @thm:bolzano-weierstrass-rn teoremindeki gibi kapalı sınırlı aralıkların kompaktlığına dayanır. @thm:heine-borel teoreminin iki yönü birlikte `Metric.isCompact_iff_isClosed_bounded` olur.
:::

::: hint exr:top-image-compact
1. $(\mathbf{y}_k)$, $\mathbf{f}(K)$ içinde bir dizi olsun ve $\mathbf{f}(\mathbf{x}_k) = \mathbf{y}_k$ olacak biçimde $\mathbf{x}_k \in K$ seçin. $(\mathbf{x}_k)$ dizisinin bir alt dizisi $K$ içinde yakınsar; $\mathbf{f}$'yi uygulayın.
2. $f(K) \subseteq \mathbb{R}$ kümesi kompakttır, bu yüzden sınırlı ve kapalıdır. Supremumu $f(K)$'nın noktalarından oluşan bir dizinin limitidir, bu yüzden $f(K)$ içindedir.
3. $xy = 1$ hiperbolünü $(x, y) \mapsto x$ ile $x$ eksenine izdüşürün. Görüntü $\mathbb{R} \setminus \{0\}$ kümesidir.
:::

::: hint exr:top-distance-closed-set
1. Her $\mathbf{y} \in F$ için $d_F(\mathbf{x}) \le \lVert \mathbf{x} - \mathbf{y} \rVert \le \lVert \mathbf{x} - \mathbf{z} \rVert + \lVert \mathbf{z} - \mathbf{y} \rVert$ olur. $\mathbf{y}$ üzerinden infimumu alın, sonra $\mathbf{x}$ ile $\mathbf{z}$'yi değiştirin.
2. Bir $\mathbf{y}_0 \in F$ sabitleyin. $F$ üzerindeki infimum, $F \cap \overline{B}(\mathbf{x}, \lVert \mathbf{x} - \mathbf{y}_0 \rVert)$ kompakt kümesi üzerindeki infimuma eşittir ve @thm:extreme-value-rn uygulanır.
3. Madde 2'yi kullanın.
4. $d_F$ fonksiyonu süreklidir ve madde 3 gereğince $K$ üzerinde pozitiftir, bu yüzden $K$ üzerinde pozitif bir $\delta$ minimumu vardır. İki kapalı küme için $x$ eksenini ve $xy = 1$ hiperbolünü alın.
:::

::: hint exr:top-open-connected
$\mathbf{b} \in V$ ve $B(\mathbf{b}, r) \subseteq U$ ise yuvarın her noktası $\mathbf{b}$'ye bir doğru parçasıyla, dolayısıyla $\mathbf{a}$'ya da birleştirilir: iki yolu art arda birleştirin. Böylece $V$ açıktır. $\mathbf{b} \in U \setminus V$ ve $B(\mathbf{b}, r) \subseteq U$ ise aynı gerekçeyle yuvarın hiçbir noktası $V$ içinde değildir. $V$ kümesi $\mathbf{a}$'yı içerir, bu yüzden $U \setminus V$ boştur.
:::

::: hint exr:top-sine-curve
1. $x \mapsto (x, \sin(1/x))$ dönüşümü her $[s, 1]$ aralığında bir yoldur. Kapanış için $(1/(2\pi k + \theta), \sin\theta)$ noktaları $(0, \sin\theta)$ noktasına yakınsar.
2. $\boldsymbol{\gamma} = (\gamma_1, \gamma_2)$ böyle bir yol olsun ve $t_0$, $\gamma_1(t) = 0$ olan en büyük $t$ olsun. $t > t_0$ için $\boldsymbol{\gamma}(t)$ noktası $G$ içindedir. Her $(t_0, t_0 + \delta)$ aralığında $\gamma_1$, @thm:intermediate-value gereğince bir $(0, \eta)$ aralığındaki bütün değerleri alır, bu yüzden $\gamma_2$ orada hem $1$ hem $-1$ değerini alır. Bu, $\gamma_2$'nin $t_0$ noktasındaki sürekliliğiyle çelişir.
:::

::: hint exr:top-lebesgue-number
1. Böyle bir sayı yoksa, $\mathcal{U}$'nun hiçbir kümesinin $B(\mathbf{x}_k, 1/k)$ yuvarını içermediği $\mathbf{x}_k \in K$ noktaları vardır. Bir alt dizi bir $\mathbf{x} \in K$ noktasına yakınsar ve bir $U \in \mathcal{U}$ ve bir $r > 0$ için $B(\mathbf{x}, r) \subseteq U$ olur. Büyük $k_j$ değerleri için $B(\mathbf{x}_{k_j}, 1/k_j) \subseteq B(\mathbf{x}, r)$ olur.
2. $B(\mathbf{x}_i, \lambda)$ yuvarları $K$'yı örtmediği sürece, $K$'nın $\mathbf{x}_1, \mathbf{x}_2, \dots$ noktalarını teker teker, her biri öncekilerden en az $\lambda$ uzaklıkta olacak biçimde seçin. Bu hiç durmazsa dizinin yakınsak bir alt dizisi olmaz. Durduğunda her $B(\mathbf{x}_i, \lambda)$ yuvarı $\mathcal{U}$'nun bir kümesinin içindedir ve bu sonlu sayıda küme $K$'yı örter.
:::
