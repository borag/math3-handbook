---
title: Çözümler
source: content/C4-optimization/07-acceleration/solutions.md
source_hash: "74201c90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nest-heavy-ball
Burada $f'(x) = \lambda x$ olduğundan $x_{k+1} = (1 + \beta - \alpha \lambda) x_k - \beta x_{k-1}$ olur ve $(x_{k+1}, x_k)$ ikilisi, $M = \begin{pmatrix} 1 + \beta - \alpha \lambda & -\beta \\ 1 & 0 \end{pmatrix}$ için $M (x_k, x_{k-1})$ biçimindedir; bu $M$, @eq:nest-block bloğudur. $\lambda = 4$, $\alpha = \frac14$ ve $\beta = \frac14$ için $M = \begin{pmatrix} \frac14 & -\frac14 \\ 1 & 0 \end{pmatrix}$ buluruz; karakteristik polinomu $z^2 - \frac14 z + \frac14$'tür. Diskriminantı $\frac{1}{16} - 1$ negatiftir, bu yüzden özdeğerler $\frac18 \pm \frac{\sqrt{15}}{8} i$ olur. Modülleri $\sqrt{\frac{1}{64} + \frac{15}{64}} = \frac12 = \sqrt{\beta}$'dır, yani $\rho(M) = \frac12$ ve hatalar adım başına yaklaşık $\frac12$ katına iner. $\frac14 = 1/\lambda$ adımlı gradyan inişinin çarpanı $1 - \alpha \lambda = 0$'dır: $x^* = 0$ noktasına tek adımda ulaşır. Tek bir özdeğer varsa iyi seçilmiş bir adım tam çözümü verir ve momentum yöntemi yalnızca yavaşlatır. Momentum, @thm:nest-heavy-ball-quadratic içindeki gibi, tek bir adımın özdeğerlerin bütün $[\mu, L]$ aralığına hizmet etmesi gerektiğinde işe yarar.
:::

::: answer chk:nest-lower-bounds
$L = 4$ için $\frac{L}{4}$ çarpanı $1$'dir, dolayısıyla $A_3 = \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{pmatrix}$ ve $b = e_1 = (1, 0, 0)$ olur. Formül $x^* = (\frac34, \frac12, \frac14)$ verir ve gerçekten $A_3 x^* = (\frac32 - \frac12, -\frac34 + 1 - \frac14, -\frac12 + \frac12) = (1, 0, 0)$ olur. Değer $f_3^* = -\frac12 b^{\mathsf T} x^* = -\frac38$'dir ve $\frac{L}{8} (\frac{1}{n+1} - 1) = \frac12 (\frac14 - 1)$ formülü de aynı sonucu verir. Ayrıca $\lVert x^* \rVert^2 = \frac{9 + 4 + 1}{16} = \frac78$'dir. Bu, $\frac{n(2n+1)}{6(n+1)} = \frac{21}{24}$'e eşittir ve $\frac{n+1}{3} = \frac43$'ü aşmaz. $x_0 = 0$ noktasından ilk gradyan $\nabla f_3(0) = -b = -e_1$'dir, dolayısıyla $x_1$ vektörü $e_1$'in germesinde yer alır ve yalnızca ilk elemanı sıfırdan farklı olabilir (@prop:nest-krylov-zeros). Bu vektörlerde $f_3(t, 0, 0) = t^2 - t = f_1(t)$ olur ve bunun en küçük değeri $t = \frac12$ noktasında $f_1^* = -\frac14$'tür. Yani her birinci mertebeden yöntem için tek adımdan sonra $f_3(x_1) - f_3^* \ge -\frac14 + \frac38 = \frac18$ olur.
:::

::: answer chk:nest-method
Gradyan $(x, 4y)$'dir. $y_0 = x_0 = (1, 1)$ noktasından $x_1 = (1, 1) - \frac14 (1, 4) = (0.75, 0)$ bulunur. $m_0 = 0$ olduğundan $y_1 = x_1$ ve $x_2 = (0.5625, 0)$ olur. $t_1 \approx 1.618$ ve $t_2 \approx 2.194$ ile momentum $m_1 \approx 0.2818$'dir, bu yüzden $y_2 \approx 0.5625 - 0.2818 \cdot 0.1875 \approx (0.5097, 0)$ ve $x_3 = \frac34 y_2 \approx (0.3823, 0)$ olur. Sonra $f(x_3) \approx 0.0731$ bulunur; bu, $2 \cdot 4 \cdot 2/16 = 1$ sınırının çok altındadır. Gradyan inişi $(0.75^3, 0) = (0.4219, 0)$ verir ve $f \approx 0.0890$ olur.
:::

::: answer chk:nest-strong
$\sqrt{\kappa} = 20$ ile $\beta = 19/21 \approx 0.905$ olur ve çarpan $1 - 1/20 = 0.95$'tir. Sınır $k \ge \log(10^6)/(-\log 0.95) \approx 269.3$ ister, yani $270$ adım gerekir. Daha kaba $\sqrt{\kappa} \log(10^6)$ tahmini $277$ verir. $1 - 1/400$ çarpanlı gradyan inişi $\log(10^6)/(-\log(1 - 1/400)) \approx 5519.3$ ister, yani $5520$ adım gerekir. Bu sayı ötekinin yaklaşık yirmi katıdır.
:::

::: answer chk:nest-restart
Koşul $K + 1 \ge \sqrt{800} \approx 28.3$ olur, yani $K = 28$. $2^{-19} > 10^{-6} \ge 2^{-20}$ olduğundan önerme $20$ devir, yani $560$ adım ister. Bu garanti, $\mu$ bilindiğinde @alg:nest-agd-strong algoritmasının attığı $84$ adımdan zayıftır ama gradyan inişinin $653$ adımından daha iyidir ve $\mu$ değerini yalnızca $K$'yi seçmek için kullanır.
:::

::: answer chk:nest-link-cg
Burada $\kappa = 4$, $y(\lambda) = (5 - 2\lambda)/3$ ve $\sigma = \frac53$'tür, dolayısıyla $T_2(\sigma) = 2 \cdot \frac{25}{9} - 1 = \frac{41}{9}$ ve
$$ c_2(\lambda) = \frac{2(5 - 2\lambda)^2/9 - 1}{41/9} = \frac{41 - 40\lambda + 8\lambda^2}{41} . $$
$[1, 4]$ aralığında $\lambda = 1$ için $\frac{9}{41}$, $\lambda = \frac52$ için $-\frac{9}{41}$ ve $\lambda = 4$ için $\frac{9}{41}$ değerlerini alır, yani en büyük modülü $\frac{9}{41} \approx 0.220$'dir. @eq:nest-chebyshev-bound sınırı $2 (\frac13)^2 = \frac29 \approx 0.222$ verir. $\frac25$ adımlı iki gradyan adımı $(1 - \frac{2\lambda}{5})^2$ verir ve iki uçta da en büyük değer $(\frac35)^2 = 0.36$'dır. Adımlar için $c_2(\lambda) = (1 - h_0 \lambda)(1 - h_1 \lambda)$ yazın. O zaman $h_0 + h_1 = \frac{40}{41}$ ve $h_0 h_1 = \frac{8}{41}$ olur, dolayısıyla $h_{0,1} = (20 \pm 6\sqrt2)/41 \approx 0.695$ ve $0.281$ bulunur. Bunlar, $c_2$ polinomunun $\lambda = (5 \pm 3/\sqrt2)/2$ köklerinin tersleridir. $0.695$ adımı $2/L = 0.5$ değerinden büyüktür. Tek başına $\lambda = 4$ bileşenini $\lvert 1 - 4 \cdot 0.695 \rvert \approx 1.78$ ile çarpar ve öbür adım bunu telafi eder.
:::

## Alıştırmalar

::: solution exr:nest-t-values
$t_{k+1} = (1 + \sqrt{1 + 4t_k^2})/2$ formülünden:
$$ t_1 = 1.6180 , \quad t_2 = 2.1935 , \quad t_3 = 2.7498 , \quad t_4 = 3.2949 , \quad t_5 = 3.8326 . $$
$t_1 = (1 + \sqrt5)/2$ değeri altın orandır. $k = 0, \dots, 4$ için $(t_k - 1)/t_{k+1}$ momentumları $0$, $0.2818$, $0.4340$, $0.5311$ ve $0.5988$'dir; $k/(k + 3)$ değerleri ise $0$, $0.25$, $0.4$, $0.5$ ve $0.5714$'tür. $k = 1, \dots, 5$ için $(k + 2)/2$ değerleri $1.5$, $2$, $2.5$, $3$ ve $3.5$'tir; bunlar $t_k$ değerlerinin biraz altındadır ve fark yavaş yavaş büyür. $k = 0$ için momentum $0$ olduğundan $y_1 = x_1$ olur. Yani $x_1$ ve $x_2$, $x_0$ ve $x_1$ noktalarından $1/L$ adımlı gradyan inişi adımlarıdır. $x_3$'ten itibaren momentum devreye girer.
:::

::: solution exr:nest-t-lower
$t \ge 0$ için $\sqrt{1 + 4t^2} \ge \sqrt{4t^2} = 2t$ olduğundan $t_{k+1} \ge (1 + 2t_k)/2 = t_k + \frac12$ olur. $t_0 = 1 = (0 + 2)/2$ olduğundan tümevarım $t_k \ge 1 + k/2 = (k + 2)/2$ verir. @thm:nest-convex-rate gereğince $2/(k + 1)^2 \le 10^{-6}$ olması yeter, yani $(k + 1)^2 \ge 2 \cdot 10^6$ ya da $k + 1 \ge 1414.2$. Demek ki $k = 1414$ adım yeter. Gradyan inişinin $L \lVert x_0 - x^* \rVert^2/(2k)$ sınırı için $1/(2k) \le 10^{-6}$, yani $k \ge 500000$ adım gerekir; bu, ötekinin yaklaşık $350$ katıdır.
:::

::: solution exr:nest-heavy-ball-step
Burada $\nabla f(x) = 2x$ olduğundan ağır top yöntemi $x_{k+1} = x_k - \frac12 x_k + \frac12 (x_k - x_{k-1}) = x_k - \frac12 x_{k-1}$ olur. $x_0 = x_{-1} = 1$ başlangıcından şu değerler bulunur:
$$ x_1 = 0.5 , \quad x_2 = 0 , \quad x_3 = -0.25 , \quad x_4 = -0.25 , \quad x_5 = -0.125 . $$
$\frac14$ adımlı gradyan inişi $x_{k+1} = \frac12 x_k$ biçimindedir; $x_1 = 0.5$, $x_2 = 0.25$, $x_3 = 0.125$ olur. $\lambda = 2$ için @eq:nest-char polinomu $z^2 - (1 + \frac12 - \frac12) z + \frac12 = z^2 - z + \frac12$ olur; kökleri $(1 \pm i)/2$ ve modülleri $1/\sqrt2 \approx 0.707$'dir. Gradyan inişinin çarpanı $0.5$'tir, yani momentum zarar verir: ağır topun hatası $0$ değerini aşar ve daha yavaş azalır. Tek değişkende $\mu = L = 2$ ve $\kappa = 1$'dir. O zaman @eq:nest-heavy-ball-parameters $\beta = 0$ ve $\alpha = \frac12$ verir ve $\frac12$ adımlı tek bir gradyan inişi adımı $x^* = 0$ noktasına ulaşır. Momentum ancak $\kappa$ büyük olduğunda işe yarar.
:::

::: solution exr:nest-heavy-ball-roots
Ağır top yöntemi $c = 1 + \beta - \alpha\lambda$ için $x_{k+1} = c x_k - \beta x_{k-1}$ biçimindedir ve karakteristik polinomu $p(z) = z^2 - cz + \beta$'dır. $x_0 = x_{-1}$ başlangıcından çözüm $x_k = A z_1^k + B z_2^k$ olur (çift katlı kök için $(A + Bk) z_1^k$). $A = 0$ ya da $B = 0$ olması $1$'e eşit bir kök gerektirir, bu da $\alpha\lambda = 0$ demektir. Dolayısıyla ancak ve ancak iki kökün de modülü $1$'den küçükse her $x_0$ için $x_k \to 0$ olur.

Kökler karmaşıksa çarpımları $\beta = \lvert z \rvert^2$ olur, yani $\lvert z \rvert = \sqrt\beta < 1$. Kökler gerçekse ikisi de ancak ve ancak $p(1) > 0$, $p(-1) > 0$ ise ve $c/2$ tepe noktası $(-1, 1)$ içindeyse $(-1, 1)$ aralığında yer alır. Burada $p(1) = \alpha\lambda$ ve $p(-1) = 2(1 + \beta) - \alpha\lambda$'dır. İkisi de pozitifse $\lvert c \rvert < 1 + \beta < 2$ olur ve tepe noktası koşulu sağlanır. $\alpha\lambda \le 0$ ise $p(1) \le 0$ olur ve $1$'e eşit ya da ondan büyük bir gerçek kök vardır. $\alpha\lambda \ge 2(1 + \beta)$ ise $-1$'e eşit ya da ondan küçük bir gerçek kök vardır. Bu, $0 < \alpha\lambda < 2(1 + \beta)$ koşulunu ispatlar.

Kökler $c^2 < 4\beta$ olduğunda, yani $\lvert 1 + \beta - \alpha\lambda \rvert < 2\sqrt\beta$ ya da şu eşitsizlik geçerli olduğunda karmaşıktır:
$$ (1 - \sqrt\beta)^2 < \alpha\lambda < (1 + \sqrt\beta)^2 . $$
O zaman ikisinin de modülü $\sqrt\beta$'dır. İki uçta kök çift katlıdır ve $\pm\sqrt\beta$'ya eşittir; modülü yine $\sqrt\beta$'dır. $(\alpha\lambda, \beta)$ düzleminde bu bölge, $(1, 0)$ noktasında buluşan $\alpha\lambda = (1 \mp \sqrt\beta)^2$ parabolleri arasında ve $0 < \alpha\lambda < 2(1 + \beta)$, $0 \le \beta < 1$ yakınsama üçgeninin içinde yer alır.
:::

::: solution exr:nest-heavy-ball-optimal
$\lambda = \mu$ için $\sqrt\beta$ çift katlı kökü $p(z) = (z - \sqrt\beta)^2$ demektir, yani $1 + \beta - \alpha\mu = 2\sqrt\beta$ ya da $\alpha\mu = (1 - \sqrt\beta)^2$. $\lambda = L$ için $-\sqrt\beta$ çift katlı kökü $1 + \beta - \alpha L = -2\sqrt\beta$ verir, yani $\alpha L = (1 + \sqrt\beta)^2$. Bölersek $\kappa = \bigl( (1 + \sqrt\beta)/(1 - \sqrt\beta) \bigr)^2$ olur, dolayısıyla $\sqrt\beta = (\sqrt\kappa - 1)/(\sqrt\kappa + 1) = (\sqrt L - \sqrt\mu)/(\sqrt L + \sqrt\mu)$. Sonra $1 + \sqrt\beta = 2\sqrt L/(\sqrt L + \sqrt\mu)$ ve $\alpha = (1 + \sqrt\beta)^2/L = 4/(\sqrt L + \sqrt\mu)^2$ olur. Bunlar @eq:nest-heavy-ball-parameters eşitlikleridir.

@eq:nest-chebyshev-step ağırlıkları $g(\omega) = 1/(1 - \omega/(4\sigma^2))$ için $\omega_{k+1} = g(\omega_k)$ bağıntısını sağlar. Sabit noktalar $\omega^2 - 4\sigma^2 \omega + 4\sigma^2 = 0$ denklemini çözer, yani $\omega = 2\sigma(\sigma \mp \sqrt{\sigma^2 - 1})$. $g$ dönüşümü artandır, $\omega_2 = g(2) < 2$ olur ve dizi küçük sabit noktaya doğru azalır:
$$ \omega_\infty = \frac{2\sigma}{\sigma + \sqrt{\sigma^2 - 1}} = \frac{2(\kappa + 1)}{\kappa - 1} \cdot \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} = \frac{2(\kappa + 1)}{(\sqrt\kappa + 1)^2} , $$
burada $\sigma + \sqrt{\sigma^2 - 1} = (\sqrt\kappa + 1)/(\sqrt\kappa - 1)$ eşitliği @thm:itm-cg-chebyshev ispatından gelir. Dolayısıyla $\beta_\infty = \omega_\infty - 1 = (\kappa - 2\sqrt\kappa + 1)/(\sqrt\kappa + 1)^2 = \bigl( (\sqrt\kappa - 1)/(\sqrt\kappa + 1) \bigr)^2$ olur. $\gamma = 2/(\mu + L) = 2/(\mu(\kappa + 1))$ ile $\alpha_\infty = \omega_\infty \gamma = 4/(\mu(\sqrt\kappa + 1)^2) = 4/(\sqrt L + \sqrt\mu)^2$ bulunur.
:::

::: solution exr:nest-one-variable
1. Burada $\nabla f(y) = y$ olduğundan $x_{k+1} = y_k - y_k/L = \theta y_k$ olur; $\theta = 1 - 1/\kappa$ ve $y_k = (1 + \beta) x_k - \beta x_{k-1}$. Buradan $x_{k+1} = \theta(1 + \beta) x_k - \theta\beta x_{k-1}$ çıkar.
2. $r = 1 - 1/s$ yazın. O zaman $\theta = (1 - 1/s)(1 + 1/s)$ ve $\beta = (1 - 1/s)/(1 + 1/s)$ olur, dolayısıyla $\theta\beta = r^2$ ve $\theta(1 + \beta) = (1 - 1/s)(1 + 1/s) \cdot 2/(1 + 1/s) = 2r$. Karakteristik polinom $z^2 - 2rz + r^2 = (z - r)^2$'dir ve $r$ çift katlı köküne sahiptir. Yani $x_k = (A + Bk) r^k$. $x_0 = 1$ ile $A = 1$ bulunur; $x_1 = \theta x_0 = (1 - 1/s)(1 + 1/s)$ ile $(1 + B) r = r(1 + 1/s)$ bulunur, dolayısıyla $B = 1/s$ ve $x_k = (1 + k/s)(1 - 1/s)^k$.
3. $\kappa = 100$ için $f(x_k) = \frac12 \bigl( (1 + k/10) \, 0.9^k \bigr)^2$ olur. Bu değer $k = 83$ için $1.10 \cdot 10^{-6}$, $k = 84$ için $9.08 \cdot 10^{-7}$'dir; dolayısıyla en küçük $k$ değeri $84$'tür. @eq:gdes-valley içinde $x$ koordinatında $\mu = 1$, $y$ koordinatında $L = \kappa$ vardır. Yöntem her koordinata ayrı ayrı etki eder. $1/L$ adımı, $y_k$ vektörünün $y$ koordinatını $1 - L/L = 0$ ile çarpar; dolayısıyla $k \ge 1$ için her $x_k$ vektörünün $y$ koordinatı $0$'dır. Bu yüzden vadide $f(x_k)$, $k \ge 1$ için bu alıştırmadaki değere eşittir.
:::

::: solution exr:nest-t-identity
Tanımdan $2t_{k+1} - 1 = \sqrt{1 + 4t_k^2}$ olur. Karesini alın: $4t_{k+1}^2 - 4t_{k+1} + 1 = 1 + 4t_k^2$, sonra $4$'e bölün. Ayrıca şu eşitlik geçerlidir:
$$ t_{k+1} - t_k = \frac12 + \frac{\sqrt{1 + 4t_k^2} - 2t_k}{2} = \frac12 + \frac{1}{2 \bigl( \sqrt{1 + 4t_k^2} + 2t_k \bigr)} . $$
$t_k \ge (k + 2)/2 \to \infty$ olduğundan son terim $0$'a yakınsar, yani $t_{k+1} - t_k \to \frac12$. İlk $k$ farkın ortalaması da aynı limite yakınsar, dolayısıyla $(t_k - t_0)/k \to \frac12$ ve $t_k/k \to \frac12$. Son olarak şu elde edilir:
$$ k(1 - m_k) = \frac{k}{t_{k+1}} \bigl( t_{k+1} - t_k + 1 \bigr) \to 2 \cdot \frac32 = 3 . $$
Sayısal olarak $k(1 - m_k)$ değeri $k = 10$ için $2.18$, $k = 100$ için $2.86$, $k = 1000$ için $2.98$'dir. $k/(k + 3)$ momentumunda $k(1 - m_k) = 3k/(k + 3)$ olur ve bu da $3$'e yakınsar. Yani iki momentum $1/k$ cinsinden birinci mertebeye kadar uyuşur ve ikisi de $1$'e yakınsar.
:::

::: solution exr:nest-worst-smooth
@prop:nest-worst-function önermesinin 1. maddesi gereğince $f_n(x) = \frac12 x^{\mathsf T} A_n x - b^{\mathsf T} x$ ve $A_n = \frac{L}{4} T_n$'dir; dolayısıyla Hesse matrisi sabit $A_n$ matrisidir ve $\nabla f_n(x) = A_n x - b$ olur. $x^{\mathsf T} T_n x = x_1^2 + \sum_{i=1}^{n-1} (x_i - x_{i+1})^2 + x_n^2$ formu kareler toplamıdır, yani en az $0$'dır. $(s - t)^2 \le 2s^2 + 2t^2$ ile her $(x_i - x_{i+1})^2$ karesi en çok $2x_i^2 + 2x_{i+1}^2$ olur. Sonra her $x_i^2$ için toplam katsayı en çok $4$'tür: göründüğü iki karenin her birinden iki, uçlarda ise $2 + 1$. Dolayısıyla $0 \le x^{\mathsf T} T_n x \le 4 \lVert x \rVert^2$ ve $0 \le x^{\mathsf T} A_n x \le L \lVert x \rVert^2$ olur; simetrik $A_n$ matrisinin özdeğerleri $[0, L]$ aralığındadır. Hesse matrisi pozitif yarı tanımlıdır, yani $f_n$ dışbükeydir. Gradyan için $\lVert \nabla f_n(x) - \nabla f_n(y) \rVert = \lVert A_n (x - y) \rVert \le L \lVert x - y \rVert$ olur, çünkü simetrik bir matrisin normu özdeğerlerinin en büyük modülüdür. Dolayısıyla $f_n$ L-pürüzsüzdür (@def:cvxf-l-smooth).
:::

::: solution exr:nest-chebyshev-steps
$q(\lambda) = \prod_{j=1}^k (1 - \lambda/\lambda_j)$ polinomu $k$ dereceli, $\lambda_1, \dots, \lambda_k$ köklü ve $0$ noktasında $1$ değerlidir. $c_k$ polinomunun kökleri ve $0$ noktasındaki değeri aynıdır, dolayısıyla $c_k / q$ sabittir ve $1$'e eşittir. @eq:nest-poly gereğince $t$ adımlı bir gradyan adımı hatayı $I - tA$ ile çarpar. Bu matrisler değişmeli olduğundan, kesin aritmetikte sıranın önemi yoktur.

$\mu = 1$, $L = 100$ ve $k = 8$ için kökler $\lambda_j = 50.5 - 49.5\cos\bigl( (2j - 1)\pi/16 \bigr)$ olur:
$$ 1.951 , \quad 9.342 , \quad 23.00 , \quad 40.84 , \quad 60.16 , \quad 78.00 , \quad 91.66 , \quad 99.05 . $$
En büyük adım $1/1.951 \approx 0.513$'tür; bu, $1/L$ değerinin yaklaşık $51$ katı ve gradyan inişinin $2/L$ sınırının $26$ katıdır. $\lambda = 100$ bileşenini $\lvert 1 - 100/1.951 \rvert \approx 50.3$ ile çarpar. Öbür adımlar çarpımı $1/T_8(\sigma) = 0.386$ değerine geri getirir.

Kayan noktalı aritmetikte her adım bir yuvarlama hatası ekler ve sonraki adımlar onu kendi çarpanlarıyla çarpar. Büyük adımlar öne gelirse ara hatalar büyür. $\lambda_j$ değerlerinin artan sırasında, $[1, 100]$ üzerindeki kısmi çarpımların en büyük değeri bir, iki, üç ve dört adımdan sonra sırasıyla $50.3$, $488$, $1630$ ve $2360$'tır. Büyük $k$ için bu sayılar hızla büyür ve çarptıkları yuvarlama hataları son hatayı aşabilir. Büyük ve küçük adımları karıştıran sıralar kısmi çarpımları küçük tutar. Chebyshev yinelemesinin üç terimli indirgeme bağıntısı bu çarpanları hiç oluşturmadığı için sorunu önler.
:::

::: solution exr:nest-heavy-ball-proof
$Q$, $Q^{\mathsf T} A Q = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ olacak şekilde ortogonal olsun. $\operatorname{diag}(Q, Q)$ ile yapılan benzerlik dönüşümü ve $i$ ile $n + i$ koordinatlarını yan yana getiren bir permütasyon, $T$ matrisini @eq:nest-block içindeki $M(\lambda_i)$ bloklarıyla blok köşegen yapar. Böylece $T$ matrisinin özdeğerleri, $\lambda = \lambda_1, \dots, \lambda_n$ için @eq:nest-char denkleminin kökleridir.

$s = \sqrt{L} + \sqrt{\mu}$ ve $d = \sqrt{L} - \sqrt{\mu}$ yazın; $\alpha = 4/s^2$ ve $\beta = d^2/s^2$ olur. $s^2 + d^2 = 2(L + \mu)$ olduğundan ortadaki katsayı $c(\lambda) = 1 + \beta - \alpha \lambda = (2(L + \mu) - 4\lambda)/s^2$ olur. $\lambda = \mu$ için bu $2(L - \mu)/s^2 = 2d/s = 2\sqrt{\beta}$, $\lambda = L$ için $-2\sqrt{\beta}$'dır. $c$ doğrusal olduğundan $[\mu, L]$ üzerinde $\lvert c(\lambda) \rvert \le 2\sqrt{\beta}$ olur ve diskriminant $c(\lambda)^2 - 4\beta$ en çok sıfırdır. Sıfırsa polinomun $c(\lambda)/2 = \pm\sqrt{\beta}$ çift katlı kökü vardır. Negatifse kökler $\frac12 \big( c(\lambda) \pm i \sqrt{4\beta - c(\lambda)^2} \big)$ olur ve modülünün karesi $\frac14 \big( c(\lambda)^2 + 4\beta - c(\lambda)^2 \big) = \beta$'dır. Yani $T$ matrisinin her özdeğerinin modülü $\sqrt{\beta}$'dır ve $d$ ile $s$ sayıları $\sqrt{\mu}$'ye bölününce $\rho(T) = d/s = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ olur.

Sınır için $\varepsilon > 0$ alın. Gelfand formülüne (@thm:man-gelfand) göre $\lVert T^k \rVert^{1/k} \to \rho(T)$ olur; dolayısıyla $k \ge K$ için $\lVert T^k \rVert \le (\rho(T) + \varepsilon)^k$ olacak şekilde bir $K$ vardır. $C$, $1$ ile $k < K$ için $\lVert T^k \rVert / (\rho(T) + \varepsilon)^k$ sayılarının en büyüğü olsun. O zaman her $k$ için $\lVert T^k \rVert \le C (\rho(T) + \varepsilon)^k$ olur. $(e_k, e_{k-1}) = T^k (e_0, e_0)$ ve $\lVert (e_0, e_0) \rVert = \sqrt{2} \lVert e_0 \rVert$ olduğundan $\lVert e_k \rVert \le \sqrt{2} \, C (\rho(T) + \varepsilon)^k \lVert e_0 \rVert$ buluruz. $C_\varepsilon = \sqrt{2} \, C$ alın. Sabit yalnızca $T$ matrisine, yani $A$, $\alpha$ ve $\beta$ değerlerine bağlıdır, $x_0$'a bağlı değildir.

$\varepsilon$ değerinin gerekli olduğunu görmek için $\lVert v \rVert = 1$ olmak üzere $A v = L v$ ve $e_0 = v$ alın. O zaman $e_k = a_k v$ ve $a_{k+1} = c(L) a_k - \beta a_{k-1}$ olur; burada $c(L) = -2r$, $\beta = r^2$ ve $r = \sqrt\beta$. $(z + r)^2$ karakteristik polinomunun $-r$ çift katlı kökü vardır, dolayısıyla $a_k = (A' + B'k)(-r)^k$ olur. $a_0 = 1$ ile $A' = 1$, $a_{-1} = 1$ ile $(1 - B')/(-r) = 1$ bulunur, yani $B' = 1 + r$. Böylece şu elde edilir:
$$ a_k = \bigl( 1 + (1 + r) k \bigr) (-r)^k . $$
$\kappa = 100$ için bu, @sec:nest-link-c1 kısmındaki $(1 + 20k/11)(-9/11)^k$ polinomudur. $\lVert e_k \rVert / (r^k \lVert e_0 \rVert) = 1 + (1 + r)k$ oranı sınırsızdır, dolayısıyla hiçbir $C \rho(T)^k$ sınırı geçerli değildir.
:::

::: solution exr:nest-lower-convex-proof
$m = 2k + 1$ olsun, $P : \mathbb{R}^n \to \mathbb{R}^m$ ilk $m$ koordinatı tutsun ve $f(x) = f_m(P(x - x_0))$ alın. Hesse matrisi sol üst köşede $A_m$, başka yerde sıfırdır; dolayısıyla $f$, @prop:nest-worst-function önermesinin 2. maddesi gereğince dışbükey ve L-pürüzsüzdür. En küçük değeri $f^* = f_m^*$'dır ve $x^* = x_0 + (x^*_1, \dots, x^*_m, 0, \dots, 0)$ noktasında ulaşılır; burada $x^*_i = 1 - i/(m+1)$, 3. maddedeki $f_m$ fonksiyonunun minimum noktasıdır.

1. Sıfırlar. $f$ fonksiyonunun $x_0 + z$ noktasındaki gradyanı, $\nabla f_m(Pz)$ ve ardından $n - m$ sıfırdır. Kaydırılmış $y_j - x_0$ ve $x_k - x_0$ noktaları bu gradyanların germesinde yer alır, dolayısıyla @prop:nest-krylov-zeros ispatı bunlara kelimesi kelimesine uygulanır. Böylece $x_k - x_0$ vektörü $k + 1, \dots, n$ koordinatlarında sıfırdır.
2. $x_k$ noktasındaki değer. $u = P(x_k - x_0)$ olsun. 1. adım ve $k < m$ gereğince $u$ vektörünün $k$ koordinatından sonraki elemanları sıfırdır. @prop:nest-worst-function önermesinin 5. maddesi $f(x_k) = f_m(u) \ge f_k^* = \frac{L}{8} \big( \frac{1}{k+1} - 1 \big)$ verir.
3. Karşılaştırma. 3. madde gereğince $f^* = f_m^* = \frac{L}{8} \big( \frac{1}{2k+2} - 1 \big)$'dır, dolayısıyla $f(x_k) - f^* \ge \frac{L}{8} \big( \frac{1}{k+1} - \frac{1}{2(k+1)} \big) = \frac{L}{16 (k+1)}$. 4. madde gereğince $\lVert x_0 - x^* \rVert^2 = \sum_{i=1}^m (x^*_i)^2 \le \frac{m+1}{3} = \frac{2(k+1)}{3}$'tür. Böylece $\frac{3L \lVert x_0 - x^* \rVert^2}{32 (k+1)^2} \le \frac{3L}{32 (k+1)^2} \cdot \frac{2(k+1)}{3} = \frac{L}{16 (k+1)} \le f(x_k) - f^*$ olur; bu, @eq:nest-lower-convex eşitsizliğidir.
:::

::: solution exr:nest-convex-rate-proof
Önce @prop:nest-lyapunov ispatının adımlarını tam olarak yazalım.

Adım 1. $g = \nabla f(y)$ ve $y^+ = y - g/L$ olsun. @eq:cvxf-sufficient-decrease yeterli azalma eşitsizliği $f(y^+) \le f(y) - \frac{1}{2L} \lVert g \rVert^2$ verir ve @eq:cvxf-first-order eşitsizliği $f(x) \ge f(y) + \langle g, x - y \rangle$ verir. Çıkarın: $f(x) - f(y^+) \ge \langle g, x - y \rangle + \frac{1}{2L} \lVert g \rVert^2$. $g = -L(y^+ - y)$ olduğundan $\langle g, x - y \rangle = L \langle y^+ - y, y - x \rangle$ ve $\frac{1}{2L} \lVert g \rVert^2 = \frac L2 \lVert y^+ - y \rVert^2$ olur. Bu, @eq:nest-basic eşitsizliğidir.

Adım 2. $y = y_k$ ve $y^+ = x_{k+1}$ ile, @eq:nest-basic eşitsizliği $x_k$'ye ve $x^*$'a karşı şöyle yazılır:
$$ v_k - v_{k+1} \ge \frac L2 \lVert d \rVert^2 + L \langle d, y_k - x_k \rangle , \qquad -v_{k+1} \ge \frac L2 \lVert d \rVert^2 + L \langle d, y_k - x^* \rangle . $$
Birincisinin $s - 1 \ge 0$ ile çarpımı ile ikincisinin toplamı, 2. adımın eşitsizliğidir.

Adım 3. $s$ ile çarpmadan sonra sağ taraf $\frac L2 (s^2 \lVert d \rVert^2 + 2s \langle d, b \rangle) = \frac L2 (\lVert a \rVert^2 + 2 \langle a, b \rangle) = \frac L2 (\lVert a + b \rVert^2 - \lVert b \rVert^2)$ olur. @eq:nest-agd içindeki $y$ güncellemesi, $k$ yerine $k - 1$ yazılınca $t_k y_k = t_k x_k + (t_{k-1} - 1)(x_k - x_{k-1})$ verir. Böylece şu elde edilir:
$$ b = t_k x_k + (t_{k-1} - 1)(x_k - x_{k-1}) - (t_k - 1) x_k - x^* = t_{k-1} x_k - (t_{k-1} - 1) x_{k-1} - x^* = u_k , $$
ve $a + b = s x_{k+1} - s y_k + s y_k - (s - 1) x_k - x^* = u_{k+1}$ olur.

$E_1$ üzerindeki sınır. $t_0 = 1$ olduğundan $u_1 = x_1 - x^*$ ve $E_1 = \frac2L v_1 + \lVert x_1 - x^* \rVert^2$ olur. $y = y_0 = x_0$ ve $x = x^*$ ile @eq:nest-basic eşitsizliği şunu verir:
$$ -v_1 \ge \frac L2 \lVert x_1 - x_0 \rVert^2 + L \langle x_1 - x_0, x_0 - x^* \rangle = \frac L2 \bigl( \lVert x_1 - x^* \rVert^2 - \lVert x_0 - x^* \rVert^2 \bigr) . $$
$2/L$ ile çarpıp düzenleyin: $E_1 \le \lVert x_0 - x^* \rVert^2$.

Şimdi genel diziye geçelim. İspatı yeni diziyle tekrarlayın. 1. adım diziyi kullanmaz. 2. adım yalnızca $s = t_k \ge 1$ koşulunu kullanır; böylece $s - 1$ ağırlığı negatif olmaz. 3. adımda $s$ ile çarpmadan sonra sol taraf $s(s - 1) v_k - s^2 v_{k+1}$'dir. Şimdi $s(s - 1) = t_k^2 - t_k \le t_{k-1}^2$ ve $v_k \ge 0$ olduğundan şu elde edilir:
$$ t_{k-1}^2 v_k - t_k^2 v_{k+1} \ge s(s - 1) v_k - s^2 v_{k+1} \ge \frac L2 \bigl( \lVert u_{k+1} \rVert^2 - \lVert u_k \rVert^2 \bigr) . $$
$a + b$ ve $b$ için yapılan adlandırmalar yalnızca @eq:nest-agd içindeki $y_k$ güncellemesini kullanır ve bu güncelleme aynı biçimdedir. Böylece $E_{k+1} \le E_k$ olur ve $t_0 = 1$ olduğundan ayrıca $E_1 \le \lVert x_0 - x^* \rVert^2$ olur. Sonra $\frac2L t_{k-1}^2 v_k \le E_k \le \lVert x_0 - x^* \rVert^2$ eşitsizliği $f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2/(2 t_{k-1}^2)$ verir.

$t_k = (k + 2)/2$ için $t_0 = 1$, $t_k \ge 1$ olur ve şu eşitsizlik geçerlidir:
$$ t_{k+1}^2 - t_{k+1} = \frac{(k + 3)^2}{4} - \frac{k + 3}{2} = \frac{(k + 3)(k + 1)}{4} = \frac{(k + 2)^2 - 1}{4} \le t_k^2 . $$
Momentum $(t_k - 1)/t_{k+1} = (k/2)/((k + 3)/2) = k/(k + 3)$'tür. $t_{k-1} = (k + 1)/2$ ile sınır $L \lVert x_0 - x^* \rVert^2 \cdot 4/(2(k + 1)^2) = 2L \lVert x_0 - x^* \rVert^2/(k + 1)^2$ olur; bu, @thm:nest-convex-rate sınırıdır.
:::

::: solution exr:nest-strong-rate-proof
1. $s = \sqrt\kappa = 1/q$ yazın; $\beta = (1 - q)/(1 + q)$ ve $z_k = x_k + (s - 1)(x_k - x_{k-1})$ olur. O zaman $(1 + q) y_k = (1 + q) x_k + (1 - q)(x_k - x_{k-1})$ ve $x_k + q z_k = (1 + q) x_k + q(s - 1)(x_k - x_{k-1})$ olur. $q(s - 1) = 1 - q$ olduğundan ikisi uyuşur. Bu birinci özdeşliktir ve $z_k = (s + 1) y_k - s x_k$ verir. İkincisi için $z_{k+1} = s x_{k+1} - (s - 1) x_k$ ve $x_{k+1} = y_k - \nabla f(y_k)/L$ olduğundan $z_{k+1} = s y_k - (s/L) \nabla f(y_k) - (s - 1) x_k$ olur. Öbür tarafta $(1 - q) z_k + q y_k = (1 - q)(s + 1) y_k - (1 - q) s x_k + q y_k = s y_k - (s - 1) x_k$ olur, çünkü $(1 - q)(s + 1) = s - q$ ve $(1 - q)s = s - 1$. Son olarak $q/\mu = 1/(\sqrt\kappa \, \mu) = \sqrt\kappa/L = s/L$.
2. Açın: $\lVert (1 - q) a + q b \rVert^2 = (1 - q)^2 \lVert a \rVert^2 + 2q(1 - q) \langle a, b \rangle + q^2 \lVert b \rVert^2$. $2\langle a, b \rangle = \lVert a \rVert^2 + \lVert b \rVert^2 - \lVert a - b \rVert^2$ yazın. $\lVert a \rVert^2$ katsayısı $(1 - q)^2 + q(1 - q) = 1 - q$, $\lVert b \rVert^2$ katsayısı $q(1 - q) + q^2 = q$ olur ve $-q(1 - q) \lVert a - b \rVert^2$ kalır.
3. $y = y_k$, $z = z_k$ ve $g = \nabla f(y)$ yazın. İkinci özdeşliğe göre $z_{k+1} - x^* = w - \frac{q}{\mu} g$ olur; burada $w = (1 - q)(z - x^*) + q (y - x^*) = (y - x^*) + (1 - q)(z - y)$. $\frac{q^2}{2\mu} = \frac{1}{2L}$ olduğundan ve 2. madde gereğince şu elde edilir:
$$ \frac{\mu}{2} \lVert z_{k+1} - x^* \rVert^2 = \frac{\mu}{2} \Bigl( (1 - q) \lVert z - x^* \rVert^2 + q \lVert y - x^* \rVert^2 - q (1 - q) \lVert z - y \rVert^2 \Bigr) - q \langle g, w \rangle + \frac{1}{2L} \lVert g \rVert^2 . $$
$y$ noktasından $x^*$'a doğru uygulanan @eq:cvxf-strong-lower kuvvetli dışbükeylik eşitsizliği $-q \langle g, y - x^* \rangle \le q (f^* - f(y)) - \frac{q\mu}{2} \lVert y - x^* \rVert^2$ verir. Birinci özdeşlik $z - y = (y - x_k)/q$ verir, dolayısıyla $y$ noktasından $x_k$'ye doğru uygulanan dışbükeylik $-q (1 - q) \langle g, z - y \rangle = (1 - q) \langle g, x_k - y \rangle \le (1 - q)(f(x_k) - f(y))$ verir. Bu sınırları $f(x_{k+1}) - f^* \le f(y) - f^* - \frac{1}{2L} \lVert g \rVert^2$ ile toplayın:
$$ \Phi_{k+1} \le \bigl( 1 - q - (1 - q) \bigr) f(y) - (1 - q) f^* + (1 - q) f(x_k) + (1 - q) \frac{\mu}{2} \lVert z - x^* \rVert^2 - \frac{\mu}{2} q (1 - q) \lVert z - y \rVert^2 . $$
$\lVert g \rVert^2$ ve $\lVert y - x^* \rVert^2$ terimleri birbirini götürür ve $f(y)$ katsayısı $0$'dır. Geriye $(1 - q) \Phi_k - \frac{\mu}{2} q (1 - q) \lVert z - y \rVert^2 \le (1 - q) \Phi_k$ kalır.
4. $\nabla f(x^*) = 0$ olan $x^*$ noktasında kuvvetli dışbükeylik $f(x_0) \ge f^* + \frac{\mu}{2} \lVert x_0 - x^* \rVert^2$ verir. Dolayısıyla $\Phi_0 \le 2(f(x_0) - f^*)$ olur ve $1 - q \le e^{-q}$ ile $k \ge \sqrt\kappa \log(2(f(x_0) - f^*)/\varepsilon)$ olduğunda sınır $\varepsilon$ değerinin altındadır. $\kappa = 100$ ile $(1, 1)$ noktasından başlayan vadide $f(x_0) - f^* = 50.5$'tir; $10 \log(1.01 \cdot 10^8) \approx 184.3$ olduğundan $185$ adım yeter. Kesin $\Phi_0 = 51.5$ değeri $178$ verir. Yöntem $84$ adım ister. Bu kuadratik fonksiyonda yavaş koordinatın hatası @exr:nest-one-variable gereğince $(1 + k/10) \, 0.9^k$'dir, yani $f$ değeri bir polinom çarpanı farkıyla adım başına $0.81 = (1 - q)^2$ çarpanıyla düşer. Sınırın çarpanı $1 - q$'dur ve sınıfın her fonksiyonu için geçerlidir.
:::

::: solution exr:nest-nesterov-1983
1. Arama $h_{k-1}$ değerinden başlar ve yalnızca yarıya böler, dolayısıyla $h_k \le h_{k-1}$ olur. İniş lemması gereğince $h \le 1/L$ olduğunda $f(y - hg) \le f(y) - h \lVert g \rVert^2 + \frac{L h^2}{2} \lVert g \rVert^2 \le f(y) - \frac h2 \lVert g \rVert^2$ olur. Yani $1/L$'yi aşmayan her $h$ kabul edilir. $h_{k-1} \le 1/L$ ise $h_k = h_{k-1}$ olur. Aksi hâlde yarılama, $1/L$'yi aşmayan ve $1/(2L)$'den büyük olan ilk $h$ değerine ulaşır ve orada ya da daha önce durur. Dolayısıyla $h_k \ge \min(h_{k-1}, 1/(2L))$ ve tümevarımla $h_k \ge \min(h_{-1}, 1/(2L))$ olur.
2. $y^+ = y - hg$ ile test koşulu $f(y^+) \le f(y) - \frac{1}{2h} \lVert y^+ - y \rVert^2$ verir ve dışbükeylik, $g = -(y^+ - y)/h$ ile $f(x) \ge f(y) + \langle g, x - y \rangle$ verir. Böylece @eq:nest-basic, $L$ yerine $1/h$ konarak geçerlidir:
$$ f(x) - f(y^+) \ge \frac{1}{2h} \lVert y^+ - y \rVert^2 + \frac1h \langle y^+ - y, y - x \rangle . $$
$h = h_k$ alınıp $2h_k$ ile çarpılarak @prop:nest-lyapunov ispatının 2. ve 3. adımları şunu verir:
$$ 2h_k t_{k-1}^2 v_k - 2h_k t_k^2 v_{k+1} \ge \lVert u_{k+1} \rVert^2 - \lVert u_k \rVert^2 . $$
$E_{k+1} \le E_k$ elde etmek için $2h_k t_{k-1}^2 v_k \le 2h_{k-1} t_{k-1}^2 v_k$, yani $h_k \le h_{k-1}$ gerekir. Adımların artmaması gereken yer burasıdır. $h_k$, $h_{k-1}$'den büyük olsaydı $v_k$ değerinin enerjideki ağırlığı yükselir ve enerji artabilirdi. İlk adım daha önceki gibi $E_1 = 2h_0 v_1 + \lVert x_1 - x^* \rVert^2 \le \lVert x_0 - x^* \rVert^2$ verir.
3. $2h_{k-1} t_{k-1}^2 v_k \le \lVert x_0 - x^* \rVert^2$ eşitsizliğinden, $h_{k-1} \ge 1/(2L)$ ve $t_{k-1} \ge (k + 1)/2$ ile şu elde edilir:
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2 h_{k-1} t_{k-1}^2} \le \frac{4L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} , $$
bu, @thm:nest-convex-rate sınırının iki katıdır. Her adım en az bir deneme noktasını test eder. Her ek test adımı yarıya böler ve adımlar $1/(2L)$ değerinin üstünde kalır, dolayısıyla bütün çalışma boyunca ek testlerin sayısı en çok $\log_2(2L h_{-1})$'dir. Yöntem adım başına bir gradyan ve yaklaşık bir fonksiyon değeri hesabına mal olur.
:::

::: solution exr:nest-polyak-1964
1. Yöntem, $\Psi(x, x') = \bigl( x - \alpha\nabla f(x) + \beta(x - x'), x \bigr)$ için $(x_{k+1}, x_k) = \Psi(x_k, x_{k-1})$ biçimindedir. $f$ iki kez sürekli türevlenebilir olduğundan $\Psi$, $(x^*, x^*)$ yakınında sürekli türevlenebilirdir, bu noktayı sabit tutar ve oradaki türevi şudur:
$$ T = \begin{pmatrix} (1 + \beta) I - \alpha H & -\beta I \\ I & 0 \end{pmatrix} , \qquad H = \nabla^2 f(x^*) , $$
bu, $A = H$ olan kuadratik fonksiyonun @eq:nest-pair matrisidir.
2. @thm:nest-heavy-ball-quadratic gereğince $\rho(T) = r$'dir. $\varepsilon > 0$ ve $\rho' = r + \varepsilon/2$ olsun. Gelfand formülüne göre $\lVert T^K \rVert \le \rho'^K$ olacak şekilde bir $K$ vardır. $\lVert w \rVert_* = \sum_{j=0}^{K-1} \lVert T^j w \rVert / \rho'^j$ normu $\lVert T w \rVert_* = \rho' \bigl( \lVert w \rVert_* - \lVert w \rVert + \lVert T^K w \rVert/\rho'^K \bigr) \le \rho' \lVert w \rVert_*$ eşitsizliğini sağlar. $w = (x, x') - (x^*, x^*)$ yazın. Türevin tanımına göre $\Psi(x, x') - (x^*, x^*) = T w + o(\lVert w \rVert)$ olur. Böylece $\lVert w \rVert_* \le \delta$ olduğunda $\lVert \Psi(x, x') - (x^*, x^*) \rVert_* \le (r + \varepsilon) \lVert w \rVert_*$ olacak şekilde bir $\delta > 0$ vardır. Bu yuvar kendi içine dönüşür ve bu yuvardaki bir başlangıçtan gelen yinelemeler $\lVert w_k \rVert_* \le (r + \varepsilon)^k \lVert w_0 \rVert_*$ sağlar. $\mathbb{R}^{2n}$ üzerindeki bütün normlar denk olduğundan $\lVert x_k - x^* \rVert \le C (r + \varepsilon)^k$ olur.
3. $\alpha = h^2$ ile $h = 2/(\sqrt L + \sqrt\mu)$ ve $1 - \beta = 4\sqrt{L\mu}/(\sqrt L + \sqrt\mu)^2$ bulunur. Böylece şu elde edilir:
$$ a = \frac{1 - \beta}{h} = \frac{2\sqrt{L\mu}}{\sqrt L + \sqrt\mu} = 2\sqrt\mu \cdot \frac{\sqrt\kappa}{\sqrt\kappa + 1} . $$
$\ddot x + a\dot x + \mu x = 0$ hareketinin üstleri $s = \bigl( -a \pm \sqrt{a^2 - 4\mu} \bigr)/2$'dir. $a \le 2\sqrt\mu$ için gerçek kısımları $-a/2$'dir, $a > 2\sqrt\mu$ için yavaş olan $-\sqrt\mu$'dan büyüktür. Yani $a = 2\sqrt\mu$ kritik sürtünmesi en hızlı azalmayı, $e^{-\sqrt\mu \, t}$ değerini verir. En iyi parametreler bu sürtünmeye çok yakın bir değer kullanır; bu değer kritik sürtünmenin $\sqrt\kappa/(\sqrt\kappa + 1)$ katıdır. Adım başına azalma yaklaşık $e^{-\sqrt\mu \, h} \approx 1 - 2/\sqrt\kappa$'dır, yani $r$ çarpanıdır.
:::

::: solution exr:nest-counts-kappa
Sayılar @sec:nest-strong kısmındakilerdir (`TestCountsKappa`):

| $\kappa$ | gradyan inişi | $\kappa$'ya oran | @alg:nest-agd-strong | $\sqrt\kappa$'ya oran |
| --- | --- | --- | --- | --- |
| $10$ | $63$ | $6.30$ | $23$ | $7.27$ |
| $100$ | $653$ | $6.53$ | $84$ | $8.40$ |
| $1000$ | $6558$ | $6.558$ | $275$ | $8.70$ |
| $10^4$ | $65609$ | $6.561$ | $880$ | $8.80$ |

İki yöntemde de $y$ koordinatı, @exr:nest-one-variable içindeki gibi, bir adımdan sonra $0$ olur; dolayısıyla sayılar $x$ koordinatından çıkar. Gradyan inişi $f(x_k) = \frac12 (1 - 1/\kappa)^{2k}$ verir, yani sayı yaklaşık $\kappa \log(5 \cdot 10^5)/2 = 6.561\kappa$ olur. Nesterov yöntemi $s = \sqrt\kappa$ ile $f(x_k) = \frac12 (1 + k/s)^2 (1 - 1/s)^{2k}$ verir. $k = cs$ ve büyük $s$ için bu yaklaşık $\frac12 (1 + c)^2 e^{-2c}$'dir ve $c - \log(1 + c) = 6.561$, yani $c \approx 8.85$ olduğunda $10^{-6}$ değerine ulaşır. Oranlar $6.561$ ve $8.85$ değerlerine yakınsar. İkinci oran, $(1 + k/s)^2$ polinom çarpanı yüzünden birincisinden büyüktür.
:::

::: solution exr:nest-logistic-restart
numpy ile `default_rng(0)` kullandık: önce $A$ ($1000 \times 20$), sonra $w_0$, sonra gürültü. O zaman $L = 0.3162$ olur; ridge terimi $\mu = 10^{-3}$ ve $\kappa \approx 316$ verir. Minimum noktasında Hesse matrisinin en küçük özdeğeri $0.0035$'tir. Elli Newton adımı, normu $10^{-16}$'nın altında bir gradyanla $f^* = 0.126439$ verir. Her yöntem $w = 0$ noktasından $3000$ adım çalıştı. $f - f^*$ farkının bundan sonra $\varepsilon$ değerinin altında kaldığı adım:

| $\varepsilon$ | gradyan inişi | @eq:nest-agd | yeniden başlatma |
| --- | --- | --- | --- |
| $10^{-4}$ | $217$ | $50$ | $26$ |
| $10^{-8}$ | $625$ | $373$ | $62$ |
| $10^{-12}$ | $1037$ | $940$ | $106$ |

$k = 100$ için farklar $1.8 \cdot 10^{-3}$, $8.9 \cdot 10^{-6}$ ve $3.0 \cdot 10^{-14}$'tür. Sade yöntem $k = 59$ adımında $1.65 \cdot 10^{-9}$ değerine ulaşır, ama sonra farkı $k = 72$ adımında $3.6 \cdot 10^{-5}$ değerine yükselir. Değerleri $3000$ adımın $878$ tanesinde yükselir. Momentumu $1$'e yakınsar; bu yüzden $f$ fonksiyonunun kuvvetli dışbükey olduğu minimum noktası yakınında, sürtünmesi çok az bir kütle gibi davranır ve salınır. Bu yüzden $\varepsilon$ altında kalmak için gereken adım sayısı, ilk kez altına inilen adımdan çok daha büyüktür ($10^{-8}$ için $59$, $10^{-12}$ için $327$). Yeniden başlatma, $f$ yükseldiğinde $t = 1$ ve $y = x$ yapar. @sec:nest-restart kısmındaki gibi $k$, $f$ değerinin yükseldiği adımı sayar. İlk yeniden başlatmalar $k = 28$, $64$ ve $100$ adımlarında olur ve $f(x_{k+1}) - f^*$ farkları $6.2 \cdot 10^{-6}$, $2.5 \cdot 10^{-9}$ ve $1.1 \cdot 10^{-12}$'dir: $36$ adımda yaklaşık üç basamak. Sonraki yeniden başlatmalar $10^{-15}$ yuvarlama düzeyi yakınında olur. Gradyan inişi $100$ adımda yaklaşık bir basamak kazanır. Yeniden başlatma, $\mu$ bilinmeden doğrusal bir hız elde eder.
:::

::: solution exr:nest-lean-t-sequence
$s = \sqrt{1 + 4t^2}$ olsun. $1 + 4t^2 \ge 0$ olduğundan `Real.sq_sqrt` ile $s^2 = 1 + 4t^2$ olur ve sol taraf $(s^2 - 1)/4 = t^2$'dir. `nlinarith` bunu $s^2 = 1 + 4t^2$ varsayımından bulur.

```lean
import Mathlib

theorem nest_t_sequence (t : ℝ) :
    ((1 + Real.sqrt (1 + 4 * t ^ 2)) / 2) ^ 2
      - (1 + Real.sqrt (1 + 4 * t ^ 2)) / 2 = t ^ 2 := by
  have h := Real.sq_sqrt (show (0 : ℝ) ≤ 1 + 4 * t ^ 2 by positivity)
  nlinarith [h]
```
:::
