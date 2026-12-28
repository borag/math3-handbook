---
title: "Hangi doğrular kesişir?"
source: content/G7-algebraic-varieties/11-cubic-surfaces/07-cubs-configuration.md
source_hash: "f9c06fa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Schläfli'nin gösterimi

$S$, @thm:cubs-six-points teoremindeki gibi $\mathbb{P}^2$'nin altı noktada patlatılması olarak yazılmış pürüzsüz bir kübik yüzey olsun. Doğruları $1 \le i \le 6$ için $a_i$ ve $b_i$ ile $1 \le i < j \le 6$ için $c_{ij} = c_{ji}$'dir. Bu gösterim Schläfli'ye aittir. @fig:cubs-incidence hangi doğruların kesiştiğini gösterir.

::: proposition prop:cubs-meeting (Hangi doğrular kesişir?) {lean="none: this library has only the products of the 27 classes, not the lines on a cubic surface"}
$S$'nin iki farklı doğrusu ancak ve ancak şu durumlarda kesişir.

- $a_i$ ve $b_j$, $i \ne j$ için kesişir.
- $a_i$ ve $c_{jk}$, $i \in \{j, k\}$ için kesişir; $b_i$ ve $c_{jk}$ de öyle.
- $c_{ij}$ ve $c_{kl}$, $i, j, k, l$ dört farklı sayı ise kesişir.
:::

::: proof
@thm:blw-classes gereğince sınıfların çarpımlarını hesaplamamız gerekir. Sınıflar şunlardır:
$$ a_i = (0; -e_i) , \qquad b_j = (2; e - e_j) , \qquad c_{ij} = (1; e_i + e_j) , $$ {#eq:cubs-classes}
burada $e_1, \dots, e_6$, $\mathbb{Z}^6$'nın standart tabanı ve $e$ bunun toplamıdır. @eq:blw-form çarpımı $a_i \cdot a_j = 0$ verir ve $a_i \cdot b_j$, $e - e_j$'nin $i$ yerindeki bileşenidir. Aynı biçimde $a_i \cdot c_{jk}$, $e_j + e_k$'nin $i$ yerindeki bileşenidir. $i \ne j$ için $b_i \cdot b_j = 4 - 4 = 0$'dır. Son olarak $b_i \cdot c_{jk}$, $i \notin \{j, k\}$ ise $2 - 2 = 0$, değilse $2 - 1 = 1$'dir. Ayrıca $c_{ij} \cdot c_{kl} = 1 - |\{i, j\} \cap \{k, l\}|$'dir. İki doğru ancak ve ancak çarpım $1$ ise kesişir.
:::

::: figure fig:cubs-incidence {fig=g7-cubs-incidence width=0.72}
$27$ doğrunun tablosu. Bir hücre, satırının ve sütununun doğruları kesişiyorsa doludur. Her satırda on dolu hücre vardır. Tablo bütün pürüzsüz kübik yüzeyler için aynıdır.
:::

Demek ki bütün pürüzsüz kübik yüzeylerin kesişme tablosu aynıdır. Buna $27$ doğrunun *konfigürasyonu* deriz. $27$'den başka sayılar da içerir.

::: proposition prop:cubs-numbers (Konfigürasyonun sayıları) {lean="none: this library has only the counts 45 and 216 for a table of 27 symbols, not for the lines on a cubic surface"}
Pürüzsüz bir kübik yüzeyin $45$ tane üç teğetli düzlemi ve $216$ aykırı doğru çifti vardır. Doğruları, herhangi ikisi aykırı olan altı doğrudan oluşan $72$ küme içerir.
:::

::: proof
Her doğru $5$ tane üç teğetli düzlemdedir ve bu düzlemlerin her biri $3$ doğru içerir. Demek ki $27 \cdot 5/3 = 45$ düzlem vardır. Her doğru $16$ başka doğruya aykırıdır, dolayısıyla $27 \cdot 16/2 = 216$ çift vardır. $72$ sayısı @thm:cubs-group teoreminin ispatının bir parçasıdır.
:::

Bir *altılı*, $S$'nin herhangi ikisi aykırı olan altı doğrusundan oluşan bir kümedir. $a_1, \dots, a_6$ doğruları bir örnektir, $b_1, \dots, b_6$ ise bir başka örnektir.

## Simetriler

Konfigürasyonun bir *simetrisi*, $27$ doğrunun, kesişen doğruları kesişen doğrulara, aykırı doğruları da aykırı doğrulara gönderen bir permütasyonudur. $1, \dots, 6$ sayılarının bir permütasyonu bir simetri verir. Daha az görünür bir simetri üç tür doğruyu karıştırır. Bir $v = (d; m_1, \dots, m_6)$ sınıfı için $t = d - m_1 - m_2 - m_3$ olsun ve şunu koyalım:
$$ s(v) = (d + t; \, m_1 + t, \, m_2 + t, \, m_3 + t, \, m_4, \, m_5, \, m_6) . $$ {#eq:cubs-reflection}

::: theorem thm:cubs-group (27 doğrunun simetrileri) {lean="none: this library has only part 1 and a case of the uniqueness, not the existence and the order of the group"}
1. $s$ dönüşümü, şu altı çiftin doğrularının yerlerini değiştiren
$$ a_1, c_{23} \qquad a_2, c_{13} \qquad a_3, c_{12} \qquad b_4, c_{56} \qquad b_5, c_{46} \qquad b_6, c_{45} $$ {#eq:cubs-exchange}
ve öteki $15$ doğruyu sabit bırakan bir simetri verir.
2. Doğruları sıralanmış herhangi iki altılı için tam olarak bir simetri, birincisini ikincisine sırasıyla birlikte gönderir.
3. Simetrilerin grubunun $51\,840$ elemanı vardır. $72$ altılı vardır.
:::

::: proof
*Madde 1.* $r = (1; 1, 1, 1, 0, 0, 0)$ olsun. O zaman $r \cdot r = 1 - 3 = -2$ ve $s(v) = v + (v \cdot r) \, r$ olur. Demek ki
$$ s(v) \cdot s(v') = v \cdot v' + 2(v \cdot r)(v' \cdot r) - 2(v \cdot r)(v' \cdot r) = v \cdot v' . $$
@eq:cubs-classes sınıfları için $t$ sayısı; $a_1, a_2, a_3$ ve $c_{45}, c_{46}, c_{56}$ için $1$'dir. $b_4, b_5, b_6$ ve $c_{12}, c_{13}, c_{23}$ için $-1$'dir. Öteki doğrular için $0$'dır. Bu, @eq:cubs-exchange çiftlerini verir. Demek ki $s$ doğruları permüte eder ve çarpımları korur.

*Madde 2, en çok bir simetri.* $a_1, \dots, a_6$'yı sabit bırakan bir simetrinin birim dönüşüm olduğunu göstermek yeter. @prop:cubs-meeting gereğince $b_j$, $i \ne j$ olan bütün $a_i$'lerle kesişen ve $a_j$ ile kesişmeyen biricik doğrudur. $c_{ij}$ de $a_i$ ve $a_j$ ile kesişen, ama başka hiçbir $a_k$ doğrusuyla kesişmeyen biricik doğrudur. Demek ki simetri bu doğruları da sabit bırakır.

*Madde 2, en az bir simetri.* $N$, $s$'nin ve sayıların permütasyonlarının ürettiği grup olsun. $N$'nin her sıralı altılıyı $(a_6, a_5, a_4, a_3, a_2, a_1)$'e gönderdiğini gösterelim. Doğruları birer birer taşırız. Her adımda $N$'nin, önceki adımların doğrularını koruyan elemanlarını kullanırız.

- *Birinci doğru.* Sayıların permütasyonları bütün $a_i$'leri, bütün $b_i$'leri ve bütün $c_{ij}$'leri kendi aralarında birbirine bağlar. $s$ dönüşümü üç türü birbirine bağlar. Demek ki $27$ doğrunun hepsi $a_6$'ya gidebilir.
- *İkinci doğru.* $a_6$'ya aykırı $16$ doğru $a_1, \dots, a_5$, sonra $b_6$ ve $i, j \le 5$ olan on $c_{ij}$'dir. $1, \dots, 5$'in permütasyonları ve $s$, $a_6$'yı sabit bırakır. Bu doğruları birbirine bağlarlar, çünkü $s$, $a_1$ ile $c_{23}$'ün ve $b_6$ ile $c_{45}$'in yerlerini değiştirir.
- *Üçüncü doğru.* $a_6$ ve $a_5$'e aykırı $10$ doğru $a_1, \dots, a_4$ ve $i, j \le 4$ olan altı $c_{ij}$'dir. $1, \dots, 4$'ün permütasyonları ve $s$ bunları birbirine bağlar.
- *Dördüncü doğru.* $a_6$, $a_5$ ve $a_4$'e aykırı $6$ doğru $a_1, a_2, a_3, c_{12}, c_{13}, c_{23}$'tür. $1, 2, 3$'ün permütasyonları ve $s$ bunları birbirine bağlar.
- *Son iki doğru.* $a_6, \dots, a_3$'e aykırı doğrular $a_1$, $a_2$ ve $c_{12}$'dir ve $c_{12}$ öteki ikisiyle kesişir. Demek ki son iki doğru, $2$ sıradan birinde $a_1$ ve $a_2$'dir. $1$ ile $2$'nin yer değiştirmesi bu sıraları birbirine bağlar.

*Madde 3.* Bu adımlardaki seçim sayıları daha önce seçtiğimiz doğrulara bağlı değildir, çünkü $N$ bütün seçimleri birbirine bağlar. Demek ki sıralı altılıların sayısı şudur:
$$ 27 \cdot 16 \cdot 10 \cdot 6 \cdot 2 = 51840 . $$ {#eq:cubs-order}
2\. madde gereğince bu, simetrilerin sayısıdır. Her altılının $6! = 720$ sıralanışı vardır ve $51\,840/720 = 72$'dir.
:::

İspat gereğince sayıların permütasyonları ve $s$ grubun tamamını üretir. A9'da bu grup, $E_6$ kök sisteminin Weyl grubu olarak yeniden ortaya çıkar. $s$ dönüşümünün geometrik bir anlamı vardır: $p_1, p_2, p_3$ noktalarıyla @prop:mrat-cremona önermesindeki kuadratik dönüşümden gelir.

Her sıralı altılı geometriden de gelir: @thm:cubs-six-points teoremindeki gibi uygun bir dönüşüm için $a_1, \dots, a_6$ doğrularından oluşur (@exr:cubs-monodromy alıştırmasının 1. maddesi). Demek ki her altılı için, onun doğrularını büzen bir $S \to \mathbb{P}^2$ morfizması vardır.

## Çift altılılar

Teoremin 2. maddesi gereğince $a_1, \dots, a_6$ altılısı için doğru olan, her altılı için doğrudur. Her $j$ için, $i \ne j$ olan bütün $a_i$'lerle kesişen, ama $a_j$ ile kesişmeyen tam olarak bir $b_j$ doğrusu vardır. $b_1, \dots, b_6$ doğruları da bir altılıdır ve aynı kural bunlardan $a_1, \dots, a_6$'ya geri götürür.

::: definition def:cubs-double-six (Çift altılı)
$l_i$'nin $l_j'$ ile ancak ve ancak $i \ne j$ için kesiştiği bir $\{l_1, \dots, l_6\}$, $\{l_1', \dots, l_6'\}$ altılı çiftine **çift altılı** (double-six) denir.
:::

::: lean def:cubs-double-six
:::

Her altılı tam olarak bir çift altılıya aittir. Demek ki $72/2 = 36$ çift altılı vardır (@fig:cubs-double-six).

::: figure fig:cubs-double-six {fig=g7-cubs-double-six width=0.9}
Altışar doğruluk iki satır olarak bir çift altılı. Üst satırın her doğrusu, alt satırın kendisinin altında durmayan beş doğrusuyla kesişir.
:::

::: example ex:cubs-double-six (İkinci bir çift altılı)
$s$ simetrisi, $a_i$ ve $b_i$'lerin çift altılısını şu satırlara gönderir:
$$ \begin{array}{cccccc} c_{23} & c_{13} & c_{12} & a_4 & a_5 & a_6 \\ b_1 & b_2 & b_3 & c_{56} & c_{46} & c_{45} \end{array} $$ {#eq:cubs-second-six}
Örneğin $c_{23}$; $b_2$, $b_3$ ve üç $c_{56}$, $c_{46}$, $c_{45}$ doğrusuyla kesişir, ama $b_1$ ile kesişmez.
:::

::: check chk:cubs-configuration
1. Hem $a_1$ hem $a_2$ ile kesişen bütün doğruları bulun.
2. $c_{12}$ doğrusu $c_{34}$ ile kesişir. Düzlemlerindeki üçüncü doğru hangisidir?
3. Kaç simetri $a_6$ doğrusunu sabit bırakır?
:::
