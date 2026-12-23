---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/09-janson/exercises.md
source_hash: "b60052f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:jsn-triangle-sums {level=1}
$G(10, 0.2)$'nin üçgenleri için $\mu$ ve $\Delta$'yı hesaplayın. @thm:jsn-extended teoreminin uygulanıp uygulanmadığına karar verin ve hiç üçgen bulunmaması olasılığı üzerine @sec:jsn-janson kısmının verdiği en iyi sınırı bulun.
:::

::: exercise exr:jsn-harris-20 {level=1}
$G(20, 0.1)$ için, hiç üçgen bulunmaması olasılığı üzerine Harris'in @eq:jsn-harris alt sınırını kesin çarpımla ve Janson'ın üst sınırını hesaplayın.
:::

::: exercise exr:jsn-k0-1000 {level=1}
$n = 1000$ için $k_0$'ı bir programla ya da hesap makinesiyle bulun. Sonra @eq:jsn-clique-tail eşitsizliğinin sağ tarafını $n = 1000$ için hesaplayın. Bu ne söyler?
:::

::: exercise exr:jsn-k4-pairs {level=1}
@ex:jsn-k4 örneğinde, sabit bir $4$-kümeyle $2$ ya da $3$ ortak köşesi olan $4$-kümelerin $6 \binom{n-4}{2}$ ve $4(n - 4)$ sayılarını ve $11$ ile $9$ üslerini açıklayın.
:::

::: exercise exr:jsn-c4 {level=2}
$p > 0$ ve $p \, n^{2/3} \to 0$ olsun. $G(n, p)$'nin hiç $4$-döngü içermemesi olasılığının $\exp\big( -(1 + o(1)) \, 3 \binom{n}{4} p^4 \big)$ olduğunu gösterin.
:::

::: exercise exr:jsn-alpha-p {level=2}
$0 < p < 1$ sabit ve $b = 1/(1 - p)$ olsun. Yüksek olasılıkla $\alpha(G(n, p)) < 2 \log_b n + 1$ olduğunu gösterin.
:::

::: exercise exr:jsn-colorings {level=2}
$\varepsilon > 0$ ve $k \le (1 - \varepsilon) \, n / (2 \log_2 n)$ olsun. $G(n, 1/2)$'nin uygun $V \to [k]$ boyamalarının beklenen sayısını sınırlayın ve @thm:jsn-chromatic teoreminin alt sınırını @cor:jsn-independence-number sonucunu kullanmadan çıkarın.
:::

::: exercise exr:jsn-degree-one {level=2}
$c$ bir gerçek sabit ve $p = (\ln n + \ln \ln n + c)/n$ olsun. @thm:jsn-brun ile, $G(n, p)$'nin derecesi $1$ olan köşelerinin sayısının dağılımda, beklenen değeri $e^{-c}$ olan Poisson dağılımına yakınsadığını gösterin.
:::

::: exercise exr:jsn-fixed-points {level=2}
$X_n$, $[n]$'nin düzgün dağılımlı rastgele bir permütasyonunun sabit noktalarının sayısı olsun. $S_r$'yi kesin olarak hesaplayın ve @thm:jsn-brun teoreminden, $X_n$'nin dağılımda, beklenen değeri $1$ olan Poisson dağılımına yakınsadığını çıkarın.
:::

::: exercise exr:jsn-four-term {level=2}
$p > 0$ ve $p \, n^{1/3} \to 0$ olsun. @sec:jsn-arithmetic kısmındaki $R \subseteq [n]$ rastgele kümesinin $4$ terimli hiçbir dizi içermemesi olasılığının $\exp\big( -(1 + o(1)) \, n^2 p^4 / 6 \big)$ olduğunu gösterin.
:::

::: exercise exr:jsn-compute {level=2 compute=true}
$n = 100$ ve $p = 0.003, 0.006, \dots, 0.030$ için, $G(n, p)$'nin hiç üçgen içermemesi olasılığını sabit bir tohumla $20\,000$ örnekten kestirin. Her kestirimi, standart hatası ve @alg:jsn-bounds sınırlarıyla birlikte yazdırın.
:::

::: exercise exr:jsn-lean {level=2 lean=true}
Bir çizgenin klik sayısının en çok kromatik sayısı kadar olduğunu, Mathlib ile Lean'de, `SimpleGraph.cliqueNum` ve `SimpleGraph.chromaticNumber` kullanarak ifade edin ve ispatlayın. `SimpleGraph.cliqueNum_le_chromaticNumber` kullanın.
:::

::: exercise exr:jsn-lower-tail {level=3}
@def:jsn-setting ortamında $X$, $A_i$ olaylarından gerçekleşenlerin sayısı olsun; $\mu > 0$ ve $0 \le t \le 1$ olsun. Şunu ispatlayın:
$$ \mathbb{P}\big( X \le (1 - t) \mu \big) \le \exp\Big( -\frac{t^2 \mu^2}{2 (\mu + \Delta)} \Big) . $$
:::

::: exercise exr:jsn-k4-extended {level=3}
$\mathbb{P}(G(n, p) \text{ hiç } K_4 \text{ içermez}) \le e^{-c n^2 p}$ eşitsizliğini bütün büyük $n$'ler ve $n^{-2/5} \le p \le 1$ için sağlayan bir $c > 0$ sabitinin var olduğunu gösterin. $p \le 1/2$ için üssün $n^2 p$ mertebesinin doğru olduğunu gösterin.
:::

::: exercise exr:jsn-clique-p {level=3}
$0 < p < 1$ sabit, $f(k) = \binom{n}{k} p^{\binom{k}{2}}$ ve $k_0$, $f(k) \ge 1$ olan en büyük $k$ olsun. $\mathbb{P}(\omega(G(n, p)) < k_0 - 3) \le e^{-n^{2 - o(1)}}$ olduğunu gösterin.
:::

::: exercise exr:jsn-chromatic-p {level=3}
$0 < p < 1$ sabit ve $b = 1/(1 - p)$ olsun. Yüksek olasılıkla $\chi(G(n, p)) = (1 + o(1)) \, n / (2 \log_b n)$ olduğunu gösterin.
:::

::: exercise exr:jsn-bollobas {level=4 source=bollobas1988}
Bollobás'ın makalesini okuyun. $k = k_0 - 4$ olsun ve $Y$, $G(n, 1/2)$ içinde $k$ büyüklüğünde olan ve herhangi ikisinin en çok bir ortak köşesi bulunan kliklerin en büyük sayısı olsun. $\mathbb{E} Y \ge n^{2 - o(1)}$ olduğunu ispatlayın ve @cor:expo-graph-lipschitz sonucundan $\mathbb{P}(\omega(G(n, 1/2)) < k) \le e^{-n^{2 - o(1)}}$ olduğunu çıkarın.
:::

::: exercise exr:jsn-laplace {level=4 source=jansonluczakrucinski2000}
Janson, Łuczak ve Ruciński'nin kitabının Bölüm 2'sini okuyun. $\mu > 0$ ve $\Psi(s) = \mathbb{E} e^{-sX}$ fonksiyonuyla $\mathbb{P}(X = 0) \le e^{-\mu^2/(\mu + \Delta)}$ olduğunu ispatlayın: $-(\ln \Psi)'(s)$'yi @thm:corr-harris ile alttan sınırlayın, integralini alın ve $s \to \infty$ yapın. Bu sınırdan @eq:jsn-combined eşitsizliğini çıkarın.
:::
