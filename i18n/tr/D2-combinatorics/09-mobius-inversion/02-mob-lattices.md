---
title: Kafesler
source: content/D2-combinatorics/09-mobius-inversion/02-mob-lattices.md
source_hash: "1870c4f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kümenin alt kümelerinde iki $S$ ve $T$ kümesinin ikisinin de üstünde kalan en küçük bir küme, yani birleşimleri, ve ikisinin de altında kalan en büyük bir küme, yani kesişimleri vardır. $n$ sayısının bölenlerinde bu rolleri en küçük ortak kat ve en büyük ortak bölen oynar. Bu kısımda bu özelliği taşıyan kısmi sıralı kümelere ad veriyoruz ve bölümün dört kafesiyle tanışıyoruz.

## Birleşim ve kesişim

::: definition def:mob-lattice (Kafes)
Her $s, t$ eleman çiftinin bir [[least-upper-bound|en küçük üst sınırı]] $s \vee t$, yani birleşimi (join), ve bir [[greatest-lower-bound|en büyük alt sınırı]] $s \wedge t$, yani kesişimi (meet), olan bir $L$ kısmi sıralı kümesine **kafes** (lattice) denir.
:::

::: lean def:mob-lattice
:::

F1'e göre bir en küçük üst sınır varsa tektir. Bu yüzden $s \vee t$ ve $s \wedge t$ iyi tanımlıdır. Tümevarımla $L$'nin boş olmayan her sonlu alt kümesinin bir birleşimi ve bir kesişimi vardır. Dolayısıyla sonlu bir kafesin bir en küçük elemanı $\hat{0}$ vardır: bütün elemanlarının kesişimidir. Bir de en büyük elemanı $\hat{1}$ vardır. Bir kafesin her aralığı yine aynı kesişim ve birleşim işlemleriyle bir kafestir.

$\hat{0}$ ve $\hat{1}$ içeren her kısmi sıralı kümenin kafes olduğu doğru değildir. $\hat{0}$'ın üstünde iki eleman $a, b$ alın. Hem $a$'yı hem $b$'yi örten iki eleman $c, d$ alın. $\hat{1}$ de $c$ ve $d$'nin üstünde olsun. O zaman $a$ ve $b$'nin $c$ ve $d$ olmak üzere iki üst sınırı vardır ve bunlar karşılaştırılamaz. Bu yüzden $a \vee b$ yoktur.

## Dört kafes

$S$ kümesinin alt kümeleri, kapsama ile sıralanınca **Boole kafesi** (Boolean lattice) $B_S$'yi oluşturur. Burada $T \vee U = T \cup U$ ve $T \wedge U = T \cap U$'dur. $B_{[n]}$ için $B_n$ yazarız. Bu kafesin $2^n$ elemanı vardır ve rankı $n$'dir. @fig:mob-boolean, $B_4$'ü çiziyor.

::: figure fig:mob-boolean {fig=d2-mob-boolean width=0.75}
$\{1, 2, 3, 4\}$ kümesinin alt kümelerinin Boole kafesi $B_4$. Boş küme en altta durur. Satırlarda büyüklüğü 0'dan 4'e kadar olan kümeler vardır ve sayıları $1, 4, 6, 4, 1$'dir. $[\{1\}, \{1, 2, 3\}]$ aralığı renklidir. Bu aralık bir karedir, yani $B_2$'nin bir kopyasıdır.
:::

Bir $n$ pozitif tam sayısının bölenleri, bölünebilme ile sıralanınca **bölen kafesi** (divisor lattice) $D_n$'yi oluşturur. Burada $a \vee b = \operatorname{lcm}(a, b)$ ve $a \wedge b = \gcd(a, b)$'dir. @ex:mob-divisors-product örneğinde görüldüğü gibi bu kafes, $n$'nin her asal çarpanı için bir tane olmak üzere zincirlerin çarpımıdır. @fig:mob-divisor, $60 = 2^2 \cdot 3 \cdot 5$ olan $D_{60}$'ı $C_2 \times C_1 \times C_1$ kutusu olarak çiziyor.

::: figure fig:mob-divisor {fig=d2-mob-divisor width=0.7}
Bir kutu olarak çizilmiş $D_{60}$ bölen kafesi. 2 ile, 3 ile ve 5 ile çarpan ayrıtların her birinin kendi rengi vardır ve üç yöne bakarlar. 12 bölen, üst üste duran iki küpün köşelerinde yer alır.
:::

$\mathbb{F}_p^n$ uzayının alt uzayları, kapsama ile sıralanınca $L_n(p)$ kafesini oluşturur. Burada $U \vee W = U + W$ ve $U \wedge W = U \cap W$'dir. Rank fonksiyonu boyuttur ve @thm:qan-subspace-count gereğince rankı $k$ olan $\binom{n}{k}_p$ eleman vardır. @fig:mob-subspace, Bölüm 4'teki Fano düzleminin 7 doğrusunu ve 7 düzlemini içeren $L_3(2)$'yi çiziyor.

::: figure fig:mob-subspace {fig=d2-mob-subspace width=1.0}
$\mathbb{F}_2^3$ uzayının alt uzaylarının $L_3(2)$ kafesi. Her doğru sıfırdan farklı vektörüyle, her düzlem de içerdiği üç sıfırdan farklı vektörle adlandırılmıştır. $\{001, 010, 011\}$ düzlemi ve onun içerdiği üç doğru renklidir. Her doğru 3 düzlemin içindedir ve her düzlem 3 doğru içerir.
:::

Dördüncü kafes, @fig:mob-opening içindeki kafestir.

::: definition def:mob-partition-lattice (Bölüntü kafesi)
$\sigma$ ve $\tau$, $[n]$ kümesinin küme bölüntüleri olsun. $\sigma$'nın her bloğu $\tau$'nun bir bloğunun içinde kalıyorsa $\sigma$, $\tau$'yu inceltir ve $\sigma \le \tau$ yazılır. $[n]$'nin küme bölüntüleri, inceltme ile sıralanınca **bölüntü kafesi** (partition lattice) $\Pi_n$'yi oluşturur.
:::

::: lean def:mob-partition-lattice
:::

İnceltme bir kısmi sıralamadır. $\Pi_n$'nin en küçük elemanı $\hat{0}$, $n$ tane tek elemanlı bloktan oluşan bölüntüdür. En büyük eleman $\hat{1}$, tek bloklu bölüntüdür. $\sigma \wedge \tau$ kesişiminin blokları, $\sigma$'nın bir bloğu ile $\tau$'nun bir bloğunun boş olmayan kesişimleridir. $\sigma \vee \tau$ birleşimi, ardışık herhangi iki terimi $\sigma$'nın ya da $\tau$'nun aynı bloğunda olan bir $i = i_0, i_1, \dots, i_m = j$ dizisi varsa $i$ ile $j$'yi aynı bloğa koyar. Demek ki $\Pi_n$ bir kafestir. Eleman sayısı, D1'deki [[bell-number|Bell sayısına]] eşittir. Kafes derecelidir ve $k$ bloklu bir bölüntünün rankı $n - k$'dır. Rankı $n - k$ olan $S(n, k)$ eleman vardır.

$\Pi_n$'nin aralıkları daha küçük bölüntü kafeslerinin çarpımlarıdır. Bu olgu @sec:mob-computing kısmındaki hesapları yürütür.

::: proposition prop:mob-partition-intervals (Bölüntü kafesinin aralıkları) {lean="none: lattice isomorphisms of `Finpartition`, long"}
$\Pi_n$'de $\sigma \le \tau$ olsun. $\tau$'nun $T_1, \dots, T_m$ blokları sırasıyla $\sigma$'nın $c_1, \dots, c_m$ bloğunu içersin. O zaman $[\sigma, \tau]$ aralığı $\Pi_{c_1} \times \dots \times \Pi_{c_m}$ ile izomorftur. Özel olarak $[\sigma, \hat{1}]$, $\Pi_k$ ile izomorftur. Burada $k$, $\sigma$'nın blok sayısıdır.
:::

::: proof
Önce $\tau = \hat{1}$ olsun. $\pi \ge \sigma$ bölüntüsünün her bloğu, $\sigma$'nın bloklarının bir birleşimidir. Bu yüzden $\pi$, $\sigma$'nın $k$ bloğundan oluşan kümenin bir küme bölüntüsüdür. $[\sigma, \hat{1}]$ aralığından bir $k$-elemanlı kümenin bölüntülerine giden bu dönüşüm bir eşlemedir ve inceltme sıralamasını iki yönde de korur. Demek ki $[\sigma, \hat{1}] \cong \Pi_k$.

Genel durumda $\sigma \le \pi \le \tau$ olan bir $\pi$ bölüntüsü, $\tau$'nun her $T_j$ bloğunu $\sigma$'nın bloklarının birleşimi olan bloklara ayırır. Bu yüzden $\pi$, her $j$ için $T_j$ içindeki $c_j$ blok üzerinde bir bölüntüden oluşan bir demettir ve böyle her demet tek bir $\pi$ verir. Sıralama yine iki yönde de korunur.
:::

## Dağılmalı kafesler

Kümelerin kesişimi ve birleşimi $S \cap (T \cup U) = (S \cap T) \cup (S \cap U)$ yasasını sağlar. Her $s, t, u$ için $s \wedge (t \vee u) = (s \wedge t) \vee (s \wedge u)$ olan bir kafese [dağılmalı]{.idx} denir. Boole kafesleri dağılmalıdır. Bölen kafesleri de öyledir, çünkü $\gcd(a, \operatorname{lcm}(b, c)) = \operatorname{lcm}(\gcd(a, b), \gcd(a, c))$ eşitliği her asal için ayrı ayrı sağlanır. Diğer iki kafes dağılmalı değildir. $L_2(p)$'de üç farklı doğru $U, W, Z$ alın. O zaman $U \cap (W + Z) = U$ olur, ama $(U \cap W) + (U \cap Z) = \{\mathbf{0}\}$ olur. $\Pi_3$'te bir çift içeren üç bölüntü de bu yasayı aynı biçimde bozar. Kısmi sıralı kümeler ve kafesler üzerine sonraki bir cilt dağılmalı kafesleri inceler ve her sonlu dağılmalı kafesin, bir kısmi sıralı kümenin aşağı doğru kapalı alt kümelerinin kafesi olduğunu gösterir.

::: check chk:mob-lattices
1. $D_{36}$'da $12 \vee 18$ ve $12 \wedge 18$ değerlerini hesaplayın ve $[2, 36]$ aralığının elemanlarını bulun.
2. $\Pi_4$'te $\{1, 2\} \{3, 4\}$ ile $\{1, 3\} \{2\} \{4\}$ bölüntülerinin kesişimini ve birleşimini hesaplayın.
3. $\Pi_6$'da $\sigma = \{1, 2\} \{3\} \{4, 5, 6\}$ olsun. $\tau \ge \sigma$ olan kaç bölüntü vardır?
:::
