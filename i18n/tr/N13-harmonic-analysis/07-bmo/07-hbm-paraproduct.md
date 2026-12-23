---
title: "Paraçarpım"
source: content/N13-harmonic-analysis/07-bmo/07-hbm-paraproduct.md
source_hash: "8a727244"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $b \in \mathrm{BMO}$ fonksiyonunun sınırlı olması gerekmez, dolayısıyla $f \mapsto b f$'nin $L^2$'yi $L^2$'ye götürmesi gerekmez. $b$ ve $f$'yi Bölüm 5'in Littlewood-Paley parçalarına keseriz. Bundan yalnızca, $b$'nin frekanslarının $f$'ninkilerden daha düşük olduğu parça sorumludur. Geri kalanın tümünün $\lVert b \rVert_{\mathrm{BMO}}$ ile bir sınırı vardır.

$b \in \mathrm{BMO}(\mathbb{R}^n)$ için, @eq:hlp-pieces içindeki gibi, $\Delta_j b = b * \psi_{2^{-j}}$ tanımlarız. İntegral @eq:hbm-growth gereğince yakınsar. $\int \psi \, dx = 0$ olduğundan bir sabitin parçaları $0$'dır, dolayısıyla $\Delta_j b$ yalnızca $b$'nin sınıfına bağlıdır. $Q$, merkezi $x$ ve kenarı $2^{-j}$ olan küp olsun. $|\psi_{2^{-j}}(w)| \le C 2^{jn}$ ve $|\psi_{2^{-j}}(w)| \le C 2^{-j} |w|^{-n-1}$'dir. $Q$ üzerinde birinci sınır, $Q$'nun dışında @lem:hbm-tail ile birlikte ikinci sınır şunu verir:
$$ |\Delta_j b(x)| = \Big| \int \psi_{2^{-j}}(x - y) \, (b(y) - b_Q) \, dy \Big| \le C \, \lVert b \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-piece-bound}
Demek ki her parça sınırlıdır. Sıradaki lemma, $t = 2^{-j}$ ölçekleri için @thm:hbm-bmo-carleson teoremidir.

::: lemma lem:hbm-discrete-carleson (Parçalar ve Carleson ölçüleri) {lean="none: new; Mathlib has neither BMO nor Littlewood-Paley pieces"}
$b \in \mathrm{BMO}(\mathbb{R}^n)$ için $\mu_b$, yarı uzay üzerinde, her $t = 2^{-j}$ düzlemindeki yoğunluğu $|\Delta_j b(x)|^2$ olan ve bu düzlemler üzerinde yaşayan ölçü olsun. Demek ki $F \ge 0$ için $\int F \, d\mu_b = \sum_{j \in \mathbb{Z}} \int F(x, 2^{-j}) \, |\Delta_j b(x)|^2 \, dx$'tir. O zaman $\mu_b$, $C \lVert b \rVert_{\mathrm{BMO}}^2$ sabitiyle bir Carleson ölçüsüdür; burada $C$ yalnızca $n$'ye bağlıdır.
:::

::: proof
$B = B_r(x_0)$ olsun ve $Q$, $f_1$ ve $f_2$, @thm:hbm-bmo-carleson teoreminin ispatındaki gibi olsun. O zaman $\Delta_j b = \Delta_j f_1 + \Delta_j f_2$'dir. @eq:hlp-l2 ve @cor:hbm-lp-norms gereğince $f_1$'den gelen parça en çok $\lVert f_1 \rVert_2^2 \le C |B| \, \lVert b \rVert_{\mathrm{BMO}}^2$'dir. $x \in B$ ve $z \notin Q$ için $|x - z| \ge \frac12 |z - x_0|$'dır. Demek ki $\psi_{2^{-j}}$'nin ikinci sınırı ve @lem:hbm-tail lemması $|\Delta_j f_2(x)| \le C 2^{-j} r^{-1} \lVert b \rVert_{\mathrm{BMO}}$ verir. $B$ üzerindeki çadır yalnızca $2^{-j} \le r$ olan noktaları içerir ve
$$ \sum_{2^{-j} \le r} \int_B |\Delta_j f_2|^2 \, dx \le C^2 |B| \, \lVert b \rVert_{\mathrm{BMO}}^2 \sum_{2^{-j} \le r} \frac{2^{-2j}}{r^2} \le \frac{4 C^2}{3} \, |B| \, \lVert b \rVert_{\mathrm{BMO}}^2 . $$
:::

::: definition def:hbm-paraproduct (Paraçarpım) {lean="none: Mathlib has no paraproducts"}
$b \in \mathrm{BMO}(\mathbb{R}^n)$ olsun. Şu operatöre $b$ ile **paraçarpım** (paraproduct) denir:
$$ \Pi_b f = \sum_{j \in \mathbb{Z}} \Delta_j b \cdot \Delta_{<j-2} f \qquad (f \in L^2(\mathbb{R}^n)) . $$ {#eq:hbm-paraproduct}
:::

::: theorem thm:hbm-paraproduct (Paraçarpımın sınırı) {lean="none: new; Mathlib has no paraproducts"}
$b \in \mathrm{BMO}(\mathbb{R}^n)$ ve $f \in L^2(\mathbb{R}^n)$ olsun. @eq:hbm-paraproduct içindeki toplam $L^2$'de, her sırada, yakınsar. Yalnızca $n$'ye bağlı, şunu sağlayan bir $C$ vardır:
$$ \lVert \Pi_b f \rVert_2 \le C \, \lVert b \rVert_{\mathrm{BMO}} \lVert f \rVert_2 . $$ {#eq:hbm-paraproduct-bound}
:::

Fikrin iki yarısı vardır. Her terimin frekansları tek bir halkanın içindedir, dolayısıyla terimler neredeyse ortogonaldir. Normlarının karelerinin toplamı, $\mu_b$ Carleson ölçüsüne göre bir integraldir.

::: proof
$h_j = \Delta_j b \cdot \Delta_{<j-2} f$ olsun. @eq:hbm-piece-bound gereğince $h_j \in L^2$'dir.

*Frekanslar.* $G_j = \{ 2^{j-2} \le |\xi| \le 2^{j+2} \}$ halkasının dışındaki hemen her $\xi$ için $\hat h_j(\xi) = 0$ olduğunu gösteririz. Önce $b \in L^2$ olsun ve $f$ bir Schwartz fonksiyonu olsun. $\Delta_j b$'nin dönüşümü $2^{j-1} \le |\xi| \le 2^{j+1}$'de, $\Delta_{<j-2} f$'ninki $|\xi| \le 2^{j-2}$'de yaşar. @prop:plch-product gereğince $\hat h_j$ ikisinin evrişimidir. Demek ki $G_j$'nin içinde olan $2^{j-1} - 2^{j-2} \le |\xi| \le 2^{j+1} + 2^{j-2}$'de yaşar.

Şimdi $b \in \mathrm{BMO}$ olsun ve $b_R = b \, 1_{B_R(0)}$ olsun. Bu, @cor:hbm-lp-norms gereğince $L^2$'dedir. Baskın yakınsaklık gereğince $R \to \infty$ iken her noktada $\Delta_j b_R \to \Delta_j b$'dir. Ayrıca $|\Delta_j b_R(x)| \le \int |\psi_{2^{-j}}(x - y)| \, |b(y)| \, dy \le C_{j, b} \, (1 + |x|)^{n+1}$'dir, çünkü $(1 + |x - y|)^{-n-1} \le (1 + |x|)^{n+1} (1 + |y|)^{-n-1}$'dir. $\Delta_{<j-2} f$ fonksiyonu bir Schwartz fonksiyonudur. Demek ki çarpımlar $L^2$'de yakınsar ve iddia limit için geçerlidir. $f \in L^2$ için, $L^2$'de $f_i \to f$ olan Schwartz fonksiyonları alın (@prop:ftr-schwartz-dense). $\Delta_j b$ sınırlı olduğundan çarpımlar yine $L^2$'de yakınsar.

*Neredeyse ortogonal terimler.* Bir $\xi \ne 0$ noktası $G_j$ halkalarının en çok $5$ tanesinin içindedir. Sonlu bir $J$ indis kümesi için Plancherel teoremi ve Cauchy-Schwarz eşitsizliği şunu verir:
$$ \Big\lVert \sum_{j \in J} h_j \Big\rVert_2^2 = \int \Big| \sum_{j \in J} \hat h_j \Big|^2 d\xi \le 5 \sum_{j \in J} \lVert h_j \rVert_2^2 . $$ {#eq:hbm-almost-orthogonal}

*Carleson ölçüsü.* $t = 2^{-j}$ için $F(y, t) = \Delta_{<j-2} f(y)$, öteki $t$'ler için $F = 0$ olsun. O zaman $\sum_j \lVert h_j \rVert_2^2 = \int |F|^2 \, d\mu_b$'dir. $t = 2^{-j}$ ile $\Delta_{<j-2} f = f * \Phi_{8t}$ ve $|\Phi| \le c P_1$'dir. $|y - x| < t$ için $|y - x| < 8t$'dir, dolayısıyla @eq:hmx-cone-maximal gereğince $|F(y, t)| \le 2^{n+1} c \, Mf(x)$'tir. Buradan $NF \le C Mf$'dir. @thm:hbm-carleson ve @lem:hbm-discrete-carleson ile
$$ \sum_j \lVert h_j \rVert_2^2 \le C \, \lVert b \rVert_{\mathrm{BMO}}^2 \int (Mf)^2 \, dx \le C' \, \lVert b \rVert_{\mathrm{BMO}}^2 \lVert f \rVert_2^2 . $$
Soldaki seri yakınsar. Demek ki @eq:hbm-almost-orthogonal gereğince $\sum_j h_j$'nin kısmi toplamları her sırada bir Cauchy dizisidir ve limit @eq:hbm-paraproduct-bound eşitsizliğini sağlar.
:::

## Üç parçalı bir çarpım

$b = \sum_j \Delta_j b$ ve $f = \sum_k \Delta_k f$ ayrışımlarını çarparız. $k \le j - 3$ olan $(j, k)$ çiftleri $\Pi_b f$'yi, $j \le k - 3$ olanlar $\Pi_f b$'yi verir ve ötekiler köşegenin yakınındadır (@fig:hbm-paraproduct).

::: figure fig:hbm-paraproduct {fig=n13-hbm-paraproduct width=0.95}
Solda: üç parçanın $(j, k)$ çiftleri. Açık renk: $\Pi_b f$. Koyu renk: $\Pi_f b$. Aralarında: $R(b, f)$ köşegen parçası. Sağda: $n = 2$ ve $j = 0$ için iki terimin alabileceği frekanslar. Halka $\Delta_0 b \cdot \Delta_{<-2} f$'ye aittir ve $0$'dan uzak durur. Disk $\Delta_0 b \cdot \Delta_0 f$'ye aittir.
:::

::: proposition prop:hbm-product (Bir çarpımın üç parçası) {lean="none: new; Mathlib has no paraproducts"}
$R(b, f) = \sum_{|j - k| \le 2} \Delta_j b \cdot \Delta_k f$ olsun.

1. $b \in \mathrm{BMO}(\mathbb{R}^n)$ ve $f \in L^2(\mathbb{R}^n)$ için $R(b, f)$'yi veren toplam $L^2$'de yakınsar ve yalnızca $n$'ye bağlı bir $C$ ile $\lVert R(b, f) \rVert_2 \le C \lVert b \rVert_{\mathrm{BMO}} \lVert f \rVert_2$'dir.
2. $b$ ve $f$ Schwartz fonksiyonlarıysa $b f = \Pi_b f + \Pi_f b + R(b, f)$'dir.
:::

::: proof
*Madde 1.* $|i| \le 2$ olan bir $i$'yi sabit tutalım ve $J$ sonlu bir indis kümesi olsun. Son ispatın akıl yürütmesi gereğince $\Delta_j b \cdot \Delta_{j+i} f$'nin frekansları $|\xi| \le 2^{j+1} + 2^{j+3} \le 2^{j+4}$'tedir. Orada $\Delta_{<j+5}$'in sembolü $1$'dir. Demek ki $g \in L^2$ için, $g$ yerine $\Delta_{<j+5} g$ koyarsak $\Delta_j b \cdot \Delta_{j+i} f \cdot g$'nin integrali değişmez ve
$$ \Big| \int \sum_{j \in J} \Delta_j b \cdot \Delta_{j+i} f \cdot g \, dx \Big| \le \Big( \sum_{j \in J} \lVert \Delta_{j+i} f \rVert_2^2 \Big)^{1/2} \Big( \sum_j \lVert \Delta_j b \cdot \Delta_{<j+5} g \rVert_2^2 \Big)^{1/2} . $$
Önceki gibi son çarpan en çok $C \lVert b \rVert_{\mathrm{BMO}} \lVert g \rVert_2$'dir. Yalnızca @eq:hmx-cone-maximal içindeki sabit değişir, çünkü şimdi $|y - x| < 2^{-j} = 16 \cdot 2^{-4-j}$'dir. Demek ki $J$ üzerinden toplamın normu en çok $C \lVert b \rVert_{\mathrm{BMO}} (\sum_{j \in J} \lVert \Delta_{j+i} f \rVert_2^2)^{1/2}$'dir. @eq:hlp-l2 gereğince bu, yakınsaklığı ve sınırı verir.

*Madde 2.* $\int \psi \, dx = 0$ olduğundan $|\Delta_j b(x)| = \big| \int \psi_{2^{-j}}(y) (b(x - y) - b(x)) \, dy \big| \le C 2^{-j} \sup |\nabla b|$'dir. Ayrıca $|\Delta_j b| \le \lVert \psi_{2^{-j}} \rVert_\infty \lVert b \rVert_1 = C 2^{jn}$'dir. Demek ki $\sum_j \sup |\Delta_j b| < \infty$'dur. Aynı biçimde $\lVert \Delta_k f \rVert_2$ hem en çok $C 2^{-k} \lVert \nabla f \rVert_2$ hem de en çok $\lVert \psi_{2^{-k}} \rVert_2 \lVert f \rVert_1 = C 2^{kn/2}$'dir, dolayısıyla $\sum_k \lVert \Delta_k f \rVert_2 < \infty$'dur. @prop:hlp-decomposition gereğince parçaların toplamları $b$ ve $f$'dir. Demek ki bütün $\Delta_j b \cdot \Delta_k f$'lerin çift toplamı $L^2$'de $bf$'ye mutlak yakınsar ve $(j, k)$ çiftlerini üç grupta toplayabiliriz.
:::

Demek ki yalnızca $\Pi_f b$ parçası $b$'nin sınırlı olmasını gerektirir. $f \in L^2$ ve sınırlı $b$ için onu aynı $\sum_k \Delta_k f \cdot \Delta_{<k-2} b$ toplamıyla tanımlarız. $b \, 1_{B_R(0)}$ ile yapılan akıl yürütme, terimlerin frekanslarının $G_k$ halkalarında olduğunu yine gösterir. $|\Delta_{<k-2} b| \le C \lVert b \rVert_\infty$ olduğundan @eq:hbm-almost-orthogonal ve @eq:hlp-l2, $L^2$'de yakınsaklığı ve $\lVert \Pi_f b \rVert_2 \le C \lVert b \rVert_\infty \lVert f \rVert_2$ sınırını verir.

$f = 1$ için $\Delta_{<j-2} f = 1$'dir. Demek ki biçimsel olarak $\Pi_b 1 = \sum_j \Delta_j b$'dir ve bu, bir sabit farkıyla $b$'dir. Bu nedenle @rem:hcz-t1 içindeki T1 teoreminin ispatında $T$'den $T1$ ve $T'1$ ile paraçarpımlar çıkarılır.

::: check chk:hbm-paraproduct
1. $\psi$ üzerine hangi varsayım $\Delta_j b$'yi $b$'deki sabitten bağımsız kılar?
2. $R(b, f)$'nin terimleri @eq:hbm-almost-orthogonal anlamında neredeyse ortogonal değildir. Neden?
3. $n = 1$, $f \in L^2$ ve $b = \operatorname{sgn}$ olsun. $\Pi_b f \in L^2$ midir? $\Pi_f b \in L^2$ midir?
:::
