---
title: Çözümler
source: content/N6-measure/09-radon-nikodym/solutions.md
source_hash: "87d7ee30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:radn-signed
1. $P = \mathbb{R} \setminus \{1\}$ kümesi pozitiftir, çünkü her alt küme $1$ ya da $0$ değerini alır. $N = \{1\}$ kümesi negatiftir.
2. $\nu([2, 3]) = F(3) - F(2) = \frac32 - 1 = \frac12$. Bu küme pozitif değildir: $(2 + x_0, 3]$ üzerinde $f < 0$ olduğu için bu alt kümenin değeri negatiftir.
3. Ayrık $A_1, \dots, A_n$ için $k > n$ olduğunda $A_k = \emptyset$ alın. Sayılabilir toplamsallık ve $\nu(\emptyset) = 0$ eşitliği $\nu(A_1 \cup \dots \cup A_n) = \sum_{k \le n} \nu(A_k)$ sonucunu verir.
:::

::: answer chk:radn-hahn
1. $P = \mathbb{R} \setminus \{1\}$ ve $N = \{1\}$. En büyük değer $\nu(P) = 1 + \frac12 = \frac32$'dir.
2. Pozitif küme $P = [0, x_0] \cup [2 - x_0, 2 + x_0]$ olur ve $\nu(P) = 3 \sin \pi x_0 + \frac32 x_0 \approx 3.788$'dir.
3. Yukarıdan süreklilikte, $\nu(B_n)$ için; aşağıdan süreklilikte, $\nu(P)$ için. İkisi de sayılabilir toplamsallığa dayanır. @exr:radn-hahn-proof içindeki $s < \infty$ sınırı da bunu kullanır.
:::

::: answer chk:radn-jordan
1. $P = \mathbb{R} \setminus \{1\}$ ile $\nu^+ = \delta_0$, $\nu^- = 2\delta_1$ ve $|\nu| = \delta_0 + 2\delta_1$ olur.
2. Evet. $|\nu|(X) = 0$ ise $\nu^+ = \nu^- = 0$ olur. $c < 0$ için $P$ ve $N$ kümeleri rol değiştirir, bu yüzden $|c\nu| = |c| \, |\nu|$ olur. $\nu_1 + \nu_2 = (\nu_1^+ + \nu_2^+) - (\nu_1^- + \nu_2^-)$ olduğundan, @thm:radn-jordan teoreminin son ifadesi $|\nu_1 + \nu_2| \le |\nu_1| + |\nu_2|$ sonucunu verir.
3. @prop:radn-density-parts gereğince $|\nu|([0, 1]) = \int_0^1 |2x - 1| \, dx = \frac12$.
:::

::: answer chk:radn-absolute
1. Hayır: $\delta_0([1, 2]) = 0$ ama $m([1, 2]) = 1$. Yine hayır: $m(\{0\}) = 0$ ama sayma ölçüsü $\{0\}$ kümesine $1$ değerini verir.
2. $m(A) = 0$ ise @prop:lint-zero-ae gereğince $\int_A f \, dm = 0$ olur, dolayısıyla $\nu \ll m$. $f \ge 0$ olduğu için $\nu$ bir ölçüdür. $E = C$ ile, $m(C) = 0$ olduğundan $\nu(C) = 0$ ve $\mu_c(\mathbb{R} \setminus C) = 0$ olur. Yani $\nu \perp \mu_c$.
3. Cantor kümesi $C$, $\mu_c$'yi taşır ve $m(C) = 0$'dır. Tümleyeni $m$'yi taşır ve $\mu_c(\mathbb{R} \setminus C) = 0$'dır.
:::

::: answer chk:radn-theorem
1. $\frac{d\nu}{dm} = e^{-x}$. $e^{-x} > 0$ olduğundan $m \ll \nu$ ve $1 = \frac{dm}{d\nu} \frac{d\nu}{dm}$ ile zincir kuralından $\frac{dm}{d\nu} = e^x$ bulunur.
2. $f = f'$ eşitliği bir $\rho$-sıfır kümesi dışında geçerliyse, bu küme $\nu \le \rho$ olduğundan aynı zamanda $\nu$-sıfır kümesidir. Dolayısıyla $\int f \, d\nu = \int f' \, d\nu$.
3. $g = \frac{d\nu}{d\mu} \ge 0$ ve $A = \{g > 1\}$ olsun. O zaman $\int_A g \, d\mu = \nu(A) \le \mu(A)$, yani $\int_A (g - 1) \, d\mu \le 0$ ve $A$ üzerinde $g - 1 > 0$'dır. @prop:lint-zero-ae gereğince $\mu(A) = 0$.
:::

::: answer chk:radn-lebesgue-decomposition
1. Bir $\mu$-sıfır kümesi $0$'ı içermez, bu yüzden $\delta_0 \ll \mu$. Ayrıca $\mu(\{1\}) = 0$ ve $\delta_1$, $\{1\}$ üzerinde yaşar, bu yüzden $\delta_1 \perp \mu$. Dolayısıyla $\nu_a = \delta_0$ ve $\nu_s = \delta_1$.
2. $\nu_{ac}([0, \frac12]) = 0.4 \cdot \frac14 = 0.1$, $\nu_{sc}([0, \frac12]) = 0.35 \, c(\frac12) = 0.175$ ve $\nu_d([0, \frac12]) = 0.15$.
3. Çünkü her $A$ için $\nu(A) \le \mu(A) + \nu(A) = \rho(A)$.
:::

::: answer chk:radn-conditional
1. $[0, \frac12)$ üzerinde $2 \int_0^{1/2} x^2 \, dx = \frac{1}{12}$, $[\frac12, 1]$ üzerinde $2 \int_{1/2}^1 x^2 \, dx = \frac{7}{12}$'dir.
2. @prop:radn-tower gereğince $\mathbb{E}[f \mid \mathcal{A}] = f$. $\mathcal{G} = \{\emptyset, X\}$ için bu, $\int f \, d\mu$ sabitidir.
3. @eq:radn-conditional içinde $G = X$ alın.
:::

::: answer chk:radn-link-p1
1. $\nu(\{1\}) = \mathbb{E}[3 \cdot \mathbf{1}_{\{X = 1\}}] = \frac32$. $\mu_X(\{1\}) = \frac12$ olduğundan $g(1) = 3$, aynı şekilde $g(0) = 1$. Yani $g(x) = 2x + 1$ ve $Z = Y$.
2. $t \ge 0$ için $F_X(t) = \mathbb{P}(U \ge e^{-t}) = 1 - e^{-t}$, dolayısıyla $[0, \infty)$ üzerinde $\frac{d\mu_X}{dm} = e^{-t}$, başka yerde $0$ olur.
3. Hayır. $\mu_X(\{0\}) = \frac12$ iken $m(\{0\}) = 0$, yani $\mu_X$, $m$'ye göre mutlak sürekli değildir.
:::

## Alıştırmalar

::: solution exr:radn-hahn-line
$P = [1, 3]$ ve $N = [0, 1)$. @prop:radn-density-parts gereğince $\nu^+([0, 3]) = \int_1^3 (x - 1) \, dx = 2$, $\nu^-([0, 3]) = \int_0^1 (1 - x) \, dx = \frac12$ ve $|\nu|([0, 3]) = \frac52$. Kontrol olarak $\nu([0, 3]) = 2 - \frac12 = \frac32$.
:::

::: solution exr:radn-dirac-lebesgue
Hayır: $m(\{0\}) = 0 < \delta_0(\{0\})$. Hayır: $\delta_0((1, 2)) = 0 < m((1, 2))$. Evet: $E = \{0\}$ ile $m(E) = 0$ ve $\delta_0(\mathbb{R} \setminus E) = 0$.
:::

::: solution exr:radn-twice
$2\mu(A) = \int_A 2 \, d\mu$, dolayısıyla $\frac{d(2\mu)}{d\mu} = 2$ ve @thm:radn-radon-nikodym teoremindeki teklik gereğince başka her sürüm hemen her yerde $2$'dir. Aynı şekilde $\mu(A) = \int_A \frac12 \, d(2\mu)$, yani $\frac{d\mu}{d(2\mu)} = \frac12$.
:::

::: solution exr:radn-variation-sup
$A$'nın bir $A_1, \dots, A_k$ bölüntüsü için $\sum_i |\nu(A_i)| \le \sum_i |\nu|(A_i) = |\nu|(A)$. $A \cap P$, $A \cap N$ bölüntüsü $\nu^+(A) + \nu^-(A) = |\nu|(A)$ verir, yani sınıra ulaşılır. $\nu = f \cdot \mu$ için @prop:radn-density-parts, $|\nu|(A) = \int_A |f| \, d\mu$ sonucunu verir.
:::

::: solution exr:radn-chain-three
Üç ölçü de σ-sonludur ve $\frac{d\nu}{d\mu} = e^{-x}$, $\frac{d\lambda}{d\mu} = x e^{-x}$. $e^{-x} > 0$ olduğundan $\nu$-sıfır kümeleri $m$-sıfır kümeleridir, dolayısıyla $\lambda \ll \nu$. @prop:radn-chain-rule gereğince hemen her yerde $x e^{-x} = \frac{d\lambda}{d\nu} e^{-x}$, yani $\frac{d\lambda}{d\nu} = x$.

Ayrıca $\mu \ll \nu$. $\mu \ll \nu \ll \mu$ için zincir kuralı hemen her yerde $1 = \frac{d\mu}{d\mu} = \frac{d\mu}{d\nu} \frac{d\nu}{d\mu}$ verir, dolayısıyla $\frac{d\mu}{d\nu} = e^x = 1 / \frac{d\nu}{d\mu}$.
:::

::: solution exr:radn-dirac-plus-lebesgue
$\nu = \delta_0 + m$ olsun. O zaman $m \ll m$ ve $\delta_0 \perp m$, çünkü $m(\{0\}) = 0$ ve $\delta_0(\mathbb{R} \setminus \{0\}) = 0$. @thm:radn-lebesgue-decomposition teoremindeki teklik gereğince $\nu_a = m$ (yoğunluğu $1$) ve $\nu_s = \delta_0$.

$\delta_0(A) + m(A) = 0$ ise $m(A) = 0$, yani $m \ll \delta_0 + m$. $g = \mathbf{1}_{\mathbb{R} \setminus \{0\}}$ olsun. O zaman $\int_A g \, d(\delta_0 + m) = \delta_0(A \setminus \{0\}) + m(A \setminus \{0\}) = 0 + m(A)$. Yani $\frac{dm}{d(\delta_0 + m)} = g$. Bu, $\delta_0$'ın atomunda $0$'dır.
:::

::: solution exr:radn-partition
$\mathcal{G}$-ölçülebilir bir fonksiyon $\{1, 2, 3\}$ üzerinde ve $\{4, 5, 6\}$ üzerinde sabittir. Ortalamalar $\{1, 2, 3\}$ üzerinde $\mathbb{E}[f \mid \mathcal{G}] = \frac{1 + 4 + 9}{3} = \frac{14}{3}$, $\{4, 5, 6\}$ üzerinde $\frac{16 + 25 + 36}{3} = \frac{77}{3}$ verir. $\mathcal{H} = \{\emptyset, \Omega\}$ ile $\mathbb{E}[\, \cdot \mid \mathcal{H}]$ ortalamadır. @prop:radn-tower eşitliğinin iki tarafı da $\frac12 \big( \frac{14}{3} + \frac{77}{3} \big) = \frac{91}{6} = \frac{1 + 4 + 9 + 16 + 25 + 36}{6}$'dır.
:::

::: solution exr:radn-hahn-proof
$\sup \{\nu(F) : F \subseteq E\} = \infty$ ise $E \in \mathcal{A}$ kümesine büyük deyin. $X$'in büyük olduğunu varsayın. Büyük bir $E$ için $\nu(F) \ge |\nu(E)| + 1$ olan bir $F \subseteq E$ seçin. O zaman $|\nu(F)| \ge 1$ ve $\nu(E \setminus F) = \nu(E) - \nu(F) \le -1$. Her $G \subseteq E$ için $\nu(G) = \nu(G \cap F) + \nu(G \setminus F)$ olduğundan $F$ ve $E \setminus F$ kümelerinden en az biri büyüktür.

$E_0 = X$ ile başlayın. Büyük bir $E_{k-1}$ verildiğinde, onu yukarıdaki gibi bölün; $E_k$ büyük bir parça, $D_k$ diğer parça olsun. $D_1, D_2, \dots$ kümeleri ayrıktır, çünkü $D_j$ ve $E_j$ ayrıktır ve $k > j$ için $D_k \subseteq E_{k-1} \subseteq E_j$. Her birinde $|\nu(D_k)| \ge 1$ olduğundan $\sum_k \nu(D_k)$ serisi yakınsamaz. Bu, @def:radn-signed ile çelişir. Yani $\sup \nu < \infty$ ve $\nu$ yerine $-\nu$ alınca $\inf \nu > -\infty$.
:::

::: solution exr:radn-jordan-proof
$\lambda_1(E) = 0$ ve $\lambda_2(X \setminus E) = 0$ olsun; $P' = X \setminus E$ ve $N' = E$ alın. $A \subseteq P'$ için $\nu(A) = \lambda_1(A) \ge 0$, $A \subseteq N'$ için $\nu(A) = -\lambda_2(A) \le 0$. Yani $(P', N')$ bir Hahn ayrışımıdır ve $\lambda_1(A) = \lambda_1(A \cap P') = \nu(A \cap P')$.

@thm:radn-hahn gereğince $P \setminus P'$ ve $P' \setminus P$ kümeleri $\nu$ için sıfırdır. Dolayısıyla $\nu(A \cap P') - \nu(A \cap P) = \nu(A \cap (P' \setminus P)) - \nu(A \cap (P \setminus P')) = 0$ ve $\lambda_1 = \nu^+$. Sonra $\lambda_2 = \lambda_1 - \nu = \nu^-$.
:::

::: solution exr:radn-rn-proof
Teklik: $g, g' \ge 0$ ikisi de @eq:radn-rn eşitliğini sağlasın ve $X_k$, birleşimi $X$ olan, $\nu$-ölçüsü sonlu kümeler olsun. $A = X_k \cap \{g > g'\}$ için $\int_A g \, d\mu = \nu(A) = \int_A g' \, d\mu \le \nu(X_k) < \infty$. Yani $\int_A (g - g') \, d\mu = 0$ ve $A$ üzerinde $g - g' > 0$, dolayısıyla @prop:lint-zero-ae gereğince $\mu(A) = 0$. $k$ üzerinden birleşim $\mu\{g > g'\} = 0$ verir, aynı şekilde $\mu\{g' > g\} = 0$.

İşaretli durum: $\nu \ll \mu$ ise $\nu^\pm \ll \mu$ (@sec:radn-absolute). Bunlar sonlu ölçülerdir, yani $\int g_\pm \, d\mu = \nu^\pm(X) < \infty$ olan $g_\pm \ge 0$ türevleri vardır. O zaman $g = g_+ - g_-$ integrallenebilirdir ve $\int_A g \, d\mu = \nu^+(A) - \nu^-(A) = \nu(A)$. $g'$ başka bir türev ise $A = \{g > g'\}$ için $\int_A (g - g') \, d\mu = \nu(A) - \nu(A) = 0$, dolayısıyla daha önceki gibi $\mu(A) = 0$.
:::

::: solution exr:radn-epsilon-delta-proof
İddianın bir $\varepsilon > 0$ için geçersiz olduğunu varsayın. O zaman her $n$ için $\mu(A_n) < 2^{-n}$ ve $|\nu|(A_n) \ge \varepsilon$ olan bir $A_n$ vardır. $U_n = \bigcup_{k \ge n} A_k$ ve $B = \bigcap_n U_n = \limsup_n A_n$ olsun. $\sum_n \mu(A_n) < \infty$ olduğundan @prop:mct-borel-cantelli gereğince $\mu(B) = 0$, dolayısıyla $|\nu| \ll \mu$ olduğu için $|\nu|(B) = 0$. Ama $U_n$ kümeleri $B$'ye azalarak yakınsar, $|\nu|(U_n) \ge |\nu|(A_n) \ge \varepsilon$ ve $|\nu|$ sonludur. Yani yukarıdan süreklilik $|\nu|(B) \ge \varepsilon$ verir, bu bir çelişkidir.

$\nu(A) = \int_A \frac{dx}{x}$ ölçüsü, @prop:mct-density-measure gereğince $m$'ye göre mutlak süreklidir. Ama her $\delta$ için $\nu((0, \delta)) = \infty$ iken $m((0, \delta)) = \delta$. İspat, $|\nu|(U_1) < \infty$ gerektiren yukarıdan süreklilik adımında bozulur.
:::

::: solution exr:radn-radon1913
$0 \le g \le K$ olmak üzere $\nu = g \cdot m$ ise $\nu(I) = \int_I g \, dm \le K m(I)$.

Tersine, $\mathbb{R}$'nin bir açık kümesi, açık aralıkların ayrık sayılabilir birleşimidir. Bu yüzden $[0, 1]$'in her göreli açık $U$ alt kümesi için bu aralıklar üzerinden toplamak $\nu(U) \le K m(U)$ verir. Bir Borel kümesi $A$ ve $\varepsilon > 0$ için @thm:omeas-regularity, $m(U \cap [0, 1]) < m(A) + \varepsilon$ olan bir açık $U \supseteq A$ verir. O zaman $\nu(A) \le \nu(U \cap [0, 1]) \le K m(A) + K \varepsilon$. Yani her Borel $A$ için $\nu(A) \le K m(A)$ ve $\nu \ll m$.

$g = \frac{d\nu}{dm}$ ve $A = \{g > K\}$ olsun. O zaman $\int_A g \, dm = \nu(A) \le K m(A)$, yani $\int_A (g - K) \, dm \le 0$ ve $A$ üzerinde $g - K > 0$. Dolayısıyla $m(A) = 0$ ve $0 \le g \le K$ alabiliriz.
:::

::: solution exr:radn-nikodym1930
$\mathcal{C}$, $\nu$-ölçüsü sonlu kümelerin sayılabilir birleşimi olan $C \in \mathcal{A}$ kümelerinin sınıfı olsun. Bu sınıf sayılabilir birleşimler altında kapalıdır. $s = \sup \{\mu(C) : C \in \mathcal{C}\} \le \mu(X)$ olsun. $\mu(C_j) \to s$ olan $C_j \in \mathcal{C}$ alın. O zaman $C_0 = \bigcup_j C_j \in \mathcal{C}$ ve $\mu(C_0) = s$.

$\nu(A) < \infty$ olan bir $A \subseteq X \setminus C_0$ için $C_0 \cup A \in \mathcal{C}$, dolayısıyla $s + \mu(A) \le s$ ve $\mu(A) = 0$. Yani $X \setminus C_0$ içindeki her ölçülebilir $A$ için $\nu(A) = \infty$ ya da $\mu(A) = 0$ olur ve ikinci durumda $\nu(A) = 0$.

$C_0$ üzerinde $\mu$ ve $\nu$'nün kısıtlamaları σ-sonludur, dolayısıyla @thm:radn-radon-nikodym orada bir $g_0$ yoğunluğu verir. $C_0$ üzerinde $g = g_0$, $X \setminus C_0$ üzerinde $g = \infty$ alın. $A \subseteq X \setminus C_0$ için $\int_A \infty \, d\mu$, $\mu(A) > 0$ ise $\infty$, $\mu(A) = 0$ ise $0$'dır ve her iki durumda da $\nu(A)$'ya eşittir. $C_0$ içindeki ve dışındaki parçaları toplamak $\nu = g \cdot \mu$ verir. Örneğin, pozitif uzunluklu her kümede $\infty$, $m$'nin sıfır kümelerinde $0$ olan ölçü $\infty \cdot m$'dir.
:::

::: solution exr:radn-compute
$F(x) = x^2$ için $(s, s + w]$ üzerindeki oran $\frac{(s + w)^2 - s^2}{w} = 2s + w$'dir. $0.3$ noktasında oranlar $n = 4$, $8$, $16$ ve $24$ için $0.5625$, $0.5977$, $0.599991$ ve $0.59999996$ idi. Bunlar $2 \cdot 0.3 = 0.6$ değerine yakınsar. $0.5$ noktası aralığının sağ ucudur, bu yüzden oran $1 - 2^{-n}$'dir: $0.9375$, $0.99609$, $0.999985$ ve $0.99999994$. Bunlar, $0.5$ noktasındaki yoğunluk olan $1$'e yakınsar.

Cantor ölçüsü için $0.5$ noktasında her oran $0$ idi: $0.5$'i içeren $n \ge 3$ düzeyindeki aralıklar, $c$'nin sabit olduğu $(\frac13, \frac23)$ içinde kalır. $C$ içinde yer alan $\frac14$ noktasında oranlar $1.333$, $5.333$, $21.33$ ve $341.3$ idi. Sınırlı bir çarpan farkıyla $2^{n (1 - \log 2 / \log 3)}$ gibi büyürler, çünkü $h$, $9$ kat küçülünce $c(\frac14) - c(\frac14 - h)$ farkı $4$ kat küçülür. Yani türev orada $\infty$'dur; $\mu_c \perp m$ de bunu düşündürür.
:::

::: solution exr:radn-lean
$f$ yoğunluklu ölçü `μ.withDensity f` ile gösterilir ve `(μ.withDensity f) s = ∫⁻ a in s, f a ∂μ`'dür. Sabit $2$ yoğunluğu için `MeasureTheory.withDensity_const` kullanılır.

```lean
import Mathlib.MeasureTheory.Measure.WithDensity

open MeasureTheory
open scoped ENNReal

theorem withDensity_one_eq {α : Type*} [MeasurableSpace α] (μ : Measure α) :
    μ.withDensity 1 = μ :=
  withDensity_one

theorem withDensity_two_eq {α : Type*} [MeasurableSpace α] (μ : Measure α) :
    μ.withDensity (fun _ ↦ (2 : ℝ≥0∞)) = (2 : ℝ≥0∞) • μ :=
  withDensity_const 2
```

Kod, Lean 4.36.0 ve Mathlib ile denetlendi.
:::
