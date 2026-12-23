---
title: "Riesz ve Thorin teoremi"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/03-hip-riesz-thorin.md
source_hash: "d932ca39"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\lVert Tf \rVert_q$ için bir sınır, $\lVert h \rVert_{q'} \le 1$ olan $\int (Tf) h \, d\nu$ sayıları için bir sınırdır. Sıradaki lemma gereğince basit $h$ fonksiyonları yeter.

::: lemma lem:hip-converse (Hölder eşitsizliğinin karşıtı) {lean="none: Mathlib has isGreatest_Lp for finite sums, but not this statement for measures"}
$\nu$ $\sigma$-sonlu ve $1 \le q \le \infty$ olsun. $g$, $Y$ üzerinde ölçülebilir ve ölçüsü sonlu olan her küme üzerinde integrallenebilir olsun ve bütün $h \in S(\nu)$'ler için $\big| \int g h \, d\nu \big| \le K \lVert h \rVert_{q'}$ olduğunu varsayın. O zaman $\lVert g \rVert_q \le K$'dir.
:::

::: proof
$Y_1 \subseteq Y_2 \subseteq \cdots$, birleşimi $Y$ olan sonlu ölçülü kümeler olsun. $Y_n$'nin dışında sıfır olan sınırlı ölçülebilir bir $h$ fonksiyonu, orada sıfır olan basit fonksiyonların düzgün limitidir. Demek ki sınır $h$ için de geçerlidir.

$E_n = Y_n \cap \{ |g| \le n \}$ ve $g_n = g 1_{E_n}$ olsun. $w \ne 0$ için $\operatorname{sgn} w = w / |w|$ ve $\operatorname{sgn} 0 = 0$ yazın. $q < \infty$ ise $h = \overline{\operatorname{sgn} g_n} \, |g_n|^{q-1}$ alırız. O zaman $\int g h = \lVert g_n \rVert_q^q$'dur. $q > 1$ ise $\lVert h \rVert_{q'} = \lVert g_n \rVert_q^{q-1}$'dir ve $q = 1$ ise $\lVert h \rVert_\infty \le 1$'dir. Demek ki $\lVert g_n \rVert_q \le K$'dir ve monoton yakınsaklık $\lVert g \rVert_q \le K$ verir.

$q = \infty$ olsun. $\{ |g| > K \}$'nın ölçüsü pozitif olsaydı, $0 < \nu(B) < \infty$ olan ve üzerinde $|g| \ge K + \delta$ olan bir $B \subseteq E_n$ kümesi, bir $\delta > 0$ ve bir $n$ ile birlikte bulunurdu. $h = \overline{\operatorname{sgn} g} \, 1_B$ için $\int g h \ge (K + \delta) \nu(B) = (K + \delta) \lVert h \rVert_1$ elde ederdik; bu bir çelişkidir.
:::

::: theorem thm:hip-riesz-thorin (Riesz-Thorin teoremi) {lean="none: new; Mathlib has the three lines theorem but no interpolation of operators"}
$\nu$ $\sigma$-sonlu ve $1 \le p_0, p_1, q_0, q_1 \le \infty$ olsun. $T$, karmaşık fonksiyonların $L^{p_0}(\mu) + L^{p_1}(\mu)$ uzayından $Y$ üzerindeki ölçülebilir fonksiyonlara, şunları sağlayan doğrusal bir dönüşüm olsun:
$$ \lVert Tf \rVert_{q_0} \le M_0 \lVert f \rVert_{p_0} \quad (f \in L^{p_0}) , \qquad \lVert Tf \rVert_{q_1} \le M_1 \lVert f \rVert_{p_1} \quad (f \in L^{p_1}) . $$
$0 < \theta < 1$ olsun ve $p$ ile $q$, @eq:hip-theta içindeki gibi olsun. O zaman $L^p(\mu) \subseteq L^{p_0}(\mu) + L^{p_1}(\mu)$'dür ve
$$ \lVert Tf \rVert_q \le M_0^{1 - \theta} M_1^{\theta} \, \lVert f \rVert_p \qquad (f \in L^p(\mu)) . $$ {#eq:hip-riesz-thorin}
:::

İspat $f$'yi analitik bir yol boyunca hareket ettirir. $|f|^{p/p_0}$ fonksiyonu $L^{p_0}$'dadır ve $|f|^{p/p_1}$, $L^{p_1}$'dedir. Bu yüzden şerit boyunca $|f|$'nin üssünü $\frac{p}{p_0}$'dan $\frac{p}{p_1}$'e değiştirir ve $f$'nin argümanını sabit tutarız. Düşey bir doğru üzerinde yalnızca $|f|^{P(z)}$'nin argümanı değişir. Burada skalerler karmaşık olmalıdır.

::: proof
*$p_0 = p_1$ durumu.* O zaman $p = p_0$'dır ve $f \in L^p$ için $Tf$, $L^{q_0}$'da ve $L^{q_1}$'dedir. @eq:hip-log-convex gereğince $\lVert Tf \rVert_q \le \lVert Tf \rVert_{q_0}^{1-\theta} \lVert Tf \rVert_{q_1}^{\theta}$'dır ve bu, en çok @eq:hip-riesz-thorin eşitsizliğinin sağ tarafıdır. Bundan sonra $p_0 \ne p_1$'dir, dolayısıyla $1 < p < \infty$'dur.

*Basit fonksiyonlar.* $\lVert f \rVert_p = 1$ olan $f \in S(\mu)$ ve $\lVert h \rVert_{q'} = 1$ olan $h \in S(\nu)$ olsun. Şöyle yazın:
$$ f = \sum_k |a_k| e^{i \alpha_k} 1_{A_k} , \qquad h = \sum_l |b_l| e^{i \beta_l} 1_{B_l} , $$
bunlar sıfırdan farklı $a_k, b_l$ sayılarıyla, ayrık $A_k$ kümeleri ve ayrık $B_l$ kümeleriyle sonlu toplamlardır ve kümelerin hepsinin ölçüsü sonludur. $z \in S$ için
$$ P(z) = p \Big( \frac{1 - z}{p_0} + \frac{z}{p_1} \Big) , \qquad Q(z) = q' \Big( \frac{1 - z}{q_0'} + \frac{z}{q_1'} \Big) , $$
ve $q' = \infty$ ise $Q(z) = 1$ olsun. O zaman $P(\theta) = Q(\theta) = 1$'dir, çünkü @eq:hip-theta, $\frac{1}{q'}$ için aynı bağıntıyı gerektirir. Şunlar olsun:
$$ f_z = \sum_k |a_k|^{P(z)} e^{i \alpha_k} 1_{A_k} , \qquad h_z = \sum_l |b_l|^{Q(z)} e^{i \beta_l} 1_{B_l} , \qquad F(z) = \int_Y (T f_z) \, h_z \, d\nu . $$
$T$ doğrusal olduğundan
$$ F(z) = \sum_{k, l} |a_k|^{P(z)} |b_l|^{Q(z)} e^{i (\alpha_k + \beta_l)} \int_{B_l} T 1_{A_k} \, d\nu . $$
İntegraller sonludur, çünkü $T 1_{A_k} \in L^{q_0}(\nu)$ ve $\nu(B_l) < \infty$'dur. Demek ki $F$, $\lambda$ gerçek olmak üzere $c \, e^{\lambda z}$ terimlerinin sonlu bir toplamıdır. Tam fonksiyondur ve $S$ üzerinde sınırlıdır.

*İki kenar.* $z = iy$ olsun. $p_0 < \infty$ ise $\operatorname{Re} P(iy) = \frac{p}{p_0}$'dır, dolayısıyla $|f_{iy}|^{p_0} = |f|^p$ ve $\lVert f_{iy} \rVert_{p_0} = 1$'dir. $p_0 = \infty$ ise $\operatorname{Re} P(iy) = 0$'dır, dolayısıyla $|f_{iy}| \le 1$'dir. Aynı biçimde $\lVert h_{iy} \rVert_{q_0'} \le 1$'dir. ($q' = \infty$ ise $q_0 = q_1 = 1$ ve $h_z = h$'dir.) Hölder eşitsizliği ve $T$ için birinci sınır $|F(iy)| \le \lVert T f_{iy} \rVert_{q_0} \lVert h_{iy} \rVert_{q_0'} \le M_0$ verir. $z = 1 + iy$'deki aynı hesap $|F(1 + iy)| \le M_1$ verir. @thm:hip-three-lines gereğince $\big| \int_Y (Tf) h \, d\nu \big| = |F(\theta)| \le M_0^{1 - \theta} M_1^{\theta}$'dır. Bu, $L^{q'}$'deki normu $1$ olan bütün $h \in S(\nu)$'ler için geçerlidir ve $Tf$, ölçüsü sonlu olan kümeler üzerinde integrallenebilirdir. Demek ki @lem:hip-converse, $f \in S(\mu)$ için @eq:hip-riesz-thorin eşitsizliğini verir.

*$L^p$'nin tümü.* $p_0 < p < p_1$ olduğunu varsayabiliriz; değilse iki uç noktanın yerlerini değiştirin ve $\theta$'nın yerine $1 - \theta$ koyun. $f \in L^p(\mu)$ ve $E = \{ |f| > 1 \}$ olsun ve $g = f 1_E$ ve $h = f - g$ ile $f = g + h$ yazın. O zaman $|g|^{p_0} \le |f|^p$'dir, $p_1 < \infty$ ise $|h|^{p_1} \le |f|^p$'dir ve $|h| \le 1$'dir. Demek ki $g \in L^{p_0}$ ve $h \in L^{p_1}$'dir ve bu, kapsamayı ispatlar.

$|s_n| \le |f|$ ve $s_n \to f$ olan, yakınsaması $|f| \le 1$ olan küme üzerinde düzgün olan $s_n$ basit fonksiyonlarını seçin. $s_n$ basit ve $L^p$'de olduğundan $S(\mu)$'dedir. $g_n = s_n 1_E$ ve $h_n = s_n - g_n$ olsun. O zaman $|g_n - g|^{p_0} \le 2^{p_0} |f|^p$'dir, dolayısıyla baskın yakınsaklık gereğince $L^{p_0}$'da $g_n \to g$'dir. Aynı biçimde $L^{p_1}$'de $h_n \to h$'dir; $p_1 = \infty$ ise bu, düzgün yakınsaklık gereğincedir. Buna göre $L^{q_0}$'da $T g_n \to T g$ ve $L^{q_1}$'de $T h_n \to T h$'dir. İki durumda da bir alt dizi hemen her yerde yakınsar, dolayısıyla onun boyunca hemen her yerde $T s_n \to T f$'dir. Fatou lemması gereğince (ya da $q = \infty$ ise doğrudan)
$$ \lVert T f \rVert_q \le \liminf_n \lVert T s_n \rVert_q \le M_0^{1-\theta} M_1^{\theta} \liminf_n \lVert s_n \rVert_p \le M_0^{1-\theta} M_1^{\theta} \lVert f \rVert_p . $$
:::

**Riesz-Thorin teoremi** (Riesz-Thorin theorem) gereğince, $\nu$ $\sigma$-sonluysa $S(\mu)$ üzerindeki doğrusal bir operatörün tip diyagramı dışbükeydir ve normun logaritması onun üzerinde dışbükey bir fonksiyondur.

::: remark rem:hip-extension (Basit fonksiyonlar üzerindeki operatörler)
$T$ yalnızca $S(\mu)$ üzerinde, oradaki iki sınırla tanımlıysa ispat, $S(\mu)$ üzerinde @eq:hip-riesz-thorin eşitsizliğini verir. $p < \infty$ için bu uzay $L^p(\mu)$'de yoğundur, dolayısıyla $T$'nin sınırlı bir $L^p(\mu) \to L^q(\nu)$ operatörüne yalnız bir genişlemesi vardır. $r < \infty$ ile $L^r(\mu)$ üzerindeki ikinci bir böyle genişleme, $L^p \cap L^r$ üzerinde onunla uyuşur, çünkü son adımın $s_n$ fonksiyonları iki normda da $f$'ye yakınsar.
:::

## Hausdorff-Young eşitsizliği

N8'in @thm:plch-hausdorff-young teoreminde dışarıda bıraktığı ispat buradadır. N8'in dönüşümü için $\mathcal{F} f = \hat f$ yazarız.

::: corollary cor:hip-hausdorff-young (Hausdorff-Young eşitsizliği) {lean="none: Mathlib has the transform on L1 and on L2, but not this inequality"}
$1 \le p \le 2$ ve $f \in L^p(\mathbb{R}^n)$ olsun. O zaman $\lVert \mathcal{F} f \rVert_{p'} \le \lVert f \rVert_p$'dir.
:::

::: proof
$\mathcal{F}$ dönüşümü $L^1(\mathbb{R}^n) + L^2(\mathbb{R}^n)$ üzerinde doğrusaldır; $\lVert \mathcal{F} f \rVert_\infty \le \lVert f \rVert_1$ ve $\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$'dir. $1 < p < 2$ için @thm:hip-riesz-thorin teoremini $p_0 = 1$, $q_0 = \infty$, $p_1 = q_1 = 2$, $M_0 = M_1 = 1$ ve $\theta = 2 - \frac2p$ ile uygularız. O zaman $1 - \theta + \frac{\theta}{2} = \frac1p$ ve $\frac{\theta}{2} = 1 - \frac1p = \frac{1}{p'}$'dür.
:::

Aynı ispat Fourier serileri için $\lVert \hat f \rVert_{\ell^{p'}} \le \lVert f \rVert_{L^p(\mathbb{T})}$ verir ve $f = 1$ için eşitlik vardır. $\mathbb{R}^n$ üzerinde $1$ sabiti en iyisi değildir.

::: example ex:hip-gaussian (Gauss fonksiyonları)
$\mathbb{R}^n$ üzerinde $f(x) = e^{-\pi |x|^2}$ olsun. O zaman $\hat f = f$ (@thm:ftr-gaussian) ve $\lVert f \rVert_p = p^{-n/(2p)}$'dir. Demek ki
$$ \frac{\lVert \hat f \rVert_{p'}}{\lVert f \rVert_p} = \bigg( \frac{p^{1/p}}{(p')^{1/p'}} \bigg)^{n/2} . $$
$n = 1$ için bu, $p = \frac43$'te $0.9367$ ve $p = \frac32$'de $0.9532$'dir. Açılıştaki blok $p = \frac43$'te $0.9036$ verdi. Beckner, yukarıdaki oranın $\mathcal{F}$'nin $L^p$'den $L^{p'}$'ye normu olduğunu ispatladı [@beckner1975]; bkz. @exr:hip-beckner.
:::

## Gerçek skalerler yetmez

$T$ gerçek fonksiyonları gerçek fonksiyonlara götürsün ve iki sınırını yalnızca gerçek fonksiyonlar için bildiğimizi varsayın. $f = u + iv$ için $\lVert Tf \rVert_{q_j} \le \lVert Tu \rVert_{q_j} + \lVert Tv \rVert_{q_j} \le 2 M_j \lVert f \rVert_{p_j}$'dir, dolayısıyla teorem fazladan bir $2$ çarpanıyla geçerlidir. Fazladan bir çarpan gereklidir.

::: example ex:hip-real-complex (Boyutu 2 olan bir matris)
$A = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ olsun, dolayısıyla $Ax = (x_1 + x_2, x_1 - x_2)$'dir.

*$\ell^\infty$'dan $\ell^1$'e.* Gerçek sayılar için $|x_1 + x_2| + |x_1 - x_2| = 2 \max(|x_1|, |x_2|)$'dir, dolayısıyla gerçek skalerlerle norm $2$'dir. Karmaşık skalerlerle $(1, i)$ vektörü $2 |1 + i| = 2 \sqrt2$ verir. Norm budur, çünkü $|x_1 + x_2| + |x_1 - x_2| \le \sqrt2 \, (|x_1 + x_2|^2 + |x_1 - x_2|^2)^{1/2} = 2 \, (|x_1|^2 + |x_2|^2)^{1/2}$'dir.

*$\ell^2$'den $\ell^2$'ye* iki durumda da $\lVert Ax \rVert_2 = \sqrt2 \, \lVert x \rVert_2$'dir. *$\ell^1$'den $\ell^\infty$'a* norm, bir elemanın en büyük modülü olan $1$'dir.

*$\ell^4$'ten $\ell^{4/3}$'e.* Bu, ilk ikisinin orta noktasıdır. Karmaşık skalerlerle teorem $(2 \sqrt2)^{1/2} (\sqrt2)^{1/2} = 2$ sınırını verir ve $(1, i)$ vektörü ona ulaşır. Gerçek skalerler için teorem $2^{1/2} (\sqrt2)^{1/2} = 2^{3/4} = 1.6818$ verirdi. Şimdi $\varphi = \frac{1 + \sqrt5}{2}$ ve $x = (\varphi, 1)$ olsun. O zaman $Ax = (\varphi^2, \varphi^{-1})$'dir. $\varphi^4 + 1 = 3 \varphi^2$ olduğundan
$$ \lVert x \rVert_4^4 = 3 \varphi^2 , \qquad \lVert Ax \rVert_{4/3}^{4/3} = \varphi^{8/3} + \varphi^{-4/3} = \varphi^{-4/3} (\varphi^4 + 1) = 3 \varphi^{2/3} , $$
ve $\lVert Ax \rVert_{4/3} / \lVert x \rVert_4 = 3^{3/4} \varphi^{1/2} / (3^{1/4} \varphi^{1/2}) = \sqrt3 = 1.7321$'dir. Bu, $1.6818$'in üstündedir ve gerçek skalerlerle norm budur (aşağıdaki üçüncü soru).
:::

@fig:hip-real-complex, iki normu $\ell^\infty \to \ell^1$'den $\ell^2 \to \ell^2$'ye giden doğru parçasının tümü üzerinde izler.

::: figure fig:hip-real-complex {fig=n13-hip-real-complex width=0.75}
Matrisin, $0 \le \frac1p \le \frac12$ için $\ell^p$'den $\ell^{p'}$'ye normu, logaritmik bir ölçekte. Karmaşık skalerlerle norm $2^{3/2 - 2/p}$'dir, yani bir doğrudur. Gerçek skalerlerle kendi kirişinin üstündedir. $\frac1p = \frac14$'te üç değer $2$, $\sqrt3$ ve $2^{3/4}$'tür.
:::

::: check chk:hip-riesz-thorin
1. Doğrusal bir operatör, normu en çok $8$ olmak üzere $L^1$'i $L^2$'ye ve normu en çok $1$ olmak üzere $L^3$'ü $L^6$'ya götürür. $\theta = \frac13$ için hangi sınır çıkar?
2. İspat, $T$'nin doğrusal olduğunu nerede kullanır?
3. @ex:hip-real-complex içindeki matrisin, gerçek skalerlerle, $\ell^4$'ten $\ell^{4/3}$'e normunun $\sqrt3$ olduğunu gösterin.
:::
