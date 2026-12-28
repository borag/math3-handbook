---
title: "Ek olarak gelen giderek azalır"
source: content/C7-combinatorial-optimization/09-submodular-functions/02-subm-submodular.md
source_hash: "262d0f76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kasaba dükkânlar açmak istiyor. Her dükkân, çevresindeki dörde dörtlük karenin 16 blokuna hizmet eder. @fig:subm-diminishing içindeki $e$ dükkânı kaç yeni blok getirir? Bu, orada zaten ne olduğuna bağlıdır. Yalnızca $p$ dükkânı açıksa $e$, 13 yeni blok getirir. $p$ ve $q$ açıksa 9 blok getirir.

::: figure fig:subm-diminishing {fig=c7-subm-diminishing width=0.95}
$e$ dükkânı kalın karenin 16 blokuna hizmet eder. Noktalar yeni olan blokları işaretler. (a) Yalnızca $p$ dükkânı açıksa 13 blok yenidir. (b) $p$ ve $q$ açıksa 9 blok yenidir.
:::

$f(S)$, $S$'deki dükkânların birlikte hizmet ettiği blokların sayısı olsun. İki dükkân kümesi alın: $S = \{p, e\}$ ve $T = \{p, q\}$. $f(S) + f(T)$ toplamı $29 + 32 = 61$'dir. Birleşim ve kesişim için $f(S \cup T) + f(S \cap T) = 41 + 16 = 57$ elde ederiz. İlk toplam daha büyüktür ve şimdi göstereceğimiz gibi hiçbir zaman daha küçük değildir.

::: definition def:subm-submodular (Alt modüler fonksiyon)
$E$ sonlu bir küme ve $f$, $E$'nin alt kümelerinden $\mathbb{R}$'ye bir fonksiyon olsun. Şu eşitsizlik geçerliyse $f$'ye bir **alt modüler fonksiyon** (submodular function) denir:
$$ f(S \cup T) + f(S \cap T) \le f(S) + f(T) \qquad \text{bütün kümeler için: } S, T \subseteq E . $$ {#eq:subm-submodular}
$-f$ alt modülerse $f$ fonksiyonu *süpermodülerdir*; ikisi birden ise *modülerdir*.
:::

$f(\emptyset)$ değeri herhangi bir sayı olabilir. Eşitsizlikle daha önce karşılaştınız: kesimler için @lem:fcut-cut-submodular, bir matroidin rankı için @thm:mati-rank-axioms içinde. Tanım iki kümeyi karşılaştırır. Önceki kısmın tablosu ise bir elemanın ek değerini iki yerde karşılaştırır. İkisi aynı şeyi söyler.

::: proposition prop:subm-diminishing (Ek değer düşer) {lean="none: exercise exr:subm-lean-forms proves that parts 1 and 2 are equivalent"}
$E$ sonlu bir küme ve $f$, onun alt kümelerinden $\mathbb{R}$'ye bir fonksiyon olsun. Şunlar denktir.

1. $f$ alt modülerdir.
2. Bütün $A \subseteq B \subseteq E$ ve her $e \in E \setminus B$ için $f(A + e) - f(A) \ge f(B + e) - f(B)$ olur.
3. Her $A \subseteq E$ ve $E \setminus A$'daki bütün $a \neq b$ için $f(A + a) + f(A + b) \ge f(A + a + b) + f(A)$ olur.
:::

::: proof
*1'den 2'ye.* $S = A + e$ ve $T = B$ alın. O zaman $S \cup T = B + e$ ve $S \cap T = A$ olur. @eq:subm-submodular eşitsizliği $f(B + e) + f(A) \le f(A + e) + f(B)$'dir.

*2'den 3'e.* $B = A + b$ ve $e = a$ alın.

*3'ten 2'ye.* $B = A + b_1 + \dots + b_m$ olsun. Madde 3 gereğince $e$'nin $A + b_1 + \dots + b_i$ için ek değeri, en çok $A + b_1 + \dots + b_{i-1}$ için ek değeri kadardır. $i = 1, \dots, m$ üzerinden ilerleyin.

*2'den 1'e.* $S \setminus T = \{e_1, \dots, e_m\}$, $A_i = (S \cap T) + e_1 + \dots + e_i$ ve $B_i = T + e_1 + \dots + e_i$ olsun. O zaman $A_i \subseteq B_i$'dir ve $e_{i+1}$, $B_i$'de değildir. Madde 2 gereğince
$$ f(S) - f(S \cap T) = \sum_{i=1}^{m} \bigl( f(A_i) - f(A_{i-1}) \bigr) \ge \sum_{i=1}^{m} \bigl( f(B_i) - f(B_{i-1}) \bigr) = f(S \cup T) - f(T) . $$
:::

Madde 3, küçük örnekler için kullanılan testtir. $n$ eleman için $\binom{n}{2} 2^{n-2}$ eşitsizliği vardır; tanımın ise $2^n \cdot 2^n$ ikilinin her biri için bir eşitsizliği vardır. $E$'nin en çok bir elemanı varsa test edilecek bir şey yoktur ve her fonksiyon alt modülerdir.

Modüler bir fonksiyon için madde 3'te eşitlik vardır. Demek ki $e$'nin ek değeri her küme için aynıdır ve
$$ f(S) = c + x(S) \quad \text{burada} \quad c = f(\emptyset), \quad x_e = f(\{e\}) - f(\emptyset), \quad x(S) = \sum_{e \in S} x_e . $$ {#eq:subm-modular}
Modüler bir fonksiyon $n + 1$ sayıyla verilir. Bu bölümde bir $x \in \mathbb{R}^E$ vektörünü $x(S)$ modüler fonksiyonuyla özdeşleştiririz.

## Nereden gelirler

::: example ex:subm-families (Beş alt modüler fonksiyon ailesi)
*Kesimler.* $G$, $u \ge 0$ kapasiteleri olan bir çizge olsun. Köşe kümeleri üzerindeki $f(U) = u(\delta(U))$ fonksiyonu @lem:fcut-cut-submodular gereğince alt modülerdir.

*Kapsama.* Her $e \in E$'nin sonlu bir $C_e$ nokta kümesi olsun ve her noktaya en az 0 olan bir ağırlık verin. $f(S)$, $\bigcup_{e \in S} C_e$ içindeki noktaların ağırlığı olsun. $e$'nin ek değeri, $C_e$'nin henüz kapsanmamış noktalarının ağırlığıdır. Küme büyüdüğünde düşer. Dükkânlar ve bloklar böyle bir fonksiyondur, projeler ve makinelerinin maliyeti de öyle.

*Rank.* Bir matroidin rank fonksiyonu @thm:mati-rank-axioms gereğince alt modülerdir.

*Entropi.* $e \in E$ için $X_e$'ler, aynı olasılık uzayı üzerinde sonlu sayıda değer alan rastgele değişkenler olsun. $H(S)$, $S$'deki değişkenlerin birlikte *entropisi* olsun: $-p \log p$'nin, bütün ortak değerlerinin $p$ olasılıkları üzerinden toplamı; burada $0 \log 0 = 0$'dır. $S$'deki değişkenlerin ne kadar belirsiz olduğunu ölçer. Başka değişkenlerin daha çoğunu bildiğimizde bir değişken bize daha az yeni şey söyler. İspatı @exr:subm-entropy alıştırmasıdır.

*En büyük eleman.* Her $e$'ye bir $w_e$ sayısı verin ve $f(S)$, $e \in S$ olan en büyük $w_e$ olsun. $f(\emptyset)$ nedir? $A \neq \emptyset$ için $e$'nin ek değeri, $w_e - f(A)$ ve 0 sayılarının büyüğüdür ve $A$ büyüdüğünde düşer. $A = \emptyset$ için @prop:subm-diminishing önermesinin 3. maddesi $f(\emptyset) \le w_a + w_b - \max(w_a, w_b) = \min(w_a, w_b)$ der. Demek ki iki ya da daha çok elemanla $f$, ancak ve ancak $f(\emptyset)$ en çok en küçük eleman kadarsa alt modülerdir. Hiçbir eleman negatif değilse $f(\emptyset) = 0$ iyi bir seçimdir. $4, -3, 2, -1$ elemanları için değildir.
:::

$f(S) = \lvert S \rvert^2$ fonksiyonu alt modüler değildir, çünkü tek elemanlı iki küme için $1 + 1 < 4 + 0$'dır. Süpermodülerdir. Genel olarak bir $g(\lvert S \rvert)$ fonksiyonu için kararı $g$'nin büyümesi verir, bkz. @exr:subm-concave-size.

Yeni alt modüler fonksiyonlar eskilerinden doğar. $f_1$ ve $f_2$ alt modülerse $f_1 + f_2$ ve $c \ge 0$ için $cf_1$ de öyledir. $f$ ile modüler bir fonksiyonun toplamı alt modülerdir. Demek ki atölyenin zararı alt modülerdir: bir kapsama fonksiyonu eksi getirilerdir. $S \mapsto f(E \setminus S)$ de alt modülerdir, çünkü tümleyen birleşim ile kesişimin yerini değiştirir. Ama iki alt modüler fonksiyonun maksimumu da minimumu da eşitsizliği sağlamayabilir.

$S \subseteq T$ için $f(S) \le f(T)$ ise bir $f$ fonksiyonu *monotondur*. Kapsama, rank ve entropi monotondur. Kesimler değildir: bütün köşelerin kesimi boştur.

::: remark rem:subm-lattice (Bütün kümeler değil)
Bazen yalnızca bazı kümelere izin verilir; örneğin her işle birlikte ondan önceki bütün işleri de içeren iş kümelerine. İzin verilen iki kümenin birleşimine ve kesişimine de izin veriliyorsa @eq:subm-submodular izin verilen kümeler için anlamlıdır. O zaman kümelerin bir kafesi üzerinde alt modüler bir fonksiyondan söz edilir. Bu bölümde bütün kümelere izin verilir. Az sayıda kümeden bir kafese nasıl geçildiği @exr:subm-lattice alıştırmasındadır.
:::

$f$'nin tablosunun $2^n$ değeri vardır. Büyük $n$ için bir algoritma onu okuyamaz. Bu yüzden $f$'nin, bir $S$ kümesi için $f(S)$'yi döndüren bir yordamla verildiğini varsayarız. Yordamın bir çağrısı bir *sorudur* ve her algoritmanın sorularını, öbür adımlarının yanında ayrıca sayarız.

::: check chk:subm-submodular
1. $f(S)$, $\lvert S \rvert$ çift sayıysa 0, tek sayıysa 1 olsun. $f$ hangi $n$ için alt modülerdir?
2. $f$ alt modüler olsun. Şu fonksiyonların hangileri her zaman alt modülerdir: $f(S) + 7$, $-f(S)$, $2f(S) - \lvert S \rvert$?
3. $f(\emptyset) \ge 0$ olsun ve $S$ ile $T$ ayrık olsun. Alt modüler bir $f$ için $f(S \cup T) \le f(S) + f(T)$ olduğunu gösterin.
4. İki eleman üzerinde, minimumu alt modüler olmayan iki alt modüler fonksiyon verin.
:::
