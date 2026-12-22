---
title: Alıştırmalar
source: content/D2-combinatorics/02-lgv/exercises.md
source_hash: "5ca69fe3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lgv-small-matrices {level=1}
1. Kafeste $A_1 = (0, 1)$, $A_2 = (1, 0)$ kaynakları ve $B_1 = (2, 3)$, $B_2 = (3, 2)$ hedefleri için yol matrisini ve determinantını bulun.
2. $y$ yüksekliğindeki her E adımına $q^y$ ağırlığını, her N adımına 1 ağırlığını verin. $(0, 0)$ noktasından $(2, 2)$ noktasına giden altı yolu ağırlıklarıyla listeleyin ve $m\bigl((0, 0), (2, 2)\bigr)$ değerini bulun.
:::

::: exercise exr:lgv-bareiss-run {level=1}
@alg:lgv-bareiss algoritmasını @fig:lgv-path-matrix içindeki $M$ yol matrisi üzerinde elle çalıştırın. Her adımdan sonra matrisi yazın ve sonucun 6 olduğunu kontrol edin.
:::

::: exercise exr:lgv-pascal-matrix {level=1}
$\det \bigl(\binom{i+j}{i}\bigr)_{i,j=0}^{2}$ değerini hesaplayın. Sonra $i, j = 0, 1, 2$ için $(-i, 0)$ kaynaklarını ve $(0, j)$ hedeflerini alın, yol matrisinin bu matris olduğunu kontrol edin ve kesişmeyen bir aile çizin.
:::

::: exercise exr:lgv-hexagon-count {level=1}
1. $H(1, 1, 1)$ için iki eşkenar dörtgen döşemesini çizin; bunların gösterdiği küpleri ve düzlem bölüntülerini de çizin.
2. $2 \times 2 \times 2$ kutusundaki düzlem bölüntülerini $\pi_{11} + \pi_{12} + \pi_{21} + \pi_{22}$ değerine göre sayın ve toplam sayının 20 olduğunu kontrol edin.
:::

::: exercise exr:lgv-tableau-small {level=1}
Biçimi $(2, 2)$ olan ve elemanları en çok 3 olan yarı standart tabloları listeleyin ve sayılarını @eq:lgv-tableau-det ile karşılaştırın.
:::

::: exercise exr:lgv-one-row {level=2}
$\operatorname{PP}(1, b, c) = \binom{b + c}{b}$ eşitliğini iki yolla gösterin: @prop:lgv-plane-partition-tiling içindeki kafes yoluyla ve $H(1, b, c)$ eşkenar dörtgen döşemeleriyle.
:::

::: exercise exr:lgv-swap-involution {level=2}
1. Bir yol ailesinin ve onun @thm:lgv-lemma ispatındaki kuyruk değişimi altındaki görüntüsünün, iki ya da daha fazla yol üzerinde bulunan köşelerinin kümesinin aynı olduğunu gösterin.
2. Kuralı değiştirin: $i$ ispattaki gibi olsun, $j$, $P_j$ yolunun $P_i$ ile kesiştiği en küçük indis olsun ve $P_i$ ile $P_j$'nin son ortak köşesinde kuyrukları değiştirin. Bunun bir involüsyon olmadığını üç kafes yoluyla gösterin.
:::

::: exercise exr:lgv-log-concave {level=2}
1. $m > k \ge 0$ için $\binom{m}{k}^2 \ge \binom{m-1}{k} \binom{m+1}{k}$ eşitsizliğini gösterin; böylece Pascal üçgeninin bir sütununun log-içbükey olduğunu görün. $(0, 1)$, $(0, 0)$ kaynaklarını ve $(k, m - k + 1)$, $(k, m - k)$ hedeflerini kullanın.
2. $1 \le k \le l < n$ için $\binom{n}{k} \binom{n}{l} \ge \binom{n}{k-1} \binom{n}{l+1}$ eşitsizliğini gösterin.
:::

::: exercise exr:lgv-hankel-shifted {level=2 compute=true}
$A_i = (-2i, 0)$ kaynaklarıyla ve $B_j = (2j + 2, 0)$ hedefleriyle $\det(C_{i+j+1})_{i,j=0}^{n-1} = 1$ eşitliğini ispatlayın. Sonra $n \le 4$ için $\det(C_{i+j+2})_{i,j=0}^{n-1} = n + 1$ eşitliğini bilgisayarla kontrol edin.
:::

::: exercise exr:lgv-other-involution {level=3 lean=true}
@thm:lgv-lemma teoremini başka bir involüsyonla ispatlayın. Bir topolojik sıra sabitleyin. İki yolun kesiştiği bir ailede $v$, bu sırada iki ya da daha fazla yol üzerinde bulunan ilk köşe olsun. $i < j$, $v$ köşesinden geçen yolların en küçük iki indisi olsun ve $P_i$ ile $P_j$'nin kuyruklarını $v$ köşesinde değiştirin. Bu dönüşümün ağırlığı koruyan ve işareti ters çeviren bir involüsyon olduğunu gösterin.
:::

::: lean exr:lgv-other-involution
:::

::: exercise exr:lgv-macmahon-two {level=3 compute=true}
$a = 2$ için @eq:lgv-macmahon eşitliğinin iki tarafının da şu sayıya eşit olduğunu gösterin:
$$ \binom{b + c}{b} \frac{(b + c + 1)!}{(b + 1)!\,(c + 1)!} . $$
Sonucu $b, c \le 6$ için `PlanePartitions` ile kontrol edin.
:::

::: exercise exr:lgv-motzkin-hankel {level=3 compute=true}
1. $n \le 12$ için $\det(M_{i+j+1})_{i,j=0}^{n-1}$ değerini hesaplayın ve örüntüyü bulun.
2. $n = 2$ için, Motzkin çizgesinde $(0, 0)$, $(-1, 0)$ kaynakları ve $(1, 0)$, $(2, 0)$ hedefleri için bütün kesişmeyen aileleri işaretleriyle birlikte bulun.
:::

::: exercise exr:lgv-shape-two-one {level=3}
Elemanları en çok $n$ olan $(2, 1)$ biçimli $n(n^2 - 1)/3$ tane yarı standart tablo olduğunu @thm:lgv-tableau-count ile ve doğrudan sayarak gösterin.
:::

::: exercise exr:lgv-binomial-determinants {level=4 source=gessel1985}
$0 \le a_1 < \dots < a_k$ ve $0 \le b_1 < \dots < b_k$ tam sayılar olsun. $\det\bigl(\binom{a_i}{b_j}\bigr)_{i,j=1}^{k} \ge 0$ olduğunu ve bu determinantın ancak ve ancak bütün $i$ için $b_i \le a_i$ ise pozitif olduğunu gösterin.
:::

::: exercise exr:lgv-calissons {level=4 source=david1989}
$H(a, b, c)$'nin her eşkenar dörtgen döşemesinde üç türün eşkenar dörtgenlerinden $ab$, $bc$ ve $ca$ tane bulunduğunu gösterin. Sonra herhangi iki döşemenin, her biri kenarı 1 olan küçük bir altıgenin üç eşkenar dörtgenini $180°$ döndüren bir hamle dizisiyle birbirine bağlandığını gösterin.
:::

::: exercise exr:lgv-karlin-mcgregor {level=4 source=karlin1959}
$k$ yürüyen, $x_1 < \dots < x_k$ çift tam sayılarından başlasın. Her zaman adımında her yürüyen, ötekilerden bağımsız olarak, her biri $\frac{1}{2}$ olasılıkla $+1$ ya da $-1$ kadar hareket etsin. $p_t(x, y)$, bir yürüyenin $t$ adımda $x$'ten $y$'ye gitme olasılığı olsun. Yürüyenlerin $t$ anında $y_1 < \dots < y_k$ noktalarında bitmesi ve hiçbir ikisinin hiçbir anda aynı yerde bulunmaması olasılığının $\det\bigl(p_t(x_i, y_j)\bigr)$ olduğunu gösterin.
:::
