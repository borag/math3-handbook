---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/exercises.md
source_hash: "af3b778a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anzf-zeta-half {level=2}
@eq:gz-eta gereğince $S = \sum_{n \ge 1} (-1)^{n + 1} n^{-1/2}$ sayısı $(1 - \sqrt2) \, \zeta(\frac12)$'dir. $j \ge 0$ için $a_j = (10 + j)^{-1/2}$ koyun ve $\Delta a_j = a_j - a_{j + 1}$, $\Delta^2 a_j = \Delta a_j - \Delta a_{j + 1}$ vb. olsun. Bütün bu farklar pozitiftir ve $j$'ye göre azalır.

1. $a_0 - a_1 + a_2 - \cdots = \frac12 a_0 + \frac12 (\Delta a_0 - \Delta a_1 + \Delta a_2 - \cdots)$ olduğunu gösterin.
2. Bunu dört kez kullanın. Sonra $n \le 14$ olan terimlerden, hatası için bir sınırla, $S$'yi bulun.
3. $2 \cdot 10^{-5}$'in altında bir hatayla $\zeta(\frac12)$'yi bulun.
:::

::: exercise exr:anzf-factor-line {level=1}
Bütün gerçek $t$'ler için $|X(\frac12 + it)| = 1$ olduğunu gösterin. @eq:anzf-factor-symmetric formülünü kullanın.
:::

::: exercise exr:anzf-minus-one-line {level=1}
Öyle iki pozitif $c$ ve $C$ sayısı bulun ki her $\varepsilon > 0$ ve büyük bütün $t$'ler için $|\zeta(-1 + it)|$'nin $t^{3/2}$'ye oranı $c - \varepsilon$ ile $C + \varepsilon$ arasında olsun.
:::

::: exercise exr:anzf-negative-odd {level=1}
$k \ge 1$ olsun. $s = 1 - 2k$'de $N = 1$ ve $K = k$ ile @thm:anzf-zeta-em teoremini kullanın. Kalan neden $0$'dır? $\zeta(1 - 2k)$'nin değerini çıkarın ve @prop:gz-zeta-bernoulli ile karşılaştırın.
:::

::: exercise exr:anzf-trivial-zeros {level=2}
$\zeta$'nın kritik şeridin dışındaki sıfırları hakkında bildiklerinizi unutun. Yalnızca @eq:anzf-log-derivative formülünü ve $\frac{\Gamma'}{\Gamma}$'nın kutuplarını kullanarak $\zeta$'nın şeridin dışındaki bütün sıfırlarını, mertebeleriyle birlikte bulun.
:::

::: exercise exr:anzf-theta-half {level=2}
$t > 0$ için $\theta_2(t) = \sum_{n \in \mathbb{Z}} e^{-\pi (n + 1/2)^2 t}$ olsun.

1. $\theta_2(\frac1t)$'yi, $\sqrt t$ çarpı $n$ üzerinden gerçek terimli bir toplam olarak yazın.
2. $\theta(\frac t4) = \theta(t) + \theta_2(t)$ olduğunu gösterin.
3. $t \to 0$ iken $\sqrt t \, \theta_2(t)$'nin limitini bulun.
:::

::: exercise exr:anzf-pl-strip {level=2}
$f(s) = \exp(-i \exp(\pi i s))$ olsun.

1. $|f(\sigma + it)|$'yi bulun.
2. Hangi $k$ tam sayıları için $f$, $\sigma = k$ ve $\sigma = k + 1$ doğrularının ikisinde de $1$ ile sınırlıdır, ama aralarındaki şeritte sınırlı değildir?
3. Bu şeritler için @thm:anzf-phragmen-lindelof teoreminin hangi varsayımı sağlanmaz?
:::

::: exercise exr:anzf-no-zero-six {level=2}
$\zeta$'nın $|\gamma_\rho| \le 6$ olan aşikâr olmayan bir sıfırı bulunmadığını bilgisayar olmadan ispatlayın. Yalnızca @eq:anzf-b-sum, @eq:anzf-b-value ve @prop:anzf-zeros sonuçlarını kullanın.
:::

::: exercise exr:anzf-b-value {level=2}
$s = 0$'da @eq:anzf-log-derivative formülünden ve @prop:anzf-zeta-prime-zero içindeki değerlerden $B$'yi bulun. $\Gamma'(1) = -\gamma$ eşitliğini kullanabilirsiniz.
:::

::: exercise exr:anzf-divergent {level=2}
$\sum_\rho \frac{1}{|\rho|}$'nun ıraksadığını gösterin. ($\xi(\sigma)$'nın büyümesini, $\sum \frac{1}{|\rho|}$ toplamı yakınsak olan bir çarpımın büyümesiyle karşılaştırın.)
:::

::: exercise exr:anzf-unbounded {level=3}
$\zeta(\frac12 + it)$'nin $t \ge 1$ için sınırlı olmadığını gösterin.

1. $\sigma > 1$ ve $S = \sup_{t \ge 1} |\zeta(\sigma + it)|$ olsun. $k \ge 1$ için @prop:anzf-mean-dirichlet önermesini $\zeta(s)^k$'ye uygulayın ve $k \to \infty$ alarak $S = \zeta(\sigma)$ olduğunu gösterin.
2. $\zeta(\frac12 + it)$'nin $t \ge 1$ için sınırlı olduğunu varsayın. Bir yarım şeritte @thm:anzf-phragmen-lindelof teoremini kullanın ve bir çelişki bulun.
:::

::: exercise exr:anzf-three-lines {level=3}
$f$, $a \le \sigma \le b$ için sürekli ve sınırlı, içeride holomorf olsun. $M(\sigma)$, $\sigma$'dan geçen düşey doğru üzerinde $|f|$'nin supremumu olsun. Hadamard'ın üç doğru teoremini ispatlayın: $a < \sigma < b$ için $M(\sigma)^{b - a} \le M(a)^{b - \sigma} M(b)^{\sigma - a}$'dır.
:::

::: exercise exr:anzf-xi-derivative {level=3}
$\xi'$'nün bütün sıfırlarının $0 < \sigma < 1$ açık şeridinde olduğunu gösterin.
:::

::: exercise exr:anzf-fourth-moment {level=3}
$\sigma > 1$ olsun. $|\zeta(\sigma + it)|^4$'ün $1 \le t \le T$ üzerinden ortalamasının $T \to \infty$ iken $\frac{\zeta(2\sigma)^4}{\zeta(4\sigma)}$'ya yakınsadığını gösterin.
:::

::: exercise exr:anzf-riemann-memoir {level=4 source=riemann1859}
Riemann'ın yazısını özgün dilinde veya Edwards'ın kitabındaki çevirisinden okuyun. $\zeta$, $\xi$ ve asalların sayısı hakkındaki ifadelerini listeleyin. Her biri için, Riemann'ın onu ispatlayıp ispatlamadığını, bu bölümün mü yoksa N5'in mi ispatladığını ve geri kalanın nerede ispatlandığını söyleyin.
:::

::: exercise exr:anzf-siegel {level=4 source=siegel1932}
Siegel'in Riemann'ın notları üzerine yazısını veya Edwards'ın kitabının Bölüm 7'sini okuyun.

1. Siegel notlardan $\zeta(s)$ için hangi iki formülü alır?
2. Kritik doğru üzerinde $m = \lfloor \sqrt{t/2\pi} \rfloor$ ile $\zeta(s) = \sum_{n \le m} n^{-s} + X(s) \sum_{n \le m} n^{s - 1} + r(s)$ olduğunu varsayın. Bunun, mutlak değeri $|r(s)|$ olan bir hatayla, @eq:anzf-riemann-siegel formülündeki toplamı verdiğini gösterin.
:::

::: exercise exr:anzf-compute {level=2 compute=true}
$\zeta(\frac12 + 1000i)$'yi, yuvarlama dışında $5 \cdot 10^{-11}$'in altında olduğu ispatlanmış bir hatayla hesaplayın. $K = 5$, $10$ ve $20$ için, @eq:anzf-em-bound formülünün bunu ispatladığı en küçük $N$'yi bulun. Üç seçimden hangisi en az işi gerektirir?
:::

::: exercise exr:anzf-lean {level=2 lean=true}
Mathlib'de `riemannZeta_eq_zero_iff_of_re_nonpos` teoremi vardır: $\operatorname{Re} s \le 0$ için $\zeta(s) = 0$ olması tam olarak, bir $n$ doğal sayısı için $s = -2(n + 1)$ olduğunda gerçekleşir.

1. Gerçek kısmı en çok $0$ olan sıfırların kümesinin $-2(n + 1)$ sayılarının kümesi olduğunu Lean'de ifade edin ve ispatlayın.
2. Öteki her sıfır için $0 < \operatorname{Re} s < 1$ olduğunu Lean'de gösterin. Kütüphanede `riemannZeta_ne_zero_of_one_le_re` de vardır.
:::

## Konuşalım

- Fonksiyonel denklemin $\zeta$'nın büyüklüğünü neden $\sigma = -1$'de verip $\sigma = \frac12$'de vermediğini bir arkadaşınıza açıklayın.
- @prop:anzf-no-low-zero ispatını on madenî para ve bir keseyle öğretin. Paralar nedir ve kese neden iki büyük para daha alamaz?
- Proje: $Z(t)$'yi $t = 1000$'e kadar hesaplayın ve $|Z(t)|$'nin kendisinden önceki bütün değerlerden büyük olan her değerini kaydedin. Rekorları $t^{1/4}$ ve $\log t$ ile karşılaştırın ve bu noktalarda $n = 2, 3, 5$ için $n^{-it}$'ye bakın.
