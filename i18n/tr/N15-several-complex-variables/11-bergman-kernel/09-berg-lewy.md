---
title: "Çözümü olmayan bir denklem"
source: content/N15-several-complex-variables/11-bergman-kernel/09-berg-lewy.md
source_hash: "ece847e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C} \times \mathbb{R}$ üzerinde $L = \frac{\partial}{\partial \bar z} - i z \frac{\partial}{\partial t}$ olsun. Bu, $\operatorname{Re} w$ için $t$ yazılmış olarak, $\operatorname{Im} w = \lvert z \rvert^2$ hiperyüzeyinin @eq:berg-heisenberg alanıdır. $L u = f$ denklemi doğrusaldır, katsayıları polinomdur ve $L$ hiçbir yerde 0 değildir. Daha basit olan $\partial u / \partial \bar z = f$ denkleminin her pürüzsüz $f$ için yerel bir çözümü vardır. $f = t$ sağ tarafını deniyoruz. Şu bulunur:
$$ u = \bar z t + \tfrac i2 z \bar z^2 , \qquad L u = t + i z \bar z - i z \bar z = t . $$ {#eq:berg-lewy-example}
1957'de Hans Lewy, birçok pürüzsüz $f(t)$ fonksiyonu için hiç çözüm olmadığını buldu [@lewy1957].

::: theorem thm:berg-lewy (Lewy) {lean="none: not in Mathlib"}
$\psi$, $0$ çevresindeki bir aralık üzerinde $C^1$ sınıfından gerçek bir fonksiyon olsun. $0$'ın $\mathbb{C} \times \mathbb{R}$'deki bir komşuluğu üzerinde, $C^1$ sınıfından ve şunu sağlayan bir $u$ fonksiyonu olduğunu varsayalım:
$$ \frac{\partial u}{\partial \bar z} - i z \, \frac{\partial u}{\partial t} = \psi'(t) . $$ {#eq:berg-lewy}
O zaman $\psi$, $0$ yakınında gerçek analitiktir.
:::

::: proof
$u$, $\lvert z \rvert^2 \le S$ ve $\lvert t \rvert < \tau$ için @eq:berg-lewy denklemini sağlasın. Çemberler üzerinde integral alıyoruz. $0 \le s \le S$ ve $\lvert t \rvert < \tau$ için şu tanımı yapalım:
$$ U(s, t) = \oint_{\lvert z \rvert = \sqrt s} u(z, t) \, dz = i \sqrt s \int_0^{2\pi} u(\sqrt s \, e^{i\theta}, t) \, e^{i\theta} \, d\theta . $$ {#eq:berg-circle-integral}
O zaman $U$ ve $\partial U / \partial t$ süreklidir ve $U(0, t) = 0$'dır. @prop:cint-green ve denklem gereğince şu geçerlidir:
$$ U(s, t) = 2i \int_{\lvert z \rvert^2 < s} \frac{\partial u}{\partial \bar z} \, d\lambda = - 2 \int_{\lvert z \rvert^2 < s} z \, \frac{\partial u}{\partial t} \, d\lambda + 2 \pi i s \, \psi'(t) . $$
Son integralde $z = \sqrt\sigma \, e^{i\theta}$ alın; demek ki $d\lambda = \frac12 \, d\sigma \, d\theta$'dır. @eq:berg-circle-integral eşitliğinin $t$'ye göre türevi gereğince $\theta$ üzerinden integral $-i \, \frac{\partial U}{\partial t}(\sigma, t)$'dir. Demek ki şu elde edilir:
$$ U(s, t) = i \int_0^s \frac{\partial U}{\partial t}(\sigma, t) \, d\sigma + 2 \pi i s \, \psi'(t) , \qquad \frac{\partial U}{\partial s} = i \, \frac{\partial U}{\partial t} + 2 \pi i \, \psi'(t) . $$ {#eq:berg-lewy-ode}
Şimdi $V(s, t) = U(s, t) + 2 \pi \psi(t)$ olsun. Bu, $\frac{\partial V}{\partial s} = i \frac{\partial V}{\partial t}$ olan, $C^1$ sınıfından bir fonksiyondur. $\omega = t + i s$ karmaşık değişkeni için bu, şu denklemdir:
$$ \frac{\partial V}{\partial \bar\omega} = \frac12 \Bigl( \frac{\partial V}{\partial t} + i \, \frac{\partial V}{\partial s} \Bigr) = 0 . $$
Demek ki $V$, $0 < s < S$, $\lvert t \rvert < \tau$ dikdörtgeni üzerinde $\omega$'ya göre holomorftur. $s = 0$ kenarına kadar süreklidir ve orada $2 \pi \psi(t)$ gerçek değerlerini alır. @thm:harm-schwarz-reflection teoreminin 2. maddesi gereğince $0$ yakınında holomorf bir fonksiyona genişler. O hâlde $\psi$ gerçek analitiktir.
:::

@fig:berg-circles ispatın iki değişkenini gösteriyor. @eq:berg-lewy-example örneğinde $\psi = \frac12 t^2$'dir ve ispat $V = \pi (t + is)^2$ verir.

::: figure fig:berg-circles {fig=n15-berg-circles width=0.95 panels=2}
Solda: üzerlerinde $u(\cdot, t)$'nin integralinin alındığı $\lvert z \rvert^2 = s$ çemberleri. Sağda: $\omega = t + is$ düzlemi. $V$ fonksiyonu gri dikdörtgen üzerinde holomorftur ve $s = 0$ kenarında gerçektir.
:::

Demek ki $0$ yakınında gerçek analitik olmayan gerçek bir $\psi$ $C^\infty$ fonksiyonu için $f = \psi'$ ise $L u = f$ denkleminin $0$ yakınında $C^1$ çözümü yoktur. Bir örnek şudur:
$$ \psi(t) = e^{-1/t^2} , \qquad f(t) = \frac{2}{t^3} \, e^{-1/t^2} , \qquad \psi(0) = f(0) = 0 . $$ {#eq:berg-no-solution}
$\psi$'nin $0$'daki bütün türevleri 0'dır, ama $\psi \ne 0$'dır. $f$ gerçek analitikse Cauchy-Kovalevskaya teoremi (@thm:pcl-kovalevskaya) yerel bir çözüm verir, çünkü $z = x + iy$ ile, $L$'de $\partial / \partial x$'in katsayısı sıfırdan farklıdır. Demek ki pürüzsüz ve gerçek analitik sağ taraflar farklı davranır. Neden, $[L, \bar L] = 2i \, \partial / \partial t$ komütatörü, yani Levi formudur. $\operatorname{Im} w = 0$ düz hiperyüzeyi için alan $\partial / \partial\bar z$'dir ve orada her pürüzsüz sağ taraf için bir çözüm vardır.

## Sınırın kompleksi

Kohn ve Rossi [@kohnrossi1965] teğetsel denklemlerden, $\bar\partial$'nin kompleksine koşut olarak, sınır üzerinde $\bar\partial_b$ operatörlerinden oluşan bir kompleks yaptı. Fonksiyonlar üzerinde $\bar\partial_b f = 0$, $f$'nin bir CR fonksiyonu olduğunu söyler. $\mathbb{C}^2$'deki yuvar için $\bar\partial_b u = \alpha$ denklemi, @eq:berg-sphere-field alanıyla bir tane $L u = f$ denklemidir ve @thm:berg-lewy gereğince her zaman çözülebilir değildir.

Bölgenin içinde durum daha iyidir. Kohn'un $\bar\partial$-Neumann problemi için teoremi [@kohn1963; @kohn1964] şunu söyler. $\Omega$, sınırı $C^\infty$ olan güçlü sözde dışbükey bir bölge ve $\alpha$, katsayıları $C^\infty(\overline\Omega)$'da olan ve $\bar\partial\alpha = 0$'ı sağlayan bir $(0, 1)$-form olsun. O zaman $\bar\partial u = \alpha$'nın $L^2(\Omega)$'da en küçük normlu $u$ çözümü $C^\infty(\overline\Omega)$'dadır. $\alpha = \bar\partial f$ ile bu çözüm $f - P_\Omega f$'dir. Demek ki $P_\Omega$ izdüşümü, Kısım 11.5'te kullandığımız gibi, $C^\infty(\overline\Omega)$'yı kendi içine götürür.

::: check chk:berg-lewy
1. $L u = 1$'in bir çözümünü bulun.
2. İspat, $\psi$'nin gerçek olduğunu nerede kullanır?
3. $\psi(t) = \lvert t \rvert^3$ olsun. @eq:berg-lewy denkleminin $(0, 1)$ noktasının yakınında ve $(0, 0)$ yakınında bir $C^1$ çözümü var mıdır?
:::
