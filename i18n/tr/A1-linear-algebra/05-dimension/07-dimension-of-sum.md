---
title: Bir toplamın boyutu
source: content/A1-linear-algebra/05-dimension/07-dimension-of-sum.md
source_hash: "708c36ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:subspace-sums kısmında iki alt uzayın $U + W$ toplamını ve $U \cap W$ kesişimini kurduk. $\mathbb{R}^3$ içinde $\mathbf{0}$ noktasından geçen iki farklı düzlem, @fig:intersection-planes içindeki gibi her zaman bir doğruda kesişir ve toplamları $\mathbb{R}^3$'ün tamamıdır. $\mathbf{0}$ noktasından geçen iki doğru ise $\mathbf{0}$ dışında kesişmek zorunda değildir. Farkı boyut açıklar: boyutların sayımı düzlemleri kesişmeye zorlar.

::: theorem thm:dimension-of-sum (Bir toplamın boyutu)
$U$ ve $W$, sonlu boyutlu bir $V$ vektör uzayının alt uzayları olsun. O zaman
$$ \dim (U + W) + \dim (U \cap W) = \dim U + \dim W . $$
:::

::: proof
@prop:subspace-dimension ve @thm:basis-exists gereğince $U \cap W$ alt uzayının bir $\mathbf{z}_1, \dots, \mathbf{z}_k$ tabanı vardır. Bu liste $U$ içinde bağımsızdır, bu yüzden $U$'nun bir $\mathbf{z}_1, \dots, \mathbf{z}_k, \mathbf{u}_1, \dots, \mathbf{u}_p$ tabanına tamamlanır. Aynı biçimde $W$'nin bir $\mathbf{z}_1, \dots, \mathbf{z}_k, \mathbf{w}_1, \dots, \mathbf{w}_q$ tabanına tamamlanır. Demek ki $\dim (U \cap W) = k$, $\dim U = k + p$ ve $\dim W = k + q$. Şu listenin
$$ \mathbf{z}_1, \dots, \mathbf{z}_k, \ \mathbf{u}_1, \dots, \mathbf{u}_p, \ \mathbf{w}_1, \dots, \mathbf{w}_q $$
$U + W$ için bir taban olduğunu gösteririz. O zaman $\dim (U + W) = k + p + q$ olur ve formül çıkar: $(k + p + q) + k = (k + p) + (k + q)$.

Liste $U + W$'yi gerer. $U + W$'nin her vektörü $\mathbf{u} + \mathbf{w}$ biçimindedir. Burada $\mathbf{u}$, $\mathbf{z}_i$ ve $\mathbf{u}_i$ vektörlerinin bir doğrusal bileşimidir, $\mathbf{w}$ ise $\mathbf{z}_i$ ve $\mathbf{w}_i$ vektörlerinin bir doğrusal bileşimidir.

Liste bağımsızdır. Şu denklem verilsin:
$$ a_1\mathbf{z}_1 + \dots + a_k\mathbf{z}_k + b_1\mathbf{u}_1 + \dots + b_p\mathbf{u}_p + c_1\mathbf{w}_1 + \dots + c_q\mathbf{w}_q = \mathbf{0} . $$
$\mathbf{y} = c_1\mathbf{w}_1 + \dots + c_q\mathbf{w}_q$ vektörü $W$ içindedir. Denkleme göre aynı vektör $-\sum a_i\mathbf{z}_i - \sum b_i\mathbf{u}_i$ olur ve bu da $U$ içindedir. Yani $\mathbf{y}$, $U \cap W$ içindedir ve bazı $d_i$ ağırlıkları için $\mathbf{y} = d_1\mathbf{z}_1 + \dots + d_k\mathbf{z}_k$ olur. O zaman $\sum c_i\mathbf{w}_i - \sum d_i\mathbf{z}_i = \mathbf{0}$ ifadesi $W$'nin tabanının bir doğrusal bileşimidir, dolayısıyla bütün $c_i$ ve $d_i$ sıfırdır. Şimdi denklem $\sum a_i\mathbf{z}_i + \sum b_i\mathbf{u}_i = \mathbf{0}$ olur. Bu, $U$'nun tabanının bir doğrusal bileşimidir, dolayısıyla bütün $a_i$ ve $b_i$ sıfırdır.
:::

Formül, iki sonlu kümenin birleşimindeki elemanların sayımına benzer: $|S \cup T| + |S \cap T| = |S| + |T|$. İspat, tabanlar üzerinde yapılan aynı sayımdır. Benzerlik üç alt uzayda sona erer: üç sonlu küme için olan formülün boyutlar için bir karşılığı yoktur (@exr:three-lines).

Teorem, @thm:direct-sum-criterion ile birlikte direkt toplam için sayıma dayanan bir test verir: $U + W$ toplamı, ancak ve ancak $\dim (U + W) = \dim U + \dim W$ ise direkttir. Teorem ayrıca kesişim için bir alt sınır verir. $U + W$, $V$ içinde bulunduğundan @prop:subspace-dimension gereğince $\dim (U + W) \le \dim V$ olur ve böylece
$$ \dim (U \cap W) \ge \dim U + \dim W - \dim V . $$ {#eq:intersection-bound}
$\mathbb{R}^3$ içindeki iki düzlem için sınır $2 + 2 - 3 = 1$'dir, yani en azından bir doğruda kesişirler. $\mathbb{R}^3$ içindeki iki doğru için sınır $1 + 1 - 3 < 0$ olur ve hiçbir şey söylemez.

## Dört boyutta örnekler

$\mathbb{R}^4$ içinde cevapları gözle kontrol edemeyiz, işi formül yapar.

::: example ex:sum-r4 ($\mathbb{R}^4$ içinde alt uzaylar)
1. $\mathbb{R}^4$ içindeki iki düzlem yalnızca $\mathbf{0}$ noktasında kesişebilir. $U = \operatorname{span}(\mathbf{e}_1, \mathbf{e}_2)$ ve $W = \operatorname{span}(\mathbf{e}_3, \mathbf{e}_4)$ düzlemlerinde $U \cap W = \{\mathbf{0}\}$ olur, dolayısıyla $\dim (U + W) = 4$ ve $\mathbb{R}^4 = U \oplus W$ elde edilir.
2. $\mathbb{R}^4$ içinde boyutu 3 olan iki alt uzay, @eq:intersection-bound gereğince en azından bir düzlemde kesişir: $3 + 3 - 4 = 2$. $U$ alt uzayı $x_1 + x_2 + x_3 + x_4 = 0$ ile, $W$ alt uzayı $x_1 = x_2$ ile verilsin. $(1, 1, 0, 0)$ vektörü $W$ içindedir ama $U$ içinde değildir. Bu yüzden $U + W$, $U$'dan büyüktür ve @prop:subspace-dimension gereğince $\mathbb{R}^4$'tür. Demek ki $\dim (U \cap W) = 3 + 3 - 4 = 2$. Doğrudan: kesişim $x_1 = x_2$ ve $2x_1 + x_3 + x_4 = 0$ ile verilir ve $x_1$, $x_3$ olmak üzere iki serbest değişkeni vardır.
3. $U$, $\mathbf{u}_1 = (1, 0, 1, 0)$ ve $\mathbf{u}_2 = (0, 1, 0, 1)$ ile, $W$ ise $\mathbf{w}_1 = (1, 1, 0, 0)$ ve $\mathbf{w}_2 = (0, 0, 1, 1)$ ile gerilsin. İkisi de düzlemdir. $(1, 1, 1, 1)$ vektörü hem $\mathbf{u}_1 + \mathbf{u}_2$ hem de $\mathbf{w}_1 + \mathbf{w}_2$ olduğundan ikisinde de bulunur ve kesişim en azından bir doğrudur. Sonraki paragraf, kesişimin tam olarak bu doğru olduğunu bulur.
:::

Geren listelerle verilen $\mathbb{R}^m$ alt uzayları için teorem bir hesaba dönüşür. $A$'nın sütunları $U$'nun, $B$'nin sütunları $W$'nin tabanı olsun. O zaman $U + W$, $[\,A \ B\,]$ blok matrisinin sütun uzayıdır, dolayısıyla $\dim (U + W) = \operatorname{rank} [\,A \ B\,]$ olur. $U \cap W$ içindeki bir vektör $A\mathbf{x} = B\mathbf{y}$ eşitliğini sağlar, yani $[\,A \ B\,]\begin{bmatrix} \mathbf{x} \\ -\mathbf{y} \end{bmatrix} = \mathbf{0}$ denkleminin bir çözümüdür. Örnekteki üçüncü kısımda
$$ [\,A \ B\,] = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
Rank 3'tür, dolayısıyla $\dim (U + W) = 3$ ve $\dim (U \cap W) = 2 + 2 - 3 = 1$ olur. Kesişim, $(1, 1, 1, 1)$ noktasından geçen doğrudur. $(-1, -1, 1, 1)$ temel çözümü $\mathbf{x} = (-1, -1)$ ve $\mathbf{y} = (-1, -1)$ verir ve $A\mathbf{x} = -(1, 1, 1, 1)$ bu doğrunun bir noktasıdır.

Bu hesap, genel bir olgunun örneğidir. $A$'nın ve $B$'nin sütunları bağımsız olduğunda, $(\mathbf{x}, -\mathbf{y})$ vektörünü $A\mathbf{x}$ vektörüne götüren ve $N([\,A \ B\,])$ kümesinden $U \cap W$ kümesine giden dönüşüm, toplamlara ve katlara uyan bire bir bir eşlemedir. Demek ki $\dim (U \cap W) = \dim N([\,A \ B\,])$ olur ve @eq:dim-column-null bu durum için teoremi yeniden verir: $\dim (U + W) + \dim (U \cap W) = \operatorname{rank} [\,A \ B\,] + \dim N([\,A \ B\,])$ ve bu, sütun sayısı olan $\dim U + \dim W$'ye eşittir.

Bu kitabın Lean kütüphanesi @thm:dimension-of-sum teoremini Mathlib'in `finrank` ifadesiyle yazar. Burada `U ⊔ W` toplamdır, `U ⊓ W` kesişimdir. Teoremi `Submodule.finrank_sup_add_finrank_inf_eq` ile ispatlar. @exr:dimension-of-sum-proof, metindeki ispatın Lean'de yazılmasını ister.

::: lean thm:dimension-of-sum
:::

::: check chk:dimension-of-sum
1. $\mathbb{R}^5$ içindeki $U$ ve $W$ alt uzaylarının her birinin boyutu 3'tür. $\dim (U \cap W)$ kaç olabilir?
2. $\mathbb{R}^6$ içinde boyutu 4 olan iki alt uzay yalnızca $\mathbf{0}$ noktasında kesişebilir mi?
3. $U$ ve $W$, $\mathbb{R}^4$ içinde $\dim U = 2$, $\dim W = 3$ ve $U \cap W = \{\mathbf{0}\}$ olan alt uzaylardır. Bu mümkün müdür?
:::
