---
title: Rasyonel noktalarda digama fonksiyonu
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/05-gmfn-gauss-digamma.md
source_hash: "eebe36dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gauss'un teoremi

$z = \frac12$'de digama fonksiyonunun serisinin değeri $-\gamma - 2 \ln 2$'dir (@ex:gmfn-digamma-values). Gauss, kutup olmayan her rasyonel sayıda $\psi$ için sonlu bir formül bulunduğunu gösterdi. $\psi(z + 1) = \psi(z) + \frac1z$ gereğince $0 < p < q$ için $\psi(\frac pq)$'yu bilmek yeter.

::: theorem thm:gmfn-gauss-digamma (Gauss) {lean="none: Mathlib does not have this theorem"}
$p$ ve $q$, $0 < p < q$ olan tam sayılar olsun. O zaman
$$ \psi \Big( \frac pq \Big) = -\gamma - \ln q - \frac\pi2 \cot \frac{\pi p}{q} + \frac12 \sum_{k=1}^{q-1} \cos \frac{2\pi k p}{q} \, \ln \Big( 2 - 2 \cos \frac{2\pi k}{q} \Big) . $$ {#eq:gmfn-gauss-digamma}
:::

Bu, **Gauss digama teoremi**dir (Gauss's digamma theorem). Plan şöyledir. $\psi(\frac pq) + \gamma$ sayısı bir serinin toplamıdır. Bu serinin içine $y$'nin kuvvetlerini koyarız ve $y < 1$ için onu iki seriye ayırabiliriz. İkisi de logaritma verir: birincisi doğrudan, ikincisi $q$. dereceden birim köklerin yardımıyla. O zaman $y \to 1$ limiti terim terim vardır. Sonunda gerçek kısmı alırız.

::: proof
$\omega = e^{2\pi i/q}$ olsun. $z = \frac pq$ ile @eq:gmfn-digamma-shifted gereğince
$$ \psi \Big( \frac pq \Big) + \gamma = \sum_{n=0}^{\infty} c_n , \qquad c_n = \frac{1}{n + 1} - \frac{q}{qn + p} . $$

*Bir kuvvet serisi.* $0 < y < 1$ için $A(y) = \sum_{n \ge 0} c_n y^{qn + p}$ olsun. Bu, $y^p$ çarpı $x = y^q$'nun bir kuvvet serisidir ve $\sum c_n$ yakınsar. Demek ki Abel teoremi (@thm:abel), $y \to 1^-$ iken $A(y) \to \psi(\frac pq) + \gamma$ verir.

*$y < 1$ için iki parça.* Logaritmanın serisi birinci parça için şunu verir:
$$ \sum_{n=0}^{\infty} \frac{y^{qn + p}}{n + 1} = y^{p - q} \sum_{n=1}^{\infty} \frac{y^{qn}}{n} = -y^{p - q} \ln (1 - y^q) . $$
İkinci parça, $q$ modülüne göre $j \equiv p$ olan bütün $j \ge 1$'ler üzerinden $\sum \frac{q}{j} y^j$'dir. $\sum_{k=0}^{q-1} \omega^{k(j - p)}$ toplamı bu $j$'ler için $q$, ötekiler için 0'dır; dolayısıyla
$$ \sum_{n=0}^{\infty} \frac{q \, y^{qn + p}}{qn + p} = \sum_{j=1}^{\infty} \frac{y^j}{j} \sum_{k=0}^{q-1} \omega^{k(j - p)} = \sum_{k=0}^{q-1} \omega^{-kp} \sum_{j=1}^{\infty} \frac{(\omega^k y)^j}{j} = -\sum_{k=0}^{q-1} \omega^{-kp} \operatorname{Log}(1 - \omega^k y) , $$
Son adım @prop:cps-log-series gereğince geçerlidir. $k$ üzerinden toplam sonludur, dolayısıyla iki toplamın sırasını değiştirebiliriz. $k = 0$ terimini ayrı yazarız:
$$ A(y) = -y^{p - q} \ln (1 - y^q) + \ln (1 - y) + \sum_{k=1}^{q-1} \omega^{-kp} \operatorname{Log}(1 - \omega^k y) . $$

*Limit.* İlk iki terim $-\ln \frac{1 - y^q}{1 - y} + (1 - y^{p - q}) \ln (1 - y^q)$'dur. $y \to 1^-$ iken oran $q$'ya yakınsar. $1 - y^{p - q}$ çarpanı mutlak değerce en çok bir sabit çarpı $1 - y^q$'dur, dolayısıyla ikinci terim 0'a yakınsar. $1 \le k \le q - 1$ için $1 - \omega^k$ sayısının gerçek kısmı pozitiftir ve $\operatorname{Log}$ orada süreklidir. Buna göre
$$ \psi \Big( \frac pq \Big) = -\gamma - \ln q + \sum_{k=1}^{q-1} \omega^{-kp} \operatorname{Log}(1 - \omega^k) . $$ {#eq:gmfn-gauss-complex}

*Gerçek kısım.* $0 < \theta < 2\pi$ için $1 - e^{i\theta} = 2 \sin \frac\theta2 \, e^{i(\theta - \pi)/2}$'dir ve $\frac{\theta - \pi}{2}$, $(-\frac\pi2, \frac\pi2)$ içindedir. Demek ki $\operatorname{Log}(1 - e^{i\theta}) = \ln (2 \sin \frac\theta2) + \frac{i(\theta - \pi)}{2}$'dir. $\theta = \frac{2\pi k}{q}$ ile, @eq:gmfn-gauss-complex içindeki $k$ numaralı terimin gerçek kısmı şudur:
$$ \cos \frac{2\pi k p}{q} \, \ln \Big( 2 \sin \frac{\pi k}{q} \Big) + \sin \frac{2\pi k p}{q} \Big( \frac{\pi k}{q} - \frac\pi2 \Big) . $$
$4 \sin^2 \frac{\pi k}{q} = 2 - 2 \cos \frac{2\pi k}{q}$ olduğundan birinci toplanan, teoremdeki terimdir.

İkinci toplanan için $\rho = \omega^p$ koyun. $0 < p < q$ olduğundan $\rho \ne 1$ ve $\rho^q = 1$'dir. Demek ki $\sum_{k=1}^{q-1} \rho^k = -1$'dir ve
$$ (\rho - 1) \sum_{k=1}^{q-1} k \rho^k = (q - 1) \rho^q - \sum_{k=1}^{q-1} \rho^k = q , \qquad \sum_{k=1}^{q-1} k \rho^k = \frac{q}{\rho - 1} = -\frac q2 - \frac{iq}{2} \cot \frac{\pi p}{q} . $$
Sanal kısımlar $\sum_k \sin \frac{2\pi kp}{q} = 0$ ve $\sum_k k \sin \frac{2\pi kp}{q} = -\frac q2 \cot \frac{\pi p}{q}$'dur. Demek ki ikinci toplananların toplamı $\frac\pi q \cdot \big( -\frac q2 \cot \frac{\pi p}{q} \big) = -\frac\pi2 \cot \frac{\pi p}{q}$'dur.
:::

::: example ex:gmfn-gauss-thirds (Üçte bir ve dörtte bir)
$q = 3$ ve $p = 1$ için $\cos \frac{2\pi}{3}$ ve $\cos \frac{4\pi}{3}$ kosinüslerinin ikisi de $-\frac12$, logaritmaların ikisi de $\ln 3$'tür. Demek ki
$$ \psi \big( \tfrac13 \big) = -\gamma - \ln 3 - \frac{\pi}{2 \sqrt3} - \frac12 \ln 3 = -\gamma - \frac{\pi}{2\sqrt3} - \frac32 \ln 3 = -3.1320337800 . $$
$q = 4$ ve $p = 1$ için kosinüsler $0, -1, 0$'dır ve $k = 2$ için logaritma $\ln 4$'tür. Demek ki
$$ \psi \big( \tfrac14 \big) = -\gamma - \ln 4 - \frac\pi2 - \frac12 \ln 4 = -\gamma - \frac\pi2 - 3 \ln 2 = -4.2274535334 . $$
$q = 7$ ve $p = 2$ için toplamın altı terimi vardır ve bir program $\psi(\frac27) = -3.6855180$ verir.
:::

## Terimleri rasyonel olan seriler

$P$ ve $Q$ polinomlarıyla yakınsak bir $\sum \frac{P(n)}{Q(n)}$ serisi, basit kesirlerin bir toplamıdır. $Q$'nun sıfırları basitse digama fonksiyonu serinin değerini verir.

::: corollary cor:gmfn-rational-series (Rasyonel fonksiyonların toplamları) {lean="none: Mathlib does not have this formula"}
$b_1, \dots, b_r$, birbirinden farklı olan ve $\{0, -1, -2, \dots\}$ içinde olmayan karmaşık sayılar olsun. $c_1, \dots, c_r$, $\sum_i c_i = 0$ olan karmaşık sayılar olsun. O zaman
$$ \sum_{n=0}^{\infty} \sum_{i=1}^{r} \frac{c_i}{n + b_i} = -\sum_{i=1}^{r} c_i \, \psi(b_i) , $$ {#eq:gmfn-rational-series}
ve $n$ üzerinden seri mutlak yakınsar.
:::

::: proof
$\sum_i c_i = 0$ olduğundan $n$ numaralı terim $\sum_i c_i \big( \frac{1}{n + b_i} - \frac{1}{n + 1} \big)$'dir. Her $i$ için $\frac{1}{n + b_i} - \frac{1}{n + 1}$ serisi mutlak yakınsar ve @eq:gmfn-digamma-shifted gereğince toplamı $-(\psi(b_i) + \gamma)$'dır. $c_i$ ile çarpar ve $i$ üzerinden toplarız. $c_i \gamma$ sayılarının toplamı 0'dır.
:::

Bütün $b_i$'ler rasyonelse @thm:gmfn-gauss-digamma toplamı $\pi$ ve logaritmalar içeren sonlu bir ifadeye çevirir. Euler sabiti ortadan kalkar. $Q$'nun daha yüksek mertebeden sıfırları varsa $\frac{1}{(n + b)^{m+1}}$ basit kesirleri, @eq:gmfn-polygamma gereğince, [[polygamma-function|poligama fonksiyonları]]nın değerlerini verir.

::: example ex:gmfn-rational-series (İki seri)
1. Basit kesirler $\frac{1}{(3n + 1)(3n + 2)} = \frac13 \big( \frac{1}{n + 1/3} - \frac{1}{n + 2/3} \big)$'tür. @eq:gmfn-digamma-reflection yansıma formülü şunu verir:
$$ \sum_{n=0}^{\infty} \frac{1}{(3n + 1)(3n + 2)} = \frac{\psi(\frac23) - \psi(\frac13)}{3} = \frac\pi3 \cot \frac\pi3 = \frac{\pi}{3\sqrt3} = 0.6045997881 . $$
2. Çift katlı bir sıfır için $\frac{1}{(n + 1)^2 (2n + 1)} = \frac{2}{n + 1/2} - \frac{2}{n + 1} - \frac{1}{(n + 1)^2}$ buluruz. Demek ki
$$ \sum_{n=0}^{\infty} \frac{1}{(n + 1)^2 (2n + 1)} = 2 \big( \psi(1) - \psi(\tfrac12) \big) - \psi'(1) = 4 \ln 2 - \frac{\pi^2}{6} = 1.1276547 . $$
:::

::: check chk:gmfn-gauss-digamma
1. $\psi(\frac34)$'ü $\psi(\frac14)$'ten, teoremi kullanmadan hesaplayın.
2. $q = 2$ ve $p = 1$ için @eq:gmfn-gauss-digamma eşitliğini kontrol edin.
3. $\sum_{n \ge 0} \frac{1}{n + 1/3}$, @cor:gmfn-rational-series ile hesaplanabilir mi?
:::
