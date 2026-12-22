---
title: Varyans ve Chebyshev eşitsizliği
source: content/D1-discrete-mathematics/15-probability/05-variance-chebyshev.md
source_hash: "65635faf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beklenen değer, bir rastgele değişkenin merkezini verir. Değerlerin merkez etrafında ne kadar yayıldığını söylemez. Hilesiz bir zarın da, eşit olasılıklarla 1 ya da 6 ödeyen bir paranın da ortalaması $7/2$'dir, ama ikincisi daha çok yayılır. Varyans bu yayılmayı ölçer ve Chebyshev eşitsizliği onu olasılıklar için bir sınıra çevirir.

## Varyans

::: definition def:variance-finite (Varyans)
$X$ sonlu bir uzay üzerinde bir rastgele değişken ve $\mu = \mathbb{E}[X]$ olsun. $X$'in **varyans**ı (variance) şudur:
$$ \operatorname{Var}(X) = \mathbb{E}\bigl[(X - \mu)^2\bigr] = \sum_{\omega \in \Omega} p(\omega) \bigl(X(\omega) - \mu\bigr)^2 . $$
Varyansın karekökü $X$'in standart sapmasıdır.
:::

::: lean def:variance-finite
:::

Varyans negatif olmayan terimlerin toplamıdır; bu yüzden $\operatorname{Var}(X) \ge 0$'dır. Varyans ancak ve ancak $X$ pozitif ağırlıklı her sonuçta $\mu$'ye eşitse 0'dır. Standart sapmanın birimi $X$'inkiyle aynıdır; varyansı hesaplamak ise daha kolaydır.

::: proposition prop:dp-variance-rules (Varyans için kurallar)
$X$ ve $Y$ sonlu bir uzay üzerinde rastgele değişkenler, $a$ ve $b$ de gerçek sayılar olsun.

1. $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$.
2. $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$.
3. $X$ ve $Y$ bağımsızsa $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$.
:::

::: proof
Madde 1: karesini açın, $(X - \mu)^2 = X^2 - 2\mu X + \mu^2$, ve doğrusallığı kullanın: $\mathbb{E}[X^2] - 2\mu \cdot \mu + \mu^2 = \mathbb{E}[X^2] - \mu^2$. Madde 2: $aX + b$'nin ortalaması $a\mu + b$'dir; bu yüzden $(aX + b) - (a\mu + b) = a(X - \mu)$ olur ve bunun karesi $a^2 (X - \mu)^2$'dir.

Madde 3: $\nu = \mathbb{E}[Y]$ olsun. O zaman $X + Y$ ile ortalamasının farkı $(X - \mu) + (Y - \nu)$'dür ve şu eşitlik geçerlidir:
$$ \operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2 \, \mathbb{E}\bigl[(X - \mu)(Y - \nu)\bigr] . $$
$X - \mu$ ve $Y - \nu$ rastgele değişkenleri bağımsızdır, çünkü her $\{X - \mu = s\}$ olayı bir $\{X = s + \mu\}$ olayıdır. @prop:dp-product-mean gereğince son beklenen değer $\mathbb{E}[X - \mu] \, \mathbb{E}[Y - \nu] = 0 \cdot 0$'dır.
:::

::: lean prop:dp-variance-rules
:::

Madde 3'ün ispatı yalnızca her ikili için $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ olmasını kullanır. Bu yüzden ikişer ikişer bağımsız rastgele değişkenlerin toplamının varyansı, varyanslarının toplamıdır.

::: example ex:dp-variance-trials (Başarı sayısının varyansı)
$\mathbb{P}(A) = q$ olan bir $\chi_A$ göstergesi $\chi_A^2 = \chi_A$ eşitliğini sağlar; bu yüzden $\operatorname{Var}(\chi_A) = q - q^2 = q(1 - q)$'dur. Başarı olasılığı $q$ olan $n$ bağımsız denemedeki başarı sayısı, $n$ bağımsız göstergenin toplamıdır. Bu yüzden ortalaması $nq$, varyansı $nq(1 - q)$'dur. Hilesiz bir zar için $\mathbb{E}[X^2] = 91/6$'dır ve varyans $91/6 - 49/4 = 35/12$'dir.
:::

## Markov ve Chebyshev

Değerleri hiçbir zaman negatif olmayan bir rastgele değişken sık sık ortalamasından çok büyük olamaz: büyük değerler ortalamayı yukarı çekerdi.

::: proposition prop:dp-markov (Markov eşitsizliği)
$X$, her $\omega$ için $X(\omega) \ge 0$ olan bir rastgele değişken ve $a > 0$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$
:::

::: proof
$A = \{X \ge a\}$ olsun. Her sonuçta $X \ge a \chi_A$'dır: $A$ üzerinde sağ taraf $a \le X$'tir, $A$ dışında ise $0 \le X$'tir. $\mathbb{E}[X]$ toplamının her terimi, $a \chi_A$ için olan toplamın karşılık gelen teriminden küçük değildir; bu yüzden $\mathbb{E}[X] \ge a \, \mathbb{E}[\chi_A] = a \, \mathbb{P}(A)$'dır.
:::

::: lean prop:dp-markov
:::

::: theorem thm:chebyshev-finite (Chebyshev eşitsizliği)
$X$ sonlu bir uzay üzerinde ortalaması $\mu$ olan bir rastgele değişken ve $t > 0$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ \mathbb{P}\bigl(\lvert X - \mu \rvert \ge t\bigr) \le \frac{\operatorname{Var}(X)}{t^2} . $$
:::

::: proof
$\{\lvert X - \mu \rvert \ge t\}$ ve $\{(X - \mu)^2 \ge t^2\}$ olayları aynıdır. @prop:dp-markov önermesini $(X - \mu)^2 \ge 0$ rastgele değişkenine $a = t^2$ ile uygulayın; bu değişkenin ortalaması $\operatorname{Var}(X)$'tir.
:::

::: lean thm:chebyshev-finite
:::

Chebyshev eşitsizliği, bir rastgele değişkenin ortalamasından birçok standart sapma uzakta nadiren bulunduğunu söyler: $t = k \sqrt{\operatorname{Var}(X)}$ için sınır $1/k^2$'dir. Sınır çoğu zaman gerçek değerden çok uzaktır, ama her rastgele değişken için geçerlidir ve yalnızca varyansı gerektirir.

## Bir simülasyon ne kadar iyidir?

$\hat p$, @alg:simulate-finite algoritmasının verdiği tahmin, yani ortalaması $p = \mathbb{P}(A)$ olan $T$ bağımsız göstergenin ortalaması olsun. @prop:dp-variance-rules gereğince $T \hat p$'nin varyansı $T p (1 - p)$'dir; $p(1 - p) \le 1/4$ olduğundan $\hat p$'nin varyansı $p(1 - p)/T \le 1/(4T)$'dir. Chebyshev eşitsizliği şunu verir:
$$ \mathbb{P}\bigl(\lvert \hat p - p \rvert \ge \varepsilon\bigr) \le \frac{1}{4 T \varepsilon^2} . $$ {#eq:dp-simulation-error}
$T = 100\,000$ çalıştırma ve $\varepsilon = 0.01$ için sınır $0.025$'tir: tahminin $p$'den $0.01$ ya da daha fazla sapması, bütün simülasyon kırk kez yapılsa bunların en çok birinde olur. $\varepsilon$'u yarıya indirmek için dört katı kadar çalıştırma gerekir. Bir simülasyonun hatası $1/\sqrt{T}$ gibi azalır ve bu yavaştır.

Aynı argüman, hilesiz bir paranın $n$ atışında tura oranının $1/2$'ye yakınsadığını gösterir: oranın $(1/2 - \varepsilon, 1/2 + \varepsilon)$ dışında kalma olasılığı en çok $1/(4n\varepsilon^2)$'dir ve bu sayı 0'a yakınsar. Bu, paralar için büyük sayılar zayıf yasasıdır; P1 onu varyansı olan bütün rastgele değişkenler için ispatlar.

::: check chk:dp-variance
1. Hilesiz bir paranın 100 atışındaki tura sayısının varyansını bulun.
2. Bir $X \ge 0$ rastgele değişkeninin ortalaması 2'dir. Markov eşitsizliği $\mathbb{P}(X \ge 10)$ hakkında ne söyler?
3. $\varepsilon = 0.005$ ve $0.05$ sınırı için @eq:dp-simulation-error eşitsizliği kaç çalıştırma gerektirir?
:::
