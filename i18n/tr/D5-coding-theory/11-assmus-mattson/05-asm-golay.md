---
title: "Golay kodlarından tasarımlar"
source: content/D5-coding-theory/11-assmus-mattson/05-asm-golay.md
source_hash: "ea502b38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Golay kodlarının, teoremin gerektirdiği gibi, az sayıda ağırlığı ve büyük bir en küçük uzaklığı vardır.

::: theorem thm:asm-s5824 (S(5, 8, 24) Steiner sistemi)
$\mathcal{G}_{24}$'ün ağırlığı 8 olan 759 kelimesinin destekleri bir $S(5, 8, 24)$ Steiner sistemi oluşturur. Ağırlığı 16 olan 759 kelimenin destekleri bir $5$-$(24, 16, 78)$ tasarımı oluşturur.
:::

::: proof
@thm:hgol-golay24 gereğince kod $d = 8$ ile öz-dualdir ve sıfırdan farklı ağırlıkları $8, 12, 16$ ve 24'tür. $t = 5$ olsun. En çok $24 - 5 = 19$ olan ağırlıklar $8, 12, 16$'dır. Demek ki $s = 3 = d - t$'dir (@fig:asm-golay) ve @thm:asm-assmus-mattson 5-tasarımları verir. Ağırlığı 8 olan 759 ve ağırlığı 16 olan 759 kelime vardır (@prop:macw-golay-weights). $s = 0$ ile @eq:asm-lambda-s gereğince $\lambda = b \binom{w}{5} / \binom{24}{5}$'tir. Bu, $w = 8$ için $759 \cdot 56/42\,504 = 1$, $w = 16$ için $759 \cdot 4368/42\,504 = 78$'dir.
:::

::: lean thm:asm-s5824
:::

::: figure fig:asm-golay {fig=d5-asm-golay width=0.95}
Öz-dual $\mathcal{G}_{24}$ kodunun ağırlıkları, her ağırlıktaki kelimelerin sayısı ve $t = 5$ için test. Sıfırdan farklı üç ağırlık en çok $n - t = 19$'dur ve $d - t = 3$'tür.
:::

Ağırlığı 8 olan kelimelerin desteklerine oktad, ağırlığı 12 olanlarınkilere dodekad denir. Oktadlar için Kısım 3.7'deki @eq:hgol-octads sayımı daha kısa bir ispattır, çünkü iki oktadın beş ortak konumu olamaz. Dodekadlar için böyle bir argüman yoktur: ikisinin 8'e kadar ortak konumu olabilir.

::: proposition prop:asm-dodecads (Dodekadlar) {lean="none: rests on thm:asm-assmus-mattson"}
$\mathcal{G}_{24}$'ün ağırlığı 12 olan 2576 kelimesinin destekleri bir $5$-$(24, 12, 48)$ tasarımı oluşturur. Bu tasarım için $(\lambda_0, \dots, \lambda_5) = (2576, 1288, 616, 280, 120, 48)$'dir.
:::

::: proof
Teorem önceki gibi $t = 5$ ile uygulanır. $\lambda = 2576 \cdot 792/42\,504 = 48$ elde ederiz. Öteki sayılar @eq:asm-lambda-s eşitliğinden çıkar.
:::

::: example ex:asm-octads (Oktadlar nasıl kesişir)
Bir $O$ oktadını sabit tutun. $j < 8$ için $n_j$, $O$ ile tam olarak $j$ ortak konumu olan oktadların sayısı olsun. Kod öz-dualdir, dolayısıyla $j$ çift sayıdır. Beş konum yalnızca bir oktadda bulunur, dolayısıyla $j \le 4$. $O$'nun her konumundan ve her konum ikilisinden geçen öteki oktadları $\lambda_1 = 253$ ve $\lambda_2 = 77$ ile sayarız:
$$ 2n_2 + 4n_4 = 8 \cdot 252 , \qquad n_2 + 6n_4 = 28 \cdot 76 . $$ {#eq:asm-octad-meet}
Demek ki $n_4 = 280$, $n_2 = 448$ ve $n_0 = 758 - 280 - 448 = 30$'dur.

Şimdi dört konumlu bir $F$ kümesi alın. $F$, $\lambda_4 = 5$ oktadda bulunur ve bunların herhangi ikisinin $F$'nin dışında ortak konumu yoktur. Demek ki 24 konum altı tane dörtlü kümeye ayrılır: $F$ ve beş $O \setminus F$ kümesi. $F \cup A$ ve $F \cup B$ kelimelerinin toplamının desteği $A \cup B$'dir. Demek ki altı kümenin herhangi ikisi bir oktad oluşturur (@fig:asm-octads).
:::

::: figure fig:asm-octads {fig=d5-asm-octads width=1}
Sol: $4 \times 6$ hücrelik bir ızgarada 24 konumun numaraları. Sağ: $\mathcal{G}_{24}$'ün on oktadı. Sütunlar, $F = \{1, 2, 3, 4\}$ için @ex:asm-octads örneğindeki gibi altı kümedir. Bir oktad sütunlarla $4, 4$ hücrede, $2, 2, 2, 2$ hücrede ya da $3, 1, 1, 1, 1, 1$ hücrede kesişir.
:::

R. T. Curtis 1976'da böyle bir ızgarayı, her sütundaki hücrelerin sabit bir sırasıyla kullandı. Miracle Octad Generator adlı resminde, verilen beş hücreden geçen oktad elle bulunabilir [@curtis1976].

::: proposition prop:asm-s4723 (Uzunluğu 23 olan Golay kodundaki tasarımlar)
$\mathcal{G}_{23}$'ün ağırlığı 7 olan kelimelerinin destekleri, 253 bloklu bir $S(4, 7, 23)$ Steiner sistemi oluşturur. Ağırlığı 8 olanlarınkiler, 506 bloklu bir $4$-$(23, 8, 4)$ tasarımı oluşturur.
:::

::: proof
Kod için $d = 7$'dir. $x \in \mathcal{G}_{23}^{\perp}$ olsun. O zaman $(x, 0)$, $\mathcal{G}_{24}$'e ortogonaldir, dolayısıyla $(x, 0) \in \mathcal{G}_{24}$ ve $\mathcal{G}_{23}^{\perp}$'in sıfırdan farklı her ağırlığı $8, 12, 16$ sayılarından biridir. $t = 4$ için $s \le 3 = d - t$ elde ederiz, dolayısıyla teorem uygulanır. Ağırlığı 7 olan kelimeler, 24. konumu içeren oktadlardan gelir ve bunlardan $\lambda_1 = 253$ tane vardır. Öteki $759 - 253 = 506$ oktad ağırlığı 8 olan kelimeleri verir. Demek ki $\lambda = 253 \cdot 35/8855 = 1$ ve $\lambda = 506 \cdot 70/8855 = 4$'tür.
:::

::: lean prop:asm-s4723
:::

Daha genel olarak, $t \ge 1$ olan bir $S(t, k, v)$'nin bir $p$ noktasını içeren bloklarını alın ve onlardan $p$'yi çıkarın. Sonuç bir $S(t - 1, k - 1, v - 1)$'dir. Demek ki $\lambda_2 = 77$ bloklu bir $S(3, 6, 22)$ de elde ederiz.

::: proposition prop:asm-s5612 (S(5, 6, 12) Steiner sistemi)
Üçlü $\mathcal{G}_{12}$ kodunun ağırlığı 6 olan kelimelerinin destekleri, 132 bloklu bir $S(5, 6, 12)$ Steiner sistemi oluşturur.
:::

::: proof
Kod $d = 6$ ile öz-dualdir ve sıfırdan farklı ağırlıkları $6, 9, 12$'dir (@prop:macw-golay-weights). $t = 5$ için yalnızca 6 ağırlığı en çok $12 - 5 = 7$'dir. Demek ki $s = 1 = d - t$. $q = 3$ ile @eq:asm-v0 eşitsizliğinin sol tarafı $w - \lfloor (w + 1)/2 \rfloor = \lfloor w/2 \rfloor$'dir ve bu, $w \le 11$ için 6'dan küçüktür. Demek ki $v_0 = 11$'dir ve @prop:asm-qary, 6 ağırlığından bir 5-tasarımı verir. Her destek iki kelimeye aittir, dolayısıyla $b = 264/2 = 132$ ve $\lambda = 132 \cdot 6 / \binom{12}{5} = 1$'dir.
:::

::: lean prop:asm-s5612
:::

9 ağırlığı $440/2 = 220 = \binom{12}{9}$ blok verir ve bunlar dokuz konumlu bütün kümelerdir. 12 ağırlığı $v_0$'ın üstündedir ve 24 kelimesinin bir tek desteği vardır. $S(5, 6, 12)$'den son noktayı çıkarırsak, 66 bloklu bir $S(4, 5, 11)$ elde ederiz. Bunlar $\mathcal{G}_{11}$'in ağırlığı 5 olan kelimelerinin destekleridir, çünkü $\mathcal{G}_{12}$'nin ağırlığı 5 olan kelimesi yoktur ve böylece böyle bir kelimenin eklenen harfi 0 değildir.

::: example ex:asm-hamming-family (İki sonsuz aile)
$r \ge 2$ ve $n = 2^r - 1$ olsun. $\operatorname{Ham}(r, 2)$'nin dualinin sıfırdan farklı bütün kelimelerinin ağırlığı $2^{r-1}$'dir (@thm:hgol-simplex-weights). Demek ki $t = 2$ için $s \le 1 = d - t$'dir ve sıfırdan farklı her ağırlığın kelimeleri bir 2-tasarımı oluşturur. Ağırlığı 3 olan iki kelimenin en çok bir ortak konumu vardır, dolayısıyla 3 ağırlığı bir $S(2, 3, 2^r - 1)$ verir.

Genişletilmiş kod, $d = 4$ olan $\operatorname{RM}(r - 2, r)$'dir ve onun duali $\operatorname{RM}(1, r)$'nin sıfırdan farklı ağırlıkları $2^{r-1}$ ve $2^r$'dir (@prop:rmc-extended-hamming, @thm:rmc-dual). $t = 3$ ile aynı yolla 3-tasarımları, 4 ağırlığından da bir $S(3, 4, 2^r)$ elde ederiz.
:::

::: check chk:asm-golay
1. Kaç oktad 1 ve 2 konumlarını içerir ve 3'ü içermez?
2. @thm:asm-assmus-mattson neden $\mathcal{G}_{24}$'ten bir 6-tasarımı vermez?
3. $11 \dots 1$ kelimesi $\mathcal{G}_{23}$'tedir. Bu kodun ağırlığı 16 olan kelimeleri hangi 4-tasarımını oluşturur? Tümleyenleri kullanın.
:::
