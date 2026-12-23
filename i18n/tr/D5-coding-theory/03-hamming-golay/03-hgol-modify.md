---
title: "Eski kodlardan yeni kodlar"
source: content/D5-coding-theory/03-hamming-golay/03-hgol-modify.md
source_hash: "91f9e65b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç basit işlem bir kodun uzunluğunu 1 değiştirir. Bu işlemler, incelenmesi kolay olan 24 uzunluğundaki Golay kodundan, 23 uzunluğundaki mükemmel koda götürür.

## Üç işlem

::: definition def:hgol-extended (Genişletilmiş kod)
Bir $C \subseteq \mathbb{F}_q^n$ doğrusal kodunun **genişletilmiş kod**u (extended code), uzunluğu $n + 1$ olan şu koddur:
$$ \widehat{C} = \{ (c_1, \dots, c_n, c_{n+1}) : c \in C, \ c_1 + \dots + c_n + c_{n+1} = 0 \} . $$
:::

::: lean def:hgol-extended
:::

Yeni harf $c_{n+1} = -(c_1 + \dots + c_n)$'dir. $q = 2$ için bu, $c$'nin parite bitidir.

::: definition def:hgol-punctured (Delinmiş kod)
$n \ge 2$ ve $1 \le i \le n$ olsun. $C$'nin $i$ konumundaki **delinmiş kod**u (punctured code), $C$'nin, $i$ konumundaki harfi silinmiş kod kelimelerinden oluşur.
:::

::: lean def:hgol-punctured
:::

::: definition def:hgol-shortened (Kısaltılmış kod)
$n \ge 2$ ve $1 \le i \le n$ olsun. $C$'nin $i$ konumundaki **kısaltılmış kod**u (shortened code), $c_i = 0$ olan $c \in C$ kod kelimelerinin, $i$ konumundaki harfi silinmiş hâllerinden oluşur.
:::

::: lean def:hgol-shortened
:::

Üç kod da doğrusaldır. $n + 1$ konumunda delmek, genişletmeyi geri alır. @fig:hgol-modify, işlemleri bir üreteç matrisi üzerinde gösterir.

::: figure fig:hgol-modify {fig=d5-hgol-modify width=1}
Üreteç matrisi sistematik biçimde olan $[7, 4, 3]$ kodu ve üç işlem. Genişletme, her satır toplamını 0 yapan sütunu ekler. 7. konumda delme bir sütunu siler. 1. konumda kısaltma, birinci sütunu ve bu sütunda 1 bulunan tek satırı siler. Silinen hücreler gridir.
:::

::: proposition prop:hgol-modify (Yeni kodların parametreleri) {lean="none: the parameters of three new codes with several cases for the dimension and the distance; the proof is long"}
$C$, $k \ge 1$ olan bir $[n, k, d]_q$ kodu ve $1 \le i \le n$ olsun.

1. Genişletilmiş kod, $\widehat{d} = d$ ya da $\widehat{d} = d + 1$ olmak üzere, bir $[n + 1, k, \widehat{d}\,]_q$ kodudur.
2. $d \ge 2$ olsun. $i$ konumundaki delinmiş kod bir $[n - 1, k]_q$ kodudur. $i$ konumunda sıfırdan farklı olan, $d$ ağırlıklı bir kod kelimesi varsa en küçük uzaklığı $d - 1$, yoksa $d$'dir.
3. $k \ge 2$ olsun ve $i$ konumunda sıfırdan farklı olan bir kod kelimesi bulunsun. $i$ konumundaki kısaltılmış kod, en küçük uzaklığı en az $d$ olan bir $[n - 1, k - 1]_q$ kodudur.
:::

::: proof
1\. madde için $c \mapsto (c, c_{n+1})$ dönüşümü doğrusal ve birebirdir, dolayısıyla boyut $k$'dir. Yeni harf, her kod kelimesinin ağırlığına 0 ya da 1 ekler. Demek ki $\widehat{d} \ge d$ olur ve ağırlığı $d$ olan bir kelime $\widehat{d} \le d + 1$ verir.

2\. madde için silme, $C$'den delinmiş koda doğrusal bir dönüşümdür. $c$ sıfıra gidiyorsa, $c$ kelimesi $i$ dışında sıfırdır ve ağırlığı en çok 1'dir; $d \ge 2$ olduğu için $c = 0$ olur. Demek ki boyut $k$'dir. Her ağırlık, $c_i \ne 0$ olduğunda 1 azalır, $c_i = 0$ olduğunda aynı kalır. Demek ki sıfırdan farklı bir kelimenin yeni ağırlığı en az $d - 1$'dir ve eşitlik ancak ve ancak kelimenin ağırlığı $d$ ve $c_i \ne 0$ ise sağlanır. Böyle bir kelime yoksa, ağırlığı $d$ olan bir kelime ağırlığını korur ve bütün öteki ağırlıklar en az $(d + 1) - 1 = d$'dir.

3\. madde için $c \mapsto c_i$ dönüşümü sıfır olmadığından, $C$'den $\mathbb{F}_q$ üzerine örten bir doğrusal dönüşümdür. Demek ki $c_i = 0$ olan kod kelimeleri, boyutu $k - 1 \ge 1$ olan bir $C_0$ alt uzayı oluşturur. Silinen harf 0'dır, dolayısıyla hiçbir ağırlık değişmez ve sıfırdan farklı hiçbir kelime sıfıra gitmez. $C_0$'ın sıfırdan farklı kelimeleri $C$'nin sıfırdan farklı kelimeleridir, dolayısıyla ağırlıkları en az $d$'dir.
:::

Koşullar gereklidir. $C$ kodu $e_i$ kelimesini içeriyorsa, $i$ konumunda delmek onu sıfıra gönderir ve boyut düşer. Bütün kod kelimeleri $i$ konumunda sıfırsa, $i$ konumunda kısaltmak $k$ boyutunu korur.

::: example ex:hgol-three-ways ([7,4] kodunun üç akrabası)
$[7, 4, 3]$ kodunun ağırlıkları $0, 3, 4, 7$, bunların sayıları $1, 7, 7, 1$'dir.

1. Genişletilmiş kodun ağırlıkları $0, 4, 8$, bunların sayıları $1, 14, 1$'dir, çünkü tek sayı olan her ağırlık 1 artar. Bu bir $[8, 4, 4]$ kodudur.
2. @fig:hgol-lines gereğince her konum, ağırlığı 3 olan üç kelimede bulunur. Demek ki herhangi bir konumda delmek, ağırlığı 2 olan üç kelimesi bulunan bir $[6, 4, 2]$ kodu verir.
3. Ağırlığı 3 olan öteki dört kelime o konumda sıfırdır. Demek ki kısaltmak bir $[6, 3, 3]$ kodu verir. Bu kodun ağırlığı 3 olan dört, ağırlığı 4 olan üç kelimesi vardır.
:::

## Parite biti

::: proposition prop:hgol-extend-odd (İkili bir kodu genişletmek)
$C$, $k \ge 1$ olan bir ikili $[n, k, d]$ kodu olsun. $\widehat{C}$'nin bütün ağırlıkları çift sayıdır. $d$ tek sayıysa $\widehat{d} = d + 1$'dir. $d$ çift sayıysa $\widehat{d} = d$'dir.
:::

::: proof
$\widehat{C}$'nin bir kelimesinin harflerinin toplamı $\mathbb{F}_2$'de 0'dır, dolayısıyla 1'lerin sayısı çift sayıdır. Demek ki $\widehat{d}$ çift sayıdır. @prop:hgol-modify gereğince $d$ ya da $d + 1$'dir ve ikisinden çift sayı olanıdır.
:::

::: lean prop:hgol-extend-odd
:::

$d$ tek sayı olmak üzere bir $[n, k, d]$ kodu ile bir $[n + 1, k, d + 1]$ kodu aynı $(d - 1)/2$ sayıda hatayı düzeltir. Uzun olan ayrıca her durumda $(d + 1)/2$ hatayı saptar. Genişletilmiş Hamming kodunda bir hata, kelimedeki 1'lerin sayısını tek sayı yapar; iki hata ise bu sayıyı, sıfırdan farklı bir sendromla birlikte, çift sayı yapar. Demek ki bir çözücü bir hatayı her zaman düzeltebilir ve iki hatayı her zaman bildirebilir; mükemmel kod bunu yapamaz (@pit:hgol-two-errors).

::: example ex:hgol-memory (64 veri biti için bir kod)
$\operatorname{Ham}(7, 2)$ kodunun genişletilmiş kodu bir $[128, 120, 4]$ kodudur. Onu 56 kez kısaltın. Seçilen konumda sıfırdan farklı olan bir kod kelimesi bulunduğu sürece her adım $n$ ve $k$'yi 1 azaltır. Sistematik bir üreteç matrisi her adımda böyle bir konum verir. Demek ki $d \ge 4$ olan bir $[72, 64]$ kodu elde ederiz. Bu kod, 64 bitlik bir kelimeyi 8 denetim bitiyle korur, bir hatayı düzeltir ve iki hatayı saptar.
:::

::: pitfall pit:hgol-extend-q (q > 2 için parite yoktur)
$q \ge 3$ için harflerin toplamı ağırlık hakkında hiçbir şey söylemez ve $d$ tek sayıyken $\widehat{d} = d$ olabilir. @ex:lcod-first örneğindeki tetrakodda $d = 3$'tür ve bu kod $(1, 0, 1, 1)$ kelimesini içerir. Bu kelimenin harflerinin toplamı $\mathbb{F}_3$'te 0'dır, dolayısıyla yeni harf 0'dır ve $\widehat{d} = 3 = d$ olur. Her konum için bir katsayısı olan bir denetim, düz toplamın işe yaramadığı yerde işe yarayabilir (@ex:hgol-ternary-extend).
:::

## Genişletilmiş Hamming kodu öz-dualdir

$[8, 4, 4]$ kodunun $0, 4, 8$ ağırlıkları 4'e bölünür. @eq:lcod-weight-sum gereğince, bütün $x$ ve $y$ kod kelimeleri için $2 \operatorname{wt}(x \wedge y) = \operatorname{wt}(x) + \operatorname{wt}(y) - \operatorname{wt}(x + y)$ sayısı 4'e bölünür. Demek ki $\operatorname{wt}(x \wedge y)$ çift sayıdır ve $x \cdot y = 0$ olur. Kod öz-ortogonaldir ve $k = 4 = 8/2$'dir, dolayısıyla öz-dualdir. Konumların sırası farkıyla bu, @ex:lcod-extended örneğindeki koddur.

Golay kodu bu örüntüyü izler. Uzunluğu 24 olan, ağırlıkları 4'e bölünen bir öz-dual koddur. Ağırlığı 4 olan kelimesi yoktur, dolayısıyla bir konum silindiğinde mükemmel bir kod verir.

::: check chk:hgol-modify
1. Uzunluğu 5 olan ikili tekrar kodunun genişletilmiş, delinmiş ve kısaltılmış kodlarının parametrelerini verin.
2. Bir ikili $[15, 7, 5]$ kodu vardır (Bölüm 7). Onu genişletmek ne verir?
3. $C$, $\{000, 001, 110, 111\}$ ikili kodu olsun. Onu 3. konumda ve 1. konumda delin. Hangi boyutları elde edersiniz?
:::
