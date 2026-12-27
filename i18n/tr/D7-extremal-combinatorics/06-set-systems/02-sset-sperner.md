---
title: Antizincirler
source: content/D7-extremal-combinatorics/06-set-systems/02-sset-sperner.md
source_hash: "391cfd0c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{F}$ bir küme ailesi olsun. $\mathcal{F}$'nin hiçbir üyesi başka bir üyesinin alt kümesi değilse $\mathcal{F}$'ye **Sperner ailesi** (Sperner family) denir. Böyle bir aileye [antizincir]{.idx} de denir, çünkü üyeleri bir kapsama zincirinde birbirini izleyemez. Her $\binom{[n]}{k}$ düzeyi bir Sperner ailesidir. Boş aile de, tek bir üyesi olan her aile de öyledir.

$\mathcal{P}([n])$ içinde bir *maksimal zincir*, şu biçimde bir küme dizisidir:
$$ \emptyset = C_0 \subset C_1 \subset \dots \subset C_n = [n] \quad \text{öyle ki } \lvert C_i \rvert = i \text{, her indis için: } i . $$
Bu, $n$ elemanın bir sıralamasıyla aynı şeydir: $i$ numaralı eleman, $C_i \setminus C_{i-1}$ içindeki elemandır. Demek ki $n!$ maksimal zincir vardır. Sıradaki eşitsizlik bunları iki yoldan sayar.

::: theorem thm:sset-lym (Lubell, Yamamoto ve Meshalkin eşitsizliği)
$n \ge 1$ olsun ve $\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir Sperner ailesi olsun. O zaman
$$ \sum_{F \in \mathcal{F}} \binom{n}{\lvert F \rvert}^{-1} \le 1 . $$ {#eq:sset-lym}
Eşitlik ancak ve ancak her maksimal zincir $\mathcal{F}$'nin bir üyesini içeriyorsa geçerlidir.
:::

::: proof
$F$, $k$ elemanlı bir küme olsun. $F$'den geçen bir maksimal zincir önce $F$'nin $k$ elemanını bir sırayla ekler, sonra da öbür $n - k$ elemanı bir sırayla ekler. Demek ki $F$'yi içeren maksimal zincirlerin sayısı kesin olarak $k! \, (n-k)!$ olur.

Bir zincir $\mathcal{F}$'nin iki üyesini içeremez, çünkü o zaman bunlardan biri öbürünün alt kümesi olurdu. Demek ki farklı üyelere ait zincir kümeleri ayrıktır ve hepsinde birlikte en çok $n!$ zincir vardır:
$$ \sum_{F \in \mathcal{F}} \lvert F \rvert! \, (n - \lvert F \rvert)! \le n! . $$
$n!$ ile böleriz ve @eq:sset-lym eşitsizliğini elde ederiz. Eşitlik, geriye hiçbir zincirin kalmadığı anlamına gelir.
:::

Bu eşitsizliğe, Lubell, Yamamoto ve Meshalkin'in adlarından, **LYM eşitsizliği** (LYM inequality) denir. @fig:sset-lym, $\mathcal{P}([4])$ içindeki bir Sperner ailesinin iki üyesinden geçen maksimal zincirleri gösterir.

::: figure fig:sset-lym {fig=d7-sset-lym width=1}
$\mathcal{P}([4])$ içindeki maksimal zincirler, $\emptyset$ kümesinden $[4]$ kümesine giden yollar olarak çizilmiştir. $\{1, 2\}$ ve $\{3\}$ kümeleri birbirini içermez. (a) $2! \cdot 2! = 4$ zincir, $\{1, 2\}$ kümesinden geçenler. (b) $1! \cdot 3! = 6$ zincir, $\{3\}$ kümesinden geçenler. Hiçbir zincir her iki resimde birden yer almaz. Birlikte 24 zincirin 10'unu kullanırlar, yani $\frac{1}{6} + \frac{1}{4} = \frac{10}{24}$.
:::

D4'teki küme ikilileri eşitsizliğini kullanan ikinci bir ispat vardır. $F_1, \dots, F_h$, $\mathcal{F}$'nin üyeleri olsun ve $B_i = [n] \setminus F_i$ olsun. O zaman $F_i \cap B_j = \emptyset$, $F_i \subseteq F_j$ demektir. Bir Sperner ailesinde bu, ancak ve ancak $i = j$ ise olur. Demek ki $(F_i, B_i)$ ikilileri @eq:fmm-lym eşitsizliğinin varsayımını sağlar. $\lvert F_i \rvert + \lvert B_i \rvert = n$ olduğunda bu eşitsizlik @eq:sset-lym eşitsizliğidir. D4'teki ispat elemanların rastgele bir sıralamasını alır ve $F_i$'nin $B_i$'den önce gelmesi olayı, sıralamanın zincirinin $F_i$'yi içermesi olayıdır. Demek ki her iki ispat da aynı fikirdir, ama ikililer için olan eşitsizlik ortak bir temel küme gerektirmez.

## En büyük Sperner aileleri

$\binom{n}{k}$ sayısı en büyük değerini $k = \lfloor n/2 \rfloor$ için alır. Çift $n$ için maksimumun alındığı yalnız bir yer vardır, o da budur. Tek $n$ için maksimum iki kez, $k = \frac{n-1}{2}$ ve $k = \frac{n+1}{2}$ için alınır. Her iki durumda da neden şudur: $\binom{n}{k+1}/\binom{n}{k} = \frac{n-k}{k+1}$ oranı $k < \frac{n-1}{2}$ için 1'den büyük, $k = \frac{n-1}{2}$ için 1'e eşit, $k > \frac{n-1}{2}$ için 1'den küçüktür.

::: theorem thm:sset-sperner (Sperner)
$n \ge 1$ olsun ve $\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir Sperner ailesi olsun. O zaman
$$ \lvert \mathcal{F} \rvert \le \binom{n}{\lfloor n/2 \rfloor} . $$
Eşitlik ancak ve ancak $\mathcal{F}$ en büyük boyda bir düzey ise geçerlidir: çift $n$ için $\binom{[n]}{n/2}$, tek $n$ için $\binom{[n]}{(n-1)/2}$ ya da $\binom{[n]}{(n+1)/2}$.
:::

::: proof
$N = \binom{n}{\lfloor n/2 \rfloor}$ olsun. @eq:sset-lym içindeki her terim en az $1/N$'dir, bu yüzden $\lvert \mathcal{F} \rvert / N \le 1$ olur. Sınır budur. Teoremdeki düzeyler $N$ üyeli Sperner aileleridir.

Şimdi $\lvert \mathcal{F} \rvert = N$ olsun. O zaman her terim $1/N$'ye eşittir, bu yüzden her üye en büyük boyda bir düzeyde bulunur. $n$ çift ise böyle tek bir düzey vardır ve $\mathcal{F}$ bu düzeydir.

$n = 2m + 1$ tek olsun. Üyeler $m$ ya da $m + 1$ elemanlıdır. Ayrıca @eq:sset-lym eşitsizliğinde eşitlik vardır, bu yüzden her maksimal zincir $\mathcal{F}$'nin bir üyesini içerir. $\mathcal{F}$'nin bir $A$ $m$-kümesini içerdiğini, ama $m$-kümelerinin hepsini içermediğini varsayalım. O zaman bir $B \notin \mathcal{F}$ $m$-kümesi vardır. Her seferinde bir elemanı değiştirerek $A$'dan $B$'ye gideriz. Yoldaki bütün kümeler $m$-kümesidir ve yoldaki iki komşu küme bir değiştirmeyle ayrılır. Demek ki yolda $A' \in \mathcal{F}$ ve $B' \notin \mathcal{F}$ olan komşu kümeler vardır. $D = A' \cup B'$ kümesi $m + 1$ elemanlıdır.

$B'$ ve $D$'den geçen bir maksimal zincir alalım. Bu zincir $\mathcal{F}$'nin bir üyesini içerir. Bu zincirde $m$ ve $m + 1$ boyundaki kümeler yalnızca $B'$ ve $D$'dir ve $B' \notin \mathcal{F}$ olur. Demek ki $D \in \mathcal{F}$. Ama $A' \subset D$ ve $A' \in \mathcal{F}$, bu bir çelişkidir.

Demek ki $\mathcal{F}$, $m$-kümelerinin ya hepsini içerir ya da hiçbirini içermez. Hepsini içeriyorsa hiçbir $(m+1)$-kümesi içermez, çünkü her $(m+1)$-kümesi bir $m$-kümesi içerir. Hiçbirini içermiyorsa $N$ üyesinin hepsi $(m+1)$-kümesidir ve bunların sayısı kesin olarak $N$'dir.
:::

Bu teoreme **Sperner teoremi** (Sperner's theorem) denir. $n = 4$ için ilk kısımdaki 6 ikiliyi, $n = 5$ için 10 kümeyi verir. Sınır, bütün $2^n$ alt kümeyle karşılaştırıldığında ne kadar büyüktür? Stirling formülüne göre $\binom{n}{\lfloor n/2 \rfloor} / 2^n$ oranı, büyük $n$ için $\sqrt{2/(\pi n)}$ değerine yakındır. Demek ki $n = 100$ için bir Sperner ailesi bütün alt kümelerin en çok yaklaşık $\%8$'ini içerir.

::: example ex:sset-mixed (İki farklı boyda kümeleri olan bir aile)
$n = 5$ olsun ve $12, 13, 14, 15$ ikililerini alalım. Aile bir Sperner ailesi olarak kalacak şekilde üçlüler ekleriz. 1'i içeren bir üçlü bu ikililerden birini içerir. Demek ki yalnızca $\{2, 3, 4, 5\}$ içindeki üçlüler olanaklıdır ve bunların dördü de uyar. Ailenin 8 üyesi vardır ve @eq:sset-lym içindeki toplam $\frac{4}{10} + \frac{4}{10} = \frac{4}{5}$ olur.

Geriye hangi zincirler kalır? Bunlar ailenin hiçbir üyesini içermez. Böyle bir zincirin 2 ve 3 boyundaki kümeleri $C_2$ ve $C_3$ olsun. $1 \in C_2$ ise $C_2$ dört ikiliden biridir. $1 \notin C_3$ ise $C_3$ dört üçlüden biridir. Demek ki 1 elemanı üçüncü sırada gelir. Böyle $4! = 24$ zincir vardır ve bu, 120'nin beşte biridir.
:::

::: pitfall pit:sset-lym-converse (Eşitsizlik, Sperner aileleri için bir test değildir)
LYM eşitsizliği gerekli bir koşuldur. Toplamı küçük olan boylara ulaşılabileceğini söylemez. $n = 3$ için $1, 2, 2$ boyları $\frac{1}{3} + \frac{2}{3} = 1$ toplamını verir. Ama bir Sperner ailesindeki tek elemanlı bir $\{x\}$ kümesi yalnız bir ikiliye, $x$'i içermeyen ikiliye izin verir. Ayrıca toplamı küçük olan bir aile bir kapsama içerebilir, örneğin $[4]$ içinde $\{1\}$ ve $\{1, 2\}$.
:::

::: check chk:sset-sperner
1. $[n]$'nin hangi alt kümeleri $\emptyset$ ile birlikte bir Sperner ailesinde bulunabilir? LYM eşitsizliği bu durumda ne söyler?
2. $[7]$'nin alt kümelerinden oluşan bir Sperner ailesinin en büyük boyunu verin. Böyle kaç aile vardır?
3. $[6]$'nın alt kümelerinden oluşan bir Sperner ailesinin 2 boyunda 5 üyesi var. @eq:sset-lym eşitsizliğine göre 3 boyunda en çok kaç üye olabilir?
:::
