---
title: "Simetriden gelen alanlar ve odak noktaları"
source: content/G8-riemannian-geometry/05-jacobi-fields/08-jac-killing.md
source_hash: "96b2842d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Killing alanları

::: proposition prop:jac-killing (Killing alanları Jacobi alanlarıdır)
$X$, $M$ üzerinde bir Killing alanı ve $\gamma \colon I \to M$ bir jeodezik olsun. O zaman $J(t) = X_{\gamma(t)}$, $\gamma$ boyunca $J' = \nabla_{\gamma'} X$ olan bir Jacobi alanıdır.
:::

::: proof
$[a, b] \subseteq I$ olsun ve $\psi_s$, $X$'in akışı olsun. Tanım kümesi açıktır (@thm:vff-fundamental-flows) ve kompakt $\{0\} \times \gamma([a, b])$ kümesini içerir. Dolayısıyla $f(s, t) = \psi_s(\gamma(t))$, $t \in [a, b]$ ve küçük $|s|$ için tanımlı ve pürüzsüzdür. $\mathcal{L}_X g = 0$ olduğundan $\psi_s$ dönüşümleri yerel izometrilerdir. Dolayısıyla her $t \mapsto f(s, t)$ eğrisi bir jeodeziktir. @thm:jac-equation gereğince $\partial_s f(0, t) = X_{\gamma(t)}$, $[a, b]$ üzerinde bir Jacobi alanıdır. @thm:lcc-along-curve gereğince türevi $\nabla_{\gamma'} X$'tir.
:::

Demek ki yeterince izometriyle bütün Jacobi alanlarını, eğriliği hiç kullanmadan bulursunuz.

::: example ex:jac-cpn ($\mathbb{C}P^n$'de eşlenik noktalar)
@def:rmet-fubini-study tanımındaki, $K$'si $1$'den $4$'e kadar olan metriği alın. $\pi \colon S^{2n+1} \to \mathbb{C}P^n$ izdüşüm olsun ve
$$ \gamma(t) = \pi(c(t)) , \qquad c(t) = \cos t \, z + \sin t \, w , \qquad |z| = |w| = 1 , \quad \langle z, w \rangle_{\mathbb{C}} = 0 , $$
birim hızlı bir jeodezik olsun (@ex:rgeo-cpn). $\mathbb{C}^{n+1}$'in üniter dönüşümleri $\mathbb{C}P^n$ üzerinde izometrilerle etki eder. $z$'yi sabit bırakanları kullanıyoruz.

*$w$'yi bir fazla döndürün.* $w \mapsto e^{is} w$ olan ve $w^\perp$'i sabit bırakan dönüşüm, $c$'yi $\cos t \, z + \sin t \, e^{is} w$'ye götürür. $s = 0$'daki türev $\sin t \, iw$'dir. Bunun yatay bileşenine ihtiyacımız vardır, dolayısıyla lifin $ic = \cos t \, iz + \sin t \, iw$ birim vektörü boyunca olan bileşeni çıkarırız:
$$ \sin t \, iw - \sin^2 t \, (\cos t \, iz + \sin t \, iw) = \sin t \cos t \, (\cos t \, iw - \sin t \, iz) . $$ {#eq:jac-cpn-phase}
Son parantez bir birim vektördür. Demek ki bu Jacobi alanının uzunluğu $|\sin t \cos t| = \frac{1}{2} |\sin 2t|$'dir.

*$w$'yi $u$'ya doğru döndürün.* $u$, $\langle z, u \rangle_{\mathbb{C}} = \langle w, u \rangle_{\mathbb{C}} = 0$ olan bir birim vektör olsun. $(w, u)$ ikilisini $s$ açısıyla döndüren dönüşüm $\cos t \, z + \sin t (\cos s \, w + \sin s \, u)$ verir. Türev $\sin t \, u$'dur; bu yataydır ve uzunluğu $|\sin t|$'dir. $u$ vektörleri, boyutu $2(n + 1) - 4 = 2n - 2$ olan bir gerçek uzayı doldurur.

*Bunlar hepsidir.* İki tür de $t = 0$'da sıfırdır. Oradaki türevleri $iw$ ve $u$'dur. $z$'deki yatay uzayın gerçek boyutu $2n$'dir ve bu uzayda $w$'ye ortogonal olan vektörleri $iw$ ile $u$'lar gerer. Dolayısıyla $J(0) = 0$ ve $J \perp \gamma'$ olan bütün Jacobi alanlarının $2n - 1$ boyutlu uzayının bir tabanını elde ettik. $|u| = 1$ ile $J'(0) = a \, iw + b \, u$ için
$$ |J(t)|^2 = \tfrac{1}{4} a^2 \sin^2 2t + b^2 \sin^2 t , \qquad \theta(t) = \tfrac{1}{2} \sin 2t \, \sin^{2n-2} t = \sin^{2n-1} t \cos t . $$ {#eq:jac-cpn}
Bunlar @fig:jac-cpn içindeki iki çarpandır. $b \ne 0$ olan bir alan yalnızca $\pi$'nin katlarında sıfır olur. Demek ki $0 < t \le \pi$ için eşlenik noktalar, katlılığı $1$ olan $\gamma(\frac{\pi}{2}) = [w]$ ve katlılığı $2n - 1$ olan $\gamma(\pi) = [z]$'dir. $\mathbb{C}P^2$'de bir yönün çarpanı $\frac{1}{2} \sin 2t$, iki yönünki $\sin t$'dir.

Bu, @cor:rcur-cpn ile uyuşur: $w, iw$ düzlemi için $K = 4$ ve $\mathrm{sn}_4(t) = \frac{1}{2} \sin 2t$'dir, $w, u$ düzlemleri için ise $K = 1$'dir. $n = 1$ için $u$ yoktur ve iki eşlenik noktanın da katlılığı $1$'dir. Bu, yarıçapı $\frac{1}{2}$ olan küredir.
:::

::: figure fig:jac-cpn {fig=g8-jac-cpn width=1.0}
$\mathbb{C}P^2$'de $r$ yarıçaplı küreler. (a) $\xi \mapsto \exp_p(r\xi)$ dönüşümünün, fazın $iw$ yönünü gerdiği çarpan olan $\frac{1}{2} |\sin 2r|$ ve $u$ yönlerini gerdiği çarpan olan $\sin r$. (b) $u$ (yatay eksen) ve $iw$ (düşey eksen) düzlemindeki küçük bir çemberin $r = \frac{\pi}{8}, \frac{\pi}{4}, \frac{3\pi}{8}, \frac{\pi}{2}$ için görüntüsü. $\frac{\pi}{2}$'de bir doğru parçasıdır.
:::

$r = \frac{\pi}{2}$'de küre, fazın çemberleri boyunca büzülerek $w \perp z$ olan bütün $[w]$'lerin kümesine, bir $\mathbb{C}P^{n-1}$'e inmiştir. Bu, $[z]$'nin eşlenik noktalar kümesidir.

## Odak noktaları

Şimdi ilk noktanın yerine bir $S \subset M$ altmanifoldu koyun ve $S$'ye ortogonal olarak başlayan jeodezikleri alın. $p \in S$ olsun, $\nu$, $S$'nin $p$'de $\nu \ne 0$ olan bir normal vektörü olsun ve $0 \le t \le b$ için $\gamma(t) = \exp_p(t\nu)$ olsun. $S_\nu$, $T_pS$'nin $\langle S_\nu X, Y \rangle = \langle \mathrm{II}(X, Y), \nu \rangle$ olan simetrik dönüşümü olsun.

::: definition def:jac-focal (Odak noktası)
$\gamma$ boyunca bir $S$-Jacobi alanı, şu koşulları sağlayan bir $J$ Jacobi alanıdır:
$$ J(0) \in T_pS , \qquad J'(0) + S_\nu J(0) \perp T_pS . $$ {#eq:jac-focal}
$0 < t_0 \le b$ için, sıfırdan farklı ($J \ne 0$) bir $S$-Jacobi alanı $J(t_0) = 0$ koşulunu sağlıyorsa $\gamma(t_0)$ noktası, $\gamma$ boyunca $S$ için bir **altmanifoldun odak noktası**dır (focal point of a submanifold). Bu alanların uzayının boyutu, noktanın katlılığıdır.
:::

::: proposition prop:jac-focal (Normal jeodeziklerin aileleri)
$\gamma$ boyunca $S$-Jacobi alanları, $f(s, t) = \exp(t \, \nu(s))$ ailelerinin $\partial_s f(0, t)$ alanlarıdır; burada $\nu(s)$, $S$'de $\sigma(0) = p$ olan bir $\sigma(s)$ eğrisi boyunca $S$'nin $\nu(0) = \nu$ olan pürüzsüz bir normal alanıdır. Bunlar, boyutu $n$ olan bir uzay oluşturur.
:::

::: proof
$f$ böyle bir aile olsun. @thm:jac-equation ispatındaki gibi küçük $|s|$ için $[0, b]$ üzerinde vardır ve $J = \partial_s f(0, t)$ bir Jacobi alanıdır. O zaman $J(0) = \sigma'(0) \in T_pS$ ve $J'(0) = D_s \nu(0)$'dır. $S$'nin $\sigma$ boyunca bir $Y(s)$ teğet alanı için $\langle \nu, Y \rangle = 0$'dır. Dolayısıyla $s = 0$'da $\langle D_s \nu, Y \rangle = -\langle \nu, D_s Y \rangle = -\langle \nu, \mathrm{II}(\sigma', Y) \rangle = -\langle S_\nu \sigma', Y \rangle$'dir. Bu, @eq:jac-focal koşuludur.

Tersine, $J$, @eq:jac-focal koşulunu sağlasın. $S$'de $\sigma'(0) = J(0)$ olan bir $\sigma$ eğrisi alın. $W(s)$, $\nu + sJ'(0)$'ın $M$'de $\sigma$ boyunca paralel taşınmışı olsun ve $\nu(s)$, $W(s)$'nin $S$'ye normal bileşeni olsun. $\sigma$ boyunca bir $\eta(s)$ normal alanı için $\langle W - \nu(s), \eta \rangle = 0$'dır. $W - \nu(s) = 0$ olan $s = 0$'daki türev $\langle J'(0) - D_s \nu(0), \eta \rangle = 0$'dır. Dolayısıyla $D_s \nu(0)$ ile $J'(0)$'ın normal bileşenleri aynıdır. İspatın birinci kısmı ve @eq:jac-focal gereğince $-S_\nu J(0)$ teğet bileşenleri de aynıdır. Demek ki $\nu(s)$'nin ailesinin alanı $J$'dir.

Bir $S$-Jacobi alanı, keyfî olarak seçilen $J(0) \in T_pS$ ve $J'(0)$'ın normal bileşeni ile verilir. Boyutların toplamı $n$'dir.
:::

$S$ bir nokta ise koşul $J(0) = 0$'dır ve bir odak noktası bir eşlenik noktadır. Genel olarak $t\gamma'$, $t > 0$ için sıfırı olmayan bir $S$-Jacobi alanıdır, dolayısıyla katlılık en çok $n - 1$'dir.

::: example ex:jac-centres (Eğrilik merkezleri)
$S \subset \mathbb{R}^n$, $p$'deki birim normali $\nu$ olan bir hiperyüzey olsun ve $e_i$, $S_\nu$'nün özdeğerleri $\kappa_i$ olan özvektörleri olsun. $\mathbb{R}^n$'de Jacobi alanları $t$'ye göre doğrusaldır. Dolayısıyla $S$-Jacobi alanları, $t\nu$ ile şunların toplamlarıdır:
$$ J_i(t) = (1 - t\kappa_i) \, e_i . $$ {#eq:jac-centres}
$p + t\nu$ boyunca odak noktaları, $\kappa_i > 0$ olan $p + \frac{1}{\kappa_i} \nu$ noktalarıdır. Bunlar bu taraftaki eğrilik merkezleridir. Pozitif bir $\kappa_i$, $S$'nin $\nu$'ye doğru büküldüğü anlamına gelir.

Düzlemde $r$ yarıçaplı çember ve $\nu = -x/r$ iç normali için $\kappa = \frac{1}{r}$'dir ($\nu$'nün dışa yöneldiği @ex:rcur-hypersurface ile karşılaştırın). Demek ki biricik odak noktası merkezdir. Dış normal için $\kappa = -\frac{1}{r}$'dir ve odak noktası yoktur.
:::

Düzlemsel bir eğri için odak noktaları onun evolütünü (@prop:scv-evolute-centres), yani normallerin zarfını oluşturur (@fig:jac-focal). @eq:jac-envelope içindeki gibi, $\rho = \frac{1}{\kappa}$ ile evolütün hız vektörü $\rho' \nu$'dür ve $\rho'$'nün işaret değiştirdiği yerlerde sivri noktaları vardır.

::: figure fig:jac-focal {fig=g8-jac-focal width=0.8}
Yarı eksenleri $2$ ve $1.4$ olan elipsin, iç tarafta odak noktasına kadar çizilmiş normalleri. Odak noktaları kalın eğriyi, elipsin evolütünü oluşturur. Bunun, dört tepe noktasına ait olan dört sivri noktası vardır.
:::

::: check chk:jac-killing
1. $S^2$'nin ekvatoru boyunca hangi Jacobi alanı, kutuplardan geçen eksen etrafındaki dönmeden gelir? Hangisi, ekvatorun bir noktası etrafındaki bir dönmeden gelir?
2. $\mathbb{C}P^3$'ün uzunluğu $2\pi$ olan bir jeodeziği üzerindeki eşlenik noktaları katlılıklarıyla bulun.
3. $\mathbb{R}^3$'te $r$ yarıçaplı bir çemberin odak noktalarını, merkezin yönüyle $\beta$ açısını yapan bir $\nu$ birim normali için bulun.
:::
