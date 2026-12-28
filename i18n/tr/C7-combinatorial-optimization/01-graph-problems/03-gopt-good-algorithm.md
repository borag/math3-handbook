---
title: İyi bir algoritma nedir
source: content/C7-combinatorial-optimization/01-graph-problems/03-gopt-good-algorithm.md
source_hash: "a743d233"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üstele karşı polinom

Bir bilgisayarın saniyede $10^9$ adım yaptığını varsayın. 20 kasaba için yaklaşık $6 \cdot 10^{16}$ tur vardır ve her biri için bir adım neredeyse iki yıl sürer. $n^3$ adımlı bir algoritma 20 kasabayı 8000 adımda, 1000 kasabayı ise bir saniyede bitirir. @fig:gopt-growth turları üç polinomla karşılaştırır.

::: figure fig:gopt-growth {fig=c7-gopt-growth width=0.85}
$n$ kasaba için turların sayısı $(n-1)!/2$ (üzerinde noktalar olan düz çizgi) ile $n^2$ (noktalardan oluşan çizgi), $n^3$ (kesikli) ve $n^5$ (ince düz çizgi) polinomları, logaritmik ölçekte. Turlar $n^2$'yi $n = 6$'da, $n^3$'ü $n = 7$'de ve $n^5$'i $n = 10$'da geçer.
:::

Daha büyük bir kuvvet kesişme noktasını sağa kaydırır ve başka hiçbir şeyi değiştirmez. Bu yüzden D12, girdinin büyüklüğüne göre polinom zamanda çalışan bir algoritmaya hızlı der (@def:npc-class-p). $n^{50}$ adımlı bir algoritma polinom zamanlıdır ve uygulamada işe yaramaz, dolayısıyla bu sözcük kaba bir süzgeçtir. Ama bilgisayara bağlı değildir.

## Uzun sayılarla adımlar

Maliyetlerle çalışan bir algoritmanın adımlarını saymanın iki yolu vardır. Bitler üzerindeki işlemleri sayabilirsiniz. Ya da aritmetik adımları sayabilirsiniz; burada iki sayının bir toplaması, uzunlukları ne olursa olsun, bir adımdır. İkinci sayım bir programa daha yakındır. Ne zaman dürüsttür?

2 sayısıyla başlayın ve tekrar tekrar karesini alın.
$$
2, \quad 4, \quad 16, \quad 256, \quad 65536, \quad 4294967296, \quad \dots
$$
$k$ adımdan sonra sayı $2^{2^k}$'dir ve $2^k + 1$ ikili basamağı vardır. 8 adımdan sonra 257 basamağı vardır. 40 adımdan sonra $10^{12}$'den fazla basamağı vardır; bu, sıradan bir bilgisayarın belleğine sığandan fazladır. Demek ki aritmetik adımlar için bir sınır yeterli değildir. Sayıların uzunluğu için de bir sınır gerekir.

::: definition def:gopt-strongly-polynomial (Güçlü polinom zamanlı algoritma) {lean="none: Mathlib has no model of arithmetic steps with a bound for the size of the numbers"}
Bir algoritmanın girdisinde $N$ öğe bulunsun; burada her köşe, her ayrıt, her eleman ve her rasyonel sayı bir öğedir. Aritmetik adım, iki rasyonel sayının bir toplaması, çıkarması, çarpması, bölmesi ya da karşılaştırmasıdır. Şu koşulları sağlayan $p$ ve $q$ polinomları varsa algoritmaya **güçlü polinom zamanlı algoritma** (strongly polynomial algorithm) denir:

1. aritmetik adımların ve bütün öbür adımların sayısı en çok $p(N)$'dir;
2. büyüklüğü $L$ olan her rasyonel girdi için, çalışmadaki her sayının büyüklüğü en çok $q(L)$'dir.
:::

Birinci koşuldaki sınır, 5'lik bir maliyet için de beş milyonluk bir maliyet için de aynıdır. Öbür adımlar, D12'nin kelime RAM'inde olduğu gibi (@def:amz-word-ram) adresler, listeler ve köşeler üzerindeki adımlardır.

Güçlü polinom zamanlı bir algoritma polinom zamanda çalışır. Bunu görmek için $N \le L$ olduğuna dikkat edin. En çok $p(L)$ adımın her biri, en çok $q(L)$ bitlik sayılarla çalışır. Okulda öğrenilen yöntemler, her sonucun Öklid algoritmasıyla sadeleştirilmesiyle birlikte, bitler üzerinde polinom sayıda adım alır.

Yuvarlama burada bir aritmetik adım *değildir*. $\lfloor x \rfloor$ fonksiyonuyla bir program uzun bir sayıyı bitlerine ayırabilir ve o zaman uzun sayılar üzerindeki birkaç adım çok sayıda adımın işini görebilir. Yuvarlama yapan bir algoritma yine de polinom zamanlı olabilir, ama @def:gopt-strongly-polynomial onu kapsamaz.

- Dijkstra, Kruskal ve Floyd ile Warshall algoritmaları (@thm:gra-floyd-warshall) güçlü polinom zamanlıdır. Toplama ve karşılaştırma yaparlar. Hiçbir döngünün maliyeti negatif değilse bir çalışmadaki her sayı en çok $2n$ maliyetin toplamıdır, dolayısıyla kısadır.
- En büyük ortak bölen için Öklid algoritması polinom zamanlıdır. Güçlü polinom zamanlı değildir: girdide 2 sayı vardır ve adım sayısı bunların uzunluğuyla büyür.

## Yok etme sayılarını kısa tutar

Yok etme, $n$ doğrusal denklemlik bir sistemi yaklaşık $n^3$ aritmetik adımda çözer (@prop:elimination-count). Her pivot çarpar ve çıkarır. Sayılar, ardışık kare almadaki gibi büyür mü?

::: example ex:gopt-elimination (Üç pivot)
Şu matrisi alın:
$$
A = \begin{pmatrix} 2 & 1 & 1 & 3 \\ 1 & 3 & 2 & 1 \\ 1 & 1 & 4 & 2 \\ 3 & 2 & 1 & 5 \end{pmatrix}.
$$
İlk pivot 2'dir ve alttaki satırlar şu hâle gelir:
$$
\begin{pmatrix} 0 & \tfrac{5}{2} & \tfrac{3}{2} & -\tfrac12 \\[2pt] 0 & \tfrac12 & \tfrac72 & \tfrac12 \\[2pt] 0 & \tfrac12 & -\tfrac12 & \tfrac12 \end{pmatrix}, \qquad\text{sonra}\qquad \begin{pmatrix} 0 & 0 & \tfrac{16}{5} & \tfrac35 \\[2pt] 0 & 0 & -\tfrac45 & \tfrac35 \end{pmatrix}, \qquad\text{sonra}\qquad \begin{pmatrix} 0 & 0 & 0 & \tfrac34 \end{pmatrix}.
$$
İkinci aşamanın paydaları $2 \cdot 2 \cdot 5 = 20$ olabilirdi, oysa yalnızca 5'tir. Paydalar determinantlardan gelir. $A$'nın sol üst köşesindeki 1, 2, 3 ve 4 satırlı karelerin determinantları 2, 5, 16 ve 12'dir. Pivotlar $\frac{2}{1}$, $\frac{5}{2}$, $\frac{16}{5}$ ve $\frac{12}{16} = \frac34$ oranlarıdır. $-\frac45$ elemanı aynı kurala uyar: 1, 2, 4 numaralı satırların ve 1, 2, 3 numaralı sütunların determinantı $-4$'tür.
:::

Bir matrisin *alt determinant*ı, matrisin kare bir parçasının determinantıdır: herhangi bir sırayla $k$ satır ve $k$ sütun seçersiniz. $k = 0$ için bu 1'dir. Elemanları kısa olan bir matrisin alt determinantları kısadır. Bütün elemanlar, $B \ge 1$ olmak üzere, mutlak değeri en çok $B$ olan tam sayılarsa @thm:det-formula içindeki formülde $k$ elemanın $k!$ çarpımı vardır, dolayısıyla
$$
\lvert \det \rvert \le k!\, B^k \le (kB)^k ,
$$ {#eq:gopt-det-size}
olur ve büyüklük en çok $k \log_2(kB) + 3$ bittir.

::: theorem thm:gopt-gauss (Yok etme güçlü polinom zamanlıdır) {lean="none: Mathlib has no elimination with a bound for the size of the entries"}
$A$ rasyonel bir $m \times n$ matrisi ve $r = \min(m, n)$ olsun. Satır değişimli yok etme, $A$'yı en çok $2mnr + mn$ aritmetik adımda basamak biçimine getirir. Her pivottan sonra matrisin her elemanı, $A$'nın iki alt determinantının oranıdır. Demek ki yok etme güçlü polinom zamanlıdır.
:::

::: proof
*Madde 1: adımlar.* Algoritma sütunlardan sırayla geçer. Her sütunda, önceki pivot satırlarının altındaki elemanları 0 ile karşılaştırır; bu en çok $m$ karşılaştırma, bütün sütunlarda en çok $mn$ karşılaştırma alır. Sıfırdan farklı bir eleman bulursa onun satırını yukarı getirir ve onu pivot yapar. Sonra alttaki, sayısı $m$'den az olan satırların her biri çarpan için bir bölme, ayrıca en çok $n - 1$ çarpma ve $n - 1$ çıkarma alır. Bu, bir pivot için $2mn$ adımdan azdır. En çok $r$ pivot vardır.

*Madde 2: elemanlar.* $k$ pivottan sonraki matrise bakın. $i_1, \dots, i_k$ pivot satırlarının, pivotların sırasıyla, $A$'daki numaraları, $j_1 < \dots < j_k$ ise pivot sütunları olsun. $p_1, \dots, p_k$ pivotlar olsun. Pivot satırı olmayan ve $A$'daki numarası $i$ olan bir satır ile bir $j$ sütunu alın. $x$, bu satır ve sütundaki şimdiki eleman olsun.

Şimdiki matrisin, bu sırayla $i_1, \dots, i_k, i$ satırlarından ve $j_1, \dots, j_k, j$ sütunlarından oluşan kare parçasını düşünün. Algoritma $i_l$ satırını yalnızca $i_1, \dots, i_{l-1}$ satırlarının katlarını, $i$ satırını ise yalnızca $i_1, \dots, i_k$ satırlarının katlarını ekleyerek değiştirdi. Demek ki işlemler bu satırların içinde kalır. Bu parçanın determinantını değiştirmezler (@thm:det-elimination) ve determinant hâlâ $A$'nın aynı parçasının determinantıdır. Her pivotun altındaki elemanlar 0'dır, dolayısıyla parça, köşegeni $p_1, \dots, p_k, x$ olan bir üst üçgensel matristir. @prop:triangular-det gereğince determinantı $p_1 \cdots p_k\, x$'tir. Aynı akıl yürütme, $i$ satırı ve $j$ sütunu olmadan, determinantı $p_1 \cdots p_k \ne 0$ olan bir parça verir. Dolayısıyla
$$
x = \frac{\det A[i_1, \dots, i_k, i;\ j_1, \dots, j_k, j]}{\det A[i_1, \dots, i_k;\ j_1, \dots, j_k]} ,
$$ {#eq:gopt-entry}
olur; burada köşeli ayraçlar satırları ve sütunları listeler. Bir pivot satırının elemanları kendi pivotundan sonra değişmez, dolayısıyla daha küçük bir $k$ ile bu biçimdedirler.

*Madde 3: büyüklük.* Önce $A$'nın elemanları, $B \ge 1$ olmak üzere, mutlak değeri en çok $B$ olan tam sayılar olsun. @eq:gopt-entry içindeki pay ve paydanın en çok $r$ satırı vardır, dolayısıyla @eq:gopt-det-size gereğince her biri en çok $r \log_2(rB) + 3$ bittir. En sade biçimdeki oran daha uzun değildir. Bir çarpan, bir sütunun iki elemanının oranıdır ve bu elemanların @eq:gopt-entry içindeki paydaları aynıdır. Demek ki o da iki alt determinantın oranıdır. Algoritmanın çıkardığı bir çarpım, bir elemanın adımdan önceki ve sonraki değerlerinin farkıdır, dolayısıyla büyüklüğünün aynı türden bir sınırı vardır. $r$, $\log_2 B$ ve $\log_2 r$ girdinin $L$ büyüklüğünü aşmadığından bütün bu sınırlar $L$'nin polinomlarıdır.

Rasyonel elemanlar için $D$ bütün paydaların çarpımı olsun. Bu çarpım en çok $L$ bittir ve $DA$, elemanları en çok $2L$ bit olan tam sayılı bir matristir. $DA$'nın yok etmesinde çarpanlar aynıdır ve elemanlar, $A$ için olan elemanların $D$ katıdır. Demek ki $A$ için olan elemanların büyüklüğü de polinomdur.
:::

Bir program ayrıca sayıları en sade biçimde tutmalıdır. Bu yapılmazsa, gösterdikleri sayı kısa olsa bile, pay ve payda ardışık kare almadaki gibi büyüyebilir. @fig:gopt-squaring, 8 satırlı bir matris için iki çalışmayı da gösterir. Program, tek basamaklı sayılar olan elemanlarını küçük bir üreteçle oluşturur. En sade biçimde en uzun eleman 37 bittir. Sadeleştirme yapılmazsa 27 809 bittir. Nedenini @exr:gopt-fractions alıştırmasında bulursunuz. Bir kesrin sadeleştirilmesi Öklid algoritmasını gerektirir. Bu, bitler üzerinde polinom bir iştir ve aritmetik adımlar onu saymaz. @exr:gopt-bareiss alıştırmasında, yalnızca tam sayılarla yapılan ve ortak bölen gerektirmeyen bir yok etme görürsünüz.

::: figure fig:gopt-squaring {fig=c7-gopt-squaring width=0.85}
$k$ adımdan sonra en uzun sayının bit sayısı, logaritmik ölçekte. Kareli kesikli çizgi: 2'nin ardışık kareleri, 8 adımdan sonra 257 bit. Üçgenli, noktalardan oluşan çizgi: $8 \times 8$ bir matrisin kesirler sadeleştirilmeden yok etmesi, 7 pivottan sonra 27 809 bit. Üzerinde noktalar olan düz çizgi: en sade biçimde aynı yok etme, en çok 37 bit. Kesirlerde pay ve payda birlikte sayılır.
:::

Yok etme, basamak biçiminden fazlasını verir. $Ax = b$'yi çözmek için onu $[A \mid b]$ matrisine uygulayın ve pivotu olmayan bilinmeyenleri 0 alın. Öbür bilinmeyenler o zaman son satırdan yukarı doğru birbiri ardına gelir. Cramer kuralı gereğince bunlar, $[A \mid b]$'nin alt determinantlarının ortak bir $d$ paydalı oranlarıdır. Bir satırın elemanlarının da ortak bir $d'$ paydası vardır. Demek ki çarpımların bütün kısmi toplamlarının paydası $d d'$'dür ve payları da kısadır. Dolayısıyla rasyonel bir matrisin rankı, bir çözümü, determinantı ve tersi için güçlü polinom zamanlı algoritmalar vardır.

Polinom zamanlı bir algoritması olan her problem için güçlü polinom zamanlı bir algoritma var mıdır? Doğrusal programlar için, hakem incelemesinden geçmiş bir makalede güçlü polinom zamanlı bir algoritma bilinmiyor. Bölüm 2'nin notları Aralık 2026'daki durumu verir.

::: check chk:gopt-good-algorithm
1. Bir algoritma $n$ sayının en büyüğünü $n - 1$ karşılaştırmayla bulur. Güçlü polinom zamanlı mıdır?
2. Bir program $x_1, \dots, x_n$ listesini okur ve $y = 2$ ile başlar. $i$. turda $y$'ye $y \cdot y + x_i$ yeni değerini verir. Tanımın hangi koşulu bozulur?
3. @ex:gopt-elimination içinde, birinci aşamanın $\frac72$ elemanını $A$'nın iki alt determinantının oranı olarak yazın.
:::
