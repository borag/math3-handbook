---
title: "Zariski lemması"
source: content/A7-commutative-algebra/06-nullstellensatz/02-nlst-zariski.md
source_hash: "b3f59e35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:nlst-affine-algebra (Afin cebir)
$k$ bir cisim olsun. $k$ üzerinde bir **afin cebir** (affine algebra), halka olarak $k$ ve sonlu sayıda $a_1, \dots, a_n$ elemanı tarafından üretilen değişmeli bir $k$-cebiri $A$'dır. $A = k[a_1, \dots, a_n]$ yazarız. Afin bölge, tamlık bölgesi olan bir afin cebirdir.
:::

::: lean def:nlst-affine-algebra
:::

Başka bir ad, sonlu üreteçli $k$-cebiridir. $x_i \mapsto a_i$ değerlendirmesi, $k[x_1, \dots, x_n]$'den $A$ üzerine bir homomorfizmadır, dolayısıyla
$$ A \cong k[x_1, \dots, x_n]/I , $$
burada $I$, $f(a_1, \dots, a_n) = 0$ olan $f$ polinomlarının idealidir. Tersine, bu türden her bölüm halkası bir afin cebirdir. Hilbert taban teoremi gereğince afin cebirler Noether halkasıdır (A4, @cor:noeth-polynomials ve @prop:noeth-quotient). $A$ afin cebir ve $f \in A$ ise $A[1/f] = A_f \cong A[x]/(fx - 1)$ yerelleştirmesi de @prop:lclz-away-quotient gereğince afin cebirdir.

::: pitfall
$k$ üzerinde sonlu bir cebir, modül olarak, yani vektör uzayı olarak sonlu üreteçlidir. Bir afin cebir ise halka olarak sonlu üreteçlidir. $k[x]$ halkası afin cebirdir ama sonlu cebir değildir, çünkü $x$'in kuvvetleri doğrusal bağımsızdır.
:::

## Teorem

Cisimler için uyarıdaki iki kavram çakışır. Buna **Zariski lemması** (Zariski's lemma) denir.

::: theorem thm:nlst-zariski (Zariski lemması)
$k$ bir cisim olsun ve $K$, $k$'yi içeren ve $k$ üzerinde afin cebir olan bir cisim olsun. O zaman $K$, $k$'nin sonlu bir genişlemesidir.
:::

::: proof
$K = k[a_1, \dots, a_n]$ olsun. A5, @thm:aclo-degree-invariant gereğince üreteçlerin bazıları $K$'nin $k$ üzerinde bir aşkınlık tabanını oluşturur. Bunları $a_1, \dots, a_r$ olarak numaralayın. $r = 0$ olduğunu gösteririz.

$r \geq 1$ olduğunu varsayalım ve $P = k[a_1, \dots, a_r]$ diyelim. $a_1, \dots, a_r$ cebirsel bağımsız olduğundan bu bir polinom halkasıdır. $a_{r+1}, \dots, a_n$ elemanları $P$'nin kesirler cismi üzerinde cebirseldir. @lem:intx-denominators gereğince bunların her biri için $P$'nin, $a_j$ ile çarpımı $P$ üzerinde tam olan sıfırdan farklı bir elemanı vardır. $f \in P$ bu elemanların çarpımı olsun; $r = n$ iken $f = 1$ alınır. O zaman her $j > r$ için $f a_j$, $P$ üzerinde tamdır, dolayısıyla $a_j = (f a_j)/f$, $P[1/f]$ halkası üzerinde tamdır. @prop:intx-tower önermesinin 3. maddesi gereğince $K$, $P[1/f]$ üzerinde tamdır. $K$ bir cisim olduğundan $P[1/f]$ de @prop:intx-field gereğince bir cisimdir.

Şimdi $g = 1 + a_1 f \in P$ elemanına bakın. $a_1$'e göre derecesi pozitiftir, dolayısıyla $g \neq 0$'dır ve $g$, $P$'nin tersinir bir elemanı değildir. $P[1/f]$ cisminde $g$'nin, $h \in P$ olmak üzere bir $h/f^N$ tersi vardır, dolayısıyla $f^N = gh$ olur. Öte yandan $P$ içinde şu geçerlidir:
$$ 1 = (g - a_1 f)^N \in (g) + (f^N) = (g) $$
Demek ki $g$, $P$'nin tersinir bir elemanıdır; bu bir çelişkidir.

O hâlde $r = 0$'dır ve her $a_i$, $k$ üzerinde cebirseldir. Bir cisim üzerinde cebirsel olmak tam olmak demektir. Demek ki @prop:intx-tower önermesinin 2. maddesi gereğince $K = k[a_1, \dots, a_n]$, $k$ üzerinde sonlu bir cebirdir.
:::

::: lean thm:nlst-zariski
:::

İspat tek bir olguya dayanır. $P$ polinom halkası, bir $f$ elemanı tersinir yapıldığında cisim olmaz, çünkü $1 + a_1 f$ tersinir değildir ve $f$ ile ortak çarpanı yoktur. @exr:nlst-zariski ikinci bir ispat verir.

Demek ki $k$'nin genişleme cisimleri arasında afin cebirler tam olarak sonlu genişlemelerdir. Örneğin $k(x)$, cisim olarak bir elemanla üretilse de $k$-cebiri olarak sonlu üreteçli değildir.

## Kalan sınıfı cisimleri

$\mathfrak{m}$, bir $A$ halkasının bir maksimal ideali olsun. Onun kalan sınıfı cismi $A/\mathfrak{m}$'dir.

::: proposition prop:nlst-residue-fields (Afin cebirlerin maksimal idealleri)
$B$, bir $k$ cismi üzerinde bir afin cebir olsun.

1. $B$'nin her $\mathfrak{n}$ maksimal ideali için $B/\mathfrak{n}$ kalan sınıfı cismi, $k$'nin sonlu bir genişlemesidir. $k$ cebirsel kapalı ise $k \to B/\mathfrak{n}$ dönüşümü bir izomorfizmadır.
2. $\varphi : A \to B$, $k$-cebirlerinin bir homomorfizması olsun. $\mathfrak{n}$, $B$'nin bir maksimal ideali ise $\varphi^{-1}(\mathfrak{n})$, $A$'nın bir maksimal idealidir.
:::

::: proof
1. $B/\mathfrak{n}$ cismi, $k$ üzerinde $B$'nin üreteçlerinin görüntüleri tarafından üretilir. Demek ki @thm:nlst-zariski gereğince $k$'nin sonlu bir genişlemesidir. A5, @thm:aclo-closed-equiv gereğince cebirsel kapalı bir cismin kendisinden başka sonlu genişlemesi yoktur.
2. $\mathfrak{p} = \varphi^{-1}(\mathfrak{n})$ diyelim. $\varphi$ dönüşümü, birebir $k \to A/\mathfrak{p} \to B/\mathfrak{n}$ dönüşümlerini indükler. 1. madde gereğince $A/\mathfrak{p}$ tamlık bölgesi, $k$'nin sonlu bir genişlemesinin içindedir, dolayısıyla $k$ üzerinde tamdır. @prop:intx-field gereğince bir cisimdir.
:::

::: lean prop:nlst-residue-fields
:::

2\. madde genel halkalar için geçerli değildir. $\mathbb{Z} \to \mathbb{Q}$ içerme dönüşümü, $(0)$ maksimal idealini $(0)$'a geri çeker ve bu ideal maksimal değildir. Bölüm 1'in bütün asallarla çalışmasının nedeni budur.

::: example ex:nlst-residue
$\mathbb{Q}[x, y]$ içinde $\mathfrak{m} = (x^2 - 2, y^2 - 3)$ olsun. $1, x, y, xy$ tek terimlileri bölüm halkasını $\mathbb{Q}$ üzerinde gerer. Bölüm halkası, $\mathbb{Q}$ üzerindeki derecesi $4$ olan $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismi üzerine gönderilir. Demek ki bu dönüşüm bir izomorfizmadır ve $\mathfrak{m}$, kalan sınıfı cisminin derecesi $4$ olan bir maksimal idealdir. $(x^2 - 2, y^2 - 2)$ ideali maksimal değildir. $(x - y)(x + y)$'yi içerir. Ne $(\sqrt 2, -\sqrt 2)$ ortak sıfırında sıfır olmayan $x - y$'yi, ne de $(\sqrt 2, \sqrt 2)$'de sıfır olmayan $x + y$'yi içerir.
:::

::: check chk:nlst-zariski
1. $\mathbb{Q}[x, y]$'nin $(x^2 + 1, y - x)$'teki kalan sınıfı cismini ve $\mathbb{Q}$ üzerindeki derecesini bulun.
2. $k[x]_{(x)}$ yerel halkasının $k$ üzerinde bir afin cebir olmadığını gösterin. $x$ tersinir yapıldığında ne olur?
3. @thm:nlst-zariski ispatı, $K$'nin bir cisim olduğunu nerede kullanır?
:::
