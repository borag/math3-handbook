---
title: Yoğunlaşmanın başarısız olduğu yerler
source: content/P8-high-dimensional-probability/03-concentration/08-cms-limits.md
source_hash: "784bab71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teoremler üç şey ister: yüksek bir boyut ya da küçük bir Lipschitz sabiti, hafif kuyruklu bir dağılım ve bir Lipschitz fonksiyonu. Bunlardan biri olmadan sonuç yanlış olabilir.

::: example ex:cms-low-dimension (Boyut düşük)
$S^2$ küresi üzerinde, $\mathbb{R}^3$ içinde, $f(\xi) = \xi_1$ olsun. Arşimet teoremi gereğince $f(\theta)$ değişkeninin dağılımı $[-1, 1]$ üzerinde düzgündür. Standart sapması $\frac1{\sqrt3} = 0.58$ olur. @thm:cms-sphere burada doğrudur ama hiçbir şey söylemez. $n = 3$ ve $c = \frac1{9\pi^2}$ ile $2e^{-cnt^2}$ sınırı bütün $t \le 2$ için $1$'in üzerindedir; burada $2$, kürenin çapıdır.
:::

::: example ex:cms-heavy (Dağılımın kuyruğu ağır)
$X = (X_1, \ldots, X_n)$ vektörünün koordinatları bağımsız olsun ve $\mathbb{P}(X_i > t) = t^{-p}$ eşitliği $t \ge 1$ için sağlansın; burada $p > 2$. Varyans sonludur. $f(x) = \max_i x_i$ fonksiyonu $1$-Lipschitz'dir. $s > 0$ ve $sn^{1/p} \ge 1$ olacak kadar büyük $n$ için şu geçerlidir:
$$ \mathbb{P}\big( \max_i X_i \le sn^{1/p} \big) = \Big( 1 - \frac{s^{-p}}n \Big)^n \to e^{-s^{-p}} \qquad (n \to \infty) . $$ {#eq:cms-heavy}
Limit, $s$'nin sürekli ve artan bir fonksiyonudur. Demek ki maksimum, $n^{1/p}$ mertebesinde bir aralığa yayılır ve dalgalanmaları için $n$'ye bağlı olmayan bir sınır yoktur. Gauss dağılımı için böyle bir sınır vardır (@ex:cms-maximum).
:::

::: example ex:cms-not-lipschitz (Fonksiyon Lipschitz değil)
$f(x) = 1$ değerini $x_1 > 0$ için, $f(x) = 0$ değerini $x_1 \le 0$ için alan fonksiyon, her değeri $\frac12$ olasılıkla alır; bu, $\gamma^n$ altında her $n$ için böyledir.

$f(x) = \lvert x \rvert^2$ fonksiyonu $\mathbb{R}^n$ üzerinde Lipschitz değildir, çünkü gradyanı $2x$ sınırlı değildir. $\gamma^n$ altındaki varyansı $2n$'dir, bu yüzden dalgalanmaları $n$ ile büyür. $\lvert x \rvert = \sqrt n$ küresinin yakınında gradyanın uzunluğu $2\sqrt n$ olur ve bu, mertebeyi açıklar. @exr:cms-average-lipschitz bu fikri kesinleştirir.
:::

## Bir Gauss vektörünün normları

$1 \le p < \infty$ için $\lVert x \rVert_p = (\sum \lvert x_i \rvert^p)^{1/p}$ olsun ve $\lVert x \rVert_\infty = \max_i \lvert x_i \rvert$ olsun. $p = \infty$ için $\frac1p = 0$ alalım.

::: proposition prop:cms-lp (Bir Gauss vektörünün normları) {lean="none: it needs the Gaussian concentration inequality"}
$1 \le p \le \infty$ olsun ve $L_p = n^{1/p - 1/2}$ ($p \le 2$ için), $L_p = 1$ ($p \ge 2$ için) olsun.

1. $L_p$, $\lVert \cdot \rVert_p$ normunun $\mathbb{R}^n$ üzerindeki en küçük Lipschitz sabitidir. Dolayısıyla $\mathbb{P}\big( \big\lvert \lVert g \rVert_p - \mathbb{E} \lVert g \rVert_p \big\rvert \ge t \big) \le 2\exp\big( -\frac{2t^2}{\pi^2L_p^2} \big)$ eşitsizliği bütün $t \ge 0$ için sağlanır.
2. $p < \infty$ ve dağılımı $N(0, 1)$ olan bir $Z$ değişkeni için $\sqrt{2/\pi} \, n^{1/p} \le \mathbb{E} \lVert g \rVert_p \le (\mathbb{E} \lvert Z \rvert^p)^{1/p} \, n^{1/p}$ olur.
3. $p < \infty$ ve $\varepsilon \ge 0$ için $q = \min(1, \frac2p)$ olsun. O zaman şu geçerlidir:
$$ \mathbb{P}\Big( \Big\lvert \frac{\lVert g \rVert_p}{\mathbb{E} \lVert g \rVert_p} - 1 \Big\rvert \ge \varepsilon \Big) \le 2 \exp\Big( -\frac{4\varepsilon^2n^q}{\pi^3} \Big) . $$ {#eq:cms-lp}
:::

::: proof
1. Üçgen eşitsizliği gereğince en küçük sabit, $\lVert x \rVert_p$ normunun $\lvert x \rvert = 1$ için en büyük değeridir. $p \ge 2$ için her koordinat $\lvert x_i \rvert \le 1$ koşulunu sağlar, bu yüzden $\sum \lvert x_i \rvert^p \le \sum x_i^2 = 1$ eşitsizliği $p < \infty$ için geçerlidir ve $\lVert x \rVert_\infty \le 1$ olur. $e_1$ vektörü $1$ değerini verir. $p < 2$ için Hölder eşitsizliği (@thm:lsp-holder), $\frac2p$ ve $\frac2{2-p}$ üsleriyle $\sum \lvert x_i \rvert^p \le n^{1 - p/2}$ verir. $n^{-1/2}(1, \ldots, 1)$ vektörü eşitliği verir. Kuyruk sınırı @thm:cms-gauss ile elde edilir.

2. $u \mapsto u^{1/p}$ fonksiyonu $(0, \infty)$ üzerinde içbükeydir, bu yüzden Jensen eşitsizliği $\mathbb{E} \lVert g \rVert_p \le (\mathbb{E} \sum \lvert g_i \rvert^p)^{1/p} = n^{1/p} (\mathbb{E} \lvert Z \rvert^p)^{1/p}$ verir. Alt sınır için $u \mapsto u^p$ fonksiyonunun dışbükeyliğini $n$ tane $\lvert g_i \rvert$ sayısının ortalamasına uygulayın. Bu, $\frac1n \sum \lvert g_i \rvert \le (\frac1n \sum \lvert g_i \rvert^p)^{1/p}$ verir ve $\mathbb{E} \lvert g_i \rvert = \sqrt{2/\pi}$ olur.

3. Madde 1'de $t = \varepsilon \, \mathbb{E} \lVert g \rVert_p \ge \varepsilon \sqrt{2/\pi} \, n^{1/p}$ alın. $\frac{2t^2}{\pi^2L_p^2}$ üssü en az $\frac{4\varepsilon^2}{\pi^3} n^{2/p} L_p^{-2}$ olur ve $n^{2/p}L_p^{-2}$ çarpımı, $n$ değerini $p \le 2$ için, $n^{2/p}$ değerini $p \ge 2$ için alır.
:::

$p \le 2$ için göreli dalgalanmalar, uzunlukta olduğu gibi, $n^{-1/2}$ mertebesindedir. $p > 2$ için önerme $n^{-1/p}$ mertebesine izin verir ve bu daha büyüktür. $p = \infty$ için maksimumun ortalaması yalnızca $\sqrt{\log n}$ mertebesindedir, bu yüzden göreli dalgalanmalar en çok $1/\sqrt{\log n}$ mertebesindedir. @fig:cms-lp dört normu karşılaştırır.

::: figure fig:cms-lp {fig=p8-cms-lp width=0.9}
Standart Gauss vektörlerinin $\lVert g \rVert_p$ normları, $\mathbb{R}^{1000}$ içinde $p = 1$, $2$, $4$ ve $\infty$ için, ortalamalarına bölünmüş olarak: $20\,000$ örneklemin histogramları. Göreli standart sapmalar $0.024$, $0.022$, $0.026$ ve $0.098$ olur.
:::

$p$'yi $2 < p < \infty$ olacak şekilde sabit tutalım; bu durumda teorem keskin değildir. $\sum \lvert g_i \rvert^p$ için merkezî limit teoremi gereğince göreli dalgalanmalar orada da $n^{-1/2}$ mertebesindedir. $1$ Lipschitz sabiti $e_1$ yönünden gelir ve tipik bir noktadaki gradyan çok daha küçüktür.

::: check chk:cms-limits
1. $\lVert x \rVert_1/\sqrt n$, $\mathbb{R}^n$ üzerinde $1$-Lipschitz bir fonksiyon mudur?
2. $n = 10^6$ olsun. @eq:cms-lp eşitsizliği $p = 1$ ve $\varepsilon = \frac1{100}$ için hangi sınırı verir?
3. $f$ sınırlı ve Lipschitz olsun. $f(X)$ değişkeninin dalgalanmaları için, @ex:cms-heavy örneğinde, $n$'ye bağlı olmayan bir sınır var mıdır?
:::
