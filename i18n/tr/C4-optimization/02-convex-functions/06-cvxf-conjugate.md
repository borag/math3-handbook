---
title: Dışbükey eşlenik
source: content/C4-optimization/02-convex-functions/06-cvxf-conjugate.md
source_hash: "17b1709c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dışbükey bir fonksiyon, altında kalan afin fonksiyonların supremumudur. Eşlenik bu afin fonksiyonları kaydeder: her $y$ eğimi için, grafiğin altında kalan ve eğimi $y$ olan en yüksek doğruyu verir. Bölüm 4'teki Lagrange dualitesi ve Bölüm 10'daki proksimal yöntemler bunun üzerine kuruludur.

## Tanım ve ilk örnekler

::: definition def:cvxf-conjugate (Dışbükey eşlenik)
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ has bir fonksiyon olsun. $f$'nin **dışbükey eşlenik**i (convex conjugate) şu fonksiyondur:
$$ f^*(y) = \sup_{x \in \operatorname{dom} f} \big( \langle y, x \rangle - f(x) \big) , \qquad y \in \mathbb{R}^n . $$ {#eq:cvxf-conjugate}
:::

::: lean def:cvxf-conjugate
:::

$x \mapsto \langle y, x \rangle - c$ afin fonksiyonu, ancak ve ancak her $x$ için $c \ge \langle y, x \rangle - f(x)$, yani $c \ge f^*(y)$ ise $f$'nin altında kalır. Bu yüzden $-f^*(y)$, eğimi $y$ olan ve $f$'nin grafiğinin altında kalan bir doğrunun düşey eksenle kesişim değerlerinin en büyüğüdür; @fig:cvxf-conjugate içindeki (a) resmi bunu gösterir. Her $x$ için $y \mapsto \langle y, x \rangle - f(x)$ fonksiyonu afindir. Bu nedenle $f^*$ afin fonksiyonların supremumudur ve $f$ dışbükey olmasa bile @prop:cvxf-supremum gereğince dışbükeydir. Epigrafı kapalı yarı uzayların kesişimidir, dolayısıyla kapalıdır.

::: figure fig:cvxf-conjugate {fig=c4-cvxf-conjugate width=0.95}
(a) $e^x$ fonksiyonu ve ona $x = \log 2$ noktasında değen, eğimi $2$ olan doğru. Doğru düşey ekseni $2 - 2 \log 2 \approx 0.614$ noktasında keser, dolayısıyla $f^*(2) = 2 \log 2 - 2 \approx -0.614$ olur. (b) $(x^2 - 1)^2$ çift kuyusu ve çift eşleniği, yani altında kalan en büyük dışbükey fonksiyon: $[-1, 1]$ üzerinde $0$'a, dışında kuyuya eşittir.
:::

$\mathbb{R}^n$ üzerinde türevlenebilir dışbükey bir $f$ için eşleniği bulmak bir analiz hesabıdır: @eq:cvxf-conjugate içindeki supremum, böyle bir $x$ varsa, @prop:cvxf-minimizers gereğince $\nabla f(x) = y$ olan noktada alınır.

1. $f(x) = \frac12 \lVert x \rVert^2$. Supremum $x = y$ noktasında alınır ve $f^*(y) = \frac12 \lVert y \rVert^2$ olur. Eşleniğine eşit olan tek fonksiyon budur (@exr:cvxf-self-conjugate).
2. $A$ simetrik pozitif tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} A x$. Supremum $x = A^{-1} y$ noktasında alınır ve $f^*(y) = \frac12 y^{\mathsf T} A^{-1} y$ olur.
3. $\mathbb{R}$ üzerinde $f(x) = e^x$. $y > 0$ için supremum $x = \log y$ noktasında alınır ve $f^*(y) = y \log y - y$ olur. $y = 0$ için değer $\sup_x (-e^x) = 0$'dır. $y < 0$ için değer $+\infty$'dur, çünkü $x \to -\infty$ iken $yx - e^x \to \infty$ olur.
4. Boş olmayan bir $C$ kümesinin $\iota_C$ gösterge fonksiyonu için $\iota_C^*(y) = \sup_{x \in C} \langle y, x \rangle$ olur. Bu, @sec:cvxf-operations kısmındaki, $C$'nin destek fonksiyonudur.
5. Bir $\lVert \cdot \rVert$ normunun eşleniği $\iota_B$'dir. Burada $\iota_B$, $\lVert y \rVert_* = \sup_{\lVert x \rVert \le 1} \langle y, x \rangle$ dual normunun birim yuvarı $B = \{ y : \lVert y \rVert_* \le 1 \}$'in gösterge fonksiyonudur. Öklid normu için dual norm aynı normdur; 1-normunun duali maksimum normudur (@exr:cvxf-norm-conjugate).
6. @def:cvxf-log-sum-exp içindeki $\operatorname{lse}$ fonksiyonunun eşleniği, $\Delta_n$ simpleksi üzerinde $\sum_i y_i \log y_i$ ve dışında $+\infty$'dur. Burada $0 \log 0 = 0$ alınır. Bu, $y$ olasılık vektörünün entropisinin negatifidir.

Tanım, **Fenchel-Young eşitsizliği**ni (Fenchel-Young inequality) hemen verir: her $x$ ve $y$ için şu geçerlidir:
$$ f(x) + f^*(y) \ge \langle x, y \rangle . $$ {#eq:cvxf-fenchel-young}
$f(x) = \frac12 x^2$ için bu, $\frac12 x^2 + \frac12 y^2 \ge xy$ olur. $p > 1$ olmak üzere $f(x) = \lvert x \rvert^p / p$ için eşlenik, $\frac1p + \frac1q = 1$ ile $\lvert y \rvert^q / q$'dur. @eq:cvxf-fenchel-young eşitsizliği de bu durumda Young eşitsizliğidir: $x, y \ge 0$ için $xy \le \frac{x^p}{p} + \frac{y^q}{q}$. Bu, Hölder eşitsizliğinin ispatındaki bir adımdır.

::: proposition prop:cvxf-fenchel-young-equality (Fenchel-Young'da eşitlik)
$f$ dışbükey ve has olsun, $x \in \operatorname{dom} f$ olsun. O zaman ancak ve ancak $y \in \partial f(x)$ ise $f(x) + f^*(y) = \langle x, y \rangle$ olur.
:::

::: proof
Eşitlik, her $z$ için $\langle y, x \rangle - f(x) \ge \langle y, z \rangle - f(z)$ olduğunu, yani her $z$ için $f(z) \ge f(x) + \langle y, z - x \rangle$ olduğunu söyler. Bu, @eq:cvxf-subgradient ile aynıdır.
:::

::: lean prop:cvxf-fenchel-young-equality
:::

## Çift eşlenik

$f^*$'ın eşleniği, *çift eşlenik* $f^{**}$'dır. @eq:cvxf-fenchel-young gereğince her $y$ için $\langle x, y \rangle - f^*(y) \le f(x)$ olur, dolayısıyla $f^{**} \le f$ olur. $f$'nin altında kalan bir afin fonksiyon varsa, $f^{**}$ bu tür bütün fonksiyonların supremumudur. @fig:cvxf-conjugate (b) içindeki çift kuyu için bu, dışbükey zarftır, yani $f$'nin altında kalan en büyük dışbükey fonksiyondur. $[-1, 1]$ üzerinde kuyu $0$'ın üstündedir ve $0$ yatay doğrusu orada en iyi afin alt sınırdır. Epigrafı kapalı bir küme olan fonksiyona *kapalı* denir. Fenchel-Moreau teoremi, $f^{**} = f$ için gerekenin tam da dışbükeylik ve kapalılık olduğunu söyler.

::: theorem thm:cvxf-biconjugate (Fenchel-Moreau) {lean="none: Mathlib writes a closed convex function as a supremum of affine maps only when its domain is closed, so the general form needs more work"}
$f$ has, dışbükey ve kapalı olsun. O zaman $f^{**} = f$ olur.
:::

::: proof
$f^{**} \le f$ olduğunu biliyoruz. Bir $x_0$ için $f^{**}(x_0) < f(x_0)$ olduğunu varsayalım ve $f^{**}(x_0) < r < f(x_0)$ olacak şekilde bir $r$ sayısı seçelim. $(x_0, r)$ noktası, kapalı dışbükey $\operatorname{epi} f$ kümesinde değildir. $\mathbb{R}^{n+1}$ içinde @thm:cvxs-separation gereğince şu koşulu sağlayan bir $(a, \alpha)$ ve bir $\beta$ sayısı vardır:
$$ \langle a, x \rangle + \alpha s \le \beta < \langle a, x_0 \rangle + \alpha r \qquad \text{şu noktaların her biri için: } (x, s) \in \operatorname{epi} f . $$
$s$ büyürken sol taraf en çok $\beta$ kalır, dolayısıyla $\alpha \le 0$ olur.

$\alpha < 0$ ise $-\alpha$'ya bölün ve $y = -a / \alpha$ alın. O zaman her $(x, s) \in \operatorname{epi} f$ için $\langle y, x \rangle - s \le \beta / (-\alpha) < \langle y, x_0 \rangle - r$ olur. $s = f(x)$ ile bu, $f^*(y) < \langle y, x_0 \rangle - r$ verir, dolayısıyla $f^{**}(x_0) \ge \langle y, x_0 \rangle - f^*(y) > r$ olur. Bu, $r$'nin seçimiyle çelişir.

$\alpha = 0$ ise her $x \in \operatorname{dom} f$ için $\langle a, x \rangle \le \beta < \langle a, x_0 \rangle$ olur, dolayısıyla $x_0 \notin \operatorname{dom} f$ olur. $f^*$ has olduğu için $f^*(y_0) < \infty$ olan bir $y_0$ seçin. $t > 0$ için $y_0 + t a$ eğimi şunu verir:
$$ f^*(y_0 + ta) = \sup_{x} \big( \langle y_0, x \rangle - f(x) + t \langle a, x \rangle \big) \le f^*(y_0) + t \sup_{x \in \operatorname{dom} f} \langle a, x \rangle . $$
Böylece $f^{**}(x_0) \ge \langle y_0 + ta, x_0 \rangle - f^*(y_0) - t \sup_{x \in \operatorname{dom} f} \langle a, x \rangle$ olur. $t$'nin katsayısı en az $\langle a, x_0 \rangle - \beta > 0$'dır, dolayısıyla $f^{**}(x_0) = +\infty$ olur. Yine $f^{**}(x_0) \ge r$ çıkar ve bu bir çelişkidir.

$f^*$'ın has olduğunu kullandık. $f$ has olduğu için $f^* > -\infty$'dur. $f^*(y_0) < \infty$ olan bir $y_0$ bulmak için, bir $x_1 \in \operatorname{dom} f$ noktası ve $r < f(x_1)$ için $(x_1, r)$ noktasını $\operatorname{epi} f$'den ayırın. Burada $x_1 \in \operatorname{dom} f$ olduğundan $\alpha = 0$ olamaz ve ilk durum $f^*(y) < \infty$ olan bir $y$ verir.
:::

@prop:cvxf-fenchel-young-equality ve teorem gereğince, $f$ has, dışbükey ve kapalı ise şu denklik geçerlidir:
$$ y \in \partial f(x) \iff x \in \partial f^*(y) . $$ {#eq:cvxf-inverse-subgradient}
$f^*$'ın alt diferansiyeli, $f$'ninkinin tersidir. $A$ pozitif tanımlı olmak üzere $f = \frac12 x^{\mathsf T} A x$ için $\nabla f(x) = Ax$ ve $\nabla f^*(y) = A^{-1} y$ olur. Bu takas, @sec:cvxf-strong-smooth kısmındaki iki sabitin de yerini değiştirir. Kapalı, has ve dışbükey bir $f$, ancak ve ancak $f^*$ türevlenebilir ve $\frac{1}{\mu}$-pürüzsüz ise $\mu$-kuvvetli dışbükeydir (yani $f - \frac{\mu}{2} \lVert x \rVert^2$ dışbükeydir) [@rockafellar1998, Önerme 12.60]. Bölüm 4, kuvvetli dışbükey bir problemin dualini pürüzsüz yapmak için bu takası kullanır.

## Ayrık Legendre dönüşümü

Bilgisayarda $f$, $x_1 < \dots < x_n$ noktalarında bilinir ve eşlenik $s_1 < \dots < s_m$ eğimlerinde istenir. Her $j$ için $\max_i (s_j x_i - f(x_i))$ değerinin doğrudan hesabı $nm$ işleme mal olur. Lucet'nin yöntemi [@lucet1997] $O(n + m)$ işleme mal olur. $i$ üzerindeki maksimum, $(x_i, f(x_i))$ noktalarının alt dışbükey örtüsünün bir köşesinde alınır. Bu örtü, A. Andrew'un yöntemiyle tek geçişte bulunur (@sec:cvxs-hulls). $s_j$ eğimi büyüdükçe, eğimi $s_j$ olan doğrunun örtüye değdiği köşe sağa kayar. Böylece $j$ eğimler üzerinde ilerlerken tek bir işaretçi örtü boyunca yürür.

```go file=examples/C4/convfn/convfn.go region=legendre
// move right while the next edge of the hull is not steeper than s_j
for k+1 < len(h) && f[h[k+1]]-f[h[k]] <= sj*(x[h[k+1]]-x[h[k]]) {
    k++
}
g[j] = sj*x[h[k]] - f[h[k]] // the line of slope s_j through the vertex h_k lies below all the points
```

`convfn` paketinin `Conjugate` fonksiyonu bu yöntemi çalıştırır. Testleri, $[-5, 5]$ üzerinde $\frac12 x^2$ örneklerinin eşleniğinin $10^{-12}$ hassasiyetle $\frac12 s^2$ olduğunu ve @fig:cvxf-conjugate (b) içindeki çift kuyunun çift eşleniğinin $10^{-13}$ hassasiyetle kendi zarfı olduğunu kontrol eder.

::: check chk:cvxf-conjugate
$\mathbb{R}$ üzerinde $f(x) = \lvert x \rvert$ fonksiyonunun ve $x > 0$ için $f(x) = -\log x$ fonksiyonunun eşleniğini hesaplayın. İkincisi için Fenchel-Young eşitsizliğini $x = 2$, $y = -1$ noktasında kontrol edin.
:::
