---
title: Kompakt destekli sürekli fonksiyonlar
source: content/N6-measure/12-riesz-representation/02-rmk-cc.md
source_hash: "bf1a26a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f : X \to \mathbb{R}$ fonksiyonunun [[function-support|desteği]] $\operatorname{supp} f$, $\{f \ne 0\}$ kümesinin kapanışıdır. Örneğin $\mathbb{R}$ üzerinde $\max(0, 1 - |x|)$ çadırının desteği $[-1, 1]$'dir.

::: definition def:rmk-cc (Kompakt destekli sürekli fonksiyonlar)
$C_c(X)$, desteği kompakt olan sürekli $f : X \to \mathbb{R}$ fonksiyonlarının kümesidir. Elemanlarına **kompakt destekli sürekli fonksiyonlar** (continuous functions with compact support) denir.
:::

$\operatorname{supp}(f + g) \subseteq \operatorname{supp} f \cup \operatorname{supp} g$ olduğundan ve kompakt kümelerin kapalı alt kümeleri kompakt olduğundan $C_c(X)$ bir vektör uzayıdır. $f, g \in C_c(X)$ için $\max(f, g)$ ve $\min(f, g)$ de bu uzaydadır, herhangi bir sürekli $g$ için $f g$ de öyledir. Yani çadır $C_c(\mathbb{R})$ içindedir, $e^{-x^2}$ ise değildir. $X$ kompaktsa $C_c(X)$, $X$ üzerindeki bütün sürekli fonksiyonların uzayıdır.

$K$ kompakt bir küme, $U$ açık bir küme ve $f$ bir fonksiyon olsun. $f \in C_c(X)$, $0 \le f \le 1$ ve $K$ üzerinde $f = 1$ ise $K \prec f$ yazarız. $f \in C_c(X)$, $0 \le f \le 1$ ve $\operatorname{supp} f \subseteq U$ ise $f \prec U$ yazarız. Bir metrik uzayda, $V \ne X$ açık olmak üzere $K \subseteq V$ için
$$ f(x) = \frac{d(x, X \setminus V)}{d(x, X \setminus V) + d(x, K)} $$
fonksiyonu $K$ üzerinde $1$, $V$ dışında $0$'dır. $V$'nin kapanışı kompaktsa ve $U$ içinde kalıyorsa, @fig:rmk-urysohn içindeki gibi $K \prec f \prec U$ olur.

::: figure fig:rmk-urysohn {fig=n6-rmk-urysohn width=0.95}
$K = [0, 1] \cup [2, 2.5]$ kompakt kümesi (kalın), $U = (-0.5, 1.4) \cup (1.7, 3.2)$ açık kümesi (boyalı) ve $V = (-0.3, 1.25) \cup (1.85, 2.9)$ için yukarıdaki formülün $f$ fonksiyonu. Desteği $[-0.3, 1.25] \cup [1.85, 2.9]$ kompakttır ve $U$ içinde kalır, bu yüzden $K \prec f \prec U$ olur.
:::

Yerel kompakt bir Hausdorff uzayında metrik olmayabilir. Bunun yerine tek nokta kompaktlaştırması $X^*$ kullanılır.

::: theorem thm:rmk-urysohn-lch (Yerel kompakt uzaylar için Urysohn lemması)
$K$ kompakt ve $U$ açık olmak üzere $K \subseteq U \subseteq X$ olsun.

1. Kapanışı $\overline{V}$ kompakt olan ve $K \subseteq V \subseteq \overline{V} \subseteq U$ sağlayan bir $V$ açık kümesi vardır.
2. $K \prec f \prec U$ olan bir $f$ fonksiyonu vardır.
:::

::: proof
1. Her $x \in K$, kompakt bir $C_x$ kümesi içinde kalan açık bir $W_x$ kümesinde yer alır. Sonlu sayıda $W_x$, $K$'yi örter. $W$ bunların birleşimi, $C$ da karşılık gelen $C_x$ kümelerinin birleşimi olsun. $C$ kompakttır ve $K \subseteq W \subseteq C$ olur. @thm:tcpt-one-point gereğince $X^*$ kompakt bir Hausdorff uzayıdır, dolayısıyla @thm:sax-compact-normal gereğince normaldir. $X^*$ içinde $K$, @thm:tcpt-compact-closed gereğince kapalıdır. $W \cap U$, $X$'te ve dolayısıyla $X^*$'da açık olduğundan $X^* \setminus (W \cap U)$ de kapalıdır. Bu kapalı kümeler ayrıktır, bu yüzden $V \supseteq K$ ve $H \supseteq X^* \setminus (W \cap U)$ ayrık açık kümeleri vardır. $V$'nin $X^*$ içindeki kapanışı, $W \cap U \subseteq C$ içinde kalan $X^* \setminus H$ kapalı kümesinde yer alır. Bu yüzden bu kapanış kompakt $C$ kümesinde kapalıdır, dolayısıyla kompakttır ve $U$ içinde kalır.
2. $K$ ve $X^* \setminus V$ kümeleri $X^*$ içinde ayrık ve kapalıdır. @thm:ury-urysohn gereğince $K$ üzerinde $F = 1$, $V$ dışında $F = 0$ olan sürekli bir $F : X^* \to [0, 1]$ vardır. $f$, $F$'nin $X$'e kısıtlaması olsun. O zaman $\{f \ne 0\} \subseteq V$ olur, dolayısıyla $\operatorname{supp} f \subseteq \overline{V} \subseteq U$ ve $\operatorname{supp} f$ kompakttır.
:::

Aynı araç, bir fonksiyonu küçük destekli parçalara ayırır.

::: proposition prop:rmk-partition-unity (Kompakt kümeler üzerinde birimin ayrışımı)
$K$ kompakt olsun ve $U_1, \dots, U_n$, $K$'yi örten açık kümeler olsun. O zaman $K$ üzerinde $h_1 + \dots + h_n = 1$ olacak şekilde $h_i \prec U_i$ fonksiyonları vardır.
:::

::: proof
Her $x \in K$ bir $U_i$ içinde yer alır. @thm:rmk-urysohn-lch teoreminin 1. maddesi, $\{x\} \subseteq U_i$ için kapanışı kompakt olan ve $U_i$ içinde kalan, $x$'i içeren bir $W_x$ açık kümesi verir. Sonlu sayıda $W_x$ kümesi $K$'yi örter. $F_i$, bunlardan $U_i$ için seçilenlerin kapanışlarının birleşimi olsun. $F_i$, $U_i$'nin kompakt bir alt kümesidir ve $K \subseteq F_1 \cup \dots \cup F_n$ olur. @thm:rmk-urysohn-lch gereğince $F_i \prec g_i \prec U_i$ olan $g_i$ fonksiyonları vardır. Şunları tanımlayalım:
$$ h_1 = g_1, \quad h_2 = (1 - g_1) g_2, \quad \dots, \quad h_n = (1 - g_1) \cdots (1 - g_{n-1}) g_n . $$
O zaman $0 \le h_i \le g_i$ olur, yani $h_i \prec U_i$. $n$ üzerinden tümevarımla $h_1 + \dots + h_n = 1 - (1 - g_1) \cdots (1 - g_n)$ bulunur. $K$'nin her noktası bir $F_i$ içinde yer alır ve orada $g_i = 1$ olur, bu yüzden toplam $K$ üzerinde $1$'dir.
:::

@fig:rmk-partition içindeki resim, $[0, 3]$ aralığının bir örtüsü için $h_i$ fonksiyonlarını gösterir. G1'deki teorem (@thm:ury-partition), normal bir uzayın tamamı üzerinde bir birimin ayrışımı verir. Burada yalnızca $K$ örtülür ve fonksiyonların destekleri kompakttır.

::: figure fig:rmk-partition {fig=n6-rmk-partition width=0.95}
@prop:rmk-partition-unity ispatı, $K = [0, 3]$ ve $U_1 = (-0.5, 1.3)$, $U_2 = (0.7, 2.3)$, $U_3 = (1.7, 3.5)$ (çubuklar) için. Burada $g_i$, $F_i = [i - 1, i]$ üzerinde $1$, $(i - 1.25, i + 0.25)$ dışında $0$'dır ve arada doğrusaldır. $h_1, h_2, h_3$ fonksiyonlarının destekleri sırasıyla $U_1, U_2, U_3$ içindedir ve toplamları (kesikli) $K$ üzerinde $1$'dir.
:::

::: check chk:rmk-cc
1. $f(x) = 1/(1 + x^2)$ fonksiyonu $C_c(\mathbb{R})$ içinde midir?
2. $[0, 1] \prec f \prec (-1, 2)$ olan, $\mathbb{R}$ üzerinde bir $f$ fonksiyonu için bir formül verin.
3. $K \prec f$ ve $f \prec U$ olsun. $\operatorname{supp} f$ kümesinin $K$ ile $U$ arasında kaldığını gösterin.
:::
