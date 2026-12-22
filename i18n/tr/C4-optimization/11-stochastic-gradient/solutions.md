---
title: "Çözümler"
source: content/C4-optimization/11-stochastic-gradient/solutions.md
source_hash: "142a437d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sgd-finite-sums
Ortalama $\bar a = 2$ ve $\sigma^2 = \frac13 (4 + 1 + 9) = \frac{14}{3}$'tür. $x = 1$ noktasında $x - a_i$ stokastik gradyanları $1$, $0$ ve $-4$'tür. @prop:sgd-unbiased önermesinin söylediği gibi ortalamaları $-1 = x - \bar a = \nabla f(1)$'dir. Karelerinin ortalaması $\frac{17}{3}$'tür ve @eq:sgd-variance-shortcut eşitliğinin söylediği gibi $\frac{17}{3} - (-1)^2 = \frac{14}{3}$ olur. $x = \bar a = 2$ noktasında gradyanlar $2$, $1$ ve $-3$'tür ve ortalamaları $0$'dır. En güçlü çeken, $a_i = 5$ olan terimdir ve $5$'e doğru çeker.
:::

::: answer chk:sgd-logistic
Marjin $m = y \langle a, x \rangle = -1$, kayıp $\log(1 + e) = 1.3133$'tür. @eq:sgd-logistic-gradient gereğince gradyan $-y\, a/(1 + e^{-1}) = 0.7311\, a = (0.7311, 1.4621)$'dir. $-t \nabla f_1(x)$ adımı marjini $-t y \langle a, \nabla f_1(x) \rangle = 0.7311\, t \lVert a \rVert^2 = 3.655\, t > 0$ kadar değiştirir, yani marjini doğru etikete doğru artırır.
:::

::: answer chk:sgd-method
$\alpha_k = 1/(k + 1)$ ile: $x_1 = 5$, $x_2 = \frac12 (5 + 0) = 2.5$ ve $x_3 = \frac13 (2 \cdot 2.5 + 5) = 3.3333$; bu, $5, 0, 5$ sayılarının ortalamasıdır. $\alpha = \frac12$ ile: $x_1 = 7.5$, $x_2 = 3.75$ ve $x_3 = 4.375$. Azalan adımlar $\bar a$'ya daha yakın biter: uzaklık $1.33$'tür, sabit adımda ise $2.38$'dir. Taban $F = \frac12 \cdot \frac{14}{3} / \frac32 = \frac{14}{9} = 1.556$'dır.
:::

::: answer chk:sgd-rates
$RG/\sqrt{K} = 10/\sqrt{K}$ sınırı, $\alpha = R/(G\sqrt{K}) = 10^{-4}$ adımıyla $K = 10^6$ adım için $0.01$'dir. $k_0 = 1$ için @eq:sgd-strong-rate, $G^2/(\mu^2 k) = 100/k$ verir ve bu $k \ge 10^4$ için en çok $0.01$'dir. $\alpha = 1/(2\mu)$ adımı $1 - 2\alpha\mu = 0$ yapar, bu yüzden @eq:sgd-constant-step her $k \ge 1$ için $\mathbb{E} \lVert x_k - x^* \rVert^2 \le \alpha G^2/(2\mu) = G^2/(4\mu^2) = 25$ verir. Başlangıç bir adımdan sonra unutulur ama taban yüksektir.
:::

::: answer chk:sgd-minibatch
İadeli seçimde varyans $\sigma^2/b = 1$'dir. İadesiz seçimde $1 \cdot \frac{5 - 2}{5 - 1} = 0.75$'tir ve $b = 5$ için $0$'dır, çünkü yığın toplamın tamamıdır. $b = n = 1000$ için tek bir adım vardır, dolayısıyla $q = (1 - 0.1)^2 = 0.81$ olur. Gürültü kısmı $\frac{0.1 \sigma^2}{1000 \cdot 1.9} \cdot 0.19 = 10^{-5} \sigma^2$'dir, bu yüzden hata gradyan inişinin bir adımının hatasıdır: @fig:sgd-minibatch içinde $0.81 \cdot 9.2187 = 7.467$.
:::

::: answer chk:sgd-svrg
Burada $\mu \eta (1 - 2L\eta) m = 0.01 \cdot 0.1 \cdot 0.8 \cdot 5000 = 4$ ve $2L\eta/(1 - 2L\eta) = 0.2/0.8$'dir, dolayısıyla $\rho = \frac14 + \frac14 = \frac12$ olur. $2^{-20} = 9.5 \cdot 10^{-7}$ olduğundan SVRG'ye, her biri $n + 2m = 1.1 \cdot 10^5$ gradyan tutan $20$ dönem, yani $2.2 \cdot 10^6$ terim gradyanı gerekir. Gradyan inişi için $(0.99)^k \le 10^{-6}$, yani her biri $10^5$ gradyan tutan $k \ge 1375$ adım, dolayısıyla $1.4 \cdot 10^8$ terim gradyanı gerekir: yaklaşık $60$ kat fazlası.
:::

::: answer chk:sgd-adaptive
AdaGrad için $G_{0,j} = g_{0,j}^2$'dir, dolayısıyla adım $-\eta\, g_{0,j}/\lvert g_{0,j} \rvert = -\eta \operatorname{sign}(g_{0,j})$ olur. Adam için $m_{1,j} = (1 - \beta_1) g_{1,j}$ ve $v_{1,j} = (1 - \beta_2) g_{1,j}^2$'dir, dolayısıyla düzeltilmiş sayılar $g_{1,j}$ ve $g_{1,j}^2$'dir. Adım $-\alpha\, g_{1,j}/\lvert g_{1,j} \rvert = -\alpha \operatorname{sign}(g_{1,j})$ olur. İki yöntemde de ilk adımın uzunluğu, gradyanın ölçeği ne olursa olsun, bütün koordinatlarda aynıdır.
:::

## Alıştırmalar

::: solution exr:sgd-mean-step
Adım $4 - \frac12 (4 - a_i)$'dir ve $a_i = 0, 1, 5$ için $2$, $2.5$ ve $4.5$ verir. Bunların ortalaması $3$'tür ve gradyan inişinin adımı $4 - \frac12 (4 - \bar a) = 3$'tür. $3$'ten sapmalar $-1$, $-0.5$ ve $1.5$'tir, dolayısıyla varyans $\frac13 (1 + 0.25 + 2.25) = \frac76$'dır. Bu, $\alpha^2 \sigma^2 = \frac14 \cdot \frac{14}{3}$'e eşittir.
:::

::: solution exr:sgd-row-unbiased
$x = 0$ noktasında $\langle a_i, x \rangle - b_i$ artıkları $-1$, $-1$ ve $-3$'tür, dolayısıyla stokastik gradyanlar $(-1, 0)$, $(0, -1)$ ve $(-3, -3)$'tür ve ortalamaları $(-\frac43, -\frac43)$'tür. Ayrıca $\nabla f(0) = -A^{\mathsf T} b/3 = -\frac13 (4, 4)$'tür ve bu ortalamayla uyuşur. $A^{\mathsf T} A x = A^{\mathsf T} b$ normal denklemleri $2x_1 + x_2 = 4$ ve $x_1 + 2x_2 = 4$'tür, dolayısıyla $x^* = (\frac43, \frac43)$ olur. Orada artıklar $\frac13$, $\frac13$ ve $-\frac13$'tür, terim gradyanları ortalaması $0$ olan $(\frac13, 0)$, $(0, \frac13)$ ve $(-\frac13, -\frac13)$'tür ve $\sigma^2(x^*) = \frac13 (\frac19 + \frac19 + \frac29) = \frac{4}{27}$'dir. Bu $0$ değildir, çünkü hiçbir $x$, $x_1 = 1$, $x_2 = 1$ ve $x_1 + x_2 = 3$ denklemlerinin üçünü birden sağlamaz.
:::

::: solution exr:sgd-robbins-monro-steps
$1/(k + 1)$ adımları iki koşulu da sağlar. $1/\sqrt{k + 1}$ adımları ikincisini sağlamaz, çünkü $\sum 1/(k + 1) = \infty$'dur. $(k + 1)^{-0.6}$ adımları ikisini de sağlar, çünkü $0.6 \le 1$ üssü ıraksak, $1.2 > 1$ üssü yakınsak bir toplam verir. $1/\big((k + 1) \log(k + 2)\big)$ adımları ikisini de sağlar: $\int dx/(x \log x)$ ile karşılaştırınca toplam $\log \log k$ gibi ıraksar ve kareler en çok $1/\big((k + 1)^2 (\log 2)^2\big)$'dir. $0.01$ sabiti ikincisini, $1/(k + 1)^2$ ise birincisini sağlamaz.
:::

::: solution exr:sgd-running-means
1. $\alpha_0 = 1$ adımı, $w_0 = 1$ ile $x_1 = a_{i_0}$ verir. İddia $k$ için geçerliyse $x_{k+1} = \frac{k}{k+2} x_k + \frac{2}{k+2} a_{i_k}$ olur. Eski ağırlıklar $\frac{k}{k+2} \cdot \frac{2(j + 1)}{k(k + 1)} = \frac{2(j + 1)}{(k + 1)(k + 2)}$ olur ve yeni $\frac{2}{k+2}$ ağırlığı $j = k$ için bu formüldür. Ağırlıkların toplamı $\frac{2}{k(k + 1)} \cdot \frac{k(k + 1)}{2} = 1$'dir.
2. Sayılar bağımsızdır ve varyansları $\sigma^2$'dir, dolayısıyla $x_k$'nin varyansı $\sigma^2 \sum_j w_j^2 = \frac{4 \sigma^2}{k^2 (k + 1)^2} \cdot \frac{k(k + 1)(2k + 1)}{6} = \frac{2(2k + 1)}{3k(k + 1)} \sigma^2$'dir. Bunun $\sigma^2/k$'ye oranı $\frac{2(2k + 1)}{3(k + 1)}$'dir; $k = 1$ için $1$'dir ve $\frac43$'e yakınsar. Dolayısıyla bu adımlar ortalama örneğinde biraz daha kötüdür.
3. Ortalama örneğinde bütün sayılar aynı ölçüde iyidir ve eşit ağırlıklar en iyisidir. Genel bir problemde ilk yinelemeler $x^*$'dan uzaktır ve hatalarının ortalaması $0$ değildir. $j$ ile büyüyen ağırlıklar onları daha hızlı unutur.
:::

::: solution exr:sgd-minibatch-small
$x = \bar a = 2$ noktasında terim gradyanları $2$, $1$ ve $-3$'tür ve $\nabla f(2) = 0$'dır. İadeli seçimde $9$ sıralı yığın vardır. $(1, 1)$, $(2, 2)$ ve $(3, 3)$ yığınları $2$, $1$ ve $-3$ verir; öteki her ikili iki kez görülür ve $1.5$, $-0.5$ ya da $-1$ verir. Karelerin ortalaması $\frac19 (4 + 1 + 9 + 2 \cdot 2.25 + 2 \cdot 0.25 + 2 \cdot 1) = \frac{21}{9} = \frac73$'tür ve bu $\sigma^2/2$'dir. İadesiz seçimde her ikili için iki tane olmak üzere $6$ sıralı yığın vardır ve gradyanları $1.5$, $-0.5$ ve $-1$'dir. Karelerin ortalaması $\frac13 (2.25 + 0.25 + 1) = \frac76$'dır ve @eq:sgd-minibatch-without eşitliğinin söylediği gibi bu $\frac{\sigma^2}{2} \cdot \frac{3 - 2}{3 - 1}$'dir.
:::

::: solution exr:sgd-logistic
1. @eq:sgd-logistic-gradient gereğince $\nabla f_i(x) = -\frac{y_i}{1 + e^{m_i}} a_i + \lambda x$ ve $0 < 1/(1 + e^{m_i}) < 1$'dir.
2. $m_i = y_i \langle a_i, w \rangle > 0$ ile $t \to \infty$ iken $f(tw) = \frac1n \sum_i \log(1 + e^{-t m_i}) \to 0$ olur. Her terim pozitiftir, dolayısıyla her $x$ için $f(x) > 0$'dır. $0$ infimumuna ulaşılmaz ve $f$'nin minimum noktası yoktur.
3. $x = 0$ noktasında bütün kayıplar $\log 2$'dir, dolayısıyla $f(x^*) \le f(0) = \log 2$ olur. Kayıplar negatif değildir, dolayısıyla $f(x^*) \ge \frac{\lambda}{2} \lVert x^* \rVert^2$ olur. İkisi birlikte $\lVert x^* \rVert^2 \le 2 \log 2 / \lambda$ verir. $\lambda = 10^{-3}$ için sınır $1386$'dır, dolayısıyla $\lVert x^* \rVert \le 37.2$ olur. Gerçek değer olan $9.91$ yaklaşık dört kat küçüktür.
:::

::: solution exr:sgd-floor
1. Logaritma alın: $k = \log(e_0/F) / \big( -2 \log(1 - \alpha) \big)$. Küçük $\alpha$ için $-\log(1 - \alpha) \approx \alpha$ ve $k \approx \frac{1}{2\alpha} \log(e_0/F)$ olur.
2. Tabanlar $F = 0.0173028$, $0.00165203$ ve $0.000164459$'dur ve formül $k = 29.8$, $429.2$ ve $5464.3$ verir.
3. Oranlar $429.2/29.8 = 14.4$ ve $5464.3/429.2 = 12.7$'dir. $1/(2\alpha)$ çarpanı $10$ verir ve taban daha alçak olduğundan logaritma $\log 10 = 2.3$ kadar büyür.
:::

::: solution exr:sgd-svrg-unbiased
İndis düzgün dağılımlıdır, dolayısıyla @prop:sgd-unbiased gereğince $\mathbb{E}\, \nabla f_i(x) = \nabla f(x)$ ve $\mathbb{E}\, \nabla f_i(\tilde x) = \nabla f(\tilde x)$ olur ve $\mathbb{E}\, v = \nabla f(x) - \nabla f(\tilde x) + \nabla f(\tilde x)$ bulunur. Ortalama örneğinde her $i$ için $v = (x - a_i) - (\tilde x - a_i) + (\tilde x - \bar a) = x - \bar a = \nabla f(x)$'tir. Dolayısıyla her iç adım, iki terim gradyanı maliyetiyle, gradyan inişinin bir adımıdır. En küçük kareler için $\nabla f_i(x) = a_i (\langle a_i, x \rangle - b_i)$'dir, dolayısıyla $\nabla f_i(x) - \nabla f_i(\tilde x) = a_i a_i^{\mathsf T} (x - \tilde x)$ ve $\nabla f(x) - \nabla f(\tilde x) = H(x - \tilde x)$ olur. İkincisini $v - \nabla f(\tilde x)$'ten çıkarın. Gürültü $x - \tilde x$'e göre doğrusaldır ve anlık görüntüde yok olur.
:::

::: solution exr:sgd-fragile-steps
1. Burada $\alpha_k \le \theta < 1$'dir ve @prop:sgd-mean-example ispatı $\mathbb{E}\, d_{k+1}^2 = (1 - \alpha_k)^2 \mathbb{E}\, d_k^2 + \alpha_k^2 \sigma^2 \ge (1 - \alpha_k)^2 \mathbb{E}\, d_k^2$ verir. Tümevarım iddiayı verir.
2. $u = \theta/(j + 1) \le \theta < \frac12$ ile $\sum_{j=0}^{k-1} \log\big( 1 - \frac{\theta}{j + 1} \big) \ge -\theta \sum_{j=1}^k \frac1j - \theta^2 \sum_{j=1}^k \frac{1}{j^2} \ge -\theta (1 + \log k) - \frac{\theta^2 \pi^2}{6}$ olur. İki katını alıp üstelini alın: karelerin çarpımı, $c = e^{-2\theta - \theta^2 \pi^2/3}$ ile en az $c\, k^{-2\theta}$'dır.
3. $\theta = 0.1$ için başlangıçtan gelen kısım $k^{-0.2}$ gibi düşer, dolayısıyla $100$ kat küçülme yaklaşık $k = 100^5 = 10^{10}$ adım ister. $\theta = 1$ için $\alpha_0 = 1$ adımı başlangıcı hemen unutur ve hata $\sigma^2/k$'dir.
:::

::: solution exr:sgd-convex-rate-proof
@eq:sgd-one-step eşitsizliğini $\alpha_k = \alpha$ ile $k = 0, \dots, K - 1$ üzerinden toplayın. Uzaklıklar teleskopik olarak sadeleşir:
$$ \mathbb{E} \lVert x_K - x^* \rVert^2 \le \lVert x_0 - x^* \rVert^2 - 2\alpha \sum_{k=0}^{K-1} \big( \mathbb{E} f(x_k) - f^* \big) + K \alpha^2 G^2 . $$
Sol taraf negatif değildir ve $\lVert x_0 - x^* \rVert \le R$'dir, dolayısıyla $\frac1K \sum_k (\mathbb{E} f(x_k) - f^*) \le \frac{R^2}{2\alpha K} + \frac{\alpha G^2}{2}$ olur. $\alpha = R/(G\sqrt{K})$ ile iki terim de $RG/(2\sqrt{K})$'ye eşittir. $f$ fonksiyonu dışbükeydir, bu yüzden @eq:cvxf-jensen Jensen eşitsizliği her çalıştırmada $f(\bar x_K) \le \frac1K \sum_k f(x_k)$ verir. Çalıştırmalar üzerinden ortalama alın ve $f^*$'ı çıkarın.
:::

::: solution exr:sgd-strong-rate-proof
$E_k = \mathbb{E} \lVert x_k - x^* \rVert^2$ ve $t = k + k_0 \ge 1$ olsun. $\alpha_k = 1/(\mu t)$ ile @eq:sgd-one-step-strong, $E_{k+1} \le (1 - 2/t) E_k + G^2/(\mu^2 t^2)$ biçimini alır. Her $k \ge 0$ için $E_{k+1} \le C/t$ olduğunu gösterelim; bu, $k + 1$ için @eq:sgd-strong-rate eşitsizliğidir.

$t < 2$ ise $k = 0$ ve $1 - 2/t < 0$'dır, dolayısıyla $t \ge 1$ olduğundan $E_1 \le G^2/(\mu^2 t^2) \le G^2/(\mu^2 t) \le C/t$ olur. $t \ge 2$ ise $E_k \le C/(t - 1)$'dir: $k = 0$ için bu $(k_0 - 1) E_0 \le C$'dir, $k \ge 1$ için ise $k - 1$ için iddiadır. $1 - 2/t \ge 0$ ve $G^2/\mu^2 \le C$ olduğundan
$$ E_{k+1} \le \frac{(t - 2) C}{t (t - 1)} + \frac{C}{t^2} = \frac{C}{t} \Big( \frac{t - 2}{t - 1} + \frac1t \Big) \le \frac{C}{t} , $$
çünkü $\frac1t \le \frac{1}{t - 1}$'dir. $k$ üzerinden tümevarım ispatı tamamlar. $k_0 = 1$ için $C = G^2/\mu^2$'dir. $f$ L-pürüzsüzse, $\nabla f(x^*) = 0$ ile $x^*$'da yazılan @eq:cvxf-descent her çalıştırmada $f(x_k) - f^* \le \frac{L}{2} \lVert x_k - x^* \rVert^2$ verir. Ortalama alın.
:::

::: solution exr:sgd-constant-step-proof
$E_k = \mathbb{E} \lVert x_k - x^* \rVert^2$, $q = 1 - 2\alpha\mu$ ve $F = \alpha G^2/(2\mu)$ olsun. O zaman $qF + \alpha^2 G^2 = F - \alpha^2 G^2 + \alpha^2 G^2 = F$ olur. Bunu @eq:sgd-one-step-strong eşitsizliğinden çıkarın: $E_{k+1} - F \le q (E_k - F)$. Adım $0 < \alpha \le 1/(2\mu)$ koşulunu sağlar, dolayısıyla $0 \le q < 1$'dir ve $q$ ile çarpmak bir eşitsizliği korur. Tümevarım $E_k - F \le q^k (E_0 - F) \le q^k E_0$ verir ve bu @eq:sgd-constant-step eşitsizliğidir.
:::

::: solution exr:sgd-svrg-rate-proof
Anlık görüntüsü $\tilde x$ olan bir dönem sabitleyin ve $\mathbb{E}$ onun iç indisleri üzerinden ortalama olsun. İç adım şunu verir:
$$ \lVert x_{t+1} - x^* \rVert^2 = \lVert x_t - x^* \rVert^2 - 2\eta \langle v_t, x_t - x^* \rangle + \eta^2 \lVert v_t \rVert^2 . $$
$x_t$ noktası yalnızca daha önceki indislere bağlıdır. @eq:sgd-last-index içindeki gibi önce son indis üzerinden toplayın: @prop:sgd-svrg-variance gereğince ortadaki terimin ortalaması $-2\eta\, \mathbb{E} \langle \nabla f(x_t), x_t - x^* \rangle$'dir ve son terimin ortalaması en çok $4L\eta^2 \big( \mathbb{E} f(x_t) - f^* + f(\tilde x) - f^* \big)$'dir. Dışbükeylik $\langle \nabla f(x_t), x_t - x^* \rangle \ge f(x_t) - f^*$ verir. Dolayısıyla
$$ \mathbb{E} \lVert x_{t+1} - x^* \rVert^2 \le \mathbb{E} \lVert x_t - x^* \rVert^2 - 2\eta (1 - 2L\eta) \big( \mathbb{E} f(x_t) - f^* \big) + 4L\eta^2 \big( f(\tilde x) - f^* \big) . $$
$x_0 = \tilde x$ ile $t = 0, \dots, m - 1$ üzerinden toplayın ve $\mathbb{E} \lVert x_m - x^* \rVert^2 \ge 0$ terimini atın:
$$ 2\eta (1 - 2L\eta) \sum_{t=0}^{m-1} \big( \mathbb{E} f(x_t) - f^* \big) \le \lVert \tilde x - x^* \rVert^2 + 4Lm\eta^2 \big( f(\tilde x) - f^* \big) . $$
Yeni $\tilde x^+$ anlık görüntüsü, düzgün dağılımlı bir $t$ için $x_t$'dir, dolayısıyla soldaki toplam $m\, (\mathbb{E} f(\tilde x^+) - f^*)$'dir. $\nabla f(x^*) = 0$ olan $x^*$ noktasında @eq:cvxf-strong-lower gereğince $\lVert \tilde x - x^* \rVert^2 \le \frac{2}{\mu} (f(\tilde x) - f^*)$ olur. Adım $1 - 2L\eta > 0$ koşulunu sağlar ve $2\eta (1 - 2L\eta) m$'ye bölmek $\mathbb{E} f(\tilde x^+) - f^* \le \rho\, (f(\tilde x) - f^*)$ verir. Önceki dönemler üzerinden ortalama alın ve $s$ üzerinden tümevarım kullanın.
:::

::: solution exr:sgd-robbins-monro-paper
1. Ortalama örneğinde SGD $x_{k+1} = x_k + \alpha_k \big( 0 - (x_k - a_{i_k}) \big)$ adımını atar ve $y_k = x_k - a_{i_k}$ ölçümünün ortalaması $x_k - \bar a = M(x_k)$'dir. $M(x) = 0$'ın kökü $\bar a$'dır.
2. @prop:sgd-mean-example ispatı $u_{k+1} = (1 - \alpha_k)^2 u_k + \alpha_k^2 \sigma^2$ verir ve $0 \le \alpha_k \le 1$ için $(1 - \alpha_k)^2 \le 1 - \alpha_k$'dir. $\varepsilon > 0$ olsun ve $\sigma^2 \sum_{k \ge K} \alpha_k^2 < \varepsilon$ olan bir $K$ seçin. Bütün çarpanlar en çok $1$ olduğundan, $k > K$ için eşitsizliği art arda açmak $u_k \le u_K \prod_{j=K}^{k-1} (1 - \alpha_j) + \varepsilon$ verir. Çarpım en çok $\exp\big( -\sum_{j=K}^{k-1} \alpha_j \big)$'dir ve bu $0$'a yakınsar. Dolayısıyla her $\varepsilon > 0$ için $\limsup u_k \le \varepsilon$ ve $u_k \to 0$ olur.
3. Gürültü terimini atın: $u_k \ge e_0 \prod_{j<k} (1 - \alpha_j)^2$. Bütün çarpanlar pozitiftir ve $\alpha_j \to 0$'dır, dolayısıyla $\alpha_j \le \frac12$ olduğunda $\log(1 - \alpha_j) \ge -2\alpha_j$ olur. $\sum \alpha_j < \infty$ olduğundan çarpımın pozitif bir limiti vardır ve $u_k$ pozitif bir sayının üstünde kalır.
:::

::: solution exr:sgd-polyak-paper
1. $d_j = x_j - \bar a$ olsun. Adım $d_{j+1} = (1 - \alpha) d_j + \alpha z_j$ verir ve $j$ üzerinden tümevarım formülü verir.
2. $j = 1, \dots, k$ üzerinden toplayın ve $k$'ye bölün. $z_s$ gürültüsü $j \ge s + 1$ olan terimlere, toplam $\alpha \sum_{r=0}^{k-s-1} (1 - \alpha)^r = 1 - (1 - \alpha)^{k-s}$ ağırlığıyla girer.
3. $z_s$ sayıları bağımsızdır, ortalamaları $0$, varyansları $\sigma^2$'dir ve $d_0$ sabittir. Dolayısıyla çapraz terimlerin ortalaması $0$'dır ve
$$ \mathbb{E}(\bar x_k - \bar a)^2 = \Big( \frac{(1 - \alpha)(1 - (1 - \alpha)^k)}{\alpha k} d_0 \Big)^2 + \frac{\sigma^2}{k^2} \sum_{r=1}^{k} \big( 1 - (1 - \alpha)^r \big)^2 . $$
Birinci terim en çok sınırın birinci terimidir ve toplamdaki her kare en çok $1$'dir. Toplam en az $k - 2 \sum_r (1 - \alpha)^r \ge k - 2/\alpha$'dır, dolayısıyla gürültü kısmı $\frac{\sigma^2}{k} - \frac{2\sigma^2}{\alpha k^2}$ ile $\frac{\sigma^2}{k}$ arasındadır ve iki taraf da $\frac{\sigma^2}{k} + O(1/k^2)$'dir. Son yineleme $F = \alpha\sigma^2/(2 - \alpha)$ tabanının yakınında kalır, ama ortalamanın hatası örneklem ortalamasının hatası olan $\sigma^2/k$'dir, yani $1/(k + 1)$ adımlarının hatasıdır. Ortalama buna azalan bir adım olmadan ulaşır.
:::

::: solution exr:sgd-compute-passes
Problem için $L = 0.0844376$, $L_{\max} = 0.584083$ ve $f^* = 0.2883285$'tir. Gradyan inişi $86$ geçişten sonra $10^{-4}$'e, $221$ geçişten sonra $10^{-8}$'e ulaşır. Dönemleri beş geçiş olan SVRG $15$ geçişten sonra $10^{-4}$'e, $25$ geçişten sonra $10^{-8}$'e ulaşır. $0.1$ adımlı SGD $50$ geçişte $10^{-4}$'e ulaşmaz: $10$ numaralı geçişten sonra farkı $2.79 \cdot 10^{-4}$ ile $3.61 \cdot 10^{-3}$ arasındadır. $0.01$ adımı $10^{-4}$'e ilk kez $25$ numaralı geçişte ulaşır ve $10$ numaralı geçişten sonra farkı $3.13 \cdot 10^{-5}$ ile $4.09 \cdot 10^{-4}$ arasındadır (`TestPassesExercise`). $n = 1000$ için sayılar gradyan inişinde $87$ ve $222$, SVRG'de $15$ ve $40$ idi. Gradyan inişinin geçişleri $n$'ye değil $L/\mu$'ye bağlıdır. SVRG biraz daha azına ihtiyaç duyar, çünkü her dönemde daha çok iç adım vardır. SGD'nin tabanı $n$'ye değil, adımına ve $\sigma^2$'ye bağlıdır ve bir geçiş $n$ adım attığından, $n$ büyüdüğünde tabana daha az geçişte ulaşılır.
:::

::: solution exr:sgd-compute-floor
Zaman ortalamaları ve $\sigma^2 = 0.328754$ için $F = \alpha\sigma^2/(2 - \alpha)$ tabanları şunlardır (`TestFloorExercise`):

| $\alpha$ | zaman ortalaması | $F$ |
| --- | --- | --- |
| $0.2$ | $0.036295$ | $0.036528$ |
| $0.1$ | $0.017152$ | $0.017303$ |
| $0.05$ | $0.0083213$ | $0.0084296$ |
| $0.02$ | $0.0032519$ | $0.0033207$ |
| $0.01$ | $0.0016048$ | $0.0016520$ |

Bunlar en çok $\%3$ farkla uyuşur. Yineleme yaklaşık $1/(2\alpha)$ adımdan sonra durumunu unutur, bu yüzden başlangıcın hatası $k = 20\,000$'den önce yok olmuştur ve $20\,000$ ile $200\,000$ arasındaki adımlar, bağımsıza yakın yaklaşık $180\,000 \cdot 2\alpha$ parça içerir. Bunların ortalaması, büyük sayılar yasasındaki gibi, bağımsız örneklerin ortalaması gibi davranır. $\alpha$ azaldıkça kestirimin hatası büyür, çünkü daha az bağımsız parça vardır.
:::

::: solution exr:sgd-lean-mean
`Finset.mul_sum`, $a \sum_i f(i) = \sum_i a f(i)$ eşitliğini söyler ve hedef budur.

```lean
import Mathlib

theorem sgd_mean_sum (n : ℕ) (g : Fin n → ℝ) :
    (1 / (n : ℝ)) * ∑ i, g i = ∑ i, (1 / (n : ℝ)) * g i := by
  rw [Finset.mul_sum]
```
:::
