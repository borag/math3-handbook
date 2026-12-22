---
title: $C^1$ dönüşümler altında küçük küpler
source: content/N6-measure/11-change-of-variables-rn/02-cvar-cubes.md
source_hash: "3be37e13"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $U \subseteq \mathbb{R}^n$ açık bir kümedir ve $\varphi : U \to \mathbb{R}^n$ fonksiyonu $C^1$ sınıfındadır (@def:class-c1-rn). Türevi $D\varphi(x)$ bir $n \times n$ matristir ve $\det D\varphi(x)$ onun Jacobi determinantıdır (@def:jacobian-determinant). Bir $A$ matrisinin operatör normunu $\lVert A \rVert$ ile, merkezi $x$ ve kenarı $s$ olan kapalı küpü $Q(x, s)$ ile gösteririz. $x$ yakınında $\varphi$ dönüşümü, $y \mapsto \varphi(x) + D\varphi(x)(y - x)$ afin dönüşümüne yakındır. Bu yüzden $\varphi(Q(x, s))$ kümesi, ölçüsü $|\det D\varphi(x)| \, s^n$ olan bir paralelyüze yakındır. @fig:cvar-cube bunu @fig:cvar-opening içindeki dönüşüm için gösterir.

::: figure fig:cvar-cube {fig=n6-cvar-cube width=0.85}
Solda: merkezi $x_0 = (1, 0.5)$ olan $Q = [0.8, 1.2] \times [0.3, 0.7]$ karesi. Sağda: karenin $\varphi(x, y) = (x^2 - y^2, 2xy)$ altındaki görüntüsü (boyalı), $P = \varphi(x_0) + D\varphi(x_0)(Q - x_0)$ paralelkenarı (mürekkep rengi) ve $P$'nin $\varphi(x_0)$ etrafında $0.8$ ve $1.2$ ile ölçeklenmiş kopyaları (kesikli). Burada $\det D\varphi(x_0) = 5$ olduğundan $m(P) = 0.8$ ve $m(\varphi(Q)) \approx 0.817$ olur.
:::

::: proposition prop:cvar-cube-image (Küçük bir küpün görüntüsü)
$x \in U$ ve $\varepsilon > 0$ olsun. Öyle bir $\delta > 0$ vardır ki $0 < s < \delta$ için $Q(x, s)$ küpü $U$ içinde kalır ve
$$ m\big( \varphi(Q(x, s)) \big) \le \big( |\det D\varphi(x)| + \varepsilon \big) \, s^n . $$ {#eq:cvar-cube}
$K \subseteq U$ kompakt ise, $\det D\varphi(x) = 0$ olan bütün $x \in K$ noktaları için ortak bir $\delta$ yeter.
:::

::: proof
Plan üç adımdan oluşur. $x$ yakınında $\varphi$ dönüşümü, türevi $A$'ya yakındır. $\det A = 0$ ise küpün görüntüsü ince bir kutunun içinde kalır. $\det A \ne 0$ ise $A^{-1}$, görüntüyü biraz daha büyük bir küpün içine geri çeker.

$A = D\varphi(x)$ olsun. $K_r = \{ y : |y - z| \le r \text{ olacak şekilde bir } z \in K \text{ vardır} \}$ kompakt kümesi $U$ içinde kalacak biçimde bir $r > 0$ alın. İlk iddiada $K = \{x\}$ alınır. $M = \max_{K_r} \lVert D\varphi \rVert$ olsun. Verilen $\eta > 0$ için $D\varphi$'nin $K_r$ üzerindeki düzgün sürekliliği, öyle bir $\delta \le r / \sqrt{n}$ verir ki $z \in K$ ve $|y - z| \le \sqrt{n} \, \delta$ için $\lVert D\varphi(y) - D\varphi(z) \rVert \le \eta$ olur. $s < \delta$ olmak üzere $|h| \le \frac{\sqrt n}{2} s$ olsun. $y \mapsto \varphi(y) - Ay$ için ortalama değer eşitsizliği (@thm:mean-value-inequality) şunu verir:
$$ |\varphi(x + h) - \varphi(x) - Ah| \le \eta \, |h| \le \tfrac{\sqrt{n}}{2} \eta s . $$
Bu yüzden $\varphi(Q(x, s)) - \varphi(x)$ kümesinin her noktasının, noktalarının normu en çok $\frac{\sqrt n}{2} M s$ olan $A(Q(0, s))$ kümesine uzaklığı en çok $\frac{\sqrt n}{2} \eta s$ olur.

$\det A = 0$ olsun. $A$'nın görüntüsü bir hiperdüzlemin içindedir ve @prop:cvar-rotation gereğince onu $\{ y_n = 0 \}$ hiperdüzlemine döndürebiliriz. O zaman $\varphi(Q(x, s))$, $n - 1$ kenarı $\sqrt{n} (M + \eta) s$ ve bir kenarı $\sqrt{n} \, \eta s$ olan bir kutunun içinde kalır. Bu kutunun ölçüsü en çok $n^{n/2} (M + \eta)^{n-1} \eta \, s^n$ olur ve küçük bir $\eta$ için bu sayı en çok $\varepsilon s^n$'dir. Bu $\eta$ yalnızca $n$, $M$ ve $\varepsilon$'a bağlıdır, bu yüzden $K$'nin $\det D\varphi = 0$ olan bütün noktaları için yeter.

$\det A \ne 0$ olsun. O zaman $A^{-1}(\varphi(Q(x, s)) - \varphi(x))$ kümesi $t = \sqrt{n} \lVert A^{-1} \rVert \eta s$ olmak üzere $Q(0, s) + Q(0, t)$ içinde, yani $Q(0, s + t)$ küpünün içinde kalır. @thm:cvar-linear gereğince şu eşitsizlik geçerlidir:
$$ m\big( \varphi(Q(x, s)) \big) \le |\det A| \, \big( 1 + \sqrt{n} \lVert A^{-1} \rVert \eta \big)^n s^n , $$
ve küçük bir $\eta$ bunu en çok $(|\det A| + \varepsilon) s^n$ yapar.
:::

Dönüşüm uzunlukları çok fazla büyütmüyorsa, sıfır ölçülü bir kümenin görüntüsünün ölçüsü de sıfırdır. Bir $C^1$ dönüşüm ölçülebilirliği bu şekilde korur. @fig:cvar-lipschitz fikri düzlemdeki bir doğru parçası için gösterir: sıfır ölçülü kümeyi küçük karelerle örtün; her karenin görüntüsü, kenarı o karenin kenarının sabit bir katı olan daha büyük bir karenin içinde kalır.

::: figure fig:cvar-lipschitz {fig=n6-cvar-lipschitz width=0.95}
Solda: kenarı $s = \frac18$ olan $8$ kareyle örtülmüş, sıfır ölçülü $N = [0.25, 1.25] \times \{0.5\}$ doğru parçası. Sağda: $L \approx 2.06$ ile Lipschitz olan $\psi(x, y) = (x, y + 0.25 \sin 2\pi x)$ altındaki görüntüsü. Karelerin görüntüleri boyalıdır ve her biri kenarı $L \sqrt{2} \, s$ olan bir karenin içinde kalır. Bu karelerin toplam alanı $2L^2 / 8 \approx 1.06$'dır, yani $\frac18$'in sabit bir katıdır.
:::

::: theorem thm:cvar-lipschitz-null (Lipschitz dönüşümleri sıfır ölçülü kümeleri korur)
$E \subseteq \mathbb{R}^n$ olsun ve $\psi : E \to \mathbb{R}^n$ fonksiyonu bütün $x, y \in E$ için $|\psi(x) - \psi(y)| \le L |x - y|$ eşitsizliğini sağlasın. $Z \subseteq E$ ve $m^*(Z) = 0$ ise $m^*(\psi(Z)) = 0$ olur.
:::

::: proof
$\varepsilon > 0$ olsun. @lem:omeas-outer-regular gereğince ($\mathbb{R}^n$ içinde @sec:omeas-rn kısmıyla) $m(G) < \varepsilon$ olan, $Z$'yi içeren bir $G$ açık kümesi vardır. @prop:salg-dyadic gereğince $G$, kenarları $s_k$ olan ayrık dyadik $Q_k$ küplerinin sayılabilir bir birleşimidir. $Z \cap Q_k$ kümesinin çapı en çok $\sqrt{n} \, s_k$ olduğundan $\psi(Z \cap Q_k)$ kümesinin çapı en çok $L \sqrt{n} \, s_k$ olur. Çapı $d$ olan bir küme, kenarı $d$ olan bir küpün içinde kalır. Bu yüzden şu eşitsizlik geçerlidir:
$$ m^*(\psi(Z)) \le \sum_k (L \sqrt{n} \, s_k)^n = (L \sqrt{n})^n m(G) < (L \sqrt{n})^n \varepsilon . $$
:::

::: corollary cor:cvar-c1-measurable
$C^1$ sınıfından bir $\varphi : U \to \mathbb{R}^n$ dönüşümü sıfır ölçülü kümeleri sıfır ölçülü kümelere, ölçülebilir kümeleri ölçülebilir kümelere taşır.
:::

::: proof
$U$ açık kümesi, $U$ içindeki kapalı $B_j$ yuvarlarının sayılabilir bir birleşimidir. Her $B_j$ üzerinde $\lVert D\varphi \rVert$ normunun bir maksimumu $M_j$ vardır ve ortalama değer eşitsizliği $\varphi$'yi $B_j$ üzerinde $M_j$ sabitiyle Lipschitz yapar. $m(Z) = 0$ ise $\varphi(Z) = \bigcup_j \varphi(Z \cap B_j)$ kümesi @thm:cvar-lipschitz-null gereğince sıfır ölçülüdür. Ölçülebilir bir $E \subseteq U$ kümesi, $H$ bir $F_\sigma$ kümesi ve $m(N) = 0$ olmak üzere $H \cup N$ biçimindedir. $H = \bigcup_i F_i$ yazın, burada $F_i$ kapalı kümelerdir. O zaman $H$, $F_i \cap B_j$ kompakt kümelerinin sayılabilir birleşimidir, dolayısıyla $\varphi(H)$ kompakt kümelerin sayılabilir bir birleşimidir. Böylece $\varphi(E) = \varphi(H) \cup \varphi(N)$ ölçülebilirdir.
:::

$\det D\varphi(x) = 0$ olan bir $x \in U$ noktasına $\varphi$'nin kritik noktası, $\varphi(x)$ değerine ise kritik değer denir. Bu, N2'de gerçek değerli bir fonksiyon için tanımlanan ve gradyanın $0$ olduğu kritik nokta (@def:critical-point) değildir. Burada $D\varphi(x)$, tersinir olmayan bir kare matristir.

::: example ex:cvar-fold
$\varphi(x, y) = (x, y^2)$ katlaması için $\det D\varphi(x, y) = 2y$ olur. Kritik noktaları $\{ y = 0 \}$ doğrusunu oluşturur ve kritik değerleri aynı doğruyu oluşturur, bu da sıfır ölçülü bir kümedir. $v > 0$ olan her $(u, v)$ noktasının üzerinde iki nokta vardır: $(u, \pm\sqrt{v})$.
:::

Sıradaki teorem, **$\mathbb{R}^n$'den $\mathbb{R}^n$'ye dönüşümler için Sard teoremi**nin (Sard's theorem for maps of $\mathbb{R}^n$ into $\mathbb{R}^n$) kolay hâlidir: kritik değerler kümesinin ölçüsü sıfırdır.

::: theorem thm:cvar-sard (Kritik değerler)
$\varphi : U \to \mathbb{R}^n$ dönüşümü $C^1$ olsun ve $C = \{ x \in U : \det D\varphi(x) = 0 \}$ olsun. O zaman $m(\varphi(C)) = 0$ olur.
:::

::: proof
$U$ kümesi, $U$ içindeki kapalı $K$ küplerinin sayılabilir bir birleşimidir, bu yüzden $m(\varphi(C \cap K)) = 0$ olduğunu göstermek yeter. $K$'nin kenarı $a$ olsun ve $\varepsilon > 0$ alın. $\delta$ sayısını $K$ için @prop:cvar-cube-image önermesinden alın. $K$'yi, $2a / k < \delta$ olacak biçimde kenarı $a / k$ olan $k^n$ küpe bölün. Bunlardan biri $C$ içinde bir $y$ noktası içeriyorsa, bu küp $Q(y, 2a/k)$ içinde kalır ve $m(\varphi(Q(y, 2a/k))) \le \varepsilon (2a / k)^n$ olur. Böyle en çok $k^n$ küp vardır, bu yüzden $m^*(\varphi(C \cap K)) \le \varepsilon \, 2^n a^n$ olur.
:::

::: check chk:cvar-cubes
1. $\varphi(x, y) = (x^2 - y^2, 2xy)$ için $\det D\varphi(1, 0.5)$ değerini ve merkezi $(1, 0.5)$ olan, kenarı $0.4$ olan bir kare için türevin paralelkenarının alanını bulun.
2. $\psi(x) = \sqrt{|x|}$ fonksiyonu $\mathbb{R}$ üzerinde Lipschitz midir? Sıfır ölçülü kümeleri sıfır ölçülü kümelere taşır mı?
3. $\varphi(x, y) = (x^2 - y^2, 2xy)$ için kritik noktaları ve kritik değerleri bulun.
:::
