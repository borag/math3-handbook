---
title: Türevi olmayan ölçütler
source: content/P7-mathematical-statistics/05-m-estimators/07-mzes-least-absolute.md
source_hash: "d6d89c80"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{sgn}(x - \theta)$ fonksiyonu sıçrar, bu yüzden ortanca klasik koşulları sağlamaz. Ama ölçütü dışbükeydir. Nils Lid Hjort ve David Pollard'ın ispatını izliyoruz [@hjortpollard1993].

## Karesel bir fonksiyona yakın dışbükey bir fonksiyon

::: theorem thm:mzes-convex-normal (Dışbükey ölçütler için limit dağılımları) {lean="none: Mathlib has no asymptotic theory of estimators"}
1. $A_n$, $\mathbb{R}^k$ üzerinde gerçek değerli rastgele dışbükey fonksiyonlar olsun ve şöyle yazılsın:
$$ A_n(h) = \tfrac12 h^{\mathsf T} V h + U_n^{\mathsf T} h + C_n + r_n(h) , $$ {#eq:mzes-quadratic}
Burada $V$ simetrik ve pozitif tanımlı, $U_n = O_P(1)$ ve $C_n$'ler rastgele sayılar olsun ve her $h$ için olasılıkta $r_n(h) \to 0$ olsun. $A_n(\hat h_n) \le \inf A_n + o_P(1)$ ise $\hat h_n = - V^{-1} U_n + o_P(1)$ olur.
2. $X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı gerçek değişkenler olsun. $\rho$, $\mathbb{R}$ üzerinde dışbükey olsun ve $\psi(u)$, $\rho$'nun $u$'daki sol ve sağ türevleri arasında bulunsun. $\lambda(s) = E \, \psi(X_1 - \theta_0 - s)$ olsun. $0$ yakınındaki bütün $s$ için $E \, \psi(X_1 - \theta_0 - s)^2 < \infty$ olduğunu, $\lambda(0) = 0$ olduğunu ve $\lambda$'nın $\lambda'(0) = -V < 0$ türevinin var olduğunu varsayın. $\sum_i \rho(X_i - \hat\theta_n) \le \inf_\theta \sum_i \rho(X_i - \theta) + o_P(1)$ ise şu sağlanır:
$$ \sqrt n \, (\hat\theta_n - \theta_0) \Rightarrow N \Big( 0, \frac{E \, \psi(X_1 - \theta_0)^2}{V^2} \Big) . $$ {#eq:mzes-location-law}
:::

::: proof
*Madde 1.* $A_n(h) - U_n^{\mathsf T} h - C_n$ fonksiyonları dışbükeydir ve her noktada $\frac12 h^{\mathsf T} V h$'ye yakınsar. @lem:mzes-convexity gereğince her $K$ için olasılıkta $\Delta_n = \sup \{ \lvert r_n(h) \rvert : \lvert h \rvert \le K \} \to 0$ olur. $a_n = - V^{-1} U_n$ olsun. $A_n$'nin karesel kısmı, $\frac12 (h - a_n)^{\mathsf T} V (h - a_n)$ artı $h$ içermeyen bir terimdir. $\lambda_1 > 0$, $V$'nin en küçük özdeğeri ve $0 < \delta < 1$ olsun. $\lvert a_n \rvert \le K - 1$ ise $\lvert h - a_n \rvert = \delta$ olan her $h$ için $A_n(h) - A_n(a_n) \ge \frac12 \lambda_1 \delta^2 - 2 \Delta_n$ olur. Bu sınır pozitifse, @eq:mzes-cone içindeki gibi, dışbükeylikten $\lvert h - a_n \rvert \ge \delta$ olan bütün $h$ için geçerlidir. Demek ki en çok $P(\lvert a_n \rvert > K - 1) + o(1)$ olasılıklı bir durum dışında $\lvert \hat h_n - a_n \rvert < \delta$'dır. $a_n = O_P(1)$ olduğundan bu, büyük $K$ ve yeterince büyük bütün $n$ için istediğimiz kadar küçüktür.

*Madde 2.* $Y_i = X_i - \theta_0$ ve $h = \sqrt n (\theta - \theta_0)$ olsun. $A_n(h) = \sum_i \big( \rho(Y_i - \frac{h}{\sqrt n}) - \rho(Y_i) \big)$ fonksiyonu dışbükeydir ve en alçak noktaları ölçütünkilerdir. $s = h/\sqrt n$ için $\rho(Y - s) - \rho(Y) = - \int_0^s \psi(Y - u) \, du = - s \psi(Y) + R$'dir; burada şu sağlanır:
$$ R = \int_0^s \big( \psi(Y) - \psi(Y - u) \big) \, du , \qquad 0 \le R \le \lvert s \rvert \, \lvert \psi(Y) - \psi(Y - s) \rvert , $$
çünkü $\psi$ azalmayandır. $R_i$, $Y_i$ için kalan olsun. Fubini teoremi gereğince $E R = - \int_0^s \lambda(u) \, du = \frac12 V s^2 + o(s^2)$'dir, dolayısıyla $\sum_i E R_i \to \frac12 V h^2$ olur. Toplamın varyansı en çok $n E R^2 \le h^2 E \lvert \psi(Y) - \psi(Y - s) \rvert^2$'dir. $s \downarrow 0$ iken $\psi(Y) - \psi(Y - s) \ge 0$ farkı azalarak bir $J \ge 0$ limitine gider. $\lambda(0) - \lambda(s)$ ortalaması $0$'a gider, bu yüzden hemen hemen kesin olarak $J = 0$'dır. Baskın yakınsaklıkla karenin ortalaması da $0$'a gider. $s \uparrow 0$ durumu aynıdır. Demek ki olasılıkta $\sum_i R_i \to \frac12 V h^2$ olur ve @eq:mzes-quadratic, $k = 1$, $C_n = 0$ ve $U_n = - \frac{1}{\sqrt n} \sum_i \psi(Y_i)$ ile sağlanır. 1. madde ve merkezî limit teoremi gereğince $\sqrt n (\hat\theta_n - \theta_0) = - U_n / V + o_P(1)$'in limit dağılımı @eq:mzes-location-law ile verilendir.
:::

Yalnızca $\psi$'nin $\lambda$ ortalaması bir türeve ihtiyaç duyar ve yalnızca bir noktada.

::: example ex:mzes-quantiles (Kantiller ve Huber kestiricisi)
*Kantiller.* $\psi(u) = \tau - \mathbf{1}\{u < 0\}$ olsun ve $F$ dağılım fonksiyonunun, $\tau$-kantili olan $\xi$'de $f(\xi) > 0$ türevi olsun. O zaman $\lambda(s) = \tau - P(X < \xi + s)$, $V = f(\xi)$ ve $E \psi^2 = \tau (1 - \tau)$ olur. Demek ki örneklem kantilinin limit dağılımının varyansı $\tau (1 - \tau) / f(\xi)^2$'dir. Bu, yalnızca bir noktada koşul isteyen biçimiyle @prop:sdist-quantile-asymptotic önermesidir. Ortancanın varyansı $1/(4 f(\xi)^2)$'dir. Bu, $N(0, 1)$ için $\frac\pi2 = 1.571$ ve Cauchy dağılımı için $\frac{\pi^2}{4} = 2.467$'dir.

*Huber kestiricisi.* $\psi(u) = \max(-k, \min(k, u))$ olsun ve $Y = X - \theta_0$'ın dağılımı simetrik olsun ve $\pm k$'de kütlesi olmasın. O zaman $V = P(\lvert Y \rvert < k)$'dir ve $V > 0$ ise limit dağılımının varyansı $E \min(Y^2, k^2) / V^2$'dir. $N(0, 1)$ ve $k = 1.345$ için bu $1/0.950$'dir. Demek ki normal veride Huber kestiricisi ortalamanın etkinliğinin $\%95$'ini korur.
:::

## Mutlak hataların en küçük toplamı

Gauss ve Markov teoremi, en küçük kareleri yalnızca doğrusal yansız kestiricilerle karşılaştırır (@thm:nlm-gauss-markov). Sıradaki kestirici doğrusal değildir.

::: example ex:mzes-lad (Mutlak hatalarla regresyon)
Sabit $z_i \in \mathbb{R}^k$ vektörleriyle $y_i = z_i^{\mathsf T} \beta_0 + e_i$ olsun. $e_i$ hataları bağımsızdır, dağılım fonksiyonları aynı $F$'dir, $F(0) = \frac12$'dir ve $F$'nin $0$'da $f(0) > 0$ türevi vardır. $Q$ pozitif tanımlı olmak üzere $\frac1n \sum_{i \le n} z_i z_i^{\mathsf T} \to Q$ ve $\max_{i \le n} \lvert z_i \rvert / \sqrt n \to 0$ olsun. $\hat\beta_n$, $\sum_i \lvert y_i - z_i^{\mathsf T} \beta \rvert$'nın bir en alçak noktası olsun. O zaman şu sağlanır:
$$ \sqrt n \, (\hat\beta_n - \beta_0) \Rightarrow N \Big( 0, \frac{1}{4 f(0)^2} Q^{-1} \Big) . $$ {#eq:mzes-lad-law}
*İspat.* $h = \sqrt n (\beta - \beta_0)$ ve $c_i = z_i^{\mathsf T} h / \sqrt n$ olsun ve $c = \max_i \lvert c_i \rvert$ olsun. O zaman $c \to 0$ olur. Dışbükey $A_n(h) = \sum_i (\lvert e_i - c_i \rvert - \lvert e_i \rvert)$ fonksiyonu, $R_i = 2 \int_0^{c_i} (\mathbf{1}\{e_i \le u\} - \mathbf{1}\{e_i \le 0\}) \, du$ olmak üzere, hemen hemen kesin olarak $\sum_i R_i - \sum_i c_i \operatorname{sgn}(e_i)$'dir. Demek ki $E R_i = 2 \int_0^{c_i} (F(u) - F(0)) \, du = f(0) c_i^2 + o(1) c_i^2$'dir; $c \to 0$ olduğundan buradaki $o(1)$ terimi $i$'ye göre düzgündür. Dolayısıyla $\sum_i E R_i \to f(0) \, h^{\mathsf T} Q h$ olur. Ayrıca $0 \le R_i \le 2 \lvert c_i \rvert \mathbf{1}\{\lvert e_i \rvert \le c\}$'dir, bu yüzden toplamın varyansı en çok $4 \sum_i c_i^2 \, P(\lvert e_1 \rvert \le c) \to 0$'dır. Demek ki @eq:mzes-quadratic, $V = 2 f(0) Q$ ve $U_n = - \frac{1}{\sqrt n} \sum_i z_i \operatorname{sgn}(e_i)$ ile sağlanır. $a \ne 0$ için $a^{\mathsf T} U_n$'nin terimlerinin $0$'a giden bir sınırı vardır ve varyans $a^{\mathsf T} Q a$'ya gider. @thm:lind-lindeberg-feller ve @thm:chf-cramer-wold gereğince $U_n \Rightarrow N(0, Q)$ olur. @thm:mzes-convex-normal teoreminin 1. maddesi $V^{-1} U_n$'nin limit dağılımını verir ve bu @eq:mzes-lad-law sonucudur.
:::

Hataların ortalaması $0$ ve varyansı $\sigma^2$ ise en küçük karelerin limit varyansı $\sigma^2 Q^{-1}$'dir. İkisi, ortanca ile ortalamada olduğu gibi (@prop:pest-median-efficiency), $1/(4 f(0)^2 \sigma^2)$ çarpanıyla ayrılır. Büyük bir $e_i$'nin şimdi sınırlı bir etkisi vardır, ama çok uzaktaki bir $z_i$ vektörü yine de bütün uyumu çekebilir. $z$ verildiğinde $y$'nin başka kantilleri için mutlak değerin yerine kontrol fonksiyonunu koyun [@koenker1978].

::: check chk:mzes-least-absolute
1. $(0, 1)$ üzerindeki düzgün dağılım ve $\frac12 e^{-\lvert x \rvert}$ yoğunluğu için ortancanın limit dağılımının varyansını hesaplayın.
2. @thm:mzes-convex-normal teoreminin 2. maddesi, değerleri $0$ ve $1$ olan hilesiz bir paranın ortancası için nerede başarısız olur?
3. @ex:mzes-lad içinde $k = 1$ ve $z_i = 2^i$ olsun. Hangi koşul sağlanmaz?
:::
