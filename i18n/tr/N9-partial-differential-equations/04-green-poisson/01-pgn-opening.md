---
title: "Bir nokta yük"
source: content/N9-partial-differential-equations/04-green-poisson/01-pgn-opening.md
source_hash: "ba957fb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Temel çözüm

$\mathbb{R}^n$'nin orijinindeki küçük bir kaynak, her birim zamanda bir birim ısı verir. Durum durağandır. $r$ uzaklığında sıcaklık kaçtır? $r$ yarıçaplı küreden birim zamanda geçen ısı, her $r$ için $1$'dir. Simetri gereğince akı, alanı $n\omega_n r^{n-1}$ olan kürenin bütün noktalarında aynıdır. Demek ki $\varphi(r)$ sıcaklığı şunu sağlar:
$$ -\varphi'(r) = \frac{1}{n \omega_n r^{n-1}} . $$ {#eq:pgn-flux-density}
Bir integral alma, $\varphi$'yi bir sabit farkıyla verir. $n \ge 3$ için sabiti, $r \to \infty$ iken $\varphi(r) \to 0$ olacak biçimde seçeriz. $n = 2$ için bu olanaksızdır ve $\varphi(1) = 0$ seçeriz.

::: definition def:pgn-phi (Laplace operatörünün temel çözümü)
$x \in \mathbb{R}^n$, $x \ne 0$ için şunu alın:
$$ \Phi(x) = -\frac{1}{2\pi} \log |x| \ \ (n = 2) , \qquad \Phi(x) = \frac{1}{n(n - 2)\omega_n} \, |x|^{2 - n} \ \ (n \ge 3) . $$ {#eq:pgn-phi}
:::

::: lean def:pgn-phi
:::

$\mathbb{R}^3$'te $\omega_3 = \frac{4\pi}{3}$ ve $\Phi(x) = \frac{1}{4\pi|x|}$'tir. Düzlemde $\Phi$, $|x| > 1$ için negatiftir. Fonksiyon @prop:plp-radial gereğince $x \ne 0$ için harmoniktir. Birinci türevleri şöyledir:
$$ \nabla \Phi(x) = -\frac{x}{n \omega_n |x|^n} , \qquad |\nabla \Phi(x)| = \frac{1}{n \omega_n |x|^{n-1}} , $$ {#eq:pgn-gradient}
ve bu, her $n \ge 2$ için geçerlidir. Aynı fonksiyon, uygun birimlerde, $1$ nokta yükünün elektrik potansiyelidir ve $-\nabla\Phi$ yükün alanıdır (@fig:pgn-opening). Bundan sonra elektriğin sözcüklerini kullanıyoruz: $a$ noktasındaki bir $q$ yükünün potansiyeli $q \, \Phi(x - a)$'dır.

::: figure fig:pgn-opening {fig=n9-pgn-opening width=0.95}
(a) $n = 3$ için, bir nokta yükün $-\nabla \Phi$ alanı ve $\Phi$'nin, yükten geçen bir düzlemdeki seviye kümeleri. $\Phi$'nin çemberler üzerindeki değerleri eşit adımlarla değişir, dolayısıyla yükün yakınında çemberler sıklaşır. (b) $n = 2$ ve $n = 3$ için $\Phi(r)$. $n = 2$ için $r \to \infty$ iken potansiyel hiçbir sayının üstünde kalmaz.
:::

::: example ex:pgn-flux (Her küreden geçen akı)
$\partial B(0, r)$ küresi üzerinde dışa doğru normal $\nu = \frac{x}{r}$'dir, dolayısıyla $\partial_\nu \Phi = \nabla\Phi \cdot \nu = -\frac{1}{n\omega_n r^{n-1}}$'dir. Bu, küre üzerinde sabittir ve şu geçerlidir:
$$ \int_{\partial B(0, r)} \partial_\nu \Phi \, dS = -1 \qquad \text{şu değerlerin her biri için: } r > 0 . $$ {#eq:pgn-flux}
$\Phi$'nin bütün yuvara $C^2$ sınıfından bir genişlemesi olsaydı diverjans teoremi burada $0$ verirdi. Bütün akı $0$ noktasından gelir.
:::

@prop:cvar-power-integrable gereğince $|x|^{-a}$, $0$'ın yakınında ancak ve ancak $a < n$ ise integrallenebilirdir. Demek ki $\Phi$ ve $\nabla\Phi$, $\mathbb{R}^n$ üzerinde [[locally-integrable-function|yerel integrallenebilirdir]]. İkinci türevlerin büyüklüğü $|x|^{-n}$ mertebesindedir ve bunlar yerel integrallenebilir değildir. Demek ki $\Delta$'nın iki türevini birden $\Phi$'nin üzerine koyamayız.

## Poisson denklemi

$f$ yoğunluğuyla yayılmış bir yük, $y$ noktalarındaki küçük $f(y) \, dy$ yüklerinin bir toplamıdır. Potansiyeli, potansiyellerin integrali olmalıdır.

::: definition def:pgn-newtonian (Newton potansiyeli)
$f$, $\mathbb{R}^n$ üzerinde sürekli olsun ve bir yuvarın dışında $f = 0$ olsun. $f$'nin **Newton potansiyeli** (Newtonian potential) şudur:
$$ u(x) = \int_{\mathbb{R}^n} \Phi(x - y) f(y) \, dy = \int_{\mathbb{R}^n} \Phi(z) f(x - z) \, dz . $$ {#eq:pgn-newtonian}
:::

::: lean def:pgn-newtonian
:::

İntegraller yakınsar, çünkü $\Phi$ yerel integrallenebilirdir, $f$ ise sınırlıdır ve uzakta sıfırdır. $-\Delta u = f$ denklemine **Poisson denklemi** (Poisson's equation) denir.

::: theorem thm:pgn-newtonian (Newton potansiyeli Poisson denklemini çözer) {lean="none: Mathlib has no Newtonian potential and no derivative of a convolution with a singular kernel"}
$f$, $\mathbb{R}^n$ üzerinde $C^1$ sınıfından olsun ve bir $B(0, R)$ yuvarının dışında $f = 0$ olsun. O zaman $f$'nin $u$ Newton potansiyeli $\mathbb{R}^n$ üzerinde $C^2$ sınıfındandır ve $-\Delta u = f$'dir. Bütün $i$ ve $j$'ler için şunlar geçerlidir:
$$ \partial_i u(x) = \int \partial_i \Phi(z) \, f(x - z) \, dz , \qquad \partial_j \partial_i u(x) = \int \partial_i \Phi(z) \, \partial_j f(x - z) \, dz . $$ {#eq:pgn-derivatives}
:::

::: proof
Plan: birinci türevi $f$'nin üzerine koyun ve onu küçük bir yuvarın dışında diverjans teoremiyle $\Phi$'ye taşıyın. Sonra ikinci türevi $f$'nin üzerine koyun. Böylece $0$'ın yakınında $\Phi$'nin hiçbir ikinci türevinin integrali alınmaz.

*Adım 1.* Bir $\rho > 0$ alın, sabit kalsın ve $|x| < \rho$ olsun. $f(x - z) \ne 0$ ya da $\nabla f(x - z) \ne 0$ ise $|x - z| \le R$'dir, dolayısıyla $|z| < R' = R + \rho + 1$'dir. $M$, $|f|$ ve $|\nabla f|$ için bir sınır olsun. $\Phi(z) f(x - z)$ integrantının, $x_i$'nin fonksiyonu olarak, türevi $\Phi(z) \, \partial_i f(x - z)$'dir ve bunun mutlak değeri $|z| < R'$ için en çok $M |\Phi(z)|$, öteki $z$'ler için $0$'dır. Bu sınır integrallenebilirdir ve $x$'e bağlı değildir. @thm:mct-parameter-derivative gereğince şu geçerlidir:
$$ \partial_i u(x) = \int \Phi(z) \, \partial_i f(x - z) \, dz . $$ {#eq:pgn-first-derivative}

*Adım 2.* $0 < \varepsilon < 1$ olsun ve $A_\varepsilon$, $\varepsilon < |z| < R'$ kabuğu olsun. $z$'ye göre $\partial_i f(x - z) = -\frac{\partial}{\partial z_i} f(x - z)$'dir. Demek ki $A_\varepsilon$ üzerinde şu geçerlidir:
$$ \Phi(z) \, \partial_i f(x - z) = \partial_i \Phi(z) \, f(x - z) - \frac{\partial}{\partial z_i} \big( \Phi(z) f(x - z) \big) . $$
@eq:plp-divergence diverjans teoremini $A_\varepsilon$ üzerinde $\Phi(z) f(x - z) e_i$ alanına uygulayın. Bu alan dış kürenin yakınında $0$'dır. İç küre üzerinde $A_\varepsilon$'un dışa doğru normali $-\frac{z}{\varepsilon}$'dur. Dolayısıyla şu elde edilir:
$$ \int_{A_\varepsilon} \Phi(z) \, \partial_i f(x - z) \, dz = \int_{A_\varepsilon} \partial_i \Phi(z) \, f(x - z) \, dz + \int_{|z| = \varepsilon} \Phi(z) f(x - z) \, \frac{z_i}{\varepsilon} \, dS(z) . $$
Son integralin mutlak değeri en çok $M \cdot |\Phi(\varepsilon e_1)| \cdot n\omega_n \varepsilon^{n-1}$'dir. Bu, $n = 2$ için $M \varepsilon |\log \varepsilon|$, $n \ge 3$ için $\frac{M \varepsilon}{n - 2}$'dir ve $\varepsilon$ ile birlikte $0$'a yakınsar. Öteki iki integral, baskın yakınsaklık gereğince $\mathbb{R}^n$ üzerindeki integrallere yakınsar, çünkü $\Phi$ ve $\partial_i \Phi$, $|z| < R'$ için integrallenebilirdir. Bu, @eq:pgn-derivatives içindeki birinci formüldür.

*Adım 3.* Bu formülde $x$ yalnızca $f$'de geçer. Adım 1'deki gibi, integrantın $x_j$'ye göre türevi mutlak değerce $|z| < R'$ için en çok $M |\nabla \Phi(z)|$, öteki $z$'ler için $0$'dır. Bu sınır integrallenebilirdir ve ikinci formülü elde ederiz. $\partial_j f$ fonksiyonu süreklidir ve aynı sınır, $x_k \to x$ için baskın yakınsaklığa izin verir. Demek ki $u$'nun ikinci türevleri süreklidir. Birinci türevler ve $u$ da öyledir.

*Adım 4.* @eq:pgn-derivatives içinde $j = i$ alın ve toplayın:
$$ \Delta u(x) = \int \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz = \lim_{\varepsilon \to 0} \int_{A_\varepsilon} \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz . $$
$A_\varepsilon$ üzerinde $\Phi$ fonksiyonu harmoniktir. Demek ki $f(x - z) \nabla \Phi(z)$ alanının $z$'ye göre diverjansı $-(\nabla f)(x - z) \cdot \nabla\Phi(z)$'dir. @eq:pgn-gradient gereğince iç küre üzerinde $\nabla\Phi(z) \cdot \big( {-\frac{z}{\varepsilon}} \big) = \frac{1}{n\omega_n \varepsilon^{n-1}}$'dir. Diverjans teoremi şunu verir:
$$ \int_{A_\varepsilon} \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz = -\frac{1}{n \omega_n \varepsilon^{n-1}} \int_{|z| = \varepsilon} f(x - z) \, dS(z) = -M_f(x, \varepsilon) . $$ {#eq:pgn-small-sphere}
$f$ sürekli olduğundan $M_f(x, \varepsilon)$ ortalaması $f(x)$'e yakınsar. Demek ki $\Delta u(x) = -f(x)$'tir.
:::

Yalnızca sürekli olan $f$ için $u$, $C^1$ sınıfındandır, ama ikinci türevler var olmayabilir. [@gilbargtrudinger2001, Bölüm 4] bir örnek içerir ve $f$ üzerine bir Hölder koşulunun yeterli olduğunu da gösterir.

İki çözüm arasındaki fark bir harmonik fonksiyondur, dolayısıyla birçok çözüm vardır. $n \ge 3$ için potansiyel, $|x| \to \infty$ iken $u(x) \to 0$ koşulunu sağlar, çünkü $|y| \le R$ için düzgün olarak $\Phi(x - y) \to 0$ olur. $\mathbb{R}^n$ üzerinde, sonsuzda $0$'a yakınsayan bir harmonik fonksiyon sınırlıdır ve @cor:plp-liouville onun $0$ olduğunu gösterir. Demek ki $n \ge 3$ için $0$'a yakınsayan biricik çözüm Newton potansiyelidir. $n = 2$ için potansiyel, büyük $|x|$ için $-\frac{1}{2\pi} \big( \int f \, dy \big) \log |x|$ gibi davranır.

## $-\Delta \Phi = \delta$'nın anlamı

$\varphi \in C_c^\infty(\mathbb{R}^n)$, yani bir yuvarın dışında sıfır olan pürüzsüz bir fonksiyon olsun. $f(z) = \varphi(-z)$ alın. $\Delta$'nın iki türevi de adım 1'deki yolla $f$'nin üzerine geçebilir, dolayısıyla $\Delta u(0) = \int \Phi(z) \, \Delta\varphi(z) \, dz$'dir. @thm:pgn-newtonian gereğince bu, $-f(0)$'dır. Dolayısıyla şu geçerlidir:
$$ \int_{\mathbb{R}^n} \Phi(z) \, \big( {-\Delta \varphi}(z) \big) \, dz = \varphi(0) \qquad \text{şu fonksiyonların her biri için: } \varphi \in C_c^\infty(\mathbb{R}^n) . $$ {#eq:pgn-delta}
$-\Delta \Phi = \delta$ kısa formülünün kesin anlamı budur. N7 distribüsyonların türevlerini tanımlar; orada $E = -\Phi$, $\Delta$'nın bir [[pde-fundamental-solution|temel çözümüdür]].

## Düzgün yoğunluklu bir yuvar

::: example ex:pgn-uniform-ball (Düzgün yoğunluklu bir yuvarın potansiyeli)
$n = 3$ olsun; $B(0, R)$ üzerinde $f = 1$, başka yerlerde $f = 0$ olsun. İnce kabukların potansiyellerini topluyoruz. @eq:plp-newton ile verilen Newton teoremi gereğince, yarıçapı $s$ ve kalınlığı $ds$ olan kabuğun kütlesi $4\pi s^2 \, ds$, potansiyeli $\frac{4\pi s^2 \, ds}{4\pi \max(s, |x|)}$'tir. Bu, $r = |x| \le R$ için ve $r \ge R$ için sırasıyla şunları verir:
$$ u = \int_0^r \frac{s^2}{r} \, ds + \int_r^R s \, ds = \frac{R^2}{2} - \frac{r^2}{6} , \qquad u = \int_0^R \frac{s^2}{r} \, ds = \frac{R^3}{3r} . $$ {#eq:pgn-uniform-ball}
Yuvar, dışarıda, toplam kütlesi olan $\frac{4\pi}{3} R^3$ merkezdeymiş gibi, bir nokta yük olarak davranır. Merkezde potansiyel $\frac{R^2}{2}$'dir; bu, yüzeydeki $\frac{R^2}{3}$ değerinin $\frac32$ katıdır.

Yoğunluk $r = R$ küresi üzerinde sıçrar, dolayısıyla @thm:pgn-newtonian orada uygulanamaz. İki formül $r = R$'de uyuşur; $-\frac{R}{3}$ olan türevleri de uyuşur. İkinci türevler içeride $-\frac13$, dışarıda $\frac23$'tür. Demek ki $u$, $C^1$ sınıfındandır ama $C^2$ sınıfından değildir ve $-\Delta u = f$ kürenin dışında kalan noktalarda geçerlidir.
:::

::: check chk:pgn-opening
1. $\omega_4 = \frac{\pi^2}{2}$ ile $n = 4$ için $\Phi(x)$'i bulun.
2. İspatın 2. adımında sınır terimi $0$'a yakınsar, 4. adımında ise $-f(x)$'e yakınsar. Farkı, integrantın küçük küre üzerindeki hangi büyüklüğü yaratır?
3. $a$'daki bir $2$ yükü ve $b$'deki bir $-1$ yükü $B(0, 1)$ içindedir. Bunların $u$ potansiyeli için $-\nabla u$'nun $B(0, 1)$'den dışarıya akısı kaçtır?
:::
