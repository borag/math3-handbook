---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/08-energy-methods/exercises.md
source_hash: "698cc229"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $U$ sınırlı ve sınırı pürüzsüzdür ve çözümler $\bar U \times [0, T]$ üzerinde ya da $\bar U$ üzerinde $C^2$ sınıfındandır.

::: exercise exr:pne-sine-energy {level=1}
$[0, \pi]$ üzerindeki bir tel $u = \sin x \cos t$ biçiminde hareket eder. Kinetik enerjisini, potansiyel enerjisini ve bunların toplamını hesaplayın. Enerjinin tamamı ne zaman kinetiktir?
:::

::: exercise exr:pne-insulated {level=1}
$[0, 1] \times [0, T]$ üzerinde $u_t = u_{xx}$ ve iki uçta da $u_x = 0$ olsun. $m = \int_0^1 u \, dx$ ortalama değerinin sabit olduğunu, $\int_0^1 (u - m)^2 \, dx$'in büyümediğini ve $u$'nun başlangıcıyla belirlendiğini gösterin.
:::

::: exercise exr:pne-saddle {level=1}
$u = x^2 - y^2$'nin birim disk üzerindeki Dirichlet integralini hesaplayın. Sınır değerleri aynı olan bir $v \ne u$ polinomu bulun ve @eq:pne-pythagoras eşitliğini kontrol edin.
:::

::: exercise exr:pne-neumann-condition {level=1}
$U$'da $-\Delta u = f$ ve $\partial U$ üzerinde $\partial_\nu u = b$ olsun. $\int_U f \, dx + \int_{\partial U} b \, dS = 0$ olduğunu gösterin ve bunun ısı için ne demek olduğunu söyleyin.
:::

::: exercise exr:pne-robin {level=2}
@prop:pne-elliptic önermesinin 3. maddesini ispatlayın. $U$ bağlantılı değilse ispat nerede bozulur?
:::

::: exercise exr:pne-klein-gordon {level=2}
$u_{tt} - \Delta u + u = 0$ için bir enerji bulun ve $\partial U \times [0, T]$ üzerinde $u$'su, $t = 0$'da ise $u$ ve $u_t$'si verilen en çok bir çözüm olduğunu ispatlayın.
:::

::: exercise exr:pne-heat-decay {level=2}
@prop:pne-heat-decay önermesini ispatlayın.
:::

::: exercise exr:pne-density {level=2}
Uçları sabitlenmiş bir telin $[0, L]$ üzerinde sürekli bir $\rho(x) > 0$ kütle yoğunluğu vardır, dolayısıyla $\rho \, u_{tt} = u_{xx}$'tir. Enerjisini bulun ve tekliği ispatlayın. $\int_0^L u_t^2 \, dx$'i ve $\max_x |u|$'yu, bütün $t$'ler için, başlangıçtaki enerjiyle sınırlayın.
:::

::: exercise exr:pne-source {level=2}
$u$, $\bar U$ üzerinde $C^2$ sınıfından ve $-\Delta u = f$ olsun, $\mathcal{A}$, @thm:pne-dirichlet teoremindeki gibi olsun ve $J(v) = \frac12 D(v) - \int_U f v \, dx$ olsun. Bütün $v \in \mathcal{A}$ için $J(v) = J(u) + \frac12 D(v - u)$ olduğunu gösterin.
:::

::: exercise exr:pne-equipartition {level=3}
@prop:pne-equipartition önermesini ispatlayın. $R$ zamanının küçültülemeyeceğini bir örnekle gösterin.
:::

::: exercise exr:pne-cubic {level=3}
$\Omega$, $x_0$, $t_0$, @thm:pne-cone teoremindeki gibi olsun ve $u$, $\Omega \times [0, t_0]$ üzerinde $C^2$ sınıfından ve konide $u_{tt} = \Delta u - u^3$ olsun.

1. $\int_{B_{t_0 - t}} \big( \frac12 u_t^2 + \frac12 |\nabla u|^2 + \frac14 u^4 \big) \, dx$'in artmadığını gösterin.
2. $\tilde u$, $t = 0$'da $\bar B_{t_0}$ üzerinde $u = \tilde u$ ve $u_t = \tilde u_t$ olan, bu türden başka bir çözüm olsun. Konide $u = \tilde u$ olduğunu gösterin.
:::

::: exercise exr:pne-damped {level=3}
@prop:pne-damped önermesini metindeki $F$ fonksiyonuyla ispatlayın.
:::

::: exercise exr:pne-caccioppoli {level=3}
$u$, $\mathbb{R}^n$'de $\bar B(x_0, 2R)$ kapalı yuvarını içeren bir açık küme üzerinde harmonik olsun.

1. $\int_{B(x_0, R)} |\nabla u|^2 \, dx \le \frac{16}{R^2} \int_{B(x_0, 2R)} u^2 \, dx$ Caccioppoli eşitsizliğini ispatlayın. $\Delta u = 0$'ı $\eta^2 u$ ile çarpın; burada $\eta \in C_c^\infty(B(x_0, 2R))$, $0 \le \eta \le 1$, $B(x_0, R)$ üzerinde $\eta = 1$ ve $|\nabla\eta| \le \frac2R$'dir.
2. Liouville teoremini çıkarın: $\mathbb{R}^n$ üzerinde sınırlı bir harmonik fonksiyon sabittir. 1\. maddeyi $u$'nun türevlerine tekrar tekrar uygulayın.
:::

::: exercise exr:pne-maxwell {level=3}
Boş uzayda $E$ elektrik alanı ve $B$ manyetik alanı, ışık hızı $1$ olmak üzere, $E_t = \operatorname{curl} B$ ve $B_t = -\operatorname{curl} E$'yi sağlar. $E$ ve $B$, $\Omega \subseteq \mathbb{R}^3$ ve koni @thm:pne-cone teoremindeki gibi olmak üzere, $\Omega \times [0, t_0]$ üzerinde $C^1$ sınıfından olsun. $t = 0$'da $\bar B_{t_0}$ üzerinde $E = B = 0$ ise bunun konide de geçerli olduğunu gösterin. $\operatorname{div}(E \times B) = B \cdot \operatorname{curl} E - E \cdot \operatorname{curl} B$'yi kullanın.
:::

::: exercise exr:pne-weierstrass {level=4 source=hilbert1904b}
1. @sec:pne-counterexample kısmındaki $J$ Weierstrass integrali için $v_\varepsilon(x) = \frac12 + \frac{\arctan(x/\varepsilon)}{2 \arctan(1/\varepsilon)}$ olsun. $0 < \varepsilon \le 1$ için $J(v_\varepsilon) \le \frac{2\varepsilon}{\pi}$ olduğunu ve sınıfın hiçbir fonksiyonu için $J(v) = 0$ olmadığını gösterin.
2. $W$, $[0, l] \times [0, l']$ dikdörtgeni üzerinde $C^1$ sınıfından ve Dirichlet integrali $D$ olsun. $\big| \int_0^l W(x, l') \, dx - \int_0^l W(x, 0) \, dx \big| \le D + \frac14 l l'$ Hilbert eşitsizliğini ispatlayın.
3. @thm:pne-dirichlet teoremindeki $\mathcal{A}$ sınıfında $D(v_j)$, $D$'nin $d$ infimumuna yakınsasın. $j, k \to \infty$ iken $D(v_j - v_k) \to 0$ olduğunu gösterin.

Hilbert makalesinde sonlu çoklukta yaprağı olan bir Riemann yüzeyi üzerinde bir minimumlaştırıcı dizi alır. 2\. maddeyle, köşeleri rasyonel olan bütün dikdörtgenler üzerindeki integralleri yakınsayan bir alt dizi seçer. Limitlerden, kapalı bir eğri boyunca verilen bir sıçraması olan bir harmonik fonksiyon kurar.
:::

::: exercise exr:pne-friedrichs-lewy {level=4 source=friedrichslewy1928}
1. $|\varphi'| < 1$ olan $\varphi \in C^1[a, b]$ alın. $P = (x_1, t_1)$, $\varphi$'nin grafiğinin üstünde, $P$'den geçen iki $|x - x_1| = t_1 - t$ doğrusunun $P$'nin altında grafikle buluştuğu bir nokta olsun. $G$, grafik ile bu doğrular arasındaki kapalı bölge olsun ve $u$, $G$'yi içeren bir açık küme üzerinde $C^2$ sınıfından ve $u_{tt} = u_{xx}$ olsun. Grafik üzerinde $u = u_t = 0$ ise $u(P) = 0$ olduğunu gösterin. $2u_t (u_{tt} - u_{xx})$'in $G$ üzerinden integralini alın.
2. $\alpha$, $\beta$, $\gamma$, kapalı $|x - x_0| \le t_0 - t$, $t \ge 0$ üçgeni üzerinde sürekli olsun. $u$, bu üçgeni içeren bir açık küme üzerinde $C^2$ sınıfından, $u_{tt} = u_{xx} + \alpha u_t + \beta u_x + \gamma u$ ve $t = 0$'da $u = u_t = 0$ olsun. Üçgende $u = 0$ olduğunu gösterin.

Friedrichs ve Lewy 1. maddeyi bu integralle ispatlar. Karakteristik üçgende tekliği, $a, b > 0$ olmak ve bütün katsayıların birinci türevleri sürekli olmak üzere, $a u_{tt} - b u_{xx} + c u_t + d u_x + e u = 0$ için de ispatlarlar.
:::

::: exercise exr:pne-leapfrog-energy {level=2 compute=true}
@ex:pwv-plucked örneğindeki çekilip bırakılan tel için, $N = 100$ ve @eq:pwv-leapfrog-start başlangıcıyla, @eq:pne-leapfrog-energy enerjisini hesaplayın. $\lambda = 0.9$, $1$ ve $1.05$ ve en çok $10^5$ adım alın. @prop:pne-leapfrog önermesinin 1. maddesi üçü için de geçerlidir. Ne görüyorsunuz?
:::

::: exercise exr:pne-lean-energy {level=1 lean=true}
Lean'de Mathlib ile, `E : ℝ → ℝ` türevlenebilir olsun ve `E 0 = 0`, bütün `t`'ler için `0 ≤ E t` ve `0 < t` için `deriv E t ≤ 0` olsun. `0 ≤ t` için `E t = 0` olduğunu ispatlayın. `antitoneOn_of_deriv_nonpos`'u kullanın.
:::

## Konuşalım

- Bir çubuğun başlangıcını neden unuttuğunu, bir telin ise neden unutmadığını bir arkadaşınıza açıklayın.
- Isı akışının geçmişi biriciktir, yine de onu hesaplayamazsınız. Teklik size uygulamada ne verir?
- İnşaatçılar yüksek bir kulenin sönümleyicilerini neden yapabildikleri kadar güçlü yapmaz?
- Proje: bir gitar telini ya da asılı bir ipi ağır çekimde filme alın. Genliğinin nasıl düştüğünü ölçün ve $a$ sönümünü bulun.
