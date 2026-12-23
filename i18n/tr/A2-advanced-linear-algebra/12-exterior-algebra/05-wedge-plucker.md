---
title: Kama çarpımı olarak alt uzaylar ve Plücker koordinatları
source: content/A2-advanced-linear-algebra/12-exterior-algebra/05-wedge-plucker.md
source_hash: "d6854838"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ içinde 0'dan geçen bir düzlemin birçok tabanı vardır ve her $u, v$ tabanı bir $u \wedge v$ kama çarpımı verir. Bu kama çarpımları birbirinden yalnızca bir çarpanla ayrılır. Dolayısıyla düzlem $\Lambda^2 \mathbb{R}^3$ içinde bir doğru verir ve düzlemin yerine bu doğruyla hesap yapabilirsiniz. Bu kısım aynısını her boyuttan alt uzaylar için yapar.

::: proposition prop:wedge-subspace (Bir alt uzay, bir çarpan farkıyla bir kama çarpımı verir) {lean="none: the proof needs the wedge of k vectors under a change of basis by the matrix C, and it is long"}
$U$, $V$'nin $u_1, \dots, u_k$ tabanlı bir alt uzayı olsun.

1. $u_1', \dots, u_k'$, $U$'nun başka bir tabanı ve $u_j' = \sum_i c_{ij} u_i$ ise $u_1' \wedge \dots \wedge u_k' = \det C \; u_1 \wedge \dots \wedge u_k$ olur ve $\det C \ne 0$'dır.
2. $v_1, \dots, v_k$, $V$'nin vektörleri ve sıfırdan farklı bir $c$ sayısı için $v_1 \wedge \dots \wedge v_k = c \; u_1 \wedge \dots \wedge u_k$ ise $v_1, \dots, v_k$, $U$'nun bir tabanıdır.
:::

::: proof
Madde 1 için $u_1' \wedge \dots \wedge u_k'$'yı, @prop:wedge-top-forms önermesinin ispatındaki gibi her yerdeki doğrusallıkla açın. Bu, $\det C \; u_1 \wedge \dots \wedge u_k$ verir; $C$ de tersinirdir. 2. madde için @thm:wedge-independence gereğince $v_j$'ler bağımsızdır ve @cor:wedge-span gereğince bir $v$ vektörü ancak ve ancak $v \wedge u_1 \wedge \dots \wedge u_k = 0$ ise, yani ancak ve ancak $v \in U$ ise bunların germesindedir.
:::

$\det C = 1$ ise iki kama çarpımı eşittir; @fig:wedge-same-plane içindeki iki taban için durum budur. Paralelkenarların biçimleri farklıdır, ama düzlemleri, alanları ve dönüş yönleri aynıdır.

::: figure fig:wedge-same-plane {fig=a2-wedge-same-plane width=0.55}
$\mathbb{R}^3$ içinde $u = (1.2, 0, 0.3)$ ve $v = (0, 1, 0.5)$'in gerdiği düzlem. İkinci taban $c = 1/\sqrt{1.1}$ olmak üzere $u' = c\,(u + 0.8 v)$ ve $v' = c\,(-0.5 u + 0.7 v)$'dir, bu yüzden taban değiştirme matrisinin determinantı 1'dir. $u$ ve $v$ üzerine kurulan gölgeli paralelkenar ile $u'$ ve $v'$ üzerine kurulan kesik çizgili paralelkenarın kama çarpımı aynıdır.
:::

::: definition def:wedge-decomposable (Ayrışabilir $k$-vektörler ve Plücker koordinatları)
Bir $\omega \in \Lambda^k V$ $k$-vektörü, bazı $v_1, \dots, v_k \in V$ vektörleri için $\omega = v_1 \wedge \dots \wedge v_k$ ise, ona **ayrışabilir** (decomposable) denir. $U$, $F^n$'nin $k$ boyutlu bir alt uzayı, $A$ da sütunları $U$'nun bir tabanı olan $n \times k$ matris olsun. $\{1, \dots, n\}$ kümesinin $k$ elemanlı $S$ alt kümeleri için $p_S = \det(A_S)$ sayılarına $U$'nun **Plücker koordinatları** (Plücker coordinates) denir.
:::

::: lean def:wedge-decomposable
:::

@eq:wedge-coords gereğince Plücker koordinatları tabanın kama çarpımının katsayılarıdır ve @prop:wedge-subspace gereğince başka bir taban hepsini sıfırdan farklı aynı bir sayıyla çarpar. Dolayısıyla $U$'nun Plücker koordinatları ortak bir çarpan farkıyla bellidir ve hepsi birden 0 değildir. $k = 1$ için bunlar, $U$ doğrusunu geren bir vektörün koordinatlarıdır.

Bir $W$ uzayında 0'dan geçen doğruların kümesi $\mathbb{P}(W)$ projektif uzayıdır. $W$'nin sıfırdan farklı bir vektörü gerdiği doğruyu verir ve iki vektör ancak ve ancak orantılı ise aynı doğruyu verir. $V$'nin $k$ boyutlu alt uzaylarının kümesini, yani Grassmann manifoldunu $\mathrm{Gr}(k, V)$ ile gösterelim. @prop:wedge-subspace önermesi şu dönüşümün iyi tanımlı ve birebir olduğunu söyler:
$$ \mathrm{Gr}(k, V) \to \mathbb{P}(\Lambda^k V), \qquad U \mapsto \text{şu elemandan geçen doğru: } u_1 \wedge \dots \wedge u_k , $$
bu dönüşümün görüntüsü, sıfırdan farklı ayrışabilir $k$-vektörlerin doğrularının kümesidir. $k = 2$ için ayrışabilirliğin kuadratik denklemlerle bir testi vardır.

::: theorem thm:wedge-decomposable (Plücker bağıntıları) {lean="none: Mathlib has no Plücker relations"}
$V$'nin tabanı $e_1, \dots, e_n$ ve $\omega = \sum_{i < j} p_{ij}\, e_i \wedge e_j$ bir 2-vektör olsun. $\omega$ ancak ve ancak şu koşul sağlanıyorsa ayrışabilirdir:
$$ p_{ab}\, p_{cd} - p_{ac}\, p_{bd} + p_{ad}\, p_{bc} = 0 \quad \text{şu değerlerin her biri için: } a < b < c < d . $$
$F$ içinde $1 + 1 \ne 0$ ise bu koşul ancak ve ancak $\omega \wedge \omega = 0$ ise sağlanır.
:::

::: proof
$\omega = u \wedge v$ ise $p_{ij} = u_i v_j - u_j v_i$ olur. Üç çarpımı açın: $\pm u_x v_y u_z v_w$ biçimindeki on iki terim ikişer ikişer birbirini götürür. Tersine, bağıntılar sağlansın ve $\omega \ne 0$ olsun. $p_{ab} \ne 0$ olan bir $a < b$ seçin ve $\omega$'yı $p_{ab} = 1$ olacak biçimde ölçekleyin. Bu durumda bağıntılar, $p_{ji} = -p_{ij}$ ve $p_{ii} = 0$ alınarak tanımlanan
$$ u = \sum_{j} p_{aj}\, e_j , \qquad v = \sum_{j} p_{bj}\, e_j , $$
vektörleri için $\omega = u \wedge v$ olduğunu verir. Son olarak, $\omega \wedge \omega$ içinde $e_a \wedge e_b \wedge e_c \wedge e_d$'nin katsayısı bağıntının sol tarafının iki katıdır. Ayrıntılar @exr:wedge-plucker-proof alıştırmasında isteniyor.
:::

Böylece $F^n$'nin 0'dan geçen düzlemleri, $\mathbb{P}(\Lambda^2 F^n)$'nin bir kuadratik denklemler kümesini sağlayan noktalarıdır. $k > 2$ için daha çok terimli kuadratik bağıntılar vardır [@harris1992, Ders 6].

::: example ex:wedge-klein ($F^4$ içindeki düzlemler)
$n = 4$ için dört indisli tek bir küme, $\{1, 2, 3, 4\}$ vardır, bu yüzden tek bir bağıntı vardır:
$$ p_{12}\, p_{34} - p_{13}\, p_{24} + p_{14}\, p_{23} = 0 . $$
$F^4$ içinde 0'dan geçen düzlemler, 5 boyutlu $\mathbb{P}(\Lambda^2 F^4)$ projektif uzayının bu kuadrik, yani Klein kuadriği üzerindeki noktalarıdır. $u = (1, 0, 1, 2)$ ve $v = (0, 1, 3, 1)$ alın. $[u \; v]$'nin $2 \times 2$ minörleri şunu verir:
$$ (p_{12}, p_{13}, p_{14}, p_{23}, p_{24}, p_{34}) = (1, 3, 1, -1, -2, -5) , $$
ve $1 \cdot (-5) - 3 \cdot (-2) + 1 \cdot (-1) = 0$ olur. $\omega = e_1 \wedge e_2 + e_3 \wedge e_4$ için sol taraf 1'dir, bu yüzden @pit:wedge-not-every ve @pit:wedge-square içinde söylendiği gibi $\omega$ ayrışabilir değildir.
:::

Boyutlar uyuşur: $F^4$ içinde genel konumdaki bir düzlemin $(1, 0, a, b)$, $(0, 1, c, d)$ biçiminde bir tabanı vardır, yani düzlem dört sayıya bağlıdır; beş oran arasındaki bir denklem de geriye dört serbestlik bırakır.

`examples/A2/exterior` içinde `Plucker` fonksiyonu verilen sütunlardan oluşan matrisin $k \times k$ minörlerini hesaplar, `PluckerRelation` fonksiyonu da $n = 4$ için bağıntının değerini hesaplar.

::: check chk:wedge-plucker
1. $F^4$ içinde $(1, 1, 0, 0)$ ve $(0, 0, 1, 1)$'in gerdiği düzlemin Plücker koordinatlarını bulun ve bağıntıyı kontrol edin.
2. $e_1 \wedge e_2 + e_1 \wedge e_3 + e_1 \wedge e_4$ ile $e_1 \wedge e_3 + e_2 \wedge e_4$'ten hangisi ayrışabilirdir? Onu çarpanlarına ayırın.
3. $U$'nun bir tabanı, determinantı 3 olan bir matrisle değiştiriliyor. $U$'nun Plücker koordinatlarına ne olur?
:::
