---
title: Poisson çekirdeği
source: content/N5-complex-analysis/08-harmonic/03-harm-poisson.md
source_hash: "a1b64df0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortalama değer özelliği, harmonik bir fonksiyonun bir diskin merkezindeki değerini kenardaki değerlerinden verir. Ağırlıklı bir ortalama ise diskin her noktasındaki değeri verir. Birim disk $\mathbb{D} = D(0, 1)$ üzerinde çalışırız; $z \mapsto a + Rz$ değişken değiştirmesi sonuçları herhangi bir $D(a, R)$ diskine taşır.

## Çekirdek ve serisi

$u$, $\bar{\mathbb{D}}$'yi içeren bir açık kümede harmonik olsun ve $n \in \mathbb{Z}$ için $c_n = \frac{1}{2\pi} \int_0^{2\pi} u(e^{it}) e^{-int} \, dt$ olsun. Aşağıdaki @thm:harm-poisson-formula ispatı şunu gösterir:
$$ u(re^{i\theta}) = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} \qquad (0 \le r < 1) . $$ {#eq:harm-series}
$c_n$ integrallerini bu toplamda yerine koyun ve toplamı integralin içinde alın. $u(e^{it})$ ile çarpılan ağırlık, $r$ ve $\theta - t$ değişkenlerinin bir fonksiyonudur.

::: definition def:harm-poisson-kernel (Poisson çekirdeği)
$0 \le r < 1$ ve $t \in \mathbb{R}$ için **Poisson çekirdeği** (Poisson kernel) şudur:
$$ P_r(t) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{int} = \frac{1 - r^2}{1 - 2r\cos t + r^2} . $$ {#eq:harm-kernel}
:::

::: lean def:harm-poisson-kernel
:::

Seri mutlak yakınsar, çünkü $|r^{|n|} e^{int}| = r^{|n|}$ olur. $w = re^{it}$ için seri $1 + 2 \operatorname{Re} \sum_{n \ge 1} w^n = \operatorname{Re} \frac{1 + w}{1 - w}$ olur. Payı ve paydayı $1 - \bar w$ ile çarpın:
$$ \frac{1 + w}{1 - w} = \frac{1 - |w|^2 + w - \bar w}{|1 - w|^2} , \qquad \operatorname{Re} \frac{1 + w}{1 - w} = \frac{1 - r^2}{1 - 2r \cos t + r^2} . $$
Böylece @eq:harm-kernel içindeki iki biçim birbirine eşit olur. $z = re^{i\theta}$ ve $\zeta = e^{it}$ için bu şöyle yazılır:
$$ P_r(\theta - t) = \operatorname{Re} \frac{\zeta + z}{\zeta - z} = \frac{1 - |z|^2}{|\zeta - z|^2} . $$ {#eq:harm-kernel-complex}

::: proposition prop:harm-kernel-properties (Çekirdeğin özellikleri) {lean="none: this library has only the bounds of the kernel, not its integral and its limit"}
$0 \le r < 1$ olsun.

1. $P_r(t) > 0$, $P_r(-t) = P_r(t)$ ve $\frac{1 - r}{1 + r} \le P_r(t) \le \frac{1 + r}{1 - r}$ olur; sınırlara sırasıyla $t = \pi$ ve $t = 0$ noktalarında ulaşılır.
2. $\frac{1}{2\pi} \int_{-\pi}^{\pi} P_r(t) \, dt = 1$.
3. Her $\delta \in (0, \pi)$ için $r \to 1$ iken $\max_{\delta \le |t| \le \pi} P_r(t) \to 0$ olur.
:::

::: proof
1. Pay pozitiftir ve payda $|1 - re^{it}|^2 > 0$ olur. Payda $(1 - r)^2$ ile $(1 + r)^2$ arasındadır ve $1 - r^2 = (1 - r)(1 + r)$ eşitliği geçerlidir.

2. Seri $t$'ye göre düzgün yakınsar, bu yüzden terim terim integral alabiliriz. Yalnızca $n = 0$ teriminin integrali sıfırdan farklıdır.

3. $\delta \le |t| \le \pi$ için $1 - 2r\cos t + r^2 = (1 - r)^2 + 2r(1 - \cos t) \ge 2r(1 - \cos \delta)$ olur. Bu yüzden $P_r(t) \le (1 - r^2)/(2r(1 - \cos \delta))$ olur ve bu ifade $0$'a yakınsar.
:::

@fig:harm-poisson-kernel çekirdeği gösteriyor. $r \to 1$ iken çekirdek ortalamasını $1$ olarak korur ve kütlesini $t = 0$ yakınında toplar. Bu durumda $P_r$ ile alınan integraller $t = 0$ noktasındaki değeri seçer. Sonraki kısmın içeriği budur.

::: figure fig:harm-poisson-kernel {fig=n5-harm-poisson-kernel width=0.6}
$-\pi \le t \le \pi$ için ve $r = 0.5$, $0.8$, $0.95$ değerlerinde Poisson çekirdeği $P_r(t)$. $t = 0$ noktasındaki tepe değerleri $3$, $9$ ve $39$'dur. Her eğrinin ortalaması $1$'dir ve $t = 0$ dışında eğriler $r$ büyüdükçe $0$'a doğru düşer.
:::

## Poisson formülü

::: theorem thm:harm-poisson-formula (Poisson formülü)
$u$, $\bar{\mathbb{D}}$'yi içeren bir açık kümede harmonik olsun. O zaman $0 \le r < 1$ ve $\theta \in \mathbb{R}$ için
$$ u(re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, u(e^{it}) \, dt . $$ {#eq:harm-poisson}
:::

::: proof
Kapalı disk kompakt olduğundan açık küme, $R > 1$ olan bir $D(0, R)$ diskini içerir. Bu diskte $u = \operatorname{Re} f$ olur; burada $f$ holomorftur (@thm:harm-conjugate-exists) ve $|z| < R$ için $f(z) = \sum_{n \ge 0} a_n z^n$ yazılır. Birim çember üzerinde @eq:cif-coefficients ile $a_n = \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) e^{-int} \, dt$ olur. $n \ge 1$ için disk üzerindeki Cauchy teoremi (@thm:cint-cauchy-disc) şunu verir:
$$ \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) e^{int} \, dt = \frac{1}{2\pi i} \oint_{|\zeta| = 1} f(\zeta) \zeta^{n - 1} \, d\zeta = 0 . $$
Şimdi $u = (f + \bar f)/2$ olur. Böylece $n \ge 1$ için $c_n = a_n/2$, $c_0 = \operatorname{Re} a_0$ ve $c_{-n} = \bar c_n$ bulunur. O zaman
$$ u(re^{i\theta}) = \operatorname{Re} \sum_{n \ge 0} a_n r^n e^{in\theta} = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} , $$
yani @eq:harm-series elde edilir. $c_n$ integrallerini yerine koyun:
$$ u(re^{i\theta}) = \sum_{n \in \mathbb{Z}} \frac{1}{2\pi} \int_0^{2\pi} r^{|n|} e^{in(\theta - t)} u(e^{it}) \, dt = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, u(e^{it}) \, dt . $$
$P_r(\theta - t)$ serisi $t$'ye göre düzgün yakınsar ve $u$ çember üzerinde sınırlıdır, bu yüzden toplam ile integral yer değiştirebilir.
:::

::: lean thm:harm-poisson-formula
:::

$r = 0$ için çekirdek $1$'dir ve formül ortalama değer özelliğidir. $r > 0$ için formül, $e^{i\theta}$ yakınındaki değerlere daha çok, uzaktaki değerlere daha az ağırlık verir.

@eq:harm-poisson eşitliğinin sağ tarafı, çember üzerindeki her sürekli fonksiyon için anlamlıdır. Birim çember üzerindeki sürekli bir fonksiyonu, $\mathbb{R}$ üzerinde $2\pi$ periyotlu sürekli bir $g$ fonksiyonu olarak yazarız; böylece $g(t)$, $e^{it}$ noktasındaki değerdir.

::: definition def:harm-poisson-integral (Poisson integrali)
$g$, $\mathbb{R}$ üzerinde $2\pi$ periyotlu sürekli bir fonksiyon olsun. $\mathbb{D}$ üzerindeki şu fonksiyona $g$'nin **Poisson integrali** (Poisson integral) denir:
$$ P[g](re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, g(t) \, dt . $$
:::

::: lean def:harm-poisson-integral
:::

Demek ki @thm:harm-poisson-formula, $g(t) = u(e^{it})$ için $u = P[g]$ olduğunu söyler. @eq:harm-kernel-complex gereğince Poisson integrali bir gerçek kısımdır:
$$ P[g](z) = \operatorname{Re} H[g](z) , \qquad H[g](z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{e^{it} + z}{e^{it} - z} \, g(t) \, dt . $$ {#eq:harm-herglotz}
İntegrand $(t, z)$ değişkenlerinde süreklidir ve $z \in \mathbb{D}$ için holomorftur. @prop:cif-integral-holomorphic gereğince $H[g]$, $\mathbb{D}$ üzerinde holomorftur. Böylece @thm:harm-real-part gereğince $P[g]$, $\mathbb{D}$ üzerinde harmoniktir.

İspattaki toplam ile integralin yer değiştirmesi her sürekli $g$ için işler. $c_n = \frac{1}{2\pi} \int_0^{2\pi} g(t) e^{-int} \, dt$ ile bu şunu verir:
$$ P[g](re^{i\theta}) = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} . $$ {#eq:harm-poisson-series}

::: example ex:harm-poisson-cos (İki Poisson integrali)
1. $g(t) = \cos t = \frac{1}{2}(e^{it} + e^{-it})$ olsun. @eq:harm-poisson-series içinde yalnızca $n = \pm 1$ kalır ve $P[g](re^{i\theta}) = r\cos\theta = x$ olur.
2. $g(t) = \cos^2 t = \frac{1}{2} + \frac{1}{4}(e^{2it} + e^{-2it})$ olsun. O zaman $P[g](re^{i\theta}) = \frac{1}{2} + \frac{1}{2} r^2 \cos 2\theta = \frac{1}{2} + \frac{1}{2}(x^2 - y^2)$ olur.
:::

::: check chk:harm-poisson
1. $P_{0.5}(0)$, $P_{0.5}(\pi/2)$ ve $P_{0.5}(\pi)$ değerlerini hesaplayın.
2. @eq:harm-poisson eşitliğini $u = 1$ ile kullanarak @prop:harm-kernel-properties içindeki 2. maddeyi yeniden kontrol edin.
3. $u$, $\bar{\mathbb{D}}$ yakınında harmonik olsun ve çember üzerinde $0 \le u \le 1$ olsun. $\mathbb{D}$ üzerinde $0 \le u \le 1$ olduğunu iki yolla gösterin: maksimum ilkesiyle ve Poisson formülüyle.
:::
