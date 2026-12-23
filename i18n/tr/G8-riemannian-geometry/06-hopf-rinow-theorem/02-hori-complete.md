---
title: "Tam manifoldlar"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/02-hori-complete.md
source_hash: "8a118ada"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$v \in T_pM$ için $\gamma_v$, $\gamma_v'(0) = v$ olan jeodezik olsun ve en büyük aralığı üzerinde alınsın (@thm:rgeo-geodesic-flow).

::: definition def:hori-complete (Jeodezik olarak tam manifold)
Bir $M$ Riemann manifoldu üzerinde her jeodezik bütün zamanlar için tanımlıysa, yani her $v \in TM$ için $\gamma_v$ eğrisi $\mathbb{R}$ üzerinde tanımlıysa, $M$'ye **jeodezik olarak tam manifold** (geodesically complete manifold) denir. Bu durumda $M$'nin ya da metriğinin tam olduğunu da söyleriz.
:::

Buna denk olarak, her $p \in M$ için $\exp_p$, $T_pM$'nin tamamı üzerinde tanımlıdır. $M$'nin bağlantılı olmasını istemiyoruz. $M$ ancak ve ancak bileşenlerinin her biri tamsa tamdır.

$\mathbb{R}^n$, $S^n$ ve $\mathbb{H}^n$ uzayları tamdır, çünkü @prop:rgeo-model-geodesics bunların bütün jeodeziklerini verir. @thm:rgeo-geodesic-flow gereğince her kompakt Riemann manifoldu tamdır.

Tam sözcüğü manifolda değil, metriğe aittir.

::: example ex:hori-powers ($y$'nin bir kuvvetini içeren metrikler)
$H = \{(x, y) \in \mathbb{R}^2 : y > 0\}$ üzerinde, $a \in \mathbb{R}$ olmak üzere $g_a = (dx^2 + dy^2)/y^{2a}$ metriğini alın. $g_a$'nın ancak ve ancak $a = 1$ ise tam olduğunu iddia ediyoruz.

$a = 1$ için bu, tam olan hiperbolik düzlemdir. $a \ne 1$ olsun. $x \mapsto 2x_0 - x$ yansıması bir izometridir ve $x = x_0$ doğrusunu sabit bırakır. @prop:rgeo-fixed-set gereğince bu doğru, parametresinin hızı sabit olduğunda bir jeodeziktir. $y_1$ yüksekliğinden $y_2 > y_1$ yüksekliğine uzunluğu şudur:
$$ \int_{y_1}^{y_2} \frac{dy}{y^a} = \frac{y_2^{1 - a} - y_1^{1 - a}}{1 - a} . $$ {#eq:hori-power-length}
$a < 1$ ise bunun $y_1 \to 0$ için sonlu bir limiti vardır. Aşağı giden birim hızlı jeodezik $y = 0$ ucuna sonlu bir süre sonra ulaşır ve orada durur. $a > 1$ ise $y_2 \to \infty$ için sonlu bir limit vardır ve yukarı giden jeodezik sonlu bir süre sonra durur. İki durumda da $g_a$ tam değildir.

$a = 1$ için uzunluk $\log(y_2/y_1)$'dir ve iki limit de sonsuzdur.
:::

Sıradaki örnek bir konidir. @ex:rmet-cone gereğince $0 < a < 1$ ve $r > 0$ ile $dr^2 + a^2 r^2 \, d\theta^2$ metriği, $\mathbb{R}^3$'te tepesi çıkarılmış bir koninin düz metriğidir. Koni üzerindeki düz doğrular jeodeziktir ve tepeye sonlu bir süre sonra ulaşırlar.

Delinmiş düzlem, düzlemin açık bir alt kümesidir. Tam olmayan her manifoldun daha büyük bir manifoldun parçası olduğunu düşünebilirsiniz. Koni bunun yanlış olduğunu gösterir.

::: proposition prop:hori-extension (Tam manifoldlar ve daha büyük manifoldlar)
1. $M$ tam olsun ve boş olmasın. O zaman $M$, hiçbir bağlantılı $N$ Riemann manifoldunun bir $U \ne N$ açık alt kümesine izometrik değildir.
2. Tepesi çıkarılmış koni de, $0 < a < 1$ için, tam olmadığı hâlde böyle bir alt kümeye izometrik değildir.
:::

::: proof
1 için, $M = U$'nun $N$'de açık ve $U \ne N$ olduğunu varsayalım. $N$ bağlantılı olduğundan $U$'nun kapanışında bir $q \in N \setminus U$ noktası vardır. @lem:rgeo-uniformly-normal gereğince $q$'nun yakınında bir $x \in U$ noktası ve $x$'ten $q$'ya giden bir $c \colon [0, 1] \to N$ jeodeziği vardır. $M$'de hız vektörü $c'(0)$ olan jeodezik bütün zamanlar için tanımlıdır. Teklik gereğince $c$ ile uyuşur, dolayısıyla $c(1) = q \in U$'dur. Bu bir çelişkidir.

2 için, $M$ bu koni olsun ve bağlantılı bir $N \ne M$ içinde açık olsun. Önceki gibi, $M$'nin bir noktasından $M$'nin dışındaki bir noktaya giden bir $c \colon [0, 1] \to N$ jeodeziği vardır. $t_1$, $q = c(t_1) \notin M$ olan ilk an olsun. $[0, t_1)$ üzerinde eğrinin uzunluğu sonludur ve $|dr(c')| \le |c'|$'dür. Dolayısıyla $t \to t_1$ iken $r(c(t))$'nin bir $r_1 \ge 0$ limiti vardır. $r_1 > 0$ ise $c(t)$, $M$'nin kompakt bir $\{r_1/2 \le r \le 2r_1\}$ kümesinde kalır, dolayısıyla $q \in M$'dir; bu bir çelişkidir. Demek ki $r_1 = 0$'dır.

Tepenin çevresinde $c(t)$'den geçen çemberin uzunluğu $2\pi a \, r(c(t)) \to 0$'dır. Dolayısıyla $t \to t_1$ iken bu ilmekler $N$'nin $q$ çevresindeki bir haritasının içindedir ve uzunlukları $0$'a gider. Bu haritadaki paralel taşıma denklemi, ilmekler boyunca taşımanın birim dönüşüme gittiğini gösterir. Ama koni üzerinde her çember boyunca taşıma, @fig:lcc-cone içindeki resmin $a = \frac{1}{2}$ için gösterdiği gibi, $2\pi a$ açısı kadar bir dönmedir. Bu dönme $r$'ye bağlı değildir ve $0 < a < 1$ için birim dönüşüm değildir. Bu bir çelişkidir.
:::

::: check chk:hori-complete
1. Açık disk düzlemin metriğiyle tam mıdır? $\mathbb{H}^2$'nin disk modelinin metriğiyle tam mıdır?
2. $r > 0$ üzerindeki $dr^2 + a^2 r^2 \, d\theta^2$ metriği hangi $a$ için, düzlemin bir öz açık alt kümesine izometrik olan bir yüzey verir?
3. $M$ tam olsun ve $M$'den tek bir nokta çıkarın. Kalan küme aynı metrikle tam olabilir mi?
:::
