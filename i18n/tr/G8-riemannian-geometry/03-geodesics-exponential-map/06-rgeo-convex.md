---
title: "Dışbükey yuvarlar"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/06-rgeo-convex.md
source_hash: "e22cdde1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$'de bir küme, herhangi iki noktası arasındaki doğru parçasını içeriyorsa dışbükeydir. Bir manifold üzerinde iki nokta arasında birkaç jeodezik olabilir, dolayısıyla tanım hangisinin kastedildiğini söylemek zorundadır.

::: definition def:rgeo-convex (Kuvvetli dışbükey küme)
Bir $M$ Riemann manifoldunun bir $U$ alt kümesine, herhangi iki $p, q \in U$ noktası için şu geçerliyse **kuvvetli dışbükey küme** (strongly convex set) denir. $p$'den $q$'ya giden ve $L(\gamma) = d(p, q)$ olan yalnız bir $\gamma \colon [0, 1] \to M$ jeodeziği vardır ve $\gamma$, $U$ içindedir.
:::

Bu jeodezik yalnızca $U$ içinde değil, $M$'nin tamamında biricik olmalıdır. Dolayısıyla kuvvetli dışbükey kümelerin kesişimi ya kuvvetli dışbükeydir ya da boştur: o biricik jeodezik kümelerin her birinin içindedir.

::: theorem thm:rgeo-convex (Whitehead)
Her $p \in M$ için öyle bir $\rho_0 > 0$ yarıçapı vardır ki $0 < \rho \le \rho_0$ olan bütün $B_\rho(p)$ yuvarları kuvvetli dışbükeydir. Ayrıca öyle bir $\varepsilon > 0$ vardır ki her $q \in B_{\rho_0}(p)$ için $B_\varepsilon(q)$ yuvarı $q$ çevresinde bir normal yuvardır ve $B_{\rho_0}(p)$'yi içerir.
:::

::: proof
*Plan: $p$'nin yakınındaki bir jeodezik boyunca $p$'ye uzaklığın karesi dışbükey bir fonksiyondur. Dolayısıyla en büyük değerini uçlarda alır.*

$p$'de $x$ normal koordinatlarını alın. O zaman $f(x) = \frac12 |x|^2 = \frac12 d(p, x)^2$'dir. Haritadaki bir $x(t)$ jeodeziği boyunca @eq:rgeo-geodesic şunu verir:
$$ (f \circ x)'' = |\dot{x}|^2 + \sum_k x^k \ddot{x}^k = \Big( \delta_{ij} - \sum_k x^k \Gamma^k_{ij}(x) \Big) \dot{x}^i \dot{x}^j . $$ {#eq:rgeo-convex}
$x = 0$'da parantezin içindeki matris birim matristir. Dolayısıyla öyle bir $r_1 > 0$ vardır ki $B_{r_1}(p)$ haritanın içindedir ve matris orada pozitif tanımlıdır. O zaman $B_{r_1}(p)$ içindeki, sabit olmayan her jeodezik boyunca $f$ kesin dışbükeydir.

@lem:rgeo-uniformly-normal içindeki $W$'yi ve $\varepsilon$'u alın. $B_{\rho_0}(p) \subseteq W$, $2\rho_0 \le \varepsilon$ ve $3\rho_0 \le r_1$ olan bir $\rho_0 > 0$ seçin. Teoremin son iddiası $W$'nin seçiminden dolayı geçerlidir.

$0 < \rho \le \rho_0$ ve $q, q' \in B_\rho(p)$ olsun. O zaman $q'$, $B_\varepsilon(q)$ normal yuvarındadır. @thm:rgeo-locally-shortest gereğince $q$'dan $q'$'ye giden yalnız bir $\gamma \colon [0, 1] \to M$ en kısa jeodeziği vardır. Uzunluğu $d(q, q') < 2\rho$'dur, dolayısıyla her noktasının $p$'ye uzaklığı $\rho + 2\rho \le r_1$'den küçüktür. Dolayısıyla $f \circ \gamma$, $[0, 1]$ üzerinde dışbükeydir ve iki uç değerinin büyüğünü aşmaz. Bunlar $\frac12 \rho^2$'den küçüktür. Demek ki $\gamma$, $B_\rho(p)$'nin içindedir.
:::

::: example ex:rgeo-sphere-convex (Kürenin yuvarları)
$0 < \rho \le \pi$ olan $B_\rho(p) = \{x \in S^2 : \langle p, x \rangle > \cos \rho\}$ açık yuvarı ancak ve ancak $\rho \le \frac{\pi}{2}$ ise kuvvetli dışbükeydir.

$\rho \le \frac{\pi}{2}$ ve $x, y \in B_\rho(p)$ olsun. İkisi de bir açık yarı kürenin içindedir, dolayısıyla $y \ne -x$'tir ve yalnız bir en kısa jeodezik vardır. Noktaları, $\alpha, \beta \ge 0$ ve $|z| = 1$ olmak üzere $z = \alpha x + \beta y$'dir. Dolayısıyla $\alpha + \beta \ge |z| = 1$'dir ve
$$ \langle p, z \rangle > (\alpha + \beta) \cos \rho \ge \cos \rho . $$
$\rho > \frac{\pi}{2}$ olsun. O zaman yuvar, $\langle p, x \rangle = 0$ büyük çemberini içerir. Bu çemberin antipodal noktaları vardır ve bunları sonsuz sayıda en kısa jeodezik birleştirir. Dolayısıyla yuvar kuvvetli dışbükey değildir. @fig:rgeo-convex, aralarındaki en kısa jeodeziğin yuvardan çıktığı başka iki noktayı gösteriyor.
:::

::: figure fig:rgeo-convex {fig=g8-rgeo-convex width=1.0}
Birim küre üzerinde $p$ merkezli iki yuvar. (a) Yarıçap $60^\circ$'dir. Yuvarın iki noktası arasındaki en kısa jeodezik yuvarda kalır. (b) Yarıçap $120^\circ$'dir ve küreye $p$'nin karşı tarafından bakılmaktadır. İki nokta $p$'den $105^\circ$ uzaktadır. Bunların en kısa jeodeziği yuvardan çıkar. Yuvardaki kesikli eğri daha uzundur.
:::

## Yıldız biçimli kümeler ve iyi örtüler

Bir $\Omega \subseteq \mathbb{R}^n$ açık kümesi için $x \in \Omega$ olması $0 \le t \le 1$ için $tx \in \Omega$ olmasını gerektiriyorsa $\Omega$, $0$'a göre yıldız biçimlidir. $0$'dan sınırına uzaklık, yönün bir fonksiyonu olarak, sürekli olmak zorunda değildir. Dolayısıyla her ışını bu uzaklığı içeren bir formülle uzatamazsınız. Sıradaki ispat bunun yerine, $\Omega$'nın dışında sıfır olan bir fonksiyon kullanır.

::: lemma lem:rgeo-star-shaped (Yıldız biçimli kümeler)
$0$'a göre yıldız biçimli olan ve $0$'ı içeren her $\Omega \subseteq \mathbb{R}^n$ açık kümesi $\mathbb{R}^n$'ye difeomorftur.
:::

::: proof
@prop:pou-zero-set gereğince, tam olarak $\Omega$ üzerinde $\varphi > 0$ olan pürüzsüz bir $\varphi \colon \mathbb{R}^n \to [0, \infty)$ fonksiyonu vardır. $\varphi < 1$ olsun diye onun yerine $\varphi/(1 + \varphi)$ koyun. Şunu tanımlayın:
$$ h \colon \Omega \to \mathbb{R}^n , \qquad h(x) = \lambda(x) \, x , \qquad \lambda(x) = \int_0^1 \frac{dt}{\varphi(tx)} . $$ {#eq:rgeo-star}
$0$'dan $x$'e doğru parçası $\Omega$'nın kompakt bir alt kümesidir, dolayısıyla integral sonludur ve $\lambda$ pürüzsüz ve pozitiftir. $h$'nin bir difeomorfizma olduğunu gösteriyoruz.

*Bir ışın boyunca.* $|u| = 1$ olsun. $su \in \Omega$ olan $s \ge 0$ sayılarının kümesi, $0 < R \le \infty$ olmak üzere bir $[0, R)$ aralığıdır. $s < R$ için $\tau = st$ değişken değiştirmesi şunu verir:
$$ h(su) = H(s) \, u , \qquad H(s) = \int_0^s \frac{d\tau}{\varphi(\tau u)} . $$
Demek ki $H(0) = 0$ ve $H'(s) = 1/\varphi(su) > 0$'dır. $s \to R$ iken $H(s) \to \infty$ olduğunu iddia ediyoruz. $R = \infty$ ise bu, $1/\varphi > 1$ olduğu için geçerlidir. $R < \infty$ ise $Ru \notin \Omega$, dolayısıyla $\varphi(Ru) = 0$'dır. $\varphi$ fonksiyonu pürüzsüzdür, dolayısıyla bir $C$ sabiti için $[0, R]$ üzerinde $\varphi(\tau u) \le C(R - \tau)$'dur. $1/(C(R - \tau))$'nun $R$'ye kadar integrali sonsuzdur. Dolayısıyla $H$, $[0, R)$'den $[0, \infty)$ üzerine bir birebir eşlemedir. $h$ her ışını kendisine götürdüğünden $h$, $\Omega$'dan $\mathbb{R}^n$ üzerine bir birebir eşlemedir.

*Türev.* $0$'da $dh_0 = \lambda(0) \cdot 1$'dir ve bu tersinirdir. $s > 0$ ile $x = su$ olsun ve $dh_x(w) = \lambda(x) w + d\lambda_x(w) \, x = 0$ olsun. O zaman $w$, $u$'nun bir katıdır. Ama $dh_x(u) = H'(s) u \ne 0$'dır, dolayısıyla $w = 0$'dır. Demek ki $dh_x$ her yerde tersinirdir ve ters fonksiyon teoremi gereğince $h$'nin tersi pürüzsüzdür.
:::

::: corollary cor:rgeo-good-cover (İyi örtüler vardır)
$M$, bir Riemann metriği olan bir manifold olsun. $M$'nin her açık örtüsünün, @thm:rgeo-convex teoremindeki gibi $\rho \le \rho_0$ olan $B_\rho(p)$ yuvarlarından oluşan bir inceltmesi vardır. Böyle her inceltme bir iyi örtüdür: kümelerinin sonlu bir kesişimi ya boştur ya da $\mathbb{R}^n$'ye difeomorftur.
:::

::: proof
Her $p \in M$ için, verilen örtünün bir kümesinin içinde, $\rho \le \rho_0$ olan bir $B_\rho(p)$ yuvarı alın. Bu yuvarlar bir inceltmedir. $V$, bu yuvarlardan sonlu sayıda tanesinin boş olmayan bir kesişimi olsun, $B$ bunlardan biri olsun ve $q \in V$ olsun. $V$ kümesi açıktır ve kuvvetli dışbükeydir.

@thm:rgeo-convex teoreminin son kısmı gereğince $B$'yi içeren bir $\exp_q(B_\varepsilon(0))$ normal yuvarı vardır, dolayısıyla bu yuvar $V$'yi içerir. $\Omega \subseteq B_\varepsilon(0) \subset T_qM$, $\exp_q(\Omega) = V$ olan açık küme olsun. $v \in \Omega$ ise $t \mapsto \exp_q(tv)$, $0 \le t \le 1$, $q$'dan $\exp_q v$'ye giden biricik en kısa jeodeziktir. Bu jeodezik $V$'nin içindedir, dolayısıyla $tv \in \Omega$'dır. Demek ki $\Omega$, $0$'a göre yıldız biçimlidir. @lem:rgeo-star-shaped gereğince $V$, $\Omega$'ya ve $\mathbb{R}^n$'ye difeomorftur.
:::

Her manifoldun bir Riemann metriği vardır, dolayısıyla her manifoldun bir iyi örtüsü vardır. G4 bunu de Rham teoremi için kullandı (@def:drc-good-cover). Kompakt bir manifoldun sonlu bir iyi örtüsü vardır.

::: check chk:rgeo-convex
1. Uzunluğu $2\pi$ olan çemberin hangi açık aralıkları kuvvetli dışbükeydir?
2. $\mathbb{R}^2/\mathbb{Z}^2$ kare simidinde yarıçapı $\frac14$ olan bir açık yuvar kuvvetli dışbükey midir?
3. $\Omega = (-1, 1)$ ve $\Omega$ üzerinde $\varphi(x) = 1 - x^2$ için @eq:rgeo-star içindeki $h$'yi hesaplayın.
:::
