---
title: "Birinci özdeğer"
source: content/G8-riemannian-geometry/12-bochner-method/06-boch-eigenvalue.md
source_hash: "b1ed86bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yöntem fonksiyonlar için de işler: bir özfonksiyon için @eq:boch-functions eşitliğinin integralini alırız. $-\Delta f = \lambda f$ olan pürüzsüz bir $f \ne 0$ varsa $\lambda$ sayısı, kompakt ve bağlantılı bir $M$ üzerinde $-\Delta$'nın bir *özdeğeri*dir. @prop:boch-adjoint gereğince
$$ \lambda \int_M f^2 \, dV_g = (\delta \, df, f) = \int_M |\nabla f|^2 \, dV_g . $$ {#eq:boch-rayleigh}
Demek ki $\lambda \ge 0$'dır ve $\lambda = 0$ yalnızca sabitler için geçerlidir. En küçük pozitif özdeğer $\lambda_1$'dir. Her kompakt $M$ üzerinde vardır, ama bunu ispatlamıyoruz. Aşağıdaki her örnekte onu buluyoruz.

## Kestirim

::: theorem thm:boch-lichnerowicz (Lichnerowicz)
$M$, boyutu $n \ge 2$ olan, bir $k > 0$ sayısı için $\operatorname{Ric} \ge (n-1)k \, g$ olan kompakt ve bağlantılı bir Riemann manifoldu olsun. O zaman $-\Delta$'nın her $\lambda > 0$ özdeğeri $\lambda \ge nk$'yi sağlar. $\lambda = nk$ ise $\lambda$'nın her $f$ özfonksiyonu $\operatorname{Hess} f = -k f \, g$'yi sağlar.
:::

Bu, **Lichnerowicz kestirimi**dir (Lichnerowicz estimate).

::: proof
$h_1, \dots, h_n$, bir noktada $\operatorname{Hess} f$ simetrik formunun özdeğerleri olsun. O zaman $(\Delta f)^2 = (h_1 + \dots + h_n)^2 \le n(h_1^2 + \dots + h_n^2)$, yani
$$ |\operatorname{Hess} f|^2 \ge \tfrac1n (\Delta f)^2 = \tfrac{\lambda^2}{n} f^2 , $$ {#eq:boch-trace}
ve eşitlik yalnızca $\operatorname{Hess} f = \frac1n \Delta f \, g$ ise vardır. $\Delta f = -\lambda f$ ile @eq:boch-functions eşitliğinin integralini alın ve @eq:boch-trace, @eq:boch-rayleigh ile $\operatorname{Ric}$'in sınırını kullanın:
$$ 0 \ge \Big( \frac{\lambda}{n} - \lambda + (n-1)k \Big) \int_M |\nabla f|^2 \, dV_g = (n-1) \Big( k - \frac{\lambda}{n} \Big) \int_M |\nabla f|^2 \, dV_g . $$ {#eq:boch-lichnerowicz}
$\lambda > 0$ olduğundan $f$ sabit değildir ve son integral pozitiftir. Dolayısıyla $\lambda \ge nk$'dir. $\lambda = nk$ ise @eq:boch-trace içinde her noktada eşitlik vardır ve $\frac1n \Delta f = -kf$'dir.
:::

$S^n$ birim küresi üzerinde $z$ yüksekliği $\operatorname{Hess} z = -z g$'yi sağlar. Demek ki $-\Delta z = nz$'dir ve $k = 1$ ile sınıra ulaşılır. Eşitliğin sağlandığı başka bir manifold var mıdır?

## Eşitlik

::: theorem thm:boch-obata (Obata)
$M$, boyutu $n \ge 2$ olan tam ve bağlantılı bir Riemann manifoldu ve $k > 0$ olsun. $M$ üzerinde sabit olmayan bir $f$ fonksiyonunun şunu sağladığını varsayalım:
$$ \operatorname{Hess} f = -k f \, g . $$ {#eq:boch-obata}
O zaman $M$, $S^n(1/\sqrt{k})$ küresine izometriktir. Demek ki @thm:boch-lichnerowicz teoreminde eşitlik yalnızca bu küre için vardır.
:::

Bu, **Obata teoremi**dir (Obata's theorem). İspatın planı: jeodezikler boyunca $f$ bir kosinüstür. Demek ki $f$'nin bir $p$ maksimumundan çıkan jeodezikler küredeki gibi birbirinden uzaklaşır ve hepsi $\rho = \pi/\sqrt{k}$ uzaklığında yeniden buluşur (@fig:boch-obata). Bu, önce son noktanın dışında, sonra her yerde bir izometri verir.

::: proof
*1. Bir maksimum.* $\gamma$ birim hızlı bir jeodezik ve $u = f \circ \gamma$ olsun. @eq:boch-obata gereğince $u'' = -ku$'dur. Demek ki $u$, $\cos \sqrt{k} t$ ile $\sin \sqrt{k} t$'nin bir bileşimidir. $\nabla f(x) \ne 0$ olan bir $x$ noktasından $\nabla f$ yönünde başlayın. O zaman $a^2 = f(x)^2 + \frac1k |\nabla f(x)|^2$, $a > 0$ ve $0 < t_0 < \rho$ ile $u(t) = a \cos \sqrt{k}(t - t_0)$'dır. $p = \gamma(t_0)$ olsun, dolayısıyla $f(p) = a$'dır. $|\nabla f|^2 + kf^2$ fonksiyonunun her $Y$ yönündeki türevi $2 \operatorname{Hess} f(\nabla f, Y) + 2kf \, Yf = 0$'dır. Demek ki bu fonksiyon $ka^2$ sabitidir ve $\nabla f(p) = 0$'dır. $f$'yi $a$'ya bölün. O zaman $f(p) = 1$'dir ve
$$ |\nabla f|^2 = k(1 - f^2) , \qquad f(\exp_p(t\xi)) = \cos \sqrt{k} t \qquad (|\xi| = 1) . $$ {#eq:boch-cosine}
$\gamma(t) = \exp_p(t\xi)$ ve $0 < t < \rho$ olsun. O zaman $\langle \nabla f, \gamma' \rangle = -\sqrt{k} \sin \sqrt{k} t$'dir ve $|\nabla f|$ bu sayının mutlak değeridir. Demek ki
$$ \nabla f = -\sqrt{k} \, \sin(\sqrt{k} t) \, \gamma'(t) . $$ {#eq:boch-gradient}

*2. $\rho$ yarıçaplı yuvar.* $\exp_p$ dönüşümü $B_\rho(0) \subset T_pM$ üzerinde birebirdir. $0 \le t < \rho$ olan $q = \exp_p(t\xi)$ için $f(q)$ değeri $t$'yi, $t > 0$ için $\nabla f(q)$ vektörü $\gamma'(t)$'yi ve böylece $\xi$'yi verir. Şimdi $\xi_s$, $\xi_0 = \xi$ olan ve $s = 0$'daki türevi $w \perp \xi$ olan birim vektörlerin bir eğrisi olsun. $\exp_p(t\xi_s)$ ailesinin Jacobi alanı için $J(0) = 0$ ve $J'(0) = w$'dir. @eq:boch-gradient eşitliğinin $s$'ye göre türevini alın. Solda $\nabla_J \nabla f = -kfJ$ elde ederiz, sağda ise $\gamma'$, @eq:lcc-symmetry simetrisi gereğince $J'$ olur. Demek ki $0 < t < \rho$ için
$$ J' = \sqrt{k} \cot(\sqrt{k} t) \, J , \qquad J(t) = \mathrm{sn}_k(t) \, E(t) , $$ {#eq:boch-jacobi}
burada $\mathrm{sn}_k(t) = \frac{1}{\sqrt{k}} \sin \sqrt{k} t$'dir ve $E$, $E(0) = w$ olan paralel alandır. @prop:jac-dexp ve @thm:rgeo-gauss-lemma gereğince $d\exp_p$, $t\xi$'de birebir örtendir ve $(r, \xi)$ koordinatlarında metrik $dr^2 + \mathrm{sn}_k(r)^2 \, ds^2$'dir. Demek ki $\exp_p$, $B_\rho(0)$'dan bir $U$ açık kümesi üzerine bir difeomorfizmadır.

*3. Bir nokta daha.* @eq:boch-jacobi gereğince $J(\rho) = 0$'dır. Demek ki $\xi \mapsto \exp_p(\rho\xi)$ dönüşümünün türevi $0$'dır. $n \ge 2$ olduğundan $T_pM$'nin birim küresi bağlantılıdır ve dönüşüm sabittir. $q$ onun değeri olsun. O zaman $f(q) = -1$ ve $q \notin U$'dur. $M = U \cup \{q\}$ olduğunu gösterelim. $x \in M$ için $\gamma(t) = \exp_p(t\xi)$, $0 \le t \le \ell$, $p$'den $x$'e bir en kısa jeodezik olsun (@thm:hori-hopf-rinow). $\ell > \rho$ ise $q$'dan geçer. Onun $q$'ya kadar olan parçasının yerine $\xi' \ne \xi$ ile $\exp_p(t\xi')$ koyun. Yeni eğrinin uzunluğu aynıdır ve $q$'da bir köşesi vardır. @cor:rgeo-shortest-is-geodesic gereğince bir en kısa eğri değildir; bu bir çelişkidir. Demek ki $\ell \le \rho$'dur ve $x \in U$ ya da $x = q$'dur.

*4. Küre.* $\bar{p} \in S = S^n(1/\sqrt{k})$ olsun ve $I \colon T_pM \to T_{\bar{p}}S$ doğrusal bir izometri olsun. $S$ üzerinde adım 2, $\bar{p}$ kuzey kutbu olmak üzere, $\sqrt{k} \, z$ fonksiyonu için geçerlidir. Demek ki $\Phi = \exp_{\bar{p}} \circ \, I \circ \exp_p^{-1}$, $U$'dan, $-\bar{p}$ çıkarılmış $S$'ye bir izometridir. $\Phi(q) = -\bar{p}$ koyun. $\exp_p(r\xi)$ ve $\exp_{\bar{p}}(rI\xi)$ noktalarının $q$ ve $-\bar{p}$'ye uzaklıkları en çok $\rho - r$'dir. Bir nokta $q$'ya giderse $f \to -1$ olduğundan @eq:boch-cosine gereğince $r \to \rho$'dur. Demek ki $\Phi$ ve $\Phi^{-1}$ süreklidir. $M$'nin $x$'ten $y$'ye giden bir $c$ en kısa jeodeziği $q$'dan en çok bir kez geçer. $\Phi \circ c$'nin bir ya da iki parçasının uzunlukları, $c$'nin parçalarının uzunluklarıdır. Demek ki $d_S(\Phi(x), \Phi(y)) \le d(x, y)$'dir; $\Phi^{-1}$ için de aynı biçimde. Dolayısıyla $\Phi$ uzaklıkları korur ve @thm:hori-myers-steenrod gereğince bir izometridir.

@thm:boch-lichnerowicz teoreminde eşitlik varsa bir özfonksiyon @eq:boch-obata denklemini sağlar ve kompakt bir $M$ tamdır.
:::

::: figure fig:boch-obata {fig=g8-boch-obata width=0.95}
(a) Birim küre üzerinde $f = z$ fonksiyonu için $\operatorname{Hess} f = -f g$'dir. Seviye çizgileri $p$'den $\frac{\pi}{8}, \frac{2\pi}{8}, \dots, \frac{7\pi}{8}$ uzaklıklarında çizilmiştir. $p$'den çıkan jeodezikler onlara ortogonaldir ve $q$'da yeniden buluşur. (b) Bu jeodeziklerin her biri boyunca $f = \cos t$'dir ve $J$ alanının uzunluğu $\sin t$'dir.
:::

$K = k$ olan $\mathbb{R}P^n$ neden dışlanır? Orada $p$'den çıkan bir jeodezik, $\rho$ uzunluğundan sonra $p$'ye döner. Demek ki $f(p)$ hem $1$ hem $-1$ olurdu.

## Beş uzay

$\lambda_1$'i bilmek için bütün özdeğerleri bulduğumuzdan emin olmalıyız.

::: lemma lem:boch-spectrum (Eksiksiz bir liste)
$M$ kompakt olsun ve $V_1, V_2, \dots$, $f \in V_j$ için $-\Delta f = \mu_j f$ olan pürüzsüz fonksiyonların doğrusal uzayları olsun. $V_j$'lerin fonksiyonlarının sonlu toplamlarının, maksimum normu için $C(M)$'de yoğun olduğunu varsayalım. O zaman $-\Delta$'nın her özdeğeri $\mu_j$'lerden biridir.
:::

::: proof
Bütün $j$'ler için $\lambda \ne \mu_j$ olmak üzere $-\Delta f = \lambda f$ olsun. $h \in V_j$ için $\lambda(f, h) = (\delta \, df, h) = (f, \delta \, dh) = \mu_j(f, h)$'dir, dolayısıyla $(f, h) = 0$'dır. Demek ki bütün $h \in C(M)$ için $(f, h) = 0$'dır. $h = f$ için bu, $f = 0$ verir.
:::

::: example ex:boch-sphere-spectrum ($S^n$'nin özdeğerleri)
$P$, $\mathbb{R}^{n+1}$ üzerinde $\sum \partial_i^2 P = 0$ olan, derecesi $l$ olan homojen bir polinom olsun. Bir $v \perp x$ birim vektörü için $P(\cos t \, x + \sin t \, v)$'nin $t = 0$'daki ikinci türevi $\operatorname{Hess} P(v, v) - lP(x)$'tir. $P$'nin $x$ yönündeki ikinci türevi $l(l-1)P(x)$'tir. $T_xS^n$'nin bir ortonormal tabanı üzerinden toplayın:
$$ \Delta P = -l(l-1)P - nlP = -l(l+n-1)P \qquad \text{şu küre üzerinde: } S^n . $$ {#eq:boch-sphere-spectrum}
Bu fonksiyonlar yeter. Derecesi $d$ olan homojen polinomlar üzerinde $\langle P, Q \rangle$, $P(\partial_0, \dots, \partial_n)$ operatörü $Q$ üzerinde etki ettiğinde çıkan sayı olsun. Farklı tek terimliler ortogonaldir ve $P \ne 0$ için $\langle P, P \rangle > 0$'dır. $\langle |x|^2 P, Q \rangle = \langle P, \sum \partial_i^2 Q \rangle$'dur. Demek ki her $Q$, bir harmonik polinom ile, $P$'nin derecesi $d - 2$ olmak üzere, $|x|^2 P$'nin toplamıdır. $S^n$ üzerinde $|x|^2 = 1$'dir ve tümevarımla her polinom orada harmonik polinomların bir toplamıdır. @thm:sw-stone-weierstrass gereğince polinomlar $C(S^n)$'de yoğundur. Her $l$ için $(x_0 + ix_1)^l$'nin gerçek kısmı harmoniktir ve $0$ değildir. Demek ki @lem:boch-spectrum gereğince özdeğerler $l = 0, 1, 2, \dots$ için $l(l+n-1)$'dir ve $\lambda_1 = n$'dir.
:::

::: example ex:boch-five (Beş uzay)
Her durumda $nk$, en iyi $k$ ile @thm:boch-lichnerowicz teoreminin sınırıdır (@fig:boch-ratio).

- $S^2$ için $\lambda_1 = 2$ ve $nk = 2$'dir.
- $\mathbb{R}P^n$ üzerindeki fonksiyonlar, $S^n$ üzerindeki çift fonksiyonlardır. $l$ tek sayı ise $P(x)$ ile $P(-x)$'in ortalaması $0$'dır, dolayısıyla tam olarak çift sayı olan $l$'ler kalır ve $\lambda_1 = 2(n+1)$'dir. $\mathbb{R}P^2$ için $\lambda_1 = 6$ ve sınır $2$, $\mathbb{R}P^3$ için $\lambda_1 = 8$ ve sınır $3$'tür.
- $S^2 \times S^2$ üzerinde $P(x)Q(y)$ çarpımlarının toplamları yoğundur. Özdeğerler $l(l+1) + m(m+1)$'dir, dolayısıyla $\lambda_1 = 2$'dir. Burada $\operatorname{Ric} = g$, $k = \frac13$ ve $nk = \frac43$'tür.
- $1 \le K \le 4$ olan $\mathbb{C}P^2$ için $\operatorname{Ric} = 6g$ (@cor:rcur-cpn), $k = 2$ ve $nk = 8$'dir. $\pi \colon S^{2n+1} \to \mathbb{C}P^n$, @def:rmet-fubini-study içindeki batırma olsun. @lem:rcur-lifts lemmasının 2\. maddesi gereğince $\operatorname{Hess}(f \circ \pi)(\bar{X}, \bar{X}) = \operatorname{Hess} f(X, X) \circ \pi$'dir. Lifler büyük çemberlerdir, dolayısıyla orada $f \circ \pi$'nin ikinci türevi $0$'dır. Demek ki $\Delta(f \circ \pi) = (\Delta f) \circ \pi$'dir. Çember etkisi üzerinden ortalama, derecesi $l$ olan harmonik bir polinomu değişmez bir polinoma götürür ve $-1$ etki ettiğinden $l$ tek sayı ise bu $0$'dır. $2n + 1$ boyutunda $l = 2j$ ile özdeğerler $2j(2j + 2n) = 4j(j + n)$'dir. $j = 1$ için $|z_0|^2 - |z_1|^2$ fonksiyonu vardır. Demek ki $\lambda_1 = 4(n+1)$'dir ve bu, $n = 2$ için $12$'dir.
:::

::: figure fig:boch-ratio {fig=g8-boch-ratio width=0.85}
Beş uzay için birinci özdeğer $\lambda_1$ (dolu daireler) ve $nk$ sınırı (içi boş daireler). Yalnızca yuvarlak küre için eşittirler.
:::

::: check chk:boch-eigenvalue
1. @thm:boch-lichnerowicz ispatı $n \ge 2$'yi nerede kullanır? Bir çember üzerinde ne olur?
2. $M = S^1(R) \times S^2$ olsun; burada çemberin yarıçapı $R$'dir. $\lambda_1$'i bulun. Bütün $R$'ler için geçerli olan pozitif bir alt sınır neden yoktur?
3. $S^n$ üzerinde hangi fonksiyonlar $\operatorname{Hess} f = -f g$'yi sağlar?
:::
