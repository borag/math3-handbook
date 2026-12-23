---
title: "Dirichlet ilkesinin gizlediği"
source: content/N9-partial-differential-equations/08-energy-methods/03-pne-counterexample.md
source_hash: "4c117e00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Riemann bu ilkeyi, sınır değerleri verilen bir harmonik fonksiyonun var olduğunu ispatlamak için kullandı: Dirichlet integrali en küçük olan fonksiyonu alın. Bunun iki boşluğu vardır. İntegral, bu sınır değerlerini taşıyan bütün fonksiyonlar için sonsuz olabilir. Sonlu ise değerlerinin bir infimumu vardır, ama hiçbir şey bir fonksiyonun ona ulaştığını söylemez.

## İntegralleri sonsuz olan sürekli veriler

::: proposition prop:pne-hadamard (Hadamard örneği) {lean="none: needs a series of harmonic functions on the disc with a nonintegrable Dirichlet integral, a computation with Fourier series of the boundary not done here"}
$B$ birim disk olsun ve onun sınırı üzerinde $g(\theta) = \sum_{n=1}^\infty n^{-2} \sin(n! \, \theta)$ olsun.

1. $g$ fonksiyonu süreklidir. $u(r, \theta) = \sum_{n=1}^\infty n^{-2} \, r^{n!} \sin(n! \, \theta)$ fonksiyonu $\bar B$ üzerinde sürekli, $B$'de harmonik ve $\partial B$ üzerinde $g$'ye eşittir.
2. $0 < \rho < 1$ için $u$'nun $r < \rho$ diski üzerindeki Dirichlet integrali $\pi \sum_{n=1}^\infty n! \, n^{-4} \rho^{2 \cdot n!}$'dir ve $\rho \to 1$ iken $\infty$'a ıraksar.
3. $\partial B$ üzerinde $v = g$ olan her $v \in C(\bar B) \cap C^1(B)$ için $D(v) = \infty$'dur.
:::

::: proof
*Madde 1.* Bütün $r \le 1$ için terimlerin mutlak değeri en çok $n^{-2}$'dir. Demek ki iki seri de düzgün yakınsar ve toplamlar süreklidir. Her terim, $n^{-2} (x + iy)^{n!}$'in sanal kısmı olduğundan, harmoniktir. Harmonik fonksiyonların düzgün limitinin ortalama değer özelliği vardır, dolayısıyla harmoniktir (@thm:plp-converse).

*Madde 2.* $r \le \rho$ için türev serileri düzgün yakınsar. Farklı $m$'ler için $\sin m\theta$ fonksiyonları $(0, 2\pi)$ üzerinde ortogonaldir, $\cos m\theta$ fonksiyonları da öyledir. Demek ki integral, terimlerin integrallerinin toplamıdır ve @ex:pne-disc örneğindeki hesap gereğince $r^m \sin m\theta$ terimi $\pi m \rho^{2m}$ verir. Her $N$ için toplam, ilk $N$ teriminin toplamından küçük değildir; bu $\rho \to 1$ iken $\pi \sum_{n \le N} n! \, n^{-4}$'e yakınsar. $n! \, n^{-4} \to \infty$ olduğundan bu, istediğimiz kadar büyüktür.

*Madde 3.* $m \ge 1$ için $b_m(r) = \frac1\pi \int_0^{2\pi} v(r, \theta) \sin m\theta \, d\theta$ olsun. Bu, $[0, 1]$ üzerinde süreklidir, $b_m(0) = 0$'dır ve $b_m(1)$, $g$'nin sinüs katsayısıdır. $0 < r < 1$ için $b_m' = \frac1\pi \int_0^{2\pi} v_r \sin m\theta \, d\theta$'dır ve kısmi integrasyonla $m b_m = \frac1\pi \int_0^{2\pi} v_\theta \cos m\theta \, d\theta$'dır. Bessel eşitsizliği gereğince her $M$ için şu geçerlidir:
$$ \int_0^{2\pi} \Big( v_r^2 + \frac{v_\theta^2}{r^2} \Big) r \, d\theta \ge \pi \sum_{m=1}^{M} \Big( r \, b_m'^2 + \frac{m^2 b_m^2}{r} \Big) \ge \pi \sum_{m=1}^M 2m \, b_m b_m' = \pi \sum_{m=1}^M m \, (b_m^2)' . $$
$\varepsilon < r < 1 - \varepsilon$ üzerinden integral alın ve $\varepsilon \to 0$ olsun. Demek ki şu geçerlidir:
$$ D(v) \ge \pi \sum_{m=1}^{M} m \, b_m(1)^2 . $$ {#eq:pne-fourier-bound}
$M = N!$ için sağ taraf $\pi \sum_{n \le N} n! \, n^{-4}$'tür ve bu sınırlı değildir.
:::

@fig:pne-hadamard $g$ fonksiyonunu ve integralin büyümesini gösteriyor.

::: figure fig:pne-hadamard {fig=n9-pne-hadamard width=0.95}
(a) $0 \le \theta \le \pi$ için $g$'nin $3$ ve $5$ terimli kısmi toplamları. Sonraki terimler toplamı $\sum_{n > 5} n^{-2} < 0.182$'den daha az değiştirir. (b) $N = 1, \dots, 10$ için, $u$'nun $N$ terimli kısmi toplamının bütün disk üzerindeki Dirichlet integrali, $\pi$'ye bölünmüş, logaritmik ölçekte.
:::

Demek ki $g$ için Dirichlet probleminin bir çözümü vardır ve Dirichlet ilkesi onu bulamaz. Hadamard bu akıl yürütmeyi $2^{2p}$ frekansları ve $2^{-p}$ katsayılarıyla yayımladı [@hadamard1906b]. $g$ fonksiyonu süreklidir, ama grafiği o kadar pürüzlüdür ki onun üzerindeki bir zar sonsuz enerji gerektirirdi.

## Ulaşılmayan bir infimum

Weierstrass ikinci boşluğa işaret etti. $[-1, 1]$ üzerinde $C^1$ sınıfından ve $v(-1) = 0$, $v(1) = 1$ olan bütün $v$'ler için $J(v) = \int_{-1}^1 x^2 v'(x)^2 \, dx$ olsun. $x = 0$ çevresindeki ince bir tabakada $0$'dan $1$'e tırmanan fonksiyonlar $J(v)$'yi istediğimiz kadar küçük yapar, çünkü $x^2$ orada küçüktür. Demek ki infimum $0$'dır. Ama $J(v) = 0$, $v' = 0$ olmasını, o zaman da $v(-1) = v(1)$ olmasını zorunlu kılar. @exr:pne-weierstrass hesabı ve Hilbert'in Dirichlet integrali için boşluğu kapattığı bir eşitsizliği içerir.

## Enerji uzayında minimum

Bugün boşluk bir tam uzayla kapatılır. $U$, sınırı ne olursa olsun, sınırlı, açık ve boş olmayan bir küme olsun. @def:psv-energy tanımındaki $V(U)$ enerji uzayı test fonksiyonlarının limitlerinden oluşur ve $D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$ ile, Poincaré eşitsizliği gereğince (@prop:psv-poincare), bir Hilbert uzayıdır. Orada $D(v) = D(v, v)$'dir.

::: theorem thm:pne-weak (En küçük enerji) {lean="none: Mathlib has no Sobolev space H^1_0 with the Riesz representation of the Dirichlet form"}
$U$ sınırlı, açık ve boş olmayan bir küme ve $f \in L^2(U)$ olsun. $v \in V(U)$ için $J(v) = \frac12 D(v) - \int_U f v \, dx$ olsun.

1. Öyle tek bir $u \in V(U)$ vardır ki bütün $v \in V(U)$ için $D(u, v) = \int_U f v \, dx$ olur.
2. Bütün $v \in V(U)$ için $J(v) = J(u) + \frac12 D(v - u)$'dur. Demek ki $J$'nin $V(U)$ üzerinde bir minimumu vardır ve ona ulaşan $u$'dan başka fonksiyon yoktur.
3. $u$ fonksiyonu $-\Delta u = f$'yi şu anlamda çözer:
$$ -\int_U u \, \Delta\psi \, dx = \int_U f \psi \, dx \qquad \text{şunların hepsi için: } \psi \in C_c^\infty(U) . $$ {#eq:pne-weak}
:::

::: proof
Plan: $\int_U f v \, dx$'i bir Hilbert uzayı üzerinde bir fonksiyonel olarak okuyun ve onu temsil edin.

*Madde 1.* $\ell(v) = \int_U f v \, dx$ dönüşümü $V(U)$ üzerinde doğrusaldır. $U$, aralarındaki uzaklık $d$ olan iki paralel düzlemin arasında olmak üzere, Cauchy-Schwarz eşitsizliği ve @eq:psv-poincare gereğince $|\ell(v)| \le \lVert f \rVert \lVert v \rVert \le \frac d\pi \lVert f \rVert D(v)^{1/2}$'dir. Demek ki $\ell$ sınırlıdır. Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) gereğince öyle tek bir $u \in V(U)$ vardır ki bütün $v$'ler için $D(u, v) = \ell(v)$ olur.

*Madde 2.* $\varphi = v - u \in V(U)$ olsun. O zaman $J(u + \varphi) = J(u) + D(u, \varphi) - \ell(\varphi) + \frac12 D(\varphi)$'dir ve ortadaki iki terim birbirini götürür. $D(\varphi) = 0$ ise @eq:psv-poincare gereğince $\varphi = 0$'dır.

*Madde 3.* Test fonksiyonları $V(U)$'dadır. $v = \psi$ için 1. madde $\int_U \nabla u \cdot \nabla\psi \, dx = \int_U f \psi \, dx$ verir. $\psi$ yerine $\partial_i \psi$ konmuş @eq:psv-gradient gereğince sol taraf $-\int_U u \, \Delta\psi \, dx$'tir.
:::

Bu, her sınırlı açık küme için varlıktır. Bedeli daha zayıf bir anlamdır. $u$'nun ikinci türevleri olduğunu ya da her sınır noktasında $u(x) \to 0$ olduğunu ileri sürmüyoruz. $\partial U$ üzerindeki $0$ değeri yalnızca $u \in V(U)$ ifadesindedir. Açık bir $W \subseteq U$ üzerinde $f = 0$ ise $u$, sıfır ölçülü bir küme üzerindeki bir değişiklikten sonra, Weyl lemması (@thm:plp-weyl) gereğince orada harmoniktir. Klasik bir çözüm de yeniden bulunur: $u_0 \in C^2(U) \cap C(\bar U)$, $-\Delta u_0 = f$'yi, $\partial U$ üzerinde $u_0 = 0$'ı ve $D(u_0) < \infty$'u sağlasın. O zaman @prop:psv-classical gereğince $u_0 \in V(U)$'dur. $\psi$ test fonksiyonları için kısmi integrasyonla, bütün $v \in V(U)$'lar için de limit alınarak, $D(u_0, \psi) = \int_U f \psi \, dx$'tir. Demek ki $u_0 = u$'dur.

Sınır değerleri bilinen bir fonksiyonla içeri girer. $G$, $\bar U$ üzerinde $C^2$ sınıfından olsun ve $w$, $\Delta G$ kaynağı için $V(U)$'daki çözüm olsun. O zaman bütün $\varphi \in V(U)$ için $D(w, \varphi) = -D(G, \varphi)$'dir ve @eq:pne-expand eşitliğindeki gibi, $G + w$ fonksiyonunun Dirichlet integrali $G + V(U)$ sınıfında en küçüktür. Demek ki, sınır değerleri bu daha zayıf anlamda alındığında, Riemann'ın planı, sınır değerleri verilenler olan böyle bir $G$ fonksiyonu var olur olmaz işler.

::: check chk:pne-counterexample
1. $\sum_{k=1}^\infty 2^{-sk} \, r^{2^k} \cos(2^k \theta)$ fonksiyonunun birim disk üzerindeki Dirichlet integrali hangi $s > 0$ için sonludur?
2. $f = 1$ ve $U = (0, 1)$ olsun. $u$'yu ve $J$'nin en küçük değerini bulun.
3. @thm:pne-weak teoreminin ispatı $V(U)$'nun tam olduğunu nerede kullanır?
:::
