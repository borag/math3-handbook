---
title: Bir ölçünün türevi
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/06-hcov-differentiation.md
source_hash: "e0e93ca9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N6, bir integralin Lebesgue ölçüsüne göre türevini bir maksimal fonksiyon yardımıyla aldı. Burada her iki ölçü de geneldir ve maksimal fonksiyonun yerini doldurma teoremi alır.

## Küçük yuvarlar üzerinde bölüm

$\mu$ ve $\nu$, bir $\Omega \subset \mathbb{R}^n$ açık kümesi üzerinde Radon ölçüleri olsun. *Destek* $\operatorname{supp} \mu$, her küçük $r > 0$ için $\mu(\overline{B}(x, r)) > 0$ olan $x \in \Omega$ noktalarının kümesidir. Tümleyeni, ölçüsü $0$ olan yuvarların sayılabilir bir birleşimidir, bu yüzden $\mu$ için bir sıfır kümesidir.

::: definition def:hcov-derivative (Bir ölçünün türevi)
$x \in \operatorname{supp} \mu$ için şöyle tanımlayalım:
$$ \overline{D}_\mu \nu(x) = \limsup_{r \to 0} \frac{\nu(\overline{B}(x, r))}{\mu(\overline{B}(x, r))} , \qquad \underline{D}_\mu \nu(x) = \liminf_{r \to 0} \frac{\nu(\overline{B}(x, r))}{\mu(\overline{B}(x, r))} . $$ {#eq:hcov-derivative}
Her ikisi eşitse, ortak değerleri olan $D_\mu \nu(x) \in [0, \infty]$ değerine, $\nu$ için $\mu$ ölçüsüne göre $x$ noktasındaki **ölçünün türevi** (derivative of a measure) denir.
:::

Açık yuvarlar aynı sayıları verir. Bir açık yuvar, aynı merkezli ve daha küçük yarıçaplı kapalı yuvarların birleşimidir. Bir kapalı yuvar, daha büyük yarıçaplı açık yuvarların kesişimidir.

::: lemma lem:hcov-derivative-bounds (Bölümden gelen sınırlar)
$A \subset \operatorname{supp} \mu$ herhangi bir küme ve $0 < \alpha < \infty$ olsun.

1. Bütün $x \in A$ için $\underline{D}_\mu \nu(x) \le \alpha$ ise $\nu(A) \le \alpha \, \mu(A)$ olur.
2. Bütün $x \in A$ için $\overline{D}_\mu \nu(x) \ge \alpha$ ise $\nu(A) \ge \alpha \, \mu(A)$ olur.
:::

::: proof
*Madde 1.* $\mu(A) < \infty$ ve $\varepsilon > 0$ olsun. $\mu(U) \le \mu(A) + \varepsilon$ olan bir $U \supset A$ açık kümesi alalım. Her $x \in A$, $\nu(\overline{B}) \le (\alpha + \varepsilon) \mu(\overline{B})$ koşulunu sağlayan, istenildiği kadar küçük $\overline{B} \subset U$ yuvarlarının merkezidir. *$\nu$ ölçüsü için* @thm:hcov-fill-radon gereğince, bu türden sayılabilir sayıda ayrık $\overline{B}_j$ yuvarı $A$'yı $\nu$'nün bir sıfır kümesi farkıyla örter. Böylece
$$ \nu(A) \le \sum_j \nu(\overline{B}_j) \le (\alpha + \varepsilon) \sum_j \mu(\overline{B}_j) \le (\alpha + \varepsilon) \, \mu(U) \le (\alpha + \varepsilon) ( \mu(A) + \varepsilon ) . $$
$\varepsilon \to 0$ alalım.

*Madde 2.* $\nu(A) < \infty$ ve $0 < \varepsilon < \alpha$ olsun. $\nu(U) \le \nu(A) + \varepsilon$ olan bir $U \supset A$ açık kümesi alalım ve $\nu(\overline{B}) \ge (\alpha - \varepsilon) \mu(\overline{B})$ olan yuvarları kullanalım. $A$'yı $\mu$ ölçüsü için dolduralım. Aynı yolla $(\alpha - \varepsilon) \mu(A) \le \nu(A) + \varepsilon$ buluruz.
:::

@eq:hcov-derivative içindeki her iki fonksiyon da $\operatorname{supp} \mu$ üzerinde Borel fonksiyonudur. $r$ sabitken ve $x_k \to x$ iken $\limsup_k 1_{\overline{B}(x_k, r)} \le 1_{\overline{B}(x, r)}$ olur. @eq:hcov-usc için olduğu gibi, yuvarlar $\Omega$'nın aynı kompakt alt kümesinde kalıyorsa bu, $\limsup_k \mu(\overline{B}(x_k, r)) \le \mu(\overline{B}(x, r))$ verir. Demek ki yuvarın ölçüsü, merkezinin üstten yarı sürekli bir fonksiyonudur. $r$'nin bir fonksiyonu olarak ise sağdan süreklidir, bu yüzden üst ve alt limitlerde rasyonel $r$ almak yeterlidir.

## Teorem

::: theorem thm:hcov-differentiation (Radon ölçülerinin türevi)
$\mu$ ve $\nu$, bir $\Omega \subset \mathbb{R}^n$ açık kümesi üzerinde Radon ölçüleri olsun.

1. $\mu$-hemen her $x$ için $D_\mu \nu(x)$ türevi vardır ve sonludur.
2. $S$, $x \in \Omega \setminus \operatorname{supp} \mu$ noktalarının ve $\operatorname{supp} \mu$ kümesinin $D_\mu \nu(x) = \infty$ olan noktalarının kümesi olsun. O zaman $\mu(S) = 0$ olur ve her $B \subset \Omega$ Borel kümesi için şu geçerlidir:
$$ \nu(B) = \int_B D_\mu \nu \, d\mu + \nu(B \cap S) . $$ {#eq:hcov-decomposition}
:::

Demek ki $D_\mu \nu$, $\nu$'nün mutlak sürekli kısmının yoğunluğudur ve $\nu \llcorner S$ kısıtlaması tekil kısımdır. $\nu$, $\mu$'ye göre mutlak sürekli ise $\nu(B) = \int_B D_\mu \nu \, d\mu$ olur.

::: proof
$\Omega$ uzayı, kapanışı $\Omega$ içinde kompakt olan $\Omega'$ açık kümelerinin sayılabilir bir birleşimidir. Bu yüzden sıfır kümeleriyle ilgili bütün önermelerde, $\mu$ ve $\nu$'nün sonlu olduğu bir $\Omega'$ içinde çalışabiliriz.

*Madde 1.* $A = \{ x \in \Omega' : \overline{D}_\mu \nu(x) = \infty \}$ olsun. @lem:hcov-derivative-bounds gereğince her $\alpha > 0$ için $\mu(A) \le \frac1\alpha \nu(\Omega')$ olur, dolayısıyla $\mu(A) = 0$. Şimdi $0 < a < b$ rasyonel olsun ve $A_{ab}$, $\underline{D}_\mu \nu(x) \le a$ ve $\overline{D}_\mu \nu(x) \ge b$ olan $x \in \Omega'$ noktalarının kümesi olsun. Lemma $b \, \mu(A_{ab}) \le \nu(A_{ab}) \le a \, \mu(A_{ab}) < \infty$ verir, dolayısıyla $\mu(A_{ab}) = 0$. Bu sıfır kümelerinin sayılabilir birleşiminin dışında türev vardır ve sonludur.

*Madde 2, mutlak sürekli $\nu$.* $\nu \ll \mu$ olsun, $f = D_\mu \nu$ yazalım ve $B \subset \Omega'$ bir Borel kümesi olsun. $f$'nin var olmadığı ya da sonsuz olduğu noktalar $\mu$ için, dolayısıyla $\nu$ için de bir sıfır kümesi oluşturur. Lemmanın 1. maddesi gereğince her $\alpha > 0$ için $\nu(\{ f = 0 \} \cap B) \le \alpha \, \mu(\Omega')$ olur, bu yüzden bu sayı $0$'dır. $t > 1$ ve $m \in \mathbb{Z}$ için $B_m = \{ x \in B : t^m \le f(x) < t^{m+1} \}$ olsun. Lemma $t^m \mu(B_m) \le \nu(B_m) \le t^{m+1} \mu(B_m)$ verir, dolayısıyla $\frac1t \int_{B_m} f \, d\mu \le \nu(B_m) \le t \int_{B_m} f \, d\mu$ olur. $m$ üzerinden toplayalım ve $t \to 1$ alalım. Bu, $\nu(B) = \int_B f \, d\mu$ eşitliğidir.

*Madde 2, genel $\nu$.* @thm:radn-lebesgue-decomposition gereğince $\nu_a \ll \mu$ olmak üzere $\nu = \nu_a + \nu_s$ yazılır ve $\mu(Z) = 0$ ile $\nu_s(\Omega \setminus Z) = 0$ koşullarını sağlayan bir $Z$ Borel kümesi vardır. $E$, $\overline{D}_\mu \nu_s(x) \ge \alpha > 0$ olan $x \in \Omega' \cap \operatorname{supp} \mu \setminus Z$ noktalarının kümesi olsun. Lemma $\alpha \, \mu(E) \le \nu_s(E) = 0$ verir. Demek ki $\mu$-hemen her noktada $D_\mu \nu_s = 0$ ve $D_\mu \nu = D_\mu \nu_a$ olur, ayrıca $\nu_a(B) = \int_B D_\mu \nu \, d\mu$ olur.

Geriye $\nu_s = \nu \llcorner S$ olduğunu göstermek kalır. Madde 1 gereğince $\mu(S) = 0$, dolayısıyla $\nu_a(S) = 0$ olur. $k \ge 1$ için $E_k$, $\underline{D}_\mu \nu(x) \le k$ olan $x \in \Omega' \cap Z \cap \operatorname{supp} \mu$ noktalarının kümesi olsun. O zaman $\nu(E_k) \le k \, \mu(Z) = 0$ olur. Bütün $E_k$ kümelerinin birleşimi $(\Omega' \cap Z) \setminus S$ kümesidir, dolayısıyla $\nu_s(\Omega' \setminus S) = 0$ olur.
:::

::: example ex:hcov-point-mass (Bir nokta kütlesi ve bir yoğunluk)
Doğru üzerinde $\mu$ Lebesgue ölçüsü ve $\nu = \delta_0 + f \, dx$ olsun; burada $x < 0$ için $f(x) = 1$ ve $x \ge 0$ için $f(x) = 3$ alalım. $x \ne 0$ ve $r < |x|$ için bölüm $f(x)$'tir, dolayısıyla $D_\mu \nu(x) = f(x)$ olur. $x = 0$ noktasında bölüm $\frac{\nu([-r, r])}{2r} = \frac{1 + r + 3r}{2r} = 2 + \frac{1}{2r} \to \infty$ olur. Demek ki $S = \{ 0 \}$ ve $\nu \llcorner S = \delta_0$. Nokta kütlesi olmasaydı $0$ noktasındaki türev $2$ olurdu, $f(0) = 3$ değil. Tek bir noktada buna izin vardır.
:::

::: corollary cor:hcov-lebesgue-points (Bir Radon ölçüsü için Lebesgue noktaları)
$\mu$, $\Omega$ üzerinde bir Radon ölçüsü olsun, $1 \le p < \infty$ olsun ve $f \colon \Omega \to \mathbb{R}^N$, her $K \subset \Omega$ kompakt kümesi için $\int_K |f|^p \, d\mu < \infty$ olan bir Borel fonksiyonu olsun. O zaman $\mu$-hemen her $x$ için şu geçerlidir:
$$ \lim_{r \to 0} \frac{1}{\mu(\overline{B}(x, r))} \int_{\overline{B}(x, r)} |f(y) - f(x)|^p \, d\mu(y) = 0 . $$ {#eq:hcov-lebesgue-points}
:::

::: proof
$q \in \mathbb{Q}^N$ için $\nu_q = |f - q|^p \mu$ ölçüsü, $\nu_q \ll \mu$ olan bir Radon ölçüsüdür. @thm:hcov-differentiation ve @thm:radn-radon-nikodym içindeki biriciklik gereğince, $\mu$-hemen her $x$ için $D_\mu \nu_q(x) = |f(x) - q|^p$ olur. $x$, bunun sayılabilir sayıdaki $q$'ların hepsi için geçerli olduğu bir nokta olsun. $|f(y) - f(x)|^p \le 2^{p-1} \big( |f(y) - q|^p + |q - f(x)|^p \big)$ olduğundan, @eq:hcov-lebesgue-points içindeki ortalamaların üst limiti en çok $2^p |f(x) - q|^p$ olur. Şimdi $q \to f(x)$ alalım.
:::

$E \subset \Omega$ bir Borel kümesi olmak üzere $f = 1_E$ için şunu elde ederiz:
$$ \lim_{r \to 0} \frac{\mu(E \cap \overline{B}(x, r))}{\mu(\overline{B}(x, r))} = 1_E(x) \qquad \text{şu noktalar için: } \mu\text{-hemen her } x \in \Omega . $$

::: check chk:hcov-differentiation
1. $\mu = \delta_0$ ve $\nu$ doğru üzerinde Lebesgue ölçüsü olsun. $\operatorname{supp} \mu$, $D_\mu \nu$ ve $S$'yi bulun.
2. $\mu$, $\mathbb{R}^2$ üzerinde Lebesgue ölçüsü ve bir $L$ doğrusu için $\nu = \mathcal{H}^1 \llcorner L$ olsun. Bütün $x$ için $D_\mu \nu(x)$ değerini bulun.
3. @lem:hcov-derivative-bounds içindeki 1. maddede $A$'yı $\mu$ için değil, $\nu$ için doldururuz. Aksi hâlde ispatın hangi eşitsizliği geçerli olmazdı?
:::
