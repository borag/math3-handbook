---
title: "Daha büyük iki teorem"
source: content/N15-several-complex-variables/08-analytic-sets/09-aset-remmert.md
source_hash: "bf3cb695"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım iki teoremi ispatsız ifade eder. İkisi de önceki iki kısmın bir varsayımını kaldırır. İkisinin de bir ispatı [@demailly2012, Bölüm II, Kısım 8] içindedir.

Birincisi kapanışlar üzerinedir. $B$, $\Omega$'da bir analitik küme ve $A$, daha küçük olan açık $\Omega \setminus B$ kümesinde bir analitik küme olsun. $A$'nın $\Omega$'daki kapanışı analitik midir?

::: theorem thm:aset-remmert-stein (Remmert ve Stein) {lean="none: stated without proof"}
$B$, açık bir $\Omega \subseteq \mathbb{C}^n$ kümesinde bir analitik küme ve $A$, $\Omega \setminus B$'de bir analitik küme olsun. $\dim B \le p$ ve bütün $x \in A$ için $\dim_x A > p$ olan bir $p$ sayısı varsa $A$'nın $\Omega$'daki $\bar A$ kapanışı $\Omega$'da bir analitik kümedir.
:::

Teorem [@remmertstein1953] içindendir. Eşit boyutlar yetmez. $\mathbb{C}^2$'de $B = \{z = 0\}$ ve $A = \{(z, w) : z \ne 0, \ w = e^{1/z}\}$ olsun. İkisinin de boyutu 1'dir. $w_0 \ne 0$ için, $e^c = w_0$ olmak üzere, $z_m = (c + 2\pi im)^{-1}$ sayıları $(z_m, w_0) \in A$ noktalarını verir ve $z_m \to 0$'dır. $\bar A$'nın analitik olduğunu varsayalım ve $f$, onun $(0, w_0)$ yakınındaki denklemlerinden biri olsun. $w_0$ yakınındaki her $w$ için $f(\cdot, w)$ fonksiyonunun $0$'a yakınsayan sıfırları vardır, dolayısıyla $f(\cdot, w) = 0$'dır. O hâlde $(0, w_0)$ yakınında $f = 0$'dır ve $\bar A$ bir yuvar içerir. Ama $\bar A \subseteq A \cup B$'nin iç noktası yoktur. Demek ki $\bar A$ analitik değildir.

Bu teoremle Chow teoreminin ispatı kısadır.

*@thm:aset-chow teoreminin, @thm:aset-remmert-stein teoreminden ikinci ispatı.* $V \ne \emptyset$ ve $C \subseteq \mathbb{C}^{n + 1} \setminus \{0\}$ onun konisi olsun. Her noktada boyutu en az 1'dir ve $\{0\}$'ın boyutu $0$'dır. Demek ki $C \cup \{0\}$, $\mathbb{C}^{n + 1}$'de analitiktir. $f_1 = \dots = f_m = 0$, onun $0$ çevresindeki bir yuvardaki denklemleri olsun ve $f_{ij}$, $j$. dereceden homojen polinomlar olmak üzere $f_i = \sum_j f_{ij}$ olsun. $z \in C$ ve küçük bütün $\lambda \ne 0$ için $\lambda z \in C$'dir, dolayısıyla

$$ 0 = f_i(\lambda z) = \sum_j \lambda^j f_{ij}(z) . $$ {#eq:aset-homogeneous-parts}

O hâlde bütün $i$ ve $j$'ler için $f_{ij}(z) = 0$'dır. Tersine, $z \ne 0$ ise ve bütün $f_{ij}(z)$'ler $0$ ise küçük $\lambda \ne 0$ için $\lambda z \in C$'dir, dolayısıyla $z \in C$'dir. @thm:noeth-hilbert-basis gereğince $f_{ij}$'lerden sonlu sayıdası yeter.

Bu ispat daha kısadır, ama @sec:aset-chow kısmının tamamından daha zor bir teorem kullanır. Birinci ispat hesaplayabileceğimiz denklemler de verir.

İkinci teorem görüntüler üzerinedir. @thm:aset-finite içinde lifler sonludur.

::: theorem thm:aset-remmert (Remmert'in has dönüşüm teoremi) {lean="none: stated without proof"}
$X$, $\mathbb{C}^N \times \mathbb{P}^M$'nin açık bir alt kümesinde bir analitik küme ve $D \subseteq \mathbb{C}^m$ açık olsun. $F : X \to D$ has holomorf bir dönüşümse $F(X)$, $D$'de bir analitik kümedir.
:::

Burada analitik, $\mathbb{P}^n$ için olduğu gibi, koordinat haritalarının her birinde analitik demektir. Teorem bütün $X$ karmaşık uzayları için geçerlidir [@remmert1957]. $M = 0$ için, yani $X \subseteq \mathbb{C}^N$ için yeni bir şey söylemez: orada has bir dönüşümün lifleri @prop:aset-compact gereğince sonludur. Yeni durumda pozitif boyutlu kompakt lifler vardır. Bir örnek $\mathbb{P}^N \times D \to D$ izdüşümü ve onun bir analitik kümeye kısıtlamasıdır. Orada teorem, homojen değişkenlerin yok edilebileceğini söyler.

::: example ex:aset-image (Analitik olmayan bir görüntü)
$\mathbb{C}^2$ üzerinde $F(z, w) = (z, zw)$ olsun. Görüntü $x \ne 0$ olan her $(x, y)$'yi, yani $F(x, y/x)$'i ve ayrıca $0$'ı içerir. Demek ki
$$ F(\mathbb{C}^2) = \{(x, y) : x \ne 0\} \cup \{(0, 0)\} . $$ {#eq:aset-bad-image}
Bu küme kapalı değildir (@fig:aset-image), dolayısıyla analitik değildir. Dönüşüm has değildir: $0$ üzerindeki lif bütün $z = 0$ doğrusudur. Doğruyu kompakt yaparsak kusur ortadan kalkar. $X$, $xt = ys$ olan bütün $((x, y), [s : t]) \in \mathbb{C}^2 \times \mathbb{P}^1$'lerin kümesi, yani $\mathbb{C}^2$'nin $0$'daki *patlatması* olsun. $\mathbb{P}^1$ kompakt olduğundan $X \to \mathbb{C}^2$ izdüşümü hastır. Görüntüsü $\mathbb{C}^2$'dir. $F$ dönüşümü, $z = x$ ve $w = t/s$ ile, $s \ne 0$ parçası üzerinde bu izdüşümdür. Eksik olan $y \ne 0$ ile $(0, y)$ noktaları $\mathbb{P}^1$'in tek bir noktasından, $s = 0$'dan gelir.
:::

::: figure fig:aset-image {fig=n15-aset-image width=1.0 panels=2}
$F(z, w) = (z, zw)$ altındaki görüntülerin gerçek noktaları. Solda: $|z| < 1$, $|w| < 1$ polidiskinin görüntüsü, $0$ noktasıyla birlikte $|y| < |x| < 1$'dir. Sağda: $\mathbb{C}^2$'nin görüntüsü, $y \ne 0$ olan $(0, y)$ noktaları dışında her şeydir.
:::

::: check chk:aset-remmert
1. $\mathbb{C}^3$'te $B = \{0\}$ olsun ve $A$, $\mathbb{C}^3 \setminus \{0\}$'da saf boyutu 1 olan bir analitik küme olsun. $\bar A$, $\mathbb{C}^3$'te analitik midir?
2. $\mathbb{C} \setminus \{0\}$'da, $\mathbb{C}$'deki kapanışı analitik olmayan bir $A$ analitik kümesi verin. @thm:aset-remmert-stein teoreminin hangi varsayımı sağlanmaz?
:::
