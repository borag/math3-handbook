---
title: "Olayların bağımlılık çizgeleri"
source: content/D4-probabilistic-method/05-local-lemma/01-lll-opening.md
source_hash: "a2985e3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir olasılık uzayının $A_1, \dots, A_n$ kötü olaylarından kaçınmak istiyoruz. İki uç durum kolaydır. $\sum_i \mathbb{P}(A_i) < 1$ ise birleşim sınırı (@thm:union-bound) $\mathbb{P}(A_1 \cup \dots \cup A_n) < 1$ verir. Olaylar karşılıklı bağımsızsa ve her birinin olasılığı 1'den küçükse, @prop:cp-independent-complements gereğince, olayların sayısı ne olursa olsun
$$ \mathbb{P}\Big( \bigcap_{i=1}^{n} A_i^c \Big) = \prod_{i=1}^{n} \big( 1 - \mathbb{P}(A_i) \big) > 0 , $$
olur. Yerel lemma bu iki durumun arasındadır: her olay birkaç başka olaya bağlı olabilir. Hangilerine bağlı olabileceğini bir çizge kaydeder.

## Bağımlılık çizgeleri

$K \subseteq J$ sonlu ve her $C_j$, $B_j$ ya da $B_j^c$ olmak üzere, bir $A$ olayı her $\bigcap_{j \in K} C_j$ olayından bağımsızsa, $A$ olayı $(B_j)_{j \in J}$ olay ailesinden *karşılıklı bağımsızdır*. $K = \emptyset$ için kesişim bütün uzaydır.

::: definition def:lll-dependency-graph (Olayların bağımlılık çizgesi)
$A_1, \dots, A_n$ bir olasılık uzayının olayları olsun. $[n]$ köşe kümesi üzerindeki bir $D$ çizgesine, her $A_i$ olayı $(A_j)_{j \in J_i}$ ailesinden karşılıklı bağımsız olduğunda, $A_1, \dots, A_n$ için **olayların bağımlılık çizgesi** (dependency graph of events) denir. Burada $J_i$, $D$'de $i$ ile komşu olmayan $j \ne i$'lerin kümesidir. $D$'de $i$'nin komşularının kümesi için $\Gamma(i)$ yazarız.
:::

::: lean def:lll-dependency-graph
:::

$[n]$ üzerindeki tam çizge, olaylar ne olursa olsun, olayların bir bağımlılık çizgesidir, çünkü o zaman her $J_i$ boştur. Bir bağımlılık çizgesine ayrıt eklemek yine bir bağımlılık çizgesi verir. Hiç ayrıtı olmayan çizge ancak ve ancak olaylar karşılıklı bağımsızsa bir bağımlılık çizgesidir (@chk:lll-opening). Lemma, dereceleri küçük bir bağımlılık çizgesi gerektirir.

Bu bölümün kullanımlarında her olay, bağımsız değişkenlerden oluşan bir ailenin bazılarına bağlıdır ve çizge, ortak bir değişkeni olan iki olayı birleştirir.

::: lemma lem:lll-variables (Ayrık değişken kümelerinin olayları) {lean="none: independence of events from disjoint sets of variables; the proof is long with the API of Mathlib"}
$X_1, \dots, X_m$, her biri sonlu sayıda değer alan [[independent-random-variables|bağımsız rastgele değişkenler]] olsun. Her $i \in [n]$ için $S_i \subseteq [m]$ olsun ve $A_i$, $v \in S_i$ olan $X_v$ değişkenlerinin belirlediği bir olay olsun. O zaman $[n]$ üzerinde, $i \ne j$'yi $S_i \cap S_j \ne \emptyset$ olduğunda birleştiren çizge, $A_1, \dots, A_n$ için olayların bir bağımlılık çizgesidir.
:::

::: proof
$i$'yi sabitleyin; $J_i$, $S_j \cap S_i = \emptyset$ olan $j \ne i$'lerin kümesi ve $T$, $j \in J_i$ olan $S_j$'lerin birleşimi olsun. O zaman $T \cap S_i = \emptyset$ olur. $K \subseteq J_i$ ve her $C_j$, $A_j$'ye ya da $A_j^c$'ye eşit olmak üzere $C = \bigcap_{j \in K} C_j$ olsun. $C$ olayını $Y = (X_v)_{v \in T}$ vektörü, $A_i$'yi de $Z = (X_v)_{v \in S_i}$ vektörü belirler. Demek ki $A_i$, değerlerden oluşan bir $P$ kümesindeki $a$'lar üzerinden $\{Z = a\}$ olaylarının birleşimidir ve $C$, değerlerden oluşan bir $Q$ kümesindeki $b$'ler üzerinden $\{Y = b\}$ olaylarının birleşimidir. Değişkenler bağımsız, $T$ ile $S_i$ de ayrık olduğundan $\mathbb{P}(Z = a, Y = b) = \mathbb{P}(Z = a) \, \mathbb{P}(Y = b)$ olur. $a \in P$ ve $b \in Q$ üzerinden toplamak $\mathbb{P}(A_i \cap C) = \mathbb{P}(A_i) \, \mathbb{P}(C)$ verir.
:::

::: example ex:lll-grid (Dokuz noktalı bir ızgara)
3'e 3'lük bir ızgaranın 9 noktasını, her noktayı bağımsız olarak ve düzgün dağılımla, iki renge boyayın. @fig:lll-dependency içindeki 6 ayrıtı alın: üst satır $E_1$, alt satır $E_2$, sol sütun $E_3$, sağ sütun $E_4$, köşegen $E_5$ ve orta satır $E_6$. $A_i$, $E_i$'nin tek renkli olması olayı olsun; o zaman $\mathbb{P}(A_i) = 2 \cdot 2^{-3} = 1/4$ olur. @lem:lll-variables gereğince olaylar, ayrıtlarının ortak bir noktası olduğunda birleştirilir. Her satır, her sütunla ve köşegenle kesişir; köşegen de iki sütunla kesişir. Demek ki dereceler 3, 3, 4, 4, 5 ve 3'tür ve en büyük derece olan $d = 5$, $A_5$'in derecesidir.
:::

::: figure fig:lll-dependency {fig=d4-lll-dependency width=1}
(a) 3'e 3'lük bir ızgaranın 9 noktası ve 6 ayrıtı, $E_1, \dots, E_6$: üst satır, alt satır, yanlardaki iki sütun, köşegen ve orta satır. (b) “$E_i$ tek renklidir” olaylarının, @lem:lll-variables ile verilen bağımlılık çizgesi. Çizge her satırı iki sütunla ve köşegenle, köşegeni de iki sütunla birleştirir. Köşegenin $A_5$ olayı (vurgu renginde) en büyük dereceye, 5'e sahiptir.
:::

@lem:lll-variables lemmasının çizgesinde gerekenden çok ayrıt olabilir. $E_1$ ve $E_3$ ayrıtlarının yalnız bir ortak noktası vardır ve $\mathbb{P}(A_1 \cap A_3) = 2 \cdot 2^{-5} = 1/16 = \mathbb{P}(A_1) \, \mathbb{P}(A_3)$ olur. Demek ki $A_1$ ve $A_3$ bağımsızdır, ama lemma onları birleştirir. Yerel lemma her bağımlılık çizgesini kabul eder ve değişkenlerden gelen çizge, kontrol edilmesi en kolay olandır.

## Blokların halkası

::: example ex:lll-ring (Bir çember üzerinde sekiz blok)
@fig:lll-opening içindeki hiperçizgede $A_i$, düzgün dağılımlı rastgele bir 2-boyamada $E_i$'nin tek renkli olması olayı olsun. O zaman $\mathbb{P}(A_i) = 1/8$ olur. İndisler 8 modülünde olmak üzere, $E_i$ ayrıtının yalnızca $E_{i-1}$ ve $E_{i+1}$ ile ortak köşesi vardır. Demek ki @lem:lll-variables gereğince $A_1 A_2 \cdots A_8$ 8-döngüsü olayların bir bağımlılık çizgesidir ve her olayın 2 komşusu vardır. Birleşim sınırı $\sum_i \mathbb{P}(A_i) < 1$ olmasını gerektirir; burada ise toplam tam 1'dir.
:::

Halkanın iyi bir boyamasını elle bulmak kolaydır. Önemli olan, birleşim sınırının bunu görememesidir, çünkü hangi olayların örtüştüğünü göz ardı eder. Bir sonraki kısım, bağımlılık çizgesini kullanan bir lemma ispatlar. Bu lemma $\mathbb{P}(A_1^c \cap \dots \cap A_8^c) \ge (2/3)^8 \approx 0.039$ olduğunu gösterir (@ex:lll-ring-weights).

::: check chk:lll-opening
1. $[n]$ üzerindeki hiç ayrıtı olmayan çizgenin, ancak ve ancak olaylar karşılıklı bağımsızsa $A_1, \dots, A_n$ için olayların bir bağımlılık çizgesi olduğunu gösterin.
2. @ex:lll-grid örneğinde, @lem:lll-variables gereğince hangi olaylar $A_1$'den bağımsızdır?
3. @ex:lll-grid örneğinin $E_1, E_4, E_2, E_3$ ayrıtları ızgaranın çevresinde bir döngü oluşturur. $\mathbb{P}(A_1 \cap A_2 \cap A_3 \cap A_4)$'ü hesaplayın ve $\mathbb{P}(A_1) \, \mathbb{P}(A_2) \, \mathbb{P}(A_3) \, \mathbb{P}(A_4)$ ile karşılaştırın.
:::
