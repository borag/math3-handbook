---
title: Özyinelemeli sınıflar
source: content/D2-combinatorics/07-symbolic-method/04-smb-recursive.md
source_hash: "08a4ee40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkili ağaç ya boştur ya da bir kök ile iki ikili ağaçtan oluşur. Sınıf, kendi tanımının her iki yanında da görünür ve sözlük bu tanımı üreteç fonksiyon için bir denkleme çevirir. Bu kısımda düzlem ağaçları, Motzkin ve Schröder yolları ve Schröder parantezlemeleri için bu tür denklemleri çözeriz ve ilk katsayıları okuruz.

## Sınıflar için denklemler

D1 içindeki ikili ağaçlar, düğümler atom olmak üzere $\mathcal{B} = \mathcal{E} + \mathcal{Z} \times \mathcal{B} \times \mathcal{B}$ eşitliğini sağlar, yani $B(x) = 1 + x B(x)^2$ olur. Bu, @prop:gf-catalan-equation ile verilen denklemdir, bu kez bir betimlemeden okunmuştur. Bir düzlem ağacı (@def:invol-plane-tree), bir kök ile düzlem ağaçlarından oluşan bir diziden oluşur, bu yüzden köşeler atom olmak üzere şu eşitlikler geçerlidir:
$$ \mathcal{P} = \mathcal{Z} \times \operatorname{SEQ}(\mathcal{P}) , \qquad P(x) = \frac{x}{1 - P(x)} . $$ {#eq:smb-plane-trees}
Böylece $P^2 - P + x = 0$ olur ve bu ikinci dereceden denklemin sabit terimi 0 olan kökü $P = (1 - \sqrt{1 - 4x})/2 = x C(x)$ değeridir. $n$ köşeli düzlem ağaçları, Bölüm 1'de $n - 1$ ayrıtla bulunduğu gibi, $C_{n-1}$ ile sayılır.

Böyle bir denklemin neden tek bir çözümü vardır ve bu çözüm neden sınıfın serisidir? @eq:smb-plane-trees içinde sağ taraftaki $x^n$'nin katsayısı yalnızca $p_1, \dots, p_{n-1}$ değerlerine bağlıdır, çünkü $x$ çarpanı her dereceyi bir artırır. Böylece denklem $p_1, p_2, \dots$ değerlerini birbiri ardına hesaplar ve $p_0 = 0$ olan tek bir çözümü vardır. Sınıf denklemi sağlar, bu yüzden onun serisi bu çözümdür. Her nesne sınıfın daha küçük nesnelerinden kurulduğu sürece aynı şey geçerlidir. İkinci dereceden bir denklemin iki kökü vardır ve bu argüman doğru olanı seçer: doğru sabit terimli kuvvet serisi olan kökü.

## Motzkin yolları

$n$ uzunluğunda bir [Motzkin yolu]{.idx}, $(0, 0)$ noktasından $(n, 0)$ noktasına $U = (1, 1)$, $D = (1, -1)$ ve $H = (1, 0)$ adımlarını kullanır ve yatay eksenin altına hiç inmez. $n$ uzunluğundaki Motzkin yollarının sayısına **Motzkin sayısı** (Motzkin number) denir ve bu sayı $M_n$ ile gösterilir. @fig:smb-motzkin içindeki resim 4 uzunluğundaki dokuz yolu gösterir.

::: figure fig:smb-motzkin {fig=d2-smb-motzkin width=1.0}
4 uzunluğundaki 9 Motzkin yolu. $U$ ve $D$ adımları bir renkle, yatay $H$ adımları başka bir renkle gösterilmiştir. Yatay adımlar silinince bir Dyck yolu kalır. Bu yol bir durumda boş yoldur, altı durumda yarı uzunluğu 1 olan yoldur ve son iki durumda yarı uzunluğu 2 olan iki yolu verir.
:::

::: proposition prop:smb-motzkin (Motzkin sayıları) {lean="none: needs the class of Motzkin trees and the square root series"}
$M(x) = \sum_n M_n x^n$ serisi $M = 1 + x M + x^2 M^2$ eşitliğini sağlar, dolayısıyla şu eşitlikler geçerlidir:
$$ M(x) = \frac{1 - x - \sqrt{1 - 2x - 3x^2}}{2x^2} , \qquad M_n = \sum_{k \ge 0} \binom{n}{2k} C_k . $$ {#eq:smb-motzkin}
İlk değerler $1, 1, 2, 4, 9, 21, 51, 127, 323, 835$ sayılarıdır.
:::

::: proof
Bir Motzkin yolu ya boştur, ya $H$ ile başlayıp bir Motzkin yoluyla devam eder, ya da $U$ ile başlar. Son durumda $D$, eksene ilk dönüşün adımı olsun. Yol $U P_1 D P_2$ biçimindedir. Burada aradaki parça, $P_1$'in bir birim yukarı kaldırılmış hâlidir; $P_2$ ise geri kalandır. İkisi de Motzkin yoludur ve $P_1$ ile $P_2$ için her seçim bir yol verir. Böylece, adımlar atom olmak üzere, şu eşitlik geçerlidir:
$$ \mathcal{M} = \mathcal{E} + \mathcal{Z} \times \mathcal{M} + \mathcal{Z} \times \mathcal{M} \times \mathcal{Z} \times \mathcal{M} , $$
ve $M = 1 + xM + x^2 M^2$ olur. $x^2 M^2 - (1 - x) M + 1 = 0$ denkleminin kuvvet serisi olan kökü, yukarıdaki argümana göre @eq:smb-motzkin içindeki köktür.

Toplam için bir Motzkin yolunun yatay adımlarını silin. Geriye kalan $U$ ve $D$ adımları bir Dyck yolu oluşturur, çünkü yatay adımları silmek diğer adımların hiçbir yüksekliğini değiştirmez. Böyle $2k$ adımlı bir yol, bu $2k$ adımın $n$ adım arasındaki konumlarının ve yarı uzunluğu $k$ olan bir Dyck yolunun seçilmesidir. Dolayısıyla böyle $\binom{n}{2k} C_k$ yol vardır.
:::

Aynı denklem, [tekli-ikili ağaç]{.idx}ları, yani her köşesinin en çok iki çocuğu olan düzlem ağaçlarını da sayar. Böyle bir $T$ ağacı, sıfır, bir ya da iki alt ağaçlı bir köktür, yani $T = x(1 + T + T^2)$ ve $T = x M(x)$ olur. Bölüm 2 Motzkin sayılarını Hankel determinantları için kullandı ve Bölüm 11 bu sayıların büyümesini bulur: yaklaşık olarak $3^n$ ile $n$'nin bir kuvvetinin çarpımı.

## Schröder yolları ve parantezlemeler

Büyüklüğü $n$ olan bir büyük Schröder yolu, $(0, 0)$ noktasından $(2n, 0)$ noktasına $U = (1, 1)$, $D = (1, -1)$ adımlarını ve $F = (2, 0)$ düz adımını kullanır ve eksenin altına hiç inmez. Bu yolların sayısına **büyük Schröder sayısı** (large Schröder number) denir ve bu sayı $r_n$ ile gösterilir. $F$ adımı olmayan bir Schröder yolu bir Dyck yoludur, dolayısıyla $r_n \ge C_n$ olur. @fig:smb-schroeder içindeki resim, büyüklüğü 3 olan 22 yolu gösterir.

::: figure fig:smb-schroeder {fig=d2-smb-schroeder width=1.0}
Büyüklüğü 3 olan 22 büyük Schröder yolu, düz adım sayısına göre sıralanmıştır: hiç düz adımı olmayan 5 yol, ki bunlar Dyck yollarıdır, bir düz adımlı 10, iki düz adımlı 6 ve üç düz adımlı 1 yol. Düz adımlar renklidir.
:::

::: proposition prop:smb-schroeder (Schröder sayıları) {lean="none: this library has only the equation of the series, not the paths and the trees"}
1. $R(x) = \sum_n r_n x^n$ serisi $R = 1 + xR + xR^2$ eşitliğini sağlar, dolayısıyla şu eşitlik geçerlidir:
$$ R(x) = \frac{1 - x - \sqrt{1 - 6x + x^2}}{2x} , $$ {#eq:smb-schroeder}
ve değerleri $1, 2, 6, 22, 90, 394, 1806$ olur.
2. $s_n$, yaprak olmayan her köşesinin en az iki çocuğu olan ve $n + 1$ yaprağı bulunan düzlem ağaçlarının sayısı olsun. O zaman $n \ge 1$ için $r_n = 2 s_n$ olur.
:::

::: proof
1. Bir yol ya boştur, ya $F$ ile başlar, ya da Motzkin yollarındaki gibi $U P_1 D P_2$ biçimindedir. Burada bir $F$ adımının ve bir $U, D$ çiftinin büyüklüğü 1'dir, dolayısıyla $R = 1 + xR + xR^2$ olur ve @eq:smb-schroeder ifadesi kuvvet serisi olan köktür.

2. $\mathcal{S}$, yapraklar atom olmak üzere bu ağaçların sınıfı olsun. Bir ağaç ya bir yapraktır ya da bir kök ile en az iki ağaçtan oluşan bir diziden oluşur, yani $\mathcal{S} = \mathcal{Z} + \operatorname{SEQ}_{\ge 2}(\mathcal{S})$ olur ve şu eşitlik geçerlidir:
$$ S = x + \frac{S^2}{1 - S} , \qquad \text{yani,} \qquad 2S^2 - (1 + x) S + x = 0 . $$
Bu denklemin, yukarıdaki gibi, sabit terimi 0 olan tek bir çözümü vardır. $S = x(1 + R)/2$ koyun. O zaman madde 1 gereğince şu eşitlik geçerlidir:
$$ 2S^2 - (1 + x) S + x = \frac{x}{2} \bigl( x(1 + R)^2 - (1 + x)(1 + R) + 2 \bigr) = \frac{x}{2} \bigl( xR^2 + xR + 1 - R \bigr) = 0 $$
Böylece $S = x(1 + R)/2$ bulunur. $x^{n+1}$'in katsayısı, $n \ge 1$ için $s_n = r_n/2$ verir.
:::

Madde 2'deki ağaçlar, $n + 1$ harfli bir kelimenin parantezlemeleridir. Burada bir parantez, ikiden başlayarak istenen sayıda terim içerebilir. Üç harf için bunlar $abc$, $(ab)c$ ve $a(bc)$ olur, yani $s_2 = 3$. E. Schröder onları 1870'te saydı ve $s_n$ sayıları, [küçük Schröder sayıları]{.idx} olan $1, 1, 3, 11, 45, 197, 903, 4279, 20\,793, 103\,049$ sayılarıdır. Sonuncusu, on harf için olanı, notların anlattığı gibi Plutarkhos'un bir metninde yer alır.

`examples/D2/symbolic` adlı Go paketi, $x^n$'nin katsayılarını karşılaştırarak $M_n$ ve $r_n$ değerlerini denklemlerden hesaplar. $R$ için bu, $r_n = r_{n-1} + \sum_{k=0}^{n-1} r_k r_{n-1-k}$ verir. Paketin testleri, küçük $n$ için bu değerleri tüm yollar üzerinde yapılan bir aramayla karşılaştırır.

::: check chk:smb-recursive
1. $M = 1 + xM + x^2 M^2$ eşitliğini kullanarak $M_0, \dots, M_4$ değerlerinden $M_5$ değerini hesaplayın.
2. @eq:smb-motzkin içindeki toplamla $M_4 = 9$ olduğunu kontrol edin.
3. Dört harfli $abcd$ kelimesinin 11 parantezlemesini listeleyin.
:::
