---
title: Gölgeler ve kolleks sıralaması
source: content/D7-extremal-combinatorics/06-set-systems/06-sset-shadows.md
source_hash: "b99cb2be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi ilk kısmın üçüncü sorusuna dönüyoruz: $k$ büyüklüğünde $m$ kümeden oluşan bir aile en az kaç tane $(k-1)$-kümeyi örtebilir?

::: definition def:sset-shadow (Gölge)
$k \ge 1$ olsun ve $\mathcal{F}$, $k$-kümelerden oluşan bir aile olsun. $\mathcal{F}$ ailesinin **gölge**si (shadow) şu ailedir:
$$ \partial \mathcal{F} = \{ F \setminus \{x\} : F \in \mathcal{F}, \; x \in F \} . $$
Bu aile, $\mathcal{F}$ ailesinin bir üyesinin alt kümesi olan bütün $(k-1)$-kümelerden oluşur.
:::

İki yoldan sayma, $[n]$ içindeki aileler için ilk bir sınır verir. $\mathcal{F}$ ailesinin her üyesinin $k - 1$ büyüklüğünde $k$ alt kümesi vardır. $\partial \mathcal{F}$ içindeki her küme en çok $n - k + 1$ üyenin içinde bulunur. Buna göre $k \lvert \mathcal{F} \rvert \le (n - k + 1) \lvert \partial \mathcal{F} \rvert$ olur ve bu, şununla aynıdır:
$$ \frac{\lvert \partial \mathcal{F} \rvert}{\binom{n}{k-1}} \ge \frac{\lvert \mathcal{F} \rvert}{\binom{n}{k}} . $$ {#eq:sset-local-lym}
Gölge, kendi düzeyinin en az ailenin kendi düzeyinden kapladığı kadar büyük bir kısmını kaplar. Bu sınır tam düzey için keskindir, ama küçük aileler için zayıftır ve $n$'ye bağlıdır. Kesin cevap $n$'ye bağlı değildir.

## Küçük elemanların önce geldiği bir sıralama

Gölgeyi küçük yapmak için az eleman kullanmalıyız. Bu yüzden $k$-kümeleri, $[a]$ içindeki bütün $k$-kümeler daha büyük bir eleman içeren her kümeden önce gelecek şekilde listeleriz.

::: definition def:sset-colex (Kolleksikografik sıralama)
$A$ ve $B$, pozitif tam sayılardan oluşan farklı sonlu kümeler olsun. $(A \setminus B) \cup (B \setminus A)$ kümesinin en büyük elemanı $B$ içindeyse $A < B$ yazarız. Buna **kolleksikografik sıralama** (colexicographic order), kısaca *kolleks sıralaması* denir.
:::

Bu kural iki kümeyi, ikilik tabanda yazılmış iki sayı gibi karşılaştırır. Bir $A$ kümesini $\sum_{x \in A} 2^{x-1}$ sayısı olarak yazın. $A$ ile $B$'nin farklılaştığı en büyük eleman, sayıların soldan başlayarak farklılaştığı ilk ikilik basamaktır. Demek ki kolleks sıralaması bu sayıların sıralamasıdır. Özel olarak bu bir tam sıralamadır ve üçlüler şöyle başlar:
$$ 123, \; 124, \; 134, \; 234, \; 125, \; 135, \; 235, \; 145, \; 245, \; 345, \; 126, \dots $$ {#eq:sset-triples}
Ayrıca her iki kümeye aynı yeni elemanı eklersek ya da her ikisinden aynı ortak elemanı çıkarırsak $A < B$ ilişkisinin doğru kaldığını görürüz.

::: proposition prop:sset-colex-place
$k \ge 1$ ve $b_1 \ge 1$ olmak üzere $B = \{b_1 < b_2 < \dots < b_k\}$ olsun. Kolleks sıralamasında $B$'den önce gelen $k$-kümelerin sayısı şudur:
$$ \binom{b_k - 1}{k} + \binom{b_{k-1} - 1}{k-1} + \dots + \binom{b_1 - 1}{1} . $$ {#eq:sset-place}
:::

::: proof
$A$, $B$'den önce gelen bir $k$-küme olsun ve $b_i$, bu iki kümenin farklılaştığı en büyük eleman olsun. Bu eleman $B$ içindedir. Demek ki $A$, $b_{i+1}, \dots, b_k$ elemanlarını içerir ama $b_i$'yi içermez ve $A$'nın diğer $i$ elemanı $b_i$'den küçüktür. Tersine, $[b_i - 1]$ içinden $i$ elemanın her seçimi böyle bir $A$ kümesi verir. Buna göre bu $i$ için $\binom{b_i - 1}{i}$ küme vardır ve $i$ üzerinden toplarız.
:::

## Kaskatlar

@eq:sset-place içindeki toplam her sayıyı betimler. Son terimlerden bazıları 0 olabilir ve onları yazmayız.

::: proposition prop:sset-cascade (Kaskat gösterimi)
$k \ge 1$ ve $m \ge 1$ olsun. $m$'yi şu biçimde yazmanın yalnız bir yolu vardır:
$$ m = \binom{a_k}{k} + \binom{a_{k-1}}{k-1} + \dots + \binom{a_s}{s} \quad \text{şu koşulla: } a_k > a_{k-1} > \dots > a_s \ge s \ge 1 . $$ {#eq:sset-cascade}
:::

Buna $m$'nin $k$ büyüklüğü için **kaskat gösterimi** (cascade representation) denir. Onu açgözlü bir seçimle bulursunuz: $\binom{a_k}{k} \le m$ olan en büyük $a_k$'yi alın ve kalan 0 olana kadar, kalanla ve $k - 1$ ile devam edin.

::: proof
$B = \{b_1 < \dots < b_k\}$, $m + 1$ numaralı yerdeki $k$-küme olsun. Yani ondan önce tam olarak $m$ küme gelir. @prop:sset-colex-place gereğince $m = \sum_{i=1}^{k} \binom{b_i - 1}{i}$ olur. $b_i - 1$ sayıları $i$ ile birlikte artar ve $b_i - 1 \ge i - 1$ olur. Demek ki bir terim ancak ve ancak $b_i = i$ ise 0'dır ve o zaman bütün $j < i$ için de $b_j = j$ olur. $m \ge 1$ olduğundan en az bir terim pozitiftir. $s$, $b_s > s$ olan en küçük indis olsun. O zaman $i \ge s$ için $a_i = b_i - 1$ almak @eq:sset-cascade gösterimini verir.

Biriciklik için @eq:sset-cascade içindeki gibi herhangi sayılar alın. $i \ge s$ için $b_i = a_i + 1$ ve $i < s$ için $b_i = i$ olsun. $b_s \ge s + 1$ olduğundan bu sayılar artar. Bunlar, kendisinden önce tam olarak $m$ küme gelen bir $k$-küme oluşturur. Böyle yalnız bir küme vardır, bu yüzden $a_i$ sayıları ve $s$, $m$ tarafından belirlenir.
:::

::: example ex:sset-fifteen (On beş üçlü)
$k = 3$ ve $m = 15$ olsun. $\binom{a}{3} \le 15$ olan en büyük $a$ 5'tir ve $15 - 10 = 5$ olur. $\binom{a}{2} \le 5$ olan en büyük $a$ 3'tür ve $5 - 3 = 2$ olur. Son terim $\binom{2}{1} = 2$'dir. Buna göre
$$ 15 = \binom{5}{3} + \binom{3}{2} + \binom{2}{1} = 10 + 3 + 2 . $$
16 numaralı yerdeki küme $\{3, 4, 6\}$ kümesidir. İlk 15 üçlü, $[5]$ içindeki 10 üçlü, $126, 136, 236$ üçlüleri ve $146, 246$ üçlüleridir.

Bunların gölgesinin aynı türden üç parçası vardır. $[5]$ içinde 10 ikili vardır. $126, 136, 236$ üçlüleri $16, 26, 36$ ikililerini ekler, $146, 246$ ise yalnızca $46$ ikilisini ekler. Demek ki gölgede $10 + 3 + 1 = 14$ ikili vardır. @fig:sset-colex bunları gösteriyor.
:::

::: figure fig:sset-colex {fig=d7-sset-colex width=1}
(a) Kolleks sıralamasında ilk 20 üçlü, yukarıdan aşağıya ve sonra bir sonraki sütunda. Nokta satırları 1 ile 6 arasındaki elemanları gösterir. İlk 15 üçlü işaretlidir. (b) $[6]$ içindeki 15 ikili, kolleks sıralamasında. İşaretli 15 üçlünün gölgesindeki 14 ikili işaretlidir. Bunlar ilk 14 ikilidir ve yalnızca $56$ eksiktir.
:::

Örnekteki üç parça kaskadı izler: her $\binom{a_i}{i}$ terimi $\binom{a_i}{i-1}$ olur. Kaskadı @eq:sset-cascade ile verilen $m$ için şunu tanımlarız:
$$ \partial_k(m) = \binom{a_k}{k-1} + \binom{a_{k-1}}{k-2} + \dots + \binom{a_s}{s-1} , \qquad \partial_k(0) = 0 . $$ {#eq:sset-cascade-shadow}

::: proposition prop:sset-first-sets
$k \ge 1$ ve $m \ge 0$ olsun. Kolleks sıralamasında $k$ büyüklüğündeki ilk $m$ kümenin gölgesi, kolleks sıralamasında $k - 1$ büyüklüğündeki ilk $\partial_k(m)$ kümeden oluşur.
:::

::: proof
$k$ üzerinde tümevarım kullanırız. $m = 0$ için her iki aile boştur. $k = 1$ ve $m \ge 1$ için gölge $\{\emptyset\}$ ailesidir ve $\partial_1(m) = \binom{m}{0} = 1$ olur.

$k \ge 2$ ve $m \ge 1$ olsun, $a = a_k$ kaskadın ilk sayısı olsun ve $m' = m - \binom{a}{k}$ olsun. İlk $m$ küme, $[a]$ içindeki bütün $k$-kümeler ile $G \cup \{a+1\}$ kümeleridir. Burada $G$, $k - 1$ büyüklüğündeki ilk $m'$ kümeden biridir. $m' > 0$ için bu $G$ kümeleri $[a]$ içindedir, çünkü $m' + 1$ numaralı yerdeki $(k-1)$-kümenin en büyük elemanı $a_{k-1} + 1 \le a$ sayısıdır.

$a \ge k$ olduğundan gölge, $[a]$ içindeki bütün $(k-1)$-kümeleri içerir. $G$ kümeleri de bunların arasındadır. Gölgenin diğer kümeleri $H \cup \{a+1\}$ kümeleridir. Burada $H$, $k - 1$ büyüklüğündeki ilk $m'$ kümenin gölgesindedir. Tümevarım hipotezi gereğince bu $H$ kümeleri, $k - 2$ büyüklüğündeki ilk $\partial_{k-1}(m')$ kümedir. Demek ki gölge, $k - 1$ büyüklüğündeki ilk $\binom{a}{k-1} + \partial_{k-1}(m')$ kümeden oluşur. Bu sayı $\partial_k(m)$'dir.
:::

::: pitfall pit:sset-colex-lex (Kolleks sıralaması bir sözlüğün sıralaması değildir)
Bir sözlükte $[6]$ içindeki üçlüler $123, 124, 125, 126, 134$ ile başlar. İlk 10 kelime 1'in yıldızıdır. Bunun gölgesinde 1'i içeren $5$ ikilinin hepsi ve $\{2, \dots, 6\}$ içindeki $10$ ikilinin hepsi, yani 15 ikili vardır. Kolleks sıralamasında ilk 10 üçlü, $[5]$ içindeki üçlülerdir ve bunların gölgesinde 10 ikili vardır. Bir sözlüğün sıralaması ayrıca bir $n$ sınırı gerektirir: bu sınır olmadan $123, 124, 125, \dots$ üçlülerinin sonu hiç gelmez.
:::

::: check chk:sset-shadows
1. $\{2, 5, 7\}$ ve $\{3, 4, 7\}$ kümelerinden hangisi kolleks sıralamasında önce gelir?
2. 23 sayısını $k = 3$ için bir kaskat olarak yazın ve $\partial_3(23)$ değerini hesaplayın.
3. $123$ üçlüsünün yeri 1 ise, kolleks sıralamasında yeri 24 olan üçlü hangisidir?
:::
