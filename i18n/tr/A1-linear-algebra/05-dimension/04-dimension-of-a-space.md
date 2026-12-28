---
title: Boyut
source: content/A1-linear-algebra/05-dimension/04-dimension-of-a-space.md
source_hash: "98d277df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uzayın birçok tabanı vardır. $\mathbb{R}^2$ düzleminin $\mathbf{e}_1, \mathbf{e}_2$ tabanı ve $(1, 2), (3, 4)$ tabanı vardır, bunlardan başka sonsuz sayıda taban daha vardır. Hepsinde iki vektör bulunur. Değişim lemması bunun her sonlu boyutlu uzayda doğru olduğunu gösterir. Bu yüzden bir tabandaki vektörlerin sayısı uzayın bir özelliğidir.

::: theorem thm:dimension-well-defined (Bütün tabanların uzunluğu aynıdır)
$\mathbf{u}_1, \dots, \mathbf{u}_m$ ve $\mathbf{w}_1, \dots, \mathbf{w}_n$, bir $V$ vektör uzayının iki tabanı olsun. O zaman $m = n$ olur.
:::

::: proof
$\mathbf{u}_i$ vektörleri bağımsızdır ve $\mathbf{w}_j$ vektörlerinin germesinde yer alır. Bu germe $V$'dir. Bu yüzden @thm:exchange gereğince $m \le n$ olur. İki tabanın rolleri değiştirilerek yapılan aynı akıl yürütme $n \le m$ verir.
:::

::: lean thm:dimension-well-defined
:::

::: definition def:dimension (Boyut)
Sonlu boyutlu bir $V$ vektör uzayının **boyut**u (dimension), $V$'nin bir tabanındaki vektörlerin sayısıdır. Bunu $\dim V$ ile yazarız.
:::

@thm:basis-exists ile her sonlu boyutlu uzayın bir tabanı vardır. @thm:dimension-well-defined gereğince bütün tabanları aynı sayıyı verir. $\{\mathbf{0}\}$ uzayının tabanı boş listedir, bu yüzden $\dim \{\mathbf{0}\} = 0$ olur.

::: example ex:dimensions (Bilinen uzayların boyutları)
1. Standart tabana göre $\dim \mathbb{R}^n = n$ olur. Her cisim üzerinde $\dim \mathbb{F}^n = n$ olur.
2. $1, x, \dots, x^n$ tabanına göre $\dim \mathcal{P}_n = n + 1$ olur. Sayıma sabit polinom 1 de girer.
3. @ex:bases içindeki $E_{ij}$ tabanına göre $\dim \mathbb{R}^{m \times n} = mn$ olur.
4. $x + y + z = 0$ düzleminin boyutu 2'dir, $\mathbf{0}$'dan geçen her doğrunun boyutu 1'dir.
5. @sec:other-fields kısmındaki Hamming kodu, $\mathbb{F}_2^7$ uzayının 4 boyutlu bir alt uzayıdır. Onun 4 temel çözümü bir tabandır ve bunların $2^4 = 16$ bileşimi 16 kod kelimesidir.
:::

Son örnek, boyutun sonlu bir cisim üzerindeki bir kullanımını gösterir. $\mathbb{F}_2^n$ uzayının $d$ boyutlu bir alt uzayında tam olarak $2^d$ vektör vardır. Çünkü @prop:unique-combination gereğince her vektör, $d$ taban vektörünün her ağırlığı 0 ya da 1 olan tek bir bileşimidir.

## Boyut ve rank

@sec:bases bir matrisin sıfır uzayı ve sütun uzayı için birer taban buldu: temel çözümler ve pivot sütunlar. $r = \operatorname{rank} A$ olmak üzere $n - r$ temel çözüm ve $r$ pivot sütun vardır. Bu yüzden $m \times n$ bir matris için şunlar geçerlidir:
$$ \dim C(A) = \operatorname{rank} A , \qquad \dim N(A) = n - \operatorname{rank} A . $$ {#eq:dim-column-null}
@thm:rank-nullity artık $\dim C(A) + \dim N(A) = n$ biçimini alır. Bu biçim yalnızca $C(A)$ ve $N(A)$ uzaylarını kullanır. Bölüm 2 pivotları saydı ve bu sayı satır işlemlerinin sırasına bağlı olabilirdi. @thm:rref-unique bağlı olmadığını gösterdi. Boyut ikinci bir neden verir, çünkü $\dim C(A)$ yalnızca sütunlara bağlıdır.

## Alt uzaylar

Bir alt uzay, onu içeren uzaydan büyük olamaz. Sıradaki önerme bunu kesin hâle getirir.

::: proposition prop:subspace-dimension (Bir alt uzayın boyutu)
$W$, sonlu boyutlu bir $V$ uzayının alt uzayı olsun. O zaman $W$ sonlu boyutludur ve $\dim W \le \dim V$ olur. $\dim W = \dim V$ ise $W = V$ olur.
:::

::: proof
@sec:bases, $W$'nin sonlu boyutlu olduğunu gösterdi. $W$'nin bir tabanı $V$ içinde bağımsız bir listedir. Bu yüzden @thm:basis-exists gereğince $V$'nin bir tabanına tamamlanır. Böylece $\dim W \le \dim V$ olur. $\dim W = \dim V$ ise tamamlama hiçbir vektör eklemez. Yani $W$'nin tabanı $V$'yi gerer ve $W = V$ olur.
:::

::: lean prop:subspace-dimension
:::

@rem:subspaces-of-r3, $\mathbb{R}^3$'ün o zaman bildiğimiz alt uzaylarını sıraladı: $\{\mathbf{0}\}$, $\mathbf{0}$'dan geçen doğrular ve düzlemler, bir de $\mathbb{R}^3$. Şimdi başka alt uzay olmadığını biliyoruz. $\mathbb{R}^3$'ün bir alt uzayının boyutu 0, 1, 2 ya da 3'tür. Boyutu 1 olan alt uzay, sıfırdan farklı bir vektörün germesidir, yani bir doğrudur. Boyutu 2 olan alt uzay, iki bağımsız vektörün germesidir, yani bir düzlemdir. Boyutu 3 olan alt uzay, @prop:subspace-dimension gereğince $\mathbb{R}^3$'tür. @fig:subspace-lattice dört türün bir zincirini gösteriyor.

::: figure fig:subspace-lattice {fig=a1-subspace-lattice width=0.95}
$\mathbb{R}^3$'ün alt uzaylarından oluşan bir zincir, her boyuttan bir tane. (a) $\{\mathbf{0}\}$ uzayı, boyut 0. (b) Bir doğru, boyut 1. (c) Doğruyu içeren bir düzlem, boyut 2. (d) Bütün uzay, boyut 3. @prop:subspace-dimension ile alt uzayın büyüdüğü her adımda boyut artar.
:::

## Saymak yeter

Boyutu $n$ olarak bilinen bir uzayda, $n$ vektörlük bir listenin taban olması için tabanın iki özelliğinden yalnızca birine ihtiyaç vardır. Böylece işin yarısı kalkar.

::: corollary cor:n-vectors-basis (Tabanı saymakla test etmek)
$\dim V = n$ olsun ve $\mathbf{v}_1, \dots, \mathbf{v}_n$, $V$'nin $n$ vektörü olsun.

1. Bu vektörler doğrusal bağımsızsa $V$'nin bir tabanıdır.
2. Bu vektörler $V$'yi geriyorsa $V$'nin bir tabanıdır.
:::

::: proof
1\. madde için @thm:basis-exists ile listeyi bir tabana tamamlayın. @thm:dimension-well-defined gereğince taban $n$ vektörlüdür, bu yüzden tamamlama hiçbir vektör eklemez ve liste bir tabandır. 2. madde için @thm:basis-exists gereğince liste bir taban içerir. Bu tabanda $n$ vektör vardır, yani taban listenin tamamıdır.
:::

::: lean cor:n-vectors-basis
:::

@thm:exchange ile birlikte bu, $n$ boyutlu bir uzay için üç kural verir. $n$'den fazla vektör bağımlıdır. $n$'den az vektör uzayı germez. Tam olarak $n$ vektör, bağımsızsa ya da geriyorsa bir tabandır. $\mathbb{R}^n$ için üçüncü kural, @thm:invertible-elementary teoreminin bir kısmını yineler: bir kare $A$ matrisinin $n$ sütunu bağımsızsa $A$ tersinirdir ve bu yüzden $A\mathbf{x} = \mathbf{b}$ denkleminin her $\mathbf{b}$ için bir çözümü vardır.

::: example ex:counting (Saymakla tabanlar)
1. $(1, 2, 3)$, $(0, 1, 2)$ ve $(0, 0, 1)$ vektörleri $\mathbb{R}^3$'ün bir tabanıdır. Bunlar bağımsızdır: $a(1, 2, 3) + b(0, 1, 2) + c(0, 0, 1) = \mathbf{0}$ bağımlılığında birinci eleman $a = 0$ verir, sonra ikinci eleman $b = 0$ verir, sonra üçüncü eleman $c = 0$ verir.
2. $1$, $1 + x$ ve $(1 + x)^2$ polinomları $\mathcal{P}_2$'nin bir tabanıdır. Dereceleri 0, 1 ve 2'dir ve en yüksek dereceden aşağı doğru aynı akıl yürütmeyle bağımsızdırlar.
3. $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$ matrisleri, $2 \times 2$ simetrik matrisler uzayını gerer ve bağımsızdırlar. Bu yüzden o uzayın boyutu 3'tür ve herhangi 3 bağımsız simetrik $2 \times 2$ matris onun bir tabanıdır.
:::

Bu kitabın Lean kütüphanesi $\dim V$'yi, Mathlib'in, bir tabanın uzunluğu olan `Module.finrank` tanımı olarak verir. @thm:dimension-well-defined teoremini kendi @thm:exchange teoreminden ispatlar. @prop:subspace-dimension ve @cor:n-vectors-basis sonuçlarını ise Mathlib'in `finrank` hakkındaki olgularından ispatlar.

::: lean def:dimension
:::

::: check chk:dimension
1. $3 \times 3$ üst üçgen matrislerin uzayının boyutu kaçtır?
2. $(1, 1, 0, 0)$, $(0, 1, 1, 0)$ ve $(0, 0, 1, 1)$ vektörleri $\mathbb{R}^4$'ü gerer mi?
3. $\mathcal{P}_3$'ün bir $W$ alt uzayı $1$, $x$, $x^2$ ve $x^3 + x$ polinomlarını içeriyor. $W$ nedir?
:::
