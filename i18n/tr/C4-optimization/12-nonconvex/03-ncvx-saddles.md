---
title: "İkinci mertebeden koşullar ve eyer noktaları"
source: content/C4-optimization/12-nonconvex/03-ncvx-saddles.md
source_hash: "912a0238"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ε-durağan nokta bir eyer noktası olabilir. Bu kısım Bölüm 3'ün ikinci mertebeden koşullarını yöntemler için bir hedefe dönüştürür ve gradyan inişini bir eyer noktasının yakınında izler.

## İkinci mertebeden durağan noktalar

$f$, $C^2$ sınıfından olsun. @prop:kkt-second-order-unconstrained gereğince bir $x^*$ yerel minimum noktasında $\nabla f(x^*) = 0$'dır ve $\nabla^2 f(x^*)$ Hesse matrisi pozitif yarı tanımlıdır; Hesse matrisi pozitif tanımlı olan bir kritik nokta ise kesin yerel minimum noktasıdır. Kısıtlar varken @thm:kkt-second-order, Lagrange fonksiyonunun Hesse matrisini kritik koni üzerinde test eder. Birinci koşulu bir hedef olarak kullanırız. Simetrik bir $H$ matrisinin en küçük özdeğeri için $\lambda_{\min}(H)$ yazarız; böylece $H$ ancak ve ancak $\lambda_{\min}(H) \ge 0$ ise pozitif yarı tanımlıdır.

::: definition def:ncvx-second-order-stationary (İkinci mertebeden durağan nokta)
$f \colon \mathbb{R}^n \to \mathbb{R}$, $C^2$ sınıfından olsun. $\nabla f(x) = 0$ ve $\lambda_{\min}(\nabla^2 f(x)) \ge 0$ ise $x$ noktasına $f$'nin bir **ikinci mertebeden durağan nokta**sı (second-order stationary point) denir. Hesse matrisi $\rho$ sabitiyle Lipschitz olsun ve $\varepsilon > 0$ olsun. Şu koşullar sağlanıyorsa $x$ noktası ikinci mertebeden ε-durağan bir noktadır:
$$ \lVert \nabla f(x) \rVert \le \varepsilon \qquad \text{ve} \qquad \lambda_{\min} \big( \nabla^2 f(x) \big) \ge -\sqrt{\rho \varepsilon} . $$ {#eq:ncvx-eps-second-order}
:::

::: lean def:ncvx-second-order-stationary
:::

İki tolerans aynı biçimde ölçeklenir: $\sqrt{\rho \varepsilon}$'nun birimi Hesse matrisinin birimidir. Bu ölçekleme, Newton yönteminin Y. Nesterov ve B. Polyak'a ait kübik düzenlileştirmesinden gelir; o yöntem böyle noktalar bulur [@nesterov2018, Kısım 4.1].

::: definition def:ncvx-strict-saddle (Kesin eyer noktası)
$f$, $C^2$ sınıfından olsun. $\lambda_{\min}(\nabla^2 f(x)) < 0$ ise $f$'nin $x$ kritik noktasına bir **kesin eyer noktası** (strict saddle point) denir.
:::

::: lean def:ncvx-strict-saddle
:::

Bir kesin eyer noktasında $d^{\mathsf T} \nabla^2 f(x) d < 0$ olan bir $d$ yönü, yani negatif eğrilikli bir yön vardır ve $f$ onun boyunca ikinci mertebede azalır. Dolayısıyla bir kesin eyer noktası yerel minimum noktası değildir. $C^2$ sınıfından bir fonksiyonun her kritik noktası ya ikinci mertebeden bir durağan nokta ya da bir kesin eyer noktasıdır. Güçlük, ikinci mertebeden bir durağan noktanın yerel minimum noktası olmayabilmesidir. $f(x, y) = x^2 + y^3$ fonksiyonunun tek kritik noktası $0$'dır ve oradaki $\operatorname{diag}(2, 0)$ Hesse matrisi pozitif yarı tanımlıdır. Yine de $y < 0$ için $f(0, y) = y^3 < 0$'dır. @sec:ncvx-hard, hiçbir verimli testin böyle durumlara genelde karar veremeyeceğini gösterir. İkinci mertebeden durağanlık, yöntemlerin ulaşabileceği hedeftir.

## Tek eyer noktalı bir fonksiyon

Hesse matrisi $\operatorname{diag}(1, 3y^2 - 1)$ olan şu fonksiyon,
$$ f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4 $$ {#eq:ncvx-saddle}
bu bölümün modelidir (@fig:ncvx-opening).

::: proposition prop:ncvx-saddle-example (Eyer noktalı bir fonksiyonda gradyan inişi) {lean="none: the claims on the critical points and the runs of gradient descent need a long analysis of this function"}
@eq:ncvx-saddle fonksiyonu için:

1. Kritik noktalar, bir kesin eyer noktası olan $(0, 0)$ ve $f = -\frac14$ olan iki global minimum noktası $(0, \pm 1)$'dir.
2. $S = \{ (x, y) : \lvert y \rvert \le \sqrt3 \}$ şeridinde gradyan $L = 8$ ile Lipschitz'dir ve $t = \frac18$ adımlı gradyan inişi $S$'yi kendi içine götürür.
3. $S$ içindeki bir başlangıçtan $\frac18$ adımlı gradyan inişi, $y_0 > 0$ ise $(0, 1)$'e, $y_0 < 0$ ise $(0, -1)$'e ve $y_0 = 0$ ise $(0, 0)$ eyer noktasına yakınsar.
:::

::: proof
1. Gradyan $x = 0$ ve $y(y^2 - 1) = 0$ olduğunda sıfırdır. $0$'da Hesse matrisi $\operatorname{diag}(1, -1)$'dir, dolayısıyla $0$ bir kesin eyer noktasıdır. $(0, \pm 1)$'de $\operatorname{diag}(1, 2)$'dir. $-\frac12 y^2 + \frac14 y^4 = \frac14 (y^2 - 1)^2 - \frac14$ olduğundan $f \ge -\frac14$'tür ve eşitlik yalnızca $(0, \pm 1)$'de geçerlidir.
2. $S$ üzerinde Hesse matrisinin özdeğerleri $1$ ve $3y^2 - 1 \in [-1, 8]$'dir, dolayısıyla gradyan dışbükey $S$ kümesinde $L = 8$ ile Lipschitz'dir. $t = \frac18$ ile bir adım $(x, y)$'yi $(\frac78 x, \varphi(y))$'ye götürür; burada
$$ \varphi(y) = y - \frac{y^3 - y}{8} = \frac{y (9 - y^2)}{8} . $$
$\varphi$ tek fonksiyondur ve $[-\sqrt3, \sqrt3]$ üzerinde $\varphi'(y) = (9 - 3y^2)/8 \ge 0$'dır. Dolayısıyla $\varphi$ orada artandır ve $\lvert \varphi(y) \rvert \le \varphi(\sqrt3) = 3\sqrt3/4 < \sqrt3$ olur.
3. Birinci koordinat $(\frac78)^k x_0 \to 0$'dır. $\varphi$'nin sabit noktaları $y(1 - y^2) = 0$'ın çözümleridir, yani $0$ ve $\pm 1$'dir. $0 < y < 1$ olsun. O zaman $\varphi(y) - y = y(1 - y^2)/8 > 0$ ve $\varphi(y) < \varphi(1) = 1$'dir, dolayısıyla $y_k$ dizisi artar ve $1$'in altında kalır. Limiti $(0, 1]$ içinde bir sabit noktadır, dolayısıyla $1$'dir. $1 < y_0 \le \sqrt3$ için aynı akıl yürütme $y_k$'nin $1$'e azaldığını gösterir. Negatif $y_0$ için sonuç simetriden çıkar ve $y_0 = 0$ her $k$ için $y_k = 0$ verir.
:::

Şerit önemlidir. $y_0 = 3$'ten adım, oradaki eğrilik için fazla uzundur: $\varphi(3) = 0$'dır ve oradan yinelemeler eyer noktasına yakınsar.

## Kararlı manifold

Yinelemelerin eyer noktasına yakınsadığı başlangıçların kümesi $y = 0$ doğrusudur. Bu, $g(x, y) = (\frac78 x, \varphi(y))$ dönüşümünün $0$ sabit noktasının kararlı manifoldudur. $Dg(0) = \operatorname{diag}(\frac78, \frac98)$ türevinin bir özdeğeri $1$'den küçük, biri büyüktür, dolayısıyla $0$, $g$'nin hiperbolik bir sabit noktasıdır. Akışlar için böyle bir küme, kararlı yönlere teğet bir manifolddur (@thm:lzn-stable-manifold). N4 bu teoremi ifade eder ve düzlemdeki bir eyer noktası durumunu ispatlar, N10 ise teoremi genel olarak ispatlar (@thm:stm-stable-manifold-flows). @fig:ncvx-stable-manifold içindeki resim eyer noktasının yakınındaki yolları gösterir.

::: figure fig:ncvx-stable-manifold {fig=c4-ncvx-stable-manifold width=0.8}
$f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$ fonksiyonunun eyer noktası yakınında, $y_0 \in \{0, \pm 0.002, \pm 0.02, \pm 0.1, \pm 0.35\}$ ile $x_0 = \pm 1.2$'den $\frac18$ adımlı gradyan inişi. Her adım $x$'i $\frac78$ ile ve eyer noktasının yakınında $y$'yi yaklaşık $\frac98$ ile çarpar. $y_0 = 0$ olan yollar, kararlı manifold olan $y = 0$ doğrusu üzerinde kalır ve eyer noktasına yakınsar. Ötekiler eyer noktasına yaklaşır ve $y$ ekseni boyunca $(0, \pm 1)$'e doğru ondan ayrılır; $\lvert y_0 \rvert$ ne kadar küçükse o kadar geç ayrılırlar.
:::

$y = 0$ doğrusunun alanı sıfırdır, bu yüzden rastgele çekilen bir başlangıç $1$ olasılıkla ondan kaçınır. `TestRandomStarts` testi, $12$ tohumuyla $[-1, 1]^2$'den düzgün dağılımla $1000$ başlangıç çeker ve `Run` fonksiyonu her birinden, $\lVert \nabla f \rVert \le 10^{-10}$ olana kadar, $\frac18$ adımlı gradyan inişini çalıştırır. Hepsi, $y_0$'larının tarafındaki minimum noktasında biter: $504$'ü $(0, 1)$'de, $496$'sı $(0, -1)$'de. Yinelemeler eyer noktasına $\frac12$ uzaklığın içinde ortalama $3.60$, en çok $56$ adım geçirir. En uzun çalıştırma $173$ adım sürer.

## Yavaş kaçış

Kararlı manifolda yakın bir başlangıç kaçar, ama geç. Eyer noktasının yakınında $y$ her adımda yaklaşık $\frac98$ çarpanıyla büyür, bu yüzden $y_0 = \delta$'dan başlayan yinelemelerin $\lvert y \rvert = \frac12$'ye ulaşması yaklaşık $\log(1/(2\delta))/\log(9/8)$ adım ister. $(1, \delta)$'dan başlayınca eyer noktasına $\frac12$ uzaklığın içindeki yinelemelerin sayısı $\delta = 10^{-1}, 10^{-2}, \dots, 10^{-12}$ için $9, 29, 48, \dots, 224$'tür (`TestSlowEscape`). @fig:ncvx-slow-escape içindeki resmin gösterdiği gibi $\delta$'daki her $10$ çarpanı yaklaşık $19.5$ adıma mal olur.

::: figure fig:ncvx-slow-escape {fig=c4-ncvx-slow-escape width=0.8}
$(1, \delta)$'dan başlayan $\frac18$ adımlı gradyan inişinin, @eq:ncvx-saddle fonksiyonunun eyer noktasına $\frac12$ uzaklığın içindeki yinelemelerinin sayısı, logaritmik bir eksende $\delta = 10^{-1}, \dots, 10^{-12}$'ye karşı. Noktalar $9, 29, 48, \dots, 224$ sayılarıdır. Doğru, $\delta$'daki $10$ çarpanı başına $19.55$ eğimiyle $\log(1/(2\delta))/\log(\frac98)$'dir. Bir eyer noktasının yakınında geçen süre $\log(1/\delta)$ gibi büyür.
:::

Sabit, $1/\log(1 + t \lvert \lambda_{\min} \rvert)$'dir ve negatif eğrilik zayıf olduğunda büyüktür; ayrıca bir yol art arda birçok eyer noktasından geçebilir.

::: check chk:ncvx-saddles
$\lvert y \rvert \le \frac16$ şeridinde $f(x, y) = x^2 + y^3$ olsun. $0$'ın, yerel minimum noktası olmayan ikinci mertebeden bir durağan nokta olduğunu gösterin. $0 < y_0 \le \frac16$ ile $(1, y_0)$'dan $t = \frac14$ adımlı gradyan inişini çalıştırın. Yinelemeler nereye gider? $0$'a yakınsayan başlangıçların kümesinin alanı sıfır mıdır? @def:ncvx-strict-saddle tanımının hangi varsayımı sağlanmaz?
:::
