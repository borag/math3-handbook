---
title: Alıştırmalar
source: content/A3-groups/05-sylow/exercises.md
source_hash: "f51cb7bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:syl-small-groups {level=1}
Her grup için, mertebesini bölen her asal sayıya karşılık gelen bütün Sylow alt gruplarını bulun ve @thm:syl-third ile verilen sonucu kontrol edin.

1. $S_3$.
2. $D_5$.
3. $\mathbb{Z}/12$.
:::

::: exercise exr:syl-admissible-orders {level=1}
Mertebeyi bölen her $p$ asalı için @thm:syl-third ile izin verilen $n_p$ değerlerini sıralayın. Hangi Sylow alt gruplarının normal olması gerektiğini söyleyin.

1. Mertebesi 20 olan bir grup.
2. Mertebesi 42 olan bir grup.
3. Mertebesi 63 olan bir grup.
4. Mertebesi 100 olan bir grup.
:::

::: exercise exr:syl-gl2-f2 {level=1}
$\mathrm{GL}_2(\mathbb{F}_2)$ grubunun mertebesi 6'dır. Sylow 2-alt gruplarını ve Sylow 3-alt grubunu matris kümeleri olarak bulun. Bunlardan hangisi $U_2(\mathbb{F}_2)$'dir?
:::

::: exercise exr:syl-order-45 {level=1}
$G$, mertebesi 45 olan bir grup olsun. $n_3 = n_5 = 1$ olduğunu, yani iki Sylow alt grubunun da normal olduğunu gösterin.
:::

::: exercise exr:syl-pq-examples {level=2}
1. Mertebesi 15, 33 ya da 35 olan her grubun devirli olduğunu gösterin.
2. @prop:syl-order-pq-cyclic önermesinin ispatının mertebe 21 için nerede başarısız olduğunu bulun.
3. Hangi $q$ asalları için mertebesi $3q$ olan her grup devirlidir?
:::

::: exercise exr:syl-not-simple-orders {level=2}
Mertebesi 20, 80 ya da 105 olan hiçbir grubun basit olmadığını gösterin. Mertebe 80 için, $n_5 > 1$ olduğunda mertebesi 5 olan elemanları sayın. Mertebe 105 için, mertebesi 5 olan ve mertebesi 7 olan elemanları sayın.
:::

::: exercise exr:syl-units {level=2}
İkisinin de mertebesi 12 olan $U(13)$ ve $U(28)$ gruplarının Sylow alt gruplarını bulun. Bunlardan birinin Sylow 2-alt grubunun devirli, ötekininkinin devirli olmadığını gösterin.
:::

::: exercise exr:syl-gl2-f3 {level=2}
$G = \mathrm{GL}_2(\mathbb{F}_3)$ olsun, mertebesi 48'dir.

1. Sylow 3-alt grubu $U_2(\mathbb{F}_3)$'ün ve onun $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ile eşleniğinin elemanlarını sıralayın.
2. $n_3 = 4$ değerini kullanarak $G$'de mertebesi 3 olan elemanları sayın.
3. @thm:syl-third ile $n_2$ için hangi değerlere izin verilir? Değer 3'tür. Buna izin verildiğini kontrol edin.
:::

::: exercise exr:syl-dihedral {level=2}
1. $n$ tek sayı olsun ve $p$, $n$'yi bölen, tek sayı olan bir asal olsun. $D_n$'nin Sylow $p$-alt grubunun normal olduğunu ve $D_n$'nin $n$ tane Sylow 2-alt grubu olduğunu gösterin.
2. Mertebesi 12 olan $D_6$'nın Sylow 2-alt gruplarını bulun. Üç tane olduğunu gösterin ve bunlardan birinin normalleyenini verin.
:::

::: exercise exr:syl-compute {level=2 compute=true}
`examples/A3/sylow/` paketini kullanın.

1. $n < 1000$ olan her mertebe ve $n$'yi bölen her $p$ asalı için, @thm:syl-third ile izin verilen $n_p$ değerlerini sıralayın. 1000'in altındaki hangi mertebelerde $n_2$ için izin verilen değer sayısı en fazladır?
2. @alg:syl-sieve algoritmasını 999 sınırıyla çalıştırın. Kaç mertebeyi açık bırakıyor? 60, 168, 360, 504 ve 660 mertebelerinin bunların arasında olduğunu kontrol edin. Bunlar, 1000'in altındaki devirli olmayan basit grupların mertebeleridir.
:::

::: exercise exr:syl-binomial-proof {level=3}
Bu alıştırma, $n = p^k m$ ve $p \nmid m$ için @lem:syl-binomial-mod-p lemmasının ikinci bir ispatını verir.

1. $\binom{n}{p^k} = m \prod_{i=1}^{p^k - 1} \frac{n - i}{p^k - i}$ olduğunu gösterin.
2. $1 \leq i < p^k$ olsun ve $p^v$, $i$'yi bölen en büyük $p$ kuvveti olsun. $p^v$'nin aynı zamanda $n - i$'yi ve $p^k - i$'yi bölen en büyük $p$ kuvveti olduğunu gösterin.
3. $p^v$ sadeleştirildikten sonra, $i$ için çarpanın payının ve paydasının $p$ modülünde denk olduğunu ve $p$'nin katı olmadığını gösterin.
4. $\binom{n}{p^k} \equiv m \pmod p$ sonucuna varın.
:::

::: exercise exr:syl-normalizer-overgroup {level=3}
$P$, sonlu bir $G$ grubunun Sylow $p$-alt grubu olsun ve $H$, $N_G(P) \subseteq H$ olan bir alt grup olsun. $N_G(H) = H$ olduğunu gösterin. $N_G(H)$ içindeki $H$ için Frattini argümanını kullanın. @prop:syl-normalizer-self önermesini özel bir durum olarak çıkarın.
:::

::: exercise exr:syl-p-subgroup-normalizer {level=3}
$P$, $G$'nin Sylow $p$-alt grubu olsun ve $Q$, $Q \subseteq N_G(P)$ olan bir $p$-alt grubu olsun.

1. $QP$'nin $G$'nin bir alt grubu olduğunu ve mertebesinin $p$'nin bir kuvveti olduğunu gösterin. @prop:cos-product-formula önermesini kullanın.
2. $Q \subseteq P$ sonucuna varın.
3. $n_p \equiv 1 \pmod p$ sonucunun başka bir ispatını vermek için 2. maddeyi kullanın: $P$'nin $\operatorname{Syl}_p(G)$ üzerindeki eşlemeyle etkisinde, @thm:syl-second teoremini kullanmadan $P$'nin tek sabit nokta olduğunu gösterin.
:::

::: exercise exr:syl-p2q {level=3}
$p$ ve $q$ farklı asallar olsun. Mertebesi $p^2 q$ olan hiçbir grubun basit olmadığını gösterin.

1. $p > q$ ise $n_p = 1$ olduğunu gösterin.
2. $p < q$ ve $n_q > 1$ ise $n_q = p^2$ olduğunu ve $q$'nun $p + 1$'i böldüğünü gösterin. $p = 2$ ve $q = 3$ sonucuna varın.
3. @prop:syl-not-simple önermesinin ispatındaki 1. durumla bitirin.
:::

::: exercise exr:syl-a5-counts {level=3}
$G$, mertebesi 60 olan basit bir grup olsun.

1. $n_5 = 6$ olduğunu gösterin ve mertebesi 5 olan elemanları sayın.
2. $n_3 = 10$ olduğunu gösterin. @prop:syl-not-simple önermesinin ispatındaki 3. durumda olduğu gibi, Sylow 3-alt grupları üzerindeki etkiyi kullanarak $n_3 = 4$ olasılığını eleyin.
3. Aynı biçimde $n_2 \neq 3$ olduğunu gösterin. $A_5$ için $n_5 = 6$ ve $n_3 = 10$ olduğunu kontrol edin.
:::

::: exercise exr:syl-order-132 {level=3}
Mertebesi $132 = 4 \cdot 3 \cdot 11$ olan hiçbir grubun basit olmadığını gösterin. Basit olduğunu varsayın ve mertebesi 11 olan ve mertebesi 3 olan elemanları sayın.
:::

::: exercise exr:syl-sylow-1872 {level=4 source=sylow1872}
Sylow teoremlerini yer değiştirme grupları, yani sonlu bir kümenin permütasyon grupları için ifade etti. $p \nmid m$ olmak üzere, mertebesi $p^k m$ olan böyle bir grubun mertebesi $p^k$ olan bir alt grubu olduğunu, bunlardan bir $j \geq 0$ için $1 + jp$ tane bulunduğunu ve bunların eşlenik olduğunu ispatladı.

1. Permütasyon grupları için verilen üç ifadeden her sonlu grup için aynı ifadelerin çıktığını göstermek için Cayley teoremini (@thm:act-cayley) kullanın.
2. $p$ bir asal olsun. $S_p$'nin Sylow $p$-alt gruplarının sayısını bulun. Wilson teoremini, $(p - 1)! \equiv -1 \pmod p$, ispatlamak için @thm:syl-third teoremini kullanın.
3. $(p^2)!$'i bölen en büyük $p$ kuvvetinin $p^{p+1}$ olduğunu gösterin.
4. $\{1, \dots, p^2\}$ kümesini, $p$ ardışık sayıdan oluşan $p$ bloğa ayırın. $c_i$, $i$. bloğu döndüren $p$-devir olsun ve $t$, sayıların $\{1, \dots, p^2\}$ içinde $p^2$ modülünde alındığı $x \mapsto x + p$ permütasyonu olsun. $c_1, \dots, c_p$ ve $t$ tarafından üretilen grubun $S_{p^2}$'nin bir Sylow $p$-alt grubu olduğunu gösterin.
:::

::: exercise exr:syl-wielandt-general {level=4 source=wielandt1959}
@thm:syl-first teoreminin ispatı Wielandt'a aittir. Bu alıştırma onu genişletir. $|G| = p^k m$ ve $p \nmid m$ olsun, ayrıca $0 \leq j \leq k$ olsun.

1. $n = p^k m$ olsun. $\binom{n}{p^j} = p^{k-j} m \binom{n - 1}{p^j - 1}$ olduğunu ve $p$'nin $\binom{n - 1}{p^j - 1}$'i bölmediğini gösterin. $\binom{n-1}{p^j - 1} = \prod_{i=1}^{p^j - 1} \frac{n - i}{i}$ için @exr:syl-binomial-proof alıştırmasının 2. maddesini kullanın.
2. $G$, büyüklüğü $p^j$ olan alt kümeleri üzerinde soldan çarpmayla etki etsin. Büyüklüğü $p^{k-j+1}$'in bölmediği bir yörüngenin olduğunu gösterin.
3. Böyle bir yörüngedeki bir alt kümenin sabitleyeninin mertebesinin $p^j$ olduğunu gösterin. Yani $G$'nin her $j \leq k$ için mertebesi $p^j$ olan bir alt grubu vardır.
4. Mertebesi $p^k$ olan bir grubun her $p^j$ mertebesinde bir alt grubu olduğunu, @prop:act-p-group-center ve Cauchy teoremi ile tümevarım kullanarak başka bir yolla gösterin.
:::
