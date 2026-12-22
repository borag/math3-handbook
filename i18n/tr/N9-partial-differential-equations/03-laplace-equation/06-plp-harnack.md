---
title: "Harnack eşitsizliği"
source: content/N9-partial-differential-equations/03-laplace-equation/06-plp-harnack.md
source_hash: "27d00710"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir adım

Değerleri $u \ge 0$ olan bir harmonik fonksiyon, bir noktada büyük ve yakındaki bir noktada küçük olamaz. Bunun nedeni, ikinci nokta çevresindeki bir yuvarın, birinci nokta çevresindeki bir yuvarı içermesidir.

::: lemma lem:plp-harnack-step (Bir adım) {lean="none: needs the mean value property for harmonic functions on balls of R^n, which Mathlib has only in the plane"}
$u \ge 0$, $U$ üzerinde harmonik olsun. $|x - y| \le r$ ve $\bar B(x, 2r) \subseteq U$ olsun. O zaman $u(y) \le 2^n u(x)$'tir.
:::

::: proof
$B(y, r) \subseteq B(x, 2r)$ ve $\bar B(y, r) \subseteq \bar B(x, 2r) \subseteq U$'dur. $u \ge 0$ olduğundan şu geçerlidir:
$$ u(y) = \frac{1}{\omega_n r^n} \int_{B(y, r)} u \, d\xi \le \frac{1}{\omega_n r^n} \int_{B(x, 2r)} u \, d\xi = 2^n \, \frac{1}{\omega_n (2r)^n} \int_{B(x, 2r)} u \, d\xi = 2^n u(x) . $$
:::

## Kompakt kümeler

::: theorem thm:plp-harnack (Harnack eşitsizliği) {lean="none: Mathlib has no Harnack inequality"}
$U$ açık ve bağlantılı olsun; $K \subset U$ kompakt ve boştan farklı olsun. Yalnızca $n$, $U$ ve $K$'ye bağlı olan öyle bir $C$ sabiti vardır ki,
$$ \max_K u \le C \min_K u $$ {#eq:plp-harnack}
eşitsizliği, $U$ üzerinde $u \ge 0$ olan her $u$ harmonik fonksiyonu için geçerlidir.
:::

::: proof
Planın üç adımı vardır. $K$'yi kompakt bağlantılı bir $L \subset U$ kümesinin içine alın. $L$'nin iki noktasını, hepsinin yarıçapı aynı olan yuvarlardan oluşan ve adım sayısı sınırlı olan bir zincirle birleştirin. Sonra her adımda @lem:plp-harnack-step lemmasını kullanın.

*Adım 1.* $K$'yi, kapanışları $U$ içinde olan sonlu sayıda açık yuvarla örtün. @thm:mcon-open-path-connected gereğince ilk yuvarın merkezi, öteki merkezlerin her birine $U$ içindeki bir çokgen yolla birleştirilebilir. $L$, kapalı yuvarların ve bu yolların birleşimi olsun. O zaman $L$ kompakttır, $K \subseteq L \subset U$'dur ve $L$'nin herhangi iki noktası $L$ içindeki bir yolla birleştirilebilir. Demek ki $L$ bağlantılıdır.

*Adım 2.* Her $x \in L$ için $\bar B(x, 2r) \subseteq U$ olan bir $r > 0$ seçin. Bu mümkündür, çünkü $L$ kompakt kümesinin $U$'nun tümleyenine uzaklığı pozitiftir. ($U = \mathbb{R}^n$ ise $r = 1$ alın.) $L$'yi, $x_j \in L$, $1 \le j \le N$ olmak üzere sonlu sayıda $B_j = B(x_j, \frac{r}{2})$ yuvarıyla örtün.

$B_j \cap B_k \ne \emptyset$ ise $j$ ve $k$'ye komşu deyin. O zaman her indise, öteki her indisten komşular üzerinden ulaşılabilir. Yoksa indisler, aralarında komşu bulunmayan, boştan farklı iki sınıfa ayrılırdı. İki sınıfın yuvarlarının birleşimleri ayrık açık kümeler olurdu. Bunların her biri $L$ ile kesişir ve ikisi birlikte $L$'yi örter. Bu olanaksızdır, çünkü $L$ bağlantılıdır.

*Adım 3.* $x \in B_j$ ve $y \in B_k$ olmak üzere $x, y \in L$ olsun. $j$'den $k$'ye en kısa bir komşular zinciri alın. Bu zincirin en çok $N$ indisi vardır. $x$ noktası, sonra zincirin yuvarlarının merkezleri, sonra $y$, $L$'nin noktalarından oluşan ve en çok $N + 1$ adımı olan bir zincir oluşturur. Her adımın uzunluğu $r$'den küçüktür: ilk ve son adımınki $\frac{r}{2}$'den, ötekilerinki $\frac{r}{2} + \frac{r}{2}$'den küçüktür. @lem:plp-harnack-step her adıma uygulanır, dolayısıyla şu geçerlidir:
$$ u(x) \le 2^{n(N+1)} u(y) . $$
$N$ sayısı, $L$, $r$ ve örtünün seçimi üzerinden $U$ ve $K$'ye bağlıdır, ama $u$'ya bağlı değildir. $x$ için $u$'nun $K$ üzerindeki bir maksimum noktasını, $y$ için bir minimum noktasını alın. Bu, $C = 2^{n(N+1)}$ ile @eq:plp-harnack eşitsizliğini ispatlar.
:::

Demek ki $u \ge 0$, bağlantılı bir kümenin bir noktasında $0$ ise bütün kümede $0$'dır. Bu yine güçlü maksimum ilkesidir, bu kez sayılarla. Varsayımların her biri gereklidir. İki ayrık yuvarda, birinin üzerinde $u = 1$, ötekinin üzerinde $0$ alın. $x_1$ gibi işaret değiştiren bir fonksiyon için maksimum $0$ değilken minimum $0$ olabilir. Ayrıca $K$ sınıra yaklaştığında $C$ sınırsız büyüyebilir.

## Sabitin büyüklüğü

::: example ex:plp-harnack-ball (Bir yuvarda sınırlar)
$u \ge 0$, $B(0, R)$ üzerinde harmonik ve $|x| = \rho < R$ olsun. Her $s < R - \rho$ için $B(x, s) \subseteq B(0, s + \rho)$'dur. @lem:plp-harnack-step lemmasındaki gibi bu, $u(x) \le \big( \frac{s + \rho}{s} \big)^n u(0)$ verir. $s \to R - \rho$ olsun:
$$ u(x) \le \Big( \frac{R}{R - \rho} \Big)^n u(0) . $$ {#eq:plp-harnack-simple}
$n = 3$ ve $\rho = \frac{R}{2}$ için çarpan $8$'dir. En iyi çarpan $6$'dır ve en iyi alt sınır $\frac29 u(0)$'dır.

Bölüm 4, en iyi sınırları yuvarın Poisson çekirdeğiyle ispatlar. $n = 3$ için bunlar şöyledir:
$$ \frac{R(R - \rho)}{(R + \rho)^2} \, u(0) \le u(x) \le \frac{R(R + \rho)}{(R - \rho)^2} \, u(0) . $$ {#eq:plp-harnack-r3}
Burada onları kullanmıyoruz. Bunlar iyileştirilemez: $|e| = 1$ için $\frac{R(R^2 - |x|^2)}{|x - Re|^3}$ fonksiyonu yuvar üzerinde pozitif ve harmoniktir ve $0$'da $1$'dir. İki sınıra $x = -\rho e$ ve $x = \rho e$'de ulaşır. @fig:plp-harnack sınırları karşılaştırıyor.
:::

::: figure fig:plp-harnack {fig=n9-plp-harnack width=0.75}
$\mathbb{R}^3$'te $R$ yarıçaplı bir yuvar üzerinde $u(0) = 1$ olan pozitif bir harmonik fonksiyon için, $\rho/R$'ye göre, @eq:plp-harnack-r3 ile verilen en iyi sınırlar. $\rho = \frac{R}{2}$'de bunlar $\frac29$ ve $6$'dır. Kesikli eğri, @eq:plp-harnack-simple ile verilen basit sınırdır. Sınırda üst sınırlar $\infty$'a ıraksar, alt sınır $0$'a yakınsar.
:::

Düzlemde sınırlar $\frac{R - \rho}{R + \rho}$ ve $\frac{R + \rho}{R - \rho}$'dur (@thm:harm-harnack).

## Monoton diziler

::: corollary cor:plp-harnack-principle (Harnack ilkesi) {lean="none: Mathlib has no Harnack inequality and no Harnack principle"}
$U$ açık ve bağlantılı olsun; $u_1 \le u_2 \le \dots$, $U$ üzerinde harmonik fonksiyonlar olsun. $u_k(x_0)$ sayıları bir $x_0 \in U$ noktası için sınırlıysa $u_k$, $U$'nun her kompakt alt kümesi üzerinde bir harmonik fonksiyona düzgün yakınsar. Değilse $U$'nun her kompakt alt kümesi üzerinde düzgün olarak $u_k \to \infty$ olur.
:::

::: proof
$K \subset U$ kompakt olsun. $K$'ye $x_0$'ı ekleyebiliriz. $C$, @thm:plp-harnack teoreminin $K$ için verdiği sabit olsun. $m > k$ için $u_m - u_k$ fonksiyonu harmoniktir ve en az $0$'dır, dolayısıyla şunlar geçerlidir:
$$ \max_K (u_m - u_k) \le C \big( u_m(x_0) - u_k(x_0) \big) , \qquad \min_K (u_m - u_k) \ge \frac1C \big( u_m(x_0) - u_k(x_0) \big) . $$
$(u_k(x_0))$ sınırlıysa yakınsar, çünkü monotondur. O zaman birinci eşitsizlik $(u_k)$'nin $K$ üzerinde düzgün Cauchy dizisi olduğunu gösterir. Demek ki $K$ üzerinde düzgün yakınsar (@prop:nsp-uniformly-cauchy) ve @prop:plp-limits gereğince limit harmoniktir. $(u_k(x_0))$ sınırlı değilse $\infty$'a ıraksar. $k = 1$ ile ikinci eşitsizlik, $u_1$ $K$ üzerinde sınırlı olduğundan, $\min_K u_m \to \infty$ olduğunu gösterir.
:::

Bütün küme için bir nokta karar verir. Bölüm 4 bu ilkeyi, Dirichlet probleminin bir çözümünü artan fonksiyonların limiti olarak kurmak için kullanır.

::: check chk:plp-harnack
1. $B(0, 1) \subset \mathbb{R}^3$ üzerinde pozitif bir harmonik fonksiyon için $u(0) = 2$'dir. $|x| = \frac13$ için $u(x)$ hangi sayılar arasındadır?
2. $\mathbb{R}^n$ üzerinde $u_k = k x_1$ olsun. Dizi $0$'da sınırlıdır ve yakınsamaz. Harnack ilkesinin hangi varsayımı bozulur?
3. Bir $U \subset \mathbb{R}$ aralığı için harmonik fonksiyonlar afin fonksiyonlardır. $U = (-1, 1)$ ve $K = [-\frac12, \frac12]$ için @eq:plp-harnack eşitsizliğindeki en iyi $C$'yi bulun.
:::
