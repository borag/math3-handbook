---
title: "Çözümler"
source: content/C5-data-analysis/01-data-as-matrices/solutions.md
source_hash: "e226cd8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dmx-opening
1. $n = 342$ ve $p = 4$. $x_{23}$ elemanı, matrisin ikinci kuşunun yüzgeç uzunluğudur: 186 mm.
2. $\bar{x}_j$'nin tanımı gereğince $X_c$'nin $j$ sütununun toplamı $\sum_i x_{ij} - n \bar{x}_j = 0$'dır.
3. Gram kare, yani g² ile, çünkü kütlelerin sapmalarının karelerinin bir ortalamasıdır.
:::

::: answer chk:dmx-variables
1. a, b, c sütunlarıyla satırlar $(1, 0, 0)$, $(0, 1, 0)$, $(1, 0, 0)$, $(0, 0, 1)$, $(0, 1, 0)$'dır.
2. Üç ada sütununun toplamı sabit terim sütununu verir, bu yüzden tasarım matrisinin sütunları bağımlıdır ve $X^{\mathsf T} X$ tekildir (@prop:dmx-one-hot-rank).
3. Aylar boyunca düzenli bir eğilim bekliyorsak sayısaldır; yalnızca sıra önemliyse sıralıdır; aylar mevsim gibi davranıyorsa niteldir, çünkü o zaman aralık ayı ocağa da kasıma olduğu kadar yakındır.
:::

::: answer chk:dmx-scaling
1. $(2 - 10)/4 = -2$ ve $(16 - 10)/4 = 1.5$.
2. Köşegen elemanları $s_{jj}/(s_j s_j) = 1$'dir.
3. $S$'nin 3. satırı ve 3. sütunu 10'a, $s_{33}$ ise 100'e bölünür. @prop:dmx-correlation-scaling gereğince $R$ değişmez. $S$'nin birinci temel doğrultusu değişir.
:::

::: answer chk:dmx-distances
1. $x - y = (-1, 2, 1)$, dolayısıyla Öklid uzaklığı $\sqrt 6$, Manhattan uzaklığı 4'tür. Kosinüs $4/(3\sqrt 5) \approx 0.596$'dır.
2. $\sqrt{2^2/4 + 3^2/9} = \sqrt 2$.
3. $d_{12} = g_1 + g_2 - 2 g_{12} = 2$.
:::

::: answer chk:dmx-missing
1. Rastgele olmayan biçimde eksik: bir boşluğun şansı, eksik olan gelire bağlıdır.
2. Önce: ortalama 4 ve varyans $8/2 = 4$. İki tane 4 doldurulduktan sonra: sapmaların kareleri toplamı yine 8'dir, bu yüzden varyans $8/4 = 2 = \frac{2}{4} \cdot 4$'tür.
3. MAR altında boşluklar gözlenen değerlere bağlıdır, bu yüzden tam satırlarda o sütunların bazı değerleri olması gerekenden fazla temsil edilir. Auto MPG'de beygir gücü eksik olanlar hafif otomobillerdir, dolayısıyla eksiksiz otomobiller ortalamada daha ağırdır.
:::

::: answer chk:dmx-dimension
1. $\pi/4 \approx 0.785$.
2. $\xi - \xi'$'nün beklenen değeri 0, varyansı $\sigma^2 + \sigma^2$'dir ve karesinin beklenen değeri varyansıdır.
3. Hayır. Koordinatlar bağımsız değildir ve bütün uzaklıklar $10 \lvert \xi - \xi' \rvert$'dür, bu yüzden oran 1 boyuttaki gibi davranır.
:::

::: answer chk:dmx-plots
1. $6 \cdot 5/2 = 15$.
2. Her eksen kendi açıklığına ölçeklenmiştir, bu yüzden bir sütunun $t$ değeri sonraki eksende $1 - t$ olur. Bütün çizgiler, eksenlerin tam ortasındaki tek bir noktada kesişir.
3. Evet. $\{-1, 1\}^3$ kümesinin her köşesinin yakınına bir bulut koyun; bir grup $x y z = 1$ olan köşelerde, öteki grup $x y z = -1$ olan köşelerde olsun. Her koordinat düzlemi iki grubu da karenin dört köşesinin hepsinde gösterir; uzayda ise bir grubun her köşesi öteki gruba en az 2 uzaklığındadır.
:::

## Çözümler

::: solution exr:dmx-encode-three
Kırmızı, yeşil, mavi sütunlarıyla $E$'nin satırları $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 1)$, $(0, 1, 0)$, $(1, 0, 0)$, $(1, 0, 0)$'dır. Tasarım matrisi sabit terimi ve iki göstergeyi, yani 3 sütunu gerektirir. @prop:dmx-one-hot-rank gereğince $[\mathbf{1} \ E]$'nin rankı 3'tür.
:::

::: solution exr:dmx-mahalanobis-2x2
$\det S = 8$ ve $S^{-1} = \frac18 \begin{bmatrix} 3 & -2 \\ -2 & 4 \end{bmatrix}$. O zaman $x^{\mathsf T} S^{-1} x = \frac18 (12 - 8 + 4) = 1$, dolayısıyla $d_M(x, y) = 1$ olur; buna karşılık $\lVert x \rVert_2 = \sqrt 5 \approx 2.24$'tür. $S$'nin özdeğerleri $(7 \pm \sqrt{17})/2$, yani yaklaşık 5.56 ve 1.44'tür. $x$ vektörü neredeyse 5.56'nın özvektörü boyunca, yani verinin en çok yayıldığı doğrultuda yönelir, bu yüzden bu uzunlukta bir adım alışılmadık değildir.
:::

::: solution exr:dmx-rescaled-copy
Merkezlenmiş sütunlar $v_c = a u_c$ eşitliğini sağlar, dolayısıyla $s_{uv} = a s_u^2$ ve $s_v = \lvert a \rvert s_u$'dur. O zaman $r = a s_u^2/(s_u \cdot \lvert a \rvert s_u) = a/\lvert a \rvert$ olur.
:::

::: solution exr:dmx-one-hot-rank
$c_j \ge 1$, $j$ düzeyindeki nesnelerin sayısı olsun. O zaman $E^{\mathsf T} E = \operatorname{diag}(c)$'dir, çünkü $E$'nin iki farklı sütununda hiçbir zaman aynı satırda 1 bulunmaz. Bu matris tersinirdir, dolayısıyla $E$'nin rankı $k$'dir. $[\mathbf{1} \ E]$'nin Gram matrisi $\begin{bmatrix} n & c^{\mathsf T} \\ c & \operatorname{diag}(c) \end{bmatrix}$'dir ve $\sum_j c_j = n$ olduğundan birinci satırı ötekilerin toplamıdır. Demek ki rankı $k$'dir ve bir matrisin rankı Gram matrisinin rankına eşittir.

İki değişken için $\mathbf{1} = E \mathbf{1}$'dir, bu yüzden $[\mathbf{1} \ E \ F]$ ile $[E \ F]$'nin rankı aynıdır. $E a + F b = 0$ olsun. Düzeyleri $(i, j)$ olan bir nesnenin satırı $a_i + b_j = 0$ verir. Bütün çiftler geçer, dolayısıyla bütün $i$ ve $j$ için $a_i = -b_j$, yani $a = \alpha \mathbf{1}$, $b = -\alpha \mathbf{1}$ olur. $[E \ F]$'nin sıfır uzayının boyutu 1'dir, bu yüzden rank $k + l - 1$'dir.
:::

::: solution exr:dmx-mahalanobis-invariance
Satırlar $y_i - \bar{y} = A(x_i - \bar{x})$ eşitliğini sağlar, dolayısıyla $S_Y = A S_X A^{\mathsf T} = A L_X L_X^{\mathsf T} A^{\mathsf T}$ olur. O zaman
$$ Q Q^{\mathsf T} = L_Y^{-1} A L_X L_X^{\mathsf T} A^{\mathsf T} L_Y^{-\mathsf T} = L_Y^{-1} S_Y L_Y^{-\mathsf T} = I . $$
$x, x'$ için görüntülerin farkı $A(x - x')$'dür ve $L_Y^{-1} A (x - x') = Q L_X^{-1}(x - x')$ olur. @prop:dmx-whitening ve $Q$'nun ortogonalliği gereğince
$$ d_{M,Y}(A x + b, A x' + b) = \lVert Q L_X^{-1}(x - x') \rVert_2 = \lVert L_X^{-1}(x - x') \rVert_2 = d_{M,X}(x, x') . $$
:::

::: solution exr:dmx-gram-distance
$X^{\mathsf T} e_i = x_i$'dir, dolayısıyla $(e_i - e_j)^{\mathsf T} X X^{\mathsf T} (e_i - e_j) = \lVert x_i - x_j \rVert_2^2 = d_{ij}$ olur. Sol tarafı açmak $g_{ii} + g_{jj} - 2 g_{ij}$ verir.

$J \mathbf{1} = \mathbf{1} - \frac1n \mathbf{1} (\mathbf{1}^{\mathsf T} \mathbf{1}) = 0$'dır ve $J$ simetriktir, bu yüzden $\mathbf{1}^{\mathsf T} J = 0$'dır. O zaman $J g \mathbf{1}^{\mathsf T} J = 0$ ve $J \mathbf{1} g^{\mathsf T} J = 0$'dır, dolayısıyla $J D J = -2 J G J$ olur. Son olarak $J X = X - \mathbf{1} \bar{x}^{\mathsf T} = X_c$'dir, bu yüzden $J G J = J X (J X)^{\mathsf T} = X_c X_c^{\mathsf T}$'dir.
:::

::: solution exr:dmx-mean-imputation
$\Delta = \bar{x}_m - c$ olsun. Doldurulmuş sütunun ortalaması $\mu = (m \bar{x}_m + (n - m) c)/n$'dir, dolayısıyla $\bar{x}_m - \mu = (n - m)\Delta/n$ ve $c - \mu = -m \Delta/n$ olur. Gözlenen değerler $\sum_{i \le m}(x_i - \mu)^2 = (m - 1) s_m^2 + m (\bar{x}_m - \mu)^2$ verir. Doldurulan $n - m$ değeri de eklersek,
$$ (m - 1) s_m^2 + \frac{m (n - m)^2 + (n - m) m^2}{n^2} \Delta^2 = (m - 1) s_m^2 + \frac{m (n - m)}{n} \Delta^2 . $$
En küçük değer $c = \bar{x}_m$ iken, yani ortalama atamada alınır.
:::

::: solution exr:dmx-distance-concentration
@thm:dmx-distance-concentration ispatı kötü olayın olasılığını $n_d \tau^2/(d \delta^2)$ ile sınırlar ve bu, $n_d/d \to 0$ iken 0'a yakınsar. $a \le \xi \le b$ ise $0 \le y_k \le (b - a)^2$'dir ve Hoeffding eşitsizliği şunu verir:
$$ P\Big( \Big\lvert \frac1d \sum_k y_k - 2\sigma^2 \Big\rvert \ge \delta \Big) \le 2 \exp\Big( -\frac{2 d \delta^2}{(b - a)^4} \Big) . $$
$n_d$ nokta üzerinden birleşim sınırı $2 \exp(\log n_d - 2 d \delta^2/(b - a)^4)$ verir ve bu, $\log(n_d)/d \to 0$ iken 0'a yakınsar.
:::

::: solution exr:dmx-whitening
$w_i$'lerin ortalaması $L^{-1}(\frac1n \sum_i x_i - \bar{x}) = 0$'dır. Kovaryansları şudur:
$$ \frac{1}{n - 1} \sum_i L^{-1} (x_i - \bar{x})(x_i - \bar{x})^{\mathsf T} L^{-\mathsf T} = L^{-1} S L^{-\mathsf T} = L^{-1} L L^{\mathsf T} L^{-\mathsf T} = I . $$
$w_i - w_j = L^{-1}(x_i - x_j)$ olduğundan $\lVert w_i - w_j \rVert_2^2 = (x_i - x_j)^{\mathsf T} L^{-\mathsf T} L^{-1} (x_i - x_j) = (x_i - x_j)^{\mathsf T} S^{-1} (x_i - x_j)$ elde ederiz. Ortogonal bir $Q$, 0 ortalamasını korur, $I$ kovaryansını $Q I Q^{\mathsf T} = I$'ya götürür ve uzunlukları korur.

$P = \Lambda^{-1/2} V^{\mathsf T}$ olsun; böylece $P S P^{\mathsf T} = \Lambda^{-1/2} \Lambda \Lambda^{-1/2} = I$ olur. $Q = P L$ alın. O zaman $Q Q^{\mathsf T} = P L L^{\mathsf T} P^{\mathsf T} = P S P^{\mathsf T} = I$ ve $P(x_i - \bar{x}) = Q L^{-1}(x_i - \bar{x}) = Q w_i$ olur.
:::

::: solution exr:dmx-ball-volume
Birim yuvarın, $r^2 = x_1^2 + x_2^2 \le 1$ olan sabit bir $(x_1, x_2)$ noktasındaki kesiti, $\mathbb{R}^{d-2}$ içinde yarıçapı $\sqrt{1 - r^2}$ olan bir yuvardır ve hacmi $V_{d-2}(1 - r^2)^{(d-2)/2}$'dir. Kutupsal koordinatlarda
$$ V_d = V_{d-2} \int_0^{2\pi} \!\! \int_0^1 (1 - r^2)^{(d-2)/2} \, r \, dr \, d\theta = V_{d-2} \cdot 2\pi \cdot \frac1d . $$
Formül $V_d / V_{d-2} = \pi \, \Gamma(d/2)/\Gamma(d/2 + 1) = 2\pi/d$, yani aynı oranı verir. $\pi^{1/2}/\Gamma(3/2) = 2$ olduğundan $d = 1$ için, $\pi/\Gamma(2) = \pi$ olduğundan $d = 2$ için doğrudur. 2'şer adımlarla tümevarım onu her $d$ için ispatlar.

Stirling formülü, büyük $d$ için $\Gamma(d/2 + 1) \ge (d/(2e))^{d/2}$ verir, dolayısıyla $V_d \le (2\pi e/d)^{d/2} \to 0$ ve $V_d/2^d \le (\pi e/(2d))^{d/2} \to 0$ olur. Azalma için $f_d = V_d/2^d$ olsun. $\log \Gamma$ dışbükey olduğundan $\Gamma(x + \frac12) \le \Gamma(x)^{1/2} \Gamma(x + 1)^{1/2} = \Gamma(x + 1) x^{-1/2}$'dir. $x = d/2$ ile bu, $d \ge 2$ için $f_d / f_{d-1} = \frac{\sqrt\pi}{2} \Gamma(\frac{d+1}{2})/\Gamma(\frac d2 + 1) \le \sqrt{\pi/(2d)} < 1$ verir.
:::

::: solution exr:dmx-star
Üçgenler iki türdendir. Merkez ve iki yaprak için kenarlar 1, 1 ve 2'dir ve $2 \le 1 + 1$'dir. Üç yaprak için kenarlar 2, 2 ve 2'dir. Demek ki üçgen eşitsizliği sağlanır.

$\mathbb{R}^k$ içindeki $c, a_1, a_2, a_3$ noktalarının bu uzaklıklara sahip olduğunu varsayın. O zaman $\lVert a_1 - a_2 \rVert = 2 = \lVert a_1 - c \rVert + \lVert c - a_2 \rVert$ olur. Öklid normunun üçgen eşitsizliğinde eşitlik yalnızca $a_1 - c$ ve $c - a_2$ aynı yönü gösterdiğinde geçerlidir. Demek ki $c$, $a_1$'den $a_2$'ye giden doğru parçası üzerinde, ikisine de 1 uzaklığındadır ve $c = \frac12(a_1 + a_2)$'dir. Aynı yolla $c = \frac12(a_1 + a_3)$ olur. Buradan $a_2 = a_3$ çıkar ve bu, $\lVert a_2 - a_3 \rVert = 2$ ile çelişir.
:::

::: hint exr:dmx-schoenberg
Bir yön için @exr:dmx-gram-distance alıştırmasını kullanın. Öteki yön için $-\frac12 J D J = Y Y^{\mathsf T}$ olacak biçimde bir $Y \in \mathbb{R}^{n \times k}$ ile çarpanlara ayırın ve $d_{ii} = 0$'ı kullanarak $Y$'nin satırlarının uzaklık karelerinin $d_{ij}$ olduğunu gösterin.
:::

::: hint exr:dmx-rubin
Ortak yoğunluğu $f(X_{\mathrm{obs}}, X_{\mathrm{mis}} \mid \theta) \, g(R \mid X_{\mathrm{obs}}, X_{\mathrm{mis}}, \phi)$ olarak yazın ve $X_{\mathrm{mis}}$ üzerinden integral alın. MAR altında $g$ çarpanı integralin dışına çıkar. MNAR için, bir değer ancak ve ancak bir eşiği aştığında eksik olsun.
:::

::: solution exr:dmx-compute-shares
Penguenleri `examples/C5/dataset` ile yükleyin ve ölçümleri tam olan 342 kuşu tutun. Verinin her biçiminin kovaryansı üzerinde `examples/C5/describe` paketinin `Shares` ve `FirstDirection` fonksiyonlarını çağırın. Bu biçimler $X$, kütle sütunu 1000'e bölünmüş $X$ ve `Standardize` fonksiyonunun çıktısıdır. `TestFirstDirections` testi aşağıdaki sayıları kontrol eder.

| veri | yüzde olarak paylar | birinci doğrultu |
| --- | --- | --- |
| ham | 99.989, 0.008, 0.0025, 0.0004 | $(0.004, -0.001, 0.015, 1.000)$ |
| kütle kg cinsinden | 91.97, 6.94, 1.02, 0.07 | $(0.265, -0.078, 0.960, 0.048)$ |
| standartlaştırılmış | 68.84, 19.31, 9.13, 2.71 | $(0.455, -0.400, 0.576, 0.548)$ |

Gram cinsinden kütlenin varyansı açık farkla en büyüktür ve birinci doğrultu kütle eksenidir. Kilogram cinsinden en büyük varyans, 197.7 mm² ile yüzgecindir ve öne o geçer. Standartlaştırmadan sonra bütün değişkenler sayılır ve birinci doğrultu kuşun büyüklüğüdür.
:::

::: solution exr:dmx-lean
Gerçek matrisler için $X^{\mathsf H}$ eşlenik devriği devriktir ve bu yeniden yazmayı `simpa` yapar. Lemma, gerçek sayıların yıldızlı sıralı bir halka olmasını gerektirir ve ikinci import bu örneği verir.

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) : (Xᵀ * X).PosSemidef := by
  simpa using Matrix.posSemidef_conjTranspose_mul_self X
```
:::

::: solution exr:dmx-iris-correlation
En büyük korelasyon 0.963 ile taç yaprak uzunluğu ve taç yaprak genişliği arasındadır; onu 0.872 ile çanak yaprak uzunluğu ve taç yaprak uzunluğu izler. Türlerin içinde taç yaprak korelasyonu setosa için 0.332, versicolor için 0.787 ve virginica için 0.322'dir. Genel korelasyonun çoğu türler arasındaki farklardan gelir: setosa'nın küçük çiçeklerine karşı virginica'nın büyük çiçekleri.
:::

::: solution exr:dmx-penguin-mahalanobis
En uzak kuşlar şunlardır.

| tür | kuş sayısı | en büyük $d_M$ | gaga, derinlik, yüzgeç, kütle |
| --- | --- | --- | --- |
| Adelie | 151 | 3.92 | 34.6, 21.1, 198, 4400 |
| Chinstrap | 68 | 5.06 | 58.0, 17.8, 181, 3700 |
| Gentoo | 123 | 4.16 | 44.4, 17.3, 219, 5250 |

Chinstrap kuşunun gagası 58.0 mm ile türünün en uzunudur, yüzgeci ise 181 mm ile en kısaya yakındır. Türünde bu iki sütunun korelasyonu 0.47'dir, bu yüzden bu ikili enderdir, ama iki değerin hiçbiri olanaksız değildir. Bunun bir hata olup olmadığını yalnızca saha notları söyleyebilir; Mahalanobis uzaklığı bize hangi kuşu kontrol edeceğimizi söyler.
:::

::: solution exr:dmx-digits-ratio
Her $d$ için üç rastgele örneklem şu ortancaları verir.

| $d$ | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- |
| ortanca oran | 5.06-5.09 | 4.49-4.51 | 4.03-4.08 | 3.70-3.73 |

En küçük $d$ 10'dur. Bu anlamda rakam görüntülerinin uzaklıklarının yayılımı 64 değil, yaklaşık 10 bağımsız koordinatınki kadardır. Pikselleri birbirine güçlü biçimde bağımlıdır ve görüntüler düşük boyutlu bir kümenin yakınındadır. Bu yüzden en yakın komşular onlarda hâlâ işe yarar. 64 bağımsız koordinatla ortanca 1.61'e yakındır ve oran, @thm:dmx-distance-concentration teoreminin öngördüğü gibi 1'e doğru gider.
:::
