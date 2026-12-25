---
title: Sıfır ölçü ve Sard teoremi
source: content/G4-manifolds/04-partitions-whitney/04-pou-sard.md
source_hash: "64f7cfa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F \colon M \to N$ pürüzsüz bir dönüşüm olsun. Bu dönüşümün diferansiyelinin örten olmadığı yerler kritik noktalardır. Kritik noktaların görüntüleri ise kritik değerlerdir (@def:sie-critical-point, @def:sie-regular-value). Bölüm 3, bir regüler değerin ters görüntüsünün bir altmanifold olduğunu gösterdi. Bu kısım regüler değerlerin bol olduğunu gösterir: kritik değerler sıfır ölçülü bir küme oluşturur. Yani pürüzsüz bir dönüşümün hemen hemen her değeri regülerdir ve bir ispat gerektirdiğinde birini seçebiliriz.

## Öklid uzayında ve bir manifoldda sıfır ölçülü kümeler

N2 ve N3, sıfır ölçülü kümeleri kutularla ya da aralıklarla yapılan sayılabilir örtülerle tanımladı (@rem:mult-measure-zero, @def:leb-measure-zero). Tanımı $\mathbb{R}^n$ içinde hatırlatır ve manifoldlara taşırız.

::: definition def:pou-measure-zero (Sıfır ölçülü küme)
Her $\varepsilon > 0$ için $A$ kümesini örten ve $\sum_j \operatorname{vol}(Q_j) < \varepsilon$ olan sayılabilir çoklukta kapalı küp $Q_1, Q_2, \dots$ varsa, $A \subseteq \mathbb{R}^n$ kümesi sıfır ölçülüdür. Pürüzsüz bir $n$-manifold $M$ içindeki bir $A$ alt kümesi, $M$'nin her pürüzsüz haritası $(U, \varphi)$ için $\varphi(A \cap U)$ kümesi $\mathbb{R}^n$ içinde sıfır ölçülü olduğunda $M$ içinde sıfır ölçülüdür. Bu, **manifoldda sıfır ölçülü** (measure zero in a manifold) olma kavramıdır.
:::

::: lean def:pou-measure-zero
:::

Kutular ve küpler aynı sıfır ölçülü kümeleri verir, çünkü bir kutu, toplam hacmi kendi hacmine istediğimiz kadar yakın olan sonlu sayıda küçük küple örtülebilir. Açık ve kapalı küpler de aynı kümeleri verir: her küpü biraz büyütün. $\mathbb{R}^n$ içinde üç olgu tekrar tekrar kullanılır.

1. Sıfır ölçülü bir kümenin her alt kümesi sıfır ölçülüdür.
2. Sıfır ölçülü $A_1, A_2, \dots$ kümelerinin sayılabilir bir birleşimi sıfır ölçülüdür: $A_j$ kümesini toplam hacmi $\varepsilon/2^j$ olan küplerle örtün.
3. Boş olmayan bir açık küme sıfır ölçülü değildir. Böyle bir küme hacmi $v > 0$ olan bir $Q$ kapalı küpünü içerir. $Q$ kompakt olduğundan, $Q$'nun toplam hacmi $v$'den küçük açık küplerle bir örtüsünün sonlu bir alt örtüsü vardır ve bu, N2'nin içerik tanımıyla (@def:content-zero) mümkün değildir.

Dolayısıyla sıfır ölçülü bir kümenin tümleyeni yoğundur. $\{ x^n = c \}$ hiperdüzlemi sıfır ölçülüdür; çünkü her biri her $\delta > 0$ için hacmi $(2k)^{n-1} \delta$ olan bir kutunun içinde kalan $[-k, k]^{n-1} \times \{ c \}$ parçalarının sayılabilir bir birleşimidir.

Manifold üzerindeki tanım her haritada bir koşul ister. Sonraki önerme tek bir atlasın yeterli olduğunu gösterir, çünkü geçiş dönüşümleri sıfır ölçülü kümeleri korur.

::: proposition prop:pou-measure-zero-invariant (C¹ dönüşümler sıfır ölçülü kümeleri korur)
$U \subseteq \mathbb{R}^n$ açık olsun, $F \colon U \to \mathbb{R}^n$ bir $C^1$ sınıfı dönüşüm olsun ve $A \subseteq U$ sıfır ölçülü olsun. O zaman $F(A)$ sıfır ölçülüdür.
:::

::: proof
$U$ açık kümesi, aynı merkezli biraz daha büyük bir $K'$ kapalı küpü de $U$ içinde kalacak biçimdeki $K$ kapalı küplerinin sayılabilir bir birleşimidir. İkinci olgu gereğince, böyle tek bir $K$ için $F(A \cap K)$ kümesinin sıfır ölçülü olduğunu göstermek yeterlidir. $K'$ küpü kompakt ve dışbükeydir, $DF$ türevi de onun üzerinde süreklidir; bu yüzden bir $L$ için $K'$ üzerinde $\lVert DF \rVert \le L$ olur. Ortalama değer eşitsizliğine (@thm:mean-value-inequality) göre $\mathbf{x}, \mathbf{y} \in K'$ için $\lVert F(\mathbf{x}) - F(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ olur.

$\varepsilon > 0$ olsun ve $A \cap K$ kümesini toplam hacmi $\varepsilon$'dan küçük $Q_j$ kapalı küpleriyle örtün. Her kenarı, $K$ ile $K'$ küpünün sınırı arasındaki uzaklıktan küçük alabilir ve $K$'ya değmeyen küpleri atabiliriz. O zaman her $Q_j$ kümesi $K'$ içinde kalır. Kenarı $s$ olan bir küpün çapı $\sqrt{n} \, s$ olduğundan görüntüsü yarıçapı $L \sqrt{n} \, s$ olan bir yuvarın, dolayısıyla kenarı $2L\sqrt{n} \, s$ olan bir küpün içinde kalır. Böylece $F(A \cap K)$, toplam hacmi $(2L\sqrt{n})^n \varepsilon$'dan küçük küplerle örtülür. $\varepsilon$ keyfî olduğundan $F(A \cap K)$ sıfır ölçülüdür.
:::

::: lean prop:pou-measure-zero-invariant
:::

$\mathcal{A}$, $M$'nin pürüzsüz bir atlası olsun ve $\mathcal{A}$'nın her haritası için $\varphi(A \cap U)$ sıfır ölçülü olsun. $(V, \psi)$ herhangi bir pürüzsüz harita olsun. İkinci sayılabilirlik sayesinde $\mathcal{A}$'nın sayılabilir çoklukta $(U_i, \varphi_i)$ haritası $M$'yi örter ve
$$ \psi(A \cap V) = \bigcup_i (\psi \circ \varphi_i^{-1}) \big( \varphi_i(A \cap U_i \cap V) \big) . $$
Her parça, sıfır ölçülü bir kümenin pürüzsüz bir geçiş dönüşümü altındaki görüntüsüdür; bu yüzden sıfır ölçülüdür, birleşimleri de öyledir. Yani $M$ içinde sıfır ölçülü olma tek bir atlasta test edilebilir ve bir difeomorfizma sıfır ölçülü kümeleri korur. Yukarıdaki üç olgu $M$ içinde de geçerlidir: özellikle $M$ içinde sıfır ölçülü bir kümenin tümleyeni yoğundur.

## Daha küçük bir manifoldun görüntüsü

::: proposition prop:pou-mini-sard (Düşük boyutlu manifoldların görüntüleri) {lean="none: this library has sets of measure zero, but not this result"}
$M$ pürüzsüz bir $m$-manifold, $N$ pürüzsüz bir $n$-manifold olsun, $m < n$ olsun ve $F \colon M \to N$ pürüzsüz olsun. O zaman $F(M)$, $N$ içinde sıfır ölçülüdür.
:::

::: proof
Önce $M = U$, $\mathbb{R}^m$ içinde açık ve $N = \mathbb{R}^n$ olsun. $G \colon U \times \mathbb{R}^{n - m} \to \mathbb{R}^n$ dönüşümünü $G(\mathbf{x}, \mathbf{y}) = F(\mathbf{x})$ ile tanımlayın. Bu dönüşüm $\mathbb{R}^n$'nin açık bir kümesinde pürüzsüzdür ve $F(U) = G(U \times \{ \mathbf{0} \})$ olur. $U \times \{ \mathbf{0} \}$ kümesi bir hiperdüzlemde kalır, bu yüzden sıfır ölçülüdür; @prop:pou-measure-zero-invariant ise $F(U)$ kümesinin sıfır ölçülü olduğunu gösterir.

Genel durumda, $M$'yi sayılabilir çoklukta $(U_i, \varphi_i)$ haritasıyla örtün; öyle ki $F(U_i)$ kümesi $N$'nin bir $(V_i, \psi_i)$ haritasının tanım kümesinde kalsın. O zaman $\psi_i(F(U_i))$ kümesi, $\varphi_i(U_i)$ kümesinin $\psi_i \circ F \circ \varphi_i^{-1}$ yerel temsilcisi altındaki görüntüsüdür ve ilk durum gereğince sıfır ölçülüdür. Tek bir atlas yeterli olduğundan $F(M)$, $N$ içinde sıfır ölçülü kümelerin sayılabilir bir birleşimidir.
:::

Düzlemdeki pürüzsüz bir eğri sıfır ölçülü bir kümedir; $\mathbb{R}^3$ içindeki pürüzsüz bir yüzey de öyledir. @fig:pou-mini-sard, ispattaki örtüleri bir eğri için gösterir. İspat türevlenebilir bir dönüşüm ister. Sürekli bir eğri, Peano eğrisinin yaptığı gibi bir kareyi doldurabilir ve görüntüsü sıfır ölçülü olmaz.

::: figure fig:pou-mini-sard {fig=g4-pou-mini-sard width=1.0}
Düzlemde, karelerle örtülmüş, $S^1$'in görüntüsü olan kapalı pürüzsüz bir eğri. (a) Bir ızgaranın eğriye değen, kenarı $1/4$ olan kareleri. (b) Kenarı $1/16$ olan kareler. Karelerin toplam alanı her parçanın altında yazılıdır. Alan yaklaşık olarak kenarla orantılıdır, bu yüzden kenar küçüldükçe $0$'a yakınsar.
:::

## Sard teoremi

Sard teoreminin ispatı, Fubini teoreminin sıfır ölçülü kümeler için bir biçimini kullanır. Buna yalnızca kompakt kümeler için ihtiyacımız var ve bu durumda kısa bir ispatı vardır.

::: lemma lem:pou-fubini (Sıfır ölçülü dilimler)
$K \subseteq \mathbb{R} \times \mathbb{R}^{n-1}$ kompakt olsun ve her $K_t = \{ \mathbf{y} : (t, \mathbf{y}) \in K \}$ diliminin $\mathbb{R}^{n-1}$ içinde sıfır ölçülü olduğunu varsayın. O zaman $K$, $\mathbb{R}^n$ içinde sıfır ölçülüdür.
:::

::: proof
$K \subseteq [a, b] \times \mathbb{R}^{n-1}$ ve $\varepsilon > 0$ olsun. Her $K_t$ dilimi kompakttır, bu yüzden toplam hacmi $\varepsilon$'dan küçük sonlu sayıda açık küple örtülür; bunların birleşimine $O_t$ deyin. Kompakt $K$ kümesi, kapalı $\{ t \} \times (\mathbb{R}^{n-1} \setminus O_t)$ kümesiyle kesişmez, bu yüzden ona pozitif uzaklıktadır. Dolayısıyla $K \cap (I_t \times \mathbb{R}^{n-1}) \subseteq I_t \times O_t$ olacak biçimde $t$'yi içeren bir $I_t$ açık aralığı vardır. Sonlu sayıda $I_t$, $[a, b]$ aralığını örter ve $[a, b]$ içindeki her nokta en çok ikisinde kalana dek aralıkları atabiliriz. Her birinin uzunluğu en çok $1$ ise toplam uzunlukları en çok $2(b - a + 2)$ olur. $I_t \times O_t$ kutuları $K$'yı örter ve toplam hacimleri $2(b - a + 2)\varepsilon$'dan küçüktür.
:::

::: lean lem:pou-fubini
:::

::: theorem thm:pou-sard (Sard teoremi) {lean="none: Mathlib has Sard's theorem only for maps of a vector space to itself"}
$M$ ve $N$ pürüzsüz manifoldlar olsun ve $F \colon M \to N$ pürüzsüz olsun. O zaman $F$'nin kritik değerlerinin kümesi $N$ içinde sıfır ölçülüdür.
:::

Bu, **Sard teoremi**dir (Sard's theorem). Üçüncü olgu gereğince $F$'nin regüler değerleri $N$ içinde yoğundur. $F(M)$ dışında kalan bir nokta, ters görüntüsü boş olan bir regüler değerdir. $\dim M < \dim N$ ise $M$'nin her noktası kritiktir ve teorem $F(M)$ kümesinin sıfır ölçülü olduğunu söyler; bu da yine @prop:pou-mini-sard önermesidir.

Aşağıdaki ispat Milnor'unkidir [@milnor1965]. Haritalar, @prop:pou-mini-sard ispatındaki gibi, işi $\mathbb{R}^m$ ve $\mathbb{R}^n$'ye indirger. Öyleyse $U \subseteq \mathbb{R}^m$ açık olsun, $F \colon U \to \mathbb{R}^n$ pürüzsüz olsun ve $C$, $F$'nin kritik noktalarının kümesi olsun. $F(C)$ kümesinin sıfır ölçülü olduğunu $m$ üzerinden tümevarımla ispatlarız. $m = 0$ için $U$ en çok bir noktadan oluşur ve $n \ge 1$ iken görüntüsü sıfır ölçülüdür. $n = 0$ iken kritik nokta yoktur. Şimdi $m \ge 1$ olsun.

$k \ge 1$ için $C_k$, $F$'nin $1$'den $k$'ye kadar mertebedeki bütün kısmi türevlerinin sıfır olduğu $U$ noktalarının kümesi olsun. Bu kümeler kapalıdır ve $C \supseteq C_1 \supseteq C_2 \supseteq \cdots$ olur. İspat üç adımdır.

1. **$F(C \setminus C_1)$ sıfır ölçülüdür.** $n = 1$ ise $C = C_1$ olur ve gösterilecek bir şey yoktur. $n \ge 2$ ve $\mathbf{p} \in C \setminus C_1$ olsun. Bir birinci kısmi türev $\mathbf{p}$'de $0$ değildir; numaraları $\partial F^1/\partial x^1(\mathbf{p}) \ne 0$ olacak biçimde değiştirin. $\mathbf{x} \mapsto \big( F^1(\mathbf{x}), x^2, \dots, x^m \big)$ dönüşümünün $\mathbf{p}$'de tersinir bir türevi vardır; bu yüzden ters fonksiyon teoremine göre $\mathbf{p}$'nin bir $V$ komşuluğunu açık bir $V'$ kümesi üzerine gönderen bir $\eta$ difeomorfizmasıdır. $G = F \circ \eta^{-1}$ dönüşümü $G(t, \mathbf{y}) = \big( t, G_t(\mathbf{y}) \big)$ biçimindedir; bu yüzden her $\{ t \} \times \mathbb{R}^{m-1}$ hiperdüzlemini $\{ t \} \times \mathbb{R}^{n-1}$ içine gönderir. Türevi şu blok biçimine sahiptir:
$$ DG(t, \mathbf{y}) = \begin{pmatrix} 1 & 0 \\ * & DG_t(\mathbf{y}) \end{pmatrix} , $$
dolayısıyla $(t, \mathbf{y})$ noktası, ancak ve ancak $\mathbf{y}$ noktası $G_t$ için kritik ise $G$ için kritiktir. $m$ üzerinden tümevarımla, her $G_t$ dönüşümünün kritik değerleri $\mathbb{R}^{n-1}$ içinde sıfır ölçülüdür. $G$'nin $V'$ içindeki kritik noktaları $\eta(C \cap V)$ kümesidir ve $F(C \cap V)$ bunların görüntülerinin kümesidir. $V'$ içindeki kapalı bir küme kompakt kümelerin sayılabilir bir birleşimidir; yani $F(C \cap V)$, dilimleri sıfır ölçülü olan kompakt kümelerin sayılabilir bir birleşimidir. @lem:pou-fubini gereğince bunların her biri sıfır ölçülüdür. Sayılabilir çoklukta böyle $V$, $C \setminus C_1$ kümesini örter.
2. **$k \ge 1$ için $F(C_k \setminus C_{k+1})$ sıfır ölçülüdür.** $\mathbf{p} \in C_k \setminus C_{k+1}$ olsun. Bir $F^i$ bileşeninin $k$. mertebeden bir $w$ kısmi türevi $C_k$ üzerinde sıfırdır ve birinci türevi $\mathbf{p}$'de $0$ değildir, örneğin $\partial w/\partial x^1(\mathbf{p}) \ne 0$. Birinci adımdaki gibi $\eta(\mathbf{x}) = \big( w(\mathbf{x}), x^2, \dots, x^m \big)$, $\mathbf{p}$'nin bir $V$ komşuluğunun difeomorfizmasıdır ve $C_k \cap V$ kümesini $\{ 0 \} \times \mathbb{R}^{m-1}$ hiperdüzlemine gönderir. $g$, $F \circ \eta^{-1}$ dönüşümünün bu hiperdüzleme kısıtlaması olsun; bu, $\mathbb{R}^{m-1}$'in açık bir kümesinde pürüzsüz bir dönüşümdür. $F \circ \eta^{-1}$'in bütün birinci kısmi türevleri $\eta(C_k \cap V)$ üzerinde sıfırdır, bu yüzden bu noktalar $g$ için kritiktir. Tümevarımla $g$ bunları sıfır ölçülü bir kümeye gönderir ve bu küme $F(C_k \cap V)$'dir. Sayılabilir çoklukta böyle $V$, $C_k \setminus C_{k+1}$ kümesini örter.
3. **$kn \ge m$ iken $F(C_k)$ sıfır ölçülüdür.** $Q \subseteq U$ kenarı $\delta$ olan bir kapalı küp olsun. Taylor formülüne (@thm:taylor-higher-order-rn) göre, öyle bir $c$ sabiti vardır ki $\mathbf{x} \in C_k \cap Q$ ve $\mathbf{x} + \mathbf{h} \in Q$ için $\lVert F(\mathbf{x} + \mathbf{h}) - F(\mathbf{x}) \rVert \le c \lVert \mathbf{h} \rVert^{k+1}$ olur. $Q$'yu kenarı $\delta/r$ olan $r^m$ küpe bölün. $C_k$'nin bir $\mathbf{x}$ noktasını içeren küçük bir küpün, $\lVert \mathbf{h} \rVert \le \sqrt{m} \, \delta/r$ olan $\mathbf{x} + \mathbf{h}$ noktaları vardır; dolayısıyla görüntüsü, $a = 2c(\sqrt{m} \, \delta)^{k+1}$ olmak üzere kenarı $a/r^{k+1}$ olan bir küpün içinde kalır. Böyle küplerden en çok $r^m$ tane vardır; bu yüzden $F(C_k \cap Q)$ toplam hacmi en çok $r^m a^n r^{-(k+1)n}$ olan küplerle örtülür. $(k + 1)n > m$ olduğundan bu, $r \to \infty$ iken $0$'a gider.

Şimdi $C$, $C \setminus C_1$ kümesinin, $1 \le j < k$ için $C_j \setminus C_{j+1}$ kümelerinin ve $C_k$ kümesinin birleşimidir; burada $k \ge m/n$. Her parçanın görüntüsü sıfır ölçülüdür, bu yüzden $F(C)$ sıfır ölçülüdür. Böylece @thm:pou-sard ispatlanmış olur.

Üçüncü adım, çok sayıda türevin gerektiği tek yerdir. Sard, teoremi $r \ge \max(1, m - n + 1)$ olan $C^r$ sınıfı dönüşümler için daha ince bir ispatla gösterdi ve bu sınır keskindir [@sard1942]. Whitney, $C^1$ sınıfından bir $f \colon \mathbb{R}^2 \to \mathbb{R}$ fonksiyonu ve $f$'nin üzerinde sabit olmadığı bir kritik noktalar yayı buldu [@whitney1935b]. Kritik değerleri bir aralığı doldurur ve bu aralık sıfır ölçülü değildir.

## Bir simidin yüksekliği

$T$ şu dönel simit olsun:
$$ \mathbf{x}(u, v) = \big( (a + b \cos v) \cos u, \ (a + b \cos v) \sin u, \ b \sin v \big) , \qquad a > b > 0 , $$
bu simidi bir tekerlek gibi dik durdurun ve $f(\mathbf{x}) = x^1$ onun yüksekliği olsun. Her noktanın yakınındaki $(u, v)$ açıları $T$'nin pürüzsüz bir haritasının koordinatlarıdır (@ex:smf-torus) ve bu koordinatlarda $f = (a + b \cos v) \cos u$ olur. Kısmi türevleri şunlardır:
$$ \frac{\partial f}{\partial u} = -(a + b \cos v) \sin u , \qquad \frac{\partial f}{\partial v} = -b \sin v \cos u . $$
İkisi de yalnızca $\sin u = 0$ ve $\sin v = 0$ iken sıfırdır. Yani $f$'nin $u, v \in \{ 0, \pi \}$ olan dört kritik noktası ve dört kritik değeri vardır:
$$ a + b , \qquad a - b , \qquad -(a - b) , \qquad -(a + b) . $$
Diğer her $c$ değeri regülerdir ve $f^{-1}(c)$ kompakt bir $1$-manifolddur: $\lvert c \rvert > a + b$ için boş, $a - b < \lvert c \rvert < a + b$ için bir çember, $\lvert c \rvert < a - b$ için iki çemberdir. @fig:pou-sard bu seviye kümelerini çizer. Kritik değerler, seviye kümesinin biçiminin değiştiği yüksekliklerdir.

::: figure fig:pou-sard {fig=g4-pou-sard width=1.0}
(a) $a = 2$ ve $b = 0.75$ ile tekerlek gibi dik duran simit ve $f(\mathbf{x}) = x^1$ yüksekliğinin seviye kümeleri. Dört kritik nokta işaretlidir. (b) Dört kritik değer $\pm 2.75$ ve $\pm 1.25$ ile yükseklik ekseni ve aralarındaki seviye kümesindeki çember sayısı. Kritik değerler sonlu, yani sıfır ölçülü bir kümedir; @thm:pou-sard teoreminin söylediği gibi.
:::

::: check chk:pou-sard
1. $\mathbb{R}^n$ içinde sayılabilir bir kümenin sıfır ölçülü olduğunu gösterin.
2. $\mathbb{R}$ üzerinde $f(x) = x^3 - 3x$ fonksiyonunun kritik noktalarını ve kritik değerlerini bulun.
3. $f \colon \mathbb{R} \to \mathbb{R}$ sabit olsun. Hangi noktalar kritiktir ve hangi değerler kritiktir? Bu, @thm:pou-sard ile tutarlı mıdır?
:::
