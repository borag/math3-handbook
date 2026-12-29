---
title: Laplace yöntemi
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/02-sdpt-laplace.md
source_hash: "aaa6d5f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir uç noktada minimum

$\varphi$ gerçek olsun. $\int_a^b g \, e^{-x\varphi} \, dt$ integrali, $\varphi$'nin en küçük olduğu noktanın yakınında yaşar. Bu nokta $a$ ise $u = \varphi(t) - \varphi(a)$'yı yeni değişken alırız. O zaman integral $e^{-x\varphi(a)} \int e^{-xu} f(u) \, du$ olur ve gerisini Watson lemması yapar. @fig:sdpt-laplace olanı gösteriyor. Bu, **Laplace yöntemi**dir (Laplace's method).

::: figure fig:sdpt-laplace {fig=n23-sdpt-laplace width=1}
Solda: minimumu $\varphi(1) = 1$ olan $\varphi(t) = t - \ln t$ fonksiyonu. Sağda: en genişten en dar eğriye doğru $x = 5$, $20$ ve $100$ için $e^{-x(\varphi(t) - 1)}$. Boyalı şerit $|t - 1| \le \frac{2}{\sqrt{20}}$'dir; bu, $x = 20$ için $\frac{1}{\sqrt x}$ ölçeğinin iki birimidir.
:::

::: theorem thm:sdpt-laplace (Laplace yöntemi) {lean="none: Mathlib has no expansion of an integral with a large parameter"}
$-\infty < a < b \le \infty$ olsun. $\varphi \colon (a, b) \to \mathbb{R}$ ölçülebilir olsun, $g \colon (a, b) \to \mathbb{C}$ olsun ve $x \ge x_0$ için $\int_a^b |g| \, e^{-x\varphi} \, dt < \infty$ olsun. Şunları varsayalım:

1. $\varphi(a) = \lim_{t \to a+} \varphi(t)$ limiti sonludur ve her $c \in (a, b)$ için $\inf_{[c, b)} \varphi > \varphi(a)$'dır.
2. $a$ yakınında $\varphi$ sürekli türevlenebilirdir ve $g$ süreklidir.
3. Öyle $\mu > 0$, $\alpha > 0$, $p_0 > 0$ olan $p_n$ gerçek sayıları ve $q_n$ karmaşık sayıları vardır ki $t \to a+$ iken
$$ \varphi(t) - \varphi(a) \sim \sum_{n=0}^\infty p_n (t - a)^{n+\mu} , \qquad \varphi'(t) \sim \sum_{n=0}^\infty (n + \mu) \, p_n (t - a)^{n+\mu-1} , $$
$$ g(t) \sim \sum_{n=0}^\infty q_n (t - a)^{n+\alpha-1} . $$ {#eq:sdpt-hypothesis}

O zaman $x \to \infty$ iken
$$ \int_a^b g(t) \, e^{-x\varphi(t)} \, dt \sim e^{-x\varphi(a)} \sum_{n=0}^{\infty} \Gamma \Big( \frac{n + \alpha}{\mu} \Big) \, c_n \, x^{-(n+\alpha)/\mu} , \qquad c_0 = \frac{q_0}{\mu \, p_0^{\alpha/\mu}} . $$ {#eq:sdpt-laplace}
$c_n$ sayısı, şu kuvvet serisinde $\tau^n$'nin katsayısının $\frac1\mu$ katıdır:
$$ \big( q_0 + q_1 \tau + q_2 \tau^2 + \cdots \big) \big( p_0 + p_1 \tau + p_2 \tau^2 + \cdots \big)^{-(n+\alpha)/\mu} . $$ {#eq:sdpt-cn}
:::

$\varphi'$'nün açılımı ayrı bir varsayımdır, çünkü bir açılımın türevi her zaman alınamaz. @eq:sdpt-cn içindeki ikinci çarpan, $p_0^{-(n+\alpha)/\mu}$ çarpı $\frac{p_1}{p_0} \tau + \frac{p_2}{p_0} \tau^2 + \cdots$'ya göre bir binom serisidir, dolayısıyla $\tau^n$'nin katsayısı yalnızca $p_0, \dots, p_n$ ve $q_0, \dots, q_n$'yi kullanır. $n = 1$ ve $n = 2$ için şunları elde ederiz:
$$ c_1 = \frac{1}{\mu \, p_0^{(\alpha+1)/\mu}} \Big( q_1 - \frac{\alpha + 1}{\mu} \cdot \frac{p_1 q_0}{p_0} \Big) , $$ {#eq:sdpt-c1}
$$ c_2 = \frac{1}{\mu \, p_0^{(\alpha+2)/\mu}} \Big( q_2 - \frac{\alpha + 2}{\mu} \cdot \frac{p_1 q_1 + p_2 q_0}{p_0} + \frac{(\alpha + 2)(\alpha + 2 + \mu)}{2\mu^2} \cdot \frac{p_1^2 q_0}{p_0^2} \Big) . $$ {#eq:sdpt-c2}

İspat dört adımdır: integralin $a$'dan uzaktaki parçası için bir sınır, yeni değişken, onun açılımı ve $c_n$ için formül.

::: proof
$\tau = t - a$ yazın.

*$a$'dan uzakta.* $c \in (a, b)$ ve $m = \inf_{[c, b)} \varphi - \varphi(a) > 0$ olsun. $x \ge x_0$ ve $t \in [c, b)$ için $(x - x_0) \varphi(t) \ge (x - x_0)(\varphi(a) + m)$'dir. Demek ki
$$ \Big| \int_c^b g \, e^{-x\varphi} \, dt \Big| \le e^{-(x - x_0)(\varphi(a) + m)} \int_c^b |g| \, e^{-x_0 \varphi} \, dt = O \big( e^{-x\varphi(a)} e^{-xm} \big) . $$ {#eq:sdpt-rest}
Bu, @eq:sdpt-laplace içindeki her terimden küçüktür, dolayısıyla yalnızca $\int_a^c$'yi incelememiz gerekir. $c$'yi $a$'ya istediğimiz kadar yakın seçebiliriz.

*Yeni değişken.* Varsayım gereğince $\tau^{1-\mu} \varphi'(t) \to \mu p_0 > 0$'dır. Demek ki öyle bir $c$ vardır ki $(a, c]$ üzerinde $\varphi$, $\varphi' > 0$ olacak şekilde sürekli türevlenebilirdir ve $g$ süreklidir. $U = \varphi(c) - \varphi(a)$ olsun. $t \mapsto u = \varphi(t) - \varphi(a)$ dönüşümü $(a, c]$'yi $(0, U]$'nun üzerine götürür ve tersi sürekli türevlenebilirdir. $[a', c]$ üzerinde değişken değiştirir (@thm:substitution) ve $a' \to a$ yaparız. $u \le U$ için $f(u) = g(t)/\varphi'(t)$ ve $u > U$ için $f(u) = 0$ ile bu, şunu verir:
$$ \int_a^c g \, e^{-x\varphi} \, dt = e^{-x\varphi(a)} \int_0^\infty e^{-xu} f(u) \, du . $$
$f$ fonksiyonu integrallenebilirdir, çünkü $\int |f| \, du = \int_a^c |g| \, dt$ ve $g(t) = O(\tau^{\alpha - 1})$'dir.

*$f$'nin açılımı.* @prop:asxp-algebra içindeki işlemleri $\tau \to 0+$'nın kuvvetlerine göre açılımlar için, yani $\frac1z$ yerine $\tau$ ile kullanırız. $v = u^{1/\mu}$ olsun. O zaman
$$ v = \tau \, \Big( \frac{u}{\tau^\mu} \Big)^{1/\mu} = p_0^{1/\mu} \, \tau \, (1 + \eta)^{1/\mu} , \qquad \eta \sim \sum_{n \ge 1} \frac{p_n}{p_0} \, \tau^n . $$
$\eta \to 0$ olduğundan $\eta$'yı $(1 + \eta)^{1/\mu}$'nün Taylor polinomlarında yerine koyabiliriz. Demek ki $s_0 = p_0^{1/\mu} > 0$ ile $v \sim s_0 \tau + s_1 \tau^2 + \cdots$'dir.

Bunu tersine çeviririz. $N$'yi sabit tutun ve $P(\tau) = s_0 \tau + \cdots + s_{N-1} \tau^N$ olsun. $B(P(\tau)) = \tau + O(\tau^{N+1})$ olan bir $B(v) = b_1 v + \cdots + b_N v^N$ polinomu vardır: $\tau$'nun katsayısı $b_1 = \frac{1}{s_0}$ verir, sonra $\tau^k$'nin katsayısı $b_k$'yi $b_1, \dots, b_{k-1}$'den verir. Şimdi $v = P(\tau) + O(\tau^{N+1})$'dir. Demek ki $B(v) = \tau + O(\tau^{N+1})$'dir. $\tau = O(v)$ olduğundan $\tau = B(v) + O(v^{N+1})$ ve $\tau \sim \sum_{n \ge 1} b_n v^n$'dir.

@eq:sdpt-hypothesis ve @prop:asxp-algebra önermesinin 3. maddesi gereğince, $\tau$'nun kuvvetlerine göre $R(\tau) \sim \frac{q_0}{\mu p_0} + \cdots$ olmak üzere $f(u) = \tau^{\alpha - \mu} R(\tau)$'dur. $\tau$'nun açılımını bunda yerine koyarız. $\frac\tau v \to b_1 > 0$ oranının $v$'nin kuvvetlerine göre bir açılımı vardır, dolayısıyla $\alpha - \mu$ üslü kuvvetinin de vardır. Demek ki öyle $c_n$ sayıları vardır ki
$$ f(u) \sim v^{\alpha - \mu} \sum_{n=0}^\infty c_n v^n = \sum_{n=0}^{\infty} c_n u^{(n+\alpha)/\mu - 1} \qquad (u \to 0+) . $$
$\lambda_n = \frac{n + \alpha}{\mu}$ ile Watson lemması (@thm:asxp-watson) @eq:sdpt-laplace açılımını verir.

*$c_n$ için formül.* Kuruluş gereğince $c_n$ yalnızca $p_0, \dots, p_n$ ve $q_0, \dots, q_n$'ye bağlıdır. Demek ki $p(\tau) = \sum p_k \tau^k$ ve $q(\tau) = \sum q_k \tau^k$'nin, $\varphi(t) - \varphi(a) = \tau^\mu p(\tau)$ ve $g(t) = \tau^{\alpha - 1} q(\tau)$ olan polinomlar olduğunu varsayabiliriz. O zaman $v = \tau p(\tau)^{1/\mu}$, $\tau = 0$ yakınında holomorftur ve $v'(0) \ne 0$'dır. Demek ki $f(u) \, v^{\mu - \alpha}$, 0 yakınında $v$'nin holomorf bir fonksiyonudur ve yakınsak serisi $\sum c_k v^k$'dir. $g \, dt = f \, du$ ve $du = \mu v^{\mu - 1} \, dv$'den şunu elde ederiz:
$$ \tau^{\alpha - 1} q(\tau) = \mu \sum_{k \ge 0} c_k \, v^{k + \alpha - 1} \, \frac{dv}{d\tau} . $$
$v^{n + \alpha} = \tau^{n + \alpha} p(\tau)^{(n + \alpha)/\mu}$'ye böleriz:
$$ \tau^{-n-1} q(\tau) \, p(\tau)^{-(n + \alpha)/\mu} = \mu \sum_{k \ge 0} c_k \, v^{k - n - 1} \, \frac{dv}{d\tau} . $$
$\tau = 0$'daki rezidüleri karşılaştırırız. $k \ne n$ için sağdaki terim $\frac{v^{k-n}}{k-n}$'nin türevidir, dolayısıyla rezidüsü 0'dır. $k = n$ için terim, rezidüsü 1 olan $\frac1v \frac{dv}{d\tau}$'dur (@prop:argp-log-derivative-residues). Demek ki $\mu c_n$ soldaki rezidüdür ve bu, $q \, p^{-(n+\alpha)/\mu}$ içinde $\tau^n$'nin katsayısıdır. $n = 0$ için bu, $c_0$'ı verir.
:::

@eq:sdpt-hypothesis içindeki açılımların yalnızca ilk $N$ terimi, $O(\tau^{N + \mu})$, $O(\tau^{N+\mu-1})$ ve $O(\tau^{N+\alpha-1})$ hatalarıyla biliniyorsa, ispat @eq:sdpt-laplace açılımının ilk $N$ terimini verir.

::: example ex:sdpt-one-side (Bir tepenin bir yanı)
$(0, \infty)$ üzerinde $\varphi(t) = t - \ln(1 + t)$ ve $g = 1$ olsun. Burada 0 yakınında $\varphi(t) = \frac{t^2}2 - \frac{t^3}3 + \frac{t^4}4 - \cdots$'dür. Demek ki $\mu = 2$, $\alpha = 1$, $p_0 = \frac12$, $p_1 = -\frac13$, $p_2 = \frac14$ ve $q_0 = 1$, $q_1 = q_2 = 0$'dır. Formüller $c_0 = \frac{1}{\sqrt2}$, $c_1 = \frac23$ ve $c_2 = \frac{\sqrt2}{12}$ verir. $\Gamma(\frac12) = \sqrt\pi$, $\Gamma(1) = 1$ ve $\Gamma(\frac32) = \frac{\sqrt\pi}2$ ile
$$ \int_0^\infty e^{-x(t - \ln(1 + t))} \, dt = \sqrt{\frac{\pi}{2x}} + \frac{2}{3x} + \frac{\sqrt{2\pi}}{24 \, x^{3/2}} + O(x^{-2}) . $$ {#eq:sdpt-one-side}
$x = 10$ için üç terim $0.396333$, $0.066667$ ve $0.003303$, toplamları $0.466302$'dir ve integral $0.466022$'dir.
:::

## Aralığın içinde minimum

Bir iç noktadaki minimumda iki yanın da katkısı vardır. İki yanın $\frac1x$ mertebeli terimleri birbirini götürür ve sonraki düzeltmenin baş terime göre çarpanı $\frac1x$'tir.

::: corollary cor:sdpt-interior (Aralığın içinde minimum) {lean="none: rests on thm:sdpt-laplace"}
$-\infty \le a < c < b \le \infty$ olsun. $\varphi \colon (a, b) \to \mathbb{R}$ ölçülebilir olsun, $g \colon (a, b) \to \mathbb{C}$ olsun ve $x \ge x_0$ için $\int_a^b |g| \, e^{-x\varphi} \, dt < \infty$ olsun. $\varphi$ ve $g$, $c$ yakınında pürüzsüz olsun ve $\varphi''(c) > 0$ olsun. Her $\delta > 0$ için $\varphi$'nin $|t - c| \ge \delta$ olan noktalar üzerindeki infimumu $\varphi(c)$'den büyük olsun. O zaman $x \to \infty$ iken
$$ \int_a^b g \, e^{-x\varphi} \, dt = e^{-x\varphi(c)} \sqrt{\frac{2\pi}{x \varphi''(c)}} \Big( g(c) + \frac Ax + O \Big( \frac{1}{x^2} \Big) \Big) , $$ {#eq:sdpt-interior}
Burada $\varphi_k = \varphi^{(k)}(c)$ ile
$$ A = \frac{g''(c)}{2\varphi_2} - \frac{g'(c) \, \varphi_3}{2\varphi_2^2} - \frac{g(c) \, \varphi_4}{8\varphi_2^2} + \frac{5 \, g(c) \, \varphi_3^2}{24 \varphi_2^3} . $$ {#eq:sdpt-correction}
Parantezin $\frac1x$'in kuvvetlerine göre tam bir açılımı vardır.
:::

::: proof
$\varphi$, $c$'de en küçük olduğundan $\varphi'(c) = 0$'dır. @thm:sdpt-laplace teoremini $c$'nin iki yanında kullanırız. $(c, b)$ üzerinde $\varphi$, $\varphi'$ ve $g$ için Taylor formülü gereğince $\mu = 2$, $\alpha = 1$, $p_n = \frac{\varphi_{n+2}}{(n+2)!}$ ve $q_n = \frac{g^{(n)}(c)}{n!}$'dir. $c_n$ bunların katsayıları olsun. Öteki yanda $t = c - \tau$ koyarız ve $p_n$ ile $q_n$, $(-1)^n p_n$ ile $(-1)^n q_n$'ye dönüşür. @eq:sdpt-cn gereğince bu, $\tau$'nun bir kuvvet serisinin yerine onun $-\tau$'daki değerini koyar, dolayısıyla $c_n$, $(-1)^n c_n$'ye dönüşür. Toplamda $n$'si tek sayı olan terimler birbirini götürür ve integral şuna asimptotiktir:
$$ 2 \, e^{-x\varphi(c)} \sum_{k=0}^\infty \Gamma \big( k + \tfrac12 \big) \, c_{2k} \, x^{-k - 1/2} . $$ {#eq:sdpt-even}
Burada $p_0 = \frac{\varphi_2}2$ ile $c_0 = \frac{g(c)}{2\sqrt{p_0}}$ ve $2 \, \Gamma(\frac12) \, c_0 = \sqrt{2\pi/\varphi_2} \; g(c)$'dir. İkinci terim $2 \, \Gamma(\frac32) \, c_2 = \sqrt\pi \, c_2$'dir ve onu $\sqrt{2\pi/\varphi_2} = \sqrt{\pi/p_0}$'a böleriz. @eq:sdpt-c2 gereğince
$$ A = \sqrt{p_0} \, c_2 = \frac{1}{2p_0} \Big( q_2 - \frac32 \cdot \frac{p_1 q_1 + p_2 q_0}{p_0} + \frac{15}{8} \cdot \frac{p_1^2 q_0}{p_0^2} \Big) . $$
$q_2 = \frac{g''(c)}2$, $q_1 = g'(c)$, $p_1 = \frac{\varphi_3}{6}$ ve $p_2 = \frac{\varphi_4}{24}$ ile bu, @eq:sdpt-correction eşitliğidir.
:::

$A$ sayısı için basit bir kontrol vardır. $\varphi$'yi bir $\lambda > 0$ sabitiyle çarparsak $A$, $\lambda$'ya bölünmelidir, çünkü integrale yalnızca $x\varphi$ girer. Dört terimin her birinin bu özelliği vardır. Daha genel olarak @eq:sdpt-correction, $A(-\varphi) = -A(\varphi)$'yi sağlar ve @sec:sdpt-stationary bunu kullanır.

Baş terim için daha azı yeter. $\varphi$, $c$ yakınında iki kez sürekli türevlenebilirse ve $g$, $c$'de sürekliyse, integralin baş terime oranı $g(c) \ne 0$ için yine 1'e yakınsar. Bu, @thm:sdpt-laplace-many teoreminin $d = 1$ durumudur.

::: check chk:sdpt-laplace
1. $\int_0^1 \sqrt t \; e^{-xt^3} \, dt$ için $\mu$, $\alpha$ ve ilk terim nedir?
2. $c = 0$'da $\varphi(t) = \cosh t$ ve $g(t) = 1$ için $A$'yı hesaplayın.
3. @thm:sdpt-laplace neden $\inf_{[c, b)} \varphi$ üzerinde bir koşul gerektirir? $(0, \infty)$ üzerinde, bütün $t > 0$ için $\varphi(t) > \varphi(0)$ olan ama bu koşulun yanlış olduğu bir $\varphi$ verin.
:::
