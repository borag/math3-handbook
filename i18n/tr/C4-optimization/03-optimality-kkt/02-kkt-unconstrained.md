---
title: Kısıtsız problemler
source: content/C4-optimization/03-optimality-kkt/02-kkt-unconstrained.md
source_hash: "c0572bb1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$m = p = 0$ iken olurlu küme bütün $\mathbb{R}^n$ uzayıdır. N2, Bölüm 7 bu durum için testleri verdi. Bu kısım onları gerek koşullar ve yeter koşullar olarak yeniden ifade eder; bölümün geri kalanı bu biçimi genişletir.

## Birinci ve ikinci mertebeden koşullar

Fermat kuralı (@thm:fermat-rn), türevlenebilir bir $f$ fonksiyonunun bir $x^*$ yerel minimum noktasında gradyanın sıfır olduğunu söyler. Bu durumda nokta bir [[critical-point|kritik nokta]]dır. İkinci türev daha fazlasını verir.

::: proposition prop:kkt-second-order-unconstrained (Kısıtsız durumda ikinci mertebeden koşullar) {lean="none: Mathlib has no second order conditions for minimizers of functions of several variables"}
$f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun.

1. $x^*$ bir yerel minimum noktası ise $\nabla f(x^*) = 0$'dır ve $\nabla^2 f(x^*)$ pozitif yarı tanımlıdır.
2. $\nabla f(x^*) = 0$ ve $\nabla^2 f(x^*)$ pozitif tanımlı ise $x^*$ bir kesin yerel minimum noktasıdır.
:::

::: proof
1. Gradyan, Fermat kuralı gereğince sıfırdır. Bir $d \in \mathbb{R}^n$ sabitleyin ve $\varphi(t) = f(x^* + t d)$ olsun. O zaman $\varphi$ fonksiyonunun $0$ noktasında bir yerel minimumu vardır; $\varphi'(0) = \langle \nabla f(x^*), d \rangle = 0$ ve $\varphi''(0) = d^{\mathsf T} \nabla^2 f(x^*) d$'dir. Taylor formülüne göre $\varphi(t) = \varphi(0) + \frac12 \varphi''(0) t^2 + o(t^2)$'dir. $\varphi''(0) < 0$ olsaydı, küçük $t \ne 0$ için $\varphi(t) < \varphi(0)$ olurdu; bu imkânsızdır. Demek ki her $d$ için $d^{\mathsf T} \nabla^2 f(x^*) d \ge 0$'dır.
2. Bu, @thm:second-derivative-test-rn teoreminin 1. maddesidir.
:::

Hesse matrisi simetriktir, bu yüzden spektral teorem (@thm:spectral-real) gereğince gerçek özdeğerleri $\lambda_1 \le \dots \le \lambda_n$ olan özvektörlerden oluşan bir $q_1, \dots, q_n$ ortonormal tabanı vardır. Bu tabanda $d = \sum_k c_k q_k$ için $d^{\mathsf T} \nabla^2 f(x^*) d = \sum_k \lambda_k c_k^2$'dir. Dolayısıyla Hesse matrisi ancak ve ancak $\lambda_1 \ge 0$ ise pozitif yarı tanımlı, ancak ve ancak $\lambda_1 > 0$ ise pozitif tanımlıdır. $\lambda_1 < 0 < \lambda_n$ ise $f$, $x^*$ noktasından $q_1$ yönünde azalır, $q_n$ yönünde artar ve $x^*$ bir eyer noktasıdır.

İki koşul arasında bir boşluk kalır: pozitif yarı tanımlı ama tekil bir Hesse matrisi. Orada test bir şey söylemez. $x = 0$ noktasında $x^4$, $-x^4$ ve $x^3$ fonksiyonlarının hepsinde $f' = 0$ ve $f'' = 0$'dır. Birincisinin kesin bir minimumu, ikincisinin kesin bir maksimumu vardır, üçüncüsünün ise hiçbiri yoktur. Karar için daha yüksek mertebeden türevler ya da doğrudan bir akıl yürütme gerekir.

::: example ex:kkt-quadratic (İkinci dereceden bir fonksiyon)
$A$ simetrik olmak üzere $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun. O zaman $\nabla f(x) = Ax - b$ ve $\nabla^2 f = A$'dır. $A$ pozitif tanımlı ise tek kritik nokta olan $x^* = A^{-1} b$ global minimum noktasıdır, çünkü $f$ kesin dışbükeydir. $A$ matrisinin $q$ özvektörlü negatif bir $\lambda$ özdeğeri varsa $f(tq) = \frac12 \lambda t^2 - t \, b^{\mathsf T} q \to -\infty$ olur, yani $p^* = -\infty$'dur. $A$ pozitif yarı tanımlı ve tekil ise bir minimum noktası ancak ve ancak $b$, $A$'nın sütun uzayında ise vardır.
:::

## Rosenbrock fonksiyonu

Şu
$$ f(x, y) = (1 - x)^2 + 100 (y - x^2)^2 $$ {#eq:kkt-rosenbrock}
fonksiyonu H. Rosenbrock'a aittir [@rosenbrock1960] ve Bölüm 6, 7 ve 8'deki yöntemler için standart bir testtir. Gradyanı şudur:
$$ \nabla f(x, y) = \big( -2(1 - x) - 400 x (y - x^2) , \ 200 (y - x^2) \big) . $$
İkinci bileşen yalnızca $y = x^2$ parabolü üzerinde sıfırdır ve orada birinci bileşen $-2(1 - x)$'tir. Dolayısıyla tek kritik nokta $(1, 1)$'dir. $f \ge 0 = f(1, 1)$ olduğundan bu nokta global minimum noktasıdır. Oradaki Hesse matrisinin satırları $(802, -400)$ ve $(-400, 200)$'dür, özdeğerleri yaklaşık $1001.6$ ve $0.3994$'tür. İkisi de @prop:kkt-second-order-unconstrained önermesinin 2. maddesinin istediği gibi pozitiftir, ama oranları yaklaşık $2508$'dir.

Özdeğerlerin oranı, Bölüm 2'deki $\kappa$ koşul sayısıdır. $(1, 1)$ yakınındaki düzey eğrileri boyu eninin yaklaşık $50$ katı olan elipslerdir; @fig:kkt-rosenbrock içindeki resimde görüldüğü gibi $(1, 1)$ noktasından uzakta parabol boyunca bükülürler. Gradyan vadi boyunca değil, vadiyi enine keserek yönelir. Bu yüzden bu kısmın koşulları minimum noktasını cebirle hemen bulur, ama yalnızca $-\nabla f$ yönünü izleyen bir yöntem vadi boyunca yavaş ilerler. Bölüm 6 ne kadar yavaş olduğunu ölçer.

::: figure fig:kkt-rosenbrock {fig=c4-kkt-rosenbrock width=0.75}
@eq:kkt-rosenbrock ile verilen Rosenbrock fonksiyonunun $0.5$, $2$, $8$, $32$ ve $128$ değerleri için düzey eğrileri; $y = x^2$ parabolü kesikli çizgiyle gösterilmiştir. Düzey eğrileri uzundur ve parabolün çevresinde bükülür; $(1, 1)$ minimum noktası bükülmüş vadinin dibindedir.
:::

::: check chk:kkt-unconstrained
$f(x, y) = x^3 - 3x + y^2$ fonksiyonunun kritik noktalarını bulun ve her birinin türünü Hesse matrisinin özdeğerleriyle belirleyin. Yerel minimum noktası global midir?
:::
