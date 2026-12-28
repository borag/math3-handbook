---
title: Kısmi sıralı kümeler
source: content/D2-combinatorics/09-mobius-inversion/01-mob-posets.md
source_hash: "bbecaa10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, bir kümedeki [[partial-order|kısmi sıralamayı]] yansıyan, ters simetrik ve geçişken olan bir bağıntı olarak tanımladı ve sonlu bir kısmi sıralı kümeyi [[hasse-diagram|Hasse diyagramıyla]] çizdi. Bu kısım, bölümün geri kalanının ihtiyaç duyduğu sözcükleri ekler: zincirler ve antizincirler, aralıklar, ranklar ve çarpımlar.

Bir $P$ kısmi sıralı kümesinin sıralamasını, F1'in $s \preceq t$ yazdığı yerde $s \le t$ diye yazarız. $s \le t$ ve $s \ne t$ olduğunda $s < t$ yazarız. F1'deki gibi, $s < t$ olduğunda ve $s < u < t$ koşulunu sağlayan hiçbir $u$ bulunmadığında $t$, $s$'yi örter. $P$'nin varsa bir en küçük elemanını $\hat{0}$, bir en büyük elemanını $\hat{1}$ diye yazarız.

## Zincirler ve antizincirler

::: definition def:mob-chain (Zincir)
Bir $P$ kısmi sıralı kümesindeki **zincir** (chain), herhangi iki elemanı karşılaştırılabilir olan bir $C \subseteq P$ alt kümesidir: $s \le t$ ya da $t \le s$. $k + 1$ elemanlı sonlu bir zincirin uzunluğu $k$'dir. Bir zincire $P$'nin başka hiçbir elemanı, sonuç hâlâ zincir kalacak biçimde eklenemiyorsa zincir maksimaldir.
:::

::: lean def:mob-chain
:::

::: definition def:mob-antichain (Antizincir)
Bir $P$ kısmi sıralı kümesindeki **antizincir** (antichain), farklı hiçbir iki elemanı karşılaştırılabilir olmayan bir $A \subseteq P$ alt kümesidir.
:::

::: lean def:mob-antichain
:::

Sonlu bir zinciri $u_0 < u_1 < \dots < u_k$ diye yazarız. Uzunluğu elemanları değil adımları sayar. Bir zincir ile bir antizincir en çok bir elemanda kesişir, çünkü ikisinde de bulunan iki eleman hem karşılaştırılabilir hem de karşılaştırılamaz olurdu. @fig:mob-chains, 36'nın bölenlerindeki bir zinciri ve bir antizinciri gösteriyor.

::: figure fig:mob-chains {fig=d2-mob-chains width=0.6}
36'nın bölenleri, bölünebilme sıralamasıyla. Renkli yol, uzunluğu 4 olan $1 < 2 < 6 < 18 < 36$ maksimal zinciridir. Orta satırdaki üç renkli disk $\{4, 6, 9\}$ antizincirini oluşturur: bu sayılardan hiçbiri diğerini bölmez. Zincir ve antizincir 6'da kesişir.
:::

::: example ex:mob-chains-boolean (Alt kümelerin zincirleri ve antizincirleri)
$[n]$'nin alt kümelerini kapsama ile sıralayın. Bir maksimal zincir $\varnothing \subset \{a_1\} \subset \{a_1, a_2\} \subset \dots \subset [n]$ biçimindedir; burada $a_1, \dots, a_n$, $[n]$'yi bir sırayla listeler. Yani her biri $n$ uzunluğunda $n!$ maksimal zincir vardır. Her $k$ için $[n]$'nin $k$ elemanlı alt kümeleri $\binom{n}{k}$ büyüklüğünde bir antizincir oluşturur, çünkü aynı büyüklükte farklı iki küme birbirini kapsamaz.
:::

$[n]$'nin alt kümelerinin en büyük antizincirinin büyüklüğü $\binom{n}{\lfloor n/2 \rfloor}$'dir. Bu, ekstremal kombinatorik üzerine sonraki bir cildin ispatladığı [Sperner teoremi]{.idx}dir. $n$ büyüklüğündeki bir kısmi sıralı küme, en büyük antizincirinin büyüklüğü 1 olduğunda bir zincirdir; en uzun zincirinin uzunluğu 0 olduğunda bir antizincirdir. @exr:mob-mirsky, zincirler ile antizincirlerin birbirini nasıl dengelediğini gösterir.

## Aralıklar

::: definition def:mob-interval (Aralık)
$P$ bir kısmi sıralı küme olsun ve $P$'de $s \le t$ olsun. $s \le u \le t$ koşulunu sağlayan $u \in P$ elemanlarının $P$'nin sıralamasıyla birlikte oluşturduğu kümeye **aralık** (interval) denir ve bu küme $[s, t]$ ile gösterilir.
:::

::: lean def:mob-interval
:::

::: definition def:mob-locally-finite (Yerel sonlu kısmi sıralı küme)
Her aralığı sonlu bir küme olan kısmi sıralı kümeye **yerel sonlu** (locally finite) denir.
:::

::: lean def:mob-locally-finite
:::

Bir aralık uç noktalarını içerir ve $[s, s] = \{s\}$ olur. Her $[s, t]$ aralığı, en küçük elemanı $s$ ve en büyük elemanı $t$ olan bir kısmi sıralı kümedir. Her sonlu kısmi sıralı küme yerel sonludur; aşağıdaki üç sonsuz kısmi sıralı küme de öyledir.

1. Olağan sıralamayla $0, 1, 2, \dots$ sayıları. $[s, t]$ aralığı $\{s, s + 1, \dots, t\}$ kümesidir.
2. [[divides|bölünebilme]] ile sıralanmış pozitif tam sayılar. $[a, b]$ aralığı, $b$'yi bölen $a$ katlarının kümesidir.
3. $\{1, 2, 3, \dots\}$ kümesinin kapsama ile sıralanmış sonlu alt kümeleri. $[S, T]$ aralığı, $S$ ile $T$ arasındaki kümelerin kümesidir ve $2^{\lvert T \rvert - \lvert S \rvert}$ elemanı vardır.

Olağan sıralamayla rasyonel sayılar yerel sonlu değildir, çünkü $[0, 1]$ sonsuzdur.

## Dereceli kısmi sıralı kümeler

$[n]$'nin alt kümeleri, $k$ büyüklüğündeki kümelerden oluşan düzeylere ayrılır ve bir maksimal zincirin her adımı bir düzey yukarı çıkar. Bu bölümdeki birçok kısmi sıralı kümenin böyle düzeyleri vardır.

::: definition def:mob-graded (Dereceli kısmi sıralı küme) {lean="none: this library has only a rank function that goes up by 1 along covers, not the condition on the maximal chains"}
En küçük elemanı $\hat{0}$ olan sonlu bir $P$ kısmi sıralı kümesinin her maksimal zincirinin uzunluğu $n$ ise $P$, $n$ rankında **dereceli**dir (graded). Rank fonksiyonu $\rho$, her $t \in P$ için $[\hat{0}, t]$ aralığının bir maksimal zincirinin uzunluğunu verir.
:::

Rank fonksiyonu iyi tanımlıdır. $t \in P$ olsun ve $u \ge t$ elemanlarının bir $D$ maksimal zincirini sabitleyin. $[\hat{0}, t]$'nin bir maksimal zincirini $D$ izlerse bu, $P$'nin bir maksimal zinciri olur. Bu yüzden uzunluğu $n$ eksi $D$'nin uzunluğudur ve bu, $[\hat{0}, t]$'nin her zinciri için aynıdır. Aynı akıl yürütme, $t$, $s$'yi her örttüğünde $\rho(t) = \rho(s) + 1$ olduğunu ve $\rho(\hat{0}) = 0$ olduğunu verir. Böylece bir elemanın rankını Hasse diyagramında, yukarı çıkan herhangi bir yol boyunca $\hat{0}$'ın kaç adım üstünde olduğu olarak okursunuz.

Sonraki kısımdaki dört kısmi sıralı kümenin hepsi derecelidir. $[n]$'nin alt kümelerinin rankı $\rho(S) = \lvert S \rvert$'dir. $n$'nin bölenlerinde $d$'nin rankı, $d$'nin tekrarlı sayılan asal çarpanlarının sayısıdır, böylece $\rho(12) = 3$ olur. $\mathbb{F}_p^n$'nin alt uzaylarının rankı boyutlarıdır ve $[n]$'nin $k$ bloklu bir küme bölüntüsünün rankı $n - k$'dir.

## Çarpımlar

$P$ ve $Q$ kısmi sıralı kümeler olsun. Çarpımları $P \times Q$, $s \in P$ ve $s' \in Q$ olan $(s, s')$ ikililerinin kümesidir. $P$'de $s \le t$ ve $Q$'da $s' \le t'$ olduğunda $(s, s') \le (t, t')$ olacak biçimde sıralanır. Bu bir kısmi sıralamadır ve $[(s, s'), (t, t')]$ aralığı $[s, t] \times [s', t']$ çarpımıdır. Dolayısıyla iki yerel sonlu kısmi sıralı kümenin çarpımı yerel sonludur. İkiden fazla kısmi sıralı kümenin çarpımı da aynı biçimde tanımlanır.

$C_k$, olağan sıralamalı $\{0, 1, \dots, k\}$ zincirini göstersin. $C_k \times C_m$ çarpımı $(k + 1)(m + 1)$ noktalı bir ızgaradır. Sonraki kısımdaki kafeslerden ikisi zincirlerin çarpımıdır.

::: example ex:mob-divisors-product (Zincirlerin çarpımı olarak bölenler)
$n = p_1^{a_1} \cdots p_r^{a_r}$ olsun; burada $p_i$ farklı asallardır. $n$'nin her böleni, $0 \le e_i \le a_i$ olmak üzere $d = p_1^{e_1} \cdots p_r^{e_r}$ biçimindedir ve $d \mid d'$ bağıntısı ancak ve ancak $d$'nin her üssü $d'$'nün aynı asaldaki üssünden büyük değilse sağlanır. Yani $d \mapsto (e_1, \dots, e_r)$, $n$'nin bölenlerinin $C_{a_1} \times \dots \times C_{a_r}$ üzerine bir izomorfizmadır. $n = 36$ için bu, @fig:mob-chains içindeki $C_2 \times C_2$ ızgarasıdır. Aynı biçimde, $[n]$'nin bir $S$ alt kümesi, elemanlarını işaretleyen $n$ tane sıfır ve birden oluşan vektördür ve $[n]$'nin alt kümeleri $C_1$'in $n$ kopyasının çarpımını oluşturur.
:::

::: check chk:mob-posets
1. 360'ın bölenlerindeki bir maksimal zincirin uzunluğunu ve bu zincirlerin sayısını bulun.
2. 30'un bölenlerinde büyüklüğü 3 olan bir antizincir bulun ve büyüklüğü 4 olan hiçbirinin bulunmadığını gösterin.
3. Bölünebilme ile sıralanmış pozitif tam sayıların $[2, 24]$ aralığını listeleyin ve Hasse diyagramını çizin.
:::
