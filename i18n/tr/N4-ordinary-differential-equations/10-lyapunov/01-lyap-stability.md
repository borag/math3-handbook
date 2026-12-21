---
title: Kararlı ve kararsız denge noktaları
source: content/N4-ordinary-differential-equations/10-lyapunov/01-lyap-stability.md
source_hash: "4b6ec4df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Denge noktası, yerinden kımıldamayan bir çözümdür. Bu bölümün sorusu, ona yakın başlayan çözümlere ne olduğudur. Bölüm 1 bu soruyu tek denklem için faz doğrusu üzerinde $f$'nin işaretiyle cevapladı (@thm:foe-phase-line). Bölüm 2 ise doğrusal sistemler için özdeğerlerle cevapladı. Bu kısım, genel bir sistem için tanımları verir ve iki doğal özelliğin, yani yakında kalmanın ve geri dönmenin, birbirinden farklı olduğunu örneklerle gösterir. Bu bölümde $\mathbf{f}$, açık bir $W \subseteq \mathbb{R}^n$ kümesi üzerinde $C^1$ sınıfındandır ve $\mathbf{p} \in W$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin (@eq:exu-autonomous) bir denge noktasıdır, yani $\mathbf{f}(\mathbf{p}) = \mathbf{0}$. Akış için $\varphi_t$ (@def:exu-flow), Öklid normu için $\lVert \cdot \rVert$ ve $\mathbf{p}$ etrafındaki açık yuvar için $B_r = \{ \mathbf{x} : \lVert \mathbf{x} - \mathbf{p} \rVert < r \}$ yazarız.

## Tanımlar

::: definition def:lyap-stable (Kararlı denge noktası)
Her $\varepsilon > 0$ için şu koşulu sağlayan bir $\delta > 0$ varsa $\mathbf{p}$ noktasına **kararlı denge noktası** (stable equilibrium) denir: her $\boldsymbol{\xi} \in B_\delta$ noktasının bütün $t \ge 0$ için tanımlı bir çözümü vardır ve
$$ \lVert \varphi_t(\boldsymbol{\xi}) - \mathbf{p} \rVert < \varepsilon \qquad \text{şu değerlerin her biri için: } t \ge 0 . $$ {#eq:lyap-stable}
Kararlı olmayan bir denge noktasına **kararsız denge noktası** (unstable equilibrium) denir.
:::

::: lean def:lyap-stable
:::

Bazı kitaplar “Lyapunov anlamında kararlı” der. Tanım, küçük olsun büyük olsun her $\varepsilon$ için bir $\delta$ ister. Tanımı küçük $\varepsilon$ değerleri için kontrol etmek yeter, çünkü $\varepsilon$ için çalışan bir $\delta$ daha büyük her $\varepsilon$ için de çalışır. Kararsız olmak, bunun değillemesidir: öyle bir $\varepsilon > 0$ vardır ki her $B_\delta$ yuvarı, çözümü bir $t \ge 0$ anında $B_\varepsilon$ dışına çıkan ya da var olmayı bırakan bir nokta içerir. Diğer bütün çözümler yakında kalsa bile, dışarı çıkan tek bir çözüm yeter.

::: definition def:lyap-asymptotic (Asimptotik kararlı denge noktası)
$\mathbf{p}$ kararlıysa ve her $\boldsymbol{\xi} \in B_\eta$ için $t \to \infty$ iken $\varphi_t(\boldsymbol{\xi})$, $\mathbf{p}$ noktasına yakınsayacak biçimde bir $\eta > 0$ varsa, $\mathbf{p}$ noktasına **asimptotik kararlı denge noktası** (asymptotically stable equilibrium) denir.
:::

::: lean def:lyap-asymptotic
:::

İkinci koşul tek başına, $\mathbf{p}$ noktasının yakınındaki noktaları çektiğini söyler. $\mathbf{x}' = A\mathbf{x}$ doğrusal sistemi için A1, her çözüm $\mathbf{0}$'a yakınsadığında sistemin kararlı olduğunu söylemişti (@def:stable). Bu bölümün diliyle bu, $\mathbf{0}$'ın asimptotik kararlı bir denge noktası olduğu anlamına gelir. @cor:jor-stability gereğince bu, ancak ve ancak $A$'nın her özdeğerinin gerçek kısmı negatifse gerçekleşir.

@fig:lyap-definitions üç durumu gösteriyor. Her panelde kesikli çemberin yarıçapı $\varepsilon$, taralı dairenin yarıçapı $\delta$'dır.

::: figure fig:lyap-definitions {fig=n4-lyap-definitions width=1.0}
(a) $x_1' = x_2$, $x_2' = -4 x_1$ merkezi: yörüngeler $4 x_1^2 + x_2^2 = c$ elipsleridir ve yarıçapı $\delta = \varepsilon/2$ olan dairede başlayan bir çözüm, yarıçapı $\varepsilon$ olan dairede kalır. (b) $x_1' = -\frac14 x_1 + x_2$, $x_2' = -x_1 - \frac14 x_2$ kararlı odağı: çözüm $\mathbf{0}$'a yakın kalır ve ona yakınsar. (c) @ex:lyap-attract sistemi: orijin dışındaki her yörünge $(1, 0)$ denge noktasına yakınsar, ama onun hemen üstünde başlayan yörünge çemberin çevresinde bir kez dolanır.
:::

## Doğrusal örnekler

::: example ex:lyap-linear-cases (Düzlemde doğrusal sistemler)
@thm:lsys-classification içindeki gibi, gerçek bir $2 \times 2$ matris $A$ için $\mathbf{x}' = A\mathbf{x}$ olsun.

1. Her iki özdeğerin gerçek kısmı negatifse (kararlı düğüm ya da odak), $\mathbf{0}$ asimptotik kararlıdır. $t \ge 0$ için $\lVert e^{tA} \rVert \le M$ sınırı, $\delta = \varepsilon / M$ ile kararlılığı verir.
2. $A$'nın özdeğerleri $\omega > 0$ için $\pm i\omega$ ise (merkez), yörüngeler $\mathbf{0}$ etrafındaki elipslerdir. Çözümler, başlangıç büyüklüklerinin bir sabitle çarpımı ile sınırlıdır, bu yüzden $\mathbf{0}$ kararlıdır. $\mathbf{0}$ dışında hiçbir çözüm $\mathbf{0}$'a yakınsamaz, bu yüzden asimptotik kararlı değildir.
3. Bir $\lambda$ özdeğeri gerçek ve pozitifse ve özvektörü $\mathbf{v}$ ise, $\varphi_t(s\mathbf{v}) = s e^{\lambda t} \mathbf{v}$ çözümü, $s \ne 0$ ne kadar küçük olursa olsun her yuvarın dışına çıkar. Yani $\mathbf{0}$ kararsızdır. Bu, eyeri ve kararsız düğümü kapsar.
:::

Doğrusal olmayan bir sistem için Bölüm 9, $\mathbf{p}$ yakınında $\mathbf{f}$'yi doğrusallaştırması $A = D\mathbf{f}(\mathbf{p})$ ile karşılaştırır. Çekici denge noktaları üzerine teoremi, $A$'nın her özdeğerinin gerçek kısmı negatif olduğunda $\mathbf{p}$'nin asimptotik kararlı olduğunu söyler. Bir özdeğerin gerçek kısmı pozitifse $\mathbf{p}$ kararsızdır. Özdeğerler sanal eksen üzerindeyse doğrusallaştırma karar vermez. Örneğin $x' = -x^3$ ve $x' = x^3$ denklemlerinin $0$ noktasındaki doğrusallaştırması aynıdır: $x' = 0$. Faz doğrusu, $0$'ın birinci denklem için asimptotik kararlı, ikinci denklem için kararsız olduğunu gösterir. Lyapunov fonksiyonları, faz doğrusunun bulunmadığı düzlemde ve $\mathbb{R}^n$ içinde bu tür durumlara karar verir.

## Çekmek yetmez

Bir boyutta, yakınındaki bütün noktaları çeken bir denge noktası kararlıdır. Düzlemde bu geçerli değildir.

::: example ex:lyap-attract (Çeken ama kararlı olmayan)
$W = \mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde, kutupsal koordinatlarda şöyle yazılan sistemi alın:
$$ r' = r (1 - r) , \qquad \theta' = \sin^2 (\theta / 2) . $$ {#eq:lyap-attract}
$x_1 = r\cos\theta$, $x_2 = r\sin\theta$ koordinatlarında bu sistem $x_1' = (1 - r) x_1 - \frac12 (r - x_1) x_2 / r$, $x_2' = (1 - r) x_2 + \frac12 (r - x_1) x_1 / r$ olur, çünkü $\sin^2(\theta/2) = \frac12 (1 - \cos\theta)$ olur. Sağ taraf $W$ üzerinde $C^1$ sınıfındandır. Tek denge noktası $\mathbf{p} = (1, 0)$'dır; orada $r = 1$ ve $\theta = 0$ olur.

Her çözüm $\mathbf{p}$'ye yakınsar. Yarıçap $r' = r(1 - r)$ denklemini sağlar, bu yüzden $r(0) > 0$ için $r(t) \to 1$ olur. Açı için $\theta' \ge 0$ olur ve açı denkleminin denge noktaları $2\pi$'nin katlarıdır. $\theta(0) \in (0, 2\pi)$ ise açı @thm:foe-phase-line gereğince $2\pi$'ye kadar artar, $\theta(0) = 0$ ise $0$'da kalır. Her iki durumda da $\varphi_t(\boldsymbol{\xi}) \to (1, 0)$ olur.

Ama $\mathbf{p}$ kararlı değildir. $\varepsilon = 1$ ve herhangi bir $\delta > 0$ alın ve $r = 1$ üzerinde, küçük bir $\theta(0) \in (0, \delta)$ açısıyla başlayın. Çözüm birim çember üzerinde kalır ve açısı $\theta(0)$'dan $2\pi$'ye artar. Bu yolda $\pi$ açısından, yani $\mathbf{p}$'ye uzaklığı $2$ olan $(-1, 0)$ noktasından geçer.
:::

@fig:lyap-definitions içindeki (c) paneli bu akışı gösteriyor. Asimptotik kararlılık tanımında iki koşul da gereklidir. Vinograd, bütün düzlemde, tek denge noktası orijin olan aynı türden bir örnek vermiştir. Bu tür örnekler uygulamalarda nadirdir, ama asimptotik kararlılığın ispatının kararlılığı da ispatlaması gerektiğini gösterir.

::: check chk:lyap-stability
1. $0$, $x' = 0$ denkleminin kararlı bir denge noktası mıdır? Asimptotik kararlı mıdır?
2. $\xi < 0$ noktasında başlayan her çözüm $0$'a yakınsasa da, $0$'ın $x' = x^2$ denkleminin kararsız bir denge noktası olduğunu gösterin.
3. Hangi gerçek $a$ değerleri için $\mathbf{0}$, $x_1' = a x_1$, $x_2' = -x_2$ sisteminin kararlı bir denge noktasıdır? Hangi $a$ için asimptotik kararlıdır?
:::
