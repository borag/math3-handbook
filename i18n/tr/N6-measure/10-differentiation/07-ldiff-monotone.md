---
title: Monoton fonksiyonlar
source: content/N6-measure/10-differentiation/07-ldiff-monotone.md
source_hash: "89c07ca7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artan bir fonksiyonun sayılabilir sayıda sıçraması olabilir ve Cantor fonksiyonunun yaptığı gibi bir sıfır ölçülü küme üzerinde yükselebilir. Lebesgue, böyle bir fonksiyonun yine de hemen her yerde türevlenebilir olduğunu ispatladı. Biz bunu ölçülerle ispatlıyoruz: $F$'nin türevi $\mu_F$ ölçüsünün yoğunluğudur ve $\mu_F$'nin tekil kısmı buna bir şey katmaz.

::: proposition prop:ldiff-measure-derivative (Doğru üzerinde ölçülerin türevleri)
$\nu$, $\mathbb{R}$ üzerinde sınırlı kümelerde sonlu olan ve $\lambda \perp m$ olmak üzere $\nu = g \cdot m + \lambda$ Lebesgue ayrışımına sahip bir Borel ölçüsü olsun (@thm:radn-lebesgue-decomposition, @thm:radn-radon-nikodym). O zaman hemen her $x$ için, $x$'e iyi biçimde büzülen her $E_k$ Borel kümeleri dizisi için şu sağlanır:
$$ \lim_{k \to \infty} \frac{\nu(E_k)}{m(E_k)} = g(x) $$
:::

::: proof
$\nu$ sınırlı kümelerde sonlu olduğundan $g \ge 0$ yerel integrallenebilirdir. @prop:ldiff-nicely gereğince, $g$'nin her Lebesgue noktasında $\int_{E_k} g / m(E_k) \to g(x)$ olur. $E_k \subseteq B(x, r_k)$ ve $m(E_k) \ge \kappa \, m(B(x, r_k))$ ise $\lambda(E_k) / m(E_k) \le \lambda(B(x, r_k)) / (2 \kappa r_k)$ olur. Bu yüzden hemen her $x$ için $r \to 0$ iken $\lambda(B(x, r)) / 2r \to 0$ olduğunu göstermek yeterlidir.

$\lambda(\mathbb{R} \setminus Z) = 0$ olacak şekilde bir sıfır ölçülü $Z$ kümesi vardır. $\alpha > 0$ ve sınırlı bir açık $J$ aralığı seçin. $F_\alpha$, $\limsup_{r \to 0} \lambda(B(x, r)) / 2r > \alpha$ olan $x \in J \setminus Z$ noktalarının kümesi olsun. $\varepsilon > 0$ alın. @thm:omeas-stieltjes ve @thm:omeas-extension gereğince, artan ve sağdan sürekli bir $H$ için $\lambda = \mu_H$ olur ve $\lambda(J \setminus Z) = 0$ değeri, $J \setminus Z$'yi örten $(a_i, b_i]$ aralıkları üzerinden $\sum_i (H(b_i) - H(a_i))$ toplamlarının infimumudur. Toplamı $\varepsilon$'dan küçük olan böyle bir örtü alın ve her $(a_i, b_i]$ aralığını, $H(b_i + \eta_i) - H(b_i) < 2^{-i} \varepsilon$ olacak şekilde $(a_i, b_i + \eta_i)$ aralığına büyütün. Birleşimin $J$ ile kesişimi, $\lambda(U) < 2\varepsilon$ olan ve $J \setminus Z$'yi içeren bir $U$ açık kümesidir.

Her $x \in F_\alpha$, $B(x, r) \subseteq U$, $r \le 1$ ve $\lambda(B(x, r)) > 2 \alpha r$ koşullarını sağlayan bir $B(x, r)$ yuvarının merkezidir. @thm:ldiff-vitali-lemma teoreminin 2. maddesi, bu yuvarlar arasından yarıçapları $r_i$ olan ve $F_\alpha \subseteq \bigcup_i 5B_i$ koşulunu sağlayan ayrık $B_1, B_2, \dots$ yuvarlarını verir. Böylece şu elde edilir:
$$ m^*(F_\alpha) \le \sum_i 10 r_i \le \frac{5}{\alpha} \sum_i \lambda(B_i) \le \frac{5}{\alpha} \lambda(U) < \frac{10 \varepsilon}{\alpha} . $$
Demek ki $F_\alpha$ sıfır ölçülüdür. $Z$ kümesinin, $\alpha = 1, \frac12, \dots$ ve $J = (-j, j)$ için $F_\alpha$ kümeleriyle birleşimi sıfır ölçülüdür ve bu birleşimin dışında $\lambda(B(x, r)) / 2r \to 0$ olur.
:::

$\mathbb{R}^n$ üzerindeki ispat, $\lambda$ dıştan düzenli olduğunda aynıdır. Bölüm 12, sınırlı kümelerde sonlu olan $\mathbb{R}^n$ üzerindeki her Borel ölçüsünün dıştan düzenli olduğunu gösterir.

::: theorem thm:ldiff-monotone (Lebesgue'in monoton fonksiyonlar teoremi)
1. $F : [a, b] \to \mathbb{R}$ artan olsun. O zaman $F$ hemen her yerde türevlenebilirdir, $F' \ge 0$ integrallenebilirdir ve şu sağlanır:
$$ \int_a^b F'(x) \, dx \le F(b) - F(a) . $$ {#eq:ldiff-monotone}
2. Her $F \in BV[a, b]$ hemen her yerde türevlenebilirdir ve $F' \in L^1[a, b]$ olur.
:::

::: proof
Önce $F$ sağdan sürekli olsun. $a$'nın solunda $F = F(a)$, $b$'nin sağında $F = F(b)$ alın ve @prop:ldiff-measure-derivative içindeki gibi $\mu_F = g \cdot m + \lambda$ yazın. $h_k \downarrow 0$ için $(x, x + h_k]$ ve $(x - h_k, x]$ aralıkları $x$'e iyi biçimde büzülür (@sec:ldiff-nicely) ve $\mu_F$ bunlara $F(x + h_k) - F(x)$ ve $F(x) - F(x - h_k)$ kütlelerini verir. Dolayısıyla hemen her $x$ için iki tek taraflı fark bölümü de $g(x)$'e yakınsar ve $F'(x) = g(x)$ olur. Ayrıca $\int_a^b g \le \mu_F((a, b]) = F(b) - F(a)$ olur.

Genel bir artan $F$ için, $a \le x < b$ iken $G(x) = F(x^+)$ ve $G(b) = F(b)$ olsun. O zaman $G$ artan ve sağdan süreklidir, dolayısıyla $G$ hemen her yerde türevlenebilirdir. Ayrıca $F(y^-) = G(y^-)$ ve $F(y) \le G(y)$ olduğundan şu sağlanır:
$$ G(y^-) \le F(y) \le G(y) \qquad (a < y < b) . $$
$x$, $F$'nin sürekli olduğu, yani $F(x) = G(x)$ olduğu ve $G$'nin türevlenebilir olduğu bir nokta olsun. $F$'nin yalnızca sayılabilir sayıda sıçraması olduğundan (@thm:bv-jumps), bir sıfır ölçülü küme dışındaki bütün noktalar böyledir. $\varepsilon > 0$ verilsin. $x$'e yakın $z$ için $|G(z) - G(x) - G'(x)(z - x)| \le \varepsilon |z - x|$ olur ve $z \uparrow y$ alınca aynı sınır $G(y^-)$ için de elde edilir. Böylece $F(y)$, $G(x) + G'(x)(y - x)$ sayısına $\varepsilon |y - x|$ kadar yakın iki sayının arasında kalır ve $F'(x) = G'(x)$ olur. O zaman $G(a) \ge F(a)$ olduğundan $\int_a^b F' \le G(b) - G(a) \le F(b) - F(a)$ olur.

Madde 2, madde 1'den ve @thm:bv-jordan teoreminden çıkar; çünkü $F = F(a) + F_+ - F_-$ olup $F_+$ ve $F_-$ artandır.
:::

@eq:ldiff-monotone eşitsizliği iki nedenle kesin olabilir: sıçramalar ve tekil sürekli bir kısım. Cantor fonksiyonu için $\int_0^1 c' = 0 < 1$ olur. @fig:ldiff-monotone içindeki resim, @ex:bv-jumps örneğindeki sıçramaları gösterir. @thm:ldiff-ftc gereğince, @eq:ldiff-monotone eşitsizliğinde her aralıkta eşitlik ancak ve ancak $F$ mutlak sürekli ise sağlanır.

::: figure fig:ldiff-monotone {fig=n6-ldiff-monotone width=0.95}
Solda: @ex:bv-jumps örneğindeki artan $F(x) = \frac{x}{2} + \sum 2^{-j}$ fonksiyonu, toplam $\frac1j \le x$ olan $j \ge 2$ üzerinden alınmıştır (mürekkep rengi), ve türevinin integrali $\frac{x}{2}$ (vurgu rengi). Sağda: $h = 0.01$ için $(F(x + h) - F(x)) / h$ fark bölümleri. Sıçramaların solundaki kısa aralıklar dışında $\frac12$'ye eşittirler; o aralıklarda büyüktürler ($6$'da kesilmiştir). Böylece hemen her yerde $F' = \frac12$ olur ve $\int_0^1 F' = \frac12 < 1 = F(1) - F(0)$ olur.
:::

::: check chk:ldiff-monotone
1. $[0, 1]$ üzerinde $F = \mathbf{1}_{[1/2, 1]}$ olsun. Hemen her yerde $F'$ değerini bulun ve $\int_0^1 F'$ ile $F(1) - F(0)$ değerlerini karşılaştırın.
2. $[0, 1]$ üzerinde $F(x) = x + c(x)$ olsun; burada $c$ Cantor fonksiyonudur. $\int_0^1 F'$ değerini bulun.
3. @prop:ldiff-measure-derivative ispatında neden @thm:ldiff-vitali-lemma teoreminin 1. maddesini değil de 2. maddesini kullanıyoruz?
:::
