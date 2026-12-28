---
title: Çözümler
source: content/P7-mathematical-statistics/12-convolution-theorem/solutions.md
source_hash: "7a9e8578"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cvlm-opening
1. Kesim noktası $100^{-1/4} = 0.316$'dır. Demek ki $\bar X = 0.31$ için $T_n = 0$, $\bar X = 0.32$ için $T_n = 0.32$'dir.
2. Hayır. Şimdi $\sqrt n \, T_n$ ancak ve ancak $\lvert \sqrt n \bar X \rvert < 1$ ise $0$'dır. $\theta = 0$'da bunun olasılığı her $n$ için $0.683$'tür.
3. Yalnızca $\theta = 5$'te. Orada hatası $0$'dır. Başka her $\theta$'da ölçeklenmiş hatanın limit dağılımı yoktur.
:::

::: answer chk:cvlm-regular
1. $T_n + 1/\sqrt n$'nin ölçeklenmiş hatası, $T_n$'ninki artı $1$'dir. Demek ki düzenlidir ve limit dağılımı, $S \sim L$ ile $S + 1$'inkidir. $T_n + 1/n$ için eklenen sayı $1/\sqrt n \to 0$'dır. $L$ limit dağılımıyla düzenlidir.
2. Burada $s(x) = x$ ve $E_0 [a s] = b \, E X^4 = 3 b$'dir. Demek ki $b = \frac13$'tür. Varyans $\frac19 E X^6 = \frac{15}{9} = 1.667$'dir ve $1$'den büyüktür.
3. Yeni hedefe göre hata her $h$ için $- \sqrt n \, (\psi(\theta_0 + h/\sqrt n) - \psi(\theta_0)) \to - \dot\psi h = 0$'dır. Demek ki $L$, $0$'daki $1$ kütlesidir.
:::

::: answer chk:cvlm-convolution
1. Hayır. Burada $\Sigma = 1$'dir, dolayısıyla $e^{u^2/2} \varphi_L(u)$ $M$'nin karakteristik fonksiyonu olmalıdır ve bunun mutlak değeri en çok $1$'dir. Ama $u \to \infty$ iken $\frac{e^{u^2/2}}{1 + u^2} \to \infty$ olur.
2. Limitte $S = \dot\psi I^{-1} \Delta + R$'dir. Demek ki $\Delta$ verildiğinde $S$'nin dağılımı, $\dot\psi I^{-1} \Delta$ kadar ötelenmiş $M$'dir. Bu, yalnızca $\dot\psi = 0$ ise $\Delta$'nın bütün değerleri için aynıdır. Bu durumda $S = R$'dir ve ikisi her düzenli kestirici için bağımsızdır.
3. Adım 2'de. Orada $S_n$'nin $\theta_0 + h/\sqrt n$ altındaki limit dağılımının yerine $L$'nin bir ötelemesi konur.
:::

::: answer chk:cvlm-anderson
1. Hayır. $(1, 0)$ ve $(0, 2)$ noktalarının kaybı $1$'dir. Ortadaki $(\frac12, 1)$ noktasının kaybı $\frac32$'dir. Demek ki $\{\ell \le 1\}$ dışbükey değildir.
2. @ex:cvlm-interval örneğine göre birinci olasılık, $W$'nin iki değerinin her biri için $0.477$'dir. İkincisi $0.683$'tür.
3. Son adım. $\theta$ ve $-\theta$ için kütlelerin çarpımı yine sınırlanmıştır, ama iki kütle eşit değildir.
:::

::: answer chk:cvlm-gaussian-minimax
1. Burada $Z \sim N(0, \frac14)$'tür, dolayısıyla minimaks risk $\frac12 \sqrt{2/\pi} = 0.399$'dur.
2. Merkez, $a = 3$. Kayıp çanak biçimlidir, dolayısıyla @eq:cvlm-posterior-loss uygulanır.
3. Anderson lemmasında. Lemma, normal bir önselle Bayes riski için ve $r_\tau \le E \, \ell(Z)$ için kullanılır.
:::

::: answer chk:cvlm-local-minimax
1. $h$'deki ölçeklenmiş hata $- h$'ye gider, dolayısıyla riskin limiti $h^2$'dir. Bütün sonlu kümeler üzerinden supremum $\infty$'dur.
2. Hayır. $\psi(\theta_0)$ sabitinin $h = 0$'daki kaybı $\ell(0)$'dır ve bu, kaybın en küçük değeridir.
3. $\dot\psi \ne 0$ için $P(Z \ne 0) = 1$'dir, dolayısıyla sınır $1$'dir: hiçbir kestirici hedefi tutturmaz. $\dot\psi = 0$ için sınır $0$'dır.
:::

::: answer chk:cvlm-efficient
1. Evet. $\sqrt n \, (T_n - \bar X) = n^{-1/4} \to 0$'dır, dolayısıyla $T_n$, @eq:cvlm-efficient eşitliğini sağlar.
2. Etkin skor $s_1$'dir. Sınır iki durumda da $I_{11}^{-1}$'dir, dolayısıyla bedeli yoktur.
3. $\psi(\theta) = \cos \theta$ için ve $\psi(0) = 1$, $\dot\psi(0) = 0$ olan başka her $\psi$ için, çünkü olasılıkta $\sqrt n \, (\cos T_n - 1) \to 0$ olur. $\dot\psi = 0$ olduğundan sınır $\Sigma = 0$'dır.
:::

::: answer chk:cvlm-superefficiency
1. Kestirici, $Y \sim N(10, 1)$ olmak üzere, yalnızca $\lvert Y \rvert < 3.16$ ise $\bar X$'ten farklıdır. Bunun olasılığı $10^{-10}$'dan küçüktür.
2. $T_n = \psi(\theta_0)$ sabiti. $\theta_0 + h/\sqrt n$ altında ölçeklenmiş hatası $- \dot\psi h = 0$'a gider.
3. Hayır. Stein özdeşliği gereğince birinci koordinatın riski şudur:
$$ 1 + E_h \, \frac{5 X_1^2 - 2 \lvert X \rvert^2}{\lvert X \rvert^4} . $$
$h = (t, 0, 0)$ ve büyük $t$ için bu yaklaşık $1 + \frac{3}{t^2} > 1$'dir.
:::

::: answer chk:cvlm-computing
1. Örneğin $S = \frac12 \Delta$ olan $\frac12 \bar X$.
2. Hatalar yarıya iner.
3. Küçük bir $E S^2$, $0$'daki Hodges kestiricisi gibi, düzenli olmayan bir kestiriciden de gelebilir. $E R^2$ ise düzenli bir kestiricinin sınırdan ne kadar uzak olduğunu doğrudan gösterir. $R$ küçükse onun simülasyondan gelen değerinin hatası küçüktür.
:::

::: answer chk:cvlm-beyond
1. $E_P g = 0$ ve $E_P g^2 = 1$'dir. Demek ki $E_P [(x - \mu_P) g] = E_P [(x - q) g] = E_P \lvert x - q \rvert$ ve $v_g = (E_P \lvert x - q \rvert)^2$'dir.
2. $(1 + tg) \, dP$ dağılımı aynı merkeze göre simetrik olmalıdır. Demek ki $g$ de ona göre simetriktir.
3. $c \to \infty$ limiti için. $\varphi_L$ fonksiyonu bütün $g_c$'ler için aynı olmalıdır.
:::

## Alıştırmalar

::: solution exr:cvlm-median
$X_1, \ldots, X_n$'nin ortancası, $\theta$ artı $X_1 - \theta, \ldots, X_n - \theta$'nın ortancasıdır. Bunlar bağımsızdır ve dağılımları $N(0, 1)$'dir. Demek ki $T_n - \theta$'nın $\theta$ altındaki dağılımı $\theta$'ya bağlı değildir. Özel olarak $\sqrt n \, (T_n - \theta_0 - h/\sqrt n)$'nin $\theta_0 + h/\sqrt n$ altındaki dağılımı, $\sqrt n \, T_n$'nin $\theta = 0$ altındaki dağılımıdır.

$p = \frac12$ ve ortancadaki $\frac{1}{\sqrt{2\pi}}$ yoğunluğuyla @prop:sdist-quantile-asymptotic gereğince bu, $N(0, \frac14 \cdot 2\pi) = N(0, \frac\pi2)$'ye yakınsar. Bu, her $h$ ve $\theta_0$ için aynı dağılımdır.
:::

::: solution exr:cvlm-constant
Ölçeklenmiş hata $- \sqrt n \, (\psi(\theta_0 + h/\sqrt n) - \psi(\theta_0))$ sayısıdır. @eq:cvlm-target gereğince $- \dot\psi h$'ye gider. Demek ki limit dağılımı $- \dot\psi h$'deki $1$ kütlesidir. Bu, ancak ve ancak $\dot\psi = 0$ ise bütün $h$'ler için aynıdır. Yalnızca o zaman $T_n$ düzenlidir ve $L$, $0$'daki $1$ kütlesidir.
:::

::: solution exr:cvlm-square
Burada $\dot\psi = 2 \theta_0 = 0$ ve $I = 1$'dir, dolayısıyla $\Sigma = 0$'dır. $\theta = h/\sqrt n$ ve $Y = \sqrt n \bar X \sim N(h, 1)$ olsun. O zaman şu sağlanır:
$$ \sqrt n \, (\bar X^2 - \theta^2) = \frac{Y^2 - h^2}{\sqrt n} \to 0 \quad \text{olasılıkta}. $$
Demek ki $\bar X^2$, $0$'da $N(0, 0)$ limit dağılımıyla düzenlidir ve sınıra ulaşır.

$n$ çarpanıyla hata her $n$ için $Y^2 - h^2$'dir. Dağılımı, $U \sim N(0, 1)$ ile $(U + h)^2 - h^2 = U^2 + 2 h U$'nunkidir. Bu dağılım $h$'ye bağlıdır: varyansı $2 + 4 h^2$'dir.
:::

::: solution exr:cvlm-poisson
Skor $s(x) = \frac{x}{\theta_0} - 1$'dir, dolayısıyla $I = \frac{\theta_0}{\theta_0^2} = \frac{1}{\theta_0}$ ve $\Sigma = \theta_0$'dır. Sınır, $Z \sim N(0, \theta_0)$ ile $E \lvert Z \rvert = \sqrt{2 \theta_0/\pi}$'dir. $\theta_0 = 2$ için $1.128$'dir.
:::

::: solution exr:cvlm-weights
$T_n = (1 + \frac1n) \bar X$ ve $\sqrt n \, (T_n - \bar X) = \bar X/\sqrt n$'dir. $\theta_0$ altında $\bar X$ ortalaması olasılıkta $\theta_0$'a gider, dolayısıyla bu fark $0$'a gider. O zaman $\bar X$, @eq:cvlm-efficient eşitliğini sağladığından $T_n$ de sağlar.

İkinci ağırlıklarla $\sqrt n \, (T_n - \bar X) = \bar X$'tir ve bu, $\theta_0$ altında olasılıkta $\theta_0$'a gider. Bitişiklik gereğince her $\theta_0 + h/\sqrt n$ altında da böyledir. Demek ki ölçeklenmiş hatanın limit dağılımı her $h$ için $N(\theta_0, \Sigma)$'dır. Kestirici düzenlidir ve $M$, $\theta_0$'daki $1$ kütlesidir. Yalnızca $\theta_0 = 0$ ise asimptotik etkindir.
:::

::: solution exr:cvlm-half
$m_1$ ve $m_2$ iki yarının ortalamaları, $\theta$ da gerçek parametre olsun. $U_i = \sqrt{n/2} \, (m_i - \theta)$ değişkenleri bağımsızdır ve dağılımları $N(0, 1)$'dir. $T_n = m_1$'in ölçeklenmiş hatası $\sqrt 2 \, U_1$'dir. Demek ki dağılımı her $\theta$ için $L = N(0, 2)$'dir. $\Sigma = 1$ olduğundan @eq:cvlm-convolution, $M = N(0, 1)$ verir.

$\theta = \theta_0$ olsun. O zaman şunlar sağlanır:
$$ \begin{aligned} \Delta_n &= \sqrt n \, (\bar X - \theta_0) = \frac{U_1 + U_2}{\sqrt 2} , \\ R &= \sqrt 2 \, U_1 - \Delta_n = \frac{U_1 - U_2}{\sqrt 2} = \frac{\sqrt n}{2} (m_1 - m_2) . \end{aligned} $$
$(R, \Delta_n)$ çifti normaldir ve kovaryansı $\frac12 (1 - 1) = 0$'dır. Demek ki her çift $n$ için $R$ ve $\Delta_n$ bağımsızdır.
:::

::: solution exr:cvlm-log-concave
1. $f(x) = p(x) \mathbf{1}\{x + \theta \in C\}$, $g(x) = p(x) \mathbf{1}\{x - \theta \in C\}$ ve $q(x) = p(x) \mathbf{1}\{x \in C\}$ olsun. $f(x) g(y) \ne 0$ ise $\frac{x + y}{2} \in C$'dir ve $p$ üzerindeki koşul, $\lambda = \frac12$ için @eq:cvlm-pl-condition koşuludur. Demek ki $P(Z \in C)^2 \ge P(Z + \theta \in C) \, P(Z - \theta \in C)$'dir. $Z$'nin dağılımı ve $C$ kümesi simetriktir, dolayısıyla iki çarpan eşittir.
2. Olasılık $[-1 - \theta, 1 - \theta]$'nın kütlesidir. $\theta = 0$ için $1 - e^{-1} = 0.632$'dir. $\theta = 1$ için $\frac12 (1 - e^{-2}) = 0.432$'dir. $\theta = 2$ için $\frac12 (e^{-1} - e^{-3}) = 0.159$'dur.
3. $2 \le \lvert x \rvert \le 3$ için $p = \frac12$, başka yerde $p = 0$ ve $C = [-\frac12, \frac12]$ olsun. O zaman $P(Z \in C) = 0$'dır. $\theta = \frac52$ için $Z + \theta \in C$ olayı $-3 \le Z \le -2$'dir ve olasılığı $\frac12$'dir.
:::

::: solution exr:cvlm-losses
1. Çanak biçimlidir: kümeler $c < 1$ için $[-\sqrt c, \sqrt c]$, $c \ge 1$ için $\mathbb{R}$'dir. Dışbükey değildir, çünkü sınırlıdır ve sabit değildir.
2. Çanak biçimlidir: kümeler $[-c^2, c^2]$'dir. Dışbükey değildir: $\frac12$'deki değeri $0.707$'dir ve bu, $0$'daki ve $1$'deki değerlerinin ortalaması olan $\frac12$'den büyüktür.
3. Çanak biçimli değildir. $(1, 0)$ ve $(0, 1)$ noktalarındaki değeri $1$'dir, ama ortadaki noktadaki değeri $2 \sqrt{1/2} = 1.414$'tür.
4. Çanak biçimli değildir. $\{\lvert x - 1 \rvert \le c\}$ kümesi $0$'a göre simetrik değildir. Bu fonksiyon dışbükeydir.
:::

::: solution exr:cvlm-cut-zero
$Y = \sqrt n \bar X$ koyun; $h/\sqrt n$ altında $U = Y - h \sim N(0, 1)$'dir.

1. $\theta_0 = 0$ için ölçeklenmiş hata $\max\{Y, 0\} - h = \max\{U, -h\}$'dir. Dağılımı $h$'ye bağlıdır, örneğin en küçük değeri $-h$'dir. Demek ki $T_n$, $0$'da düzenli değildir. $\theta_0 > 0$ için $\bar X < 0$ olasılığı her $\theta_0 + h/\sqrt n$ altında $0$'a gider. Demek ki $T_n$ orada $N(0, 1)$ limit dağılımıyla düzenlidir.
2. $x^2 \varphi_0(x)$'in bir ilkel fonksiyonu $\Phi(x) - x \varphi_0(x)$'tir. Demek ki değer şudur:
$$ E \max\{U, -h\}^2 = h^2 \Phi(-h) + \Phi(h) - h \varphi_0(h) . $$
$h \ge 0$ için $\lvert \max\{U, -h\} \rvert \le \lvert U \rvert$'dur, dolayısıyla değer en çok $1$'dir. $h \to \infty$ iken $1$'e gider. $h \ge 0$ üzerindeki supremum $1$'dir. $h < 0$ için hata en az $\lvert h \rvert$'dir, dolayısıyla değer en az $h^2$'dir ve supremum $\infty$'dur.
3. Hayır. $\Theta = [0, \infty)$ ile $0$ noktası $\Theta$'nın bir iç noktası değildir. $h < 0$ olan $h/\sqrt n$ noktaları $\Theta$'da değildir. $\theta_0 > 0$ için teorem uygulanır.
:::

::: solution exr:cvlm-correlation
$P_{t,g}$ altında bir $b$ fonksiyonunun ortalaması $E_P b + t E_P [b g]$'dir. $x$, $y$, $x^2$, $y^2$ ve $xy$'nin beş ortalaması $t = 0$'da $0, 0, 1, 1, \rho$'dur. Korelasyon, bu ortalamaların @ex:dlth-correlation örneğindeki $\varphi$ fonksiyonudur. Oradaki türevi $(0, 0, -\frac\rho2, -\frac\rho2, 1)$'dir. Demek ki korelasyonun $t = 0$'daki türevi, şu $a$ ile $E_P [a g]$'dir:
$$ a(x, y) = x y - \tfrac\rho2 (x^2 + y^2) , \qquad E_P a = \rho - \rho = 0 . $$
Eğri için sınır $(E_P [a g])^2/E_P g^2$'dir. @thm:cvlm-mean teoremindeki gibi bunun sınırlı $g$'ler üzerinden supremumu $E_P a^2$'dir ve bu, bir model olmadan sınırdır.

*Normal bir dağılım.* $E x^2 y^2 = 1 + 2 \rho^2$, $E x^3 y = 3 \rho$ ve $E x^4 = 3$ ile şu elde edilir:
$$ E_P a^2 = 1 + 2 \rho^2 - 6 \rho^2 + \tfrac{\rho^2}{4} (6 + 2 + 4 \rho^2) = (1 - \rho^2)^2 . $$

*Kestirici.* @eq:dlth-correlation gereğince örneklem korelasyonu bu $a$ ile asimptotik doğrusaldır. Her eğri boyunca türev $E_P [a g]$'dir, dolayısıyla @eq:cvlm-condition sağlanır. @prop:cvlm-linear-regular gereğince bütün eğriler boyunca $L = N(0, E_P a^2)$ ile düzenlidir.
:::

::: solution exr:cvlm-not-symmetric
1. $Z = A U$ ve $p$, @lem:cvlm-anderson lemmasının ispatındaki gibi olsun. $f(x) = p(x) \mathbf{1}\{Ax + \theta \in C\}$, $g(x) = p(x) \mathbf{1}\{Ax + \theta' \in C\}$ ve $q(x) = p(x) \mathbf{1}\{Ax + (1 - \lambda) \theta + \lambda \theta' \in C\}$ koyun. $f(x) g(y) \ne 0$ ise $C$, $z = (1 - \lambda) x + \lambda y$ ile şu noktayı içerir:
$$ (1 - \lambda)(Ax + \theta) + \lambda (Ay + \theta') = A z + (1 - \lambda) \theta + \lambda \theta' $$
Ayrıca $\lvert z \rvert^2 \le (1 - \lambda) \lvert x \rvert^2 + \lambda \lvert y \rvert^2$ olduğundan $p(z) \ge p(x)^{1 - \lambda} p(y)^\lambda$'dır. Demek ki @eq:cvlm-pl iddiayı verir.
2. $0 \le Z + \theta \le 2$ olasılığı $\lvert Z + \theta - 1 \rvert \le 1$'inkidir. $[-1, 1]$ için @eq:cvlm-anderson gereğince bu, $\theta = 1$ için en büyüktür ve orada $0.683$'tür. Ama $F(0) = P(0 \le Z \le 2) = 0.477$'dir.
3. $0 \le s < t$ için $\lambda = \frac12 (1 - \frac st)$ olsun. O zaman $(1 - \lambda) t \theta + \lambda (- t \theta) = s \theta$'dır. $C$ ve $Z$'nin dağılımı simetrik olduğundan $F(- t \theta) = F(t \theta)$'dır. Demek ki Madde 1, $F(s \theta) \ge F(t \theta)^{1 - \lambda} F(- t \theta)^\lambda = F(t \theta)$ verir.
:::

::: solution exr:cvlm-uniform
1. $S_n = n (T_n - \theta_0)$ ve $Y_n = n (\theta_0 - \max X_i)$ olsun. $\theta_0$ altında $S_n$'nin dağılımları $L$'ye, $Y_n$'ninkiler $Y$'nin dağılımına yakınsar. Demek ki çiftler sıkıdır ve bir alt dizi boyunca $(S_n, Y_n) \Rightarrow (S, Y)$ olur. $x \mapsto \mathbf{1}\{x > h\}$ fonksiyonu $h$'nin dışında süreklidir ve $P(Y = h) = 0$'dır. Demek ki @prop:cgla-uniform gereğince $S_n$ ile $\theta_0 - \frac hn$'nin olabilirlik oranından oluşan çift, $V = e^{h/\theta_0} \mathbf{1}\{Y > h\}$ ile $(S, V)$'ye yakınsar.

   $\theta_0 - \frac hn$ altındaki dağılımlar $\theta_0$ altındakilere bitişiktir. @thm:cgla-third-lemma gereğince $S_n$'nin $\theta_0 - \frac hn$ altındaki limit dağılımı $B \mapsto E[\mathbf{1}_B(S) V]$'dir. Düzenlilik, bunun $S' \sim L$ ile $S' - h$'nin dağılımı olduğunu söyler. $e^{iux}$'in ortalamaları şunu verir:
$$ e^{h/\theta_0} E \big[ e^{iuS} \mathbf{1}\{Y > h\} \big] = e^{-iuh} \varphi_L(u) . $$
2. $u$'yu sabitleyin. Madde 1'deki sağ taraf, şu fonksiyonun $(h, \infty)$ üzerindeki integralidir:
$$ \varphi_L(u) \big( iu + \tfrac{1}{\theta_0} \big) e^{-iux - x/\theta_0} $$
$h \ge 0$ olan $(h, \infty)$ aralıkları $(0, \infty)$'un Borel kümelerini üretir. Demek ki her $B$ Borel kümesi için $E [e^{iuS} \mathbf{1}\{Y \in B\}]$ sayısı $B$ üzerindeki integraldir. $Y$'nin yoğunluğu $\frac{1}{\theta_0} e^{-x/\theta_0}$'dır. Demek ki her sınırlı $b$ Borel fonksiyonu için şu sağlanır:
$$ E \big[ e^{iuS} b(Y) \big] = \varphi_L(u) (1 + iu \theta_0) \, E \big[ e^{-iuY} b(Y) \big] . $$
$b(x) = e^{i(u + v) x}$ alın. O zaman şu elde edilir:
$$ E \, e^{iu(S + Y) + ivY} = \varphi_L(u) (1 + iu \theta_0) \, E \, e^{ivY} . $$
Bu, $u$'nun bir fonksiyonu çarpı $v$'nin bir fonksiyonudur. $v = 0$ için birinci çarpan $S + Y$'nin karakteristik fonksiyonudur. @prop:chf-vector-uniqueness gereğince $S + Y$ ve $Y$ bağımsızdır. $M$, $S + Y$'nin dağılımı olsun. O zaman $S = - Y + (S + Y)$'nin dağılımı, $- Y$'nin dağılımının $M$ ile evrişimidir.
3. En büyük değer için $S_n = - Y_n$'dir, dolayısıyla $S + Y = 0$'dır ve $M$, $0$'daki $1$ kütlesidir. $L$'nin kare ortalaması $E \, Y^2 = 2 \theta_0^2$'dir. $\frac{n + 1}{n} \max X_i$ için $S_n = - Y_n + \max X_i$'dir ve $\max X_i \to \theta_0$ olur. Demek ki $M$, $\theta_0$'daki $1$ kütlesidir. $L$'nin kare ortalaması $E (\theta_0 - Y)^2 = \theta_0^2$'dir ve bu daha küçüktür. Burada merkezlenmemiş gürültü kare ortalamasını azaltır, çünkü $- Y$'nin ortalaması $0$ değildir.
:::

::: solution exr:cvlm-ball
1. $b X$'in $h$'deki riski $E (b (X - h) - (1 - b) h)^2 = b^2 + (1 - b)^2 h^2$'dir. $\lvert h \rvert \le c$ için bu en çok $b^2 + (1 - b)^2 c^2$'dir. Bu, $b = \frac{c^2}{1 + c^2}$ için en küçüktür ve o zaman $\frac{c^4 + c^2}{(1 + c^2)^2} = \frac{c^2}{1 + c^2}$'dir.
2. Bu $b$ ile $T_n = b \bar X$ kestiricisi. $h/\sqrt n$ altında $\sqrt n \bar X$ değişkeninin dağılımı $N(h, 1)$'dir. Demek ki $n E_{n,h} (T_n - h/\sqrt n)^2$, her $n$ için Madde 1'deki risktir. Teorem, bütün sonlu $J \subset \mathbb{R}$ kümeleri üzerinden supremum alır. $\lvert h \rvert > c$ için $b^2 + (1 - b)^2 h^2$ riski sınırsız büyür.
:::

::: solution exr:cvlm-van-trees
1. Küçük $\lvert t \rvert$ için $t \mapsto P_{\theta_0 + tv}$ modeli, $v^{\mathsf T} I(\theta_0 + tv) \, v$ bilgisiyle bilgi koşullarını sağlar. $t \mapsto \psi(\theta_0 + tv)$ hedefinin $t = 0$'daki türevi $\dot\psi v$'dir. Demek ki @cor:unbi-local, $v \ne 0$ ve $\lvert t \rvert \le c/\sqrt n$ için şu sınırı verir:
$$ \frac{(\dot\psi v)^2}{v^{\mathsf T} I v + \pi^2/c^2} \to \frac{(\dot\psi v)^2}{v^{\mathsf T} I v} \qquad \text{şu limitte: } c \to \infty . $$
2. $B$, $B^2 = I$ olan simetrik, tersinir bir matris olsun. Cauchy-Schwarz eşitsizliği gereğince şu sağlanır:
$$ (\dot\psi v)^2 = (\dot\psi B^{-1} \cdot B v)^2 \le (\dot\psi I^{-1} \dot\psi^{\mathsf T}) \, (v^{\mathsf T} I v) . $$
$v = I^{-1} \dot\psi^{\mathsf T}$ için eşitlik geçerlidir. $\dot\psi = 0$ ise iki taraf her $v$ için $0$'dır.
3. Sınır aynı sayıdır: $\Sigma = E Z^2$.

   - *Koşullar.* Bu ispat, $\theta_0$ yakınında bilgi koşullarını ve $\psi$'nin sürekli bir türevini gerektirir. @thm:cvlm-minimax yalnızca $\theta_0$'da yerel asimptotik normallik ve $\theta_0$'da bir türev gerektirir.
   - *Kayıplar.* Bu ispat gerçek değerli bir hedefin kare kaybı içindir. Teorem bütün çanak biçimli kayıplar ve $\mathbb{R}^m$'deki hedefler içindir.
   - *Parametreler.* Burada supremum, $\lvert t \rvert \le c/\sqrt n$ olan $\theta_0 + tv$ noktaları üzerindendir ve $n \to \infty$'dan sonra $c \to \infty$ olur. Teoremde sonlu $J$ kümeleri vardır; bu daha keskin bir ifadedir.
:::

::: solution exr:cvlm-almost-all
$\Theta$'nın dışında $g_n = g = 0$ olsun. Yoğunluklar iki değişkene birlikte göre ölçülebilirdir, dolayısıyla $g_n$ bir Borel fonksiyonudur (@thm:fub-tonelli) ve $\lvert g_n \rvert \le 1$'dir. Varsayım gereğince her $\theta$ için $g_n(\theta) \to g(\theta)$ olur. Demek ki $g$, $\lvert g \rvert \le 1$ olan bir Borel fonksiyonudur.

1. $\delta_n = h/\sqrt n$ olsun ve $K' \subset \Theta$, $K$'nin her noktasını bir iç nokta olarak içeren kompakt bir aralık olsun. Büyük $n$ için $K + \delta_n$ aralığı $K'$'nün içindedir. O zaman şu sağlanır:
$$ \begin{aligned} \int_K \lvert g_n(\theta + \delta_n) - g(\theta) \rvert \, d\theta & \le \int_{K'} \lvert g_n(\theta) - g(\theta) \rvert \, d\theta \\ & \quad + \int_K \lvert g(\theta + \delta_n) - g(\theta) \rvert \, d\theta . \end{aligned} $$
Birinci integral baskın yakınsaklıkla $0$'a gider. İkincisi $0$'a gider, çünkü ötelemeler $L^1$'de süreklidir: bu, kompakt destekli sürekli fonksiyonlar için geçerlidir ve bunlar yoğundur.
2. $L^1(K)$'de $0$'a giden bir dizinin, hemen her yerde $0$'a giden bir alt dizisi vardır. Rasyonel sayılardan oluşan $(u, h)$ çiftlerini numaralayın. Birinci çift için bir alt dizi, ondan ikinci çift için bir alt dizi alın ve böyle devam edin. Köşegen dizisi bütün çiftler için işe yarar. İstisna kümelerinin sayılabilir birleşiminin ölçüsü $0$'dır.
3. $\theta_0 \in K$, Madde 2'deki yakınsaklığın geçerli olduğu bir nokta olsun. $S_n = \sqrt n \, (T_n - \theta_0)$ koyun. Alt dizi boyunca bütün rasyonel $u$ ve $h$ için şu sağlanır:
$$ E_{n,h} \, e^{iu S_n} = e^{iuh} g_n(\theta_0 + \tfrac{h}{\sqrt n}) \to e^{iuh} \varphi_L(u) , \qquad L = L_{\theta_0} . $$
@thm:cvlm-convolution teoreminin ispatının 1. adımındaki gibi, $\theta_0$ altında $(S_n, \Delta_n) \Rightarrow (S, \Delta)$ ve $S \sim L$ olan bir alt dizi daha vardır. Üçüncü lemma aynı ortalamalar için $E [e^{iuS} V]$ limitini verir. Demek ki @eq:cvlm-identity rasyonel $u$ ve $h$ için geçerlidir. İki taraf da $(u, h)$'ye göre süreklidir; sol taraf baskın yakınsaklıkla süreklidir, çünkü her $r$ için $E e^{r \lvert \Delta \rvert} < \infty$'dur. Demek ki özdeşlik bütün gerçek $u$ ve $h$ için geçerlidir.

   O ispatın 3. ve 4. adımları yalnızca bu özdeşliği kullanır. Bunlar bir $M$ dağılımıyla $L = N(0, I(\theta_0)^{-1}) * M$ verir. Açık $\Theta \subseteq \mathbb{R}$ kümesi, kompakt $K$ aralıklarının sayılabilir bir birleşimidir. Demek ki iddia hemen her $\theta \in \Theta$ için geçerlidir.
:::

::: solution exr:cvlm-cut-third
$\mu = \sqrt n \, \theta$ ile risk, @eq:cvlm-hodges-risk içindeki $r(\mu, c)$'dir; şimdi $c = \sqrt n \cdot n^{-1/3} = n^{1/6}$'dır. Kısım 12.9'daki `CutRisk` fonksiyonu ve $\mu$ üzerinde bir arama (programda `WorstCut`) şunları verir:

| $n$ | $c$ | $\theta = 0$'daki değer | en büyük değer |
| --- | --- | --- | --- |
| $100$ | $2.154$ | $0.2000$ | $2.840$ |
| $10^4$ | $4.642$ | $8.11 \cdot 10^{-5}$ | $12.35$ |
| $10^6$ | $10$ | $0.0000$ | $68.89$ |

$n^{-1/4}$ kesim noktası ve $n = 10^4$ için Kısım 12.1'in tablosunda aynı $68.9$ sayısı vardır. Risk $n$'ye yalnızca $c$ ve $\mu$ aracılığıyla bağlıdır ve $(10^6)^{1/6} = 10 = (10^4)^{1/4}$'tür.

$c \to \infty$ olduğundan bu kestirici de $0$'da süper etkindir. Kesim noktası daha küçüktür, dolayısıyla aynı $n$ için $0$'da daha az kazanır ve $0$'ın yakınında daha az öder. @prop:cvlm-price gereğince en büyük riski yine $\infty$'a gider.
:::

::: solution exr:cvlm-interval-lean
$A$ taşınmış aralık ve $B = [-c, c]$ olsun. $A \setminus B$ ve $B \setminus A$ kümelerinin uzunluğu aynıdır. Birinci kümede yoğunluk en çok $c$'deki değeri kadardır. İkinci kümede en az bu değer kadardır. Demek ki $A \setminus B$'nin kütlesi en çok $B \setminus A$'nınki kadardır. $A \cap B$'nin kütlesini ekleyin.

```lean
import Mathlib

open ProbabilityTheory MeasureTheory Set

example (c t : ℝ) (hc : 0 ≤ c) :
    gaussianReal 0 1 (Icc (t - c) (t + c)) ≤ gaussianReal 0 1 (Icc (-c) c) := by
  set A := Icc (t - c) (t + c)
  set B := Icc (-c) c
  have hA : MeasurableSet A := measurableSet_Icc
  have hB : MeasurableSet B := measurableSet_Icc
  -- the density falls when the distance from 0 grows
  have mono (x y : ℝ) (h : |x| ≤ |y|) :
      gaussianPDF 0 1 y ≤ gaussianPDF 0 1 x := by
    have h2 : x ^ 2 ≤ y ^ 2 := sq_le_sq.mpr h
    apply ENNReal.ofReal_le_ofReal
    refine mul_le_mul_of_nonneg_left (Real.exp_le_exp.mpr ?_) (by positivity)
    simp only [sub_zero, NNReal.coe_one]
    linarith
  -- the parts that differ have the same length
  have len : volume (A \ B) = volume (B \ A) := by
    have h1 := measure_inter_add_sdiff (μ := volume) A hB
    have h2 := measure_inter_add_sdiff (μ := volume) B hA
    have h3 : volume A = volume B := by
      simp only [A, B, Real.volume_Icc]; congr 1; ring
    have h4 : volume (A ∩ B) ≠ ⊤ :=
      measure_ne_top_of_subset inter_subset_right (by simp [B])
    rw [h3, ← h2, inter_comm B A] at h1
    exact (ENNReal.add_right_inj h4).mp h1
  have key : gaussianReal 0 1 (A \ B) ≤ gaussianReal 0 1 (B \ A) := by
    rw [gaussianReal_apply 0 one_ne_zero, gaussianReal_apply 0 one_ne_zero]
    calc ∫⁻ x in A \ B, gaussianPDF 0 1 x
        ≤ ∫⁻ _ in A \ B, gaussianPDF 0 1 c := by
          refine setLIntegral_mono measurable_const fun x hx => mono c x ?_
          rw [abs_of_nonneg hc]
          exact (not_le.mp fun h => hx.2 (abs_le.mp h)).le
      _ = ∫⁻ _ in B \ A, gaussianPDF 0 1 c := by
          rw [setLIntegral_const, setLIntegral_const, len]
      _ ≤ ∫⁻ x in B \ A, gaussianPDF 0 1 x := by
          refine setLIntegral_mono (measurable_gaussianPDF 0 1) fun x hx =>
            mono x c ?_
          rw [abs_of_nonneg hc]
          exact abs_le.mpr hx.1
  rw [← measure_inter_add_sdiff A hB, ← measure_inter_add_sdiff B hA, inter_comm B A]
  gcongr
```
:::
