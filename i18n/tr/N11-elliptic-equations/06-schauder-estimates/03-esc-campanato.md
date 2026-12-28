---
title: "İntegrallerle Hölder sürekliliği"
source: content/N11-elliptic-equations/06-schauder-estimates/03-esc-campanato.md
source_hash: "09f43297"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Salınım integrali

Bir zayıf çözüm değerlerle değil integrallerle gelir. Bu yüzden Hölder sürekliliğini integrallerde görmek isteriz. Ölçüsü pozitif olan sınırlı ölçülebilir bir $E$ kümesi ve değerleri $\mathbb{R}$'de ya da $\mathbb{R}^m$'de olan $g \in L^2(E)$ için $g_E$, $g$'nin $E$ üzerindeki ortalaması olsun ve $J(g, E)$ şöyle tanımlansın:
$$ J(g, E) = \int_E |g - g_E|^2 \, dx . $$ {#eq:esc-oscillation}
$J(g, E)$'ye *salınım integrali* deriz. Üç kural onu kullanmayı kolaylaştırır:
$$ \begin{gathered} J(g, E) = \min_m \int_E |g - m|^2 \, dx , \qquad J(g, E) \le J(g, E') \ \text{\ şunun için: } E \subset E' , \\ J(g + h, E) \le 2 J(g, E) + 2 J(h, E) . \end{gathered} $$ {#eq:esc-oscillation-rules}
Minimum, $m$ sabitleri üzerindendir. Birinci kural, $\int_E |g - m|^2 \, dx = J(g, E) + |E| \, |g_E - m|^2$ olduğundan geçerlidir. İkincisi, daha küçük küme üzerinde $m = g_{E'}$ alırsak çıkar. Üçüncüsü $|p + q|^2 \le 2|p|^2 + 2|q|^2$'dir.

$g$, $M$ yarı normuyla Hölder sürekliyse $B_r(x)$ üzerinde $|g - g(x)| \le M r^\gamma$'dır ve birinci kural $J(g, B_r(x)) \le \omega_n M^2 r^{n + 2\gamma}$ verir. Şaşırtıcı olan, karşıtıdır. @fig:esc-campanato iki farklı üssü olan bir fonksiyon için $J$'yi gösteriyor.

::: figure fig:esc-campanato {fig=n11-esc-campanato width=0.95}
Bir fonksiyon ve onun iki noktadaki salınımı. (a) $u(x) = |x|^{1/2} + \frac12 |x - 1|$ fonksiyonu ve $0$'ın çevresindeki üç aralık üzerindeki ortalama değerleri. (b) Logaritmik ölçeklerde, $r$'ye karşı $J(u, B_r(x)) / |B_r|$'nin kökü; $x = 0$ için eğim $\frac12$, $x = 1$ için eğim $1$'dir.
:::

::: theorem thm:esc-campanato (Campanato karakterizasyonu)
$U \subset \mathbb{R}^n$ açık ve $0 < \gamma \le 1$ olsun. $V \subset U$, $R_0 > 0$ ve $\kappa > 0$ öyle olsun ki $U_r(x) = U \cap B_r(x)$ kümeleri, $x \in V$ ve $0 < r \le R_0$ için $|U_r(x)| \ge \kappa r^n$'yi sağlasın. $u \in L^2(U)$ ve $M \ge 0$ şunu sağlasın:
$$ J(u, U_r(x)) \le M^2 \, r^{n + 2\gamma} \qquad \text{şunların hepsi için: } x \in V , \ 0 < r \le R_0 . $$ {#eq:esc-campanato}
O zaman $u$, $V$'de hemen her yerde, yine $u$ dediğimiz sürekli bir fonksiyonla uyuşur ve
$$ |u(x) - u(y)| \le C M |x - y|^\gamma \ \text{\ şunlar için: } x, y \in V, \ |x - y| \le \tfrac12 R_0 , \qquad \sup_V |u| \le C \big( R_0^{-n/2} \lVert u \rVert_{L^2(U)} + R_0^\gamma M \big) . $$ {#eq:esc-campanato-result}
$C$ sabiti yalnızca $n$, $\gamma$ ve $\kappa$'ya bağlıdır.
:::

Buna Hölder sürekliliğinin **Campanato karakterizasyonu** (Campanato's characterization) deriz. $\kappa$ üzerindeki koşul, her sınırlı dışbükey küme için $V = U$ ile sağlanır. $d$ kümenin çapı ve $r \le d$ ise $U$, $\{ x + \frac rd (y - x) : y \in U \}$ kümesini içerir; bu küme $B_r(x)$'in içindedir ve ölçüsü $\frac{r^n}{d^n} |U|$'dur. Demek ki bütün $r \le d$ için $\kappa = |U| / d^n$'dir. Bir yuvar için bu $2^{-n} \omega_n$, bir yarım yuvar için $2^{-n-1} \omega_n$'dir.

::: proof
$u$'nun $U_r(x)$ üzerindeki ortalaması için $u_r(x)$ yazın.

*Yarıya indirilen yuvarlar üzerindeki ortalamalar.* $x \in V$ ve $0 < r \le R_0$ olsun. $U_{r/2}(x)$ üzerinde $|u_r(x) - u_{r/2}(x)|^2 \le 2 |u - u_r(x)|^2 + 2 |u - u_{r/2}(x)|^2$'dir. Ölçüsü en az $\kappa (r/2)^n$ olan $U_{r/2}(x)$ üzerinde integral alın ve @eq:esc-campanato eşitsizliğini kullanın:
$$ |u_r(x) - u_{r/2}(x)| \le C M r^\gamma . $$
$r$'nin yerine $r 2^{-k}$ koyun. $k \ge 0$ üzerinden toplam, oranı $2^{-\gamma}$ olan bir geometrik seridir. Demek ki $\bar u(x) = \lim_k u_{r 2^{-k}}(x)$ vardır ve bütün $0 < r \le R_0$ için $|u_r(x) - \bar u(x)| \le C M r^\gamma$'dır. Aynı hesap, $\frac r2$'nin yerine herhangi bir $\rho \in [\frac r2, r]$ ile, $|u_r(x) - u_\rho(x)| \le C M r^\gamma$ verir. Başka bir $r'$ başlangıcı için her $r 2^{-k}$'nin, $[r 2^{-k-1}, r 2^{-k}]$'da bir $r' 2^{-j}$ sayısı vardır. Demek ki limit $r$'nin seçimine bağlı değildir. @thm:ldiff-lebesgue-differentiation gereğince hemen her $x \in V$ için limit $u(x)$'tir.

*İki nokta.* $x, y \in V$ ve $d = |x - y| \le \frac12 R_0$, $d > 0$ olsun. $U_d(x)$ kümesi $U_{2d}(x)$'in ve $U_{2d}(y)$'nin içindedir. $|u_{2d}(x) - u_{2d}(y)|^2 \le 2|u - u_{2d}(x)|^2 + 2|u - u_{2d}(y)|^2$'nin $U_d(x)$ üzerinde integralini alın. Bu, $\kappa d^n \, |u_{2d}(x) - u_{2d}(y)|^2 \le 4 M^2 (2d)^{n + 2\gamma}$ verir. Buradan
$$ |\bar u(x) - \bar u(y)| \le |\bar u(x) - u_{2d}(x)| + |u_{2d}(x) - u_{2d}(y)| + |u_{2d}(y) - \bar u(y)| \le C M d^\gamma . $$

*Supremum.* $|\bar u(x)| \le |u_{R_0}(x)| + C M R_0^\gamma$'dır ve Cauchy-Schwarz eşitsizliği gereğince $|u_{R_0}(x)| \le (\kappa R_0^n)^{-1/2} \lVert u \rVert_{L^2(U)}$'dur.
:::

## İki örnek

::: example ex:esc-power-log (Bir kuvvet ve bir logaritma)
$\mathbb{R}^n$ üzerinde $u = |x|^\gamma$ olsun. $x = ry$ ölçeklemesiyle, $0$'da olması gerektiği gibi, $J(u, B_r) = r^{n + 2\gamma} J(u, B_1)$'dir. $x \ne 0$ ve $r < \frac12 |x|$ için fonksiyon $B_r(x)$ üzerinde pürüzsüzdür ve orada $J$'nin büyüklüğü daha küçük olan $r^{n+2} |x|^{2\gamma - 2}$'dir. $J$'nin üssü noktaya bağlıdır ve teorem en kötüsünü gerektirir.

Şimdi $u = \log |x|$ olsun. $B_r$ üzerinde $\log |ry| = \log r + \log |y|$'dir ve bir sabit hesaba girmez. Demek ki $J(u, B_r) = r^n J(u, B_1)$'dir: bu, $\gamma = 0$ ile @eq:esc-campanato koşuludur. Öteki noktaların çevresinde de, noktaya bağlı olmayan bir sabitle, sağlanır (@chk:esc-campanato). Ama $\log |x|$ sınırlı değildir. Demek ki teorem $\gamma = 0$ için yanlıştır. İspatta $\sum 2^{-k\gamma}$ serisi ıraksar. Logaritma yine ölçeğin ucunda durur.
:::

$\gamma = 0$ için olan koşulu sağlayan fonksiyonlar harmonik analizde önemlidir ve N13 onları inceler. Bu bölüm için bir uyarıdırlar.

Koşul, $u$'nun sıfır ölçülü kümeler üzerinde değiştirilmesinden ve $L^2$ limitlerinden etkilenmez. Ne bir türev ne de bir noktada bir değer ister. Bu nedenle eliptik denklemlerin çözümlerinin Hölder sürekliliğinin ispatlarının çoğu, Bölüm 12'nin sistemler için olanları da, @thm:esc-campanato ile biter.

::: check chk:esc-campanato
1. Doğrusal bir $u = p \cdot x$ fonksiyonu için $J(u, B_r)$'yi hesaplayın ve üssünü bulun.
2. $y$ ve $r$'ye bağlı olmayan bir $C$ ile $J(\log |x|, B_r(y)) \le C r^n$ olduğunu gösterin. $r < \frac12 |y|$ ve $r \ge \frac12 |y|$ durumlarını ayrı ayrı ele alın.
3. Bir $\gamma > 1$ ile $\mathbb{R}^n$'deki bütün yuvarlar için $J(u, B_r(x)) \le M^2 r^{n+2\gamma}$ olsun. $u$ nedir?
4. $\kappa$ üzerindeki koşul neden gereklidir? Bir sivri noktanın ucuna bakın.
:::
