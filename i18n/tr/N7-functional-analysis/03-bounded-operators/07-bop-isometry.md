---
title: "İzometriler ve izomorfizmalar"
source: content/N7-functional-analysis/03-bounded-operators/07-bop-isometry.md
source_hash: "2d246b16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 3.4'teki dualler, normu koruyan doğrusal birebir örten bir dönüşüm farkıyla bulundu. Böyle bir dönüşüm, normlarla ilgili her soruda iki normlu uzayı aynı yapar.

::: definition def:bop-isometric-iso (İzometrik izomorfizma)
$X$ ve $Y$ normlu uzaylar olsun. Her $x \in X$ için $\lVert U x \rVert = \lVert x \rVert$ olan doğrusal birebir örten bir $U \colon X \to Y$ dönüşümüne **izometrik izomorfizma** (isometric isomorphism) denir. Böyle bir dönüşüm varsa $X$ ve $Y$ izometrik izomorftur ve $X \cong Y$ yazarız.
:::

::: lean def:bop-isometric-iso
:::

Bir izometrik izomorfizma, sabitleri $a = b = 1$ olan bir normlu uzay izomorfizmasıdır (@def:bsp-isomorphism). $\lVert U x - U x' \rVert = \lVert x - x' \rVert$ olduğundan metrik uzayların bir izometrisidir de (@def:ms-isometry). $X \ne \{0\}$ iken $U$ ve $U^{-1}$'in ikisinin de normu $1$'dir. Şimdiye kadar şunları bulduk:
$$ c_0^* \cong \ell^1 , \qquad (\ell^1)^* \cong \ell^\infty , \qquad (\ell^p)^* \cong \ell^q \ \ (1 < p < \infty) , $$
ve $C(K)^*$, $K$ üzerindeki işaretli Radon ölçülerinin uzayına izometrik izomorftur.

## $\ell^2$ ve $L^2[0, 1]$

Bir dizi uzayı ile bir fonksiyon uzayı aynı Hilbert uzayı olabilir.
$$ u_1 = 1 , \qquad u_{2k} = \sqrt2 \cos(2\pi k x) , \qquad u_{2k+1} = \sqrt2 \sin(2\pi k x) \qquad (k \ge 1) $$
fonksiyonları $L^2[0, 1]$ içinde bir ortonormal sistem oluşturur. $\cos nt$ ve $\sin nt$, $e^{int}$ ve $e^{-int}$'nin doğrusal bileşimleri olduğundan bu sistem, $t = 2\pi x - \pi$ değişken değişiminden sonra trigonometrik sistemin tamlığı (@thm:hilb-trig-complete) gereğince tamdır.

::: example ex:bop-ell2-l2 ($\ell^2$'den $L^2[0, 1]$ üzerine bir izometrik izomorfizma)
$a \in \ell^2$ için $U a = \sum_{n \ge 1} a_n u_n$ olsun. Parseval özdeşliği (@thm:hilb-parseval) gereğince seri $L^2[0, 1]$ içinde yakınsar ve $\lVert U a \rVert = \lVert a \rVert_2$ olur. Her $f \in L^2[0, 1]$, $f = \sum_n \langle f, u_n \rangle u_n$'dir, dolayısıyla $a_n = \langle f, u_n \rangle$ ile $f = U a$ olur ve $U$ örtendir. Demek ki $U$ bir izometrik izomorfizmadır ve $\ell^2 \cong L^2[0, 1]$ olur. $f(x) = x$ için $\langle f, u_1 \rangle = \frac12$, $\langle f, u_{2k} \rangle = 0$ ve $\langle f, u_{2k+1} \rangle = -\sqrt2/(2\pi k)$ olur. O zaman $\lVert a \rVert_2^2 = \frac14 + \sum_k 1/(2\pi^2 k^2) = \frac14 + \frac1{12} = \frac13 = \lVert f \rVert^2$'dir.
:::

Aynı ispat, herhangi bir tam ortonormal diziyle, sonsuz boyutlu her ayrılabilir Hilbert uzayı için işe yarar (@thm:hilb-separable). $U$ yoluyla, $L^2[0, 1]$ üzerindeki her $T$ operatörü $\ell^2$ üzerindeki $U^{-1} T U$ operatörüne, yani elemanları $\langle T u_j, u_i \rangle$ olan sonsuz bir matrise dönüşür. Başka bir taban başka bir matris verir. Bölüm 10, $\sqrt2 \sin(n\pi x)$ fonksiyonlarının da bir tam ortonormal sistem oluşturduğunu gösterir ve o tabanda $K$, elemanları $1/(n^2 \pi^2)$ olan köşegen matristir.

$L^2[0, 1]$ uzayı $L^1[0, 1]$'e ya da $C[0, 1]$'e izometrik izomorf değildir. Bir izometrik izomorfizma kesin dışbükeyliği korur; $L^2$'de bu özellik vardır, öteki ikisinde yoktur (@prop:bsp-not-strictly-convex).

## Normu koruyan ama örten olmayan dönüşümler

Normu koruyan doğrusal bir dönüşüm birebirdir, ama örten olmak zorunda değildir. N3 böyle bir dönüşüme izometrik gömme der (@def:ms-isometry).

::: proposition prop:bop-shift-isometry (Kaydırma örten değildir)
1. $X$ sonlu boyutlu bir normlu uzay olsun. Normu koruyan her doğrusal $T \colon X \to X$ dönüşümü bir izometrik izomorfizmadır.
2. $\ell^2$ üzerindeki $S$ sağa kaydırması normu korur ve örten değildir. Dahası $S^* S = I$ olur ve $S S^*$, kapalı $\{ x : x_1 = 0 \}$ alt uzayı üzerine ortogonal izdüşümdür.
:::

::: proof
1. $T x = 0$ ise $\lVert x \rVert = 0$ olur, dolayısıyla $T$ birebirdir. Rank-sıfırlık teoremi gereğince $T$ örtendir.
2. Kısım 3.1, $S$'nin normu koruduğunu gösterdi ve $e_1$ onun görüntü kümesinde değildir. Ayrıca $S^* S x = x$'tir. $P = S S^*$ dönüşümü $x_1$ yerine $0$ koyar, dolayısıyla $P^2 = P$ olur, görüntü kümesi $\{ x : x_1 = 0 \}$'dır ve $x - P x = x_1 e_1$ bu görüntü kümesine ortogonaldir.
:::

::: lean prop:bop-shift-isometry
:::

Demek ki sonlu boyuttan sonsuz boyuta geçiş, normu koruyan dönüşümler için bile, birebirin örten anlamına geldiği kuralını bozar. Aynısı $L^2[0, 1]$ içinde de olur. $x \le \frac12$ için $(W f)(x) = \sqrt2 f(2x)$ ve $x > \frac12$ için $(W f)(x) = 0$ olan dönüşüm normu korur, çünkü $\int_0^{1/2} 2 f(2x)^2 \, dx = \int_0^1 f(t)^2 \, dt$'dir. Görüntü kümesi, $(\frac12, 1]$ üzerinde $0$ olan fonksiyonların alt uzayıdır.

## Üniter operatörler

A2, sonlu boyutlu karmaşık bir iç çarpım uzayı üzerindeki bir $U$ operatörüne, iç çarpımları koruduğunda üniter der (@def:cip-unitary). Bir $H$ Hilbert uzayında aynı sözcük, Bölüm 2'deki gibi, örten olan ve iç çarpımları koruyan bir $U \in B(H)$ operatörü için kullanılır. Gerçek skalerlerde böyle bir $U$'ya ortogonal da denir. Kutuplama özdeşliği (@prop:cip-polarization) ve onun gerçek biçimi $\langle x, y \rangle = \frac14 (\lVert x + y \rVert^2 - \lVert x - y \rVert^2)$ gereğince, doğrusal bir dönüşüm ancak ve ancak normları koruyorsa iç çarpımları korur. Demek ki üniter bir operatör, $H$'den kendisi üzerine bir izometrik izomorfizmadır.

::: example ex:bop-unitary ($L^2[0, 1]$ üzerinde üniter operatörler)
$(R f)(x) = f(1 - x)$ yansıması üniterdir ve $R^2 = I$ olur. Hemen her yerde $|g| = 1$ iken $M_g$ operatörü üniterdir; örneğin $[0, \frac12)$ üzerinde $g = 1$ ve $[\frac12, 1]$ üzerinde $g = -1$. $\ell^2$ üzerindeki $S$ sağa kaydırması ve yukarıdaki $W$ dönüşümü üniter değildir, çünkü örten değildir.
:::

## Matrislerden operatörlere

Bu bölüm, matrisler için doğru olup operatörler için bozulan üç olguyla karşılaştı. Birebir bir operatör örten olmak zorunda değildir. Bir operatörün görüntü kümesi kapalı olmak zorunda değildir. Bir fonksiyonel sınırlı olmak zorunda değildir ve $C[0, 1]$ için olduğu gibi, bir uzayın duali uzaydan daha büyük olabilir. Başka olgular yeni bir ispatla ayakta kalır. $V$'nin normuna yine bir test fonksiyonunda ulaşılır ve $I - \lambda V$'nin tersi yine bir geometrik seridir.

Bölüm 8, 9 ve 10 bu karşılaştırmayı sürdürür. Bölüm 8 eşlenik operatörü ve spektrumu tanımlar ve $V$'nin özdeğeri olmadığını gösterir. Bölüm 9, $V$ ve $K$ gibi, matris teorisinin çoğunun ayakta kaldığı kompakt operatörleri inceler. Bölüm 10, kompakt öz-eşlenik operatörler için, $K$'yi köşegenleştiren spektral teoremi ispatlar.

::: check chk:bop-isometry
1. $(x_1, x_2, \ldots) \mapsto (x_2, x_1, x_4, x_3, \ldots)$ dönüşümünün $\ell^2$ üzerinde üniter bir operatör olduğunu gösterin.
2. $S^*$ sola kaydırması $\ell^2$'nin bir izometrik gömmesi midir?
3. @ex:bop-ell2-l2 örneğindeki $u_n$ sistemiyle $f = \mathbb{1}_{[0, 1/2]}$ ve $n = 1, 2, 3$ için $\langle f, u_n \rangle$ değerlerini bulun.
:::
