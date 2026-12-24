---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/06-finite-perimeter/exercises.md
source_hash: "b82600fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün kümeler ölçülebilirdir ve $U \subset \mathbb{R}^n$ açıktır.

::: exercise exr:fper-polygon {level=1}
$E_k$, köşeleri birim çember üzerinde olan $k$ köşeli düzgün çokgen olsun. $P(E_k)$ değerini ve $k \to \infty$ için limitini bulun. Bu limit neden diskin çevresiyle uyuşur da piksel kümelerinin limiti uyuşmaz?
:::

::: exercise exr:fper-null-set {level=1}
$E$, düzlemdeki açık birim diskten rasyonel koordinatlı noktaları çıkarılınca kalan küme olsun. $P(E)$ değerini, $E$'nin topolojik sınırını ve $E$'nin indirgenmiş sınırını bulun.
:::

::: exercise exr:fper-annulus {level=1}
$E = \{ x \in \mathbb{R}^2 : 1 < |x| < 2 \}$ olsun. $P(E)$ ve $\nu_E$'yi bulun. Sonra $\mathbb{R}^n$ içindeki aynı küme için $P(E)$ değerini bulun.
:::

::: exercise exr:fper-corner-density {level=1}
Bir çokgenin $x$ köşesindeki iç açısı $\beta \ne 180°$ olsun. Çokgenin $x$ noktasındaki yoğunluğunu bulun. $x$ indirgenmiş sınırda mıdır? Esas sınırda mıdır?
:::

::: exercise exr:fper-complement {level=2}
Her $E$ için $P(E) = P(\mathbb{R}^n \setminus E)$ olduğunu gösterin. $n \ge 2$ ve $P(E) < \infty$ olsun. $|E|$ ve $|\mathbb{R}^n \setminus E|$ sayılarından yalnız birinin sonlu olduğunu gösterin.
:::

::: exercise exr:fper-scaling {level=2}
$\lambda > 0$ ve $\lambda E = \{ \lambda x : x \in E \}$ olsun. $P(\lambda E) = \lambda^{n-1} P(E)$ olduğunu gösterin. Hangi $q$ kuvveti için $P(E) / |E|^q$ oranı ölçekleme altında değişmez? Bu oranı düzlemdeki bir kare ve bir disk için hesaplayın.
:::

::: exercise exr:fper-infinite {level=2}
Alanı sonlu, çevresi yerel olarak sonlu ve $P(E) = \infty$ olan bir $E \subset \mathbb{R}^2$ kümesi bulun. Sonra her $r > 0$ için $P(E; B(0, r)) = \infty$ olan sınırlı bir küme bulun.
:::

::: exercise exr:fper-half-space {level=2}
$|E| < \infty$ olsun ve bir $\nu$ birim vektörü ile $t \in \mathbb{R}$ için $H = \{ x : x \cdot \nu < t \}$ olsun. $P(E \cap H) \le P(E)$ olduğunu gösterin. $|E| = \infty$ olan ve bunun yanlış olduğu bir örnek verin.
:::

::: exercise exr:fper-rof {level=2}
Doğru üzerinde $c, L > 0$ olmak üzere $f = c \, 1_{(0, L)}$ olsun. $\int_{\mathbb{R}} (u - f)^2 \, dx + |Du|(\mathbb{R})$ ifadesini en küçük yapan $u \in BV(\mathbb{R})$ fonksiyonunu bulun. Hangi $f$ basamakları için $u = 0$ olur?
:::

::: exercise exr:fper-unbounded {level=2}
$0 < a < 1$ olsun ve $\mathbb{R}^2$ üzerinde $u(x) = \max(|x|^{-a} - 1, 0)$ olsun. $u \in BV(\mathbb{R}^2)$ olduğunu gösterin ve $|Du|(\mathbb{R}^2)$ değerini iki yolla hesaplayın: gradyanla ve @thm:fper-coarea ile. $BV(\mathbb{R})$ içinde sınırsız bir fonksiyon var mıdır?
:::

::: exercise exr:fper-max {level=2}
$u, v \in L^1_{\mathrm{loc}}(U)$ olsun. Şunu gösterin:
$$ |D \max(u, v)|(U) + |D \min(u, v)|(U) \le |Du|(U) + |Dv|(U) . $$
Sol tarafın daha küçük olduğu bir örnek verin.
:::

::: exercise exr:fper-graph {level=2}
$n \ge 2$ olsun, $D \subset \mathbb{R}^{n-1}$ açık olsun ve $\psi \colon D \to \mathbb{R}$ Lipschitz olsun. $E = \{ (x', y) : x' \in D, \ y < \psi(x') \}$ olsun. $P(E; D \times \mathbb{R}) = \int_D \sqrt{1 + |\nabla \psi|^2} \, dx'$ olduğunu gösterin ve $\nu_E$'yi bulun. Bu sayıyı $D = (-1, 1)$ ve $\psi(x) = |x|$ için hesaplayın.
:::

::: exercise exr:fper-grid-directions {level=2 compute=true}
@ex:fper-grid içindeki problemi, kenarının eğimi önce $\frac12$, sonra $\frac13$ olan bir yarı düzlemle ele alın. En küçük maliyetleri $h = \frac18$, $\frac1{16}$ ve $\frac1{32}$ için dört komşuyla ve sekiz komşuyla hesaplayın. Bunları $2 \varphi_4$ ve $2 \varphi_8$ ile karşılaştırın. Minimum kesim biricik midir?
:::

::: exercise exr:fper-support {level=2}
$E$'nin $U$ içindeki çevresi yerel olarak sonlu olsun.

1. $|E \Delta E'| = 0$ olsun. $E$ ve $E'$ kümelerinin $U$ içindeki indirgenmiş sınırlarının aynı olduğunu gösterin. Bu, topolojik sınır için de doğru mudur?
2. $\partial^*E$'nin $U$ içindeki kapanışının, bütün küçük $r > 0$ için $0 < |E \cap B(x, r)| < |B(x, r)|$ olan bütün $x \in U$ noktalarının kümesi olduğunu gösterin.
:::

::: exercise exr:fper-convex {level=3}
$K \subset \mathbb{R}^n$ kapalı ve dışbükey olsun ve $|E| < \infty$ olsun. $P(E \cap K) \le P(E)$ olduğunu gösterin. Buradan, $K \subset E$ ise $P(K) \le P(E)$ olduğu sonucunu çıkarın. Burada $K$ açık bir dışbükey küme de olabilir.
:::

::: exercise exr:fper-half-density {level=3}
$E$, @ex:fper-dense içindeki disklerin birleşimi olsun ve $Z$, $\partial B(q_j, 2^{-j})$ çemberlerinin birleşimi olsun. $\mathcal{H}^1(E^{(1/2)} \setminus Z) = 0$ ve $0 < \mathcal{H}^1(E^{(1/2)}) \le 2\pi$ olduğunu gösterin.
:::

::: exercise exr:fper-lean {level=3 lean=true}
$E$, $k$ tane ayrık $(a_i, b_i]$ aralığının birleşimi olsun ve $\varphi \in C^1(\mathbb{R})$ için $|\varphi| \le 1$ olsun. $\big| \int_E \varphi' \, dx \big| \le 2k$ olduğunu gösterin. Kapanışları ayrık olan sınırlı aralıklar için, $2k$'den küçük hiçbir sayının bütün $\varphi$ fonksiyonları için işe yaramadığını gösterin. İlk kısmı Lean'de Mathlib ile ispatlayın.
:::

::: exercise exr:fper-discs {level=4 source=ambrosiocasellesmasnoumorel2001}
$D_1, D_2, \dots$ düzlemde, yarıçapları $r_j$ olan ve kapanışları ayrık olan açık diskler olsun. $\sum_j r_j < \infty$, $E = \bigcup_j D_j$ ve $Z = \bigcup_j \partial D_j$ olsun.

1. $P(E) = 2\pi \sum_j r_j$ olduğunu ve $\partial^*E$ ile $Z$ arasındaki farkın $\mathcal{H}^1$ için bir sıfır kümesi olduğunu gösterin.
2. Birim karede, $E$'nin topolojik sınırının alanı pozitif olacak şekilde böyle diskler bulun.
:::

## Konuşalım

1. Bir fotoğrafta kıyısı pürüzlü bir göl görülüyor. Kameranın piksel sayısı arttıkça kıyıdaki piksellerin sayısı hızla büyüyor. Gölün çevresi sonlu mudur? Bir fotoğraf bu konuda ne söyleyebilir, ne söyleyemez?
2. $\partial^*E$, $E^{(1/2)}$ ve $\partial^eE$ sınırlarının üçü de bir sıfır kümesi farkıyla aynıdır. Hangi soru için hangisini kullanırsınız?
3. @sec:fper-existence kısmındaki varlık ispatı kısadır. İhtiyaç duyduğu zor iş nerededir ve bulduğu küme hakkında neyi söylemez?

Proje: birbirinden kolayca ayrılan iki renk içeren bir fotoğraf alın. Bazı pikselleri nesne, bazılarını arka plan olarak sabitleyin ve renkleri farklı olan komşu çiftlerine düşük bir maliyet verin. Nesneyi kesip çıkarmak için @alg:fper-min-cut algoritmasını kullanın. Sonra maliyetleri değiştirin ve dört komşu ile sekiz komşu kullanın. Dış çizgi ne zaman ızgaranın eksenlerini izler?
