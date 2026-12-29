---
title: Alıştırmalar
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/exercises.md
source_hash: "b965867e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:schz-dihedral-hall {level=1}
$D_{15}$'in her asallar kümesi için Hall alt gruplarını bulun ve sayın. $D_{15}$'in her alt grubunun bir Hall alt grubu olduğunu gösterin. $D_{15}$'in kaç alt grubu vardır?
:::

::: exercise exr:schz-order-fifteen {level=1}
Mertebesi 15 olan her grubun devirli olduğunu gösterin. Buradan, $A_5$'in mertebesi 15 olan bir alt grubu olmadığı sonucunu yeniden çıkarın. $S_n$'nin mertebesi 15 olan bir alt grubu olacak biçimdeki en küçük $n$ kaçtır?
:::

::: exercise exr:schz-dihedral-complement {level=1}
$n \ge 3$ tek sayı olsun. $D_n$'deki dönmeler grubunun bütün tümleyenlerini bulun ve bunların eşlenik olduğunu doğrudan bir hesapla gösterin. $n$ çift sayı iken ne değişir?
:::

::: exercise exr:schz-chief-factors {level=1}
$S_4$'ün tam olarak bir ana serisi olduğunu gösterin ve çarpanlarını bulun. $S_4$'ün kaç bileşim serisi vardır? Sonra mertebesi 12 olan $D_6$ grubunun bütün ana serilerini bulun.
:::

::: exercise exr:schz-normal-hall {level=2}
$H$, sonlu bir $G$ grubunun normal bir Hall alt grubu olsun. $H$'nin $G$'de karakteristik olduğunu gösterin. Şu sonucu çıkarın: $N \trianglelefteq G$ ve $H$, $N$'nin normal bir Hall alt grubu ise $H \trianglelefteq G$ olur.
:::

::: exercise exr:schz-hall-normal {level=2}
$G$, bir $N$ normal alt grubu olan sonlu bir çözülebilir grup olsun. $G$'nin Hall $\pi$-alt gruplarının sayısı için $\nu(G)$ yazın.

1. $G$'nin bir $H$ Hall $\pi$-alt grubu olmak üzere, $G/N$'nin her Hall $\pi$-alt grubunun $HN/N$ biçiminde, $N$'nin her Hall $\pi$-alt grubunun $H \cap N$ biçiminde olduğunu gösterin.
2. $\nu(G/N)$ ve $\nu(N)$'nin $\nu(G)$'yi böldüğünü gösterin.
3. $S_3$'ün, $H \cap U$ aynı asallar için $U$'nun bir Hall alt grubu olmayacak biçimde bir $U$ alt grubunu ve bir $H$ Hall alt grubunu bulun.
:::

::: exercise exr:schz-s5-hall {level=2}
$S_5$'in $\{2, 3\}$ için bir Hall alt grubu olduğunu, ama $\{2, 5\}$ için de $\{3, 5\}$ için de Hall alt grubu olmadığını gösterin.
:::

::: exercise exr:schz-minimal-normal-solvable {level=2}
$N$, sonlu bir çözülebilir $G$ grubunun bir minimal normal alt grubu olsun. $N$'nin, bir $p$ asalı için elemanter değişmeli bir $p$-grubu olduğunu gösterin. $N$'nin komütatör alt grubunu kullanın ve @thm:prim-minimal-normal teoremini kullanmayın.
:::

::: exercise exr:schz-sylow-tower {level=2}
$G$, her maksimal alt grubunun indeksi asal olan sonlu bir grup ve $p_1 > p_2 > \dots > p_k$, $|G|$'yi bölen asallar olsun. @thm:schz-huppert teoreminin ispatındaki Adım 1, Sylow $p_1$-alt grubunun normal olduğunu gösterir. $T_i/T_{i-1}$, $G/T_{i-1}$'in bir Sylow $p_i$-alt grubu olacak biçimde $1 = T_0 < T_1 < \dots < T_k = G$ normal alt gruplarının var olduğunu gösterin. Süperçözülebilir bir grupta mertebesi tek sayı olan elemanların bir normal alt grup oluşturduğu sonucunu çıkarın. Sonra böyle bir serisi olan ama süperçözülebilir olmayan bir grup bulun.
:::

::: exercise exr:schz-transitive-automorphisms {level=2}
$G \ne 1$, 1'den farklı bütün $x, y \in G$ için $G$'nin $\alpha(x) = y$ olan bir $\alpha$ otomorfizması bulunan sonlu bir grup olsun. $G$'nin elemanter değişmeli bir $p$-grubu olduğunu gösterin. Bütün elemanter değişmeli $p$-gruplarının bu özelliği taşıdığını gösterin.
:::

::: exercise exr:schz-commutator-group {level=2}
$A$, sonlu bir $G$ grubu üzerinde otomorfizmalarla etki etsin. Mertebelerin aralarında asal olması gerekmez.

1. $[G, A]$'nın $G$'de normal olduğunu ve $A$'nın $G/N$'nin her elemanını sabit bıraktığı en küçük $A$-değişmez $N$ normal alt grubu olduğunu gösterin.
2. $A = G$ eşlemeyle etki ediyorsa $[G, A]$ nedir?
3. $[[G, A], A] = 1$ ve $[G, A] \ne 1$ olacak biçimde bir $G \ne 1$ grubu ve bunun bir $A$ otomorfizma grubunu bulun.
:::

::: exercise exr:schz-self-centralizing {level=2}
$N$, sonlu bir $G$ grubunun $C_G(N) \le N$ olan bir normal alt grubu olsun. $\alpha$, $G$'nin, mertebesi $|G|$ ile aralarında asal olan bir otomorfizması olsun ve her $x \in N$ için $\alpha(x) = x$ olsun. $\alpha = 1$ olduğunu gösterin. $D_4$'ün, mertebe üzerindeki varsayımın gerekli olduğunu gösteren bir otomorfizmasını bulun.
:::

::: exercise exr:schz-supersolvable-closure {level=2}
Süperçözülebilir grupların alt gruplarının, bölüm gruplarının ve direkt çarpımlarının süperçözülebilir olduğunu gösterin. Devirli bir $N$ normal alt grubu için $G/N$ süperçözülebilirse $G$'nin süperçözülebilir olduğunu gösterin. $N$ ve $G/N$'nin süperçözülebilir olması yeter mi?
:::

::: exercise exr:schz-hall-number {level=3 source=hall1928}
$G$ sonlu bir çözülebilir grup olsun. Hall $\pi$-alt gruplarının sayısının, her biri $\pi$'deki bir asal modülünde 1 olan asal kuvvetlerin bir çarpımı olduğunu gösterin. İpucu: bir $M$ minimal normal alt grubu için $G$'yi $G/M$ ile karşılaştırın. İki sayının oranı, $M$'nin bir alt gruptaki tümleyenlerinin sayısıdır.
:::

::: exercise exr:schz-order-sixty {level=2}
$|G| = 60$ olsun ve $G$'nin bir Sylow 5-alt grubu normal olsun. $G$'nin çözülebilir olduğunu Burnside teoremini kullanmadan gösterin. $G$'nin mertebesi 15 olan kaç alt grubu olabilir?
:::

::: exercise exr:schz-permuting {level=3}
$p_1, \dots, p_k$, $|G|$'yi bölen asallar olsun. $G$'nin her $i$ için bir $P_i$ Sylow $p_i$-alt grubu olduğunu ve bunların her $i$ ile $j$ için $P_iP_j = P_jP_i$ koşulunu sağladığını varsayın. $G$'nin çözülebilir olduğunu gösterin. $A_5$'in hangi asal çiftleri için $PQ = QP$ olan $P$ ve $Q$ Sylow alt grupları vardır?
:::

::: exercise exr:schz-nilpotent-numbers {level=4 source=pazderski1959 compute=true}
Mertebesi $n$ olan her grup nilpotentse $n$'ye bir *nilpotent sayı* deyin. Pazderski şu ölçütü ispatladı: $n$, ancak ve ancak $n$'yi bölen hiçbir $p^k > 1$ asal kuvveti için $n$'nin hiçbir asal böleni $p^k - 1$'i bölmüyorsa bir nilpotent sayıdır.

1. Koşulun gerekli olduğunu ispatlayın. İpucu: $p^k - 1$, $\mathrm{GL}_k(p)$'nin mertebesini böler.
2. 1000'den küçük bütün nilpotent sayıları bir programla bulun. Bunlardan kaç tane vardır ve kaçı asal kuvvet değildir? Hangi çift sayılar ortaya çıkar?
3. Bu sayıların hangileri için mertebesi $n$ olan her grup değişmelidir?
:::

::: exercise exr:schz-lean-complement {level=2 lean=true}
$N$, bir $G$ grubunun mertebesi 4 ve indeksi 3 olan bir normal alt grubu olsun. $G$'nin, mertebesi 3 olan, $N \cap H = 1$ koşulunu sağlayan ve $N$ ile birlikte $G$'yi üreten bir $H$ alt grubu olduğunu Lean'de ispatlayın. Mathlib'de Schur-Zassenhaus teoreminin varlık kısmı `Subgroup.exists_right_complement'_of_coprime` olarak vardır.
:::

## Konuşalım

- *Öğretin.* @fig:schz-averaging içindeki tabloyu çizin ve birine her sütunda bir dönüşüm seçtirin. Üç satırın ortalamasını hesaplayın ve ortaya çıkan tümleyeni gösterin. Hangi seçimler aynı tümleyeni verir?
- Tek bir asal söz konusu olduğunda her grubun bir Sylow alt grubu vardır. İki asal söz konusu olduğunda ise bir grupta bir Hall alt grubu eksik olabilir. $p$'nin yerine iki asallı bir küme koyarsanız Sylow teoreminin bir ispatı nerede bozulur?
- Tümleyenlerin eşlenikliği bütün durumlarda geçerlidir, ama bir durum tek mertebeli gruplar teoremini gerektirir. Teoremi çözülebilirlik varsayımıyla mı yoksa onsuz mu ifade ederdiniz? Bir okurun neyi bilmesi gerekir?
- Proje: @sec:schz-computing kısmının programı bir tümleyen bulur. Onu, bütün tümleyenleri listeleyecek ve eşleme altındaki sınıflara ayıracak biçimde genişletin. Küçük bir grubun hangi normal alt grubunun en çok tümleyen sınıfı vardır? Sınıfların büyüklüklerinin ortak yanı nedir?
