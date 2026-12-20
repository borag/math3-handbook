---
title: Alıştırmalar
source: content/A3-groups/02-subgroups-cosets/exercises.md
source_hash: "5b875de1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cos-subgroups-z8 {level=1}
$\mathbb{Z}/8$ ve $\mathbb{Z}/10$ gruplarının bütün alt gruplarını, her birinin bir üreteciyle birlikte sıralayın ve alt grup kafeslerini çizin.
:::

::: exercise exr:cos-cosets-4z {level=1}
1. $\mathbb{Z}$ içinde $4\mathbb{Z}$ alt grubunun yan kümelerini yazın. $[\mathbb{Z} : 4\mathbb{Z}]$ kaçtır?
2. $\mathbb{Z}/12$ içinde $\langle 4 \rangle$ alt grubunun yan kümelerini yazın ve her birinin $\langle 4 \rangle$ kadar elemanı olduğunu kontrol edin.
:::

::: exercise exr:cos-orders-u12 {level=1}
$U(12) = \{1, 5, 7, 11\}$ grubunun her elemanının mertebesini bulun. $U(12)$ grubunun devirli olmadığını ve $V_4$ ile izomorf olduğunu gösterin.
:::

::: exercise exr:cos-which-subgroups {level=1}
Bu kümelerden hangileri alt gruptur? Her cevap için bir gerekçe verin.

1. $\mathbb{Z}/12$ içinde $\{0, 4, 8\}$.
2. $S_4$ içinde $\{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$.
3. $S_3$ içinde $\{e, (1\ 2), (1\ 3)\}$.
4. $\mathrm{GL}_2(\mathbb{R})$ içinde köşegen elemanları pozitif olan köşegen matrisler.
5. $\mathbb{C}^\times$ içinde, çarpma işlemine göre, modülü 2 olan karmaşık sayılar.
:::

::: exercise exr:cos-cyclic-order {level=2}
Her devirli alt grubun mertebesini bulun.

1. $\mathbb{Z}/12$ içinde $\langle 8 \rangle$.
2. $S_5$ içinde $\langle (1\ 2\ 3)(4\ 5) \rangle$.
3. $U(7)$ içinde $\langle 3 \rangle$. $U(7)$ devirli midir?
4. $D_6$ içinde $\langle r^2 \rangle$.
:::

::: exercise exr:cos-subgroups-z24 {level=2}
$\mathbb{Z}/24$ grubunun alt gruplarını, her birinin bir üreteci ve mertebesiyle birlikte sıralayın. Hangileri $\langle 8 \rangle$ alt grubunu içerir? Hangileri $\langle 4 \rangle$ içinde yer alır?
:::

::: exercise exr:cos-union {level=2}
$H$ ve $K$, bir $G$ grubunun alt grupları olsun. $H \cup K$ kümesinin, ancak ve ancak $H \subseteq K$ ya da $K \subseteq H$ ise bir alt grup olduğunu gösterin. *İpucu.* İkisi de doğru değilse $h \in H \setminus K$ ve $k \in K \setminus H$ alın ve $hk$ elemanının nerede olduğunu sorun.
:::

::: exercise exr:cos-cayley-z2-z4 {level=2}
$G$, $a$ elemanı $\mathbb{Z}/2$ içinde, $b$ elemanı $\mathbb{Z}/4$ içinde olan $(a, b)$ ikililerinin kümesi olsun ve işlem koordinat koordinat toplama olsun. Bu durumda $G$, mertebesi 8 olan bir değişmeli gruptur.

1. $(1, 0)$ ve $(0, 1)$ üreteçleri için $G$ grubunun Cayley çizgesini çizin.
2. Her elemanın mertebesini bulun. $G$ devirli midir? $G$, $D_4$ ile izomorf müdür?
:::

::: exercise exr:cos-product-formula-s3 {level=2}
1. $S_3$ içinde $H = \langle (1\ 2) \rangle$ ve $K = \langle (1\ 2\ 3) \rangle$ olsun. $|HK|$ değerini çarpım formülüyle bulun, sonra $HK$ kümesini sıralayın.
2. $D_4$ içinde $H = \langle s \rangle$ ve $K = \langle rs \rangle$ olsun. $HK$ ve $KH$ kümelerini sıralayın. Eşit midirler? Herhangi biri alt grup mudur?
:::

::: exercise exr:cos-cosets-d4-right {level=2}
$D_4$ içinde $H = \langle s \rangle = \{e, s\}$ olsun. $sr = r^{-1}s$ eşitliğini kullanarak $Hg$ sağ yan kümelerini sıralayın. Hangi sağ yan kümeler aynı zamanda sol yan kümedir? @fig:cos-cosets-d4 içindeki resimle karşılaştırın.
:::

::: exercise exr:cos-subgroups-s4 {level=2 compute=true}
@alg:cos-all-subgroups algoritmasının paketini, $(1\ 2\ 3\ 4)$ ve $(1\ 2)$ ile üretilen $S_4$ üzerinde kullanın.

1. $S_4$ grubunun kaç alt grubu vardır? Her mertebeden kaç tane vardır?
2. Her mertebenin 24'ü böldüğünü kontrol edin. 24'ün hangi bölenleri bir alt grubun mertebesi olarak ortaya çıkar?
3. Mertebesi 4 olan bir alt grup, $e$ ile iki ayrık transpozisyonun üç çarpımından oluşur. Mertebesi 4 olan alt grupların kaç tanesi devirlidir?
:::

::: exercise exr:cos-finite-order-test {level=3}
$H$, bir $G$ grubunun, çarpma altında kapalı olan boş olmayan bir alt kümesi olsun.

1. $H$ içindeki her elemanın mertebesinin sonlu olduğunu varsayın. $H$ kümesinin alt grup olduğunu gösterin.
2. $\mathbb{Z}$ içinde alt grup olmayan böyle bir $H$ kümesi bulun ve $H$ içindeki hangi elemanın mertebesinin sonsuz olduğunu söyleyin.
:::

::: exercise exr:cos-finitely-many-subgroups {level=3}
Yalnızca sonlu sayıda alt grubu olan bir grubun sonlu olduğunu gösterin. *İpucu.* Önce mertebesi sonsuz olan bir eleman alın. Sonra bütün elemanların mertebesinin sonlu olduğunu varsayın ve $\langle g \rangle$ devirli alt gruplarına bakın.
:::

::: exercise exr:cos-a4-second-proof {level=3}
Bu alıştırma, $A_4$ grubunun mertebesi 6 olan bir alt grubu olmadığının ikinci bir ispatını verir.

1. $A_4$ grubunun 12 elemanının mertebelerini sıralayın. Hiçbir elemanın mertebesinin 6 olmadığını gösterin.
2. $H \le A_4$ alt grubunun mertebesinin 6 olduğunu varsayın. $H \cong S_3$ olduğunu göstermek için @exr:grp-cayley-1854 alıştırmasını kullanın. Böylece $H$ grubunun mertebesi 2 olan üç elemanı vardır.
3. Bu üç elemanın ve $e$ elemanının $H$ içinde mertebesi 4 olan bir alt grup oluşturduğunu gösterin ve bir çelişkiye ulaşın.
:::

::: exercise exr:cos-even-order {level=3}
$G$, mertebesi çift olan sonlu bir grup olsun. $G$ grubunun mertebesi 2 olan bir elemanı olduğunu gösterin. *İpucu.* Her elemanı tersiyle eşleştirin.
:::

::: exercise exr:cos-wilson {level=3}
$p$ bir asal olsun.

1. $U(p)$ içinde kendi tersi olan tek elemanların $1$ ve $p - 1$ olduğunu gösterin. *İpucu.* $x^2 \equiv 1$ ise $p$, $(x - 1)(x + 1)$ çarpımını böler.
2. $U(p)$ içindeki diğer her elemanı tersiyle eşleştirin ve $(p - 1)! \equiv -1 \pmod p$ olduğunu ispatlayın. Bu, Wilson teoremidir.
:::

::: exercise exr:cos-q8-cosets {level=3}
1. $Q_8$ grubunun her $H$ alt grubunun, $Q_8$ içindeki her $g$ için $gH = Hg$ eşitliğini sağladığını gösterin. *İpucu.* @fig:cos-q8-lattice içindeki resmi ve alt grupların indekslerini kullanın.
2. $D_4$ grubunun bu eşitliğin sağlanmadığı bir alt grubu olduğunu gösterin.
:::

::: exercise exr:cos-finite-field-cyclic {level=4 source=dummitfoote2004}
$F$ bir cisim olsun ve $G$, $F^\times$ çarpımsal grubunun mertebesi $n$ olan sonlu bir alt grubu olsun. $G$ grubunun devirli olduğunu gösterin. $F$ üzerinde $d$ dereceli bir polinomun $F$ içinde en çok $d$ kökü olduğu bilgisini kullanabilirsiniz.

1. $d \mid n$ için $\psi(d)$, $G$ içinde mertebesi $d$ olan elemanların sayısı olsun. $\psi(d) > 0$ ise mertebesi $d$ olan bir $g$ alın. Mertebesi $d$ olan her elemanın $x^d - 1$ polinomunun bir kökü olduğunu, dolayısıyla $\langle g \rangle$ içinde yer aldığını gösterin. $\psi(d) \le \varphi(d)$ sonucuna varın.
2. Her $d \mid n$ için $\psi(d) = \varphi(d)$ olduğunu ve özellikle $\psi(n) \geq 1$ olduğunu göstermek için @prop:cos-phi-sum önermesini kullanın.
3. $U(11)$ ve $U(13)$ için birer üreteç bulun.
:::

::: exercise exr:cos-lagrange-original {level=4 source=roth2001}
Lagrange'ın elinde gruplar yoktu. $x_1, \dots, x_n$ gibi $n$ değişkenin bir $f$ fonksiyonunu ve değişkenler permüte edildiğinde elde edilen fonksiyonları inceledi. Sonucuna göre elde edilen farklı fonksiyonların sayısı $n!$ sayısını böler.

1. $f(x_{\sigma(1)}, \dots, x_{\sigma(n)}) = f(x_1, \dots, x_n)$ koşulunu sağlayan $S_n$ içindeki $\sigma$ permütasyonlarının, $S_n$ grubunun bir $H$ alt grubunu oluşturduğunu gösterin.
2. İki permütasyonun, ancak ve ancak $H$ alt grubunun aynı sol yan kümesinde bulunuyorlarsa aynı fonksiyonu verdiğini gösterin. Fonksiyonların sayısının $n!/|H|$ olduğu sonucuna varın.
3. $f = x_1 x_2 + x_3 x_4$ fonksiyonundan elde edilen üç fonksiyonu ve mertebesi 8 olan $H$ alt grubunu bulun.
:::
