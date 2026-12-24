---
title: Teğet ölçüler
source: content/N20-geometric-measure-theory/05-densities-marstrand/03-mdns-tangent-measures.md
source_hash: "69397fc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teğet düzlem, bir kümenin büyütülmüş resimlerinin limitidir. Şimdi bu limiti bir ölçü için alıyoruz. $\mathbb{R}^n$ üzerinde bir $\mu$ Radon ölçüsü, bir $x$ noktası ve $r > 0$ için şöyle tanımlayalım:
$$ \mu_{x,r}(A) = \mu(x + rA) , \qquad \int \varphi \, d\mu_{x,r} = \int \varphi \Big( \frac{y - x}{r} \Big) d\mu(y) . $$ {#eq:mdns-blow-up}
Bu, $\mu$'nün $\eta_{x,r}(y) = \frac{y - x}{r}$ dönüşümü altındaki görüntüsüdür. Bu bir Radon ölçüsüdür ve $\mu$'nün $x$ noktasında bir *büyütmesidir*. Üç kurala ihtiyacımız var:
$$ \mu_{x,r}(\overline{B}(y, \varrho)) = \mu(\overline{B}(x + ry, r\varrho)) , \qquad (\mu_{x,r})_{y,\varrho} = \mu_{x + ry, \, r\varrho} , \qquad \operatorname{supp} \mu_{x,r} = \eta_{x,r}(\operatorname{supp} \mu) . $$ {#eq:mdns-blow-up-rules}

::: definition def:mdns-tangent-measure (Teğet ölçü)
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü ve $x \in \mathbb{R}^n$ olsun. $\mathbb{R}^n$ üzerinde bir $\nu \ne 0$ Radon ölçüsü verilsin. $r_j \to 0$ olan $r_j > 0$ sayıları ve $c_j > 0$ sayıları, zayıf yıldız anlamda $c_j \, \mu_{x,r_j} \to \nu$ olacak şekilde varsa, $\nu$ ölçüsüne $\mu$'nün $x$ noktasında bir **teğet ölçü**sü (tangent measure) denir. Bütün bu ölçülerin kümesi $\operatorname{Tan}(\mu, x)$ ile gösterilir.
:::

$c_j$ çarpanları serbesttir. Sıfır ölçüsü sayılmaz, çünkü küçük çarpanlar onu her noktada verirdi. $\nu \in \operatorname{Tan}(\mu, x)$ ve $c > 0$, $\varrho > 0$ ise $c \, \nu \in \operatorname{Tan}(\mu, x)$ ve $\nu_{0,\varrho} \in \operatorname{Tan}(\mu, x)$ olur: $c \, c_j$ çarpanlarını ya da $\varrho \, r_j$ yarıçaplarını kullanın. $\mu$'nün desteğinin dışındaki bir noktada $\operatorname{Tan}(\mu, x)$ kümesi boştur.

## Varlık

::: proposition prop:mdns-tangent-exists (Teğet ölçüler vardır)
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü, $s \ge 0$ ve $x$, $0 < \Theta_*^s(\mu, x)$ ve $\Theta^{*s}(\mu, x) < \infty$ olan bir nokta olsun.

1. Her $r_j \to 0$ dizisinin öyle bir alt dizisi vardır ki bu alt dizi boyunca $r_j^{-s} \mu_{x,r_j}$ bir $\nu$ teğet ölçüsüne zayıf yıldız yakınsar. Bütün $\varrho > 0$ için şu geçerlidir:
$$ \omega_s \, \Theta_*^s(\mu, x) \, \varrho^s \le \nu(\overline{B}(0, \varrho)) \le \omega_s \, \Theta^{*s}(\mu, x) \, \varrho^s . $$ {#eq:mdns-tangent-mass}
2. $\operatorname{Tan}(\mu, x)$ kümesinin her elemanı, $c > 0$ ve madde 1'deki gibi bir $\nu$ limiti ile $c \, \nu$ biçimindedir.
:::

::: proof
*Madde 1.* $\mu_j = r_j^{-s} \mu_{x,r_j}$ olsun. O hâlde $\mu_j(\overline{B}(0, \varrho)) = r_j^{-s} \mu(\overline{B}(x, \varrho r_j))$ olur. Bu sayıların $j \to \infty$ için üst limiti en çok $\omega_s \Theta^{*s}(\mu, x) \varrho^s$, alt limiti en az $\omega_s \Theta_*^s(\mu, x) \varrho^s$ değerindedir. Demek ki her yuvarın kütlesi sınırlıdır ve @thm:hcov-weak-compactness gereğince bir alt dizinin bir $\nu$ zayıf yıldız limiti vardır. @prop:hcov-weak-limits gereğince kompakt kümeler limitte kütle kaybetmez; bu, @eq:mdns-tangent-mass içindeki alt sınırdır. $\varrho' > \varrho$ için aynı önerme $\nu(B(0, \varrho')) \le \omega_s \Theta^{*s}(\mu, x) \varrho'^s$ verir. $\varrho' \to \varrho$ alalım. Pozitif alt yoğunluk $\nu \ne 0$ olduğunu gösterir.

*Madde 2.* $c_j \mu_{x,r_j} \to \tau \ne 0$ olsun. Madde 1'deki gibi bir alt dizi ve $\varphi \ge 0$ ile $\overline{B}(0, 1)$ üzerinde $\varphi = 1$ koşullarını sağlayan bir $\varphi \in C_c(\mathbb{R}^n)$ fonksiyonu alalım. O hâlde $\int \varphi \, d\mu_j \to \int \varphi \, d\nu > 0$ ve $c_j r_j^s \int \varphi \, d\mu_j \to \int \varphi \, d\tau$ olur. Demek ki $c_j r_j^s$ bir $c$ sayısına yakınsar ve $\tau = c \, \nu$ olur; $\tau \ne 0$ olduğu için $c > 0$'dır.
:::

::: example ex:mdns-corner (Bir köşenin ve Cantor ölçüsünün teğet ölçüleri)
*Bir köşe.* $E$, ortak ucu $0$ olan ve aralarındaki açı $(0, \pi)$ içinde bulunan iki doğru parçasının birleşimi ve $\mu = \mathcal{H}^1 \llcorner E$ olsun. $V$, bu parçaları içeren, $0$'dan çıkan ışınların birleşimi olsun. Küçük $r$ için $r^{-1} \mu_{0,r}$ ve $\mathcal{H}^1 \llcorner V$ ölçüleri her sabit yuvar üzerinde aynıdır. Demek ki $\operatorname{Tan}(\mu, 0) = \{ c \, \mathcal{H}^1 \llcorner V : c > 0 \}$ olur. Bir doğru parçasının bir iç noktasında teğet ölçüler, $\mathcal{H}^1$ ölçüsünün bu parçanın doğrusu üzerindeki katlarıdır.

*$0$ noktasında Cantor ölçüsü.* $2^k \nu_{0,3^{-k}}$ ölçüsü $[0, 1]$ aralığına $1$ kütlesini verir ve orada $\nu$'ye eşittir. $[0, 3^k]$ üzerinde $3^k C$ kümesinin doğal ölçüsüdür ve toplam kütlesi $2^k$'dir. $k \ge i$ için bu ölçüler $[0, 3^i]$ üzerinde aynıdır, dolayısıyla desteği $\bigcup_k 3^k C$ olan bir $\nu^\infty$ ölçüsüne yakınsarlar. Bir $r_j \to 0$ dizisi için, $1 \le \varrho_j < 3$ olmak üzere $r_j = 3^{-k_j} \varrho_j$ yazalım. $\varrho_j$ dizisinin bir alt dizisi bir $\varrho$ sayısına yakınsar ve o zaman $2^{k_j} \nu_{0,r_j} = (2^{k_j} \nu_{0,3^{-k_j}})_{0,\varrho_j}$ ölçüsü $(\nu^\infty)_{0,\varrho}$ ölçüsüne yakınsar. Buna göre $\operatorname{Tan}(\nu, 0) = \{ c \, (\nu^\infty)_{0,\varrho} : c > 0 , \, 1 \le \varrho < 3 \}$ olur. $(\nu^\infty)_{0,\varrho}$ ölçüsünün desteğinde $(3^k/\varrho, 2 \cdot 3^k/\varrho)$ boşlukları vardır ve başka hiçbir $(a, b)$ boşluğu $b = 2a$ eşitliğini sağlamaz. Demek ki farklı $\varrho$ değerleri farklı destekler verir. @fig:mdns-tangent her iki durumu da gösterir.
:::

::: figure fig:mdns-tangent {fig=n20-mdns-tangent width=0.95}
(a) Köşesi olan bir eğri, iki büyüteçten bakıldığında. Limitler bir doğru ve bir ışın çiftidir. (b) $r = 1$, $\frac12$, $\frac13$ için $0$ noktasında Cantor ölçüsü. Birinci ve üçüncü resim $[0, 1]$ üzerinde aynıdır.
:::

Sonlu ölçülü bir $m$-doğrultulabilir $E$ kümesi için @thm:rcfb-tangent ve madde 2, hemen her $x \in E$ noktasında $\operatorname{Tan}(\mathcal{H}^m \llcorner E, x) = \{ c \, \mathcal{H}^m \llcorner T_xE : c > 0 \}$ verir. @pit:rcfb-factor ile gösterildiği gibi, çarpanlar serbestse karşıtı doğru değildir.

## Merkezi kaydırmak

Bir köşede $\mathcal{H}^1 \llcorner V$ teğet ölçüsünün, diğer noktalarında teğet ölçüleri doğrulardır ve bunlar $\mu$'nün köşedeki teğet ölçüleri değildir. Bunun yalnızca noktaların sıfır ölçülü bir kümesinde olduğunu göreceğiz. Bölüm 1'deki gibi, ölçülebilir olmayan bir $A$ kümesinin dış ölçüsü için de $\mu(A)$ yazarız.

::: lemma lem:mdns-approach (Her yönde kümenin noktaları)
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü ve $A \subset \mathbb{R}^n$ herhangi bir küme olsun.

1. $\mu$-hemen her $a \in A$ için şu geçerlidir:
$$ \lim_{r \to 0} \frac{\mu(A \cap \overline{B}(a, r))}{\mu(\overline{B}(a, r))} = 1 . $$ {#eq:mdns-outer-density}
2. $a \in A$, @eq:mdns-outer-density eşitliğini sağlasın; $c_j > 0$ ve $r_j \to 0$ ile zayıf yıldız anlamda $c_j \mu_{a,r_j} \to \nu$ ve $y \in \operatorname{supp} \nu$ olsun. O hâlde $\frac{a_j - a}{r_j} \to y$ olan $a_j \in A$ noktaları vardır ve zayıf yıldız anlamda $c_j \mu_{a_j,r_j} \to \nu_{y,1}$ olur.
:::

::: proof
*Madde 1.* Bunu sınırlı $A \cap B(0, k)$ kümeleri için ispatlamak yeterlidir. O hâlde $A$ sınırlı olsun. $\mu(G) = \mu(A) < \infty$ olan, açık kümelerin kesişimi biçiminde bir $G \supset A$ Borel kümesi vardır. Her $B$ Borel kümesi için $\mu(A \cap B) = \mu(G \cap B)$ olur. Aksi hâlde sol taraf daha küçüktür ve $\mu(A) \le \mu(A \cap B) + \mu(A \setminus B) < \mu(G \cap B) + \mu(G \setminus B) = \mu(G)$ olur. Demek ki @eq:mdns-outer-density eşitliğinin payında $A$ yerine $G$ koyabiliriz. Şimdi $1_G$ fonksiyonu için @cor:hcov-lebesgue-points, $G$'nin $\mu$-hemen her noktasında $1$ limitini verir.

*Madde 2.* $\delta \in (0, 1)$ olsun ve sonsuz çoklukta $j$ için $B_j = B(a + r_j y, \delta r_j)$ yuvarının $A$'nın hiçbir noktasını içermediğini varsayalım. $R = |y| + 1$ ile $B_j$ yuvarı $D_j = \overline{B}(a, R r_j)$ içinde kalır. Demek ki $\mu(A \cap D_j) \le \mu(D_j) - \mu(B_j)$ ve
$$ c_j \, \mu(B_j) \le c_j \, \mu(D_j) \Big( 1 - \frac{\mu(A \cap D_j)}{\mu(D_j)} \Big) . $$
$c_j \mu(D_j) = c_j \mu_{a,r_j}(\overline{B}(0, R))$ sayıları zayıf yıldız yakınsama nedeniyle sınırlıdır. Demek ki sağ taraf bu $j$'ler boyunca $0$'a yakınsar. Ama $y \in \operatorname{supp} \nu$ olduğu için @prop:hcov-weak-limits $\liminf_j c_j \mu(B_j) \ge \nu(B(y, \delta)) > 0$ verir. Bu bir çelişkidir. Buna göre $a + r_j y$ noktasının $A$'ya uzaklığının $r_j$'ye bölümü $0$'a yakınsar ve $a_j$ noktalarını seçebiliriz.

$y_j = \frac{a_j - a}{r_j}$ olsun. @eq:mdns-blow-up-rules gereğince $\mu_{a_j,r_j} = (\mu_{a,r_j})_{y_j,1}$ olur. $\varphi \in C_c(\mathbb{R}^n)$ için bu şunu verir:
$$ \int \varphi \, d(c_j \mu_{a_j,r_j}) = \int \varphi(z - y_j) \, d(c_j \mu_{a,r_j})(z) \to \int \varphi(z - y) \, d\nu(z) = \int \varphi \, d\nu_{y,1} , $$
çünkü $\varphi(\cdot - y_j) \to \varphi(\cdot - y)$ yakınsaması düzgündür ve destekler, ölçüleri sınırlı olan ortak bir kompakt küme içindedir.
:::

## Teğet ölçülerin teğet ölçüleri

::: lemma lem:mdns-metric (Zayıf yıldız yakınsama için bir metrik)
Öyle $\varphi_1, \varphi_2, \dots \in C_c(\mathbb{R}^n)$ fonksiyonları vardır ki
$$ d(\mu, \nu) = \sum_{k=1}^\infty 2^{-k} \min \Big( 1, \Big| \int \varphi_k \, d\mu - \int \varphi_k \, d\nu \Big| \Big) $$
ifadesi $\mathbb{R}^n$ üzerindeki Radon ölçülerinin kümesinde bir metriktir ve zayıf yıldız anlamda $\nu_j \to \nu$ olması ancak ve ancak $d(\nu_j, \nu) \to 0$ ise geçerlidir. Bu metrikle küme ayrılabilirdir.
:::

::: proof
$N \ge 1$ olsun. $C(\overline{B}(0, N))$ uzayı ayrılabilirdir (@cor:sw-separable), dolayısıyla bu uzayın sınırda sıfır olan fonksiyonlarının sayılabilir yoğun bir alt kümesi vardır. Bunları $0$ ile genişletelim. $0 \le h_N \le 1$ ve $\overline{B}(0, N)$ üzerinde $h_N = 1$ olan bir $h_N \in C_c(\mathbb{R}^n)$ fonksiyonu ekleyelim. $\varphi_1, \varphi_2, \dots$, bütün $N$'ler için bütün bu fonksiyonlar olsun.

Zayıf yıldız anlamda $\nu_j \to \nu$ ise toplam için baskın yakınsaklık gereğince $d(\nu_j, \nu) \to 0$ olur. Tersine, her $k$ için $\int \varphi_k \, d\nu_j \to \int \varphi_k \, d\nu$ olsun. $h_N$ fonksiyonları, $\nu_j(\overline{B}(0, N))$ değerinin bütün $j$'ler için bir $M_N$ sayısıyla sınırlı olduğunu gösterir; aynısı $\nu$ için de geçerlidir. $\varphi \in C_c(\mathbb{R}^n)$, $B(0, N)$ dışında sıfır olsun. $\varepsilon > 0$ için $N$'nin ailesinden $|\varphi - \varphi_k| \le \varepsilon$ olan bir $\varphi_k$ seçelim. O hâlde $\limsup_j |\int \varphi \, d\nu_j - \int \varphi \, d\nu| \le 2 \varepsilon M_N$ olur. Demek ki $\nu_j \to \nu$. Aynı kestirim $d(\mu, \nu) = 0$ için, bütün $\varphi$'ler için $\int \varphi \, d\mu = \int \varphi \, d\nu$ eşitliğini verir; dolayısıyla @thm:rmk-riesz gereğince $\mu = \nu$ olur.

$\mu \mapsto (\int \varphi_k \, d\mu)_k$ dönüşümü, $\sum_k 2^{-k} \min(1, |a_k - b_k|)$ metriğiyle bütün gerçek dizilerin uzayına izometrik olarak gider. Bu uzay ayrılabilirdir, alt kümeleri de öyledir.
:::

::: theorem thm:mdns-tangent-tangent (Teğet ölçülerin teğet ölçüleri)
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü olsun. $\mu$-hemen her $a$ için, her $\nu \in \operatorname{Tan}(\mu, a)$ ve her $y \in \operatorname{supp} \nu$ için şunlar geçerlidir:

1. her $\varrho > 0$ için $\nu_{y,\varrho} \in \operatorname{Tan}(\mu, a)$;
2. $\operatorname{Tan}(\nu, y) \subset \operatorname{Tan}(\mu, a)$.
:::

::: proof
*Adım 1: $\varrho = 1$.* $a$ noktasında $\nu_{y,1} \notin \operatorname{Tan}(\mu, a)$ olan $\nu \in \operatorname{Tan}(\mu, a)$ ve $y \in \operatorname{supp} \nu$ bulunduğunu varsayalım. O hâlde öyle bir $k \ge 1$ sayısı vardır ki
$$ d(\nu_{y,1}, \, c \, \mu_{a,r}) \ge \tfrac1k \qquad \text{bütün şu değerler için: } c > 0 \text{ ve } 0 < r < \tfrac1k . $$ {#eq:mdns-bad-point}
Böyle olmasaydı her $k$ için, uzaklığı $\frac1k$'den küçük yapan $c_k > 0$ ve $r_k < \frac1k$ bulunurdu. Demek ki $c_k \mu_{a,r_k} \to \nu_{y,1}$ olurdu ve $\nu_{y,1} \ne 0$ bir teğet ölçü olurdu.

$A_k$, @eq:mdns-bad-point eşitsizliğini sağlayan bir $(\nu, y)$ ikilisi bulunan $a$ noktalarının kümesi olsun. Dış ölçü için $\mu(A_k) = 0$ olduğunu gösteriyoruz. Dolayısıyla $A_k$'nin ölçülebilir olması gerekmez. @lem:mdns-metric gereğince Radon ölçülerinin uzayı, çapları $\frac{1}{2k}$'den küçük olan sayılabilir çoklukta $\mathcal{D}_1, \mathcal{D}_2, \dots$ kümesinin birleşimidir. $A_{k,l}$, ek olarak $\nu_{y,1} \in \mathcal{D}_l$ olan bir ikilisi bulunan $a \in A_k$ noktalarının kümesi olsun. Her $l$ için $\mu(A_{k,l}) = 0$ olduğunu göstermek yeterlidir.

$\mu(A_{k,l}) > 0$ olduğunu varsayalım. @lem:mdns-approach gereğince bir $a \in A_{k,l}$ noktası, $A_{k,l}$ kümesi için @eq:mdns-outer-density eşitliğini sağlar. Bu $a$ için bir $(\nu, y)$ ikilisi alalım ve $c_j \mu_{a,r_j} \to \nu$ olsun. Lemma ayrıca $c_j \mu_{a_j,r_j} \to \nu_{y,1}$ olan $a_j \in A_{k,l}$ noktaları verir. $a_j$ noktasının, $\nu'_{y',1} \in \mathcal{D}_l$ olan kendi $(\nu', y')$ ikilisi vardır. Demek ki $\nu'_{y',1}$ ile $\nu_{y,1}$ arasındaki uzaklık $\frac{1}{2k}$'den küçüktür. $a_j$ için @eq:mdns-bad-point ile şunu elde ederiz:
$$ d(\nu_{y,1}, \, c_j \mu_{a_j,r_j}) \ge \tfrac1k - \tfrac{1}{2k} = \tfrac{1}{2k} \qquad \text{bütün büyük indisler için: } j . $$
Bu, yakınsamayla çelişir.

*Adım 2: her $\varrho$.* @eq:mdns-blow-up-rules gereğince $\nu_{y,\varrho} = (\nu_{y,1})_{0,\varrho}$ olur ve $\operatorname{Tan}(\mu, a)$, $\nu \mapsto \nu_{0,\varrho}$ altında kapalıdır.

*Adım 3: limitler.* $\nu_i \in \operatorname{Tan}(\mu, a)$ ve $\nu_i \to \tau \ne 0$ olsun. Her $i$ için $d(\nu_i, c_i \mu_{a,r_i}) < \frac1i$ olacak şekilde $c_i > 0$ ve $r_i < \frac1i$ seçelim. O hâlde $c_i \mu_{a,r_i} \to \tau$ olur, dolayısıyla $\tau \in \operatorname{Tan}(\mu, a)$. $\operatorname{Tan}(\nu, y)$ kümesinin bir elemanı, $c_i \, \nu_{y,\varrho_i}$ ölçülerinin böyle bir limitidir ve bu ölçüler adım 2 gereğince $\mu$'nün $a$ noktasındaki teğet ölçüleridir.
:::

## Yoğunluk varsa

::: definition def:mdns-uniform (Düzgün dağılımlı ölçü)
$\mathbb{R}^n$ üzerinde bir $\nu \ne 0$ Radon ölçüsü, bütün $x, y \in \operatorname{supp} \nu$ ve bütün $r > 0$ için $\nu(\overline{B}(x, r)) = \nu(\overline{B}(y, r))$ eşitliğini sağlıyorsa bu ölçüye **düzgün dağılımlı ölçü** (uniformly distributed measure) denir. Bütün $x \in \operatorname{supp} \nu$ ve bütün $r > 0$ için $\nu(\overline{B}(x, r)) = c \, r^s$ ise bu ölçü $c > 0$ sabitiyle *$s$-düzgündür*.
:::

$\mathbb{R}^n$ üzerindeki Lebesgue ölçüsü $c = \omega_n$ ile $n$-düzgündür ve $m$ boyutlu bir düzlem üzerindeki $\mathcal{H}^m$ ölçüsü $c = \omega_m$ ile $m$-düzgündür. Bir kürenin yüzey ölçüsü düzgün dağılımlıdır, ama $s > 0$ için $s$-düzgün değildir, çünkü büyük yuvarların kütlesi sabittir.

::: proposition prop:mdns-uniform (Yoğunluk teğet ölçüleri düzgün yapar)
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü ve $s \ge 0$ olsun. $E$, $\Theta^s(\mu, x)$ yoğunluğunun var olduğu ve $0 < \Theta^s(\mu, x) < \infty$ koşulunu sağladığı $x$ noktalarının kümesi olsun. O hâlde $\mu$-hemen her $a \in E$ için $\mu$'nün $a$ noktasındaki her teğet ölçüsü $s$-düzgündür. $r_j^{-s} \mu_{a,r_j}$ ölçülerinin limitlerinin sabiti $c = \omega_s \Theta^s(\mu, a)$'dır.
:::

::: proof
Bir $q > 0$ rasyonel sayısı ve $k, l \ge 1$ doğal sayıları için $E_{q,k,l}$, şunu sağlayan $x \in E$ noktalarının kümesi olsun:
$$ \big| \mu(\overline{B}(x, r)) - q \, \omega_s r^s \big| \le \tfrac1l \, \omega_s r^s \qquad \text{bütün şu değerler için: } 0 < r < \tfrac1k . $$ {#eq:mdns-cuts}
Her $x \in E$ ve her $l$ için $x \in E_{q,k,l}$ olacak şekilde $q$ ve $k$ vardır. @lem:mdns-approach gereğince hemen her $a \in E$, kendisini içeren sayılabilir çokluktaki $E_{q,k,l}$ kümelerinin her biri için @eq:mdns-outer-density eşitliğini sağlar. Böyle bir $a$'yı sabit tutalım ve $\theta = \Theta^s(\mu, a)$ olsun.

$\nu$, $r_j^{-s} \mu_{a,r_j}$ ölçülerinin zayıf yıldız limiti olsun ve $y \in \operatorname{supp} \nu$, $\varrho > 0$ ve $l \ge 1$ olsun. $a \in E_{q,k,l}$ olacak şekilde $q$ ve $k$ seçelim. O hâlde $|\theta - q| \le \frac1l$ olur. Lemma, $r_j^{-s} \mu_{a_j,r_j} \to \nu_{y,1}$ olan $a_j \in E_{q,k,l}$ noktaları verir. Büyük $j$ için $\varrho r_j < \frac1k$ olur, dolayısıyla @eq:mdns-cuts, $a_j$ noktasında $\varrho r_j$ yarıçapı için geçerlidir ve
$$ \big( \theta - \tfrac2l \big) \omega_s \varrho^s \le r_j^{-s} \mu(\overline{B}(a_j, \varrho r_j)) \le \big( \theta + \tfrac2l \big) \omega_s \varrho^s . $$
Ortadaki sayı, $\overline{B}(0, \varrho)$ yuvarının $r_j^{-s} \mu_{a_j,r_j}$ için kütlesidir. @prop:hcov-weak-limits gereğince
$$ \nu(B(y, \varrho)) \le \big( \theta + \tfrac2l \big) \omega_s \varrho^s , \qquad \nu(\overline{B}(y, \varrho)) \ge \big( \theta - \tfrac2l \big) \omega_s \varrho^s . $$
$l \to \infty$ alalım. Birinci sınır her $\varrho' > \varrho$ için de geçerlidir ve $\varrho' \to \varrho$ bize $\nu(\overline{B}(y, \varrho)) \le \theta \omega_s \varrho^s$ verir. Demek ki $\nu$, $\omega_s \theta$ sabitiyle $s$-düzgündür. @prop:mdns-tangent-exists gereğince $a$ noktasındaki diğer bütün teğet ölçüler böyle limitlerin katlarıdır.
:::

::: check chk:mdns-tangent-measures
1. $\mu$, $x$ noktasında bir noktasal kütle ise $\operatorname{Tan}(\mu, x)$ kümesini bulun.
2. Alt yoğunluk $0$ ise @prop:mdns-tangent-exists içindeki hangi madde geçerliliğini yitirir?
3. @thm:mdns-tangent-tangent ispatı ölçüler uzayını neden küçük kümelere böler?
:::
