---
title: Lagrange teoremi
source: content/A3-groups/02-subgroups-cosets/05-cos-lagrange.md
source_hash: "c4d6dedc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $H$ alt grubunun yan kümeleri, sonlu bir grubu $|H|$ büyüklüğünde eşit parçalara böler. Bu, eşit tuğlalardan örülmüş bir duvara benzer (@fig:cos-lagrange-bricks). Tuğlaları saymak, grup teorisinin gerçekten güçlü ilk teoremini verir. Teorem, bir alt grubun hangi mertebelere sahip olabileceğini söyler ve F1'deki Fermat ve Euler teoremlerini birkaç satırda ispatlar.

::: figure fig:cos-lagrange-bricks {fig=a3-cos-lagrange-bricks width=0.9}
$\mathbb{Z}/12$ grubu, yan kümelerden bir duvar olarak. $H = \langle 4 \rangle$ için üçer elemanlı dört sıra, $H = \langle 3 \rangle$ için dörder elemanlı üç sıra vardır. İki durumda da $12 = [G : H] \cdot |H|$ olur.
:::

::: theorem thm:cos-lagrange (Lagrange teoremi)
$G$ sonlu bir grup ve $H$, $G$'nin bir alt grubu olsun. O zaman
$$ |G| = [G : H] \cdot |H| . $$ {#eq:cos-lagrange}
Özellikle $H$'nin mertebesi ve $H$'nin indeksi, $G$'nin mertebesini böler.
:::

::: proof
@prop:cos-cosets-partition gereğince $H$'nin sol yan kümeleri $G$'yi bölüntüler ve bunlardan $[G : H]$ tane vardır. @prop:cos-coset-size gereğince her birinin $|H|$ elemanı vardır. Parçaların büyüklüklerini toplamak $|G| = [G : H] \cdot |H|$ verir.
:::

::: lean thm:cos-lagrange
:::

Demek ki mertebesi 12 olan bir grubun mertebesi 5, 7, 8, 9, 10 ya da 11 olan bir alt grubu yoktur. $D_4$ grubunda @fig:cos-opening içindeki alt grupların mertebeleri 1, 2, 4 ve 8'dir ve hepsi 8'in bölenidir. Teorem, her bölen için bir alt grubun var olduğunu söylemez. @sec:cos-converse kısmı böyle bir alt grubun olmayabileceğini gösterir.

## Elemanların mertebeleri

::: corollary cor:cos-order-divides (Bir elemanın mertebesi grubun mertebesini böler)
$G$ sonlu bir grup ve $g \in G$ olsun. O zaman $\operatorname{ord}(g)$, $|G|$'yi böler ve $g^{|G|} = e$ olur.
:::

::: proof
@prop:cos-cyclic-order gereğince $\langle g \rangle$ alt grubunun $\operatorname{ord}(g)$ elemanı vardır ve @thm:cos-lagrange gereğince bu sayı $|G|$'yi böler. $|G| = m \operatorname{ord}(g)$ yazın. O zaman $g^{|G|} = (g^{\operatorname{ord}(g)})^m = e$ olur.
:::

::: lean cor:cos-order-divides
:::

::: example ex:cos-orders-s4 ($S_4$ grubunda mertebeler)
$S_4$ grubunun 24 elemanının mertebeleri 1 (bir eleman), 2 (dokuz), 3 (sekiz) ve 4 (altı) şeklindedir; @exr:grp-closure-compute alıştırması bunu bulur. Hepsi 24'ü böler. Hiçbir elemanın mertebesi 6, 8, 12 ya da 24 değildir, oysa bu sayılar da 24'ü böler. Yani $S_4$ devirli değildir ve sonuç, gerekli olan ama yeterli olmayan bir koşul verir.
:::

::: corollary cor:cos-prime-order (Asal mertebeli gruplar)
Mertebesi $p$ asal sayısı olan bir $G$ grubu devirlidir ve $e$ dışındaki her eleman onu üretir. Yani $G \cong \mathbb{Z}/p$ olur.
:::

::: proof
$g \neq e$ olsun. $\langle g \rangle$ alt grubunun mertebesi $p$'yi böler ve 1 değildir, yani $p$'dir ve $\langle g \rangle = G$ olur. Mertebesi $p$ olan bir devirli grup, @sec:cos-cyclic kısmına göre $\mathbb{Z}/p$ ile izomorftur.
:::

::: lean cor:cos-prime-order
:::

Demek ki izomorfizma farkıyla mertebesi 2, 3, 5 ve 7 olan birer grup vardır. Cayley'nin bulduğu mertebesi 4 olan iki grup ve mertebesi 6 olan iki grupla birlikte (@exr:grp-cayley-1854) bu, mertebesi 8'den küçük bütün grupları sıralar. Bölüm 12, mertebe 15'e kadar devam eder.

## Fermat ve Euler

$n$ modülündeki tersinir elemanlar, mertebesi $\varphi(n)$ olan $U(n)$ grubunu oluşturur. Bu grupta Lagrange teoremi, F1'deki Euler teoremidir (@prop:euler-theorem).

::: corollary cor:cos-euler (Euler teoremi)
$\gcd(a, n) = 1$ ise $a^{\varphi(n)} \equiv 1 \pmod{n}$ olur. Özellikle $p$, $a$'yı bölmeyen bir asal sayı ise $a^{p-1} \equiv 1 \pmod{p}$ olur.
:::

::: proof
$a$'nın sınıfı, mertebesi $\varphi(n)$ olan $U(n)$ grubundadır. @cor:cos-order-divides gereğince bu sınıfın $\varphi(n)$. kuvveti birim sınıf olan $1$'dir. Bir $p$ asalı için $\varphi(p) = p - 1$ olur ve bu, Fermat'nın küçük teoremini verir (@thm:fermat-little).
:::

::: lean cor:cos-euler
:::

F1 bu teoremleri, bütün tersinir elemanların çarpımını iki yoldan açarak ispatlamıştı. Grup ispatı bu hesabı yan kümelere bölüntünün içinde gizler. $a$'nın $n$ modülündeki mertebesi, yani $a^k \equiv 1$ olan en küçük $k \ge 1$, $\varphi(n)$'yi böler. Örneğin $2$'nin 11 modülündeki mertebesi $10$'dur ve bu, $\varphi(11) = 10$'un bir bölenidir. $3$'ün mertebesi $5$'tir, çünkü $3^5 = 243 = 22 \cdot 11 + 1$.

::: check chk:cos-lagrange
1. Mertebesi 20 olan bir grubun mertebesi 8 olan bir elemanı olabilir mi? Mertebesi 10 olan bir alt grubu olabilir mi?
2. @cor:cos-euler sonucunu kullanarak $7^{100}$ sayısının 15 modülündeki değerini bulun.
3. Bir grubun mertebesi 35'tir ve $g^5 \neq e$, $g^7 \neq e$ olur. $g$'nin mertebesi kaçtır?
:::
