---
title: Simetrik zincirler
source: content/D7-extremal-combinatorics/06-set-systems/03-sset-symmetric-chains.md
source_hash: "df5f3933"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sperner'in sınırı, orta düzeyin büyüklüğüdür. Bu kısımda $2^n$ alt kümenin hepsini, orta düzeyin üye sayısı kadar zincire yerleştiririz. Bu, Sperner'in sınırını yeniden ispatlar, çünkü bir Sperner ailesi her zincirden en çok bir küme alır. Bundan fazlasını da verir: zincirlerin yerine kümelerin başka sınıfları konabilir ve o zaman aynı sayım, vektörlerin toplamları üzerine bir problemi çözer.

::: definition def:sset-symmetric-chain (Simetrik zincir)
$n \ge 0$ ve $0 \le r \le n/2$ olsun. $\mathcal{P}([n])$ içinde bir *simetrik zincir*, her $i$ için $\lvert A_i \rvert = i$ olan bir $A_r \subset A_{r+1} \subset \dots \subset A_{n-r}$ kümeler dizisidir. $\mathcal{P}([n])$'nin simetrik zincirlere bir bölüntüsüne $\mathcal{P}([n])$'nin bir **simetrik zincir ayrışımı** (symmetric chain decomposition) denir.
:::

Bir simetrik zincir hiçbir büyüklüğü atlamaz ve ortanın ne kadar üstünde bitiyorsa o kadar altında başlar. $n$ çift ise $n/2$ büyüklüğünde bir kümeden oluşabilir. $r \le \lfloor n/2 \rfloor \le n - r$ olduğundan, her simetrik zincir $\lfloor n/2 \rfloor$ büyüklüğünde tek bir küme içerir. Dolayısıyla her simetrik zincir ayrışımında tam olarak $\binom{n}{\lfloor n/2 \rfloor}$ zincir vardır.

::: theorem thm:sset-symmetric-chains (De Bruijn, Tengbergen ve Kruyswijk)
Her $n \ge 0$ için $\mathcal{P}([n])$ ailesinin bir simetrik zincir ayrışımı vardır. Bu ayrışımda $\binom{n}{\lfloor n/2 \rfloor}$ zincir bulunur.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $n = 0$ için tek küme olan $\emptyset$ bir simetrik zincirdir. $n$ için bir ayrışımımız olduğunu varsayalım ve yeni eleman için $x = n + 1$ yazalım. Her $A_r \subset \dots \subset A_{n-r}$ zincirinden iki dizi yaparız:
$$ A_r \subset A_{r+1} \subset \dots \subset A_{n-r} \subset A_{n-r} \cup \{x\} \quad \text{ve} \quad A_r \cup \{x\} \subset \dots \subset A_{n-r-1} \cup \{x\} . $$ {#eq:sset-two-chains}
$r = n - r$ ise ikinci dizi boştur ve onu atarız.

*Yeni diziler simetrik zincirlerdir.* Birincideki büyüklükler $r$ ile başlar ve $n - r + 1 = (n+1) - r$ ile biter. İkincideki büyüklükler $r + 1$ ile başlar ve $n - r = (n + 1) - (r + 1)$ ile biter. Her iki dizide de yan yana duran kümeler arasındaki fark bir elemandır.

*Bir bölüntü oluştururlar.* $[n+1]$'in $x$'i içermeyen bir alt kümesi, tek bir eski zincirde bir $A_i$'dir ve bir kez, bu zincirin birinci dizisinde bulunur. $x$'i içeren bir alt küme, tek bir $A_i$ ile $A_i \cup \{x\}$ biçimindedir. $i = n - r$ ise birinci dizide, aksi hâlde ikinci dizide bulunur.

Zincirlerin sayısı teoremden önce bulunmuştu.
:::

::: example ex:sset-six-chains ($n = 4$ için altı zincir)
$n = 3$ için bu inşa şu üç zinciri verir:
$$ \emptyset \subset 1 \subset 12 \subset 123, \quad 2 \subset 23, \quad 3 \subset 13 , $$
burada $12$, $\{1, 2\}$ için kısa yazımdır. Bunların her biri $n = 4$ için iki zincir verir:
$$ \begin{aligned} & \emptyset \subset 1 \subset 12 \subset 123 \subset 1234, & & 4 \subset 14 \subset 124, \\ & 2 \subset 23 \subset 234, & & 24, \\ & 3 \subset 13 \subset 134, & & 34 . \end{aligned} $$
Bunlar $5 + 3 + 3 + 3 + 1 + 1 = 16$ kümedir. @fig:sset-chains altı zinciri gösterir. Her biri tek bir ikiliden geçer.
:::

::: figure fig:sset-chains {fig=d7-sset-chains width=1}
$\mathcal{P}([4])$'ün @ex:sset-six-chains içindeki altı simetrik zinciri: dört kalın dikey çizgi ile tek başına duran $24$ ve $34$ kümeleri. İnce çizgiler @fig:sset-opening içindeki öteki kapsamalardır ve ikililer işaretlenmiştir. Her düzeyde kümelerin yeni bir sırası vardır, öyle ki herhangi iki zincir birbirini kesmez. Bir Sperner ailesinin her zincirde en çok bir üyesi, dolayısıyla en çok 6 üyesi vardır.
:::

Her uzunluktan kaç zincir vardır? $n$ için bir ayrışımda, büyüklüğü $r \le n/2$ olan her küme, $r$ büyüklüğünde ya da daha önce başlayan bir zincirdedir. Dolayısıyla tam olarak
$$ \binom{n}{r} - \binom{n}{r-1} \quad \text{sayıda zincirin } n + 1 - 2r \text{ üyesi vardır} $$ {#eq:sset-chain-lengths}
ve bu $0 \le r \le n/2$ için geçerlidir; burada $\binom{n}{-1} = 0$ alınır. $n = 4$ için bu sayılar $1, 3, 2$, karşılık gelen uzunluklar $5, 3, 1$ olur.

## Birbirine yakın duran toplamlar

$x_i \ge 1$ olan $n$ tane gerçek sayı $x_1, \dots, x_n$ alın. Bunların, her $S \subseteq [n]$ için bir tane olmak üzere, $2^n$ tane $\sum_{i \in S} x_i$ toplamı vardır. Bu toplamların kaçı uzunluğu 1 olan bir açık aralıkta bulunabilir? J. E. Littlewood ve A. C. Offord, rastgele polinomların kökleri üzerine çalışmaları için bu türden bir sınıra ihtiyaç duydu. P. Erdős, en iyi sınırı Sperner teoreminin verdiğini gördü. $S \subset T$ farklı kümeler ise toplamları arasındaki fark en az 1'dir, bu yüzden ikisi birden aralıkta olamaz. Dolayısıyla toplamları aralıkta bulunan kümeler bir Sperner ailesi oluşturur ve bunların sayısı en çok $\binom{n}{\lfloor n/2 \rfloor}$ olur.

::: example ex:sset-five-sums (Beş sayı)
En az 1 olan beş sayı için 32 toplam vardır ve uzunluğu 1 olan bir açık aralık, her küme için ayrı sayıldığında, bunların en çok $\binom{5}{2} = 10$ tanesini içerir. $1, 1.1, 1.2, 1.3, 1.4$ sayıları sınıra ulaşır: ikişer sayının on toplamı $2.1$ ile $2.7$ arasındadır. $1, 1.3, 1.4, 1.7, 1.9$ sayıları için en iyi aralıkta 8 toplam vardır. @fig:sset-littlewood-offord her iki listeyi gösterir.
:::

::: figure fig:sset-littlewood-offord {fig=d7-sset-littlewood-offord width=1}
Beş sayının 32 toplamı doğru üzerinde; eşit toplamlar üst üste konmuştur. (a) $1, 1.1, 1.2, 1.3, 1.4$ için $1.9$ ile $2.9$ arasındaki açık aralık, ikişer sayının 10 toplamını içerir ve başka hiçbir toplam içermez. (b) $1, 1.3, 1.4, 1.7, 1.9$ için $4.05$ ile $5.05$ arasındaki açık aralık 8 toplam içerir: $4.1, 4.2, 4.3, 4.4, 4.6, 4.6, 4.9, 5$. Uzunluğu 1 olan hiçbir açık aralık daha fazlasını içermez.
:::

Düzlemdeki vektörler için Erdős'ün argümanı işlemez. $S \subset T$ ise fazladan gelen vektörler birbirini götürebilir ve iki toplam eşit olabilir. Ama sınır her boyutta doğru kalır. D. J. Kleitman'ın ispatı, zincirlerin yerine herhangi iki toplamın birbirinden uzak olduğu sınıflar koyar ve @eq:sset-two-chains içindeki tümevarımı taklit eder.

::: theorem thm:sset-littlewood-offord (Erdős; Kleitman)
$d \ge 1$ ve $n \ge 1$ olsun ve $v_1, \dots, v_n \in \mathbb{R}^d$, uzunlukları $\lvert v_i \rvert \ge 1$ olan vektörler olsun. $S \subseteq [n]$ için $v_S = \sum_{i \in S} v_i$ olsun. O zaman çapı 1 olan her açık yuvar, $v_S$'yi en çok $\binom{n}{\lfloor n/2 \rfloor}$ küme için içerir; burada $S$, $2^n$ kümenin arasından alınır. Bu sınır olabilecek en iyi sınırdır.
:::

Plan şudur: $\mathcal{P}([n])$'yi $\binom{n}{\lfloor n/2 \rfloor}$ sınıfa öyle ayırırız ki aynı sınıftaki iki farklı kümenin toplamları arasındaki uzaklık en az 1 olur. O zaman çapı 1 olan bir açık yuvar her sınıftan en çok bir küme alır.

::: proof
$[n]$'nin farklı alt kümelerinden oluşan bir $\{S_1, \dots, S_s\}$ sınıfına, bütün $i \ne j$ için $\lvert v_{S_i} - v_{S_j} \rvert \ge 1$ ise *yayılmış* diyelim. Bir kümeden oluşan bir sınıf yayılmıştır.

*Tümevarım.* Her $n \ge 0$ için $\mathcal{P}([n])$ ailesinin yayılmış sınıflara bir bölüntüsü olduğunu iddia ediyoruz. Ayrıca bu sınıfların büyüklüklerinin listesinin, @thm:sset-symmetric-chains içindeki zincirlerin uzunluklarının listesi olduğunu iddia ediyoruz. $n = 0$ için bir kümeden oluşan bir sınıf vardır. İddianın $n$ için geçerli olduğunu varsayalım, $x = n + 1$ ve $w = v_{n+1}$ olsun. $s$ kümeli bir sınıf alalım. Kümelerini öyle numaralandıralım ki $S_s$, $i = 1, \dots, s$ arasında en büyük $\langle v_{S_i}, w \rangle$ skaler çarpımını versin. Şu iki sınıfı yaparız:
$$ \{ S_1, \dots, S_s, \; S_s \cup \{x\} \} \quad \text{ve} \quad \{ S_1 \cup \{x\}, \dots, S_{s-1} \cup \{x\} \} . $$
$s = 1$ için ikinci sınıf boştur ve onu atarız. Zincirler için verilen ispattaki gibi, $[n+1]$'in her alt kümesi tek bir yeni sınıftadır. Büyüklüğü $s$ olan bir sınıf, tıpkı uzunluğu $s$ olan bir zincir gibi, büyüklükleri $s + 1$ ve $s - 1$ olan sınıflar verir. Dolayısıyla büyüklüklerin listeleri eşit kalır.

*Yeni sınıflar yayılmıştır.* İkinci sınıfta bütün toplamlar aynı $w$ vektörüyle kaydırılır, bu yüzden uzaklıklar değişmez. Birinci sınıfta $S_s \cup \{x\}$ kümesini $S_i$ ile karşılaştırırız; burada $1 \le i \le s$:
$$ \langle v_{S_s} + w - v_{S_i}, \, w \rangle = \langle v_{S_s}, w \rangle - \langle v_{S_i}, w \rangle + \lvert w \rvert^2 \ge \lvert w \rvert^2 . $$
Cauchy ve Schwarz eşitsizliği gereğince sol taraf en çok $\lvert v_{S_s} + w - v_{S_i} \rvert \cdot \lvert w \rvert$ olur. $\lvert w \rvert > 0$ ile böler ve $\lvert v_{S_s} + w - v_{S_i} \rvert \ge \lvert w \rvert \ge 1$ buluruz.

*Sınır.* Dolayısıyla $\mathcal{P}([n])$, $\binom{n}{\lfloor n/2 \rfloor}$ yayılmış sınıfa ayrılır. Çapı 1 olan bir açık yuvardaki iki nokta arasındaki uzaklık 1'den küçüktür. Dolayısıyla yuvar, $v_S$'yi her sınıfta en çok bir $S$ kümesi için içerir.

*Sınıra ulaşılır.* Bütün $v_i$'ler aynı $u$ birim vektörü olsun ve $m = \lfloor n/2 \rfloor$ olsun. Çapı 1 ve merkezi $m u$ olan açık yuvar, $v_S$'yi $\binom{n}{m}$ tane $m$ elemanlı $S$ kümesinin hepsi için içerir.
:::

::: pitfall pit:sset-closed-ball (Açık ve kapalı yuvarlar)
Yuvar açık olmalıdır. $n = 2m + 1$ olmak üzere bütün $v_i$'ler aynı $u$ birim vektörü olsun. Merkezi $(m + \frac{1}{2}) u$ ve çapı 1 olan kapalı yuvar $m u$ ve $(m+1) u$ noktalarını içerir. Dolayısıyla $v_S$'yi $\binom{n}{m} + \binom{n}{m+1}$ küme için içerir; bu, teoremdeki sınırın iki katıdır.
:::

::: check chk:sset-symmetric-chains
1. $n = 6$ için bir ayrışımda kaç simetrik zincir vardır ve uzunlukları nedir?
2. @eq:sset-two-chains neden $A_{n-r} \cup \{x\}$ kümesini ikinci dizinin sonuna değil de birinci dizinin sonuna koyar?
3. $\lvert x_i \rvert \ge 1$ olan $x_1, \dots, x_n$ gerçek sayıları negatif olabilir. En çok kaç işaret seçimi için $\pm x_1 \pm \dots \pm x_n$ uzunluğu 2 olan bir açık aralıkta bulunabilir?
:::
