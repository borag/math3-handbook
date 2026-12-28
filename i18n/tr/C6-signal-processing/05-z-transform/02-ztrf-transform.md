---
title: "z dönüşümü"
source: content/C6-signal-processing/05-z-transform/02-ztrf-transform.md
source_hash: "fec413e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 5.1'deki iki seri, düzlemin farklı parçalarında yakınsar. Her sinyalin kendi parçası vardır.

## Tanım

::: definition def:ztrf-z-transform (z dönüşümü, yakınsama bölgesi)
$x$ bir sinyal olsun. Bunun **z dönüşümü** (z-transform) şudur:
$$ X(z) = \sum_{n \in \mathbb{Z}} x[n]\, z^{-n} , $$ {#eq:ztrf-transform}
ve toplamın mutlak yakınsadığı her $z \in \mathbb{C} \setminus \{0\}$'da tanımlıdır. $x$'in **yakınsama bölgesi** (region of convergence), $\mathbb{C} \setminus \{0\}$'ın, üzerinde toplamın mutlak yakınsadığı en büyük açık alt kümesidir.
:::

::: lean def:ztrf-z-transform
:::

$-1, 0, 1$ zamanlarındaki $x = (3, 0, 1)$ sinyali için $X(z) = 3z + \frac1z$'dir. Her sonlu sinyalin bölgesi $\mathbb{C} \setminus \{0\}$'dır.

Birim çember üzerinde $X(e^{i\omega}) = \sum_n x[n] e^{-in\omega} = \hat x(\omega)$'dır. Demek ki @def:ltis-frequency-response tanımındaki $\hat x$ dönüşümü, birim çember üzerindeki z dönüşümüdür. $X(\rho e^{i\omega})$ ise $x[n] \rho^{-n}$ sinyalinin $\hat x$ dönüşümüdür.

$z$'deki mutlak yakınsama yalnızca $|z|$'ye bağlıdır, dolayısıyla bölge $0$ çevresindeki çemberlerin bir birleşimidir. Onu iki $r, R \in [0, \infty]$ sayısı betimler:
$$ r = \limsup_{n \to \infty} |x[n]|^{1/n} , \qquad \frac1R = \limsup_{n \to \infty} |x[-n]|^{1/n} . $$ {#eq:ztrf-radii}

::: proposition prop:ztrf-region (Bölge bir dairesel halkadır) {lean="none: the annulus of convergence needs the root test for two sided Laurent series with the radii of eq:ztrf-radii, which Mathlib does not have"}
$x$ bir sinyal, $r$ ve $R$ de @eq:ztrf-radii içindeki sayılar olsun.

(a) @eq:ztrf-transform toplamı $r < |z| < R$ için mutlak yakınsar. $0 < |z| < r$ için mutlak yakınsamaz, $|z| > R$ için de mutlak yakınsamaz.

(b) $r < R$ ise yakınsama bölgesi $r < |z| < R$ dairesel halkasıdır. Bunun üzerinde $X$ holomorftur ve @eq:ztrf-transform, onun $0$ çevresindeki Laurent serisidir. $r \ge R$ ise bölge boştur.

(c) İki sinyalin, iki bölgenin de içinde kalan ortak bir $r' < |z| < R'$ dairesel halkası üzerinde z dönüşümleri aynıysa, sinyaller eşittir.
:::

::: proof
(a) $n \ge 0$ üzerinden toplam, katsayıları $x[n]$ olan, $\frac1z$'nin bir kuvvet serisidir. Cauchy-Hadamard formülü (@thm:cps-cauchy-hadamard) gereğince $|\frac1z| < \frac1r$ için mutlak yakınsar ve $|\frac1z| > \frac1r$ için terimleri $0$'a yakınsamaz. $n < 0$ üzerinden toplam, katsayıları $x[-n]$ olan, $z$'nin bir kuvvet serisidir. $|z| < R$ için mutlak yakınsar ve $|z| > R$ için terimleri $0$'a yakınsamaz.

(b) $r < R$ için bölge, (a) gereğince açık dairesel halkayı içerir ve bölgenin başka her noktası iki çemberden birinin üzerindedir. Böyle bir noktası olan açık bir küme, çemberin iki yanından da noktalar içerir ve bir yan (a) ile dışlanmıştır. İki kuvvet serisi holomorftur, dolayısıyla $X$ de öyledir. $r \ge R$ için toplam en çok $|z| = r = R$ için mutlak yakınsar ve bir çemberin bir alt kümesinin açık bir parçası yoktur.

(c) Bir fonksiyonun bir dairesel halka üzerindeki Laurent serisi biriciktir (@prop:laur-uniqueness).
:::

Önerme sınırın iki çemberi hakkında hiçbir şey söylemez ve genel olarak doğru olan bir şey de yoktur. $n < 0$ için $x[n] = 0$ olmak üzere, $n \ge 0$ için $x[n] = 1$ ve $x[n] = \frac{1}{(n+1)^2}$ sinyallerinin ikisinin de bölgesi $|z| > 1$'dir. $|z| = 1$ çemberi üzerinde birinci toplam hiçbir zaman yakınsamaz, ikincisi her zaman yakınsar.

Bölge boş olabilir. Bütün $n$'ler için $x[n] = 1$ olan sabit sinyalde $r = R = 1$'dir ve toplamı hiçbir $z$ için yakınsamaz. $\frac{1}{1 + n^2}$ sinyalinde de $r = R = 1$'dir. Toplamı birim çember üzerinde mutlak yakınsar, başka hiçbir yerde yakınsamaz; dolayısıyla bir $\hat x$ dönüşümü vardır, ama dairesel halkası yoktur.

## Tek bir formül, iki sinyal

::: example ex:ztrf-two-sequences (Formülü aynı olan iki dizi)
$a \ne 0$ olsun. $n \ge 0$ için $u[n] = a^n$, $n < 0$ için $u[n] = 0$ olan sinyalin dönüşümü $|z| > |a|$ için $U(z) = \sum_{n \ge 0} \big( \frac az \big)^n = \frac{1}{1 - a/z}$'dir. $n < 0$ için $v[n] = -a^n$, $n \ge 0$ için $v[n] = 0$ olan sinyal için şu geçerlidir:
$$ V(z) = -\sum_{m \ge 1} \Big( \frac za \Big)^m = -\frac{z/a}{1 - z/a} = \frac{1}{1 - a/z} \qquad (|z| < |a|) . $$
Formül aynıdır; bölgeler ise $a$'dan geçen çemberin dışı ve içidir. $a = 0.7$ için yalnızca $u$, $a = 1.5$ için yalnızca $v$, $\ell^1$'dedir.
:::

Demek ki bir z dönüşümü, bir dairesel halkayla birlikte bir formüldür. Dairesel halkada hiçbir kutup yoktur, çünkü $X$ orada holomorftur. Bir rasyonel fonksiyonun kutuplarından geçen çemberler düzlemi, her biri bir sinyale ait olan dairesel halkalara böler. Bkz. @fig:ztrf-regions.

::: figure fig:ztrf-regions {fig=c6-ztrf-regions width=1}
Üç sinyal (üstte) ve yakınsama bölgeleri (altta, gri); birim çember kesikli, kutuplar çarpı işaretidir. (a) $n \ge 0$ için $0.7^n$'nin bölgesi, $0.7$'den geçen çemberin dışıdır. (b) $n < 0$ için $-1.5^n$'nin bölgesi, $1.5$'ten geçen çemberin içidir. (c) İkisinin toplamının bölgesi, çemberler arasındaki dairesel halkadır.
:::

Bölge birim çemberi içeriyorsa $x \in \ell^1$'dir. Karşıtı $\frac{1}{1+n^2}$ için yanlıştır. Kısım 5.3'teki özyinelemeler için doğrudur.

## Kurallar

::: proposition prop:ztrf-rules (z dönüşümünün kuralları) {lean="none: this library has only the transforms of parts (a) and (b), not the regions and the other rules"}
$x$ ve $y$'nin dönüşümleri $X$ ve $Y$, boş olmayan bölgeleri $A_x$ ve $A_y$ olsun ve $c \in \mathbb{C} \setminus \{0\}$ olsun.

(a) $k \in \mathbb{Z}$ için ötelenmiş $S^k x$ sinyalinin dönüşümü $z^{-k} X(z)$, bölgesi $A_x$'tir.

(b) $c^n x[n]$ sinyalinin dönüşümü $X(z/c)$, bölgesi $|c| A_x$'tir.

(c) $n\, x[n]$ sinyalinin dönüşümü $-z X'(z)$, bölgesi $A_x$'tir.

(d) $A_x \cap A_y$ boş değilse, $\alpha, \beta \in \mathbb{C}$ için $\alpha x + \beta y$ sinyalinin dönüşümü $\alpha X + \beta Y$'dir ve bölgesi $A_x \cap A_y$'yi içerir.

(e) $A_x \cap A_y$ boş değilse $\sum_k x[k]\, y[n-k]$ toplamı her $n$ için mutlak yakınsar. $x * y$'nin dönüşümü $X(z)\, Y(z)$'dir ve bölgesi $A_x \cap A_y$'yi içerir.
:::

::: proof
\(a) maddesi @exr:ztrf-shift alıştırmasıdır. (b) için $\sum_n c^n x[n] z^{-n} = \sum_n x[n] (z/c)^{-n}$'dir. (d) maddesi mutlak yakınsak iki toplamı toplar.

(c) Bir Laurent serisinin dairesel halkası üzerinde terim terim türevi alınabilir, dolayısıyla $-zX'(z) = \sum_n n\, x[n] z^{-n}$'dir. $n^{1/n} \to 1$ olduğundan $n$ çarpanı @eq:ztrf-radii içindeki $r$ ve $R$ sayılarını değiştirmez.

(e) $z \in A_x \cap A_y$ olsun. Hiçbir terim negatif olmadığından istediğimiz sırada toplayabiliriz:
$$ \sum_n \sum_k |x[k]\, y[n-k]|\, |z|^{-n} = \Big( \sum_k |x[k]| |z|^{-k} \Big) \Big( \sum_m |y[m]| |z|^{-m} \Big) < \infty . $$
Demek ki içteki toplam her $n$ için sonludur ve sıranın mutlak değer çizgileri olmadan aynı biçimde değiştirilmesi $X(z) Y(z)$'yi verir.
:::

\(e) maddesi, @eq:ltis-product-rule eşitliğinin çember üzerinde yaptığı gibi, bir evrişimi bir çarpıma çevirir, ama büyüyen sinyaller için de işler.

\(d) ve (e)'deki bölgeler kesişimden büyük olabilir. Bölgesi $|z| > 2$ olmak üzere $n \ge 0$ için $x[n] = 2^n$ ve $y = \delta - 2S\delta$ olsun. O zaman $X(z) Y(z) = \frac{1}{1 - 2/z} \cdot \big( 1 - \frac2z \big) = 1$'dir, dolayısıyla $x * y = \delta$'dır ve bölgesi $\mathbb{C} \setminus \{0\}$'ın bütünüdür. $Y$'nin sıfırı $X$'in kutbunu kaldırmıştır.

## Sinyale geri dönüş

::: theorem thm:ztrf-inversion (z dönüşümünün ters çevrilmesi) {lean="none: the inversion formula needs the circle integral of a Laurent series on an annulus term by term, which Mathlib does not give in this form"}
$x$'in boş olmayan bir $A$ yakınsama bölgesi olsun. $\rho$, $\{ |z| = \rho \} \subset A$ olan bir yarıçap olsun ve $|z| = \rho$ çemberi saat yönünün tersine bir kez dolanılsın. O zaman her $n \in \mathbb{Z}$ için şu geçerlidir:
$$ x[n] = \frac{1}{2\pi i} \oint_{|z| = \rho} X(z)\, z^{n-1}\, dz . $$ {#eq:ztrf-inversion}
$X$, $|z| \le \rho$ diskini içeren bir açık küme üzerinde, sonlu sayıda nokta dışında holomorf olan bir fonksiyona genişliyorsa şu geçerlidir:
$$ x[n] = \sum_{|p| < \rho} \operatorname{Res}\big( X(z)\, z^{n-1},\, p \big) , $$ {#eq:ztrf-residues}
burada toplam, $X(z) z^{n-1}$'in $|z| < \rho$ diskindeki $p$ tekil noktaları üzerindendir; bunlardan biriyse $p = 0$ da buna dâhildir.
:::

::: proof
@prop:ztrf-region gereğince $X(z) = \sum_m x[-m]\, z^m$, $X$'in $A$ üzerindeki Laurent serisidir. @thm:laur-laurent gereğince bunun $z^m$ katsayısı $\frac{1}{2\pi i} \oint X(z)\, z^{-m-1}\, dz$'dir ve çemberin yarıçapı bölgenin içindeki herhangi bir yarıçap olabilir. $m = -n$ koyun. Bu, @eq:ztrf-inversion eşitliğidir. İkinci formül, $X(z)\, z^{n-1}$ fonksiyonu için rezidü teoremidir (@thm:res-residue-theorem). Çember $A$'da bulunduğundan üzerinde hiçbir tekil nokta yoktur.
:::

$\frac{1}{1 - a/z}$ için $a$'yı içine alan bir çember @ex:ztrf-two-sequences örneğindeki $u$ sinyalini, $a$'yı dışarıda bırakan bir çember $v$'yi verir. $\rho = 1$ ve $z = e^{i\omega}$ için bu, @eq:ltis-inversion ters çevirme formülüdür.

::: example ex:ztrf-inversion (Çift katlı bir kutup)
$|z| > 0.5$ bölgesi üzerinde $X(z) = \frac{1}{(1 - 0.5/z)^2}$ olsun. $n \ge 0$ için $X(z) z^{n-1} = \frac{z^{n+1}}{(z - 0.5)^2}$ fonksiyonunun tek bir tekil noktası, $0.5$'te mertebesi $2$ olan bir kutbu vardır. @prop:res-higher-pole gereğince rezidüsü $z^{n+1}$'in $0.5$'teki türevidir, dolayısıyla $x[n] = (n+1)\, 0.5^n$'dir. $n < 0$ için @eq:ztrf-inversion içinde $\rho \to \infty$ alın. İntegral en çok, $0$'a yakınsayan $C \rho^n$'dir, dolayısıyla $x[n] = 0$'dır. İlk örnekler $1, 1, 0.75, 0.5, 0.3125$'tir.
:::

::: check chk:ztrf-transform
1. $x[n] = 0.5^{|n|}$'nin dönüşümünü ve bölgesini bulun. Hangi iki kutbu vardır?
2. $\frac{1}{1 - 0.5/z} + \frac{1}{1 - 3/z}$ formülü üç sinyale aittir. Bölgelerini söyleyin. Bunlardan hangisi $\ell^1$'dedir?
3. $n \ge 0$ için $n\, a^n$'nin dönüşümünü bulmak için @prop:ztrf-rules[(c)] önermesini kullanın.
:::
