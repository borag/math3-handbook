---
title: Grafik dönüşümü
source: content/N10-dynamical-systems/03-stable-manifolds/02-stm-graph-transform.md
source_hash: "7c824c80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hadamard kararsız manifoldu bir yüzeyi ileri doğru iterek buldu [@hadamard1901]. $E^u$ gibi görünen herhangi bir yüzeyle başlayın: $E^u$ üzerinde, eğimi küçük bir grafik olsun. Sonra $f$'yi tekrar tekrar uygulayın. Görüntüler kararsız yönler boyunca uzar, kararlı yönler boyunca düzleşir ve kararsız manifolda yakınsar (@fig:stm-graph-transform). Bu kısım bu resmi bir büzülmeye çevirir.

## Kurulum

@sec:hgr-theorem kısmındaki gibi önce bütün $\mathbb{R}^n$ üzerinde çalışırız. $A$, $\mathbb{R}^n = E^s \oplus E^u$ ayrışımına sahip hiperbolik bir doğrusal dönüşüm olsun. $A_s$ ve $A_u$ onun $E^s$ ve $E^u$ üzerindeki kısıtlamaları olsun. @thm:hgr-adapted-norm içindeki $\lambda < 1$ sabitiyle bir uyarlanmış norm seçin, öyle ki
$$ \lVert A_s v \rVert \le \lambda \lVert v \rVert , \qquad \lVert A_u v \rVert \ge \lambda^{-1} \lVert v \rVert , \qquad \lVert x \rVert = \max\big( \lVert x_s \rVert, \lVert x_u \rVert \big) . $$
$F \colon \mathbb{R}^n \to \mathbb{R}^n$ sınırlı olsun, $F(0) = 0$ olsun ve Lipschitz sabiti $\delta$ olsun. $f = A + F$ alın. Şunu varsayarız:
$$ \delta < \tfrac12 (1 - \lambda) \qquad \text{ve} \qquad \delta \lVert A^{-1} \rVert < 1 . $$ {#eq:stm-small}
@lem:hgr-perturbation-homeomorphism gereğince ikinci koşul $f$'yi $\mathbb{R}^n$ üzerinde bir homeomorfizma yapar. @prop:hgr-cutoff gereğince, hiperbolik bir sabit noktanın yakınındaki bir $C^1$ dönüşüm, istediğimiz her $\delta > 0$ için $0$ yakınında böyle bir $f$ ile aynıdır. $f$'nin $E^s$ ve $E^u$ içindeki kısımlarını $f_s$ ve $f_u$ ile gösterin.

## Koniler

::: definition def:stm-cone (Koniler)
$\gamma > 0$ için $\gamma$ genişliğindeki *kararsız koni* ve *kararlı koni*
$$ C^u_\gamma = \{ v : \lVert v_s \rVert \le \gamma \lVert v_u \rVert \} , \qquad C^s_\gamma = \{ v : \lVert v_u \rVert \le \gamma \lVert v_s \rVert \} , $$
kümeleridir. $C^u = C^u_1$ ve $C^s = C^s_1$ yazılır. $x - y \in C$ olması $f(x) - f(y) \in C$ olmasını gerektiriyorsa $C$ konisine $f$'nin bir **değişmez koni**si (invariant cone) denir.
:::

$C^u$ konisi, kararsız yönde en az kararlı yöndeki kadar uzun olan vektörlerin kümesidir. Dışbükey bir küme değildir ama $E^u$'yu içerir ve $v \mapsto -v$ altında simetriktir. Tümleyeni, $\lVert v_u \rVert < \lVert v_s \rVert$ olan vektörlerin kümesidir ve $C^s$ içinde yer alır. Doğrusal $A$ dönüşümü bir vektörün kararlı kısmını küçültür ve kararsız kısmını uzatır, bu yüzden $C^u$'yu daha dar olan $C^u_{\lambda^2}$ konisine gönderir. Sonraki önerme, küçük bir pertürbasyonun bunun büyük kısmını koruduğunu söyler.

::: proposition prop:stm-cone-invariant (Değişmez koniler)
@eq:stm-small varsayılsın ve $\mu = \lambda^{-1} - \delta$ olsun. O zaman $\mu > 1$ ve $\lambda + \delta < 1$ olur. $x, y \in \mathbb{R}^n$, $v = x - y$ ve $w = f(x) - f(y)$ olsun.

1. $v \in C^u$ ise $w \in C^u$ olur ve $\lVert w_u \rVert \ge \mu \lVert v_u \rVert$ sağlanır.
2. $w \in C^s$ ise $v \in C^s$ olur ve $\lVert w_s \rVert \le (\lambda + \delta) \lVert v_s \rVert$ sağlanır.
:::

::: proof
$v \in C^u$ olsun, yani $\lVert v \rVert = \lVert v_u \rVert$. $w = Av + F(x) - F(y)$ ve $\lVert F(x) - F(y) \rVert \le \delta \lVert v \rVert$ olduğundan
$$ \lVert w_s \rVert \le \lambda \lVert v_s \rVert + \delta \lVert v_u \rVert \le (\lambda + \delta) \lVert v_u \rVert , \qquad \lVert w_u \rVert \ge \lambda^{-1} \lVert v_u \rVert - \delta \lVert v_u \rVert = \mu \lVert v_u \rVert . $$ {#eq:stm-cone-bounds}
Şimdi $2\delta < 1 - \lambda \le (1 - \lambda)(1 + \lambda)/\lambda = \lambda^{-1} - \lambda$ olduğundan $\lambda + \delta < \mu$ olur. Bu yüzden $v_u = 0$ değilse $\lVert w_s \rVert < \lVert w_u \rVert$ olur. $v_u = 0$ ise $v = 0$ ve $w = 0$ olur. Her iki durumda da $w \in C^u$ olur. Ayrıca $\delta < \frac12(1 - \lambda) < \lambda^{-1} - 1$ olduğundan $\mu > 1$ ve $\lambda + \delta < 1$ sağlanır.

Madde 2 için $v \notin C^s$ olduğunu varsayın, yani $\lVert v_u \rVert > \lVert v_s \rVert$. O zaman $v \in C^u$ ve $v_u \ne 0$ olur. Bu durumda @eq:stm-cone-bounds, $\lVert w_s \rVert \le (\lambda + \delta) \lVert v_u \rVert < \mu \lVert v_u \rVert \le \lVert w_u \rVert$ verir ve $w \notin C^s$ olur. Yani $w \in C^s$ olması $v \in C^s$ olmasını gerektirir. O zaman $\lVert v \rVert = \lVert v_s \rVert$ ve $\lVert w_s \rVert \le \lambda \lVert v_s \rVert + \delta \lVert v_s \rVert$ olur.
:::

Madde 1, $C^u$'nun bir değişmez koni olduğunu ve içindeki farkların $\mu$ çarpanıyla büyüdüğünü söyler. Madde 2 ise görüntüleri $C^s$ içinde olan farkların $\lambda + \delta$ çarpanıyla küçüldüğünü söyler. Bu yüzden geriye doğru izlendiklerinde büyürler (@fig:stm-cones).

::: figure fig:stm-cones {fig=n10-stm-cones panels=2 width=1.0}
$E^s$ yatay, $E^u$ düşey olan $A = \operatorname{diag}(\frac12, 2)$ için koniler ve maksimum norm. (a) Kararsız koni $C^u$ (açık renk) ve onun $\lVert E \rVert \le 0.2$ olan on iki $A + E$ matrisi altındaki görüntüleri (koyu renk, kenarları ince çizili). Hepsi $C^u_{0.39}$ konisinin (kesik çizgi) içindedir. (b) Kararlı koni $C^s$ ve onun aynı matrislerin tersleri altındaki görüntüleri. Hepsi $C^s_{0.45}$ konisinin (kesik çizgi) içindedir.
:::

## Grafik dönüşümü

$\Sigma$, $\sigma(0) = 0$ olan ve her $a, b$ için $\lVert \sigma(a) - \sigma(b) \rVert \le \lVert a - b \rVert$ sağlayan sınırlı $\sigma \colon E^u \to E^s$ dönüşümlerinin kümesi olsun. Uzaklığı $d(\sigma, \tau) = \sup_a \lVert \sigma(a) - \tau(a) \rVert$ alın. $\Sigma$ içindeki dönüşümlerin düzgün limiti yine $\Sigma$ içindedir, bu yüzden $\Sigma$, sınırlı sürekli dönüşümlerin Banach uzayının (@thm:nsp-ck-banach) kapalı bir alt kümesidir ve tamdır. $\sigma$'nın grafiği $\{ a + \sigma(a) : a \in E^u \}$ kümesidir. Grafiğin iki noktasının farkı $(a - b) + (\sigma(a) - \sigma(b))$ olur ve bu fark $C^u$ içindedir.

::: lemma lem:stm-graph-image (Bir grafiğin görüntüsü)
@eq:stm-small varsayılsın ve $\sigma \in \Sigma$ olsun. $g(a) = f_u(a + \sigma(a))$ dönüşümü $E^u$ üzerinde birebir örtendir ve $\lVert g(a) - g(b) \rVert \ge \mu \lVert a - b \rVert$ sağlar. $f$, $\sigma$'nın grafiğini
$$ \Gamma \sigma = f_s \circ (I + \sigma) \circ g^{-1} , $$ {#eq:stm-graph-transform}
dönüşümünün grafiği üzerine gönderir. Bu dönüşüm yine $\Sigma$ içindedir.
:::

::: proof
$a + \sigma(a)$ ve $b + \sigma(b)$ noktalarının farkı, kararsız kısmı $a - b$ olan bir $C^u$ vektörüdür. Bu yüzden @prop:stm-cone-invariant önermesinin 1. maddesi $\lVert g(a) - g(b) \rVert \ge \mu \lVert a - b \rVert$ verir ve $g$ birebirdir. Verilen bir $c \in E^u$ için $g(a) = c$ denklemini çözmek üzere onu $a = A_u^{-1} \big( c - F_u(a + \sigma(a)) \big)$ biçiminde yazın. Sağ taraf $a$ bakımından $\lambda \delta < 1$ sabitli bir büzülmedir. Bu yüzden @thm:cmap-banach gereğince bir çözümü vardır ve $g$ örtendir. $f(\text{grafik } \sigma)$ kümesinin bir noktası $f(a + \sigma(a)) = g(a) + f_s(a + \sigma(a))$ olur. $c = g(a)$ ile bu nokta $c + \Gamma\sigma(c)$ olur ve $f(\text{grafik } \sigma)$, $\Gamma\sigma$'nın grafiğidir.

@prop:stm-cone-invariant önermesinin 1. maddesi gereğince bu grafiğin herhangi iki noktasının farkı bir $C^u$ vektörüdür. Bu yüzden $\Gamma\sigma$'nın Lipschitz sabiti $1$'dir. $f(0) = 0$ olduğundan $g(0) = 0$ ve $\Gamma\sigma(0) = f_s(0) = 0$ olur. Son olarak $\lVert \Gamma\sigma(c) \rVert \le \lambda \sup \lVert \sigma \rVert + \sup \lVert F \rVert$ olduğundan $\Gamma\sigma$ sınırlıdır.
:::

::: definition def:stm-graph-transform (Grafik dönüşümü)
@eq:stm-graph-transform ile verilen ve $\sigma$'yı, grafiği $\sigma$'nın grafiğinin $f$ altındaki görüntüsü olan dönüşüme gönderen $\Gamma \colon \Sigma \to \Sigma$ dönüşümüne $f$'nin **grafik dönüşümü** (graph transform) denir.
:::

## Kararsız manifold

::: theorem thm:stm-unstable-manifold (Kararsız manifold teoremi)
$p$, $C^1$ difeomorfizması $f$'nin hiperbolik bir sabit noktası olsun, $A = Df(p)$ alın ve $A$'nın uyarlanmış normunu kullanın. Bir $r > 0$, bir $\mu > 1$ ve $\sigma(0) = 0$ olan, Lipschitz sabiti $1$ olan bir $\sigma \colon \{ a \in E^u : \lVert a \rVert \le r \} \to E^s$ dönüşümü vardır. Öyle ki $B_r = \{ x : \lVert x - p \rVert \le r \}$ yuvarı için
$$ W^u_{B_r}(p) = \{ p + a + \sigma(a) : \lVert a \rVert \le r \} , $$ {#eq:stm-local-graph}
olur ve her $x \in W^u_{B_r}(p)$ ile $k \ge 0$ için $\lVert f^{-k}(x) - p \rVert \le \mu^{-k} \lVert x - p \rVert$ sağlanır. Yerel kararlı küme $W^s_{B_r}(p)$ de aynı biçimde $E^s$ içindeki $r$ yarıçaplı yuvardan $E^u$'ya giden bir dönüşümün grafiğidir ve bu kümede $\lVert f^k(x) - p \rVert \le \mu^{-k} \lVert x - p \rVert$ olur.
:::

Önce $f = A + F$ için global bir sürümü ispatlarız.

::: proposition prop:stm-global-graph (Global grafik)
@eq:stm-small varsayılsın. Grafik dönüşümü, $\Sigma$ üzerinde $\lambda + 2\delta < 1$ sabitli bir büzülmedir. Sabit noktası olan $\sigma^*$'nın $W$ grafiği $f(W) = W$ koşulunu sağlar ve $W$, geri yörüngesi $(f^{-k}(x))_{k \ge 0}$ sınırlı olan $x$ noktalarının kümesidir. $x \in W$ için $\lVert f^{-k}(x) \rVert \le \mu^{-k} \lVert x \rVert$ olur.
:::

::: proof
$\sigma, \tau \in \Sigma$ olsun, $d(\sigma, \tau) = d$ ve $c \in E^u$ alın. $\sigma$'nın $g$ dönüşümü için $a = g^{-1}(c)$ olsun. O zaman $x = a + \sigma(a)$ için $f(x) = c + \Gamma\sigma(c)$ olur. $z = a + \tau(a)$ olsun, yani $\tau$ grafiğinin aynı $a$ üzerindeki noktası. $f(z) = c' + \Gamma\tau(c')$ yazın. $x - z = \sigma(a) - \tau(a)$ farkı $E^s$ içindedir ve normu en çok $d$'dir. Bu yüzden
$$ \lVert c - c' \rVert = \lVert F_u(x) - F_u(z) \rVert \le \delta d , \qquad \lVert \Gamma\sigma(c) - \Gamma\tau(c') \rVert = \lVert f_s(x) - f_s(z) \rVert \le (\lambda + \delta) d . $$
$\Gamma\tau$'nun Lipschitz sabiti $1$ olduğundan
$$ \lVert \Gamma\sigma(c) - \Gamma\tau(c) \rVert \le \lVert \Gamma\sigma(c) - \Gamma\tau(c') \rVert + \lVert \Gamma\tau(c') - \Gamma\tau(c) \rVert \le (\lambda + 2\delta) \, d . $$
@eq:stm-small gereğince $\lambda + 2\delta < 1$ olur ve @thm:cmap-banach sabit nokta $\sigma^*$'yı verir. Grafiği $W$, @lem:stm-graph-image gereğince $f(W) = W$ sağlar. $\sigma^*(0) = 0$ olduğundan $0 \in W$ olur.

$x \in W$ olsun. $f$ birebir ve $f(W) = W$ olduğundan $x_k = f^{-k}(x)$ geri yörüngesi $W$ içinde kalır. $W$'nun $x_{k+1}$ ve $0$ noktaları bir $C^u$ vektörü kadar farklıdır, bu yüzden @prop:stm-cone-invariant önermesinin 1. maddesi $\lVert (x_k)_u \rVert \ge \mu \lVert (x_{k+1})_u \rVert$ verir. $\lVert \sigma^*(a) \rVert \le \lVert a \rVert$ olduğundan $W$ üzerinde norm, kararsız kısmın normudur. Böylece $\lVert x_k \rVert \le \mu^{-k} \lVert x \rVert$ olur.

$x \notin W$ olsun, $y = x_u + \sigma^*(x_u) \in W$ alın ve $x_k = f^{-k}(x)$, $y_k = f^{-k}(y)$ yazın. $x - y$ farkı $E^s$ içinde sıfırdan farklı bir vektördür, bu yüzden $C^s$ içindedir. @prop:stm-cone-invariant önermesinin 2. maddesi ve $k$ üzerinden tümevarımla her $x_k - y_k$ farkı $C^s$ içindedir ve $\lVert (x_k - y_k)_s \rVert \ge (\lambda + \delta)^{-k} \lVert x - y \rVert$ olur; bu da sınırsızdır. $y_k \to 0$ olduğundan $x$'in geri yörüngesi sınırsızdır.
:::

::: proof (@thm:stm-unstable-manifold ispatı)
$p$'yi $0$'a taşıyın ve $f(x) = Ax + F(x)$ yazın. $\delta$'yı @eq:stm-small sağlayacak biçimde seçin. @prop:hgr-cutoff gereğince bir $\rho > 0$ ve $F$ ile $\rho$ yarıçaplı yuvar üzerinde aynı olan, Lipschitz sabiti $\delta$ olan sınırlı bir $\tilde F$ vardır. $\tilde f = A + \tilde F$ olsun. $\sigma^*$ ve $W$, $\tilde f$ için @prop:stm-global-graph ile verilsin. $B_r$ bu yuvarın ve $f$'nin tanım kümesinin içinde kalacak biçimde $r > 0$ seçin. $\sigma$, $\sigma^*$'nın $E^u$ içindeki $r$ yarıçaplı yuvara kısıtlaması olsun.

$x \in W \cap B_r$ ise $\lVert \tilde f^{-k}(x) \rVert \le \mu^{-k} \lVert x \rVert \le r$ olur. Yani $x$'in $\tilde f$ altındaki geri yörüngesi $\tilde f = f$ olan $B_r$ içinde kalır. Bu, $f$ altındaki geri yörüngedir ve $x \in W^u_{B_r}(0)$ olur. Tersine, $f$'nin $B_r$ içinde kalan bir geri yörüngesi, $B_r$ üzerinde $\tilde f = f$ ve $\tilde f$ birebir olduğundan $\tilde f$'nin bir geri yörüngesidir. Bu yörünge sınırlıdır, dolayısıyla $x \in W$ olur. Böylece $W^u_{B_r}(0) = W \cap B_r$ olur. $W$'nun $a + \sigma^*(a)$ noktasının normu $\lVert a \rVert$'dır, bu yüzden $W \cap B_r$, $\sigma$'nın grafiğidir. Bu da @eq:stm-local-graph eşitliğidir.

Kararlı küme için bunu $f^{-1}$'e uygulayın. Türevi $A^{-1}$ hiperboliktir, kararsız alt uzayı $E^s$, kararlı alt uzayı $E^u$'dur. Aynı uyarlanmış norm, aynı $\lambda$ ile bunun için de uygundur.
:::

İspat yapıcıdır: grafiği $E^u$ olan $\sigma_0 = 0$ ile başlayın ve $\Gamma$ uygulayın. $k$ adım sonra grafik, $W$'ya en çok $(\lambda + 2\delta)^k \sup \lVert \sigma_1 \rVert$ uzaklıktadır. Uygulamada $\Gamma\sigma$, $E^u$'nun tamamı üzerinde hesaplanmaz. Bunun yerine $E^u$'nun kısa bir parçası ileri doğru itilir; bu, aşağıdaki @alg:stm-unstable algoritmasıdır.

::: figure fig:stm-graph-transform {fig=n10-stm-graph-transform width=0.62}
$f^{-1}(x, y) = (2x, \, \frac12 y + \frac72 x^2)$ dönüşümünün grafik dönüşümü. $f^{-1}$'in $0$ noktasındaki kararsız manifoldu, @prop:stm-parabola içindeki $y = x^2$ parabolüdür (vurgulu). $y = -x/2$ grafiği ve onun grafik dönüşümü altındaki görüntüleri, açıktan koyuya, $\sigma_{k+1}(x) = \frac12 \sigma_k(x/2) + \frac78 x^2$ olmak üzere $y = \sigma_k(x)$ grafikleridir. Oklar ilk grafiğin bir noktasını görüntülerine bağlar.
:::

::: check chk:stm-graph-transform
1. $A = \operatorname{diag}(\frac12, 2)$ ve $F = 0$ için, $|m| \le 1$ olmak üzere $\sigma(a) = ma$ dönüşümünün grafik dönüşümünü ve yinelemelerini bulun.
2. @prop:stm-cone-invariant içinde, $v \in C^u$ için neden $\lVert v \rVert = \lVert v_u \rVert$ olur?
3. @fig:stm-graph-transform içindeki dönüşüm için, $\sigma_0(x) = -x/2$ alarak $\sigma_1$ ve $\sigma_2$'yi bulun ve $\sigma_k(x) \to x^2$ olduğunu gösterin.
:::
