---
title: Dönüşümlü yürütme
source: content/F5-computability/06-halting-problem/06-halt-dovetail.md
source_hash: "4dadedbe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K$ karar verilebilir değildir ama yarısı hesaplanabilir. Evrensel program $(e, e)$ girdisiyle çalıştırıldığında ancak ve ancak $e \in K$ ise durur. Yani $K$, $e \mapsto \Phi(e, e)$ kısmi hesaplanabilir fonksiyonunun tanım kümesidir. Bir program $K$'nın her elemanını sonlu sürede doğrular, ama diğer sayılar hakkında hiçbir şey söylemez. Bu kısım doğrulamaları bir listeye dönüştürür.

## Bütün girdileri sırayla çalıştırmak

Bir $P_e$ programı alın ve programın durduğu girdilerin, yani $W_e$ kümesinin bir listesini isteyin. Bariz yöntem $P_e$'yi önce $0$ üzerinde, sonra $1$ üzerinde çalıştırır ve çalışması duran her girdiyi yazar. Bu yöntem, çalışması sonsuza kadar süren ilk girdide takılır: ondan sonraki girdiler hiç denenmez. Çare, her çalışmaya bir adım bütçesi vermek ve bütçeleri sırayla artırmaktır.

::: algorithm alg:halt-dovetail (Dönüşümlü yürütme)
1. girdi: tek girdili bir $P$ programı
2. $s = 0, 1, 2, \dots$ için:
3. $x = 0, 1, \dots, s$ için: $x$ henüz listelenmemişse ve $P$'nin $x$ üzerindeki çalışması $s - x$ adım içinde duruyorsa, $x$'i listeleyin
:::

Buna **dönüşümlü yürütme** (dovetailing) denir: bütün girdiler üzerindeki çalışmalar birlikte, her biri birer adım olacak şekilde ilerler. $s$ aşamasında algoritma $P$'yi $x$ üzerinde $t = s - x$ adım çalıştırır. Böylece $x + t = s$ olan $(x, t)$ ikililerini, her seferinde bir köşegen olacak şekilde, Bölüm 1'deki $\pi(t, x)$ sayılarının sırasıyla dolaşır.

Algoritma hiç durmaz. Go fonksiyonu `Dovetail` ise verilen sayıda aşamadan sonra durur. Her aşama sonlu sayıda adım alır, bu yüzden her aşamaya ulaşılır.

::: proposition prop:halt-dovetail (Dönüşümlü yürütme tanım kümesini listeler) {lean="none: the proof is long and is left to a later pass"}
Her $P$ programı için @alg:halt-dovetail, $P$'nin hesapladığı fonksiyonun tanım kümesinin her elemanını tek bir kez listeler ve başka hiçbir şeyi listelemez. $P$, $x$ üzerinde $t$ adım sonra duruyorsa $x$, $x + t$ aşamasında listelenir.
:::

::: proof
Bir girdi yalnızca üzerindeki bir çalışma durduktan sonra ve yalnızca bir kez listelenir. $P$, $x$ üzerinde $t$ adım sonra duruyorsa, $b$ adım bütçeli bir çalışma ancak ve ancak $b \ge t$ ise durur. $s \ge x$ aşamasında $x$'in bütçesi $s - x$'tir, bu yüzden $x$'in listelendiği ilk aşama $s = x + t$'dir.
:::

@fig:halt-dovetail, algoritmayı Bölüm 1'deki HaltsIfEven üzerinde çalıştırır. Bu program $x$ üzerinde ancak ve ancak $x$ çift sayı ise durur. $2i$ üzerindeki çalışma $3i + 1$ adım sürer, bu yüzden $2i$, $5i + 1$ aşamasında listelenir. Çalışmaları hiç bitmeyen, tek sayı olan girdiler her aşamada daha büyük bir bütçe alır ve hiçbir şeyi engellemez. `TestDovetail` testi ilk on iki bulguyu kontrol eder.

::: figure fig:halt-dovetail {fig=f5-halt-dovetail width=0.9}
HaltsIfEven programının $0$'dan $11$'e kadar olan aşamalarda dönüşümlü yürütülmesi. $x$ sütunu girdiyi, $t$ satırı adım bütçesini gösterir ve zaman aşağı doğru akar. $s$ aşaması, $x + t = s$ köşegeninin hücrelerini $x = 0$'dan $x = s$'e kadar dolaşır. Dolu bir hücre, $x$ üzerindeki çalışmanın $(2i, 3i + 1)$ noktasında durduğunu gösterir ve bundan sonra o sütun artık dolaşılmaz. Gölgeli sütunlar, çalışmaları hiç durmayan ve tek sayı olan girdilerdir. $0, 2, 4$ girdileri $1, 6, 11$ aşamalarında listelenir.
:::

$P$'nin $x$ üzerindeki çalışması yerine $P_x$'in $x$ üzerindeki çalışması alınırsa aynı algoritma, @prop:halt-dovetail ispatı gereğince $K$'yı listeler. `DovetailK` fonksiyonu $61$ aşamada $56$ sayı listeler: bunlar $60$'a kadar olan bütün sayılardır, yalnızca $22$, $30$, $39$, $49$ ve $60$ hariç. Bu sayıların programları $\mathrm{dec}(0, 1)$ döngüsüyle başlar. Liste artan sırada değildir: $10$, $9$'dan önce gelir. Hiçbir program $K$'yı artan sıraya koyamaz, çünkü artan sıradaki bir liste üyeliğe karar verir: ancak ve ancak $x$, kendisinden büyük ilk üyeden önce listede görünüyorsa $x \in K$ olur ve $K$ sonsuzdur.

Bir algoritmanın bu biçimde listelediği küme, F2 anlamında listelenebilirdir. Bölüm 8, listelenebilir kümelerin tam da $W_e$ tanım kümeleri olduğunu ve bir kümenin, kendisi ile tümleyeni ikisi de listelenebilir olduğunda karar verilebilir olduğunu gösterir. Bu yüzden hiçbir algoritma, kendi numaraları üzerinde hiç durmayan programları listeleyemez.

::: check chk:halt-dovetail
1. Dönüşümlü yürütme, HaltsIfEven için $x = 6$'yı hangi aşamada listeler? $3$. aşamada ne olur?
2. $P_{56} = \mathrm{dec}(1, 1)$ programının dönüşümlü yürütülmesinde hangi girdiler, hangi aşamalarda listelenir?
3. $K$ neden sonsuzdur? Her girdide duran sonsuz bir program ailesi verin.
:::
