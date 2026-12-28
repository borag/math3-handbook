---
title: Cauchy teoremi
source: content/A3-groups/04-group-actions/07-act-cauchy.md
source_hash: "a0d50252"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lagrange teoremi, bir elemanın mertebesinin $|G|$'yi böldüğünü söyler. Bunun karşıtı doğru değildir: $A_4$'ün mertebesi 12'dir ve elemanlarının mertebeleri 1, 2 ve 3 olduğu için mertebesi 6 olan bir elemanı yoktur. Ama asal sayılar için karşıt doğrudur. $p$ asalı $|G|$'yi bölüyorsa, $G$'nin mertebesi $p$ olan bir elemanı vardır. Aşağıdaki ispat, $\mathbb{Z}/p$'yi $G$'den kurulan bir küme üzerinde etki ettirir ve sabit noktaları $p$ modülünde sayar.

## Demetleri döndürerek ispat

$X$, $a_1 a_2 \cdots a_p = e$ olan, $G$'nin elemanlarından oluşan $(a_1, \dots, a_p)$ $p$-demetlerinin kümesi olsun. $a_1, \dots, a_{p-1}$ elemanlarını serbestçe seçebilirsiniz. O zaman $a_p = (a_1 \cdots a_{p-1})^{-1}$ zorunlu olur, dolayısıyla $|X| = |G|^{p - 1}$ olur.

Bir demeti döndürmek onu $X$'in içinde tutar. $a_1 a_2 \cdots a_p = e$ ise
$$ a_2 \cdots a_p a_1 = a_1^{-1} (a_1 a_2 \cdots a_p) a_1 = a_1^{-1} e a_1 = e . $$
Böylece $\mathbb{Z}/p$, $X$ üzerinde etki eder: $1$, $(a_1, a_2, \dots, a_p)$ demetini $(a_2, \dots, a_p, a_1)$ demetine döndürür (@fig:act-cauchy-tuples).

::: figure fig:act-cauchy-tuples {fig=a3-act-cauchy-tuples width=0.85}
Çarpımı $e$ olan bir demet, bir beşgenin yuvalarında ve onun döndürülmüşü; döndürülmüşün çarpımı da $e$'dir. $\mathbb{Z}/5$ grubu bu tür demetler üzerinde etki eder. Bir demet, döndürmeyle ancak ve ancak bütün bileşenleri eşitse sabit kalır.
:::

::: theorem thm:act-cauchy (Cauchy teoremi)
$G$ sonlu bir grup ve $p$, $|G|$'yi bölen bir asal olsun. O zaman $G$'nin mertebesi $p$ olan bir elemanı vardır.
:::

::: proof
$\mathbb{Z}/p$, yukarıdaki gibi döndürerek $X$ üzerinde etki etsin. Bu bir $p$-grubudur, dolayısıyla @prop:act-fixed-points-mod-p gereğince
$$ |X^{\mathbb{Z}/p}| \equiv |X| = |G|^{p - 1} \equiv 0 \pmod p , $$
çünkü $p$, $|G|$'yi böler ve $p - 1 \geq 1$'dir. Bir demet, döndürmeyle ancak ve ancak $a_1 = a_2 = \dots = a_p$ ise sabit kalır. Yani sabit noktalar, $a^p = e$ olan $(a, \dots, a)$ demetleridir. $(e, \dots, e)$ demeti bunlardan biridir. Sayıları $p$'nin katı olduğu için en az $p - 1 \geq 1$ tane daha vardır ve her biri, $a^p = e$ olan bir $a \neq e$ elemanı verir. Bu elemanın mertebesi $p$'yi böler ve 1 değildir, yani $p$'dir.
:::

::: lean thm:act-cauchy
:::

::: example ex:act-cauchy-s3 (S3'te sayım)
$G = S_3$ olsun; mertebesi 6'dır.

1. $p = 3$ için: $|X| = 6^2 = 36$. Sabit demetler, $a^3 = e$ olan $(a, a, a)$ demetleridir: birim eleman ve iki 3-devir, yani 3 tanedir. Ve $36 \equiv 3 \equiv 0 \pmod 3$. Geriye kalan 33 demet, boyutu 3 olan 11 yörüngeye ayrılır.
2. $p = 2$ için: $|X| = 6$; bunlar $(a, a^{-1})$ ikilileridir. Sabit ikililer, $a^2 = e$ olan $(a, a)$ ikilileridir: birim eleman ve üç transpozisyon, yani 4 tanedir. Geriye kalan 2 ikili, $(r, r^2)$ ve $(r^2, r)$, tek bir yörünge oluşturur.
3. 6'yı bölmeyen $p = 5$ için: $|X| = 6^4 = 1296 \equiv 1 \pmod 5$ ve tek sabit demet $(e, \dots, e)$'dir; @fig:act-cauchy-tuples için yazılan program bunu kontrol eder.
:::

Sayım daha fazlasını gösterir. Mertebesi $p$ olan elemanların sayısı, sabit demetlerin sayısından 1 eksiktir, dolayısıyla $p$ modülünde $-1$'e denktir. $S_3$'te mertebesi 3 olan $2 \equiv -1 \pmod 3$ eleman ve mertebesi 2 olan $3 \equiv -1 \pmod 2$ eleman vardır. Bunun ispatı @exr:act-cauchy-count alıştırmasındadır.

## Sonuçlar

::: corollary cor:act-p-group-orders (Eleman mertebeleriyle p-grupları)
Sonlu bir $G$ grubu, ancak ve ancak her elemanının mertebesi $p$'nin bir kuvveti ise bir $p$-grubudur.
:::

::: proof
$|G| = p^k$ ise @cor:cos-order-divides gereğince her elemanın mertebesi $p^k$'yı böler, dolayısıyla $p$'nin bir kuvvetidir. Tersine, $p$'den farklı bir $q$ asalı $|G|$'yi bölseydi, @thm:act-cauchy gereğince mertebesi $q$ olan bir eleman olurdu ve bu mertebe $p$'nin bir kuvveti değildir.
:::

::: lean cor:act-p-group-orders
:::

Cauchy teoremi, mertebesi $p$ olan devirli alt gruplar verir. Bölüm 5 çok daha ileri gider. $p^k$, $p$'nin $|G|$'yi bölen en büyük kuvveti olduğunda, Sylow teoremleri mertebesi $p^k$ olan alt gruplar verir. Bu alt grupları aynı araçla sayarlar: bir $p$-grubunun $p$ modülünde sabit noktaları.

[Augustin-Louis Cauchy]{.idx} teoremi 1845'te ispatladı. Buradaki demetli ve döndürmeli ispat [James McKay]{.idx} tarafından bulundu [@mckay1959].

::: check chk:act-cauchy
1. Mertebesi 35 olan bir grubun mertebesi 7 olan bir elemanı var mıdır? Mertebesi 35 olan bir elemanı var mıdır?
2. $p = 2$ için ispatta boyutu 2 olan yörüngeler sözcüklerle nelerdir?
3. 2 modülünde yapılan sayıma göre, mertebesi 10 olan bir grubun mertebesi 2 olan kaç elemanı olabilir?
:::
