---
title: Güçlü teklik
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/04-chba-strong.md
source_hash: "5ac5e4d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hata ne kadar hızlı büyür

Teklik, $V$ içindeki her $q \ne p$'nin $p$ en iyi yaklaşımından daha kötü olduğunu söyler. Ne kadar daha kötü? Bir Öklid uzayında uzaklığın karesi $|p - q|^2$ gibi büyür, dolayısıyla en iyi noktanın yakınında uzaklığın kendisi yavaş büyür. Maksimum normu ve Haar uzayları için ise hemen, en az $\lVert p - q \rVert$'nin bir katı gibi büyür. Bu özelliğe **güçlü teklik** (strong uniqueness) denir.

::: theorem thm:chba-strong (Güçlü teklik) {lean="none: Mathlib has no theorem on best uniform approximation; the proof comes with the Lean file of the volume"}
$V \subseteq C(K)$ bir Haar uzayı, $f \in C(K)$ ve $p$ onun $V$ içindeki en iyi yaklaşımı olsun. O zaman $f$'ye bağlı olan ve şunu sağlayan bir $\gamma > 0$ sayısı vardır:
$$ \lVert f - q \rVert \ge \lVert f - p \rVert + \gamma \, \lVert p - q \rVert \qquad \text{şunların hepsi için: } q \in V . $$ {#eq:chba-strong}
:::

::: proof
$f \in V$ ise $p = f$'dir ve $\gamma = 1$ uygundur. $f \notin V$, $e = f - p$ ve $d = \lVert e \rVert$ olsun ve $n$, $V$'nin boyutu olsun. @prop:chba-certificate gereğince $|e(x_i)| = d$ olan $n + 1$ tane $x_i$ noktası ve $\lambda_i > 0$ sayıları vardır, öyle ki $\sigma_i = \operatorname{sgn} e(x_i)$ ile
$$ \sum_{i=0}^n \lambda_i \, \sigma_i \, v(x_i) = 0 \qquad \text{şunların hepsi için: } v \in V . $$
$v \in V$ için $M(v) = \max_i \sigma_i v(x_i)$ olsun. $M(v) \le 0$ ise toplamın bütün terimleri en çok 0'dır, dolayısıyla hepsi 0'dır. O zaman $v$'nin $n + 1$ sıfırı vardır ve $v = 0$'dır. Demek ki $v \ne 0$ için $M(v) > 0$'dır. $M$ fonksiyonu süreklidir ve $\{ v \in V : \lVert v \rVert = 1 \}$ birim küresi kompakttır (@cor:nsp-finite-dim). $\gamma > 0$, $M$'nin bu küre üzerindeki en küçük değeri olsun. $t \ge 0$ için $M(tv) = t M(v)$ olduğundan, her $v \in V$ için $M(v) \ge \gamma \lVert v \rVert$'dir. $q \in V$ ve her $i$ için
$$ \lVert f - q \rVert \ge \sigma_i \, (f - q)(x_i) = \sigma_i \, e(x_i) + \sigma_i \, (p - q)(x_i) = d + \sigma_i \, (p - q)(x_i) . $$
En büyük sağ tarafı alırız. Bu, $d + M(p - q) \ge d + \gamma \lVert p - q \rVert$'dir.
:::

::: example ex:chba-gamma ($x^2$ ve doğrular için $\gamma$ sayısı)
$[-1, 1]$ üzerinde $x^2$ için en iyi doğru $p = \frac12$'dir; hatası $x^2 - \frac12$, alternasyonu $-1$, $0$, $1$'dir. $v = \alpha + \beta x$ için $\lVert v \rVert = |\alpha| + |\beta|$ ve
$$ M(v) = \max(\alpha - \beta, \; -\alpha, \; \alpha + \beta) = \max( \alpha + |\beta|, \; -\alpha ) . $$
$\lVert v \rVert = 1$ olsun. $\alpha \ge 0$ ise $M(v) = 1$'dir. $\alpha < 0$ ise $M(v) = \max(1 - 2|\alpha|, |\alpha|)$'dır. Bu, $|\alpha| = \frac13$ için en küçüktür. Demek ki $\gamma = \frac13$'tür. Daha büyük hiçbir sayı uygun değildir. $v = -\frac13 + \frac23 x$ ve küçük $t > 0$ olmak üzere $q = p - tv$ için hata $x^2 - \frac12 + tv$'dir. En büyük değeri $x = 1$'dedir ve $\frac12 + \frac t3$'tür. En küçük değeri $-\frac12 - \frac t3 - \frac{t^2}{9}$'dur. Demek ki $\lVert f - q \rVert = \frac12 + \frac t3 + \frac{t^2}{9}$'dur ve $\frac{\lVert f - q \rVert - \lVert f - p \rVert}{\lVert p - q \rVert}$ oranı $t \to 0$ iken $\frac13$'e yakınsar.
:::

## $f$'nin bir fonksiyonu olarak en iyi yaklaşım

Bir $V$ Haar uzayı için $Pf$, $f$'ye en iyi yaklaşım olsun. $P \colon C(K) \to V$ dönüşümü @thm:chba-haar gereğince iyi tanımlıdır.

::: corollary cor:chba-freud (En iyi yaklaşım fonksiyona sürekli bağlıdır) {lean="none: Mathlib has no theorem on best uniform approximation; the proof comes with the Lean file of the volume"}
$V$ bir Haar uzayı ve $f \in C(K)$ olsun ve $\gamma$, bu $f$ için @thm:chba-strong içindeki gibi bir sayı olsun. O zaman
$$ \lVert Pf - Pg \rVert \le \frac{2}{\gamma} \, \lVert f - g \rVert \qquad \text{şunların hepsi için: } g \in C(K) . $$
:::

::: proof
@eq:chba-strong eşitsizliğini $q = Pg$ için, sonra da $Pg$'nin $g$'ye en az $Pf$ kadar yakın olduğunu kullanırız:
$$ \begin{aligned} \gamma \, \lVert Pf - Pg \rVert &\le \lVert f - Pg \rVert - \lVert f - Pf \rVert \le \lVert f - g \rVert + \lVert g - Pg \rVert - \lVert f - Pf \rVert \\ &\le \lVert f - g \rVert + \lVert g - Pf \rVert - \lVert f - Pf \rVert \le 2 \, \lVert f - g \rVert . \end{aligned} $$
:::

Demek ki $f$'nin değerlerindeki küçük bir hata, örneğin yuvarlamadan gelen bir hata, en iyi yaklaşımı yalnızca biraz değiştirir. Sabit $f$'ye aittir, $g$'ye değil.

::: pitfall pit:chba-nonlinear ($P$ dönüşümü doğrusal değildir)
Bir $f + g$ toplamı için en iyi yaklaşım genel olarak $Pf + Pg$ değildir. $[-1, 1]$ üzerinde, $Pf = \frac12(\max f + \min f)$ olan sabitleri alın. $f = x$ ve $g = x^2$ için $Pf = 0$ ve $Pg = \frac12$'dir. $x + x^2$ fonksiyonunun maksimumu 2, minimumu $-\frac14$'tür, dolayısıyla $P(f + g) = \frac78$'dir. Geriye bir kural kalır: $a \in \mathbb{R}$ ve $v \in V$ için $P(af + v) = a \, Pf + v$'dir.
:::

::: check chk:chba-strong
1. $V \ne \{0\}$ ise hiçbir $\gamma > 1$ sayısının @eq:chba-strong eşitsizliğini her $q \in V$ için sağlayamayacağını gösterin.
2. @ex:chba-many içindeki gibi $V$, $[0, 1]$ üzerinde $x$'in katları ve $f = 1$ olsun. $p = x$ en iyi yaklaşımı için bir $\gamma > 0$ var mıdır?
:::
