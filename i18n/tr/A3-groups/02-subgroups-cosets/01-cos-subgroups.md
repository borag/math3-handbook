---
title: Alt gruplar
source: content/A3-groups/02-subgroups-cosets/01-cos-subgroups.md
source_hash: "238776c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir karenin dört dönmesi $e$, $r$, $r^2$, $r^3$, $D_4$ içinde kendi başına bir grup oluşturur. İki dönmenin çarpımı bir dönmedir, bir dönmenin tersi bir dönmedir ve birim eleman bir dönmedir. Dört yansıma bir grup oluşturmaz: iki yansımanın çarpımı bir dönmedir. @fig:cos-opening içindeki resim, $D_4$ içinde bu biçimde yaşayan bütün grupları çizer. Bu kısım onları tanımlar ve onlar için kısa bir test verir.

## Tanım

::: definition def:cos-subgroup (Alt grup)
Bir $G$ grubunun $H$ alt kümesi; $e$ elemanını, $H$ içindeki herhangi $a$, $b$ elemanlarının $ab$ çarpımını ve $H$ içindeki herhangi $a$ elemanının $a^{-1}$ tersini içeriyorsa, $H$'ye $G$ içinde bir **alt grup** (subgroup) denir. Bunu $H \le G$ diye yazarız.
:::

::: lean def:cos-subgroup
:::

Alt grup, $G$'nin işleminin $H$'ye kısıtlamasıyla elde edilen bir gruptur. Çarpım $H$ içinde kalır, birleşme özelliği $G$'de geçerli olduğu için $H$'de de geçerlidir ve $H$, $G$'nin birim elemanını ve terslerini içerir. Her $G$ grubunun iki alt grubu vardır: $\{e\}$, yani [aşikâr alt grup]{.idx} ve $G$'nin kendisi. $G$'den farklı bir alt gruba [has alt grup]{.idx} denir. $\le$ bağıntısı geçişkendir: $K \le H$ ve $H \le G$ ise $K \le G$ olur.

::: example ex:cos-first-subgroups (Bölüm 1'in gruplarında alt gruplar)
1. Dönmeler $\{e, r, \dots, r^{n-1}\}$, $D_n$'nin mertebesi $n$ olan bir alt grubunu oluşturur. Her $s$ yansıması için $\{e, s\}$ de öyledir, çünkü $s^2 = e$.
2. Her $n$ tam sayısı için $n$'nin katları, $\mathbb{Z}$'nin $n\mathbb{Z} = \{\dots, -2n, -n, 0, n, 2n, \dots\}$ alt grubunu oluşturur. $n$'nin iki katının toplamı $n$'nin bir katıdır, bir katın negatifi de öyledir. Özel olarak $0\mathbb{Z} = \{0\}$ ve $1\mathbb{Z} = \mathbb{Z}$.
3. Determinantı 1 olan matrisler, $\mathrm{GL}_n(F)$'nin $\mathrm{SL}_n(F)$ alt grubunu oluşturur. A1'in çarpım kuralına (@thm:det-product) göre, $\det A = \det B = 1$ olduğunda $\det(AB) = \det A \det B = 1$ ve $\det(A^{-1}) = 1/\det A = 1$ olur.
4. $\mathbb{Z} \le \mathbb{Q} \le \mathbb{R}$ zinciri toplama altında, $\{1, -1\} \le \mathbb{Q}^\times \le \mathbb{R}^\times$ zinciri çarpma altında geçerlidir.
5. $\mathbb{Z}/12$ içinde $\{0, 4, 8\}$ kümesi bir alt gruptur: $4 + 4 = 8$, $4 + 8 = 0$, $8 + 8 = 4$ ve $4$ ile $8$ birbirinin tersidir.
:::

Şimdi alt grup olmayan kümelere bakalım. Tek sayılar $\mathbb{Z}$'nin alt grubu değildir: $1 + 1 = 2$ çifttir ve $0$ yoktur. Doğal sayılar $\{0, 1, 2, \dots\}$ kümesi $0$'ı ve bütün toplamları içerir ama $1$'in negatifi olan $-1$'i içermez. $D_n$'nin yansımalar kümesi birim elemanı içermez. $\{1, -1\}$ kümesi $\mathbb{R}^\times$'nin bir alt grubudur ama toplama altında $\mathbb{R}$'nin alt grubu değildir, çünkü işlemler farklıdır. Bir alt grup her zaman daha büyük grubun işlemini kullanır.

## Alt grup testi

@def:cos-subgroup içindeki üç koşul tek bir koşulda birleşir.

::: proposition prop:cos-subgroup-test (Alt grup testi)
Bir $G$ grubunun bir $H$ alt kümesi, ancak ve ancak $H$ boş değilse ve $H$ içindeki her $a$, $b$ için $ab^{-1} \in H$ ise bir alt gruptur.
:::

::: proof
Bir alt grup $e$'yi içerir, yani boş değildir; $a$ ve $b$ ile birlikte $b^{-1}$'i ve sonra $ab^{-1}$'i de içerir. Tersine, $H$ boş olmasın ve $H$ içindeki her $a$, $b$ için $ab^{-1} \in H$ olsun. $H$ içinden bir $a$ seçin. O zaman $e = aa^{-1} \in H$ olur. $H$ içindeki $b$ için $b^{-1} = eb^{-1} \in H$ olur. $H$ içindeki $a$, $b$ için artık $b^{-1} \in H$ olduğunu biliyoruz, dolayısıyla $ab = a(b^{-1})^{-1} \in H$ olur.
:::

::: lean prop:cos-subgroup-test
:::

$+$ ile yazılan bir grupta test şöyle okunur: $H$ boş değildir ve $H$ içindeki her $a$, $b$ için $a - b \in H$ olur. Bununla $n\mathbb{Z}$'nin alt grup olduğu tek satırda görülür: $na - nb = n(a - b)$.

Sonlu bir küme için tersler kendiliğinden gelir; Bölüm 1'de permütasyonların kapalılığında da böyle olmuştu.

::: proposition prop:cos-finite-subgroup (Sonlu alt grup testi)
Bir grubun boş olmayan sonlu bir $H$ alt kümesi, ancak ve ancak $H$ içindeki her $a$ ve $b$ için $ab \in H$ ise bir alt gruptur.
:::

::: proof
Bir alt grup çarpma altında kapalıdır. Tersine, $H$ sonlu, boş olmayan ve çarpma altında kapalı olsun ve $a \in H$ olsun. $a, a^2, a^3, \dots$ kuvvetlerinin hepsi sonlu olan $H$ içinde yer alır, dolayısıyla bunlardan ikisi eşittir: $i < j$ için $a^i = a^j$. O zaman $a^{j-i} = e$ olur, yani $e \in H$ ve $a$'nın sonlu bir $m$ mertebesi vardır. Tersi $a^{-1} = a^{m-1}$, $m = 1$ iken $e$'dir, $m \ge 2$ iken $a$'nın bir kuvvetidir. Demek ki $a^{-1} \in H$ olur.
:::

::: lean prop:cos-finite-subgroup
:::

Test sonsuz kümeler için işe yaramaz: $\{1, 2, 3, \dots\}$ kümesi toplama altında kapalıdır ama $\mathbb{Z}$'nin alt grubu değildir. @exr:cos-finite-order-test alıştırması tam koşulu bulur.

## Kesişimler

::: proposition prop:cos-intersection (Alt grupların kesişimleri)
Bir $G$ grubunun boş olmayan herhangi bir alt grup ailesinin kesişimi, $G$'nin bir alt grubudur.
:::

::: proof
$H$ kesişim olsun. Ailedeki her alt grup $e$'yi içerir, dolayısıyla $e \in H$ olur. $a$, $b$ elemanları $H$ içindeyse ailedeki her alt grupta yer alırlar ve $ab^{-1}$ de her birinde yer alır. Demek ki $ab^{-1} \in H$ olur ve @prop:cos-subgroup-test gereğince $H$ bir alt gruptur.
:::

::: lean prop:cos-intersection
:::

Örneğin $4\mathbb{Z} \cap 6\mathbb{Z}$, hem 4'e hem 6'ya bölünen tam sayıların kümesidir; $12$ en küçük ortak kat olduğu için bu küme $12\mathbb{Z}$'dir. $D_4$ içinde $\{e, r^2, s, r^2 s\}$ ve $\{e, r^2, rs, r^3 s\}$ alt grupları $\{e, r^2\}$ içinde kesişir. Alt grupların birleşimi nadiren bir alt gruptur: $2\mathbb{Z} \cup 3\mathbb{Z}$ kümesi $2$ ve $3$'ü içerir ama $2 + 3 = 5$'i içermez. @exr:cos-union alıştırması, iki alt grubun birleşiminin yalnızca biri ötekini içerdiğinde bir alt grup olduğunu gösterir.

::: check chk:cos-subgroups
1. $\{e, r^2, s, rs\}$ kümesi $D_4$'ün bir alt grubu mudur?
2. $\{0, 3, 6, 9\}$ kümesi $\mathbb{Z}/12$'nin bir alt grubu mudur? $\{0, 3, 6\}$ kümesi midir?
3. Köşegeninde birler olan üst üçgensel matrislerin kümesi $\mathrm{GL}_2(\mathbb{R})$'nin bir alt grubu mudur?
:::
