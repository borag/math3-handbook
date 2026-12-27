---
title: "Alıştırmalar"
source: content/T5-local-fields/01-absolute-values/exercises.md
source_hash: "0f43bab4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:labs-orders {level=1}
$\frac{t^3 + 1}{t^2 + t}$'nin $\mathbb{Q}$ üzerindeki, $\mathbb{F}_2$ üzerindeki ve $\mathbb{F}_3$ üzerindeki bütün mertebelerini bulun. Her durumda çarpım formülünü kontrol edin.
:::

::: exercise exr:labs-sizes {level=1}
$\frac{12}{35}$'in $\mathbb{Q}$'nun bütün yerlerindeki büyüklüklerini yazın. Sonra $\infty$'daki ve $5$ dışındaki bütün asallardaki büyüklükleri $\frac{12}{35}$'inkilerle aynı olan bütün rasyonel sayıları bulun.
:::

::: exercise exr:labs-triples {level=1}
Aşağıdaki üçlülerden hangileri $\mathbb{Q}_5$'teki bir üçgenin üç kenarıdır? Varsa üç nokta verin.

1. $1$, $\frac15$, $\frac15$;
2. $5$, $5$, $\frac{1}{25}$;
3. $\frac12$, $\frac12$, $\frac12$.
:::

::: exercise exr:labs-gauss-three {level=1}
$9x^2 + 3x + 1$'in $\mathbb{Q}_3$ üzerindeki Gauss normunu $r = 1$, $3$ ve $9$ için hesaplayın. $r = 3$'te ne görüyorsunuz? Bir sıfırın büyüklüğü ne olabilir?
:::

::: exercise exr:labs-restriction {level=2}
$\lvert x \rvert$, $\mathbb{C}$ üzerinde Arşimetçi olmayan bir mutlak değer olsun. $\mathbb{Q}$'ya kısıtlamasının aşikâr olduğunu ya da tek bir $p$ asalı için $\lvert x \rvert_p$'nin bir kuvveti olduğunu gösterin. Her durumda $\mathbb{C}$'nin kalan sınıfı cisminin karakteristiği nedir?
:::

::: exercise exr:labs-no-boundary {level=2}
$5$-adik mutlak değerle $\mathbb{Q}$'yu alın. Her diskin sınırının boş olduğunu gösterin. $\{x \in \mathbb{Q} : \lvert x \rvert_5 = 1\}$ çemberi açık mıdır? Kapalı mıdır? Bir disk midir?
:::

::: exercise exr:labs-algebraic-trivial {level=2}
$k$ bir cisim olsun. $k(t)$ üzerindeki, $k(t^2)$ üzerinde aşikâr olan bir mutlak değerin aşikâr olduğunu gösterin. Sonra genel ifadeyi gösterin: $L/K$ cebirsel bir genişlemeyse $L$ üzerindeki, $K$ üzerinde aşikâr olan bir mutlak değer aşikârdır.
:::

::: exercise exr:labs-switch {level=2}
$K$ bir değerlemeli cisim ve $x \in K$ olsun.

1. $\lvert x \rvert < 1$ ise ve $\lvert x \rvert > 1$ ise $\frac{1}{1 + x^n}$'nin $n \to \infty$ için limitini bulun.
2. $K$ Arşimetçi olmasın ve $0 < \lvert x \rvert < 1$ olsun. $\frac{1}{1 + x^n}$'nin limitine kesin uzaklığını bulun.
3. $\lvert x \rvert_5$ ile $K = \mathbb{Q}$ ve $x = 2$ olsun. $\frac{1}{1 + 2^n}$'nin limiti olmadığını gösterin.
:::

::: exercise exr:labs-by-hand {level=2}
$\lvert x - 3 \rvert_2 \leq \frac14$ ve $\lvert x - 1 \rvert_5 \leq \frac15$ anlamında $x \equiv 3 \pmod 4$ ve $x \equiv 1 \pmod 5$ olan ve $\lvert x - \sqrt 2 \rvert_\infty < 0.05$ olan bir $x$ rasyonel sayısını elle bulun.
:::

::: exercise exr:labs-no-pole {level=2}
$f \in k(t)$'nin hiç kutbu olmasın, yani bütün monik indirgenemez $P$'ler için $\operatorname{ord}_P(f) \geq 0$ ve $\operatorname{ord}_\infty(f) \geq 0$ olsun, ya da $f = 0$ olsun. $f \in k$ olduğunu gösterin. $\mathbb{Q}$'nun bütün $v$ yerlerinde $\lvert x \rvert_v \leq 1$ olan rasyonel sayılar hangileridir?
:::

::: exercise exr:labs-all-values {level=3}
Değer grubu bütün pozitif gerçek sayılardan oluşan, Arşimetçi olmayan bir mutlak değeri olan bir cisim kurun. İpucu: $\gamma \geq 0$ gerçek üsleriyle $t^\gamma$ kuvvetlerinin toplamlarını kullanın.
:::

::: exercise exr:labs-free-radius {level=3}
$K$, kalan sınıfı cismi $k$ olan, Arşimetçi olmayan bir değerlemeli cisim ve $r > 0$ olsun. $n \geq 1$ olan hiçbir $r^n$ kuvvetinin $K^\times$'in bir elemanının büyüklüğü olmadığını varsayın. $r$ için Gauss normuyla $K(x)$'in kalan sınıfı cisminin $k$ olduğunu gösterin. @thm:labs-gauss-norm teoreminin 3. maddesiyle karşılaştırın.
:::

::: exercise exr:labs-exponents {level=3}
1. $\lvert p \rvert_p = \frac1p$'yi ve $\infty$'da alışılmış mutlak değeri kullanıyoruz. $\mathbb{Q}$'nun her $v$ yeri için $s_v$ bir gerçek sayı olsun ve bütün $x \in \mathbb{Q}^\times$ için $\prod_v \lvert x \rvert_v^{s_v} = 1$ olsun. Bütün $s_v$'lerin eşit olduğunu gösterin.
2. $K$ herhangi bir cisim, $S$, $K$'nin yerlerinin boş olmayan sonlu bir kümesi ve her $v \in S$ için $s_v \neq 0$ bir gerçek sayı olsun. $\prod_{v \in S} \lvert x \rvert_v^{s_v} \neq 1$ olan bir $x \in K^\times$ olduğunu gösterin.
:::

::: exercise exr:labs-sqrt-two {level=3}
$\mathbb{Q}(\sqrt 2)$ üzerindeki bütün Arşimetçi mutlak değerleri bulun. Kaç Arşimetçi yer vardır? Sonra $a + b\sqrt 2$'nin, bu yerlerin birinde $1$'e uzaklığı en çok $0.01$, ötekinde $0$'a uzaklığı en çok $0.01$ olacak biçimde $a, b \in \mathbb{Q}$ bulun.
:::

::: exercise exr:labs-s-units {level=3}
$S$, $k(t)$'nin $k$ üzerinde aşikâr olan yerlerinin sonlu bir kümesi olsun. $U_S$, bu türden her $v \notin S$ yeri için $\lvert f \rvert_v = 1$ olan bütün $f \in k(t)^\times$'lerin grubu olsun. $U_S/k^\times$'in sonlu üreteçli bir serbest Abel grubu olduğunu gösterin ve $S \neq \emptyset$ için rankını bulun.
:::

::: exercise exr:labs-rank-two {level=4 source=krull1932}
$f \in \mathbb{Q}(x, y)^\times$ için $a = \operatorname{ord}_x(f)$, $\mathbb{Q}(y)[x]$'in $x$ polinomundaki mertebe olsun. O zaman $x^{-a}f$'nin $x = 0$'da bir $f_0 \in \mathbb{Q}(y)^\times$ değeri vardır. $b = \operatorname{ord}_y(f_0)$ ve $w(f) = (a, b) \in \mathbb{Z}^2$ olsun. $\mathbb{Z}^2$'yi bir sözlükteki sözcükler gibi sıralıyoruz: $a > 0$ ise ya da $a = 0$ ve $b > 0$ ise $(a, b) > (0, 0)$'dır.

1. $w$'nin bir değerleme olduğunu gösterin. $V$ onun değerleme halkası olsun.
2. $V$'nin sıfırdan farklı tam olarak iki asal ideali olduğunu gösterin. $V$'nin rankının $2$ olduğu söylenir.
3. $V$'nin, $\mathbb{Q}(x, y)$ üzerindeki bir mutlak değerin değerleme halkası olmadığını gösterin.

Değerleri sıralı gruplarda olan değerlemeleri Krull tanıttı [@krull1932].
:::

::: exercise exr:labs-five-places {level=2 compute=true}
$\lvert x - 1 \rvert_2 \leq 2^{-10}$, $\lvert x - \frac13 \rvert_3 \leq 3^{-5}$, $\lvert x - 2 \rvert_5 \leq 5^{-4}$, $\lvert x \rvert_7 \leq 7^{-3}$ ve $\lvert x - 1.41421356 \rvert_\infty \leq 10^{-6}$ olan bir $x$ rasyonel sayısını hesaplayın. Her koşulu ikinci bir hesapla kontrol edin.
:::

::: exercise exr:labs-lean {level=2 lean=true}
Mathlib'de `IsUltrametricDist X` sınıfı, `X` metrik uzayının `dist_triangle_max x y z` güçlü üçgen eşitsizliğini sağladığını söyler. Üçgenler için kuralı ispatlayın: iki kenar farklıysa üçüncü kenar bu ikisinin büyük olanıdır. Bu ifadenin kendisi olan `dist_eq_max_of_dist_ne_dist` lemmasını kullanmayın.

```lean
import Mathlib.Topology.MetricSpace.Ultra.Basic

example {X : Type*} [PseudoMetricSpace X] [IsUltrametricDist X] (x y z : X)
    (h : dist x y ≠ dist y z) :
    dist x z = max (dist x y) (dist y z) := by
  sorry
```
:::

::: lean exr:labs-lean
:::

## Konuşalım

- @fig:labs-tree içindeki ağaç $\mathbb{Q}_3$ ve $\mathbb{F}_3((t))$ için aynıdır. İki cisim hakkındaki hangi soruları ağaç yanıtlayabilir, hangilerini yanıtlayamaz?
- Çarpım formülü $\infty$'u asallar gibi bir yer yapar. Bu bölümün hangi ifadelerinde $\mathbb{Q}$'nun $\infty$ yeri yine de kendine ait bir ispat gerektirir?
- Öğretin: bir arkadaşınıza, @fig:labs-tree içindeki ağaçla, $\mathbb{Q}_3$'teki her üçgenin neden iki eşit kenarı olduğunu açıklayın.
- Küçük bir proje: $\mathbb{Z}_5$'in ağacını $\frac1{25}$ yarıçapına kadar çizin. $\frac12$, $\frac13$ ve $\frac23$'ün yollarını işaretleyin ve uzaklıklarını resimden okuyun.
