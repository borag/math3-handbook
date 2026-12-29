---
title: Bir disk üzerinde açılımlar
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/07-bsfn-fourier-bessel.md
source_hash: "326c0cdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

0 anında bir tel herhangi bir biçimde olabilir ve Fourier serileri bu biçimi sinüslerin bir toplamı olarak yazar. Bir davul da herhangi bir biçimde olabilir. Biçim yalnızca merkeze olan $r$ uzaklığına bağlıysa adaylar, $r = 1$ kenarında 0 olan $J_0(j_{0,k} r)$ fonksiyonlarıdır. Her $f(r)$'yi bunların bir toplamı olarak yazabilir miyiz? Bu kısımda $\nu > -1$ ve $j_k = j_{\nu,k}$'dir.

## Ortogonallik

$\langle f, g \rangle = \int_0^1 \overline{f(r)} \, g(r) \, r \, dr$ iç çarpımıyla $L^2((0, 1), r \, dr)$ Hilbert uzayında çalışıyoruz. $r$ ağırlığı, diskin $r \, dr \, d\theta$ alanından gelir. Bütün ciltteki gibi birinci yerin eşleniği alınır. N4'te ikinci yerin eşleniği alınır (@eq:strm-weighted), ama gerçek $J_\nu(j_k r)$ fonksiyonları için bu bir fark yaratmaz.

::: proposition prop:bsfn-orthogonality (Ortogonallik) {lean="none: Mathlib has no theorem on the zeros of Complex.besselJ"}
$\nu > -1$ olsun. O zaman
$$ \int_0^1 J_\nu(j_k r) \, J_\nu(j_l r) \, r \, dr = \begin{cases} 0 , & k \ne l , \\ \frac12 J_{\nu+1}(j_k)^2 , & k = l . \end{cases} $$ {#eq:bsfn-orthogonality}
:::

::: proof
@eq:bsfn-lommel eşitliğini $a > 0$ için $u_a(r) = a^{-\nu} J_\nu(ar)$ ile kullanırız. $k \ne l$ olmak üzere $a = j_k$ ve $b = j_l$ için sağ taraf 0'dır. $a = j_k$ ve $b \to a$ için $b^2 - a^2$'ye böleriz. Burada $u_a'(1) = a^{1-\nu} J_\nu'(a)$'dır ve $u_b(1) = b^{-\nu} J_\nu(b)$'nin $b = a$'daki değeri 0, türevi $a^{-\nu} J_\nu'(a)$'dır. Demek ki
$$ a^{-2\nu} \int_0^1 J_\nu(ar)^2 \, r \, dr = \frac{a^{1-\nu} J_\nu'(a) \; a^{-\nu} J_\nu'(a)}{2a} = \frac{a^{-2\nu}}{2} J_\nu'(a)^2 . $$
$J_\nu$'nün bir sıfırında @eq:bsfn-two-derivatives, $J_\nu'(a) = -J_{\nu+1}(a)$ verir.
:::

Demek ki uzayın normunda $f = \sum_k c_k J_\nu(j_k r)$ ise katsayılar şunlar olmalıdır:
$$ c_k = \frac{2}{J_{\nu+1}(j_k)^2} \int_0^1 f(r) \, J_\nu(j_k r) \, r \, dr . $$ {#eq:bsfn-fb-coefficients}
Bu $c_k$'lerle yazılan seriye $f$'nin **Fourier-Bessel serisi** (Fourier-Bessel series) denir.

## Tamlık

::: theorem thm:bsfn-complete ($J_\nu(j_k r)$ fonksiyonları tamdır) {lean="none: Mathlib has no theorem on the zeros of Complex.besselJ"}
$\nu > -1$ olsun. $f \in L^2((0, 1), r \, dr)$ ise ve bütün $k$'ler için $\int_0^1 f(r) \, J_\nu(j_k r) \, r \, dr = 0$ ise hemen hemen her yerde $f = 0$'dır. Demek ki bu uzaydaki her $f$, uzayın normunda, Fourier-Bessel serisinin toplamıdır ve
$$ \int_0^1 |f(r)|^2 \, r \, dr = \frac12 \sum_{k=1}^{\infty} |c_k|^2 \, J_{\nu+1}(j_k)^2 . $$ {#eq:bsfn-parseval}
:::

Plan şöyledir: $j_k$ yerine karmaşık bir $z$ sayısı koyarız. İntegral, $J_\nu$'nün bütün sıfırlarında 0 olan bir tam fonksiyon olur, dolayısıyla onu $J_\nu$'ye bölebiliriz. Oran sınırlıdır, dolayısıyla sabittir ve sabit 0'dır. O zaman $f$'nin bütün momentleri 0'dır.

::: proof
*Adım 1: tam fonksiyon olan bir oran.* $\lVert f \rVert$, $f$'nin normu olsun ve şunları koyalım:
$$ A(z) = \int_0^1 f(r) \Big( \frac r2 \Big)^\nu G_\nu(z^2 r^2) \, r \, dr , \qquad D(z) = 2^{-\nu} G_\nu(z^2) . $$
$\operatorname{Re} z > 0$ için bunlar $z^{-\nu} \int_0^1 f(r) J_\nu(zr) \, r \, dr$ ve $z^{-\nu} J_\nu(z)$'dir. $|z| \le R$ için integrand en çok $C_R |f(r)| r^{\nu+1}$'dir. $\int_0^1 r^{2\nu+1} dr < \infty$ olduğundan bu, Cauchy-Schwarz eşitsizliği gereğince integrallenebilirdir. Demek ki $A$ tam fonksiyondur (@lem:gmfn-parameter). @thm:bsfn-zeros gereğince $D$'nin sıfırları $\pm j_k$ sayılarıdır ve basittirler. Orada varsayım gereğince $A$, 0'dır. Demek ki $q = A/D$ tam fonksiyondur (@prop:cif-factor).

*Adım 2: $A$ için bir üst sınır.* $\operatorname{Re} z \ge 0$, $|z| \ge 1$ ve $y = \operatorname{Im} z$ olsun. 0 yakınında seri gereğince ve $|w| \ge 1$ için $\ell = 1$ ile @eq:bsfn-j-expansion gereğince
$$ |J_\nu(w)| \le C |w|^{-1/2} e^{|\operatorname{Im} w|} \quad (|w| \ge 1) , \qquad |J_\nu(w)| \le C |w|^\nu \quad (0 < |w| \le 1) $$
burada $\operatorname{Re} w \ge 0$'dır. $w = zr$ için bunun karesini alır ve $r$ üzerinden integral alırız:
$$ \int_0^1 |J_\nu(zr)|^2 \, r \, dr \le \frac{C}{|z|} \int_0^1 e^{2|y| r} dr + C \int_0^{1/|z|} (|z| r)^{2\nu} \, r \, dr \le \frac{C' e^{2|y|}}{|z|} \Big( \min \big( 1, \tfrac{1}{|y|} \big) + \frac{1}{|z|} \Big) . $$
Cauchy-Schwarz eşitsizliğiyle
$$ |A(z)| \le C \, \lVert f \rVert \; |z|^{-\nu-1/2} \, e^{|y|} \Big( \min \big( 1, \tfrac{1}{|y|} \big) + \frac{1}{|z|} \Big)^{1/2} . $$ {#eq:bsfn-a-bound}

*Adım 3: $D$ için bir alt sınır.* @eq:bsfn-beta-k içindeki $\beta_{\nu,K}$ ile $R_K = \beta_{\nu,K} + \frac\pi2$ olsun. Şunu sağlayan bir $c > 0$ olduğunu öne sürüyoruz:
$$ |J_\nu(z)| \ge c \, |z|^{-1/2} e^{|y|} \qquad \text{şunlar için: } |z| = R_K , \; \operatorname{Re} z \ge 0 $$ {#eq:bsfn-lower}
ve bütün büyük $K$'ler. $\ell = 1$ ile @eq:bsfn-j-expansion gereğince $|\cos \omega| \ge c' e^{|y|}$ olması yeterlidir. Burada $\operatorname{Im} \omega = y$ ve $|\cos \omega|^2 = \cos^2(\operatorname{Re} \omega) + \sinh^2 y$'dir. $|y| \ge 1$ için ikinci terim yeterlidir. $|y| \le 1$ için $z$ noktası $R_K$'ye yakındır: $\operatorname{Re} z = R_K + O(1/R_K)$. $z = R_K$'de $\omega = K\pi$'dir, dolayısıyla büyük $K$ için $\cos^2 (\operatorname{Re} \omega) \ge \frac14$'tür.

*Adım 4: Liouville.* Adım 2 ve 3 gereğince, $|z| = R_K$ ve $\operatorname{Re} z \ge 0$ için, $K$'den bağımsız bir $C$ ile $|q(z)| \le C$'dir. $q$, $z^2$'nin bir fonksiyonu olduğundan bu, bütün çember üzerinde geçerlidir. Maksimum ilkesi gereğince disk içinde $|q| \le C$'dir ve $K$ istenildiği kadar büyüktür. Demek ki $q$ sabittir (@thm:cif-liouville). $z = i R_K$'de $|y| = |z|$'dir ve @eq:bsfn-a-bound sınırında ek olarak $(2/R_K)^{1/2}$ çarpanı vardır. Demek ki $q(i R_K) \to 0$'dır. Böylece $q = 0$ ve $A = 0$'dır.

*Adım 5: momentler.* $A$'nın 0'daki bütün türevleri 0'dır. İntegral işareti altında türev alabiliriz (@eq:gmfn-parameter) ve $G_\nu$'nün bütün katsayıları 0'dan farklıdır. Demek ki bütün $m \ge 0$ için $\int_0^1 f(r) \, r^{\nu+1} \, r^{2m} dr = 0$'dır. $s = r^2$ ile bu şunu söyler:
$$ \int_0^1 h(s) \, s^m \, ds = 0 \quad (m \ge 0) , \qquad h(s) = \tfrac12 f(\sqrt s) \, s^{\nu/2} \in L^1(0, 1) . $$
$H(s) = \int_0^s h$ olsun. Bu sürekli bir fonksiyondur ve $m = 0$'dan $H(1) = 0$'dır. Fubini teoremi gereğince bütün $m \ge 0$ için $\int_0^1 H(s) \, s^m ds = \int_0^1 h(t) \frac{1 - t^{m+1}}{m + 1} dt = 0$'dır. Gerçek ve sanal kısma uygulanan @prop:sw-moments gereğince $H = 0$'dır. Demek ki hemen hemen her yerde $h = H' = 0$'dır (@thm:ldiff-ftc) ve hemen hemen her yerde $f = 0$'dır.

*Adım 6: seri.* @prop:bsfn-orthogonality gereğince $e_k = \frac{\sqrt2}{|J_{\nu+1}(j_k)|} J_\nu(j_k r)$ fonksiyonları ortonormaldir. Bunların hepsine yalnızca 0'ın ortogonal olduğunu gösterdik. Gerisi, $\langle e_k, f \rangle \, e_k = c_k J_\nu(j_k r)$ ile, @thm:hilb-parseval teoremidir.
:::

Birim disk üzerinde bunu, açıya göre Fourier serileriyle birleştirebiliriz. $n \in \mathbb{Z}$ ve $k \ge 1$ olan $J_{|n|}(j_{|n|,k} r) \, e^{in\theta}$ fonksiyonları diskin $L^2$ uzayında ortogonaldir ve tamdır. Çünkü $f(r, \theta)$ hepsine ortogonal olsun ve $f_n(r)$, $\theta \mapsto f(r, \theta)$'nın $n$ numaralı Fourier katsayısı olsun. O zaman teorem gereğince her $n$ için hemen hemen her yerde $f_n = 0$'dır, dolayısıyla hemen hemen bütün $r$'ler için bütün Fourier katsayıları 0'dır ve $f = 0$'dır. Demek ki @fig:bsfn-drum içindeki modlar, $\sin n\theta$'lı döndürülmüş modlarla birlikte, davulun her hareketini verir.

## Bir örnek

::: example ex:bsfn-disc-series ($1 - r^2$ biçimi)
$\nu = 0$ ve $f(r) = 1 - r^2$ olsun. @eq:bsfn-two-derivatives gereğince $(r J_1(jr))' = j r J_0(jr)$ ve $(r^2 J_2(jr))' = j r^2 J_1(jr)$'dir. $j = j_{0,k}$ için kısmi integrasyon şunu verir:
$$ \int_0^1 (1 - r^2) \, J_0(jr) \, r \, dr = \frac2j \int_0^1 r^2 J_1(jr) \, dr = \frac{2 J_2(j)}{j^2} = \frac{4 J_1(j)}{j^3} . $$
Son adım, $J_0(j) = 0$ ile @eq:bsfn-three-term bağıntısıdır. Demek ki $c_k = \frac{8}{j_{0,k}^3 J_1(j_{0,k})}$'dir ve
$$ 1 - r^2 = 1.108022 \, J_0(j_{0,1} r) - 0.139778 \, J_0(j_{0,2} r) + 0.045476 \, J_0(j_{0,3} r) - \cdots . $$
@eq:bsfn-uniform gereğince $|J_1(j_{0,k})| \ge c \, j_{0,k}^{-1/2}$ olduğundan $c_k = O(k^{-5/2})$'dir. Demek ki seri düzgün yakınsar, çünkü $|J_0| \le 1$'dir. Toplamı süreklidir ve hemen hemen her yerde, dolayısıyla her yerde $1 - r^2$'ye eşittir. @fig:bsfn-disc ilk toplamları gösteriyor. 1, 2 ve 3 terimli toplamların en büyük hataları $0.108$, $0.032$ ve $0.014$'tür ve hepsi $r = 0$'dadır.

@eq:bsfn-parseval Parseval formülü $\frac16 = \frac12 \sum_k \frac{64}{j_{0,k}^6}$ olduğunu söyler. Demek ki $\sum_k j_{0,k}^{-6} = \frac{1}{192}$'dir ve bu, bir Rayleigh toplamı daha verir.
:::

::: figure fig:bsfn-disc {fig=n23-bsfn-disc width=0.95}
Solda: $1 - r^2$ fonksiyonu (kalın) ve Fourier-Bessel serisinin bir terimli (kesikli) ve iki terimli (noktalı) toplamları. Sağda: bir, iki ve üç terim için hatalar, toplam eksi fonksiyon.
:::

Davul bu biçimden, durgun hâlde bırakılırsa her terim kendi frekansıyla salınır: dalgaların hızının 1 olduğu birimlerde $u(r, t) = \sum_k c_k J_0(j_{0,k} r) \cos(j_{0,k} t)$'dir. $\int_0^1 |f|^2 r \, dr$'nin $\%99.3$'ü birinci terimdedir.

::: check chk:bsfn-fourier-bessel
1. @eq:bsfn-orthogonality, $\nu = \frac12$ için ne söyler ve o zaman Fourier-Bessel serisi bilinen hangi seridir?
2. @thm:bsfn-complete ispatı, $J_\nu$'nün $\pm j_{\nu,k}$'den başka sıfırının olmadığını nerede kullanır?
3. $\nu = 0$ olan bir Fourier-Bessel serisinin her kısmi toplamı $r = 1$'de 0'dır. Bu, $f = 1$ için teoremle çelişir mi?
:::
