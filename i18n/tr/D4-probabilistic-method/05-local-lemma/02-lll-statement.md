---
title: "Yerel lemma"
source: content/D4-probabilistic-method/05-local-lemma/02-lll-statement.md
source_hash: "2a0af65b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lemma her $A_i$ olayına $[0, 1)$'de bir $x_i$ ağırlığı verir; bu, komşuları hesaba katıldığında olayın olasılığı için bir sınırdır. Erdős ve Lovász simetrik bir biçimi ispatladı [@erdoslovasz1975]. Aşağıdaki genel biçim ve @cor:lll-symmetric sonucundaki $e$ sabiti [@spencer1977] içinde yer alır.

## Genel lemma

Aşağıdaki teoreme **Lovász yerel lemması** (Lovász local lemma) denir.

::: theorem thm:lll-general (Lovász yerel lemması) {lean="none: the local lemma is not in Mathlib; the induction on conditional probabilities is long"}
$A_1, \dots, A_n$, olayların bağımlılık çizgesi $D$ olan olaylar olsun ve $\Gamma(i)$, $D$'de $i$'nin komşularının kümesi olsun. $[0, 1)$'de, şu koşulu sağlayan $x_1, \dots, x_n$ gerçek sayılarının var olduğunu varsayalım:
$$ \mathbb{P}(A_i) \le x_i \prod_{j \in \Gamma(i)} (1 - x_j) \qquad \text{şu değerlerin her biri için: } i \in [n] . $$ {#eq:lll-general}
O zaman
$$ \mathbb{P}\Big( \bigcap_{i=1}^{n} A_i^c \Big) \ge \prod_{i=1}^{n} (1 - x_i) > 0 . $$ {#eq:lll-product}
:::

::: proof
$S \subseteq [n]$ için $C_S = \bigcap_{j \in S} A_j^c$ yazın; $C_\emptyset$ bütün uzaydır. İki önermeyi $s \ge 0$ üzerinden tümevarımla ispatlıyoruz.

(a) $|S| = s$ olan her $S$ için $\mathbb{P}(C_S) \ge \prod_{j \in S} (1 - x_j)$.

(b) $|S| = s$ olan her $S$ ve her $i \notin S$ için $\mathbb{P}(A_i \mid C_S) \le x_i$.

$s = 0$ için (a), $1 \ge 1$ der; (b) ise $\mathbb{P}(A_i) \le x_i$ der ve bu, her $1 - x_j$ çarpanı en çok 1 olduğundan @eq:lll-general koşulundan çıkar. $s \ge 1$ olsun ve (a) ile (b)'nin bütün daha küçük büyüklükler için doğru olduğunu varsayalım.

(a)'nın ispatı. $S = \{j_1, \dots, j_s\}$ ve $S_t = \{j_1, \dots, j_{t-1}\}$ yazın. $S_t$ kümeleri için (a) gereğince her $C_{S_t}$'nin olasılığı pozitiftir. Çarpma kuralı (@prop:cp-multiplication-rule) ve $S_t$ kümeleri için (b) gereğince
$$ \mathbb{P}(C_S) = \prod_{t=1}^{s} \mathbb{P}\big( A_{j_t}^c \mid C_{S_t} \big) \ge \prod_{t=1}^{s} (1 - x_{j_t}) . $$

(b)'nin ispatı. $|S| = s$ ve $i \notin S$ olsun. $S$'yi $S_1 = S \cap \Gamma(i)$ ve $S_2 = S \setminus S_1$ kümelerine ayırın. $j \in S_2$ olan $A_j$ olayları $i$'nin komşusu değildir, bu yüzden @def:lll-dependency-graph gereğince $\mathbb{P}(A_i \cap C_{S_2}) = \mathbb{P}(A_i) \, \mathbb{P}(C_{S_2})$ olur. $S_1 = \emptyset$ ise bu, $\mathbb{P}(A_i \mid C_S) = \mathbb{P}(A_i) \le x_i$ verir. $r \ge 1$ olmak üzere $S_1 = \{j_1, \dots, j_r\}$ olsun. $S$ ve $S_2$ için (a) gereğince hem $C_S$'nin hem de $C_{S_2}$'nin olasılığı pozitiftir ve $C_S \subseteq C_{S_2}$'dir, bu yüzden
$$ \mathbb{P}(A_i \mid C_S) = \frac{\mathbb{P}(A_i \cap C_S)}{\mathbb{P}(C_S)} \le \frac{\mathbb{P}(A_i \cap C_{S_2})}{\mathbb{P}(C_S)} = \frac{\mathbb{P}(A_i)}{\mathbb{P}(C_S \mid C_{S_2})} . $$
Çarpma kuralı gereğince
$$ \mathbb{P}(C_S \mid C_{S_2}) = \prod_{t=1}^{r} \mathbb{P}\big( A_{j_t}^c \mid C_{S_2 \cup \{j_1, \dots, j_{t-1}\}} \big) \ge \prod_{t=1}^{r} (1 - x_{j_t}) , $$
olur; burada (b)'yi, $s$'den az elemanı olan ve $j_t$'yi içermeyen $S_2 \cup \{j_1, \dots, j_{t-1}\}$ kümeleri için kullandık. @eq:lll-general ile
$$ \mathbb{P}(A_i \mid C_S) \le \frac{x_i \prod_{j \in \Gamma(i)} (1 - x_j)}{\prod_{j \in S_1} (1 - x_j)} \le x_i , $$
elde ederiz, çünkü $S_1 \subseteq \Gamma(i)$'dir ve öteki çarpanlar en çok 1'dir.

$S = [n]$ için (a) önermesi @eq:lll-product eşitsizliğidir ve her $x_i < 1$ olduğundan çarpım pozitiftir.
:::

@eq:lll-product sınırı çoğu zaman $n$'ye göre üstel olarak küçüktür. Demek ki lemma iyi bir noktanın var olduğunu ispatlar, ama rastgele denemelerle böyle bir nokta bulmak çok sayıda deneme gerektirebilir. @sec:lll-moser-tardos hızlı bir arama verir.

::: example ex:lll-ring-weights (Halka için ağırlıklar)
@ex:lll-ring örneğinde her olayın olasılığı $1/8$'dir ve iki komşusu vardır. Bütün $i$'ler için $x_i = 1/3$ alın. O zaman
$$ x_i \prod_{j \in \Gamma(i)} (1 - x_j) = \frac{1}{3} \Big( \frac{2}{3} \Big)^2 = \frac{4}{27} \approx 0.148 \ge \frac{1}{8} , $$
olur ve @thm:lll-general, $\mathbb{P}(\text{hiçbir ayrıt tek renkli değil}) \ge (2/3)^8 \approx 0.039$ verir. $2^{24}$ boyamanın kesin sayımı $(7^8 + 1)/2^{24} \approx 0.344$ verir.
:::

## Simetrik lemma

Bütün olaylar için aynı $p$ sınırı geçerliyse ve dereceler en çok $d$ ise, eşit ağırlıklar kısa bir koşul verir.

::: corollary cor:lll-symmetric (Simetrik yerel lemma) {lean="none: rests on thm:lll-general"}
$A_1, \dots, A_n$ olaylar olsun; bu olayların, her köşesinin derecesi en çok $d$ olan bir bağımlılık çizgesi bulunsun ve her $i$ için $\mathbb{P}(A_i) \le p$ olsun. Şu eşitsizlik geçerliyse:
$$ e \, p \, (d + 1) \le 1 , $$ {#eq:lll-symmetric}
$\mathbb{P}\big( \bigcap_{i} A_i^c \big) > 0$ olur.
:::

::: proof
$d = 0$ ise $x_i = p$ alın; bu en çok $1/e < 1$'dir. @eq:lll-general koşulundaki çarpımlar boştur ve koşul sağlanır. $d \ge 1$ olsun ve bütün $i$'ler için $x_i = 1/(d + 1)$ alın. Gerçek $t$ için $1 + t \le e^t$ olduğundan $(1 + 1/d)^d \le e$ olur. Demek ki
$$ x_i \prod_{j \in \Gamma(i)} (1 - x_j) \ge \frac{1}{d + 1} \Big( \frac{d}{d + 1} \Big)^d = \frac{1}{(d + 1) (1 + 1/d)^d} \ge \frac{1}{e (d + 1)} \ge p . $$
Her iki durumda da @thm:lll-general uygulanır.
:::

$x (1 - x)^d$ fonksiyonunun $[0, 1]$ üzerindeki en büyük değeri $x = 1/(d + 1)$'dedir ve $d^d / (d + 1)^{d + 1}$'e eşittir. Demek ki eşit ağırlıklarla genel lemma, @eq:lll-symmetric koşulundan biraz fazlasını verir: $p \le d^d / (d + 1)^{d + 1}$ olması yeter. @ex:lll-ring örneğinin halkası için $d = 2$ ve $p = 1/8$'dir, bu yüzden @eq:lll-symmetric sağlanmaz, çünkü $3e/8 \approx 1.02$'dir. $d^d/(d+1)^{d+1} = 4/27$ ile verilen koşul ise sağlanır ve bu, @ex:lll-ring-weights örneğindeki hesaptır.

::: remark rem:lll-shearer (Shearer sınırı)
J. B. Shearer olabilecek en iyi simetrik koşulu buldu [@shearer1985]. $d \ge 2$ olsun. Olayların bir bağımlılık çizgesinin her köşesinin derecesi en çok $d$ ise ve her olayın olasılığı,
$$ p < \frac{(d - 1)^{d - 1}}{d^d} , $$
olan bir $p$ için en çok $p$ ise, pozitif olasılıkla hiçbir olay gerçekleşmez. Daha büyük $p$ için, böyle bir bağımlılık çizgesi olan ve her zaman en az biri gerçekleşen olaylar vardır. $d = 1$ için eşik $1/2$'dir: bir $A$ olayının ve tümleyeninin her birinin olasılığı $1/2$'dir ve bunlardan biri gerçekleşir.
:::

$(1 + 1/(d - 1))^{d - 1} < e$ olduğundan Shearer sınırı $1/(ed)$'den büyüktür; demek ki $d \ge 2$ için $e p d \le 1$ koşulu yeterlidir. $d \to \infty$ iken onun sınırı $(1 + o(1))/(ed)$'dir. Demek ki @eq:lll-symmetric koşulundaki $e$ sabitinin yerine daha küçük bir sabit konamaz. @fig:lll-region, koşulları birleşim sınırıyla karşılaştırır.

::: figure fig:lll-region {fig=d4-lll-region width=1}
$1 \le d \le 1000$ için, logaritmik ölçeklerde simetrik yerel lemma. Gölgeli bölge $p \le 1/(e(d + 1))$'dir (@cor:lll-symmetric). Düz eğri, @thm:lll-general teoreminin eşit ağırlıklarla verdiği en iyi sınır olan $d^d/(d + 1)^{d + 1}$'dir. Kesikli eğri, $d \ge 2$ için $(d - 1)^{d - 1}/d^d$ Shearer sınırıdır (@rem:lll-shearer). Noktalı $p = 1/1000$ doğrusu, 1000 olay için birleşim sınırıdır; gölgeli bölge $d \le 366$ için bu doğrunun üstüne çıkar.
:::

## Negatif bağımlılık

Bazı kullanımlarda olaylar, komşuları olmayan olaylardan bağımsız değildir, ama komşuları olmayan olaylardan kaçınıldığında olasılıkları azalır. @thm:lll-general teoreminin ispatı bağımsızlığı yalnızca bir yerde, $\mathbb{P}(A_i \cap C_{S_2}) = \mathbb{P}(A_i) \, \mathbb{P}(C_{S_2})$ eşitliğinde kullandı. Orada $\le$ eşitsizliği yeterlidir ve bu, aşağıdaki biçimi verir [@erdosspencer1991].

::: proposition prop:lll-lopsided (Dengesiz yerel lemma) {lean="none: rests on the proof of thm:lll-general"}
$A_1, \dots, A_n$ olaylar ve $D$, $[n]$ üzerinde, komşu kümeleri $\Gamma(i)$ olan bir çizge olsun. Her $i$ ve $\mathbb{P}\big( \bigcap_{j \in S} A_j^c \big) > 0$ olan her $S \subseteq [n] \setminus (\Gamma(i) \cup \{i\})$ için
$$ \mathbb{P}\Big( A_i \;\Big|\; \bigcap_{j \in S} A_j^c \Big) \le \mathbb{P}(A_i) $$
olduğunu varsayalım. $[0, 1)$'deki $x_1, \dots, x_n$ sayıları @eq:lll-general koşulunu sağlıyorsa @eq:lll-product geçerlidir.
:::

::: proof
@thm:lll-general teoreminin ispatını tekrarlayın. (b)'nin ispatında, $S = S_2$ için varsayım $\mathbb{P}(A_i \cap C_{S_2}) \le \mathbb{P}(A_i) \, \mathbb{P}(C_{S_2})$ verir; gerisi aynıdır.
:::

@sec:lll-beyond bu biçimi rastgele permütasyonlar için kullanır.

::: check chk:lll-statement
1. Yüz olayın her birinin olasılığı $1/40$'tır ve her biri en çok 8 başka olaya bağlıdır. Birleşim sınırı, pozitif olasılıkla bunlardan hiçbirinin gerçekleşmediğini gösterir mi? @cor:lll-symmetric gösterir mi?
2. @thm:lll-general teoreminin ispatı, her $x_i$'nin 1'den küçük olmasını nerede kullanır?
3. Tek ayrıtlı bir bağımlılık çizgesi olan ve $\mathbb{P}(A) = \mathbb{P}(B) = 0.3$ ile $\mathbb{P}(A^c \cap B^c) = 0.4$ eşitliklerini sağlayan iki olay $A$ ve $B$ bulun. Sonucu, @thm:lll-general teoreminin en iyi eşit ağırlıklarla verdiği sınırla karşılaştırın.
:::
