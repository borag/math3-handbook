---
title: Kesim uzaklığı
source: content/D7-extremal-combinatorics/11-graph-limits/03-glim-cut-distance.md
source_hash: "567e39ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yalnızca blokları gören bir norm

$L^1$ normu iki fonksiyonu nokta nokta karşılaştırır. Bize, fonksiyonları büyük bloklar üzerinde karşılaştıran ve tek tek hücrelerin gürültüsünü görmeyen bir norm gerekir.

::: definition def:glim-cut-norm (Kesim normu)
Sınırlı ve simetrik bir $U$ fonksiyonunun **kesim normu** (cut norm) şudur:
$$ \lVert U \rVert_\square = \sup_{S, T \subseteq [0, 1]} \Big\lvert \int_{S \times T} U(x, y) \, dx \, dy \Big\rvert , $$ {#eq:glim-cut-norm}
burada $S$ ve $T$ bütün Borel kümelerini dolaşır.
:::

$S$ ve $T$ kümeleri örtüşebilir, eşit de olabilir. $\lVert U + V \rVert_\square \le \lVert U \rVert_\square + \lVert V \rVert_\square$ ve gerçek $c$ için $\lVert cU \rVert_\square = \lvert c \rvert \lVert U \rVert_\square$ olur, çünkü her ikisi de her küme ikilisi için geçerlidir. Ayrıca $\lVert U \rVert_\square \le \lVert U \rVert_1$ olur. $\lVert U \rVert_\square = 0$ ise hemen her yerde $U = 0$ olur. İspat için $s$, sonlu sayıda $c_i \mathbf{1}_{S_i \times T_i}$ fonksiyonunun $\lVert U - s \rVert_1 \le \eta$ koşulunu sağlayan bir toplamı olsun (@thm:lsp-dense). O zaman $\int U s = 0$ olur ve her $\eta > 0$ için $\int U^2 = \int U (U - s) \le \eta \sup \lvert U \rvert$ elde edilir.

Sıradaki lemma kümelerin yerine fonksiyonları koyar ve basamak fonksiyonları için en küçük üst sınırı sonlu bir maksimuma dönüştürür.

::: lemma lem:glim-cut-functions (Kümeler ve fonksiyonlar)
$U$ sınırlı ve simetrik bir fonksiyon olsun.

1. Bütün $f, g \colon [0, 1] \to [0, 1]$ Borel fonksiyonları için $\displaystyle \Big\lvert \int_{[0, 1]^2} f(x) \, U(x, y) \, g(y) \, dx \, dy \Big\rvert \le \lVert U \rVert_\square$ olur.
2. $U$, blokları $J_i \times J_j$ ve değerleri $u_{ij}$ olan bir basamak fonksiyonu olsun; burada $J_i$'nin uzunluğu $\alpha_i$'dir ve $1 \le i, j \le k$ olur. O zaman şu geçerlidir:
$$ \lVert U \rVert_\square = \max_{I, J \subseteq \{1, \dots, k\}} \Big\lvert \sum_{i \in I} \sum_{j \in J} \alpha_i \alpha_j u_{ij} \Big\rvert . $$ {#eq:glim-cut-steps}
:::

::: proof
Plan: integral $f$'ye göre doğrusaldır, bu yüzden en büyük değeri $f$ yalnızca 0 ve 1 değerlerini aldığında ortaya çıkar.

*Madde 1.* $g$'yi sabit tutalım ve $h(x) = \int_0^1 U(x, y) g(y) \, dy$ olsun. @thm:fub-fubini gereğince integral $\int_0^1 f h \, dx$ olur. $0 \le f \le 1$ için bu integral $\int_{\{h < 0\}} h$ ile $\int_{\{h > 0\}} h$ arasındadır. Demek ki öyle bir $S$ kümesi vardır ki $f$'nin yerine konan $\mathbf{1}_S$ fonksiyonu, mutlak değerce en az o kadar büyük bir değer verir. Aynı yolla $g$'nin yerine $\mathbf{1}_T$ koyarız.

*Madde 2.* Pozitif uzunluklu aralıklar için $f_i$ ve $g_j$, $f$'nin $J_i$ üzerindeki ve $g$'nin $J_j$ üzerindeki ortalamaları olsun. Madde 1'deki integral $\sum_{i, j} \alpha_i \alpha_j u_{ij} f_i g_j$ olur. $g_j$'ler sabit tutulduğunda bu, her $f_i \in [0, 1]$ değişkeninin doğrusal bir fonksiyonudur, bu yüzden en büyük ve en küçük değeri $f_i \in \{0, 1\}$ için ortaya çıkar. Aynısı $g_j$'ler için de geçerlidir. Böyle değerler $f = \mathbf{1}_S$ ve $g = \mathbf{1}_T$ fonksiyonlarına aittir; burada $S$ ve $T$, $J_i$ aralıklarının birleşimleridir.
:::

$f$ ve $g$ değerlerini $[-1, 1]$ içinde alıyorsa madde 1'deki sınır 4 ile çarpılmalıdır (@exr:glim-cut-functions).

::: example ex:glim-sixteen (On altı küme ikilisi)
$W_1$, uzunluğu $\frac{1}{2}$ olan iki bloklu ve değerleri aşağıda verilen basamak fonksiyonu olsun, ayrıca $W_2 = \frac{1}{2}$ olsun. O zaman $U = W_1 - W_2$ yine bir basamak fonksiyonudur:
$$ W_1 \colon \begin{pmatrix} 0.8 & 0.1 \\ 0.1 & 0.7 \end{pmatrix} , \qquad U \colon \begin{pmatrix} 0.3 & -0.4 \\ -0.4 & 0.2 \end{pmatrix} . $$
@eq:glim-cut-steps gereğince $I, J \in \{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$ kümelerini deneriz. Bu 16 ikili verir ve boş küme içeren 7 ikili 0 verir. Öbür ikililer için $u_{ij}$ değerlerinin toplamları tablodadır.

| $I$ ve $J$ | $J = \{1\}$ | $J = \{2\}$ | $J = \{1, 2\}$ |
| --- | --- | --- | --- |
| $I = \{1\}$ | $0.3$ | $-0.4$ | $-0.1$ |
| $I = \{2\}$ | $-0.4$ | $0.2$ | $-0.2$ |
| $I = \{1, 2\}$ | $-0.1$ | $-0.2$ | $-0.3$ |

Her bloğun alanı $\frac{1}{4}$'tür, bu yüzden $\lVert U \rVert_\square = \frac{0.4}{4} = 0.1$ olur. Bir toplamın en büyük mutlak değeri bütün kareye değil, bir bloğa aittir. Karşılaştırma için: $\lVert U \rVert_1 = \frac{1.3}{4} = 0.325$ olur ve ayrıt yoğunluklarının farkı $\frac{0.3}{4} = 0.075$'tir.
:::

@fig:glim-cut-norm daha büyük bir durumu gösterir; burada en iyi $T$ kümesi bir aralık değildir.

::: figure fig:glim-cut-norm {fig=d7-glim-cut-norm width=1}
Bir farkın kesim normu. (a), (b) Uzunluğu $\frac{1}{6}$ olan altı bloklu iki basamak fonksiyonu, $W_1$ ve $W_2$. (c) $U = W_1 - W_2$ farkı, pozitif değerler için kırmızı, negatif değerler için mavi; ayrıca integrali mutlak değerce en büyük olan ve bütün $64 \cdot 64$ ikili arasından bulunan bir $S$ (satırlar) ve $T$ (sütunlar) küme ikilisi. $S \times T$ kümesinin hücreleri koyu çerçevelidir.
:::

Çizgeler için kesim normu, Bölüm 4'ten bildiğimiz bir sayıdır. $G$, köşeleri $1, \dots, n$ olan bir çizge ve $0 \le p \le 1$ olsun. @eq:glim-cut-steps gereğince şu geçerlidir:
$$ \lVert W_G - p \rVert_\square = \frac{1}{n^2} \max_{X, Y \subseteq V(G)} \big\lvert e(X, Y) - p \, \lvert X \rvert \, \lvert Y \rvert \big\rvert , $$ {#eq:glim-discrepancy}
burada $e(X, Y)$, $x \in X$ ve $y \in Y$ olmak üzere ayrıt olan $(x, y)$ ikililerinin sayısıdır. Demek ki bir çizge dizisi, ancak ve ancak $\lVert W_{G_n} - p \rVert_\square \to 0$ ise @def:szrl-quasirandom anlamında $p$ yoğunluğuyla kuazi rastgeledir.

::: pitfall pit:glim-small-cut-norm (Kesim normunda küçük, L1'de büyük)
$G$, $n$ köşeli ve $p = \frac{1}{2}$ olan bir rastgele çizge olsun. O zaman $\lVert W_G - \frac{1}{2} \rVert_\square$ yüksek olasılıkla küçüktür (@ex:szrl-random-graph), ama her $G$ çizgesi için $\lVert W_G - \frac{1}{2} \rVert_1 = \frac{1}{2}$ olur. $L^1$ ile yapılan birçok akıl yürütme kesim normu için geçerli değildir. Örneğin kesim normunda $U_n \to 0$ olması $U_n^2 \to 0$ sonucunu vermez.
:::

## Noktaların başka bir sırası

Bir çizge için köşelerin adları önemli değildir. Grafonlar için yeniden adlandırma, $[0, 1]$ aralığından kendisine giden ve ölçüyü koruyan bir dönüşümdür.

Bir $\varphi \colon [0, 1] \to [0, 1]$ Borel dönüşümü, her $S \subseteq [0, 1]$ Borel kümesi için $\lvert \varphi^{-1}(S) \rvert = \lvert S \rvert$ ise *ölçü koruyan* bir dönüşümdür. *Yeniden düzenleme*, hemen her $x$ için $\psi(\varphi(x)) = x$ olacak şekilde bir $\psi \colon [0, 1] \to [0, 1]$ Borel dönüşümünün var olduğu, ölçü koruyan bir $\varphi$ dönüşümüdür. Sınırlı ve simetrik bir $U$ fonksiyonu için şöyle yazalım:
$$ U^\varphi(x, y) = U(\varphi(x), \varphi(y)) . $$ {#eq:glim-rearranged}

Örneğin $1, \dots, n$ sayılarının bir $\sigma$ permütasyonu, her $I_i$ aralığını $I_{\sigma(i)}$ üzerine kaydıran bir yeniden düzenleme verir. $G'$, $G$'den köşelerin yeni bir sırasıyla elde ediliyorsa $W_{G'}$, böyle bir $\varphi$ için $W_G^\varphi$ olur. $x \mapsto 2x \bmod 1$ dönüşümü ölçüyü korur, ama bir yeniden düzenleme değildir, çünkü iki noktayı aynı yere götürür.

::: lemma lem:glim-rearrange (Yeniden düzenlemelerin kuralları)
$\varphi$ bir yeniden düzenleme olsun ve $\psi$ tanımdaki gibi olsun.

1. $\psi$ de bir yeniden düzenlemedir ve hemen her $y$ için $\varphi(\psi(y)) = y$ olur. $\varphi_1$ ve $\varphi_2$ yeniden düzenlemelerse $\varphi_1 \circ \varphi_2$ de bir yeniden düzenlemedir.
2. Her sınırlı ve simetrik $U$ fonksiyonu ve her $H$ çizgesi için $\lVert U^\varphi \rVert_\square = \lVert U \rVert_\square$, $\lVert U^\varphi \rVert_1 = \lVert U \rVert_1$ ve $t(H, U^\varphi) = t(H, U)$ olur.
3. $S_1, \dots, S_k$, $[0, 1]$ aralığının Borel kümelerine bir bölüntüsü olsun. Öyle bir $\varphi$ yeniden düzenlemesi vardır ki $\varphi$, $S_1, \dots, S_k$ kümelerini sıfır ölçülü kümeler farkıyla, soldan sağa birbirini izleyen aralıkların üzerine götürür.
:::

::: proof
*Madde 1.* $S$ bir Borel kümesi olsun. $\psi^{-1}(S)$ ve $\varphi^{-1}(\psi^{-1}(S))$ kümelerinin ölçüsü aynıdır ve ikinci küme, sıfır ölçülü bir küme farkıyla $S$'dir. Demek ki $\psi$ ölçü koruyan bir dönüşümdür. $E$, $\varphi(\psi(y)) \ne y$ olan $y$'lerin kümesi olsun. $\varphi^{-1}(E)$ kümesi, $\varphi(\psi(\varphi(x))) \ne \varphi(x)$ olan $x$'lerden oluşur. Bu, sıfır ölçülü bir kümedir, bu yüzden $\lvert E \rvert = 0$ olur. Bileşke için $\psi_1$ ve $\psi_2$, $\varphi_1$ ve $\varphi_2$ dönüşümlerine ait olsun ve $\psi_2 \circ \psi_1$ dönüşümünü alalım. Sıfır ölçülü bir $N$ kümesinin dışındaki bütün $z$'ler için $\psi_1(\varphi_1(z)) = z$ olur ve $\varphi_2^{-1}(N)$ sıfır ölçülü bir kümedir.

*Madde 2.* $x_1, \dots, x_h$, $[0, 1]$ üzerinde düzgün dağılımlı bağımsız rastgele noktalarsa $\varphi(x_1), \dots, \varphi(x_h)$ de öyledir. Demek ki her sınırlı $F$ Borel fonksiyonu için $\int F(\varphi(x_1), \dots, \varphi(x_h)) \, dx = \int F(x_1, \dots, x_h) \, dx$ olur. Bu, $t(H, U)$ ve $L^1$ normu hakkındaki iddiaları verir. Kesim normu için $S$ ve $T$ Borel kümeleri olsun, $S' = \psi^{-1}(S)$, $T' = \psi^{-1}(T)$ olsun. O zaman hemen her $x$ için $\mathbf{1}_S(x) = \mathbf{1}_{S'}(\varphi(x))$ olur ve aynısı $T$ için de geçerlidir. Buradan şunu buluruz:
$$ \int_{S \times T} U^\varphi = \int \mathbf{1}_{S'}(\varphi(x)) \, U(\varphi(x), \varphi(y)) \, \mathbf{1}_{T'}(\varphi(y)) \, dx \, dy = \int_{S' \times T'} U . $$
Bu, $\lVert U^\varphi \rVert_\square \le \lVert U \rVert_\square$ eşitsizliğini verir. Öbür eşitsizlik, aynı önermenin $U^\varphi$ ve $\psi$ için hâlidir, çünkü hemen her yerde $(U^\varphi)^\psi = U$ olur.

*Madde 3.* $c_i = \lvert S_1 \rvert + \dots + \lvert S_{i-1} \rvert$ ve $F_i(x) = \lvert S_i \cap [0, x] \rvert$ olsun. $x \in S_i$ için $\varphi(x) = c_i + F_i(x)$ olsun. $F_i$ fonksiyonu süreklidir ve azalmaz. $0 \le s \le \lvert S_i \rvert$ için $z$, $F_i(z) = s$ olan en büyük nokta olsun. $\varphi(x) \le c_i + s$ olan $x \in S_i$ noktalarının kümesi $S_i \cap [0, z]$ olur ve ölçüsü $s$'dir. Demek ki $\varphi$, $S_i$ üzerindeki Lebesgue ölçüsünü $[c_i, c_i + \lvert S_i \rvert]$ üzerindeki Lebesgue ölçüsüne taşır ve $\varphi$ ölçü koruyan bir dönüşümdür. $c_i \le y < c_i + \lvert S_i \rvert$ için $\psi(y)$, $F_i(x) = y - c_i$ olan en küçük $x$ olsun ve $\psi(1) = 1$ olsun. Bu aralıkların her birinde $\psi$ artandır, bu yüzden $\psi$ bir Borel fonksiyonudur. $x \in S_i$ ve $\psi(\varphi(x)) \ne x$ ise ya $\varphi(x) = c_i + \lvert S_i \rvert$ olur ya da $F_i$, $x' < x$ olan bir $[x', x]$ aralığında sabittir. Her iki durumda da $x$, $F_i$'nin sabit olduğu sayılabilir sayıdaki maksimal aralığın birleşimindedir ya da $x$, $F_i(x) = \lvert S_i \rvert$ olan en küçük noktadır. Bu aralıkların her biri $S_i$ ile sıfır ölçülü bir kümede kesişir.
:::

::: definition def:glim-cut-distance (Kesim uzaklığı)
İki grafonun, $U$ ile $W$'nin, **kesim uzaklığı** (cut distance) şudur:
$$ \delta_\square(U, W) = \inf_\varphi \lVert U - W^\varphi \rVert_\square , $$ {#eq:glim-cut-distance}
burada $\varphi$, $[0, 1]$ aralığının bütün yeniden düzenlemelerini dolaşır. En az bir köşesi olan $G$ ve $G'$ çizgeleri için $\delta_\square(G, W) = \delta_\square(W_G, W)$ ve $\delta_\square(G, G') = \delta_\square(W_G, W_{G'})$ yazarız.
:::

İki çizgenin köşe sayıları farklı olabilir ve köşelerinin adları önemli değildir. $\varphi$ bir yeniden düzenleme olsun. @lem:glim-rearrange madde 1 gereğince, $\chi$ bütün yeniden düzenlemeleri dolaştığında $\varphi \circ \chi$ de sıfır ölçülü kümeler farkıyla bütün yeniden düzenlemeleri dolaşır. Demek ki $\delta_\square(U, W^\varphi) = \delta_\square(U, W)$ olur.

::: proposition prop:glim-pseudometric (Bir uzaklığın kuralları)
$U$, $V$ ve $W$ grafonları için $\delta_\square(U, W) = \delta_\square(W, U)$ ve $\delta_\square(U, W) \le \delta_\square(U, V) + \delta_\square(V, W)$ olur. Ayrıca $\delta_\square(U, W) \le \lVert U - W \rVert_\square \le \lVert U - W \rVert_1$ olur.
:::

::: proof
$\varphi$ bir yeniden düzenleme olsun ve $\psi$ tanımdaki gibi olsun. O zaman $\lVert U - W^\varphi \rVert_\square = \lVert (U - W^\varphi)^\psi \rVert_\square = \lVert U^\psi - W \rVert_\square$ olur. Bu, simetriyi verir. Şimdi $\lVert U - V^\varphi \rVert_\square \le \delta_\square(U, V) + \eta$ ve $\lVert V - W^\chi \rVert_\square \le \delta_\square(V, W) + \eta$ olsun. $\chi \circ \varphi$ dönüşümü bir yeniden düzenlemedir ve şu geçerlidir:
$$ \lVert U - W^{\chi \circ \varphi} \rVert_\square \le \lVert U - V^\varphi \rVert_\square + \lVert (V - W^\chi)^\varphi \rVert_\square \le \delta_\square(U, V) + \delta_\square(V, W) + 2 \eta . $$
Bu, her $\eta > 0$ için geçerlidir. Son iddia $\varphi(x) = x$ dönüşümünü kullanır.
:::

Farklı grafonların kesim uzaklığı 0 olabilir ve @eq:glim-cut-distance içindeki en büyük alt sınırın bir minimum olması gerekmez (@exr:glim-distance-zero). $\delta_\square(U, W) = 0$ ise $U$ ile $W$'ye *denk* deriz. @prop:glim-pseudometric gereğince bu bir denklik bağıntısıdır ve $\delta_\square$, sınıfların kümesi üzerinde bir [[metric-space|metrik]]tir.

::: remark rem:glim-other-forms (Uzaklığın başka biçimleri)
Bazı kitaplar $\lVert U^\varphi - W^\chi \rVert_\square$ normunun en büyük alt sınırını, ölçü koruyan $\varphi$ ve $\chi$ dönüşümlerinin bütün ikilileri üzerinden, örneğin $x \mapsto 2x \bmod 1$ üzerinden de alır. Bu aynı sayıyı verir [@lovasz2012, Kısım 8.2]. Bu olguyu kullanmıyoruz.
:::

## Sayma lemması

Şimdi @sec:glim-opening kısmındaki iki cevabı birbirine bağlıyoruz. İki grafon kesim uzaklığında birbirine yakınsa bütün yoğunluklar birbirine yakındır.

::: theorem thm:glim-counting (Grafonlar için sayma lemması)
$H$ bir çizge, $U$ ve $W$ de grafonlar olsun. O zaman şu geçerlidir:
$$ \lvert t(H, U) - t(H, W) \rvert \le e(H) \, \delta_\square(U, W) . $$ {#eq:glim-counting}
:::

::: proof
Plan: $H$'nin ayrıtlarında birbiri ardına $U$'yu $W$'ye çeviririz. Her adımda integrali alınan ifadenin yalnızca bir çarpanı değişir ve geri kalanı, $x_a$'nın bir fonksiyonu ile $x_b$'nin bir fonksiyonunun çarpımıdır.

@lem:glim-rearrange gereğince her $\varphi$ yeniden düzenlemesi için $t(H, W^\varphi) = t(H, W)$ olur. Bu yüzden $e(H) \lVert U - W \rVert_\square$ sınırını göstermek yeterlidir. $e_1, \dots, e_m$, $H$'nin ayrıtları olsun. $t_j$, $e_1, \dots, e_j$ ayrıtları için $W$ çarpanını, öbür ayrıtlar için $U$ çarpanını içeren integral olsun. O zaman $t_0 = t(H, U)$ ve $t_m = t(H, W)$ olur. $\lvert t_{j-1} - t_j \rvert \le \lVert U - W \rVert_\square$ olduğunu gösterelim.

$e_j = ab$ olsun. $t_{j-1} - t_j$ farkında integrali alınan ifade, $U(x_a, x_b) - W(x_a, x_b)$ ile öbür $m - 1$ ayrıtın çarpanlarının çarpımıdır. $a$ ve $b$ dışındaki bütün köşelerin değişkenlerini sabit tutalım. $H$'nin katlı ayrıtı olmadığı için öbür çarpanların hiçbiri $x_a$ ile $x_b$'nin her ikisini birden içermez. Demek ki öbür çarpanların çarpımı $f(x_a) \, g(x_b)$ biçimindedir; burada $f$ ve $g$ değerlerini $[0, 1]$ içinde alır. @lem:glim-cut-functions madde 1 gereğince şu geçerlidir:
$$ \Big\lvert \int f(x_a) \big( U(x_a, x_b) - W(x_a, x_b) \big) g(x_b) \, dx_a \, dx_b \Big\rvert \le \lVert U - W \rVert_\square . $$
Öbür değişkenler üzerinden alınan integral, @thm:fub-fubini gereğince iddiayı verir.
:::

Değerlerin $[0, 1]$ içinde olması $f$ ve $g$ için gereklidir. $H = K_2$ için sınır, ayrıt yoğunluklarının farkının en çok kesim uzaklığı kadar olduğunu söyler. @ex:glim-sixteen örneğinde bu, $0.075 \le 0.1$ demektir. @ex:glim-half-graph ile birlikte, katlanmış yarı çizgeler ve limitleri için $\lvert t(H, F_n) - t(H, W) \rvert \le \frac{e(H)}{n}$ olduğunu artık biliyoruz. Üçgen için bu, $t(K_3, F_n) \to \frac{1}{4}$ demektir.

::: check chk:glim-cut-distance
1. Uzunluğu $\frac{1}{2}$ olan iki bloklu ve değerleri $u_{11} = u_{22} = 1$, $u_{12} = u_{21} = -1$ olan basamak fonksiyonunun kesim normunu bulun.
2. $G$, 100 köşeli ve $\delta_\square(G, \frac{1}{2}) \le 0.01$ olan bir çizge olsun. $G$'deki ayrıt yoğunluğu ve üçgen yoğunluğu için hangi sınırları elde edersiniz?
3. $G$ ve $G'$, köşeleri aynı $1, \dots, n$ olan çizgeler olsun; $G'$, $G$'nin bütün ayrıtlarını içersin ve $G$'den $m$ fazla ayrıtı olsun. $\lVert W_{G'} - W_G \rVert_\square = \frac{2m}{n^2}$ olduğunu gösterin.
:::
