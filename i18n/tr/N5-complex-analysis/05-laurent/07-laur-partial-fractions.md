---
title: Basit kesirler
source: content/N5-complex-analysis/05-laurent/07-laur-partial-fractions.md
source_hash: "2ab1b103"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, rasyonel fonksiyonların integralini basit kesirlerle aldı (@thm:partial-fractions). @thm:laur-rational teoreminin ispatı, o teoremin karmaşık biçimini verir ve katsayıların nasıl bulunacağını da söyler.

## Ayrışım

::: corollary cor:laur-partial-fractions (Basit kesirler) {lean="none: Mathlib has only the algebraic form for coprime factors; the step to the principal parts at the zeros is long"}
$P$ ve $Q$, ortak sıfırı olmayan polinomlar olsun ve $Q$ sabit olmasın. $a_1, \dots, a_k$, $Q$'nun birbirinden farklı bütün sıfırları olsun ve mertebeleri $m_1, \dots, m_k$ olsun. O zaman şu eşitliği sağlayan bir $S$ polinomu ve $A_{jn}$ sayıları vardır:
$$ \frac{P(z)}{Q(z)} = S(z) + \sum_{j = 1}^{k} \sum_{n = 1}^{m_j} \frac{A_{jn}}{(z - a_j)^n} . $$ {#eq:laur-partial-fractions}
Burada $S$, $P$'nin $Q$'ya bölünmesindeki bölümdür ve $\sum_n A_{jn} (z - a_j)^{-n}$, $P/Q$'nun $a_j$ noktasındaki esas kısmıdır. Ayrışım tektir.
:::

::: proof
$f = P/Q$ olsun. $P(a_j) \ne 0$ olduğundan @eq:laur-quotient, $f$'nin $a_j$ noktasında mertebesi $m_j$ olan bir kutbu olduğunu gösterir. Böylece $f$, $\hat{\mathbb{C}}$ üzerinde meromorftur ve @thm:laur-rational, belirtilen biçimdeki $P_j$ esas kısımlarıyla $f = c + P_\infty + \sum_j P_j$ verir. Kalanlı bölme yapın: $P = SQ + T$, $\deg T < \deg Q$. O zaman
$$ c + P_\infty(z) - S(z) = \frac{T(z)}{Q(z)} - \sum_j P_j(z) . $$
Sol taraf bir polinomdur ve sağ taraf $z \to \infty$ iken $0$'a yakınsar. Bu yüzden iki taraf da $0$'dır ve $c + P_\infty = S$ olur. Teklik, esas kısımlar ve $S$, @prop:laur-uniqueness gereğince $f$ tarafından belirlendiği için geçerlidir.
:::

## Katsayıları bulmak

$a$, $f$'nin mertebesi $m$ olan bir kutbu olsun ve $g(z) = (z - a)^m f(z)$ alın. @thm:laur-pole-order gereğince $g$, $a$ yakınında holomorftur. $g$'nin Taylor katsayıları, $f$'nin Laurent katsayılarının $m$ kadar kaydırılmış hâlidir. Böylece
$$ A_n = c_{-n} = \frac{g^{(m - n)}(a)}{(m - n)!} \qquad (1 \le n \le m) . $$ {#eq:laur-pf-coefficients}
Basit bir kutup için bu, @eq:laur-simple-pole gereğince $A_1 = g(a) = P(a)/Q'(a)$ olur.

::: example ex:laur-partial-fractions (Çift katlı bir kutup)
$f(z) = \frac{1}{(z - 1)^2 (z + 1)}$ olsun. $-1$ noktasında kutup basittir ve $A = 1/(-2)^2 = \frac14$ bulunur. $1$ noktasında kutup çift katlıdır ve $g(z) = 1/(z + 1)$ için $g(1) = \frac12$ ve $g'(1) = -\frac14$ olur. Böylece
$$ \frac{1}{(z - 1)^2 (z + 1)} = \frac{1/4}{z + 1} - \frac{1/4}{z - 1} + \frac{1/2}{(z - 1)^2} . $$
$z = 0$ için iki taraf da $1$'dir.
:::

@fig:laur-partial-fractions, @ex:laur-partial-fractions örneğindeki fonksiyonu ve onun iki esas kısmını gerçek sayı doğrusu üzerinde gösterir. Her kutbun yakınında fonksiyonla o kutuptaki esas kısım, sınırlı bir farkla aynı grafiğe sahiptir.

::: figure fig:laur-partial-fractions {fig=n5-laur-partial-fractions width=0.6}
$-3 \le x \le 3$ aralığında $f(x) = 1/((x - 1)^2 (x + 1))$ fonksiyonu (düz çizgi), $-1$ noktasındaki esas kısmı $\frac{1}{4(x + 1)}$ (kesik çizgi) ve $1$ noktasındaki esas kısmı $-\frac{1}{4(x - 1)} + \frac{1}{2(x - 1)^2}$ (noktalı çizgi). Fonksiyon, iki esas kısmın toplamıdır ve polinom kısmı $S$, $0$'dır.
:::

::: example ex:laur-roots-of-unity (Birim köklerdeki kutuplar)
$n \ge 1$ olsun ve $\omega = e^{2\pi i/n}$ alın. $1/(z^n - 1)$ fonksiyonunun $\omega^k$, $0 \le k < n$ noktalarında basit kutupları vardır. @eq:laur-simple-pole gereğince $\omega^k$ noktasındaki katsayı, $\omega^{kn} = 1$ olduğundan $1/(n \omega^{k(n - 1)}) = \omega^k/n$ olur. Böylece
$$ \frac{1}{z^n - 1} = \frac{1}{n} \sum_{k = 0}^{n - 1} \frac{\omega^k}{z - \omega^k} . $$
:::

## Gerçek katsayılar

$P$ ve $Q$ gerçek katsayılı olsun. O zaman $\overline{f(\bar z)} = f(z)$ olur. Bu yüzden gerçek olmayan kutuplar $a$ ve $\bar a$ çiftleri hâlinde gelir ve $\bar a$ noktasındaki esas kısım, $a$ noktasındaki esas kısmın eşleniğidir. Katsayısı $A$ olan basit bir $a$ kutbu için terim çifti şunu verir:
$$ \frac{A}{z - a} + \frac{\bar A}{z - \bar a} = \frac{2 \operatorname{Re}(A) \, z - 2 \operatorname{Re}(A \bar a)}{z^2 - 2 \operatorname{Re}(a) \, z + |a|^2} . $$
Gerçek $x$ için bu, @eq:tech-partial-fractions eşitliğindeki, indirgenemez ikinci dereceden bir polinomlu $(Bx + C)/(x^2 + px + q)$ terimidir. Örneğin $1/(x^2 + 1) = \frac{-i/2}{x - i} + \frac{i/2}{x + i}$ olur ve çiftin toplamı yeniden $1/(x^2 + 1)$ olur. Karmaşık biçim ikinci dereceden çarpanlar gerektirmez ve katsayıları, doğrusal denklem sistemi çözmeden @eq:laur-pf-coefficients ile bulunur.

::: check chk:laur-partial-fractions
1. $\frac{z^3}{z^2 - 1}$ ifadesini bir polinom artı esas kısımlar olarak yazın.
2. $\frac{1}{z^2 (z - 2)}$ ifadesinin basit kesirlerini bulun.
3. @ex:laur-roots-of-unity örneğinden, iki tarafın $z \to \infty$ iken davranışını karşılaştırarak $n \ge 2$ için $\sum_{k=0}^{n-1} \omega^k = 0$ olduğunu gösterin.
:::
