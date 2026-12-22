---
title: Kuvvetler ve kökler
source: content/N5-complex-analysis/02-complex-power-series/07-cps-powers.md
source_hash: "a274cef3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x > 0$ ve gerçek $a$ için N1, [[real-power]] kavramını $x^a = e^{a \ln x}$ olarak tanımlamıştı (@def:real-power). Logaritmanın bir dalıyla aynı formül karmaşık sayılar için de işler ve dalın seçimi kuvvetin seçimi olur.

::: definition def:cps-power (Karmaşık kuvvetler)
$L$, $U$ açık kümesi üzerinde logaritmanın bir dalı olsun ve $a \in \mathbb{C}$ olsun. $U$ üzerinde $z \mapsto e^{a L(z)}$ fonksiyonu, $z^a$ **karmaşık kuvvet** (complex power) ifadesinin bir dalıdır. $z \ne 0$ için **esas kuvvet** (principal power) şudur:
$$ z^a = e^{a \operatorname{Log} z} . $$ {#eq:cps-principal-power}
$\sqrt{0} = 0$ olmak üzere $\sqrt{z} = z^{1/2} = e^{\frac12 \operatorname{Log} z} = \sqrt{|z|} \, e^{i \operatorname{Arg}(z)/2}$ fonksiyonuna **esas karekök** (principal square root) denir.
:::

::: lean def:cps-power
:::

Kuvvetin $e^{aL(z)}$ dalı, holomorf fonksiyonların bileşkesi olarak $U$ üzerinde holomorftur ve zincir kuralı şunu verir:
$$ \frac{d}{dz} e^{a L(z)} = \frac{a}{z} \, e^{a L(z)} = a \, e^{(a - 1) L(z)} . $$
Yani $z^a$ fonksiyonunun türevi $a z^{a-1}$ olur; burada iki kuvvet de aynı dalı kullanır. Esas kuvvet, yarıklı $\mathbb{C}^-$ düzleminde holomorftur.

## Bütün değerler

@eq:cps-all-logs gereğince $z \ne 0$ için logaritmalar $\operatorname{Log} z + 2\pi i k$ olur. Bu yüzden $z^a$ dallarının $z$ noktasında alabileceği değerler şunlardır:
$$ e^{a(\operatorname{Log} z + 2\pi i k)} = z^a \, e^{2\pi i k a} , \qquad k \in \mathbb{Z} , $$ {#eq:cps-all-powers}
Burada $z^a$ esas kuvvettir. Bunlardan ikisi, $(k - k') a$ bir tam sayı olduğunda eşittir (@thm:cps-exp-periodic). $a$ bir tam sayı ise bütün değerler alışılmış $z^a$ kuvvetiyle aynıdır. $a = p/q$ en sade biçimdeyse tam $q$ değer vardır: esas değerin $q$. dereceden birim köklerle çarpımları. Aksi durumda sonsuz sayıda değer vardır.

::: example ex:cps-i-to-i ($i^i$ sayısı)
$i$ sayısının esas logaritması $i\pi/2$'dir, bu yüzden esas değer $i^i = e^{i \cdot i\pi/2} = e^{-\pi/2} = 0.2079$ olur ve bu bir gerçek sayıdır. @eq:cps-all-powers gereğince bütün değerler, $k$ tam sayıları için $e^{-\pi/2 - 2\pi k}$ biçimindedir ve hepsi gerçektir. $k = -1$ için değer $e^{3\pi/2} = 111.3$ olur.
:::

## Esas karekök

Esas karekök, esas argümanı yarıya böler. Yarıklı düzlemde $\operatorname{Arg} z \in (-\pi, \pi)$ olduğundan $\sqrt{z}$ kökünün $(-\pi/2, \pi/2)$ aralığında bir argümanı vardır. Yani kök, sağ yarı düzlemde, $\operatorname{Re} w > 0$ bölgesinde yer alır.

::: proposition prop:cps-sqrt (Karekök, yarıklı düzlemi bir yarı düzleme dönüştürür)
Esas karekök, $\mathbb{C}^-$ yarıklı düzlemini $H = \{ w : \operatorname{Re} w > 0 \}$ yarı düzlemi üzerine birebir olarak dönüştürür ve tersi $w \mapsto w^2$ dönüşümüdür. Türevi $1/(2\sqrt{z})$ olur.
:::

::: proof
$\sqrt{z} \in H$ olduğunu ve $(\sqrt z)^2 = z$ eşitliğini gördük. $w \in H$ olsun ve $w = |w| e^{i\varphi}$ yazalım, burada $\varphi \in (-\pi/2, \pi/2)$. O zaman $w^2 = |w|^2 e^{2i\varphi}$ ve $2\varphi \in (-\pi, \pi)$ olur. Böylece $w^2 \in \mathbb{C}^-$, $\operatorname{Arg}(w^2) = 2\varphi$ ve $\sqrt{w^2} = |w| e^{i\varphi} = w$ elde edilir. Yani iki dönüşüm birbirinin tersidir. Türev, yukarıdaki kurala göre $\frac12 z^{-1/2} = 1/(2\sqrt z)$ olur.
:::

::: lean prop:cps-sqrt
:::

@fig:cps-sqrt, yarıklı düzlemin kutupsal ızgarasını ve görüntüsünü gösteriyor.

::: figure fig:cps-sqrt {fig=n5-cps-sqrt width=0.75}
(a) $\mathbb{C} \setminus (-\infty, 0]$ yarıklı düzlemi, $|z| = 1, 2, 3, 4$ çemberleri ve $k = -3, \dots, 3$ için $k\pi/4$ açılarındaki ışınlarla. (b) Bunların $\sqrt{z}$ altındaki görüntüleri: yarıçapları $1$, $1.414$, $1.732$ ve $2$ olan yarım çemberler ve sağ yarı düzlemde $k\pi/8$ açılarındaki ışınlar. Kesimin iki yanı, sanal eksenin iki yarısına gider.
:::

Esas karekök negatif eksen üzerinde sürekli değildir ve @exr:cps-no-sqrt, hiçbir karekökün $0$ merkezli bütün bir çember üzerinde sürekli olmadığını gösterir.

::: pitfall pit:cps-power-rules
$(zw)^a = z^a w^a$ ve $(z^a)^b = z^{ab}$ kuralları esas kuvvetler için geçerli değildir: $\sqrt{-1} \cdot \sqrt{-1} = -1$ iken $\sqrt{(-1)(-1)} = 1$ olur. $z^a z^b = z^{a+b}$ kuralı ise aynı dal kullanıldığında geçerlidir, çünkü $e^{aL} e^{bL} = e^{(a+b)L}$ olur.
:::

## Binom serisi

N1, gerçek $a$ ve $|x| < 1$ için Newton'un $(1 + x)^a = \sum_n \binom{a}{n} x^n$ binom serisini ispatlamıştı (@thm:binomial-series). Şu binom katsayısı
$$ \binom{a}{n} = \frac{a(a - 1) \cdots (a - n + 1)}{n!} $$
karmaşık bir $a$ için de anlamlıdır, [[binomial-series|binom serisi]] de öyle.

::: proposition prop:cps-binomial (Binom serisi)
$a \in \mathbb{C}$ ve $|z| < 1$ için, esas kuvvetle,
$$ (1 + z)^a = \sum_{n=0}^{\infty} \binom{a}{n} z^n . $$ {#eq:cps-binomial}
:::

::: proof
$a$ negatif olmayan bir tam sayı ise toplam sonludur ve @eq:cps-binomial binom formülüdür. Aksi durumda her $n$ için $\binom{a}{n} \ne 0$ olur ve
$$ \left| \binom{a}{n} \Big/ \binom{a}{n+1} \right| = \frac{n + 1}{|a - n|} \to 1 , $$
olduğundan serinin yarıçapı $1$'dir. Toplamına $B(z)$ diyelim. $(n + 1) \binom{a}{n+1} = (a - n) \binom{a}{n}$ olduğu için $(1 + z) B'(z)$ ifadesinde $z^n$ katsayısı
$$ (n + 1) \binom{a}{n+1} + n \binom{a}{n} = a \binom{a}{n} , $$
olur ve disk üzerinde $(1 + z) B' = a B$ elde edilir. $P(z) = (1 + z)^a$ esas kuvveti disk üzerinde holomorftur ve sıfırdan farklıdır, ayrıca $(1 + z) P' = a P$ sağlar. O zaman
$$ \left( \frac{B}{P} \right)' = \frac{B' P - B P'}{P^2} = \frac{1}{P} \left( B' - \frac{a B}{1 + z} \right) = 0 , $$
olur, yani $B/P$ disk üzerinde sabittir (@thm:hol-zero-derivative). $z = 0$ noktasında $B$ ve $P$ ikisi de $1$'dir, dolayısıyla $B = P$ olur.
:::

::: lean prop:cps-binomial
:::

$a = 1/2$ için önerme, esas karekökün serisini verir:
$$ \sqrt{1 + z} = 1 + \frac{z}{2} - \frac{z^2}{8} + \frac{z^3}{16} - \frac{5 z^4}{128} + \cdots , \qquad |z| < 1 . $$

::: check chk:cps-powers
1. $2^i$ sayısının esas değerini ve $1^{1/4}$ ifadesinin bütün değerlerini hesaplayın.
2. Esas kuvvet için $|z^a| = |z|^{\operatorname{Re} a} e^{-\operatorname{Im} a \operatorname{Arg} z}$ olduğunu gösterin.
3. $(1 + z)^i$ serisinin ilk üç terimini bulun.
:::
