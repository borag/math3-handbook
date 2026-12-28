---
title: Shearer eşitsizliği
source: content/P5-information-theory/03-entropy-inequalities/04-shea-shearer.md
source_hash: "bb223a83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Han eşitsizliği $n - 1$ elemanlı bütün kümeleri kullanır. Kombinatorikteki bir problemde başka kümeler doğal olabilir: bir çizgenin ayrıtları ya da köşelerin komşulukları. Önemli olan, her indisin ne kadar sık bulunduğudur.

Dört değişken ve $S_1 = \{1, 2, 3\}$, $S_2 = \{1, 4\}$, $S_3 = \{2, 4\}$ ve $S_4 = \{3\}$ kümelerini alın. Her indis bunların tam ikisinde bulunur. Her $H(X_{S_j})$ entropisini zincir kuralıyla, indislerin sırasına göre açın. @fig:shea-cover terimleri, her küme için bir satır olmak üzere gösterir. 3 indisinin sütununda $H(X_3 \mid X_1, X_2)$ ve $H(X_3)$ durur. İkisi de en az $H(X_3 \mid X_1, X_2)$ kadardır, çünkü bir kümenin koşulu hiçbir zaman daha önceki indislerin hepsinden fazlasını içermez. Demek ki her sütunun toplamı, sütunun altındaki sayının en az iki katıdır ve alttaki sayıların toplamı $H(X_1, \ldots, X_4)$'tür.

::: figure fig:shea-cover {fig=p5-shea-cover width=1.0}
Her indisin iki kez bulunduğu, dört kümelik bir aile. $S_j$ satırında $H(X_{S_j})$ için zincir kuralının terimleri vardır; burada $H(3 \mid 1, 2)$, $H(X_3 \mid X_1, X_2)$'nin kısa yazılışıdır. Son satırda dört değişkenin hepsi için terimler vardır. Her sütunda her terim, son satırdaki terimden küçük değildir.
:::

::: theorem thm:shea-shearer (Shearer eşitsizliği) {lean="none: not in Mathlib"}
$X_1, \ldots, X_n$ sonlu alfabelerde değer alsın. $S_1, \ldots, S_m \subseteq [n]$ kümeler olsun; aynı küme birden çok kez bulunabilir. $t \ge 1$ bir tam sayı olsun. Her $i \in [n]$ bu kümelerin en az $t$ tanesinde bulunuyorsa
$$ t \, H(X_1, \ldots, X_n) \le \sum_{j=1}^m H(X_{S_j}) . $$ {#eq:shea-shearer}
:::

Buna **Shearer eşitsizliği** (Shearer's inequality) denir.

::: proof
$a_i = H(X_i \mid X_1, \ldots, X_{i-1})$ diyelim. Zincir kuralı (@thm:entr-chain-rule) gereğince $H(X_1, \ldots, X_n) = a_1 + \cdots + a_n$ olur. Bir $S$ kümesi için, indislerin sırasına göre zincir kuralı şunu verir:
$$ H(X_S) = \sum_{i \in S} H(X_i \mid X_{S \cap [i-1]}) \ge \sum_{i \in S} a_i . $$ {#eq:shea-expand}
Burada @thm:entr-conditioning içindeki madde 2'yi kullandık: $X_{S \cap [i-1]}$ koşulu $X_{[i-1]}$'in bir parçasıdır, bu yüzden en az o kadar entropi bırakır. @eq:shea-expand eşitsizliğini $S_1, \ldots, S_m$ için toplayın. Sağ tarafta $a_i$, $i$'yi içeren her küme için bir kez, yani en az $t$ kez bulunur. $a_i \ge 0$ olduğundan $t$'den fazla kez bulunması zarar vermez ve toplam en az $t (a_1 + \cdots + a_n)$ olur.
:::

Her indis *tam olarak* $t$ kümede bulunuyorsa ispat $a_i \ge 0$ olduğunu kullanmaz. Önceki iki eşitsizlik özel durumlardır. $t = n - 1$ ile $[n] \setminus \{i\}$ kümeleri Han eşitsizliğini verir. $t = 1$ ile $\{1\}, \ldots, \{n\}$ kümeleri alt toplamsallığı verir.

## Ağırlıklar

Aile, tekrarlanan kümeler yerine ağırlıklar taşıyabilir. Üç değişkenin üç çifti için her çiftte $\frac12$ ağırlığı yeter.

::: corollary cor:shea-weighted (Ağırlıklı Shearer eşitsizliği) {lean="none: not in Mathlib"}
$X = (X_1, \ldots, X_n)$ sonlu alfabelerde değer alsın, $S_1, \ldots, S_m \subseteq [n]$ olsun ve $w_1, \ldots, w_m \ge 0$ gerçek sayılar olsun. Her $i \in [n]$ için $\sum_{j : i \in S_j} w_j \ge 1$ ise
$$ H(X) \le \sum_{j=1}^m w_j H(X_{S_j}) . $$
:::

::: proof
$S = S_j$ için @eq:shea-expand eşitsizliğini $w_j \ge 0$ ile çarpın ve $j$ üzerinden toplayın. Sağ tarafta $a_i \ge 0$ sayısının çarpanı $\sum_{j : i \in S_j} w_j \ge 1$ olur. Dolayısıyla toplam en az $a_1 + \cdots + a_n = H(X)$'tir.
:::

## İzdüşümlerle sayma

$A$, $x = (x_1, \ldots, x_n)$ vektörlerinden oluşan bir küme olsun. $S \subseteq [n]$ için $A_S$, $x \in A$ olmak üzere bütün $x_S = (x_i)_{i \in S}$ listelerinin kümesi olsun. $A_S$'ye $A$'nın $S$'deki koordinatlar üzerine gölgesi ya da *izdüşümü* deriz.

::: corollary cor:shea-projections (İzdüşümlerle sayma) {lean="none: the case of three pairs is the Lean exercise of this chapter"}
$A$, $n$ koordinatlı vektörlerden oluşan sonlu bir küme olsun ve boş olmasın.

1. Her $i \in [n]$, $S_1, \ldots, S_m$ kümelerinin en az $t \ge 1$ tanesinde bulunuyorsa $|A|^t \le |A_{S_1}| \cdots |A_{S_m}|$ olur.
2. $w_1, \ldots, w_m \ge 0$ ise ve her $i$ için $\sum_{j : i \in S_j} w_j \ge 1$ ise $|A| \le |A_{S_1}|^{w_1} \cdots |A_{S_m}|^{w_m}$ olur.
:::

::: proof
$X$, $A$'nın düzgün dağılımlı rastgele bir elemanı olsun. O zaman $H(X) = \log |A|$ olur. $X_{S_j}$ değişkeni $A_{S_j}$ içinde değer alır, bu yüzden @thm:entr-bounds gereğince $H(X_{S_j}) \le \log |A_{S_j}|$ olur. İki tarafı da $2$'nin üssü olarak alınca, madde 1 @thm:shea-shearer ile, madde 2 @cor:shea-weighted ile elde edilir.
:::

$X_{S_j}$'nin dağılımı genel olarak $A_{S_j}$ üzerinde düzgün değildir ve o zaman sınır kesin eşitsizlikle geçerlidir. Üç koordinat ve üç çift için madde 1, @sec:shea-opening kısmındaki $|A|^2 \le |A_{12}| \, |A_{13}| \, |A_{23}|$ sınırıdır. $n$ koordinat ve $[n] \setminus \{i\}$ kümeleri için ise Loomis ve Whitney'in kesikli eşitsizliğidir:
$$ |A|^{n-1} \le \prod_{i=1}^n |A_{[n] \setminus \{i\}}| . $$ {#eq:shea-loomis-whitney}

::: example ex:shea-tables (Üç tablo)
Bir dükkânın üç tablosu vardır. Biri hangi müşterinin hangi ürünü aldığını, biri hangi müşterinin hangi yolla ödediğini, biri de hangi ürünün hangi yolla ödenebileceğini listeler. Her tablonun 1000 satırı vardır. Bir program bunları birleştirir: üç çifti de tablolarda bulunan bütün (müşteri, ürün, yol) üçlülerini listeler. Liste ne kadar uzun olabilir? Üçlüler, üç izdüşümü tabloların içinde kalan bir $A$ kümesi oluşturur. Dolayısıyla $|A| \le \sqrt{1000^3} < 31\,623$ olur ve listenin en çok 31 622 satırı vardır. 1000 satırlı iki tablo, bütün satırlarda aynı müşteri varsa, $1000^2$ birleştirilmiş satır verebilir. Üçüncü tablo en az 31'lik bir çarpan kazandırır.
:::

## Sınır ne kadar iyi?

4, 6 ve 9 gölgeleri için sınır 14'tür. @ex:shea-twelve içindeki kümenin 12 noktası vardır. 13 ya da 14 noktalı bir küme var mıdır? İkinci bir kez, entropi olmadan sayalım.

$A \subset \mathbb{Z}^3$ sonlu olsun ve $c(x, y)$, $A$'nın zemindeki $(x, y)$ noktasının üstünde bulunan noktalarının sayısı olsun. Her sütunu aşağı itin: $(x, y)$'nin üstündeki noktaların yerine $0, 1, \ldots, c(x, y) - 1$ yüksekliklerini koyun. Noktaların sayısı ve zemindeki gölge aynı kalır. $A_{13}$ gölgesinde, $x$'i sabit olan parçanın artık $\max_y c(x, y)$ noktası vardır. İtmeden önce en az bu kadar noktası vardı, çünkü en yüksek sütunun yüksekliklerini içerir. Aynısı $A_{23}$ için de geçerlidir. Demek ki hiçbir gölge büyümez.

Yığınlara bakmak yeterlidir. Bir yığın, zeminde 4 noktalı bir küme ve bu noktaların her birinde pozitif bir $c$ sayısı ile verilir. Öteki gölgelerinin $\sum_x \max_y c(x, y)$ ve $\sum_y \max_x c(x, y)$ noktası vardır. Zeminin yalnızca deseni, yani hangi noktaların aynı satırı ya da aynı sütunu paylaştığı önemlidir. Hiçbir sütun, öteki iki gölgenin küçüğünden daha yüksek değildir. Program bütün desenleri ve 6'ya kadar bütün yükseklikleri listeler ve öteki iki gölgesi en çok 6 ve 9 olan en büyük yığının 12 noktası vardır. Demek ki açılıştaki sorunun cevabı 12'dir, entropi ise 14 verir.

Küçük kayıp, sayıların tam sayı olmasından gelir. Kenarları $a$, $b$ ve $c$ olan kutular için sınır kesindir ve kutuların her büyüklükte olanı vardır. Demek ki $\sqrt{|A_{12}| \, |A_{13}| \, |A_{23}|}$ içindeki $\frac12$ üssü daha küçük olamaz.

::: check chk:shea-shearer
1. @thm:shea-shearer teoreminin ispatı, entropinin negatif olmadığını nerede kullanır? Bu adımın bir şey kaybettiği bir kümeler ailesi verin.
2. $\{1, 2\}, \{2, 3\}, \{3, 4\}, \{4, 5\}, \{5, 1\}$ kümeleri ve $|A_{S_j}| = 4$ sayıları veriliyor. @cor:shea-projections gereğince $|A|$ en çok ne kadar büyük olabilir? Bu büyüklükte bir küme verin.
3. Biri, üç koordinat için $w_{12} = 1$ ve $w_{13} = w_{23} = 0$ ağırlıklarını kullanıyor. Hangi koşul bozulur?
:::
