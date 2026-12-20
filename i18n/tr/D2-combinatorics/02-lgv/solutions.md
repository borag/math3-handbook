---
title: Çözümler
source: content/D2-combinatorics/02-lgv/solutions.md
source_hash: "c6003d89"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lgv-weighted-paths
1. $a_2$ noktasından $b_1$ noktasına tek bir yol vardır: $a_2 \to v_1 \to b_1$ yolu. Ağırlığı $2 \cdot 1 = 2$ olur, yani $m(a_2, b_1) = 2$.
2. @eq:lgv-lattice-count gereğince $m\bigl((0, 0), (2, 2)\bigr) = \binom{4}{2} = 6$, $m\bigl((0, 0), (3, 2)\bigr) = \binom{5}{3} = 10$, $m\bigl((1, 0), (2, 2)\bigr) = \binom{3}{1} = 3$ ve $m\bigl((1, 0), (3, 2)\bigr) = \binom{4}{2} = 6$ bulunur. Böylece $M = \begin{pmatrix} 6 & 10 \\ 3 & 6 \end{pmatrix}$ ve $\det M = 36 - 30 = 6$ olur.
:::

::: answer chk:lgv-lemma
1. Altı permütasyondan yalnızca birim permütasyon, $(1\;2)$ transpozisyonu ve $(2\;3)$ transpozisyonu sıfırdan farklı terimler verir, çünkü $m(a_1, b_3) = m(a_3, b_1) = 0$ olur. Terimler $2 \cdot 3 \cdot 2 = 12$, $-1 \cdot 2 \cdot 2 = -4$ ve $-2 \cdot 1 \cdot 1 = -2$ olur, toplamları 6'dır.
2. $(3, 3)$ noktasındaki değişim, $A_1$'den $B_2$'ye giden $NEENEE$ yolunu ve $A_2$'den $B_1$'e giden $ENNENN$ yolunu verir. Bu yollar hâlâ ilk kez $(2, 2)$ noktasında kesişir, bu yüzden ispattaki değişim $(2, 2)$ noktasında çalışır. Bu da $A_1$'den $B_1$'e giden $NEEENN$ yolunu ve $A_2$'den $B_2$'ye giden $ENNNEE$ yolunu verir. Bu, eski çift değildir. Yani daha sonraki bir kesişme noktasındaki değişim, ispattaki değişimle geri alınmaz.
:::

::: answer chk:lgv-noncrossing
1. Kaynaklar $(0, 1)$ ve $(1, 0)$, hedefler $(1, 2)$ ve $(2, 1)$ noktalarıdır. $(0, 1)$ noktasından $(1, 2)$ noktasına $NE$ ve $EN$ yolları gider, $(1, 0)$ noktasından $(2, 1)$ noktasına da $NE$ ve $EN$ yolları gider. Dört çiftten yalnızca $(0, 1)$'den çıkan $EN$ ile $(1, 0)$'dan çıkan $NE$ çifti $(1, 1)$ noktasında kesişir. Yani 3 çift kesişmez ve $\binom{2}{1}^2 - \binom{2}{0}\binom{2}{2} = 4 - 1 = 3$ olur.
2. Evet: kaynakların $x$ değerleri $0 \le 2$ ve $y$ değerleri eşittir, hedeflerde ise $1 \le 3$ ve $2 \ge 1$ olur. $(2, 0)$ noktasından $(1, 2)$ noktasına yol olmadığı için yol matrisi $\begin{pmatrix} 3 & 4 \\ 0 & 2 \end{pmatrix}$ olur. Böylece $3 \cdot 2 - 4 \cdot 0 = 6$ çift vardır ve gerçekten de bu tür iki yol kesişemez.
:::

::: answer chk:lgv-plane-partitions
1. Satırlar $00$, $10$ ya da $11$ biçiminde 0-1 dizileridir ve üst satır her sütunda alt satırdan küçük olmamalıdır. (üst, alt) ikilileri $(00, 00)$, $(10, 00)$, $(10, 10)$, $(11, 00)$, $(11, 10)$ ve $(11, 11)$ olup toplam altıdır. Determinant $9 - 3 = 6$ olur.
2. $(2, 2, 1)$ satırı $0, 1, 1$ yüksekliklerini verir ve $L_1 = NENEE$ yolu $(1, -1)$ noktasından $(4, 1)$ noktasına gider. $(2, 1, 0)$ satırı $-2, -1, 0$ yüksekliklerini verir ve $L_2 = ENENE$ yolu $(2, -2)$ noktasından $(5, 0)$ noktasına gider. Bu iki yolun ortak noktası yoktur.
:::

::: answer chk:lgv-hankel
1. $\det \begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix} = 1$ ve $\det \begin{pmatrix} 2 & 5 \\ 5 & 14 \end{pmatrix} = 3$ olur. Bu, $n = 2$ için $n + 1$'dir.
2. $\det \begin{pmatrix} 1 & 1 & 2 \\ 1 & 2 & 4 \\ 2 & 4 & 9 \end{pmatrix} = 1 \cdot 2 - 1 \cdot 1 + 2 \cdot 0 = 1$.
:::

::: answer chk:lgv-tableaux
1. Bir tablonun ilk satırı $a \le b$, $a$'nın altındaki eleman ise $c > a$ olur. $a = 1$ için $b$'nin 3, $c$'nin 2 seçeneği vardır. $a = 2$ için $b$'nin 2, $c$'nin 1 seçeneği vardır. Böylece 8 tablo vardır ve $3 \cdot 8 / 3 = 8$ olur.
2. Yollar şöyledir: $(0, 1)$ noktasından $(3, 4)$ noktasına $L_1 = ENEENN$, $(-1, 1)$ noktasından $(1, 4)$ noktasına $L_2 = NNEEN$, $(-2, 1)$ noktasından $(-1, 4)$ noktasına $L_3 = NNNE$. Her yükseklikte $L_3$'ün noktaları $L_2$'nin noktalarının, $L_2$'nin noktaları da $L_1$'in noktalarının solunda kalır.
:::

## Alıştırmalar

::: solution exr:lgv-small-matrices
1. $m(A_1, B_1) = \binom{4}{2} = 6$, $m(A_1, B_2) = \binom{4}{3} = 4$, $m(A_2, B_1) = \binom{4}{1} = 4$ ve $m(A_2, B_2) = \binom{4}{2} = 6$ olur. Determinant $36 - 16 = 20$'dir.
2. $EENN$, $ENEN$, $ENNE$, $NEEN$, $NENE$ ve $NNEE$ yollarının ağırlıkları sırasıyla $1$, $q$, $q^2$, $q^2$, $q^3$ ve $q^4$'tür. Böylece $m = 1 + q + 2q^2 + q^3 + q^4$ olur. $q = 1$ için bu, $\binom{4}{2} = 6$ eder.
:::

::: solution exr:lgv-bareiss-run
$k = 1$ adımının pivotu 2'dir ve $p = 1$ olur. Bu adım $a_{22} = 3 \cdot 2 - 2 \cdot 1 = 4$, $a_{23} = 1 \cdot 2 - 2 \cdot 0 = 2$, $a_{32} = 1 \cdot 2 - 0 \cdot 1 = 2$ ve $a_{33} = 2 \cdot 2 - 0 \cdot 0 = 4$ değerlerini verir, sonra $p = 2$ olur. $k = 2$ adımı $a_{33} = (4 \cdot 4 - 2 \cdot 2) / 2 = 6$ verir. Hiç satır değiştirilmedi, bu yüzden sonuç 6'dır.
:::

::: solution exr:lgv-pascal-matrix
Matris $\begin{pmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \\ 1 & 3 & 6 \end{pmatrix}$ olur ve determinantı $1 \cdot 3 - 1 \cdot 3 + 1 \cdot 1 = 1$'dir. $(-i, 0)$ noktasından $(0, j)$ noktasına giden bir yolda $i$ tane E ve $j$ tane N adımı vardır, bu yüzden bu tür $\binom{i+j}{i}$ yol vardır. Kesişmeyen bir yol ailesi, $(-i, 0)$ noktasından $(0, i)$ noktasına giden $N^i E^i$ kancalarından oluşan ailedir. Ters sırada iki liste de güneydoğu sırasındadır, bu yüzden @thm:lgv-noncrossing-count gereğince determinant aileleri sayar ve tek aile kancalar ailesidir.
:::

::: solution exr:lgv-hexagon-count
1. Bir döşemede tek bir küp görünür: üst yüzü ve iki ön yüzü olarak üç eşkenar dörtgen. Öbür döşeme boş kutudur: taban ve iki arka duvar. Düzlem bölüntüleri $(1)$ ve $(0)$'dır.
2. $0, 1, \dots, 8$ toplamları için sayılar $1, 1, 3, 3, 4, 3, 3, 1, 1$ olur, genel toplam 20'dir.
:::

::: solution exr:lgv-tableau-small
Bir tablonun satırları $a\,b$ ve $c\,d$ olup $a < c$ ve $b < d$ koşulunu sağlar, yani $c, d \ge 2$ olur. Altı tablo $11/22$, $11/23$, $11/33$, $12/23$, $12/33$ ve $22/33$ tablolarıdır. Determinant $\det \begin{pmatrix} \binom{4}{2} & \binom{3}{2} \\ \binom{5}{2} & \binom{4}{2} \end{pmatrix} = 36 - 30 = 6$ olur.
:::

::: solution exr:lgv-one-row
$1 \times b \times c$ kutusundaki bir düzlem bölüntüsü, $\{0, \dots, c\}$ içinden alınan $b$ sayılık, zayıf biçimde azalan bir dizidir. Yolu, $b$ tane E ve $c$ tane N adımıyla $(1, -1)$ noktasından $(1 + b, c - 1)$ noktasına gider ve böyle her yol bir diziden gelir. Yani bunlardan $\binom{b + c}{b}$ tane vardır. $H(1, b, c)$ döşemesinde tek bir eşkenar dörtgen zinciri vardır. Bu, bir türden $b$, öbür türden $c$ adımlı bir yoldur ve döşemenin geri kalanı belirlidir. Bu da aynı sayıyı verir.
:::

::: solution exr:lgv-swap-involution
1. Değişim aynı ayrıtları ve köşeleri kullanır, yalnızca onları başka yollar içinde gruplar. Bu yüzden her köşe, değişimden önce kaç yol üzerindeyse sonra da o kadar yol üzerindedir.
2. $P_1$ yolunu $(0, 1)$ noktasından $(1, 1)$ üzerinden $(1, 3)$ noktasına, $P_3$ yolunu $(1, 0)$ noktasından $(1, 1)$ ve $(2, 1)$ üzerinden $(3, 1)$ noktasına, $P_2$ yolunu $(3, 0)$ noktasından $(3, 2)$ noktasına alın. Burada $P_1$ yalnızca $P_3$ ile $(1, 1)$ noktasında kesişir, yani $i = 1$, $j = 3$ olur ve değişim $(1, 1)$ noktasındadır. Bundan sonra $P'_1$ yolu $(3, 1)$ noktasında biter ve $P_2$ ile kesişir. Böylece bir sonraki değişim $(3, 1)$ noktasında $j = 2$ ile yapılır ve eski aileyi geri vermez.
:::

::: solution exr:lgv-log-concave
1. $(0, y)$ noktasından $(k, y')$ noktasına giden bir yolda $k$ tane E ve $y' - y$ tane N adımı vardır. Yani yol matrisi $\begin{pmatrix} \binom{m}{k} & \binom{m-1}{k} \\ \binom{m+1}{k} & \binom{m}{k} \end{pmatrix}$ olur. İki liste de güneydoğu sırasındadır, bu yüzden @prop:lgv-two-paths gereğince determinantı çiftleri sayar ve en az 0'dır.
2. $A_1 = (0, 1)$, $A_2 = (1, 0)$, $B_1 = (k, n - k + 1)$ ve $B_2 = (l + 1, n - l)$ alın. $k \le l + 1$ ve $n - k + 1 \ge n - l$ olduğu için hedefler güneydoğu sırasındadır. Yol matrisinin satırları $\binom{n}{k}, \binom{n}{l+1}$ ve $\binom{n}{k-1}, \binom{n}{l}$ olur ve determinantı çiftleri sayar.
:::

::: solution exr:lgv-hankel-shifted
$A_i$ noktasından $B_j$ noktasına giden bir yol, yarı uzunluğu $i + j + 1$ olan bir Dyck yoludur, bu yüzden yol matrisi $(C_{i+j+1})$ olur. Her $P_i$ yolunun $x = 1$ doğrusu üzerinde tek bir noktası vardır; bu noktanın $y_i$ yüksekliği bir tek sayıdır ve $y_i \le \min(2i + 1, 2\sigma(i) + 1)$ olur. $n$ yükseklik, $\{1, 3, \dots, 2n - 1\}$ içindeki farklı tek sayılardır, yani her biri bir kez görülür. @thm:lgv-catalan-hankel ispatındaki gibi $2n - 1$'den aşağı inmek $\sigma = \mathrm{id}$ ve $y_i = 2i + 1$ verir. O zaman $P_i$ yolu $U^{2i+1} D^{2i+1}$ çadırıdır. Bu tek kesişmeyen ailedir ve determinant 1'dir. Bilgisayar, kaydırma 2 ve $n = 1, \dots, 4$ için $2, 3, 4, 5$ verir.
:::

::: hint exr:lgv-other-involution
@exr:lgv-swap-involution alıştırmasının 1. maddesi gereğince değişim, köşelerin çoklu kümesini korur. Yani iki ya da daha fazla yol üzerindeki köşelerin kümesi aynı kalır ve $v$ de kalır. $v$ üzerinden geçen yollar indekslerini korur, bu yüzden $i$ ve $j$ de kalır. @lem:sign-exchange gereğince işaret değişir.
:::

::: hint exr:lgv-macmahon-two
Çarpım için, $i = 1$ olan çarpanlar $a = 1$ ispatındaki gibi $\binom{b + c}{b}$ verir. $i = 2$ olanlar ise $k$ üzerinden sadeleşerek $\prod_{j=1}^{b} \frac{j + c + 1}{j + 1}$ verir. Determinant için $N = b + c$ alarak $\binom{N}{b+1} = \binom{N}{b} \frac{c}{b+1}$ ve $\binom{N}{b-1} = \binom{N}{b} \frac{b}{c+1}$ eşitliklerini kullanın.
:::

::: hint exr:lgv-motzkin-hankel
`examples/D2/lgv` içinden `Hankel(Motzkin(30), n, 1)` ve `Det` kullanın. Değerler 6 periyotla tekrar eder: $1, 0, -1, -1, 0, 1$. $n = 2$ için iki aile vardır: $(0, 0)$ noktasından $H$ ile $(-1, 0)$ noktasından $UHD$, işareti $+1$; ve $(0, 0)$ noktasından $(2, 0)$ noktasına $UD$ ile $(-1, 0)$ noktasından $(1, 0)$ noktasına $UD$, işareti $-1$.
:::

::: hint exr:lgv-shape-two-one
Matris $\begin{pmatrix} \binom{n+1}{2} & 1 \\ \binom{n+2}{3} & n \end{pmatrix}$ olur. Doğrudan sayım için $a < c$ sütunu ve $b \ge a$ elemanı $\sum_{a=1}^{n} (n - a)(n - a + 1)$ verir.
:::

::: hint exr:lgv-binomial-determinants
Kaynaklar olarak $(0, -a_i)$, hedefler olarak $(b_j, -b_j)$ noktalarını alın. Aralarındaki bir yolda $b_j$ tane E ve $a_i - b_j$ tane N adımı vardır. İki liste de güneydoğu sırasındadır. Her $i$ için $b_i \le a_i$ ise, önce kuzeye sonra doğuya giden yolların ailesi kesişmez.
:::

::: hint exr:lgv-calissons
@prop:lgv-plane-partition-tiling içindeki her zincir, birinci türden $b$ ve ikinci türden $c$ eşkenar dörtgenden geçer ve $a$ tane zincir vardır. $H(a, b, c)$ altıgeninin alanı $ab + bc + ca$ eşkenar dörtgendir. Hamleler için yığından bir küp ekleyin ya da çıkarın.
:::

::: hint exr:lgv-karlin-mcgregor
$(t, x)$ noktaları üzerindeki çizgeyi, ağırlığı $\frac{1}{2}$ olan $(t, x) \to (t + 1, x \pm 1)$ ayrıtlarıyla kullanın. Sırasını değiştiren iki yürüyen aynı zamanda aynı yerde olmak zorundadır, çünkü ikisinin paritesi aynıdır.
:::
