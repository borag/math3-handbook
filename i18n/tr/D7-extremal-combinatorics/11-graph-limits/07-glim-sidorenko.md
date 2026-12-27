---
title: Sidorenko sanısı
source: content/D7-extremal-combinatorics/11-graph-limits/07-glim-sidorenko.md
source_hash: "c3ac51f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün grafonlar için bir eşitsizlik

@ex:glim-product içinde $xy$ grafonunun 4-döngüleri, aynı ayrıt yoğunluğuna sahip sabitinkinden daha çoktu. Bu, her grafon için doğrudur. Cauchy ve Schwarz eşitsizliğini iki kez kullanarak şunu elde ederiz:
$$ t(C_4, W) = \int \Big( \int_0^1 W(x, z) W(y, z) \, dz \Big)^2 dx \, dy \ge \Big( \int_0^1 d_W(z)^2 \, dz \Big)^2 \ge \Big( \int_0^1 d_W(z) \, dz \Big)^4 = t(K_2, W)^4 . $$ {#eq:glim-four-cycle}
@fig:glim-sidorenko birçok grafonu gösteriyor. Başka hangi $H$ çizgeleri bu özelliğe sahiptir?

::: figure fig:glim-sidorenko {fig=d7-glim-sidorenko width=0.7}
Blok sayısı 2 ile 5 arasında olan 400 rastgele basamak fonksiyonu için, $(\frac{1}{4}, \frac{1}{81})$ noktasında $W(x, y) = xy$ için ve $(\frac{1}{2}, \frac{1}{8})$ noktasında $K_2$ çizgesinin grafonu için ayrıt yoğunluğu $p$ (sağa doğru) ve 4-döngünün yoğunluğu (yukarı doğru). Bütün noktalar, sabitlere ait olan $p^4$ eğrisinin üzerinde ya da yukarısındadır.
:::

::: definition def:glim-sidorenko (Sidorenko özelliği)
Her $W$ grafonu için aşağıdaki eşitsizlik sağlanıyorsa $H$ çizgesinin **Sidorenko özelliği** (Sidorenko property) vardır:
$$ t(H, W) \ge t(K_2, W)^{e(H)}. $$ {#eq:glim-sidorenko}
Burada $0^0 = 1$ alınır, bu yüzden ayrıtı olmayan bir çizge bu özelliğe sahiptir.
:::

Sağ taraf, $p = t(K_2, W)$ sabiti için $t(H, p)$ değeridir. Demek ki özellik şunu söyler: ayrıt yoğunluğu $p$ olan bütün grafonlar arasında $H$ yoğunluğu en küçük olan, sabittir. $H$ çizgesinin yalıtılmış köşeleri iki tarafta da hiçbir şeyi değiştirmez. $p = 0$ ve $e(H) \ge 1$ için eşitsizlik aşikârdır. @thm:glim-sampling ve @thm:glim-counting gereğince özellik bütün grafonlar için ancak ve ancak en az bir köşesi olan bütün sonlu $G$ çizgeleri için $t(H, G) \ge t(K_2, G)^{e(H)}$ ise geçerlidir.

Tek uzunluklu bir döngü içeren bir çizge bu özelliğe sahip değildir: $K_2$ çizgesinin grafonunun ayrıt yoğunluğu $\frac{1}{2}$, iki parçalı olmayan her $H$ çizgesi için yoğunluğu ise 0'dır (@exr:glim-bipartite). A. Sidorenko başka bir engel olmadığı sanısını ortaya attı [@sidorenko1993]. Buna **Sidorenko sanısı** (Sidorenko's conjecture) denir: her iki parçalı çizge Sidorenko özelliğine sahiptir. @sec:glim-status bu sanının durumunu anlatır.

::: example ex:glim-path-holder (Üç ayrıtlı yol)
$L$ üç ayrıtlı yol, $W$ ise $p = t(K_2, W) > 0$ olan bir grafon olsun ve $d = d_W$ olsun. Yolun iki ucu üzerinden integral alırsak $t(L, W) = \int d(x) W(x, y) d(y) \, dx \, dy$ elde ederiz. Şimdi $W = f g$ yazalım; burada
$$ f = \big( d(x) W(x, y) d(y) \big)^{1/3} , \qquad g = \Big( \frac{W(x, y)^2}{d(x) d(y)} \Big)^{1/3} , $$
ve $d(x) d(y) = 0$ olan yerde $g = 0$ olsun. Orada, bir sıfır kümesi dışında, $W = 0$ olur. $3$ ve $\frac{3}{2}$ üsleriyle Hölder eşitsizliği (@thm:lsp-holder) $p = \int W \le t(L, W)^{1/3} \big( \int g^{3/2} \big)^{2/3}$ verir. Burada $g^{3/2} = \frac{W(x, y)}{\sqrt{d(x) d(y)}}$ olur ve Cauchy ve Schwarz eşitsizliği gereğince
$$ \int \frac{W(x, y)}{\sqrt{d(x) d(y)}} \, dx \, dy \le \Big( \int \frac{W(x, y)}{d(x)} \, dx \, dy \Big)^{1/2} \Big( \int \frac{W(x, y)}{d(y)} \, dx \, dy \Big)^{1/2} \le 1 , $$
burada integraller $d(x) d(y) > 0$ olan noktalar üzerinden alınır. Demek ki $t(L, W) \ge p^3$.
:::

Bu numara her çizge için yeni bir fikir gerektirir. Sıradaki yöntem sistematiktir.

## Logaritmalar

$t(H, W)$ integralini, bizim seçebileceğimiz bir $f$ olasılık yoğunluğuyla karşılaştırırız. $[0, 1]^m$ üzerinde bir *olasılık yoğunluğu*, $\int f = 1$ olan bir $f \ge 0$ Borel fonksiyonudur.

::: lemma lem:glim-log (Logaritmalar hakkında iki olgu)
$f$ ve $g$, $[0, 1]^m$ üzerinde olasılık yoğunlukları olsun.

1. $\int_{\{g > 0\}} g \log g$ integrali vardır ve $[0, \infty]$ içindedir.
2. $F \ge 0$, $[0, 1]^m$ üzerinde $\int F < \infty$ olan ve $\{f > 0\}$ üzerinde $F > 0$ olan bir Borel fonksiyonu olsun. O zaman sağdaki integral $[-\infty, \infty)$ içinde vardır ve
$$ \log \int F \ge \int_{\{f > 0\}} f \log \frac{F}{f} . $$ {#eq:glim-log}
:::

::: proof
$u > 0$ için $\log u \le u - 1$ eşitsizliğini kullanırız. $u$ yerine $\frac{1}{u}$ konursa bu, $u \log u \ge u - 1$ verir.

*Madde 1.* $\{g > 0\}$ üzerinde $g \log g \ge g - 1$ olur. Demek ki negatif kısmın integrali sonludur ve integral en az $1 - \lvert \{g > 0\} \rvert \ge 0$ olur.

*Madde 2.* $c = \int F$ olsun; bu sayı pozitiftir. $\{f > 0\}$ üzerinde $f \log \frac{F}{c f} \le f \big( \frac{F}{cf} - 1 \big) = \frac{F}{c} - f$ olur. Sağ tarafın integrali en çok $1 - 1 = 0$'dır. Demek ki $\int_{\{f > 0\}} f \log \frac{F}{f} - \log c \le 0$.
:::

Madde 2, logaritma için Jensen eşitsizliğidir.

$W$, $p = t(K_2, W) > 0$ olan bir grafon olsun. $m(x) = \frac{d_W(x)}{p}$ fonksiyonu $[0, 1]$ üzerinde bir olasılık yoğunluğudur. Rastgele bir ayrıt seçeriz: $(x, y)$ ikilisini $\frac{W(x, y)}{p}$ yoğunluğuyla seçeriz. O zaman $x$ ve $y$'nin her ikisinin de yoğunluğu $m$'dir ve verilen $x$ için $y$ noktasının yoğunluğu şudur:
$$ \kappa(y \mid x) = \frac{W(x, y)}{d_W(x)} \quad \text{eğer } d_W(x) > 0 , \qquad \kappa(y \mid x) = 0 \quad \text{eğer } d_W(x) = 0 . $$ {#eq:glim-kernel}

::: proposition prop:glim-sidorenko-basic (Ağaçlar, çift döngüler, tam iki parçalı çizgeler)
Şu çizgeler Sidorenko özelliğine sahiptir: her orman, çift uzunluklu her döngü ve $r, s \ge 1$ olmak üzere her $K_{r,s}$ tam iki parçalı çizgesi. Bu özelliğe sahip çizgelerin ayrık birleşimi de bu özelliğe sahiptir.
:::

::: proof
Son iddia @eq:glim-disjoint-union eşitliğinden çıkar. $p = t(K_2, W) > 0$ olsun.

*Ağaçlar.* Son iddia gereğince ormanlar için ağaçlar yeterlidir. $T$ en az bir ayrıtı olan bir ağaç, $D(v) \ge 1$ de $v$ köşesinin derecesi olsun. Bütün $m(x_v)$ değerlerinin pozitif olduğu küme üzerinde
$$ f(x) = p^{-e(T)} \prod_{uv \in E(T)} W(x_u, x_v) \prod_{v \in V(T)} m(x_v)^{1 - D(v)} , $$
başka yerlerde $f = 0$ olsun. Komşusu $u$ olan bir $l$ yaprağı için $x_l$ üzerinden integral alırız. Yalnızca $W(x_u, x_l)$ çarpanı $x_l$'ye bağlıdır ve integrali $d_W(x_u) = p \, m(x_u)$ olur. Demek ki sonuç, $T - l$ ağacının $f$ fonksiyonudur. Geriye tek bir $v$ köşesi kalana kadar yaprakları çıkarabiliriz ve $v$ herhangi bir köşe olabilir. Tek köşeli ağacın $f$ fonksiyonu $m(x_v)$'dir. Demek ki $f$ bir olasılık yoğunluğudur ve her $x_v$'nin yoğunluğu $m$'dir. $F = \prod_{uv} W(x_u, x_v)$ için $\{f > 0\}$ üzerinde $\frac{F}{f} = p^{e(T)} \prod_v m(x_v)^{D(v) - 1}$ olur. @lem:glim-log gereğince
$$ \log t(T, W) \ge e(T) \log p + \sum_{v} \big( D(v) - 1 \big) \int_{\{m > 0\}} m \log m \ge e(T) \log p . $$

*Çift döngüler.* $k \ge 2$ için $W_k(x, y)$, $x$'ten $y$'ye giden $k$ ayrıtlı bir yolun ayrıtları üzerinden $W$ değerlerinin çarpımının, yolun iç köşeleri üzerinden integrali olsun. Böyle iki yol $C_{2k}$ döngüsünü oluşturur. Demek ki yol için bulunan sonuç gereğince $t(C_{2k}, W) = \int W_k^2 \ge \left( \int W_k \right)^2 \ge (p^k)^2$ olur.

*Tam iki parçalı çizgeler.* Bir tarafın $x_1, \dots, x_r$ noktalarını sabit tutalım. Öbür tarafın $s$ noktası bağımsızdır, bu yüzden
$$ t(K_{r,s}, W) = \int \Big( \int_0^1 \prod_{i=1}^r W(x_i, y) \, dy \Big)^s dx \ge \Big( \int_0^1 d_W(y)^r \, dy \Big)^s \ge p^{rs} . $$
Her iki adım da $u^s$ ve $u^r$ fonksiyonları için Jensen eşitsizliğidir.
:::

## Öbür tarafın tamamına bağlı bir köşe

::: theorem thm:glim-cfs (Conlon, Fox ve Sudakov)
$H$, tarafları $A$ ve $B$ olan iki parçalı bir çizge olsun ve bir $a_0 \in A$ köşesi $B$'nin bütün köşelerine komşu olsun. O zaman $H$ Sidorenko özelliğine sahiptir.
:::

@fig:glim-dominating-vertex böyle bir çizgeyi gösteriyor.

::: figure fig:glim-dominating-vertex {fig=d7-glim-dominating-vertex width=1}
@thm:glim-cfs ispatında noktaların seçimi; burada $A = \{a_0, a_1, a_2\}$ ve $B = \{b_1, b_2, b_3, b_4\}$ olup $a_1$ köşesi $b_1, b_2, b_3$ köşelerine, $a_2$ köşesi $b_3, b_4$ köşelerine komşudur. (a) $x_{a_0}$ noktasını seçin. (b) Verilen $x_{a_0}$ için $B$'nin noktalarını bağımsız olarak seçin. (c) Diğer her $a$ köşesi için, $N(a)$ komşularının verilen noktalarına göre $x_a$ noktasını $x_{a_0}$ noktasının yeni bir kopyası olarak seçin. Yeni ayrıtlar kırmızıdır, henüz seçilmemiş noktalar gri halkalardır.
:::

::: proof
Plan: $x_a$, $y_b$ noktalarını şekildeki sırayla, $H$ çizgesinin her ayrıtı $W$'nin rastgele bir ayrıtı olacak biçimde seçeriz. Bu bir $f$ yoğunluğu verir. Sonra @lem:glim-log, $f$'yi $W$ değerlerinin çarpımıyla karşılaştırır ve geriye kalan her terimin bir işareti vardır.

*Hazırlık.* Yalıtılmış köşeleri $H$ çizgesinden çıkarabilir ve $B$'nin boş olmadığını varsayabiliriz. Artık hiçbir $N(a)$ kümesi boş değildir ve $N(a_0) = B$ olur. $n_a = \lvert N(a) \rvert$ olsun; böylece $e(H) = \sum_a n_a$ olur. $W$, $p = t(K_2, W) > 0$ olan bir grafon olsun, $m$ ve $\kappa$ da yukarıdaki gibi olsun. Boş olmayan bir $S \subseteq B$ kümesi ve $y \in [0, 1]^S$ için $g_S$ fonksiyonunu şöyle tanımlayalım:
$$ g_S(y) = \int_0^1 m(x) \prod_{b \in S} \kappa(y_b \mid x) \, dx . $$
Bu, $x$'i $m$ yoğunluğuyla, sonra bütün $y_b$ noktalarını bağımsız olarak $\kappa(\cdot \mid x)$ yoğunluğuyla seçersek $(y_b)_{b \in S}$'nin yoğunluğudur. Özel olarak $\int g_S = 1$ olur. $S \subseteq S'$ ise ve $g_{S'}$ fonksiyonunun $b \notin S$ olan $y_b$'ler üzerinden integralini alırsak $g_S$ elde ederiz.

*Yoğunluk.* $x \in [0, 1]^A$ ve $y \in [0, 1]^B$ için $y_{N(a)}$, $y$'nin indisleri $N(a)$ içinde olan kısmı olsun ve $f$ fonksiyonunu şöyle tanımlayalım:
$$ f(x, y) = m(x_{a_0}) \prod_{b \in B} \kappa(y_b \mid x_{a_0}) \ \prod_{a \ne a_0} \frac{m(x_a) \prod_{b \in N(a)} \kappa(y_b \mid x_a)}{g_{N(a)}(y_{N(a)})} . $$ {#eq:glim-coupling}
Paydası 0 olan bir bölüm 0 sayılır. $a$'ya ait bölümün $x_a$ üzerinden integrali, $g_{N(a)}(y_{N(a)}) > 0$ ise 1'dir. İlk kısmın $x_{a_0}$ üzerinden integrali $g_B(y)$'dir. $g_{N(a)}(y_{N(a)}) = 0$ olan $y$'lerin kümesinin $g_B$ için integrali 0'dır, çünkü $g_{N(a)}$, diğer değişkenler üzerinden integral alındıktan sonra $g_B$'den geriye kalandır. Demek ki $\int f = 1$. Aynı yolla şunu görürüz: $(x, y)$'nin yoğunluğu $f$ ise $y$'nin yoğunluğu $g_B$, $y_{N(a)}$'nın yoğunluğu $g_{N(a)}$ ve $(x_a, y_{N(a)})$ ikilisinin yoğunluğu $m(x_a) \prod_{b \in N(a)} \kappa(y_b \mid x_a)$ olur. Demek ki her $x_a$'nın yoğunluğu $m$'dir.

*Karşılaştırma.* $F(x, y) = \prod_{ab \in E(H)} W(x_a, y_b)$ olsun; böylece $\int F = t(H, W)$ olur. $f(x, y) > 0$ olduğunu varsayalım. O zaman bütün $a \in A$ için $m(x_a) > 0$ ve bütün $ab$ ayrıtları için $W(x_a, y_b) = p \, m(x_a) \, \kappa(y_b \mid x_a) > 0$ olur. Demek ki
$$ F = p^{e(H)} \prod_{a \in A} \Big( m(x_a)^{n_a} \prod_{b \in N(a)} \kappa(y_b \mid x_a) \Big) , \qquad \frac{F}{f} = p^{e(H)} \prod_{a \in A} m(x_a)^{n_a - 1} \prod_{a \ne a_0} g_{N(a)}(y_{N(a)}) . $$
Logaritma alırız ve $f$ yoğunluğuyla integral alırız. $m$ ve $g_{N(a)}$ için @lem:glim-log, madde 1 gereğince, $e(H) \log p$ sabiti dışında her terimin $[0, \infty]$ içinde bir integrali vardır. Demek ki toplamın integrali integrallerin toplamıdır ve madde 2 şunu verir:
$$ \log t(H, W) \ge e(H) \log p + \sum_{a \in A} (n_a - 1) \int_{\{m > 0\}} m \log m + \sum_{a \ne a_0} \int_{\{g_{N(a)} > 0\}} g_{N(a)} \log g_{N(a)} \ge e(H) \log p . $$
Bu, @eq:glim-sidorenko eşitsizliğidir.
:::

İspat $a_0$'ı nerede kullanır? O olmasaydı, $B$'nin noktaları için, her $y_{N(a)}$ grubunun yoğunluğunun $g_{N(a)}$ olduğu bir yoğunluğa ihtiyacımız olurdu. $B$'nin tamamına bağlı bir $a_0$ köşesi için $g_B$ yoğunluğu bunu bütün $a$'lar için aynı anda yapar. 3-küpte hiçbir köşe öbür tarafın bütün köşelerine bağlı değildir. Orada başka bir yol işe yarar (@exr:glim-cube).

::: check chk:glim-sidorenko
1. Şu çizgelerden hangileri @prop:glim-sidorenko-basic ya da @thm:glim-cfs gereğince Sidorenko özelliğine sahiptir: 10 ayrıtlı yol, 5-döngü, bir ayrıtı çıkarılmış $K_{3,3}$ ve bir uzun köşegen eklenmiş 6-döngü?
2. $W$, bütün $d_W(x)$ dereceleri $p$'ye eşit olan bir grafon olsun. Her $T$ ağacı için $t(T, W) = p^{e(T)}$ olduğunu gösterin.
3. $G$, 100 köşesi ve 1000 ayrıtı olan bir çizge olsun. $t(K_{2,3}, G)$ için ve $K_{2,3}$ çizgesinden $G$ çizgesine homomorfizmaların sayısı için bir alt sınır verin.
:::
