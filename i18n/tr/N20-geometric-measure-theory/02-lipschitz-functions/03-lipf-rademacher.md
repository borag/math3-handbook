---
title: Rademacher teoremi
source: content/N20-geometric-measure-theory/02-lipschitz-functions/03-lipf-rademacher.md
source_hash: "60b485a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğru üzerindeki bir Lipschitz fonksiyonu mutlak süreklidir, dolayısıyla hemen her yerde bir türevi vardır. Birden çok değişkende bu, kısmi türevleri verir. @ex:lipf-slopes gereğince bunlar bir noktada yeterli değildir. Hemen her noktada yeterli olduklarını göstereceğiz.

$U \subseteq \mathbb{R}^n$ açık olsun. Bir $f \colon U \to \mathbb{R}^N$ dönüşümü şu koşul sağlanıyorsa $x \in U$ noktasında, $N$ satırlı ve $n$ sütunlu bir matris olan $M$ türeviyle türevlenebilirdir:
$$ \lim_{y \to x} \frac{|f(y) - f(x) - M(y - x)|}{|y - x|} = 0 . $$ {#eq:lipf-differentiable}
Bu durumda $M$ biriciktir ve $Df(x) = M$ yazarız.

## Teorem

::: theorem thm:lipf-rademacher (Rademacher)
$U \subseteq \mathbb{R}^n$ açık olsun ve $f \colon U \to \mathbb{R}^N$, $U$'nun her kompakt alt kümesi üzerinde Lipschitz olsun. O zaman $f$, $U$'nun hemen her noktasında türevlenebilirdir. $f$'nin $x$'in bir komşuluğunda sabiti $L$ ise ve $f$, $x$'te türevlenebilir ise $|Df(x)| \le L$ olur.
:::

::: proof
$U = \mathbb{R}^n$, $N = 1$ ve $\mathbb{R}^n$'nin tamamında Lipschitz olan bir fonksiyon için bu, @prop:phj-rademacher ile verilen önermedir. Bir $f = (f_1, \dots, f_N)$ dönüşümü ancak ve ancak bütün $f_i$'ler $x$'te türevlenebilir ise $x$'te türevlenebilirdir ve $N$ tane sıfır ölçülü kümenin birleşimi sıfır ölçülü bir kümedir. Bu yüzden $U$ üzerinde gerçek değerli bir fonksiyonu ele almak yeterlidir.

$\overline{B}(a, r) \subset U$ olsun. Bu kompakt yuvar üzerinde $f$ Lipschitz'tir. @thm:lipf-mcshane gereğince $\mathbb{R}^n$ üzerinde, yuvarda $f$'ye eşit olan bir Lipschitz fonksiyonu vardır ve bu fonksiyon hemen her yerde türevlenebilirdir. Dolayısıyla $f$, $B(a, r)$'nin hemen her noktasında türevlenebilirdir. Bu yuvarların sayılabilir çokluktaki bir bölümü $U$'yu örter: rasyonel $r$ ve rasyonel koordinatlı merkezler alın.

Sınır için $|v| = 1$ olsun. O zaman küçük $t$ için $|f(x + tv) - f(x)| \le L|t|$ olur. $|t|$'ye bölün ve $t \to 0$ alın.
:::

Bu teoreme **Rademacher teoremi** (Rademacher's theorem) denir. İntegraller için türevin ölçülebilir bir fonksiyon olmasına da ihtiyacımız var.

::: lemma lem:lipf-borel (Türev bir Borel fonksiyonudur)
$f \colon U \to \mathbb{R}^N$, $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde sürekli olsun. $U$'nun, $f$'nin türevlenebilir olduğu noktalarından oluşan $D$ kümesi bir Borel kümesidir ve $Df$, $D$ üzerinde bir Borel fonksiyonudur.
:::

::: proof
Rasyonel elemanlı bir $M$ matrisi ve $j, k \in \mathbb{N}$ için $A(M, j, k)$, şu koşulu sağlayan $x \in U$ noktalarının kümesi olsun:
$$ |f(y) - f(x) - M(y - x)| \le \tfrac1j |y - x| \qquad \text{şu noktaların hepsi için: } y \in U \text{ ve } |y - x| < \tfrac1k . $$
Bu küme $U$ içinde kapalıdır. $x_i \in A(M, j, k)$ noktaları $x \in U$ noktasına yakınsasın. $y \in U$ ve $|y - x| < \frac1k$ ise büyük $i$ için $|y - x_i| < \frac1k$ olur ve $x_i$ için olan eşitsizlik limite geçer, çünkü $f$ süreklidir. İddiamız şudur:
$$ D = \bigcap_{j} \bigcup_{k} \bigcup_{M} A(M, j, k) . $$ {#eq:lipf-borel}
$f$, $x$'te türevlenebilir ise her $j$ için $|M - Df(x)| \le \frac{1}{2j}$ olan rasyonel bir $M$ seçin. O zaman büyük $k$ için $x \in A(M, j, k)$ olur. Tersine $x$, sağdaki kümede olsun ve her $j$ için $M_j$ ile $k_j$ verilsin. $x$'e yakın $y$ için $|(M_i - M_j)(y - x)| \le (\frac1i + \frac1j) |y - x|$ elde ederiz, dolayısıyla $|M_i - M_j| \le \frac1i + \frac1j$ olur. $M_j$ matrislerinin bir $M$ limiti vardır ve $|M - M_j| \le \frac1j$ olur. Böylece @eq:lipf-differentiable içindeki bölüm, her $j$ için, $x$'in yakınında en çok $\frac2j$'dir ve $f$, $x$'te türevlenebilirdir.

$D$ üzerinde $Df$'nin $i$ numaralı sütunu, $k \big( f(x + \frac1k e_i) - f(x) \big)$ ifadesinin $k \to \infty$ için limitidir. $x + \frac1k e_i \notin U$ ise terimi $0$ alırız. O zaman her terim bir Borel fonksiyonudur, limit de öyledir.
:::

## Morrey eşitsizliğinden ikinci bir ispat

Lipschitz koşulu eğimi her yerde sınırlar. Daha zayıf bir koşul eğimi ortalama anlamda sınırlar. $1 \le p \le \infty$ için $W_{\mathrm{loc}}^{1,p}(U)$, kapanışı $U$'nun kompakt bir alt kümesi olan her açık $V$ için $W^{1,p}(V)$ içinde olan fonksiyonların kümesi olsun. $p > n$ ise @thm:esm-morrey gereğince böyle bir fonksiyon sürekli bir fonksiyona hemen her yerde eşittir. Bunu bir noktanın yakınında görmek için $u$'yu, $U$ içinde kompakt destekli olan ve noktanın yakınında $1$ olan pürüzsüz bir fonksiyonla çarpın. Çarpım, $n < q < \infty$, $q \le p$ için $W^{1,q}(\mathbb{R}^n)$ içindedir.

::: theorem thm:lipf-sobolev-differentiable (p > n için Sobolev fonksiyonları)
$U \subseteq \mathbb{R}^n$ açık, $n < p \le \infty$ ve $u \in W_{\mathrm{loc}}^{1,p}(U)$ sürekli olsun. O zaman $u$, $U$'nun hemen her noktasında türevlenebilirdir ve türevi hemen her yerde $\nabla u$ zayıf gradyanıdır.
:::

::: proof
$W_{\mathrm{loc}}^{1,\infty}(U)$ içindeki bir fonksiyon her sonlu $p$ için $W_{\mathrm{loc}}^{1,p}(U)$ içindedir, bu yüzden $p < \infty$ olsun. Zayıf gradyanın bir seçimi için $h = \nabla u$ yazalım.

*İyi noktalar.* Hemen her $x \in U$ noktasında şu geçerlidir:
$$ \lim_{r \to 0} \frac{1}{|B(x, r)|} \int_{B(x, r)} |h(y) - h(x)|^p \, dy = 0 . $$ {#eq:lipf-good-point}
Rasyonel koordinatlı bir $q$ vektörü için $|h - q|^p$ fonksiyonu $U$'nun kompakt alt kümeleri üzerinde integrallenebilirdir. Dolayısıyla @thm:ldiff-lebesgue-differentiation gereğince, bu fonksiyonun $B(x, r)$ üzerindeki ortalamaları sıfır ölçülü bir $Z_q$ kümesinin dışında $|h(x) - q|^p$ değerine yakınsar. $x$, sayılabilir çokluktaki $Z_q$ kümelerinin birleşiminin dışında olsun. $|h(y) - h(x)|^p \le 2^{p-1} \big( |h(y) - q|^p + |q - h(x)|^p \big)$ olduğundan, @eq:lipf-good-point içindeki ortalamaların üst limiti en çok $2^p |h(x) - q|^p$ olur. Uygun bir $q$ için bu, istediğimiz kadar küçüktür.

*Türev.* $x$ iyi bir nokta olsun. $w(x) = 0$ olan ve zayıf gradyanı $h - h(x)$ olan $w(y) = u(y) - u(x) - h(x) \cdot (y - x)$ fonksiyonunu ele alalım. $\overline{B}(x, 2\rho) \subset U$ olsun ve $\zeta$, $B(x, 2\rho)$ içinde kompakt destekli, $B(x, \rho)$ üzerinde $\zeta = 1$ olan pürüzsüz bir fonksiyon olsun. O zaman $\zeta w \in W^{1,p}(\mathbb{R}^n)$ olur. $0 < |y - x| = r \le \frac\rho2$ olsun. $B(x, 2r)$ yuvarı, $\zeta w = w$ eşitliğinin geçerli olduğu $B(x, \rho)$ içinde kalır. Böylece @eq:esm-morrey ile verilen Morrey eşitsizliğinden şunu elde ederiz:
$$ \begin{aligned} |w(y)| &= |w(y) - w(x)| \le C \, r^{1 - n/p} \Big( \int_{B(x, 2r)} |h - h(x)|^p \, dz \Big)^{1/p} \\ &= C' \, r \Big( \frac{1}{|B(x, 2r)|} \int_{B(x, 2r)} |h - h(x)|^p \, dz \Big)^{1/p} , \end{aligned} $$ {#eq:lipf-morrey-remainder}
çünkü $|B(x, 2r)|^{1/p}$, bir sabit çarpı $r^{n/p}$'dir. @eq:lipf-good-point gereğince sağ taraf, $r$ ile $0$'a yakınsayan bir niceliğin çarpımıdır. Dolayısıyla $u$, $x$'te $h(x)$ türeviyle türevlenebilirdir.
:::

Bu, Rademacher teoremini yeniden verir ve bu kez çok değişkenli Lipschitz fonksiyonları üzerine hiçbir sonuç kullanmayız. $f$, $\mathbb{R}^n$ üzerinde sabiti $L$ olan gerçek değerli bir fonksiyon olsun. Bir eksene paralel olan her doğru üzerinde $f$ mutlak süreklidir. Dolayısıyla $\partial_i f$ kısmi türevi doğrunun hemen her noktasında vardır, mutlak değeri en çok $L$'dir ve bir test fonksiyonuna karşı kısmi integrasyon yapabiliriz (@thm:ldiff-ftc). $\partial_i f$'nin var olduğu küme, @lem:lipf-borel içindeki gibi, bir Borel kümesidir. Tonelli teoremi (@thm:fub-tonelli) gereğince bu kümenin tümleyeni sıfır ölçülü bir kümedir ve $\partial_i f$ fonksiyonu zayıf türevdir. Böylece $f \in W_{\mathrm{loc}}^{1,\infty}(\mathbb{R}^n)$ olur ve @thm:lipf-sobolev-differentiable uygulanır.

## Yöntemin sınırları

$n \ge 2$ ve $p = n$ için sürekli bir temsilci bulunmayabilir.

::: example ex:lipf-poles (n üssü)
$n \ge 2$ olsun ve $0 < |x| < 1$ için $\varphi(x) = \log \big( 1 + \log \frac{1}{|x|} \big)$, $|x| \ge 1$ için $\varphi(x) = 0$ olsun. Bu fonksiyon $0$'da sonsuza ıraksar. $s = 1 + \log \frac1r$ ile, $r = |x| < 1$ için $|\nabla \varphi| = \frac{1}{rs}$ olur ve şu geçerlidir:
$$ \int_{\mathbb{R}^n} |\nabla \varphi|^n \, dx = n \omega_n \int_0^1 \frac{r^{n-1} \, dr}{r^n s^n} = n \omega_n \int_1^\infty \frac{ds}{s^n} = \frac{n \omega_n}{n - 1} , $$ {#eq:lipf-pole-energy}
burada $\omega_n$ birim yuvarın ölçüsüdür. $n = 2$ için bu, @ex:esb-loglog içindeki, enerjisi $2\pi$ olan fonksiyondur. Dolayısıyla $\varphi \in W^{1,n}(\mathbb{R}^n)$ olur.

$q_1, q_2, \dots$, $\mathbb{R}^n$'nin rasyonel koordinatlı noktaları olsun. $u(x) = \sum_j 2^{-j} \varphi(x - q_j)$ serisi $W^{1,n}(\mathbb{R}^n)$ içinde yakınsar ve her $j$ için hemen her yerde $u \ge 2^{-j} \varphi(\cdot - q_j)$ olur. Dolayısıyla her yuvarda $u$, verilen herhangi bir sayıdan, ölçüsü pozitif olan bir küme üzerinde daha büyüktür. $u$'ya hemen her yerde eşit olan hiçbir fonksiyon hiçbir noktada sürekli değildir. $n = 2$ için ayrıntılar @exr:lipf-dense-poles alıştırmasındadır.
:::

## Uzaklık fonksiyonu

::: example ex:lipf-distance (Kapalı bir kümeye uzaklık)
$F \subset \mathbb{R}^n$ kapalı, $\varnothing \ne F \ne \mathbb{R}^n$ ve $d(x) = d(x, F)$ olsun. Bu fonksiyonun sabiti $1$'dir. Bu fonksiyon nerede türevlenebilirdir?

*$F$'nin dışındaki noktalar.* $x \notin F$ olsun. *$d$ fonksiyonu, ancak ve ancak $x$'in $F$ içinde tek bir en yakın noktası varsa $x$'te türevlenebilirdir.*

$d$, $x$'te türevlenebilir olsun ve $a \in F$ bir en yakın nokta olsun. $e = \frac{x - a}{|x - a|}$ olsun. Küçük $t > 0$ için $d(x - te) = d(x) - t$ olur, çünkü $a$'nın $x - te$ noktasına uzaklığı budur ve $d$'nin sabiti $1$'dir. Dolayısıyla $\nabla d(x) \cdot e = 1$ ve $|\nabla d(x)| \le 1$ olur. Buradan $\nabla d(x) = e$ ve $a = x - d(x) \nabla d(x)$ çıkar. Böyle yalnız bir nokta vardır.

Şimdi $a$, $x$'in biricik en yakın noktası olsun ve $a_y$, $y$'nin bir en yakın noktası olsun. $y \to x$ için $a_y$ noktaları sınırlıdır ve bir alt dizinin her limiti $x$'in bir en yakın noktasıdır. Dolayısıyla $a_y \to a$ olur. $d(y) \le |y - a|$ ve $d(x) \le |x - a_y|$ olduğundan şu geçerlidir:
$$ 2 (x - a_y) \cdot (y - x) + |y - x|^2 \le d(y)^2 - d(x)^2 \le 2 (x - a) \cdot (y - x) + |y - x|^2 . $$ {#eq:lipf-distance}
Dolayısıyla $d^2$, $x$'te $2(x - a)$ gradyanıyla türevlenebilirdir. $d(x) > 0$ olduğundan, karekök olan $d$ de $x$'te türevlenebilirdir.

*$F$'nin noktaları.* Burada $d \ge 0$ fonksiyonunun bir minimumu vardır. Dolayısıyla türev, $F$'nin türevin var olduğu her noktasında $0$'dır ve bu noktalar $F$'nin hemen her noktasıdır.

Buradan, $F$ içinde iki ya da daha çok en yakın noktası olan noktaların ölçüsü $0$ olan bir küme oluşturduğu çıkar.
:::

::: check chk:lipf-rademacher
1. $\mathbb{R}^2$ üzerinde $x \mapsto |x|$ nerede türevlenebilir değildir? @ex:lipf-distance içinde $F = \{0\}$ alın.
2. @thm:lipf-sobolev-differentiable için verilen ispatta $p = n$ olduğunda hangi adım geçersiz olur?
3. $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ dönüşümünün sabiti $1$ olsun. $Df(x)$ bir noktada, satırları $(1, 1)$ ve $(0, 0)$ olan matris olabilir mi?
:::
