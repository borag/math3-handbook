---
title: Köşeler ve aritmetik diziler
source: content/D7-extremal-combinatorics/05-counting-removal/04-rmvl-corners.md
source_hash: "2af283ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[n]^2 = \{1, \dots, n\}^2$ kare ızgarasının bazı noktalarını işaretleyin. *Köşe*, $d > 0$ bir doğal sayı olmak üzere $(x, y)$, $(x + d, y)$, $(x, y + d)$ noktalarından oluşan üç noktalı bir kümedir. Köşe oluşturmadan kaç nokta işaretleyebiliriz?

::: example ex:rmvl-grid-four (16 noktalı ızgara)
$[4]^2$ içinde cevap 11'dir. @fig:rmvl-corners (b), köşe içermeyen 11 işaretli noktayı gösterir. Üst sınır için 16 noktanın 15'ini beş ayrık köşeyle örteriz:
$$ \begin{aligned} &(1,1), (2,1), (1,2); \qquad (3,1), (4,1), (3,2); \qquad (1,3), (2,3), (1,4); \\ &(3,3), (4,3), (3,4); \qquad (2,2), (4,2), (2,4) . \end{aligned} $$
İlk dördünde $d = 1$, sonuncusunda $d = 2$'dir. Köşe içermeyen işaretli bir küme bunların her birinde en az bir noktayı dışarıda bırakır, bu yüzden en çok $16 - 5 = 11$ noktası vardır.
:::

İşaretli noktaların payı $n = 4$ için $\frac{11}{16}$'dır. Büyük $n$ için bu pay 0'a yakınsar.

::: theorem thm:rmvl-corners (Köşeler teoremi, Ajtai ve Szemerédi)
Her $\varepsilon > 0$ için şu özelliği taşıyan bir $n_0$ vardır. Bütün $n \ge n_0$ için, en az $\varepsilon n^2$ noktası olan her $A \subseteq [n]^2$ kümesi, $d > 0$ bir doğal sayı olmak üzere $(x, y)$, $(x + d, y)$, $(x, y + d)$ biçiminde üç nokta içerir.
:::

Bu teoreme **köşeler teoremi** (corners theorem) denir. Aşağıdaki ispat J. Solymosi'nindir [@solymosi2003]. Planı şudur: doğruları bir çizgenin köşeleri olarak kullanırız. Düşey doğruları, yatay doğruları ve $x + y = s$ köşegenlerini alın. İki doğru $A$'nın bir noktasında kesişiyorsa komşudur. $A$'nın her noktası her türden bir doğru üzerindedir, bu yüzden bir üçgen verir. Başka üçgen yoksa, çizgenin üçgen sayısı, ayrık üçgenlerinin sayısına göre gereğinden azdır. Başka bir üçgen ise, belki negatif bir $d$ ile, bir köşedir. @fig:rmvl-corners (a) böyle bir üçgeni gösterir. $A$'nın simetrik bir alt kümesi işareti düzeltir.

::: figure fig:rmvl-corners {fig=d7-rmvl-corners width=1}
(a) 36 noktalı bir ızgara. Bir düşey doğru, bir yatay doğru ve bir köşegen, $(2, 2)$, $(5, 2)$ ve $(2, 5)$ olmak üzere üç noktada kesişir. Bu noktalar $d = 3$ olan bir köşe oluşturur. (b) 11 işaretli noktası olan ve köşe içermeyen $[4]^2$ ızgarası. Beş üçgen, @ex:rmvl-grid-four içindeki ayrık köşelerdir. Her birinin, küçük bir halka olarak çizilmiş işaretsiz bir noktası vardır.
:::

::: proof
$\varepsilon \le 1$ olduğunu varsayabiliriz.

*Simetrik bir alt küme.* Bir $z$ doğal sayı ikilisi için $A_z = A \cap (z - A)$ olsun; bu, $z - p \in A$ olan bütün $p \in A$ noktalarının kümesidir. $\lvert A_z \rvert$ sayılarının bütün $z$ üzerinden toplamı $A$'nın noktalarının sıralı ikililerini sayar, bu yüzden $\lvert A \rvert^2 \ge \varepsilon^2 n^4$'tür. Yalnızca koordinatları 2 ile $2n$ arasında olan $(2n - 1)^2 < 4n^2$ tane $z$ vektörü katkı verir. Dolayısıyla bir $B = A_z$ kümesinin, $\eta = \frac{\varepsilon^2}{4}$ olmak üzere, en az $\eta n^2$ noktası vardır. $p \in B$ ise $z - p \in B$ olur.

*Çizge.* $G$, köşeleri $1 \le a, b \le n$ olmak üzere $n$ tane $x = a$ doğrusu ve $n$ tane $y = b$ doğrusu ile $2 \le s \le 2n$ olmak üzere $2n - 1$ tane $x + y = s$ doğrusu olan çizge olsun. $N = 4n - 1$, köşelerinin sayısı olsun. Farklı türden iki doğru bir noktada kesişir ve bu nokta $B$'deyse bu doğrular komşudur. $B$'nin her noktası bu doğruların üçünün üzerindedir ve bu üç doğru bir üçgen oluşturur. Farklı noktaların üçgenlerinin ortak ayrıtı yoktur, çünkü bir ayrıt, doğrularının kesiştiği noktayı belirler.

*Başka bir üçgen.* Demek ki $G$'nin bütün üçgenlerini yok etmek için en az $\lvert B \rvert \ge \eta n^2$ silme gerekir. $N^2 < 16 n^2$ olduğundan bu, $\frac{\eta}{16} N^2$'den fazladır. $\frac{\eta}{16}$ için @thm:rmvl-triangle-removal gereğince, yalnızca $\varepsilon$'a bağlı öyle bir $\delta > 0$ vardır ki $G$'nin $\delta N^3 \ge 27 \delta n^3$'ten fazla üçgeni vardır. $B$'nin noktaları bunların en çok $n^2$ tanesini verir. Dolayısıyla $n \ge n_0 = \lceil \frac{1}{27 \delta} \rceil$ için $G$'nin, doğrularının ortak noktası olmayan bir üçgeni vardır. Bu doğrular $x = a$, $y = b$ ve $x + y = s$ olsun ve $d = s - a - b$ olsun. O zaman $d \ne 0$ olur ve şu üç kesişim noktası
$$ (a, b), \qquad (a, s - a) = (a, b + d), \qquad (s - b, b) = (a + d, b) $$
$B$'dedir.

*İşaret.* $d > 0$ ise bu noktalar $A$'da bir köşedir. $d < 0$ ise $B$'yi kendisine götüren $p \mapsto z - p$ dönüşümünü uygularız. $(a', b') = z - (a, b)$ ile görüntüler $(a', b')$, $(a', b' - d)$ ve $(a' - d, b')$ olur. Bu, $A$'da $-d > 0$ olan bir köşedir.
:::

::: pitfall pit:rmvl-corner-sign ($d$'nin işareti)
Bir küme, bu üç noktayı negatif bir $d$ ile içerip pozitif hiçbir $d$ ile içermeyebilir. $[3]^2$ içinde $(1,3), (2,3), (3,3), (1,2), (3,2), (2,1), (3,1)$ noktalarını alın. Köşe yoktur, ama $(3,3)$, $(2,3)$, $(3,2)$ noktaları $d = -1$ ile bu biçimdedir. Bu yüzden ispatın son adımı gereklidir.
:::

## Roth teoremi

Bir köşegen boyunca izdüşüm aldığımızda bir köşe bir aritmetik diziye dönüşür.

::: corollary cor:rmvl-roth (Roth)
Her $\varepsilon > 0$ için öyle bir $n_0$ vardır ki bütün $n \ge n_0$ için, en az $\varepsilon n$ elemanı olan her $S \subseteq \{1, \dots, n\}$ kümesi, $d > 0$ olan bir aritmetik dizinin $a$, $a + d$, $a + 2d$ üç terimini içerir. Başka bir deyişle, $r_3(n) = o(n)$.
:::

::: proof
$A$, $x - y \in S$ olan bütün $(x, y) \in [2n]^2$ noktalarının kümesi olsun. Her $s \in S$ ve her $y \in \{1, \dots, n\}$ için $(s + y, y)$ noktası $A$'dadır. Dolayısıyla $\lvert A \rvert \ge n \lvert S \rvert \ge \varepsilon n^2 = \frac{\varepsilon}{4} (2n)^2$ olur. Büyük $n$ için $A$ kümesi, $\frac{\varepsilon}{4}$ için @thm:rmvl-corners gereğince, $d > 0$ olan bir $(x, y)$, $(x + d, y)$, $(x, y + d)$ köşesi içerir. Koordinatların farkları $x - y$, $x - y + d$ ve $x - y - d$'dir. Demek ki $S$, $x - y - d$, $x - y$, $x - y + d$ aritmetik dizisini içerir.
:::

::: example ex:rmvl-density-needed ($n$ ne kadar büyük olmalı?)
$\varepsilon = \frac{1}{2}$ için en iyi $n_0$, $r_3(n)$ değerlerinden elde edilir. @sec:rmvl-computing kısmındaki tablo $r_3(14) = 8 \ge \frac{14}{2}$, $r_3(16) = 8 = \frac{16}{2}$ ve $17 \le n \le 24$ için $r_3(n) < \frac{n}{2}$ verir. Daha büyük $n$ değerleri de istisna değildir, çünkü @eq:rmvl-subadditive gereğince $r_3(n + 8) \le r_3(n) + r_3(8) = r_3(n) + 4$ olur. Dolayısıyla $n_0 = 17$'dir. Düzenlilik lemmasıyla yapılan ispat, kimsenin yazamayacağı bir sayı verir.
:::

## Daha uzun aritmetik diziler ve Fourier analizi {#sec:rmvl-d8-link}

Roth'un 1953 tarihli ispatı çizge kullanmaz. Bir $S$ kümesindeki aritmetik dizilerin sayısını, aynı yoğunluktaki rastgele bir kümedeki sayıyla karşılaştırır. Fark, $S$'nin Fourier katsayıları üzerinden bir toplamdır. Bir katsayı büyükse $S$, uzun bir aritmetik dizi üzerinde daha yoğundur ve orada yeniden başlanır. Bu, çıkarma lemmasından çok daha iyi bir sınır verir. 2023'te Z. Kelley ve R. Meka, $r_3(n)$ için, Behrend'in @eq:rmvl-behrend alt sınırına benzer biçimde bir üst sınır ispatladı [@kelleymeka2023].

E. Szemerédi 1975'te, yoğun bir doğal sayı kümesinin her uzunlukta aritmetik dizi içerdiğini ispatladı [@szemeredi1975]. Düzenlilik lemması bu ispatta bir araç olarak doğdu. Bu bölümün yolu da oraya götürür. Dört terim için doğruların yerine düzlemler, çizgenin yerine de her ayrıtında üç köşe olan bir hiperçizge konur. Sonra işi, @sec:rmvl-testing kısmında ifade ettiğimiz, hiperçizgeler için bir çıkarma lemması yapar. D8 Toplamsal Kombinatorik, Roth teoremini Fourier analiziyle ispatlar, Behrend'in kümelerini kurar ve daha uzun aritmetik dizileri ele alır.

::: check chk:rmvl-corners
1. İspattaki çizgenin hangi üç doğrusu $(2, 3)$ noktasına aittir? Bunların hangi ayrıtları vardır?
2. $S = \{1, 2, 4\}$ kümesinin aritmetik dizi oluşturan üç terimi yoktur. @cor:rmvl-roth ispatındaki $A$ kümesinin $n = 4$ için kaç noktası vardır?
3. Doğrularının ortak noktası olmayan bir üçgen için $d$ neden 0 değildir?
:::
