---
title: Alıştırmalar
source: content/N3-real-analysis/03-complete-spaces/exercises.md
source_hash: "6eeb6da6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cmpl-cauchy-practice {level=1}
Her dizinin verilen uzayda bir Cauchy dizisi olup olmadığına ve orada yakınsayıp yakınsamadığına karar verin.

1. $\mathbb{R}$ içinde, $(0, 1]$ içinde ve ayrık metrikli $\mathbb{R}$ içinde $x_n = 1/n$.
2. $\mathbb{Q}$ içinde ve $\mathbb{R}$ içinde $x_n = (1 + 1/n)^n$.
3. $\mathbb{R}$ içinde $x_n = \sum_{k=1}^n 1/k^2$.
4. $\mathbb{R}$ içinde $x_n = (-1)^n$ ve 3-adik uzaklıklı $\mathbb{Q}$ içinde $x_n = 3^n$.
:::

::: exercise exr:cmpl-complete-subsets {level=1}
$\mathbb{R}$ kümesinin şu alt kümelerinden hangilerinin olağan uzaklıkla tam olduğuna karar verin: $[0, \infty)$, $\mathbb{Q} \cap [0, 1]$, $\{ 1/n : n \ge 1 \}$, $\{0\} \cup \{ 1/n : n \ge 1 \}$, $\mathbb{Z}$, $(0, 1)$ ve $\{ \sqrt n : n \ge 1 \}$.
:::

::: exercise exr:cmpl-ramps-distance {level=1}
$f_n$, @prop:cmpl-l1-incomplete içindeki rampalar olsun.

1. $m > n$ için $d_1(f_n, f_m)$ ve $d_\infty(f_n, f_m)$ değerlerini hesaplayın.
2. $(f_n)$ dizisinin $d_\infty$ için bir Cauchy dizisi olmadığını gösterin.
3. $[0, \tfrac12]$ üzerinde $0$, $(\tfrac12, 1]$ üzerinde $1$ olan $h$ basamak fonksiyonu için $d_1(f_n, h)$ değerini N1 içindeki integralle hesaplayın.
:::

::: exercise exr:cmpl-open-interval {level=2}
$0 < x < 1$ için $\varphi(x) = \tan\big(\pi (x - \tfrac12)\big)$ olsun ve $(0, 1)$ üzerinde $d'(x, y) = |\varphi(x) - \varphi(y)|$ tanımlansın.

1. $(0, 1)$ aralığının olağan metrikle tam olmadığını gösterin.
2. $d'$'nün $(0, 1)$ üzerinde bir metrik olduğunu ve $(0, 1)$ aralığının $d'$ için tam olduğunu gösterin.
3. $d'$'nün olağan metriğe denk olduğunu gösterin. $\varphi$ ve tersinin sürekli olduğunu kullanın.
:::

::: exercise exr:cmpl-l1-complete {level=2}
@prop:cmpl-l2-complete ispatını izleyerek $\ell^1$ uzayının tam olduğunu ispatlayın.
:::

::: exercise exr:cmpl-nested-intervals {level=2}
1. @thm:cmpl-cantor-intersection teoremini kullanarak, $[a_{n+1}, b_{n+1}] \subseteq [a_n, b_n]$ ve $b_n - a_n \to 0$ olan kapalı sınırlı $[a_n, b_n]$ aralıklarının tek bir ortak noktası olduğunu çıkarın.
2. $F$, her Cauchy dizisinin yakınsadığı, Arşimet özelliğine sahip sıralı bir cisim olsun. $A \subseteq F$ boş olmayan ve üstten sınırlı bir küme olsun. $a$ sayısı $A$'nın üst sınırı değil, $b$ sayısı üst sınırı olacak biçimde $[a, b]$ aralığını tekrar tekrar ikiye bölün ve $A$'nın $F$ içinde bir supremumu olduğunu gösterin.
:::

::: exercise exr:cmpl-c0-closed {level=2}
$c_0$, $0$'a yakınsayan gerçek dizilerin kümesi olsun ve $c_{00}$, yalnızca sonlu sayıda sıfırdan farklı terimi olan dizilerin kümesi olsun. İkisi de $\ell^\infty$ uzayının alt kümesidir.

1. $c_0$ kümesinin $\ell^\infty$ içinde kapalı bir küme olduğunu, dolayısıyla tam olduğunu gösterin.
2. $c_{00}$ kümesinin tam olmadığını ve tamlamasının $c_0$ olduğunu gösterin.
:::

::: exercise exr:cmpl-cauchy-metric-dependence {level=2}
$\mathbb{N} = \{1, 2, 3, \dots\}$ üzerinde $d(m, n) = |1/m - 1/n|$ olsun.

1. $d$'nin bir metrik olduğunu ve açık kümelerinin, ayrık metriğinkiler gibi, $\mathbb{N}$'nin bütün alt kümeleri olduğunu gösterin.
2. $(n)$ dizisinin $d$ için limiti olmayan bir Cauchy dizisi olduğunu, ayrık metriğin ise $\mathbb{N}$'yi tam yaptığını gösterin.
3. $(\mathbb{N}, d)$'nin bir tamlamasını bulun.
:::

::: exercise exr:cmpl-closed-lean {level=2 lean=true}
Mathlib içinde `CompleteSpace X`, `X`'in her Cauchy dizisinin yakınsadığını söyler ve `IsComplete s` aynısını bir `s` kümesi için söyler. Tam bir metrik uzayın kapalı bir `s` kümesinin tam olduğunu `IsClosed.isComplete` ile ve `s`'nin alt tipinin tam bir uzay olduğunu `IsClosed.completeSpace_coe` ile Lean içinde ispatlayın. Sonra `Set.Icc (0 : ℝ) 1` kümesinin tam olduğunu gösterin.
:::

::: lean exr:cmpl-closed-lean
:::

::: exercise exr:cmpl-hensel-compute {level=2 compute=true}
1. @alg:cmpl-hensel için bir program yazın ve $\mathbb{Q}_5$ içinde $-1$'in iki karekökünün 5 tabanındaki ilk 20 basamağını hesaplayın.
2. İki basamak dizisinin, elde ile basamak basamak toplandığında $5^{20}$ modülünde $0$ ettiğini kontrol edin.
3. $3^2 = 9 \equiv 2 \pmod 7$ denkliğinden başlayarak $\mathbb{Q}_7$ içinde $2$'nin kareköklerinin 7 tabanındaki ilk 15 basamağını hesaplayın.
:::

::: exercise exr:cmpl-completion-details {level=3}
@sec:cmpl-completion kısmındaki kuruluşun ayrıntılarını tamamlayın.

1. $\sim$ bağıntısının geçişken olduğunu ve $\widehat{d}$'nin üçgen eşitsizliğini sağladığını gösterin.
2. $\widehat{d}([x_n], [y_n]) = 0$ olmasının yalnızca $(x_n) \sim (y_n)$ olduğunda gerçekleştiğini gösterin.
3. $\iota$'nın ancak ve ancak $X$ tamsa örten olduğunu gösterin.
4. $\widehat{X}$'in tamlamasının, birim dönüşümle, $\widehat{X}$'in kendisi olduğunu gösterin.
:::

::: exercise exr:cmpl-nested-converse {level=3}
$X$, $\operatorname{diam} F_n \to 0$ olan boş olmayan kapalı kümelerin her $F_1 \supseteq F_2 \supseteq \cdots$ dizisinin ortak bir noktası bulunduğu bir metrik uzay olsun. $X$'in tam olduğunu ispatlayın. Bir Cauchy dizisinin $\{ x_m : m \ge n \}$ kuyruklarının kapanışlarını kullanın.
:::

::: exercise exr:cmpl-squares-qp {level=3}
1. $-1$'in $\mathbb{Q}_3$ içinde karekökü olmadığını gösterin. Bir $\xi$ karekökünün $|\xi|_3 = 1$ sağlayacağını ve $\xi$'ye yakın bir tam sayının $x^2 + 1 \equiv 0 \pmod 3$ denkliğini çözeceğini kullanın.
2. $6$'nın $\mathbb{Q}_5$ içinde bir karekökü olduğunu gösterin ve ilk üç basamağını hesaplayın.
3. $x^2 + 1$'in $\mathbb{Q}_5$ içinde tam olarak iki kökü olduğunu gösterin.
4. $p$, tek sayı olan bir asal olsun. @prop:cmpl-hensel-five yöntemiyle $1 - p$'nin $\mathbb{Q}_p$ içinde bir karekökü olduğunu gösterin ve $\mathbb{Q}_p$'nin sıralı bir cisim olmadığını çıkarın.
:::

::: exercise exr:cmpl-qp-field {level=3}
$p$ bir asal olsun ve $\mathbb{Q}_p$, $\mathbb{Q}$'nun $p$-adik uzaklığa göre tamlaması olsun.

1. Cauchy dizilerinin toplamlarının ve çarpımlarının Cauchy dizileri olduğunu, toplamların ve çarpımların sınıflarının yalnızca terimlerin sınıflarına bağlı olduğunu gösterin.
2. $\xi = [x_n]$ için $|\xi|_p = \lim |x_n|_p$ olduğunu ve $\xi \ne 0$ iken $|x_n|_p$ dizisinin bir yerden itibaren sabit olduğunu gösterin.
3. Her $\xi \ne 0$ elemanının, $x_n = 0$ olan terimler atılarak elde edilen $(1/x_n)$ dizisinin sınıfı olan bir tersi olduğunu gösterin.
4. $\mathbb{Q}_p$'nin $|\xi \eta|_p = |\xi|_p |\eta|_p$ olan bir cisim olduğunu çıkarın.
:::

::: exercise exr:cmpl-completion-examples {level=3}
1. $\mathbb{Z}$'nin 2-adik uzaklıkla tamlamasının $\mathbb{Z}_2$ olduğunu ve $\mathbb{Z}_2$'nin her elemanının, $c_k \in \{0, 1\}$ basamaklı tek bir $\sum_{k \ge 0} c_k 2^k$ serisinin toplamı olduğunu gösterin.
2. $\tfrac13$'in 2-adik basamaklarını bulun ve $\tfrac13$'in $\mathbb{Z}_2$ içinde olduğunu gösterin.
3. $\mathbb{Q} \cap [0, 1]$ kümesinin tamlamasının $[0, 1]$ olduğunu ve $[0, 1]$ üzerindeki rasyonel katsayılı polinomların kümesinin düzgün uzaklıkla tamlamasının $C[0, 1]$ olduğunu gösterin.
:::

::: exercise exr:cmpl-kuratowski-embedding {level=4 source=kuratowski1935}
$(X, d)$ boş olmayan bir metrik uzay olsun ve bir $a \in X$ noktası sabitlensin. $x \in X$ için $f_x(y) = d(x, y) - d(a, y)$ olsun.

1. $f_x$'in $X$ üzerinde sınırlı bir fonksiyon olduğunu ve $d_\infty(f_x, f_{x'}) = d(x, x')$ olduğunu gösterin.
2. $x \mapsto f_x$ dönüşümünün $X$'in $B(X)$ içine izometrik bir gömmesi olduğunu çıkarın.
3. $\{ f_x : x \in X \}$ kümesinin $B(X)$ içindeki kapanışının $X$'in bir tamlaması olduğunu gösterin. Bu, dizi sınıfları kullanmadan tamlamayı verir.
:::

::: exercise exr:cmpl-hensel-lemma {level=4 source=koblitz1984}
$P$ tam sayı katsayılı bir polinom, $p$ bir asal ve $x_1$, $P(x_1) \equiv 0 \pmod p$ ve $P'(x_1) \not\equiv 0 \pmod p$ olan bir tam sayı olsun.

1. $x$, $t$ tam sayıları ve $k \ge 1$ için $P(x + t p^k) \equiv P(x) + t p^k P'(x) \pmod{p^{k+1}}$ olduğunu gösterin.
2. $P(x_k) \equiv 0 \pmod{p^k}$ ve $x_{k+1} \equiv x_k \pmod{p^k}$ olan $x_k$ tam sayılarının var olduğunu ve limitleri olan $\xi \in \mathbb{Z}_p$ elemanının $P$'nin bir kökü olduğunu ispatlayın.
3. $P$'nin $\mathbb{Z}_p$ içinde $\xi \equiv x_1 \pmod p$ koşulunu sağlayan tek kökünün $\xi$ olduğunu gösterin.
4. Bunu $P(x) = x^{p-1} - 1$ için uygulayın ve $\mathbb{Z}_p$'nin, mertebesi $p - 1$'i bölen $p - 1$ tane birim kök içerdiği sonucuna varın.
:::
