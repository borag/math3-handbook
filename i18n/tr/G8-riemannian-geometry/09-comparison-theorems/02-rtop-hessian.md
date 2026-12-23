---
title: "Sturm karşılaştırması ve Hesse formu"
source: content/G8-riemannian-geometry/09-comparison-theorems/02-rtop-hessian.md
source_hash: "adc9319b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İkinci mertebeden iki denklem

::: lemma lem:rtop-sturm (Sturm karşılaştırması)
$0 < b \le \infty$ olmak üzere $K \ge \kappa$, $[0, b)$ üzerinde sürekli fonksiyonlar olsun. $f$ ve $g$, $[0, b)$ üzerinde sürekli ve başlangıç verileri aynı olsun: $t \to 0$ iken ya $f, g \to 0$ ve $f', g' \to 1$ ya da $f, g \to 1$ ve $f', g' \to 0$. $(0, b)$ üzerinde şunları varsayalım:

1. $f$ pozitif ve $C^2$ sınıfındandır ve $f'' + Kf \le 0$'dır;
2. $g$, $g(t) > 0$ olan her $t$'nin yakınında $C^2$ sınıfındandır ve orada $g'' + \kappa g \ge 0$'dır.

O zaman $(0, b)$ üzerinde
$$ g \ge f > 0 , \qquad \frac{f}{g} \text{ azalandır} , \qquad \frac{f'}{f} \le \frac{g'}{g} . $$ {#eq:rtop-sturm}
$(0, t)$'nin bir noktasında $K > \kappa$ ise son eşitsizlik $t$'de kesindir.
:::

Azalan bir fonksiyon bir aralık üzerinde sabit olabilir.

::: proof
*Plan: $f'g - fg'$ fonksiyonu artamaz.*

Başlangıç verileri gereğince bir $(0, b_1)$ aralığı üzerinde $g > 0$'dır. En büyük $b_1 \le b$'yi alın. $(0, b_1)$ üzerinde $W = f'g - fg'$ olsun. O zaman
$$ W' = f''g - fg'' \le -Kfg + \kappa fg \le 0 , $$ {#eq:rtop-wronskian}
ve iki türden başlangıç verisi için de $t \to 0$ iken $W(t) \to 0$'dır. Dolayısıyla $W \le 0$'dır. Bu, @eq:rtop-sturm içindeki son eşitsizliktir ve $(\frac{f}{g})' = \frac{W}{g^2} \le 0$ verir. $t \to 0$ iken $\frac{f}{g}$ oranı $1$'e gider, dolayısıyla $(0, b_1)$ üzerinde $f \le g$'dir. $b_1 < b$ ise süreklilik gereğince $g(b_1) \ge f(b_1) > 0$'dır ve $b_1$ en büyük değildi. Dolayısıyla $b_1 = b$'dir. Bir noktada $K > \kappa$ ise orada $W' < 0$'dır ve oradan sonra $W < 0$'dır.
:::

Demek ki büyük olan $K$'nin çözümü daha küçüktür ve $0$'a ilk ulaşan odur (@fig:rtop-sturm). $f(0) = g(0) = 0$ ile $f'' + Kf = 0$ ve $g'' + \kappa g = 0$ ise $g$'nin, $f$'nin ilk sıfırından önce sıfırı yoktur. Bu, klasik Sturm teoremidir. Lemmayı Jacobi alanlarının uzunlukları ve bir jeodezik boyunca benzer fonksiyonlar için kullanıyoruz ve buna **jeodezik boyunca Sturm karşılaştırması** (Sturm comparison along a geodesic) diyoruz.

::: figure fig:rtop-sturm {fig=g8-rtop-sturm width=1.0}
(a) $K(t) = \frac34 + \frac14 \sin 3t$ için $f'' + Kf = 0$ denkleminin $f(0) = 0$, $f'(0) = 1$ olan çözümü (kalın). $\frac12 \le K \le 1$ olduğundan $\sin t$ (altta) ile $\sqrt2 \sin\frac{t}{\sqrt2}$ (üstte) arasındadır. İlk sıfırı olan $3.6446$, $\pi$ ile $\sqrt2 \, \pi$ arasındadır. (b) Üç fonksiyonun $\frac{f'}{f}$ oranları aynı sıradadır.
:::

## Uzaklığın Hesse formu

$M$ tam ve bağlantılı, $n \ge 2$, $p \in M$ ve $r(x) = d(p, x)$ olsun. @thm:svar-cut-domain gereğince $r = |\exp_p^{-1}|$, $M \setminus (\operatorname{Cut}(p) \cup \{p\})$ üzerinde pürüzsüzdür. Gauss lemması gereğince gradyanı, $p$'den çıkan birim hızlı jeodeziklerin hız vektörü olan $\partial_r$'dir. $\nabla_{\partial_r} \partial_r = 0$ olduğundan $\operatorname{Hess} r(\partial_r, \cdot) = 0$'dır. $\gamma(t)$'de $w \perp \partial_r$ için, @prop:jac-radial önermesinden sonraki metin $\nabla_w \partial_r = U(t) w$ olduğunu gösterir, dolayısıyla
$$ \operatorname{Hess} r(w, w) = \langle U(t) w, w \rangle . $$ {#eq:rtop-hess-u}
$M_k^2$'de $U = \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$'dir. Sıradaki teorem **Hesse karşılaştırma teoremi**dir (Hessian comparison theorem). Simetrik çift doğrusal formlar arasındaki bir eşitsizlik, her $(w, w)$ çifti için geçerli olduğu anlamına gelir.

::: theorem thm:rtop-hessian (Hesse karşılaştırması)
$M$ tam ve bağlantılı, $n \ge 2$, $p \in M$, $r = d(p, \cdot)$ ve $k \in \mathbb{R}$ olsun.

1. $K \ge k$ ise $M \setminus (\operatorname{Cut}(p) \cup \{p\})$ üzerinde $r < D_k$'dir ve
$$ \operatorname{Hess} r \le \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)} \, (g - dr^2) . $$ {#eq:rtop-hess-upper}
2. $K \le k$ ise $M \setminus (\operatorname{Cut}(p) \cup \{p\})$'nin $r < D_k$ olan noktalarında
$$ \operatorname{Hess} r \ge \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)} \, (g - dr^2) . $$ {#eq:rtop-hess-lower}

$\gamma$, $p$'den çıkan birim hızlı jeodezik olmak üzere, $\gamma(t)$'de, $K$ üzerindeki sınırın $0 \le s \le t$ için $\gamma'(s)$'yi içeren düzlemlerde geçerli olması yeter. Bir $s \in (0, t)$'de bütün bu düzlemler için kesinse @eq:rtop-hess-upper ve @eq:rtop-hess-lower, $w \perp \gamma'(t)$, $w \ne 0$ için kesindir.
:::

::: proof
Argümanlardan biri $\partial_r$ ise iki taraf da $0$'dır. Öyleyse $\gamma = \gamma_\xi$, $0 < t_0 < c(\xi)$ olsun ve $w \perp \gamma'(t_0)$ bir birim vektör olsun. $c(\xi)$'ye kadar eşlenik nokta yoktur (@thm:svar-cut-characterization), dolayısıyla $U$, $(0, c(\xi))$ üzerinde tanımlıdır.

*1.* $E$, $\gamma$ boyunca $E(t_0) = w$ olan paralel alan ve $u = \langle UE, E \rangle$ olsun. @eq:jac-radial ve Cauchy-Schwarz eşitsizliği gereğince
$$ u' = -|UE|^2 - K(E, \gamma') \le -u^2 - K(E, \gamma') . $$ {#eq:rtop-riccati}
@prop:jac-radial gereğince $u = \frac{1}{t} + O(t)$'dir. Dolayısıyla $f(t) = t \exp \int_0^t (u(s) - \frac{1}{s}) \, ds$, $(0, c(\xi))$ üzerinde tanımlı ve pozitiftir. $f' = uf$'yi sağlar, dolayısıyla $t \to 0$ iken $f \to 0$ ve $f' \to 1$'dir ve $f'' = (u' + u^2) f \le -K(E, \gamma') f$'dir. $f$'yi @lem:rtop-sturm ile, $\kappa = k$ alarak, $\mathrm{sn}_k$ ile karşılaştırın. $(0, c(\xi))$ üzerinde $\mathrm{sn}_k \ge f > 0$ elde ederiz, dolayısıyla $c(\xi) \le D_k$'dir. Ayrıca $u = \frac{f'}{f} \le \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$'dir. $t_0$'da bu, iddiadır.

*2.* $J$, $J(0) = 0$ ve $J(t_0) = w$ olan normal Jacobi alanı olsun. $(0, c(\xi))$'de sıfırı yoktur. Orada $|J|' = \frac{\langle J, J' \rangle}{|J|}$'dir ve
$$ |J|'' = \frac{|J'|^2 |J|^2 - \langle J, J' \rangle^2}{|J|^3} - \frac{\langle R(J, \gamma')\gamma', J \rangle}{|J|} \ge -K(J, \gamma') \, |J| \ge -k|J| . $$ {#eq:rtop-length}
$(0, c(\xi))$'nin $D_k$'nin altındaki parçası üzerinde $\mathrm{sn}_k$'yi @lem:rtop-sturm ile, $\kappa = K(J, \gamma')$ alarak, $\frac{|J|}{|J'(0)|}$ ile karşılaştırın. $J' = UJ$ olduğundan lemma şunu verir:
$$ \frac{\mathrm{cs}_k}{\mathrm{sn}_k} \le \frac{|J|'}{|J|} = \frac{\langle UJ, J \rangle}{|J|^2} . $$
$t_0$'da bu, iddiadır. İki maddede de @lem:rtop-sturm lemmasının son cümlesi kesin eşitsizliği verir.
:::

$\mathrm{md}_k \circ r$ fonksiyonu $r$'den iyidir, çünkü bütün yönlere aynı biçimde davranır. @eq:rtop-md gereğince Hesse formu $\mathrm{sn}_k(r) \operatorname{Hess} r + \mathrm{cs}_k(r) \, dr^2$'dir. Dolayısıyla $K \ge k$ için, $M \setminus \operatorname{Cut}(p)$ üzerinde
$$ \operatorname{Hess}(\mathrm{md}_k \circ r) \le \mathrm{cs}_k(r) \, g . $$ {#eq:rtop-md-hessian}
$p$'de bu, süreklilik gereğince geçerlidir, çünkü $r^2$ orada pürüzsüzdür ve $\mathrm{md}_k(r)$, $r^2$'nin pürüzsüz bir fonksiyonudur. $K \le k$ ve $r < D_k$ için ters yöndeki eşitsizlik geçerlidir.

::: example ex:rtop-paraboloid-circle (Bir paraboloit üzerinde bir çember)
$z = \frac12 (x^2 + y^2)$ üzerinde $p$ en alçak nokta olsun. $z = \frac12$ eğrisi, eksen çevresindeki $1$ yarıçaplı çemberdir ve noktalarının $p$'ye uzaklığı $r = \frac12(\sqrt2 + \operatorname{arsinh} 1) = 1.14779$'dur (@ex:svar-paraboloid). Bir $dr^2 + f(r)^2 d\theta^2$ metriğinde merkezden çıkan Jacobi alanları, $f(r)$ çarpı bir paralel alandır, dolayısıyla bir çemberin teğeti üzerinde $\operatorname{Hess} r = \frac{f'}{f}$'dir. Burada $f$ eksene uzaklıktır ve $\frac{f'}{f} = \frac{1}{\sqrt2} = 0.70711$'dir. $0 < K \le 1$ olduğundan bu, $\cot r = 0.45018$ ile $\frac1r = 0.87124$ arasında olmalıdır.
:::

::: check chk:rtop-hessian
1. $1 \le K \le 4$ olan $\mathbb{C}P^n$ üzerinde @thm:rtop-hessian teoreminin hangi maddesi, hangi $k$ için ve hangi $r$'ye kadar geçerlidir?
2. $r < D_k$ neden 2\. maddede bir varsayımdır da 1\. maddede değildir?
3. $K \ge 0$ olsun. $\frac12 r^2$ için, kesim noktaları kümesinin dışında, $\operatorname{Hess}(\frac12 r^2) \le g$ olduğunu gösterin. Ne zaman eşitlik vardır?
:::
