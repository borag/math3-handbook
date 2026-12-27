---
title: Büyük cap kümeleri
source: content/D7-extremal-combinatorics/09-polynomial-method/07-capm-constructions.md
source_hash: "57982304"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çarpımlar

Şimdi alttan bakıyoruz. $\mathbb{F}_3^{m+n}$ uzayının bir noktasını, $x \in \mathbb{F}_3^m$ ve $y \in \mathbb{F}_3^n$ olmak üzere bir $(x, y)$ ikilisi olarak yazarız.

::: proposition prop:capm-product (Cap kümelerinin çarpımları)
$A \subseteq \mathbb{F}_3^m$ ve $B \subseteq \mathbb{F}_3^n$, $m, n \ge 1$ olmak üzere, cap kümeleri olsun. O zaman $A \times B \subseteq \mathbb{F}_3^{m+n}$ bir cap kümesidir. Dolayısıyla $c(m + n) \ge c(m) \, c(n)$ olur.
:::

::: proof
$A \times B$ kümesinin üç noktası $(x, y), (x', y'), (x'', y'')$ için toplam 0 olsun. O zaman $x + x' + x'' = 0$ ve $y + y' + y'' = 0$ olur. $A$ ve $B$ için @eq:capm-all-equal gereğince $x = x' = x''$ ve $y = y' = y''$ elde ederiz. Dolayısıyla üç nokta eşittir.
:::

Çarpımlar oran için bir limit verir ve üst sınırdaki 3 çarpanını kaldırır.

::: corollary cor:capm-limit (Oranların limiti)
$\gamma = \lim_{n \to \infty} c(n)^{1/n}$ limiti vardır ve $c(n) \le \gamma^n \le 2.7552^n$ eşitsizliği bütün $n \ge 1$ için geçerlidir.
:::

::: proof
$\gamma$, bütün $c(n)^{1/n}$ oranlarının en küçük üst sınırı olsun. Bu sayı en çok 3'tür. $\varepsilon > 0$ olsun ve $c(m)^{1/m} \ge \gamma - \varepsilon$ olacak şekilde bir $m$ seçelim. $n \ge m$ için $n = qm + s$ yazalım; burada $0 \le s < m$ olur. @prop:capm-product önermesini $q$ kez, $s > 0$ için ayrıca $c(s) \ge 1$ eşitsizliğini kullanırız. Bu, $c(n) \ge c(m)^q$ verir, dolayısıyla $c(n)^{1/n} \ge c(m)^{q/n}$ olur. $n \to \infty$ için $\frac qn \to \frac 1m$ olur. Buna göre $c(n)^{1/n} \ge \gamma - 2 \varepsilon$ eşitsizliği bütün büyük $n$'ler için geçerlidir ve limit $\gamma$'dır.

$\gamma$'nın tanımı gereğince $c(n) \le \gamma^n$ eşitsizliği her $n$ için geçerlidir. @thm:capm-ellenberg-gijswijt gereğince $c(n)^{1/n} \le 3^{1/n} \cdot 2.7552$ olur. $n \to \infty$ için bu, $\gamma \le 2.7552$ verir.
:::

Demek ki herhangi bir boyuttaki her cap kümesi $\gamma$ için bir alt sınır verir: kendi oranını. Kesin değerler 6 boyutuna kadar bilinmektedir.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $c(n)$ | 2 | 4 | 9 | 20 | 45 | 112 |
| oran $c(n)^{1/n}$ | 2 | 2 | 2.0801 | 2.1147 | 2.1411 | 2.1955 |

$n \le 4$ için değerleri bu bölümde ispatlıyoruz (@ex:capm-plane, @prop:capm-small-caps, @exr:capm-dimension-four). 45 değeri Y. Edel, S. Ferret, I. Landjev ve L. Storme'ye [@edelferret2002], 112 değeri A. Potechin'e [@potechin2008] aittir. Bunların en büyük boylar olduğunu ispatlamıyoruz. Daha küçük cap kümelerinin çarpımları 5 boyutunda yalnızca $2 \cdot 20 = 40$, 6 boyutunda yalnızca $2 \cdot 45 = 90$ nokta verir.

## 112 noktalı bir cap kümesi

Sıradaki kuruluş, bir $x$ noktasının *desteğini*, yani $x_i \ne 0$ olan bütün $i$'lerin kümesini ve noktanın [ağırlık]{.idx} değerini, yani desteğin nokta sayısını kullanır.

::: example ex:capm-dimension-six (6 boyutunda 112 nokta)
$\mathcal{B}$, $[6]$ içindeki şu on üçlünün ailesi olsun:
$$ 123, \; 124, \; 135, \; 146, \; 156, \; 236, \; 245, \; 256, \; 345, \; 346 $$
Bu, $[6]$ içindeki üçlülerden oluşan ve üç taç yapraklı ayçiçeği içermeyen en büyük ailelerden biridir ve @exr:sunf-six-points alıştırmasından gelir. Listeye bakınca iki olgu görülür. Herhangi iki üçlü kesişir. Ayrıca dört noktalı 15 kümenin her biri, üçlülerin tam olarak ikisini içerir.

$A_1 \subseteq \mathbb{F}_3^6$, desteği $\mathcal{B}$'nin bir üçlüsü olan bütün noktalardan ve 1'e eşit koordinatlarının sayısı çift olan 6 ağırlıklı bütün noktalardan oluşsun. Bunlar $10 \cdot 2^3 + 2^5 = 112$ noktadır. $A_1$'in bir cap kümesi olduğunu gösterelim. $x, y, z \in A_1$ ve $x + y + z = 0$ olsun. Her koordinatta üç değer ya eşittir ya da bir sırayla $0, 1, 2$'dir. Dolayısıyla hiçbir koordinatta sıfırdan farklı değerlerin sayısı tam olarak bir değildir.

- *Üçünün de ağırlığı 6'dır.* O zaman hiçbir değer 0 değildir, dolayısıyla her koordinatta eşittirler ve $x = y = z$ olur.
- *İkisinin*, diyelim $x$ ve $y$'nin, *ağırlığı 6, $z$'nin ağırlığı 3'tür.* $z$'nin desteği üzerinde $x_i = y_i$, öteki üç koordinatta $x_i = -y_i$ olur. Orada $x_i, y_i$ değerlerinden tam olarak biri 1'dir. Dolayısıyla $x$'teki ve $y$'deki birlerin sayılarının toplamı, $3$ artı bir çift sayıdır. Ama her iki sayı da çifttir.
- *Birinin*, diyelim $x$'in, *ağırlığı 6'dır.* Her koordinatta $y$ ya da $z$ 0'dan farklıdır. Dolayısıyla $y$ ve $z$'nin iki üçlüsü $[6]$ kümesini örter ve ayrıktır. Ama $\mathcal{B}$'nin herhangi iki üçlüsü kesişir.
- *Üçünün de ağırlığı 3'tür.* $[6]$ kümesinin hiçbir noktası, üç üçlünün tam olarak birinde bulunmaz. Üçlülerin ikisi eşitse üçüncüsü de onlara eşittir. O zaman üç değerin hepsi üçlü üzerinde sıfırdan farklıdır, dolayısıyla $x = y = z$ olur. Üçlüler farklıysa birleşimlerinin noktaları toplam $9$ kez, her biri de en az iki kez sayılır. Dolayısıyla birleşimin en çok 4 noktası vardır ve $\mathcal{B}$'nin üç üçlüsü dört noktalı bir kümenin içinde bulunur. Bu olanaksızdır.
:::

$112^{1/6} = 2.1955$ oranı, daha küçük her boyutun oranından iyidir. Bu cap kümesinin kendisiyle çarpımlarının oranı aynıdır. Ama çarpımların bir birleşimi daha büyük olabilir.

::: proposition prop:capm-union (Çarpımların bir birleşimi)
$A_0, A_1, A_2 \subseteq \mathbb{F}_3^n$, aşağıdaki iki durumda $x + y + z \ne 0$ olacak şekilde cap kümeleri olsun:

1. $x, y \in A_0$ ve $z \in A_1 \cup A_2$;
2. $x \in A_0$, $y \in A_1$ ve $z \in A_2$.

$m \ge 1$ olsun. $1 \le i \le m$ için $U_i = A_1^{\,i-1} \times A_0 \times A_2^{\,m-i} \subseteq \mathbb{F}_3^{mn}$ olsun. (Üssü 0 olan bir çarpan yazılmaz.) O zaman $U_1, \dots, U_m$ kümeleri ikişer ikişer ayrıktır ve birleşimleri bir cap kümesidir.
:::

::: proof
$\mathbb{F}_3^{mn}$ uzayının bir noktasını, harfleri $\mathbb{F}_3^n$ içinde olan $m$ harfli bir kelime olarak yazarız. $x = y = z$ alınınca koşul 1, $A_0$'ın $A_1 \cup A_2$ kümesinden ayrık olduğunu gösterir, çünkü $3x = 0$ olur. $i < j$ için $i$ numaralı harf, $U_i$'nin kelimelerinde $A_0$'ın, $U_j$'nin kelimelerinde $A_1$'in içindedir. Dolayısıyla $U_i \cap U_j = \emptyset$ olur.

$x \in U_i$, $y \in U_j$ ve $z \in U_k$ olsun; ayrıca $x + y + z = 0$ ve $i \le j \le k$ olsun.

- $i = j = k$ ise her yerde üç harf aynı cap kümesindedir ve toplamları 0'dır. Dolayısıyla eşittirler ve $x = y = z$ olur.
- $i = j < k$ ise $i$ yerindeki harfler sırasıyla $A_0$, $A_0$ ve $A_1$ içindedir. Koşul 1 gereğince toplamları 0 değildir.
- $i < j = k$ ise $j$ yerindeki harfler sırasıyla $A_2$, $A_0$ ve $A_0$ içindedir. Bu, koşul 1 ile çelişir.
- $i < j < k$ ise $j$ yerindeki harfler sırasıyla $A_2$, $A_0$ ve $A_1$ içindedir. Bu, koşul 2 ile çelişir.

Dolayısıyla birleşim, @eq:capm-all-equal gereğince bir cap kümesidir.
:::

::: example ex:capm-dimension-150 (150 boyutunda daha iyi bir oran)
$A_1$'i @ex:capm-dimension-six örneğinden alalım. $A_2$, desteği $\mathcal{B}$'de olmayan on üçlüden biri olan bütün noktaların ve 6 ağırlıklı aynı 32 noktanın kümesi olsun. $A_0$, 1 ağırlıklı 12 noktanın kümesi olsun.

Öteki on üçlü, $\mathcal{B}$'deki üçlülerin tümleyenleridir, çünkü $\mathcal{B}$'nin herhangi iki üçlüsü kesişir. Dolayısıyla bunların hiçbir ikisi birbirinin tümleyeni değildir ve herhangi ikisi kesişir. Dört noktalı her küme dört üçlü içerir, dolayısıyla bunlardan ikisini içerir. Buna göre $A_1$ için verilen ispat $A_2$ için de geçerlidir. $A_0$ kümesi bir cap kümesidir: 1 ağırlıklı üç noktanın toplamı yalnızca bu noktalar eşitse 0'dır.

*Koşul 1.* 1 ağırlıklı iki noktanın toplamının ağırlığı en çok 2'dir. Dolayısıyla bu toplam, ağırlığı 3 ya da 6 olan bir $z$ noktası için $-z$ olamaz.

*Koşul 2.* $y \in A_1$ ve $z \in A_2$ olsun. $y + z$'nin ağırlığının 1 olmadığını gösterelim. Birinin ağırlığı 6, ötekinin ağırlığı 3 ise $y + z$ üç ya da daha çok koordinatta 0'dan farklıdır. Her ikisinin ağırlığı 3 ise üçlüleri farklıdır ve $y + z$, üçlülerin yalnızca birinde bulunan noktalarda, yani en az iki noktada, 0'dan farklıdır. Her ikisinin ağırlığı 6 olsun ve biri dışında bütün $i$'ler için $y_i = -z_i$ olduğunu varsayalım. Beş koordinatta $y_i, z_i$ değerlerinden tam olarak biri 1'dir, son koordinatta ise ya ikisi de 1'dir ya da hiçbiri 1 değildir. Dolayısıyla birlerin iki sayısının toplamı tektir, ama her iki sayı da çifttir.

@prop:capm-union gereğince $m$ çarpımın birleşiminin $m \cdot 12 \cdot 112^{m-1}$ noktası vardır ve boyut $6m$'dir. $m = 1$ ve $m = 2$ için bu, $112^m$'den kötüdür. $m = 9$ için oran $2.1940$, $m = 10$ için $2.1980$ olur ve bu sonuncusu $2.1955$ oranından iyidir. En iyi seçim $m = 25$'tir: $150$ boyutunda oran şudur:
$$ \big( 25 \cdot 12 \cdot 112^{24} \big)^{1/150} = 2.2099\ldots $$
:::

Y. Edel bunlara benzer üç küme ve çarpımları seçmenin daha iyi bir yolunu kullandı ve 2004'te $2.2173$ oranına ulaştı [@edel2004]. Bu, neredeyse yirmi yıl boyunca rekor olarak kaldı. F. Tyrrell 2023'te bunu $2.2180$ oranına yükseltti [@tyrrell2023]. 2024'te B. Romera-Paredes ve başkaları $2.2202$ oranını yayımladı [@romeraparedes2024]. Kümeleri kuran bir programı bir bilgisayara arattılar ve aramayı bir dil modeli yönlendirdi. Bu üç oranı ispatsız veriyoruz.

::: pitfall pit:capm-rate-not-size (Daha iyi bir oran yüksek bir boyut ister)
2.2099 oranı, 6 boyutunda $2.2099^6 = 116$ noktalı bir cap kümesinin var olduğunu söylemez. 150'nin katı olan $n$'ler için en az $2.2099^n$ noktalı cap kümelerinin var olduğunu söyler. 6 boyutundaki en büyük cap kümesinin 112 noktası vardır. Küçük $n$ için $c(n)$ sayısı $\gamma^n$'den çok daha küçük olabilir.
:::

::: check chk:capm-constructions
1. Çarpımlar, tablodan yararlanarak $c(7)$ ve $c(10)$ için hangi alt sınırı verir?
2. $[6]$ kümesinin $\mathcal{B}$'de olmayan on üçlüsünü bulun.
3. @prop:capm-union içindeki koşul 1 neden hem $A_1$ hem $A_2$ için istenir? Her biri nerede kullanılır?
:::
