---
title: Çözümler
source: content/N6-measure/10-differentiation/solutions.md
source_hash: "35d7fb31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ldiff-averages
1. $A_r f(x) = \frac{1}{2r} \int_{x - r}^{x + r} y^2 \, dy = x^2 + \frac{r^2}{3}$.
2. Yarı düzlem, $B(0, r)$ diskinin yarısını kapsar, bu yüzden her $r$ için $A_r f(0) = \frac12$ olur. Oysa $f(0) = 1$'dir.
3. Evet. $\{ |x| \ge 1 \}$ üzerinde sınırlıdır ve $\int_{-1}^{1} |x|^{-1/2} \, dx = 4$ olur. Bu yüzden her sınırlı küme üzerindeki integrali sonludur.
:::

::: answer chk:ldiff-vitali-lemma
1. Yarıçaplar $1.5$, $1$ ve $0.5$'tir, bu yüzden sıra $(1, 4)$, $(0, 2)$, $(3.5, 4.5)$ olur. $(1, 4)$ seçilir ve öbür ikisi onunla kesişir. O zaman $3B = (-2, 7)$, $(0, 4.5)$ birleşimini kapsar ve $4.5 \le 3 \cdot 3 = 9$ olur.
2. $I = (0, 1)$ ve $J = (0, 10)$ alın. $I$ önce gelirse $J$, $I$ ile kesişir ve seçilmez, ama $J$, $3I = (-1, 2)$ içinde değildir.
:::

::: answer chk:ldiff-maximal
1. $B(3, 3) = (0, 6)$, $[0, 1]$ aralığını $0$ noktasına kadar kapsar, bu yüzden $f$'nin bu küme üzerindeki ortalaması $\frac16$'dır. Demek ki $Mf(3) \ge \frac16$.
2. @prop:ldiff-continuous-averages gereğince $r \to 0$ iken $A_r |f|(x) \to |f(x)|$ olur ve her $r$ için $Mf(x) \ge A_r |f|(x)$ olur.
3. Orta noktada $k = 0$ penceresi $3$ verir. Her uçta $k = 1$ penceresi $\frac33 = 1$ verir ve daha büyük pencereler $\frac{3}{2k + 1} \le 1$ verir. Böylece $Ma = (1, 3, 1)$ olur.
:::

::: answer chk:ldiff-theorem
1. $0$ ve $1$ dışındaki her nokta. Öbür noktaların yakınında $f$ sabittir. $0$ ve $1$ noktalarında, $r \le 1$ için $B(x, r)$ üzerinde $|f - f(x)|$ ortalaması $\frac12$'dir.
2. Hayır: $f(0) = 1$ ve hemen her $y$ için $|f(y) - 1| = 1$ olur, bu yüzden ortalama $1$'dir. $0$ fonksiyonu için $0$ noktası bir Lebesgue noktasıdır.
3. $g$'nin sürekliliği, @eq:ldiff-average-error eşitliği üzerinden $\Omega g = 0$ verir. Küçük $\lVert h \rVert_1$ normu, @thm:ldiff-maximal-inequality ve @prop:lint-markov gereğince $\{ Mh > \alpha \}$ ve $\{ |h| > \alpha \}$ kümelerini küçük yapar.
:::

::: answer chk:ldiff-nicely
1. Evet. $(x + h, x + 2h)$ aralığı $B(x, 2h)$ içindedir ve uzunluğu $h$, yuvarın $4h$ uzunluğunun $\frac14$'üdür. Yani $r = 2h$ ve $\kappa = \frac14$ olur.
2. İkisi için de evet. $B(x, h^2)$ için $r = h^2$ ve $\kappa = 1$ alın. $B(x + (h, 0), h)$ diski $B(x, 2h)$ içindedir ve alanı $B(x, 2h)$ alanının $\frac14$'üdür, yani $\kappa = \frac14$ olur.
:::

::: answer chk:ldiff-ftc
1. $F(x) = \min(x, \frac12)$. O zaman $(0, 1)$ içinde $\frac12$ dışındaki her $x$ için $F'(x) = f(x)$ olur. $\frac12$'de $F$'nin türevi yoktur. Bunlar, $(0, 1)$ içinde $f$'nin Lebesgue noktalarıdır.
2. Tek aralıkla, $k = 1$ için, tanım mutlak sürekli bir fonksiyonun sürekli olduğunu söyler.
3. Hayır. Bir Lipschitz fonksiyonu mutlak süreklidir, ama $c$ mutlak sürekli değildir (@prop:ldiff-cantor). Örneğin $c$, $[0, 3^{-j}]$ üzerinde $2^{-j}$ kadar artar ve $(3/2)^j \to \infty$ olur.
:::

::: answer chk:ldiff-monotone
1. Her $x \ne \frac12$ için $F' = 0$ olur. Dolayısıyla $\int_0^1 F' = 0 < 1 = F(1) - F(0)$.
2. Hemen her yerde $F' = 1 + c' = 1$ olur, bu yüzden $\int_0^1 F' = 1$ olur. Oysa $F(1) - F(0) = 2$'dir.
3. Madde 1 sonlu bir yuvar ailesi ister. Bir tane elde etmek için @thm:ldiff-maximal-inequality ispatı, ölçülebilir bir kümenin içinden kompakt bir küme alır. $F_\alpha$'nın ölçülebilir olduğunu henüz bilmiyoruz. Madde 2 sonsuz ailenin tamamını alır ve $m^*(F_\alpha)$ dış ölçüsünü doğrudan sınırlar.
:::

## Alıştırmalar

::: solution exr:ldiff-indicator-maximal
$0 < x < 1$ için $x$ çevresindeki küçük yuvarlar $[0, 1]$ içindedir, bu yüzden $Mf(x) = 1$ olur, yani en büyük değer. $x \le 0$ olsun ve $s = |x|$ alın. $r \le s$ için $(x - r, x + r)$ üzerindeki ortalama $0$'dır. $s \le r \le s + 1$ için ortalama $\frac{r - s}{2r}$'dir ve $r$ ile artar. $r \ge s + 1$ için $\frac{1}{2r}$'dir ve azalır. Demek ki $Mf(x) = \frac{1}{2(1 + s)}$ olur. $x \ge 1$ durumu $\frac12$ etrafındaki simetri gereğince aynıdır, bu yüzden şu sağlanır:
$$ Mf(x) = 1 \text{ şu aralıkta: } (0, 1) , \qquad Mf(x) = \frac{1}{1 + |2x - 1|} \text{ başka yerlerde} . $$
$0$ ve $1$ noktalarında değer $\frac12$'dir, oysa orada $f = 1$'dir. $\{ Mf > \alpha \}$ kümesi $\alpha \ge 1$ için boştur, $\frac12 \le \alpha < 1$ için $(0, 1)$'dir ve $\alpha < \frac12$ için $|2x - 1| < \frac1\alpha - 1$ açık aralığıdır. Yani $Mf$ alttan yarı süreklidir. $x \le -1$ için $Mf(x) \ge \frac{1}{4|x|}$ olduğundan $Mf$ integrallenebilir değildir.
:::

::: solution exr:ldiff-step-points
$c_0 = c_{k+1} = 0$ alın. Böylece $t_i$ yakınında $f$, $t_i$'nin solunda $c_i$'dir, $t_i$'de ve sağında $c_{i+1}$'dir. $t_0, \dots, t_k$ noktalarından biri olmayan her noktanın, $f$'nin sabit olduğu bir komşuluğu vardır, bu yüzden o nokta bir Lebesgue noktasıdır. $t_i$ noktasında ve küçük $r$ için $B(t_i, r)$ üzerinde $|f - f(t_i)|$ ortalaması $\frac12 |c_i - c_{i+1}|$'dir. Demek ki $t_i$ ancak ve ancak $c_i = c_{i+1}$ ise bir Lebesgue noktasıdır.
:::

::: solution exr:ldiff-square-corner
$r < \frac12$ olsun. Köşede $E \cap B(x, r)$ diskin dörtte biridir, bu yüzden oran $\frac14$'tür. $(\frac12, 0)$ noktasında diskin yarısıdır, bu yüzden oran $\frac12$'dir.
:::

::: solution exr:ldiff-sqrt
$f(t) = \frac{1}{2\sqrt{t}}$ fonksiyonu $L^1[0, 1]$ içindedir, integrali $1$'dir ve $\sqrt{x} = \int_0^x f$ olur. Bu biçimdeki bir integral mutlak süreklidir. Ama $\frac{\sqrt{h} - \sqrt{0}}{h} = h^{-1/2}$, $h \to 0$ iken sonsuza ıraksar, bu yüzden hiçbir Lipschitz sabiti işe yaramaz.
:::

::: solution exr:ldiff-maximal-log
$0 < y < 1$ için $-\frac{1}{\log t}$'nin türevi $\frac{1}{t \log^2 t}$'dir, bu yüzden $y \le \frac12$ için $\int_0^y f = \frac{1}{|\log y|}$ olur. Özellikle $\lVert f \rVert_1 = \frac{1}{\log 2}$'dir. $0 < x < \frac14$ için $B(x, x) = (0, 2x)$ yuvarı şunu verir:
$$ Mf(x) \ge \frac{1}{2x} \int_0^{2x} f = \frac{1}{2x \lvert \log 2x \rvert} \ge \frac{1}{2x \lvert \log x \rvert} , $$
çünkü $|\log 2x| = |\log x| - \log 2$ olur. $\frac{1}{2x |\log x|}$ fonksiyonunun $(0, \frac14)$ üzerindeki integrali sonsuzdur, çünkü bir ilkeli $-\frac12 \log |\log x|$'tir ve $x \to 0$ iken eksi sonsuza ıraksar. Demek ki $Mf$, sınırlı $(0, \frac14)$ kümesi üzerinde integrallenebilir değildir.
:::

::: solution exr:ldiff-two-indicators
Fonksiyon $\frac32$ etrafında simetriktir. $\frac32$ noktasında yarıçapı $r$ olan yuvarın içerdiği kütle, $r \le \frac12$ için $0$'dır, $\frac12 \le r \le \frac32$ için $2(r - \frac12)$'dir ve daha büyük $r$ için $2$'dir. $\frac{r - 1/2}{r}$ ortalaması $r = \frac32$ değerinde $\frac23$'e kadar artar ve ondan sonra $\frac1r$ azalır. Demek ki $Mf(\frac32) = \frac23$ olur.

$x \ge 3$ olsun. Yalnızca $[2, 3]$ aralığına ulaşan en iyi yuvar $B(x, x - 2)$'dir ve ortalaması $\frac{1}{2(x - 2)}$'dir. Her iki aralığa ulaşan en iyi yuvar $B(x, x)$'tir ve ortalaması $\frac1x$'tir. Bir aralığın bir parçasını kapsayan bir yuvar, daha büyük bir ortalamayla hepsini kapsayacak kadar büyüyebilir. Bu yüzden şu sağlanır:
$$ Mf(x) = \max\Big( \frac{1}{2(x - 2)}, \frac1x \Big) , $$
ve bu değer $[3, 4]$ üzerinde $\frac{1}{2(x - 2)}$'dir ve $x \ge 4$ için $\frac1x$'tir. $[0, 3]$ üzerinde $Mf \ge \frac12$'dir. Böylece $\alpha \le \frac14$ için $\{ Mf > \alpha \} = (3 - \frac1\alpha, \frac1\alpha)$ olur ve uzunluğu $\frac2\alpha - 3$'tür. @thm:ldiff-maximal-inequality teoremindeki sınır $\frac{3}{\alpha} \lVert f \rVert_1 = \frac6\alpha$'dır, yani yaklaşık üç kat daha büyüktür.
:::

::: solution exr:ldiff-window-average
$|x - y| \le \varepsilon$ için $\varphi_\varepsilon(x - y) = \frac{1}{2\varepsilon}$ olur, aksi hâlde $0$ olur. Bu yüzden şu sağlanır:
$$ f * \varphi_\varepsilon(x) = \frac{1}{2\varepsilon} \int_{x - \varepsilon}^{x + \varepsilon} f(y) \, dy = A_\varepsilon f(x) , $$
çünkü iki uç nokta bir sıfır kümesi oluşturur. $f = \mathbf{1}_{[0, 1]}$ ve $\varepsilon \le 1$ için $f * \varphi_\varepsilon(0) = \frac12$ olur, bu yüzden limit $\frac12 \ne f(0)$'dır.
:::

::: solution exr:ldiff-ac-bv
$\varepsilon = 1$ için $\delta$ alın ve $[a, b]$ aralığını uzunluğu $\delta$'dan küçük $j$ aralığa bölün. $P$ bir bölüntü olsun ve ona $j - 1$ kesim noktasını ekleyin. Bu, $V(F, P)$'yi küçültmez. Yeni bölüntünün $j$ aralıktan birinin içindeki parçaları ayrıktır ve toplam uzunlukları $\delta$'dan küçüktür, bu yüzden toplamları $1$'den küçüktür. Böylece $V(F, P) < j$ olur ve $V_a^b(F) \le j$ olur.

$\mathbf{1}_{[1/2, 1]}$ fonksiyonunun $[0, 1]$ üzerindeki değişimi $1$'dir, ama sürekli değildir, bu yüzden mutlak sürekli değildir.
:::

::: solution exr:ldiff-half-density
$m(E) > 0$ olduğunu varsayın. @thm:ldiff-density gereğince $E$'nin hemen her noktası $E$'nin bir yoğunluk noktasıdır, yani böyle bir $x$ noktası vardır. O zaman $m(E \cap (x - r, x + r)) / 2r \to 1$ olur, bu yüzden küçük bir $r$ için bu oran $\frac12$'den büyüktür. Bu, hipotezle çelişir, dolayısıyla $m(E) = 0$ olur.
:::

::: solution exr:ldiff-jump-derivative
$J$ fonksiyonu artandır ve sağdan süreklidir, ayrıca $J(x) \le \sum_k d_k$ olur. Lebesgue-Stieltjes ölçüsü $\mu_J$, $(s, t]$ aralığına $\sum_{s < x_k \le t} d_k$ kütlesini verdiği için her $x_k$ noktasına $d_k$ kütlesini koyar. $\mu_J$ ölçüsü, sıfır kümesi olan sayılabilir $\{ x_1, x_2, \dots \}$ kümesi üzerinde yaşar, bu yüzden $\mu_J \perp m$ olur ve @prop:ldiff-measure-derivative içinde $g = 0$ olur. $(x, x + h]$ ve $(x - h, x]$ aralıkları $x$'e iyi biçimde büzülür ve $\mu_J$ onlara $J(x + h) - J(x)$ ve $J(x) - J(x - h)$ kütlelerini verir. Dolayısıyla hemen her $x$ için iki tek taraflı fark bölümü de $0$'a yakınsar ve $J'(x) = 0$ olur.
:::

::: solution exr:ldiff-vitali-proof
$R$, yarıçapların supremumu olsun ve $\mathcal{F}_j$, $j \ge 0$ için $\mathcal{F}$'nin yarıçapı $(2^{-j-1} R, 2^{-j} R]$ içinde olan yuvarlarından oluşsun. Zorn lemması gereğince $\mathcal{G}_0$, $\mathcal{F}_0$'ın maksimal bir ayrık alt ailesi olsun. $j \ge 1$ için $\mathcal{G}_j$, $\mathcal{F}_j$ içinde $\mathcal{G}_0 \cup \dots \cup \mathcal{G}_{j-1}$ içindeki hiçbir yuvarla kesişmeyen yuvarların maksimal bir ayrık alt ailesi olsun. $\mathcal{G}$, bütün $\mathcal{G}_j$ ailelerinin birleşimi olsun. Bu ailenin yuvarları ayrıktır.

$B = B(x, r)$, $\mathcal{F}_j$ içinde olsun. $B$, $\mathcal{G}_0 \cup \dots \cup \mathcal{G}_j$ içindeki hiçbir yuvarla kesişmeseydi onu $\mathcal{G}_j$'ye ekleyebilirdik. Demek ki $B$, $i \le j$ için $\mathcal{G}_i$ içindeki bir $B' = B(x', r')$ yuvarıyla kesişir. O zaman $r' > 2^{-i-1} R \ge 2^{-j-1} R \ge \frac{r}{2}$ olur, yani $r \le 2r'$ olur. $y \in B$ noktası için $|y - x'| < 2r + r' \le 5r'$ olur, bu yüzden $B \subseteq 5B'$ olur.

Ayrık yuvarlar rasyonel koordinatlı farklı noktalar kapsar, bu yüzden $\mathcal{G}$ sayılabilirdir.
:::

::: solution exr:ldiff-dyadic-maximal
$\{ M_d f > \alpha \}$ kümesi, $\frac{1}{m(Q)} \int_Q |f| > \alpha$ olan dyadik $Q$ aralıklarının birleşimidir. Böyle bir $Q$ için $m(Q) < \lVert f \rVert_1 / \alpha$ olur. Verilen bir $Q$'yu kapsayan dyadik aralıklar, uzunlukları ikişer katına çıkan bir zincir oluşturur, bu yüzden bu özelliğe sahip olanlar yalnızca sonlu sayıdadır ve $Q$ bunların en büyüğünün içindedir. İki dyadik aralık ya ayrıktır ya da biri öbürünü kapsar. Bu yüzden en büyük $Q_1, Q_2, \dots$ aralıkları ayrıktır ve kümeyi örter. O zaman şu sağlanır:
$$ m\{ M_d f > \alpha \} = \sum_j m(Q_j) \le \sum_j \frac{1}{\alpha} \int_{Q_j} |f| \le \frac{1}{\alpha} \lVert f \rVert_1 . $$
:::

::: solution exr:ldiff-lp-points
Her rasyonel $q$ için $|f - q|^p \le 2^{p-1} (|f|^p + |q|^p)$ yerel integrallenebilirdir. @thm:ldiff-lebesgue-differentiation gereğince, dışında $A_r(|f - q|^p)(x) \to |f(x) - q|^p$ olan bir $Z_q$ sıfır kümesi vardır. Bütün $Z_q$ kümelerinin birleşimi $Z$ bir sıfır kümesidir. $x \notin Z$ ve $\varepsilon > 0$ olsun ve $|f(x) - q| < \varepsilon$ olan bir rasyonel $q$ alın. $m / m(B(x, r))$ ölçüsüyle $B(x, r)$ üzerinde @thm:lsp-minkowski şunu verir:
$$ \big( A_r(|f - f(x)|^p)(x) \big)^{1/p} \le \big( A_r(|f - q|^p)(x) \big)^{1/p} + |q - f(x)| . $$
$r \to 0$ iken sağ taraf $2 |f(x) - q| < 2\varepsilon$ değerine yakınsar. Demek ki sol taraf $0$'a yakınsar.
:::

::: solution exr:ldiff-ftc-proof
@thm:ldiff-ftc gereğince $F(t) - F(s) = \int_s^t F'$ olur. Bir $P$ bölüntüsü için şu sağlanır:
$$ V(F, P) = \sum_i \Big| \int_{x_{i-1}}^{x_i} F' \Big| \le \int_a^b |F'| , $$
bu yüzden $V_a^b(F) \le \int_a^b |F'|$ olur. @thm:ldiff-ftc ispatı, $v$ değişim fonksiyonunun mutlak sürekli olduğunu gösterir ve $v$ artandır. Bu yüzden $v(a) = 0$ ve $v(b) = V_a^b(F)$ ile $v(b) - v(a) = \int_a^b v'$ olur. $h > 0$ için $[a, x + h]$ aralığının $\{ a, x, x + h \}$ bölüntüsü $|F(x + h) - F(x)| \le v(x + h) - v(x)$ verir. Bu yüzden iki türevin de var olduğu her yerde, yani hemen her yerde, $|F'(x)| \le v'(x)$ olur. O zaman $\int_a^b |F'| \le \int_a^b v' = V_a^b(F)$ olur.
:::

::: solution exr:ldiff-hardylittlewood1930
$G(x) = \int_0^x |f| - \alpha x$ olsun. Bu sürekli bir fonksiyondur ve integral $x < 0$ için işaretle alınır. Bir $x$ noktasında ancak ve ancak bir $y > x$ için $G(y) > G(x)$ ise $M^+ f(x) > \alpha$ olur. $O$, bu noktaların kümesi olsun. $G$ sürekli olduğundan $O$ açıktır.

$x \to \infty$ iken $G(x) \le \lVert f \rVert_1 - \alpha x \to -\infty$ olur ve $x \to -\infty$ iken $G(x) \ge \alpha |x| - \lVert f \rVert_1 \to \infty$ olur. $(a, b)$, $O$'nun olabildiğince büyük bir bağlantılı parçası olsun. $b = \infty$ ise $x > a$ alın ve $G$'nin $[x, \infty)$ üzerinde en büyük olduğu bir $z \ge x$ noktası seçin. O zaman $z \in O$ olur ki bu imkânsızdır. Demek ki $b$ sonludur ve $b \notin O$ olur, yani her $y > b$ için $G(y) \le G(b)$ olur.

Bu, doğan güneş lemmasıdır: $(a, b)$ üzerinde $G \le G(b)$ olur. Bir $x \in (a, b)$ için $G(x) > G(b)$ olduğunu varsayın ve $z$, $G$'nin $[x, b]$ üzerinde en büyük olduğu bir nokta olsun. O zaman $z < b$ ve $z \in O$ olur, yani bir $y > z$ için $G(y) > G(z) \ge G(x) > G(b)$ olur. O zaman $y > b$ olur, bu da imkânsızdır.

$-\infty$ noktasında $G \to \infty$ olduğundan $a$ sonludur. O zaman $a \notin O$ olması $G(b) \le G(a)$ verir ve süreklilik $G(a) \le G(b)$ verir. Demek ki $G(a) = G(b)$ olur, yani $\int_a^b |f| = \alpha (b - a)$ olur. $O$'nun ayrık $(a_k, b_k)$ parçaları üzerinden toplayınca şu elde edilir:
$$ m\{ M^+ f > \alpha \} = \sum_k (b_k - a_k) = \frac{1}{\alpha} \sum_k \int_{a_k}^{b_k} |f| \le \frac{1}{\alpha} \lVert f \rVert_1 . $$
:::

::: solution exr:ldiff-vitali1908
$U$, $E$'yi kapsayan sınırlı bir açık aralık olsun. $\mathcal{V}$'nin $U$ içinde kalan aralıkları hâlâ $E$'nin bir Vitali örtüsüdür, bu yüzden yalnızca bunları kullanırız. $I_1$'i seçin. $I_1, \dots, I_k$ seçilmişse ve $E$'yi örtmüyorsa, $s_k$, $\mathcal{V}$'nin bunların hiçbiriyle kesişmeyen aralıklarının uzunluklarının supremumu olsun. $E$'nin, kapalı $I_1 \cup \dots \cup I_k$ kümesinin dışındaki bir noktası böyle aralıkların içindedir, bu yüzden $0 < s_k \le m(U)$ olur. Bunların arasından uzunluğu $\frac12 s_k$'dan büyük olan $I_{k+1}$'i seçin. Seçim durursa $E$ örtülmüştür. Aksi hâlde $I_k$ aralıkları ayrıktır ve $U$ içindedir, bu yüzden $\sum_k m(I_k) \le m(U)$ olur ve $m(I_k) \to 0$ olur.

$j$ sabit olsun ve $x \in E$, $I_1 \cup \dots \cup I_j$ kümesinin dışında olsun. $x$'i kapsayan ve $I_1, \dots, I_j$ ile kesişmeyen bir $I \in \mathcal{V}$ vardır. $I$ hiçbir $I_k$ ile kesişmeseydi, her $k$ için $m(I) \le s_k < 2 m(I_{k+1})$ olurdu, yani $m(I) = 0$ olurdu, bu imkânsızdır. $k > j$, $I \cap I_k \ne \emptyset$ olan ilk indis olsun. O zaman $I$, $I_1, \dots, I_{k-1}$ ile kesişmez, bu yüzden $m(I) \le s_{k-1} < 2 m(I_k)$ olur. $I_k$ ile kesişen ve ondan iki kattan kısa olan bir aralık, $5 I_k$ içindedir; bu, aynı merkezli ve $5$ kat uzun aralıktır. Böylece şu sağlanır:
$$ m^*\Big( E \setminus \bigcup_k I_k \Big) \le \sum_{k > j} 5 \, m(I_k) , $$
ve bu değer $j \to \infty$ iken $0$'a yakınsar.
:::

::: solution exr:ldiff-compute
Dizide $13$ tane bir var, bu yüzden $\sum_j |a_j| = 13$ olur ve hiçbir iki bir komşu değildir. Sayımlar şöyleydi:

| $\alpha$ | $\#\{ Ma > \alpha \}$ | $\frac{3}{\alpha} \sum_j \lvert a_j \rvert$ |
| --- | --- | --- |
| $0.05$ | $255$ | $780$ |
| $0.1$ | $119$ | $390$ |
| $0.25$ | $39$ | $156$ |
| $0.5$ | $13$ | $78$ |

$j$ konumundaki tek bir bir, $Ma(i) \ge \frac{1}{2|i - j| + 1}$ verir ve yakında başka bir bir yoksa eşitlik sağlanır. Bu yüzden $\alpha = \frac12$ için yalnızca $13$ tane bir sayılır ve $\alpha = \frac14$ için birlerin her biri kendisini ve $2$ komşusunu ekler, $3 \cdot 13 = 39$. $\alpha = 0.1$ için $|i - j| \le 4$ uzaklıkları $9 \cdot 13 = 117$ nokta verir. $0$'dan sayıldığında $245$ ve $253$ konumlarındaki birler $249$ noktasını paylaşır. $879$ ve $891$ konumlarındaki birler, aralıklarının arasındaki $3$ noktayı ekler, çünkü $\frac{2}{13} > 0.1$'dir. Böylece sayı $119$ olur.
:::

::: solution exr:ldiff-lean
`MeasureTheory.setAverage_const` gereğince, sonlu pozitif ölçülü bir küme üzerinde bir sabitin ortalaması olan `⨍ x in s, c`, o sabittir. Bunu Lean 4.36.0 ve Mathlib ile kontrol ettik.

```lean
import Mathlib.MeasureTheory.Integral.Average
import Mathlib.MeasureTheory.Covering.Differentiation
import Mathlib.MeasureTheory.Measure.Lebesgue.Basic

open MeasureTheory

theorem average_const_ball (x : ℝ) {r : ℝ} (hr : 0 < r) (c : ℝ) :
    ⨍ _ in Metric.ball x r, c = c :=
  setAverage_const (Metric.measure_ball_pos volume x hr).ne' measure_ball_lt_top.ne c

#check @VitaliFamily.ae_tendsto_average
```

`#check` komutu, bir `v` Vitali ailesi için teoremi yazdırır. Vitali ailesi, Mathlib'de, her noktanın çevresinde o noktaya büzülen ve bir örtü özelliği taşıyan kümelerin seçimine verilen addır. `f` yerel integrallenebilirse, hemen her `x` için `⨍ y in a, f y ∂μ` ortalamaları `v.filterAt x` boyunca `f x` değerine yakınsar.
:::
