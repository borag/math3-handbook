---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/exercises.md
source_hash: "1722a84e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:nrmd-one-plus {level=1}
$\theta = \sqrt[3]{2}$ ve $K = \mathbb{Q}(\theta)$ olsun. $1 + \theta$'nın normunu ve izini bir kez @eq:nrmd-cubic-form formülüyle, bir kez de $1 + \theta$'nın minimal polinomundan bulun.
:::

::: exercise exr:nrmd-not-defined {level=1}
$K = \mathbb{Q}(\sqrt3)$ olsun.

1. $\operatorname{disc}(1, 2\sqrt3, 5)$ neden tanımlı değildir?
2. $\operatorname{disc}(1, 5\sqrt3) = 300$ olduğunu gösterin. $5\sqrt3$'ün indeksi nedir?
:::

::: exercise exr:nrmd-cubic-formula {level=1}
@eq:nrmd-trinomial formülünü $n = 3$ için yazın ve sonucu A5, @prop:cgal-cubic-formula ile karşılaştırın. Hangi $b$ tam sayıları için $x^3 - 3x + b$'nin diskriminantı pozitiftir?
:::

::: exercise exr:nrmd-unit-test {level=1}
$2 + \sqrt3$, $\mathbb{Q}(\sqrt3)$'ün tam sayılar halkasının bir birimi midir? Tersini bulun. Aynı soruyu $1 + \sqrt3$ için yanıtlayın.
:::

::: exercise exr:nrmd-units {level=2}
@prop:nrmd-units önermesini ispatlayın.

1. $\alpha \neq 0$ olmak üzere $\alpha \in \mathcal{O}_K$ olsun. $\operatorname{N}(\alpha)/\alpha$'nın cebirsel tam sayıların bir çarpımı ve $K$'nin bir elemanı olduğunu gösterin.
2. Bir birimin normunun $1$ ya da $-1$ olduğunu gösterin.
3. Karşıtını 1. maddeyle gösterin.
:::

::: exercise exr:nrmd-biquadratic {level=2}
$a, b, c, d \in \mathbb{Q}$ olmak üzere $\alpha = a + b\sqrt2 + c\sqrt3 + d\sqrt6$, $\mathbb{Q}(\sqrt2, \sqrt3)$'ün bir tam sayısı olsun.

1. Üç kuadratik alt cismin her birine izi alın ve $2a$, $2b$, $2c$ ve $2d$'nin tam sayılar olduğunu gösterin.
2. $\mathbb{Q}(\sqrt2)$'ye normu alın. $a$ ve $c$'nin tam sayılar olduğunu ve $2b \equiv 2d \pmod 2$ olduğunu gösterin.
3. $1, \sqrt2, \sqrt3, \frac{\sqrt2 + \sqrt6}{2}$'nin bir tam taban olduğunu çıkarın.
:::

::: exercise exr:nrmd-minus-283 {level=2}
$a$, $x^4 - x - 1$'in bir kökü olsun. Bu polinomun indirgenemez olduğunu, $K = \mathbb{Q}(a)$'nın diskriminantının $-283$ olduğunu ve $\mathcal{O}_K = \mathbb{Z}[a]$ olduğunu gösterin. Polinomun kaç gerçek kökü vardır?
:::

::: exercise exr:nrmd-sign {level=2}
@prop:nrmd-sign önermesini ispatlayın. $S = (\sigma_i(w_j))$ olsun. Karmaşık eşleniklerin $\overline{S}$ matrisini $S$ ile karşılaştırın ve $\overline{\det S}$ ile $\det S$ arasında bir bağıntı bulun.
:::

::: exercise exr:nrmd-one-minus-zeta {level=2}
$\zeta = \zeta_5$ ve $K = \mathbb{Q}(\zeta)$ olsun.

1. $\operatorname{N}(1 - \zeta) = 5$ olduğunu gösterin.
2. $(1 - \zeta^2)/(1 - \zeta)$'nın $\mathcal{O}_K$'nin bir birimi olduğunu gösterin ve tersini $\zeta$'nın bir polinomu olarak bulun.
3. $5$'in, $(1 - \zeta)^4$ ile bir birimin çarpımı olduğunu çıkarın.
:::

::: exercise exr:nrmd-cube-root-12 {level=2}
$\theta = \sqrt[3]{12}$ olsun. $\mathbb{Q}(\theta)$'nın bir tam tabanını ve diskriminantını @prop:nrmd-pure-cubic olmadan bulun. $\theta^2/2$ sayısını ve iki polinom için @lem:nrmd-eisenstein lemmasını kullanın.
:::

::: exercise exr:nrmd-trinomial {level=3}
@prop:nrmd-trinomial önermesini ispatlayın. $f(x) = x^n + ax + b$'nin kökleri $a_1, \dots, a_n$ olsun.

1. $b \ne 0$ için $a_if'(a_i) = -(n - 1)a\,a_i - nb$ olduğunu gösterin.
2. $i$ üzerinden çarpımı, önce $a \neq 0$, sonra $a = 0$ için hesaplayın.
3. $b = 0$ durumunu doğrudan yapın.
:::

::: exercise exr:nrmd-pure-cubic {level=3}
@prop:nrmd-pure-cubic önermesini ispatlayın. $\theta' = \theta^2/k$ ve $\Lambda = \mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}\theta'$ olsun.

1. $\operatorname{disc}(1, \theta, \theta') = -27h^2k^2$ olduğunu gösterin.
2. $\mathbb{Z}[\theta]$ ve $\mathbb{Z}[\theta']$'nün $\Lambda$'nın içinde olduğunu ve hiçbir $p \mid hk$ asalının $[\mathcal{O}_K : \Lambda]$'yı bölmediğini gösterin.
3. $3 \nmid m$ olsun. $(x + m)^3 - m$ polinomunun ancak ve ancak $m \not\equiv \pm 1 \pmod 9$ ise $3$'te bir Eisenstein polinomu olduğunu gösterin.
4. $m \equiv \varepsilon = \pm 1 \pmod 9$ olsun. $\eta = \varepsilon\theta$ ve $\nu = (\eta - 1)^2/3$ koyun ve $\eta^3 = 1 + 9t$ yazın. $\nu$'nün $x^3 - x^2 + (1 + 6t)x - 3t^2$'nin bir kökü olduğunu gösterin. Sonra üçüncü taban elemanını $k(\nu + \eta)$'nın içinde bulun ve ispatı bitirin.
:::

::: exercise exr:nrmd-no-sum {level=3}
$M = \mathbb{Q}(i, \sqrt5)$ ve $\omega = \frac{1 + \sqrt5}{2}$ olsun. @ex:nrmd-i-sqrt5 gereğince $1, i, \omega, i\omega$ sayıları $M$'nin bir tam tabanıdır.

1. $\alpha = a + b$, $a \in \mathbb{Q}(i)$ ve $b \in \mathbb{Q}(\sqrt5)$ olmak üzere $M$'nin bir tam sayısı olsun. $x, y, z \in \mathbb{Z}$ olmak üzere $\alpha = x + yi + z\omega$ olduğunu gösterin.
2. $\operatorname{disc}(1, \alpha, \alpha^2, \alpha^3) = 400\,\bigl(y^2z^2(4y^2 + 5z^2)\bigr)^2$ olduğunu gösterin. $\mathcal{O}_M \neq \mathbb{Z}[\alpha]$ olduğunu çıkarın.
3. $\mathcal{O}_M = \mathbb{Z}[i\omega]$ olduğunu gösterin. Demek ki $M$'nin kuvvetlerden oluşan bir tabanı vardır, ama onun üreteci $a + b$ biçiminde değildir.
:::

::: exercise exr:nrmd-81 {level=3}
$a$, $f(x) = x^3 - 3x + 1$'in bir kökü ve $K = \mathbb{Q}(a)$ olsun.

1. $d_K = 81$ ve $\mathcal{O}_K = \mathbb{Z}[a]$ olduğunu gösterin.
2. $a^2 - 2$'nin de $f(x)$'in bir kökü olduğunu gösterin. Üçüncü kökü bulun ve $K$'nin $\mathbb{Q}$'nun bir Galois genişlemesi olduğunu çıkarın.
3. Her $K$ kübik sayı cismi için şunu gösterin: $K$, $\mathbb{Q}$ üzerinde Galois ise $d_K$ bir karedir.
:::

::: exercise exr:nrmd-zeta-9 {level=3}
$\zeta = \zeta_9$ olsun; minimal polinomu $\Phi_9(x) = x^6 + x^3 + 1$'dir. $\operatorname{disc}\mathbb{Z}[\zeta] = -3^9 = -19\,683$ olduğunu ve $\mathbb{Z}[\zeta]$'nın $\mathbb{Q}(\zeta)$'nın tam sayılar halkası olduğunu gösterin.
:::

::: exercise exr:nrmd-many-monogenic {level=4 source=kedlaya2012}
$n \ge 2$ olsun. En az bir $a$ için $\mathcal{O}_K = \mathbb{Z}[a]$ olan, derecesi $n$ olan sonsuz sayıda $K$ sayı cismi olduğunu gösterin.

Kedlaya daha fazlasını ispatlar: her $n$ için, derecesi $n$ ve diskriminantı karesiz olan sonsuz sayıda indirgenemez monik polinom vardır; $n - r$ çift sayı olan her $r \le n$ için, tam $r$ gerçek kökü olanlar da sonsuz sayıdadır. Buradaki ifade için elemanter bir yol vardır. Her $q \mid n$ asalı için $m \equiv 1 + q \pmod{q^2}$ olacak biçimde karesiz bir $m > 1$ ile $x^n - m$'yi alın.

1. Böyle sonsuz sayıda $m$ olduğunu gösterin.
2. $m$'nin hiçbir asal böleninin $\theta = \sqrt[n]{m}$'nin indeksini bölmediğini gösterin.
3. Hiçbir $q \mid n$ asalının indeksi bölmediğini gösterin. $n = q^e$ için $m$ kadar bir kaydırma kullanın. Genel durumda $q \nmid l$ olmak üzere $n = q^el$ olsun ve $\mathbb{Q}(\theta^l)$'ye izi kullanın.
:::

::: exercise exr:nrmd-all-cubics {level=2 compute=true}
$a, b \in \mathbb{Z}$, $\lvert a\rvert \le 5$ ve $\lvert b\rvert \le 5$ olan bütün indirgenemez $x^3 + ax + b$ polinomlarını alın.

1. Her cismin bir tam tabanını ve diskriminantını @alg:nrmd-basis ile hesaplayın.
2. Kaç polinomun indeksi $1$'dir ve öteki indeksler nelerdir?
3. Kaç farklı diskriminant ortaya çıkar? Bunların her biri için @prop:nrmd-sign önermesini ve @thm:nrmd-stickelberger teoremini kontrol edin.
:::

::: exercise exr:nrmd-lean {level=2 lean=true}
$T$, $\sqrt[3]{2}$ ile çarpmanın $1, \sqrt[3]{2}, \sqrt[3]{4}$ tabanındaki matrisi olsun. Üç taban elemanının çarpımlarının izlerinin matrisinin elemanları, $0 \le i, j \le 2$ olmak üzere $\operatorname{tr}(T^{i+j})$'dir. Determinantının $-108$ olduğunu Lean'de ispatlayın.

```lean
import Mathlib

example :
    (Matrix.of fun i j : Fin 3 =>
      Matrix.trace ((!![0, 0, 2; 1, 0, 0; 0, 1, 0] :
        Matrix (Fin 3) (Fin 3) ℤ) ^ (i.val + j.val))).det = -108 := by
  sorry
```
:::
