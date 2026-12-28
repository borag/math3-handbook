---
title: Çözümler
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/solutions.md
source_hash: "1caa66a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:schz-opening
1. $168 = 8 \cdot 3 \cdot 7$'dir. Demek ki $d$, 8, 3 ve 7 sayılarından bazılarının çarpımıdır: 1, 3, 7, 8, 21, 24, 56 ya da 168'dir.
2. İndeksler 5 ve 3'tür. @lem:schz-coprime-index lemmasının 2. maddesi gereğince $HK = G$ olur ve $H \cap K$'nin indeksi 15'tir, dolayısıyla mertebesi 4'tür.
3. Bir $x \in N$ elemanı $x^{|N|} = 1$ eşitliğini sağlar. Tersine $x^{|N|} = 1$ olsun. O zaman $\langle x \rangle$'in mertebesi $|N|$'yi böler ve @lem:schz-coprime-index lemmasının 3. maddesi $x \in N$ verir.
:::

::: answer chk:schz-abelian
1. $0, 0, 3$'ün $\mathbb{Z}/7$'deki ortalaması $3/3 = 1$'dir. Tümleyen, 1'in sabitleyenidir. $x$, $2x + 6$ ve $4x + 4$'ten oluşur.
2. Burada $m = 2$'dir ve $n \mapsto n^m$ dönüşümü $N$'nin iki elemanını da 0'a gönderir. Demek ki birebir örten değildir. $T = \{0, 1\}$ için $d(1 + T, T) = 2$ elde ederiz ve hiçbir $n \in N$ bunu düzeltmez.
3. Bir tümleyen, mertebesi 2 olan ve $N$'den farklı bir alt gruptur. Bunlardan iki tane vardır. Grup değişmelidir, dolayısıyla her biri yalnızca kendisinin eşleniğidir. Demek ki iki sınıfa ayrılırlar.
:::

::: answer chk:schz-theorem
1. Üç yerde. @lem:schz-coprime-index gereğince mertebesi $m$ olan bir alt grup bir tümleyendir, dolayısıyla mertebelere bakmak yeter. Tümevarım, $|N \cap M|$ ve $|N/Z|$'nin $m$ ile aralarında asal olmasını gerektirir; bunlar $|N|$'yi böldüğü için bu sağlanır. Durum 2'deki @thm:schz-abelian ise $|Z|$ ile $m$'nin aralarında asal olmasını gerektirir.
2. Mertebesi 4 olan bir alt grup $N$'nin bir tümleyenidir ve bunların hepsi $N$'nin elemanlarıyla eşleniktir. Demek ki sayıları 9'u böler: 1, 3 ya da 9'dur. Üçü de ortaya çıkar. Örnekler $\mathbb{Z}/36$, $S_3 \times \mathbb{Z}/3 \times \mathbb{Z}/2$ grubu ve $\mathbb{Z}/4$'ün bir üretecinin $x \mapsto -x$ ile etki ettiği $(\mathbb{Z}/3)^2 \rtimes \mathbb{Z}/4$'tür.
3. $G = NH$ olduğundan $H$'nin her eşleniği $n \in N$ olmak üzere $nHn^{-1}$ biçimindedir. Demek ki sayı $|N : N_N(H)|$'dir. $n \in N_N(H)$ ve $h \in H$ için $[n, h]$ komütatörü hem $N$'de hem $H$'dedir, dolayısıyla 1'dir. Böylece $N_N(H) = C_N(H)$ olur.
:::

::: answer chk:schz-coprime
1. @thm:schz-coprime-action teoreminin 1. maddesi gereğince $A$-değişmez bir Sylow $p$-alt grubu vardır ve $C_G(A) = 1$ bunların hepsini geçişli olarak permüte eder. Demek ki yalnızca bir tane vardır.
2. $[G, A]$ grubu $4 - 1 = 3$'ün katlarından oluşur, dolayısıyla $[G, A] = \{0, 3, 6, 9, 12\}$'dir. Bir $x$ elemanı $3x = 0$ ise sabit kalır, dolayısıyla $C_G(A) = \{0, 5, 10\}$'dur. Grup bu ikisinin çarpımıdır.
3. Varsayım, $A$'nın $[G, A]$'nın her elemanını sabit bıraktığını söyler. $A$, $G/[G, A]$'nın her elemanını ise her zaman sabit bırakır. Demek ki @cor:schz-trivial-series, $1 \le [G, A] \le G$'ye uygulanır.
:::

::: answer chk:schz-hall
1. Sayılar 1, 1 ve 4'tür. $\{2, 3\}$ için Hall alt grubu $A_4$'tür. $\{2, 5\}$ için $V_4 \times \mathbb{Z}/5$'tir; $\{3, 5\}$ için ise $A_4$'ün bir Sylow 3-alt grubunun $\mathbb{Z}/5$ ile dört çarpımı vardır.
2. $H$ grubu $N_G(H)$'nin normal bir Hall $\pi$-alt grubudur. @lem:schz-coprime-index lemmasının 3. maddesi gereğince $N_G(H)$'nin mertebesi $|H|$ olan her alt grubunu içerir. $g$, $N_G(H)$'yi normalliyorsa $gHg^{-1}$ böyle bir alt gruptur, dolayısıyla $gHg^{-1} = H$ ve $g \in N_G(H)$ olur.
3. Daha büyük bir $L$ $\{2, 3\}$-alt grubunun mertebesi 12'yi böler, dolayısıyla $|L| = 12$'dir ve $U$'nun $L$'deki indeksi 2'dir. Demek ki $U$, $L$'de normaldir ve mertebesi 3 olan tek alt grubu $\langle (1\ 2\ 3) \rangle$ da $L$'de normaldir. Ama $A_5$'in mertebesi 3 olan on alt grubu vardır ve bunlar eşleniktir. Demek ki bunlardan birinin normalleyeninin mertebesi 6'dır.
:::

::: answer chk:schz-converse
1. İspat, @lem:schz-three-subgroups için indeksleri ikişer ikişer aralarında asal olan üç tümleyen alır. $k = 2$ için yalnızca iki tane vardır. $A_4$ ve $D_5$ ile $A_5$ grubu, ikisinin yetmediğini gösterir.
2. İndeksler 25, 9 ve 4'tür. Demek ki grubun bir 5-tümleyeni, bir 3-tümleyeni ve bir 2-tümleyeni vardır. @thm:schz-converse gereğince çözülebilirdir.
3. Bir noktanın $S_4$ sabitleyeninin indeksi 5'tir, dolayısıyla bir 5-tümleyenidir. $S_5$ grubu çözülebilir değildir, dolayısıyla bir tümleyen eksik olmak zorundadır. Bir 2-tümleyeninin mertebesi 15 olurdu ve @ex:schz-no-fifteen gereğince böylesi yoktur: $S_5$'te mertebesi tek sayı olan bir grup $A_5$'in içindedir. Bir 3-tümleyeninin mertebesi 40 olurdu. $A_5$ ile mertebesi 20 ya da 40 olan bir alt grupta kesişirdi ve $A_5$'te ikisi de yoktur. Demek ki asallar 2 ve 3'tür.
:::

::: answer chk:schz-systems
1. 2-tümleyenleri dört Sylow 3-alt grubu, 3-tümleyenleri üç Sylow 2-alt grubudur. Demek ki $4 \cdot 3 = 12$ sistem vardır. Böyle herhangi iki alt grup için $P_2P_3 = P_3P_2$ olur, çünkü $|P_2P_3| = 24$'tür.
2. Bunlar 15 Sylow 2-alt grubudur. $P = \langle t \rangle \times \langle s \rangle$ için normalleyen, $\langle t \rangle$'nin $S_3$'teki ve $\langle s \rangle$'nin $D_5$'teki normalleyenlerinin çarpımıdır, dolayısıyla $P$'dir. @thm:schz-carter gereğince başkası yoktur.
3. $g \in N_G(H)$ olsun. O zaman $C$ ve $gCg^{-1}$, $H$'nin içindedir ve ikisi de $H$'nin Carter alt grubudur. Demek ki $gCg^{-1} = hCh^{-1}$ olan bir $h \in H$ vardır. Böylece $h^{-1}g \in N_G(C) = C \le H$ ve $g \in H$ olur.
:::

::: answer chk:schz-supersolvable
1. $Z = \{1, -1\}$ olmak üzere $1 < Z < Q_8 < \mathrm{SL}_2(3)$ bir baş seridir. Mertebesi 3 olan bir eleman, $Q_8$'in mertebesi 4 olan üç alt grubunu bir devirle permüte eder, dolayısıyla $Z$ ile $Q_8$ arasında bir normal alt grup yoktur. $Q_8/Z$ çarpanının mertebesi 4'tür, dolayısıyla grup süperçözülebilir değildir.
2. Sylow $q$-alt grubu normaldir, çünkü sayısı $p < q$'yu böler ve $q$ modülünde 1'dir. $1 < \mathbb{Z}/q < G$ serisinin çarpanları devirlidir.
3. @thm:schz-huppert gereğince her maksimal alt grubun indeksi asaldır. İspatının Adım 1'i gereğince $P$ Sylow $p$-alt grubu $G$'de normaldir. $N \le P$, $G$'nin bir minimal normal alt grubu olsun. @prop:schz-chief-prime gereğince mertebesi bir asaldır, dolayısıyla $p$'dir.
:::

::: answer chk:schz-computing
1. Bölüm grubu $\langle x \mid x^2 \rangle$'dir. $\mathbb{Z}/4$'te $g = 1$ alın. O zaman $g + g = 2$, 1 vektörüdür ve denklem $\mathbb{F}_2$'de $2v + 1 = 0$'dır; çözümü yoktur. $\mathbb{Z}/2 \times \mathbb{Z}/2$'de $g = (0, 1)$ alın. Denklem $2v = 0$'dır ve iki $v$ de çözümdür.
2. $g_1^2 = 1$ olduğundan @eq:schz-linear-rules gereğince $(v_1g_1)^2 = v_1 + g_1 \cdot v_1$ olur. Bu, ancak ve ancak $g_1$, $v_1$'i sabit bırakıyorsa 0'dır. Demek ki $v_1$, 1 ya da $(1\ 2)(3\ 4)$'tür.
3. Bir baş serinin mertebesi 3 olan bir, mertebesi 5 olan bir ve mertebesi 2 olan iki çarpanı vardır. Yalnızca mertebesi 3 olan çarpanda asal, $\pi$'de değildir. O adımda $K$'nin mertebesi 60'tan 20'ye iner.
:::

## Alıştırmalar

::: solution exr:schz-dihedral-hall
Mertebe olan 30, üç farklı asalın çarpımıdır. Demek ki her $d$ böleni $30/d$ ile aralarında asaldır ve her alt grup bir Hall alt grubudur. Grup çözülebilirdir, dolayısıyla her $\pi$ için Hall $\pi$-alt grupları tek bir sınıf oluşturur. $r$, mertebesi 15 olan bir dönme ve $s$ bir yansıma olsun. 2 asalı olmadan Hall alt grupları, $e \in \{1, 3, 5, 15\}$ mertebeli $\langle r^{15/e} \rangle$ alt gruplarıdır; her $e$ için bir tane vardır. 2 asalı ile bunlar, mertebesi $2e$ olan $\langle r^{15/e}, r^is \rangle$ gruplarıdır. Bu grup, $15/e$ modülünde $j \equiv i$ olan $e$ tane $r^js$ yansımasını içerir. Demek ki bunlardan $15/e$ tane vardır:

| $\pi$ | $\varnothing$ | 3 | 5 | 3, 5 | 2 | 2, 3 | 2, 5 | 2, 3, 5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mertebe | 1 | 3 | 5 | 15 | 2 | 6 | 10 | 30 |
| sayı | 1 | 1 | 1 | 1 | 15 | 5 | 3 | 1 |

Hepsi birlikte 28 alt grup eder.
:::

::: solution exr:schz-order-fifteen
Sylow 5-alt gruplarının sayısı 3'ü böler ve 5 modülünde 1'dir, dolayısıyla 1'dir. Sylow 3-alt gruplarının sayısı 5'i böler ve 3 modülünde 1'dir, dolayısıyla o da 1'dir. Mertebeleri 3 ve 5 olan iki normal alt grup 1'de kesişir, dolayısıyla birbiriyle değişmelidir. Mertebesi 3 olan bir elemanla mertebesi 5 olan bir elemanın çarpımının mertebesi 15'tir.

Bir permütasyonun mertebesi, devirlerinin uzunluklarının en küçük ortak katıdır. 15 mertebesi için ya uzunluğu 15 olan bir devir vardır ya da uzunlukları 3'ün ve 5'in katları olan devirler vardır. İkinci durumda en az $3 + 5 = 8$ nokta vardır. Demek ki $S_7$'nin ve onun $A_5$ alt grubunun mertebesi 15 olan bir alt grubu yoktur, $S_8$'in ise vardır. En küçük $n$, 8'dir.
:::

::: solution exr:schz-dihedral-complement
$r$ dönmeleri üretsin ve $s$ bir yansıma olsun. Bir tümleyenin mertebesi 2'dir ve 1'den başka dönme içermez. Demek ki tümleyenler $n$ tane $\langle r^is \rangle$ grubudur. $srs^{-1} = r^{-1}$ olduğundan $r^k(r^is)r^{-k} = r^{i + 2k}s$ olur. $n$ tek sayı ise 2, $n$ modülünde tersinirdir, dolayısıyla $k = (j - i)/2$, $\langle r^is \rangle$'yi $\langle r^js \rangle$'ye götürür. $n$ çift sayı ise aynı formül, $i$'nin paritesinin değişmediğini gösterir. $s$ ile eşleme $r^{-i}s$ verir ve parite aynıdır. Demek ki her birinde $n/2$ tümleyen bulunan iki sınıf vardır. Bu durumda $n$, 2 indeksi ile aralarında asal değildir.
:::

::: solution exr:schz-chief-factors
$S_4$'ün normal alt grupları $1$, $V_4$, $A_4$ ve $S_4$'tür. Bunlar bir zincir oluşturur, dolayısıyla çarpanları $V_4$, $\mathbb{Z}/3$ ve $\mathbb{Z}/2$ olan tek bir baş seri vardır. Bir bileşim serisinde indeksi 2 olan üye $A_4$'tür. $A_4$'te indeksi asal olan tek normal alt grup $V_4$'tür. Sonra $V_4$'ün mertebesi 2 olan üç alt grubundan biri gelir. Demek ki üç bileşim serisi vardır.

$r$, $D_6$'da mertebesi 6 olan bir dönme olsun. Bir yansıma içeren bir normal alt grup, onun üç yansımadan oluşan sınıfını, dolayısıyla $r^2$'yi içerir. Bu, $\langle r^2, s \rangle$, $\langle r^2, rs \rangle$ ve $D_6$'yı verir. Öbürleri $1$, $\langle r^3 \rangle$, $\langle r^2 \rangle$ ve $\langle r \rangle$'dir. Demek ki minimal normal alt gruplar, mertebesi 2 olan $\langle r^3 \rangle$ ve mertebesi 3 olan $\langle r^2 \rangle$'dir. $\langle r^3 \rangle$'ün üstünde yalnızca $\langle r \rangle$ vardır. $\langle r^2 \rangle$'nin üstünde mertebesi 6 olan üç normal alt grup vardır. Demek ki $D_6$'nın dört baş serisi vardır. Çarpanlarının mertebeleri birincisi için 2, 3, 2 ve öbür üçü için 3, 2, 2'dir.
:::

::: solution exr:schz-normal-hall
$\alpha$, $G$'nin bir otomorfizması olsun. $\alpha(H)$ grubunun mertebesi $|H|$'dir. @lem:schz-coprime-index lemmasının 3. maddesi gereğince $H$'nin içindedir, dolayısıyla $\alpha(H) = H$ olur. Şimdi $H$, $N \trianglelefteq G$'nin normal bir Hall alt grubu olsun. $g \in G$ ile eşleme $N$'nin bir otomorfizmasıdır. Demek ki karakteristik $H$ alt grubunu kendisine gönderir.
:::

::: solution exr:schz-hall-normal
1. @thm:schz-hall gereğince $G$'nin bir $H$ Hall $\pi$-alt grubu vardır ve @lem:schz-hall-quotient gereğince $HN/N$, $G/N$'nin bir Hall $\pi$-alt grubudur. Öbürleri onun eşlenikleridir, dolayısıyla $gHg^{-1}N/N$ gruplarıdır. $L$, $N$'nin bir Hall $\pi$-alt grubu olsun. @thm:schz-hall gereğince $L$, $G$'nin bir $H$ Hall $\pi$-alt grubunun içindedir. Demek ki $L \le H \cap N$ olur ve iki grup da $N$'nin aynı mertebeli Hall $\pi$-alt gruplarıdır. Böylece $L = H \cap N$ olur.
2. Madde 1 gereğince, $G$'nin Hall $\pi$-alt gruplarından $G/N$'ninkilere ve $N$'ninkilere giden $H \mapsto HN/N$ ve $H \mapsto H \cap N$ dönüşümleri örtendir. Bunlar $G$ ile eşlemeyle uyumludur ve $G$ birinci küme üzerinde geçişlidir. Demek ki böyle bir dönüşümün bütün liflerinin büyüklüğü aynıdır ve görüntülerin sayısı $\nu(G)$'yi böler.
3. $H = \langle (1\ 2) \rangle$ ve $U = \langle (1\ 3) \rangle$ olsun. O zaman $H$, $S_3$'ün bir Hall 2-alt grubudur ve $H \cap U = 1$, $U$'nun bir Hall 2-alt grubu değildir.
:::

::: solution exr:schz-s5-hall
$120 = 8 \cdot 3 \cdot 5$'tir. Bir noktanın $S_4$ sabitleyeninin mertebesi 24 ve indeksi 5'tir, dolayısıyla $\{2, 3\}$ için bir Hall alt grubudur. $\{2, 5\}$ için bir $H$ Hall alt grubunun mertebesi 40 ve indeksi 3 olurdu. Üç yan kümesi üzerindeki etki bir $S_5 \to S_3$ homomorfizmasıdır ve görüntüsünün mertebesi 3'ün bir katıdır ve en çok 6'dır. Demek ki çekirdek, indeksi en az 3 ve en çok 6 olan bir normal alt gruptur. Ama $S_5$'in normal alt grupları, indeksleri 120, 2 ve 1 olan $1$, $A_5$ ve $S_5$'tir. $\{3, 5\}$ için bir Hall alt grubunun mertebesi 15 olurdu. @exr:schz-order-fifteen gereğince böyle bir alt grup yoktur.
:::

::: solution exr:schz-minimal-normal-solvable
Çözülebilir $G$ grubunun $N$ alt grubu çözülebilirdir, dolayısıyla $N'$ komütatör alt grubu $N$ değildir. $N'$, $N$'de karakteristiktir, dolayısıyla $G$'de normaldir. $N$ minimal olduğundan $N' = 1$ olur ve $N$ değişmelidir. $p$, $|N|$'yi bölen bir asal olsun. $x^p = 1$ olan $x \in N$ elemanları, değişmeli $N$ grubunun bir alt grubunu oluşturur. Bu alt grup $N$'de karakteristiktir ve Cauchy teoremi gereğince 1 değildir. Demek ki $N$'dir. Böylece $N$ değişmelidir ve her $x \in N$ için $x^p = 1$ olur.
:::

::: solution exr:schz-sylow-tower
$k$ üzerinde tümevarım kullanıyoruz. İspatın Adım 1'i gereğince $T_1$ Sylow $p_1$-alt grubu $G$'de normaldir. $G/T_1$'in maksimal alt grupları, $M$, $G$'nin bir maksimal alt grubu olmak üzere $M/T_1$ biçimindedir, dolayısıyla indeksleri asaldır. $|G/T_1|$'i bölen asallar $p_2, \dots, p_k$'dir. Demek ki tümevarımla $G/T_1$'in böyle bir serisi vardır ve bunun $G$'deki ters görüntüleri $1 < T_1$ serisini sürdürür.

$G$ süperçözülebilir olsun. @thm:schz-huppert gereğince maksimal alt gruplarının indeksi asaldır. $|G|$ tek sayı ise bütün elemanların mertebesi tek sayıdır. Değilse $p_k = 2$'dir, $T_{k-1}$'in mertebesi tek sayıdır ve $G/T_{k-1}$ bir 2-grubudur. Mertebesi tek sayı olan bir elemanın bu bölüm grubundaki görüntüsü aşikârdır, dolayısıyla eleman $T_{k-1}$'dedir. Demek ki $T_{k-1}$, mertebesi tek sayı olan elemanların kümesidir.

Son soru için $\mathbb{Z}/3$'ün bir $g$ üreteci $V = (\mathbb{Z}/5)^2$ üzerinde, $g^2 + g + 1 = 0$ ve $g^3 = 1$ eşitliklerini sağlayan $\begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$ matrisiyle etki etsin. $X^2 + X + 1$ polinomunun $\mathbb{F}_5$'te kökü yoktur: 0, 1, 2, 3, 4'teki değerleri 1, 3, 2, 3, 1'dir. Demek ki değişmez bir doğru yoktur ve $V$, $V \rtimes \mathbb{Z}/3$'ün bir minimal normal alt grubudur. Grubun mertebesi 75'tir ve $1 < V < G$ serisi vardır. Ama mertebesi 25 olan bir baş çarpanı vardır, dolayısıyla süperçözülebilir değildir.
:::

::: solution exr:schz-transitive-automorphisms
1'den farklı bütün elemanların mertebesi aynı $n$'dir. $p$, $n$'nin bir asal böleni ise $x^{n/p}$'nin mertebesi $p$'dir, dolayısıyla $n = p$ olur. Cauchy teoremi gereğince başka hiçbir asal $|G|$'yi bölmez ve $G$ bir $p$-grubudur. Merkezi karakteristiktir ve 1'den farklı bir eleman içerir. Otomorfizmalar bu elemanı bütün öbür elemanlara taşır, dolayısıyla $Z(G) = G$ olur. Böylece $G$ değişmelidir ve her $x$ için $x^p = 1$ olur.

Tersine, elemanter değişmeli bir $p$-grubu $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. 0'dan farklı iki $x, y$ vektörünün her biri bir tabana genişletilebilir. Bir tabanı öbürüne götüren doğrusal dönüşüm, $x \mapsto y$ olan bir otomorfizmadır.
:::

::: solution exr:schz-commutator-group
1. $x, g \in G$ ve $a \in A$ için @lem:pgrp-commutator-rules içindeki kural $G \rtimes A$'da $[xg, a] = x[g, a]x^{-1}\,[x, a]$ olur. Demek ki $x[g, a]x^{-1} = [xg, a]\,[x, a]^{-1} \in [G, A]$ olur ve $[G, A]$ normaldir. $b \in A$ için $b([g, a]) = [b(g), bab^{-1}]$ olur, dolayısıyla $A$-değişmezdir. $[g, a] = g\,a(g)^{-1}$ olduğundan $A$ grubu $G/N$'nin her elemanını ancak ve ancak bütün $[g, a]$'lar $N$'de ise, yani ancak ve ancak $[G, A] \le N$ ise sabit bırakır.
2. Burada $a(g) = aga^{-1}$'dir ve $g\,a(g)^{-1} = gag^{-1}a^{-1}$ alışılmış komütatördür. Demek ki $[G, A] = G'$ olur.
3. $A = \mathbb{Z}/2$, $\mathbb{Z}/4$ üzerinde $x \mapsto -x$ ile etki etsin. O zaman $[G, A]$, $x - (-x) = 2x$ elemanlarından oluşur, dolayısıyla $\{0, 2\}$'dir. $A$ grubu iki elemanı da sabit bırakır, dolayısıyla $[[G, A], A] = 1$ olur.
:::

::: solution exr:schz-self-centralizing
$g \in G$ ve $x \in N$ olsun. Hem $x$ hem $gxg^{-1}$, $N$'dedir, dolayısıyla $\alpha$ onları sabit bırakır. Böylece $\alpha(g)\,x\,\alpha(g)^{-1} = \alpha(gxg^{-1}) = gxg^{-1}$ olur. Demek ki $g^{-1}\alpha(g)$, her $x \in N$ için $x$ ile değişmelidir ve $C_G(N) \le N$'nin içindedir. Bu, $\alpha(g) \in gN$ demektir, dolayısıyla $\alpha$, $G/N$'nin her elemanını sabit bırakır. $N$'nin her elemanını da sabit bırakır. $\langle \alpha \rangle$ grubu $G$ üzerinde aralarında asal bir etkiyle etki eder ve $1 \le N \le G$ ile @cor:schz-trivial-series $\alpha = 1$ verir.

$D_4$'te $N = \langle r \rangle$ dönmeler olsun. O zaman $C_G(N) = N$'dir. $r$ ile eşleme $N$'nin bütün elemanlarını sabit bırakır ve $s$'yi $rsr^{-1} = r^2s$'ye gönderir. Demek ki aşikâr değildir. Mertebesi 2'dir ve bu, 8 ile aralarında asal değildir.
:::

::: solution exr:schz-supersolvable-closure
$1 = G_0 \le \dots \le G_n = G$, $G$'nin normal alt gruplarından oluşan ve çarpanları devirli olan bir seri olsun.

*Alt gruplar.* $H \le G$ için $H \cap G_i$ grupları $H$'de normaldir. $(H \cap G_i)/(H \cap G_{i-1})$ bölüm grubu, $G_i/G_{i-1}$'in bir alt grubuna izomorftur, dolayısıyla devirlidir.

*Bölüm grupları.* $N \trianglelefteq G$ için $G_iN/N$ grupları $G/N$'de normaldir. $G_iN/G_{i-1}N$ bölüm grubu $G_i/G_{i-1}$'in bir görüntüsüdür, dolayısıyla devirlidir.

*Çarpımlar.* $H_0 \le \dots \le H_m = H$, $H$'nin böyle bir serisi olsun. O zaman $G_i \times 1$ grupları ve ardından gelen $G \times H_j$ grupları, $G \times H$'nin böyle bir serisini oluşturur.

*Genişlemeler.* $N$ devirli ve normal, $G/N$ süperçözülebilir olsun. O zaman $G/N$'nin bir serisinin $G$'deki ters görüntüleri, 1 ile birlikte, $G$'nin çarpanları devirli olan bir serisini oluşturur.

$N$ yalnızca süperçözülebilir ise ifade yanlıştır. $A_4$ grubunun, $A_4/V_4 \cong \mathbb{Z}/3$ olan $V_4$ normal alt grubu vardır. İkisi de değişmelidir, ama $A_4$ süperçözülebilir değildir.
:::

::: solution exr:schz-hall-number
$|G|$ üzerinde tümevarım kullanıyoruz. $\nu(G)$, Hall $\pi$-alt gruplarının sayısı olsun. $M$, $G$'nin bir minimal normal alt grubu olsun. $M$, bir $r$ asalı için elemanter değişmeli bir $r$-grubudur. @exr:schz-hall-normal alıştırmasındaki gibi, $H \mapsto HM/M$ dönüşümü $G/M$'nin Hall $\pi$-alt gruplarının üzerine örtendir ve bütün liflerinin büyüklüğü aynı $f$'dir. Demek ki $\nu(G) = f\,\nu(G/M)$ olur. İfade, tümevarımla $\nu(G/M)$ için geçerlidir ve geriye $f$'ye bakmak kalır. $HM/M$'nin lifi, $HM$'nin Hall $\pi$-alt gruplarından oluşur.

$r \in \pi$ ise $HM = H$ ve $f = 1$ olur. $r \notin \pi$ olsun. O zaman lif, $M$'nin $HM$'deki tümleyenlerinden oluşur. Bunlar $M$'nin elemanlarıyla eşleniktir ve @chk:schz-theorem içindeki 3. soru gereğince $f = |M : C_M(H)|$ olur. $H$ grubu $M$ üzerinde aralarında asal bir etkiyle etki eder. @cor:schz-abelian-split gereğince $M = [M, H] \times C_M(H)$, dolayısıyla $f = |[M, H]|$ olur.

Maschke teoremi, @thm:msk-maschke, gereğince $\mathbb{F}_r[H]$-modülü $[M, H]$, indirgenemez $W$ modüllerinin bir direkt toplamıdır. Bunların her birinde $H$'nin en az bir elemanı birim dönüşüm değildir, çünkü $C_M(H)$, $[M, H]$ ile yalnızca 1'de kesişir. $|W|$'nin, $\pi$'deki bir asal modülünde 1 olduğunu gösteriyoruz. $\bar{H} = H/C_H(W)$ grubu çözülebilirdir ve 1 değildir. Demek ki bir $Q$ minimal normal alt grubu vardır ve bu, $p \in \pi$ olan bir $p$-grubudur. $Q$ normal olduğundan $\bar{H}$, $C_W(Q)$ uzayını kendisine gönderir. Bu uzay $W$ değildir, çünkü $Q \ne 1$ sadık olarak etki eder. Demek ki 0'dır. @prop:act-fixed-points-mod-p gereğince $p$ modülünde $|W| \equiv |C_W(Q)| = 1$ olur. $f$ sayısı, $|W|$ asal kuvvetlerinin çarpımıdır.
:::

::: solution exr:schz-order-sixty
$P$, normal Sylow 5-alt grubu olsun. $\bar{G} = G/P$ grubunun mertebesi 12'dir. Sylow 3-alt gruplarının sayısı 1 ya da 4'tür. Bu sayı 4 ise $\bar{G}$'nin mertebesi 3 olan $4 \cdot 2 = 8$ elemanı vardır. Öbür dört eleman tek Sylow 2-alt grubunu oluşturmak zorundadır. Demek ki $\bar{G}$'nin normal bir $S$ Sylow alt grubu vardır. Hem $S$'nin hem $\bar{G}/S$'nin mertebesi asal kuvvettir, dolayısıyla çözülebilirler. @thm:solv-closure gereğince $\bar{G}$ çözülebilirdir; $P$ devirli olduğundan $G$ de öyledir.

Mertebesi 15 olan bir alt grup, $\pi = \{3, 5\}$ ile @lem:schz-hall-quotient gereğince $P$ normal alt grubunu içerir. Demek ki bu alt gruplar $\bar{G}$'nin mertebesi 3 olan alt gruplarına karşılık gelir ve bunlardan 1 ya da 4 tane vardır. İkisi de ortaya çıkar: $S_3 \times D_5$ için 1 ve $A_4 \times \mathbb{Z}/5$ için 4.
:::

::: solution exr:schz-permuting
$I$ bir indeks kümesi olsun. $|I|$ üzerinde tümevarımla, $i \in I$ olan $P_i$'lerin $P_I$ çarpımının, mertebesi $|P_i|$'lerin çarpımı olan bir alt grup olduğunu gösteriyoruz. $|I| = 1$ için bu açıktır. $I = J \cup \{j\}$ olsun. $P_J$'nin her $P_i$ çarpanı için $P_iP_j = P_jP_i$, dolayısıyla $P_JP_j = P_jP_J$ olur. Böylece $P_JP_j$ bir alt gruptur. @lem:schz-coprime-index gereğince mertebesi $|P_J|\,|P_j|$'dir. Şimdi $I$ olarak $i$ dışındaki bütün indeksleri alın. O zaman $P_I$'nın mertebesi $|G|/|P_i|$'dir. Demek ki $G$'nin her asal için bir tümleyeni vardır ve @thm:schz-converse gereğince çözülebilirdir.

$A_5$'te böyle iki alt grubun çarpımının mertebesi 12, 15 ya da 20'dir. 15 ve 20 mertebeleri ortaya çıkmaz. 2 ve 3 asalları için $A_4$ alt grubu, $V_4$ ile kendisinin mertebesi 3 olan herhangi bir alt grubunun çarpımıdır. Demek ki tek çift 2 ve 3'tür.
:::

::: solution exr:schz-nilpotent-numbers
1. $q$ asalı $n$'yi ve $p^k - 1$'i bölsün; burada $p^k > 1$, $n$'yi böler. O zaman $q \ne p$'dir ve $p^kq$, $n$'yi böler. $\mathrm{GL}_k(p)$'nin mertebesi $\prod_{i=0}^{k-1}(p^k - p^i)$'dir ve $i = 0$ için çarpan $p^k - 1$'dir. Cauchy teoremi gereğince $\mathrm{GL}_k(p)$, mertebesi $q$ olan bir eleman içerir. Demek ki $\mathbb{Z}/q$, $(\mathbb{Z}/p)^k$ üzerinde aşikâr olmayan bir biçimde etki eder. $m = n/(p^kq)$ olmak üzere $\bigl((\mathbb{Z}/p)^k \rtimes \mathbb{Z}/q\bigr) \times \mathbb{Z}/m$ grubunun mertebesi $n$'dir. Bu grubun, aralarında asal $p$ ve $q$ mertebeli olup birbiriyle değişmeli olmayan elemanları vardır. Demek ki @cor:solv-coprime-commute gereğince nilpotent değildir ve $n$ bir nilpotent sayı değildir.
2. 1'i sayarsak 1000'den küçük 386 nilpotent sayı vardır. 1 sayısı ile asal kuvvetler bunların 194'ünü oluşturur, dolayısıyla geri kalan 192 sayı ne 1'dir ne de asal kuvvettir. Bu sayılar 15, 33, 35, 45, 51, 65, 69, 77 ile başlar. Çift olan bir nilpotent sayının tek sayı olan bir $p$ asal böleni yoktur, çünkü 2, $p - 1$'i böler. Demek ki çift olanlar 2'nin kuvvetleridir. Sayılar [@oeisa056867] içindeki listeyle uyuşur.
3. Nilpotent bir grup, Sylow alt gruplarının çarpımıdır. $n$ bir nilpotent sayıysa ve hiçbir $p$ asalı için $p^3$'ün bir katı değilse bunların mertebeleri $p$ ya da $p^2$'dir. Demek ki değişmelidirler ve mertebesi $n$ olan her grup değişmelidir. $p^3$, $n$'yi bölüyorsa mertebesi $p^3$ olan değişmeli olmayan bir grup vardır ve bunun devirli bir grupla çarpımının mertebesi $n$ olur. Demek ki bir asalın üçüncü kuvvetine bölünmeyen nilpotent sayılar gerekir. 1000'den küçük 365 tane böyle sayı vardır. Asal kuvvet olmayan ve bunların arasında yer almayan en küçük nilpotent sayı $135 = 27 \cdot 5$'tir.

Program bir sayı için bu testi kullanır. `Primes(n)` çağrısı, $n$'yi bölen asalların `ps` listesini verir.

```go file=examples/A15/hall/hall.go region=nilpotent
for _, p := range ps {
    for q := p; n%q == 0; q *= p {
        for _, r := range ps {
            if (q-1)%r == 0 {
                return false
            }
        }
    }
}
return true
```
:::

::: solution exr:schz-lean-complement
4 mertebesi ile 3 indeksi aralarında asaldır. Demek ki Mathlib'deki teorem bir $H$ tümleyeni verir. $G$'nin mertebesi hem $4\,|H|$ hem de $4 \cdot 3$'tür, dolayısıyla $|H| = 3$ olur.

```lean
import Mathlib

theorem exists_subgroup_of_card_three {G : Type*} [Group G]
    (N : Subgroup G) [N.Normal] (h4 : Nat.card N = 4) (h3 : N.index = 3) :
    ∃ H : Subgroup G, Nat.card H = 3 ∧ N ⊓ H = ⊥ ∧ N ⊔ H = ⊤ := by
  have hc : Nat.Coprime (Nat.card N) N.index := by
    rw [h4, h3]
    norm_num
  -- the Schur-Zassenhaus theorem gives a complement H of N
  obtain ⟨H, hH⟩ := Subgroup.exists_right_complement'_of_coprime hc
  refine ⟨H, ?_, hH.disjoint.eq_bot, hH.sup_eq_top⟩
  -- both |N| |H| and |N| |G : N| are the order of G
  have h1 := hH.card_mul_card
  have h2 := N.card_mul_index
  rw [h4] at h1 h2
  rw [h3] at h2
  omega
```
:::
