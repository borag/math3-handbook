---
title: FISTA
source: content/C4-optimization/10-proximal-methods/05-prox-fista.md
source_hash: "0e952c54"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A. Beck ve M. Teboulle, Nesterov yönteminin momentumunu (@def:nest-accelerated) proksimal gradyan adımının çevresine yerleştirdiler [@beck2009] ve $O(1/k^2)$ hızı bu yönteme de taşınır.

## Yöntem

::: definition def:prox-fista (FISTA)
$F = f + g$, @eq:prox-composite içindeki gibi olsun ve $x_0 \in \operatorname{dom} g$ olsun. $y_0 = x_0$ ve $t_0 = 1$ ile başlayıp $k = 0, 1, 2, \dots$ için şu noktaları alan yönteme **FISTA** denir:
$$ x_{k+1} = \operatorname{prox}_{g/L} \Big( y_k - \frac1L \nabla f(y_k) \Big) , \qquad t_{k+1} = \frac{1 + \sqrt{1 + 4 t_k^2}}{2} , \qquad y_{k+1} = x_{k+1} + \frac{t_k - 1}{t_{k+1}} \big( x_{k+1} - x_k \big) . $$ {#eq:prox-fista}
:::

::: lean def:prox-fista
:::

Ad, İngilizcedeki “fast iterative shrinkage-thresholding algorithm” (hızlı yinelemeli büzme-eşikleme algoritması) ifadesinden gelir. $g = 0$ olduğunda yöntem @eq:nest-agd yöntemine dönüşür. Lasso için ilk satır, @eq:prox-ista adımının $y_k$ noktasında atılmasıdır. Bu yüzden FISTA'nın bir adımı, ISTA'nın bir adımıyla aynı sayıda $A$ ve $A^{\mathsf T}$ çarpımına mal olur; buna momentum için $O(n)$ işlem eklenir.

::: theorem thm:prox-fista-rate (FISTA'nın hızı) {lean="none: Mathlib has no convergence rates for accelerated methods"}
$f$ dışbükey ve L-pürüzsüz olsun, $g$ has, dışbükey ve kapalı olsun ve $x^*$, $F = f + g$ fonksiyonunu minimize etsin. O zaman @eq:prox-fista yinelemeleri, $k \ge 1$ için şunu sağlar:
$$ F(x_k) - F^* \le \frac{2L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} . $$ {#eq:prox-fista-rate}
:::

::: proof
@prop:nest-lyapunov ispatı $f$'yi yalnızca @eq:nest-basic eşitsizliği aracılığıyla kullanır; bu eşitsizlik $y^+ = y - \nabla f(y)/L$ adımı ve her $x$ için geçerlidir. $y^+ = \operatorname{prox}_{g/L}(y - \nabla f(y)/L)$ adımı için @eq:prox-basic eşitsizliği, $f$ yerine $F$ yazılmış aynı eşitsizliktir. O ispatın geri kalanı yalnızca $t_k$ ve $y_k$ güncellemelerini kullanır; bunları @eq:prox-fista ile @eq:nest-agd paylaşır. Böylece $v_k = F(x_k) - F^*$ olmak üzere @eq:nest-energy içindeki $E_k$ enerjisi artmaz ve $E_1 \le \lVert x_0 - x^* \rVert^2$ olur. Sonra @thm:nest-convex-rate ispatı @eq:prox-fista-rate eşitsizliğini verir.
:::

$g = 0$ bu sınıfta olduğundan, @thm:nest-lower-convex alt sınırı gereğince Bölüm 7'deki modelin hiçbir yöntemi bu sınıfta $1/k^2$ mertebesinden daha iyisini yapamaz.

Nesterov yöntemi gibi FISTA da bir iniş yöntemi değildir: $F(x_k)$ değerleri yükselebilir. Uyarlamalı yeniden başlatma (@alg:nest-restart), değerin yükseldiği her adımda momentumu bırakır.

::: algorithm alg:prox-fista (Uyarlamalı yeniden başlatmalı FISTA) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $\operatorname{prox}_{\lambda g}$ operatörü, $L$ sabiti, bir $x_0$ başlangıç noktası ve bir $n$ adım sayısı.
1. $x = y = x_0$ ve $t = 1$ olsun
2. $k = 0, 1, \dots, n - 1$ için:
3. | $x^+ = \operatorname{prox}_{g/L}(y - \nabla f(y)/L)$ olsun
4. | $F(x^+) > F(x)$ ise: $t = 1$ ve $y = x^+$ olsun
5. | değilse: $t^+ = (1 + \sqrt{1 + 4t^2})/2$, $y = x^+ + \frac{t - 1}{t^+} (x^+ - x)$ ve $t = t^+$ olsun
6. | $x = x^+$ olsun
7. $x$ döndürün
:::

Satır 4 olmadan bu, FISTA'dır. `FISTA` fonksiyonunda bu dal şöyle yazılır:

```go file=examples/C4/proximal/proximal.go region=fista
if restart && fn > tr.F[len(tr.F)-1] { // F went up: forget the momentum
    tr.Restarts = append(tr.Restarts, k)
    t = 1
    copy(y, next)
} else {
    tn := (1 + math.Sqrt(1+4*t*t)) / 2
    m := (t - 1) / tn // the momentum of Nesterov's method
    for i := range y {
        y[i] = next[i] + m*(next[i]-x[i])
    }
    t = tn
}
```

@eq:prox-fista-rate hızı yeniden başlatılan yöntem için ispatlanmamıştır, ama yeniden başlatma onu çözümün yakınındaki kuvvetli dışbükeyliğe uyarlar.

## 200 değişkenli bir lasso

$A$, rastgele elemanlı $50 \times 200$ boyutlu bir matris olsun; $x^\circ$, $10$ elemanı $\pm 1$ ve geri kalanı $0$ olan bir vektör olsun; $b = A x^\circ + 0.01 e$ olsun, burada $e$ küçük bir rastgele vektördür. $\lambda = 0.1 \lambda_{\max} = 0.0600695$ ile @eq:prox-lasso probleminde $L = \lVert A \rVert^2 = 2.84047$ ve minimum değer $F^* = 0.5290037$ olur. $x^*$ çözümünün $25$ sıfırdan farklı elemanı vardır ve $\lVert x^* \rVert = 2.24875$'tir. $Ax = b$ denklemlerinin çözüm kümesi $150$ boyutludur ve 1-normu terimi bu kümeye yakın seyrek bir nokta seçer.

@fig:prox-ista-fista üç yöntemi $x_0 = 0$ noktasından karşılaştırır. Üçü de sınırlarının çok altında kalır. ISTA sonunda doğrusal yakınsar. Çözümün yakınında yinelemeleri aynı $25$ sıfırdan farklı elemanı korur, $A$'nın bunlara ait $25$ sütunu doğrusal bağımsızdır ve bu yüzden $f$ bu koordinatlarda kuvvetli dışbükeydir. FISTA daha hızlıdır ama bu kuvvetli dışbükeyliği kullanmaz ve farkı salınım yapar. Yeniden başlatma dalgalanmaları giderir ve hızı korur (`TestLassoCounts`).

::: figure fig:prox-ista-fista {fig=c4-prox-ista-fista width=1}
$200$ değişkenli ve $50$ denklemli lasso probleminde $F(x_k) - F^*$ farkı; $x_0 = 0$ noktasından, $1/L$ adımıyla, $k$'ye karşı logaritmik ölçekte. Kesikli çizgiler, @thm:prox-gradient-rate teoreminin $L \lVert x^* \rVert^2/(2k)$ sınırı ile @thm:prox-fista-rate teoreminin $2L \lVert x^* \rVert^2/(k + 1)^2$ sınırıdır. Noktalar, farkın $10^{-6}$'nın (noktalı çizgi) altına düştüğü ilk $k$ değerini işaretler: ISTA için $k = 602$, FISTA için $139$ ve yeniden başlatmalı FISTA için $80$. FISTA dalgalar hâlinde inip çıkar. İlk yeniden başlatma $x_{51}$'den $x_{52}$'ye geçen adımda gelir ve yeniden başlatılan yöntem $10^{-12}$ değerine $k = 151$'de ulaşır.
:::

Ağırlık önemlidir. $\lambda = 0.05 \lambda_{\max}$ ile üç yöntem $880$, $155$ ve $97$ adım ister, $\lambda = 0.2 \lambda_{\max}$ ile $193$, $80$ ve $58$ adım ister. Burada daha küçük bir ağırlık üç yöntemi de yavaşlatır ve @exr:prox-lasso-counts bunun nedenini arar.

$L$ bilinmiyorsa FISTA, @alg:prox-ista algoritmasındaki geri izlemeyi $y_k$ noktasında uygular. $L$ sabiti adımdan adıma azalmamalıdır, çünkü @prop:nest-lyapunov ispatı tüm adımlar için tek bir $L$ kullanır. O zaman @eq:prox-fista-rate, $L$ yerine $\max(L_0, \eta L)$ ile geçerlidir [@beck2009, Kısım 4].

::: check chk:prox-fista
@eq:prox-fista içindeki $t_1$ ve $t_2$'yi ve $(t_0 - 1)/t_1$ ile $(t_1 - 1)/t_2$ momentum katsayılarını hesaplayın. $A = I$ olan lasso için, FISTA'nın herhangi bir $x_0$ noktasından $k = 1$'de çözüme ulaştığını ve sonra orada kaldığını gösterin.
:::
