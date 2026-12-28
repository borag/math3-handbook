---
title: Merkezî binom katsayısı
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/03-cheb-central.md
source_hash: "6bcd6a1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\binom{2n}{n}$ sayısı, Pascal üçgeninin $2n$. satırının ortasındaki elemandır. Asalları saymak için iyi bir araçtır ve bunun iki nedeni vardır. Büyüklüğü $4^n$'ye yakındır ve bütün asal çarpanları en çok $2n$'dir, her birinin üssü de küçüktür.

::: proposition prop:cheb-central-bounds (Merkezî katsayının büyüklüğü)
Her $n \geq 1$ için şu eşitsizlikler geçerlidir:
$$
\frac{4^n}{2n} \leq \binom{2n}{n} < 4^n .
$$
:::

::: proof
Binom teoremi (@thm:binomial-theorem) gereğince $\binom{2n}{k}$ biçimindeki $2n + 1$ sayının toplamı $(1 + 1)^{2n} = 4^n$ eder. Hepsi pozitiftir, bu yüzden $\binom{2n}{n} < 4^n$ olur. Alt sınır için baştaki ve sondaki iki terimi, $\binom{2n}{0} + \binom{2n}{2n} = 2$, tek bir terimde birleştirin. Geriye toplamı $4^n$ olan $2n$ terim kalır ve bunların en büyüğü ortalamaları olan $4^n/(2n)$'den küçük olamaz. En büyük terim $\binom{2n}{n}$'dir, çünkü $k < n$ için $\binom{2n}{k + 1}/\binom{2n}{k} = (2n - k)/(k + 1) \geq 1$. Bu terim ayrıca en az 2'dir.
:::

::: lean prop:cheb-central-bounds
:::

Demek ki $\log \binom{2n}{n}$, $n \log 4 - \log 2n$ ile $n \log 4$ arasındadır. $n = 30$ için sınırlar $1.9 \cdot 10^{16}$ ve $1.2 \cdot 10^{18}$'dir ve $\binom{60}{30} = 118\,264\,581\,564\,861\,424$ bunların arasında kalır.

## Asal çarpanları

Legendre formülü gereğince $\binom{2n}{n} = (2n)!/(n!)^2$ içinde $p$'nin üssü şudur:
$$
v_p \binom{2n}{n} = \sum_{k \geq 1} \left( \left\lfloor \frac{2n}{p^k} \right\rfloor - 2 \left\lfloor \frac{n}{p^k} \right\rfloor \right) .
$$
Gerçek $y$ için $\lfloor 2y \rfloor - 2\lfloor y \rfloor$ ya 0 ya da 1'dir: $y$'nin kesirli kısmı en az $1/2$ ise 1'dir. Bu yüzden toplamın her terimi 0 ya da 1'dir ve $p^k > 2n$ olduğunda 0'dır.

::: proposition prop:cheb-central-primes (Merkezî katsayıdaki asallar)
$n \geq 1$ olsun, $p$ bir asal olsun ve $N = \binom{2n}{n}$ olsun.

1. $p^{v_p(N)} \leq 2n$. Özellikle $N$'nin her asal çarpanı en çok $2n$'dir.
2. $p > \sqrt{2n}$ ise $v_p(N) \leq 1$.
3. $n < p \leq 2n$ ise $v_p(N) = 1$.
4. $n \geq 3$ ve $2n/3 < p \leq n$ ise $p \nmid N$.
:::

::: proof
(1) Yalnızca $p^k \leq 2n$ koşulunu sağlayan $k$ değerleri 1 terimini verebilir ve $p^{v} \leq 2n < p^{v + 1}$ ise bu tür en çok $v$ tane $k$ vardır. Böylece $v_p(N) \leq v$ ve $p^{v_p(N)} \leq p^v \leq 2n$.

(2) $p^2 > 2n$ ise yalnızca $k = 1$ terimi 1 verebilir.

(3) Burada $p^2 > 2n$, $\lfloor 2n/p \rfloor = 1$ ve $\lfloor n/p \rfloor = 0$ olur, bu yüzden toplam $1$'dir.

(4) Burada $1 \leq n/p < 3/2$ olur, bu yüzden $\lfloor n/p \rfloor = 1$ ve $\lfloor 2n/p \rfloor = 2$ ve $k = 1$ terimi 0'dır. Ayrıca $p > 2n/3 \geq 2$, yani $p \geq 3$ ve $p^2 \geq 3p > 2n$. Böylece öbür terimler de 0'dır.
:::

::: lean prop:cheb-central-primes
:::

@fig:cheb-central içindeki resim bu olguları $n = 30$ için gösteriyor. 31'den 59'a kadar olan asallar birer kez görünür. $(20, 30]$ aralığındaki 23 ve 29 asalları görünmez. $\sqrt{60} < 8$ değerine kadar olan asallar daha yüksek kuvvetlerle görünebilir, ama bunların en büyüğü olan $2^4 = 16$ yine de 60'ın altındadır.

::: figure fig:cheb-central {fig=t1-cheb-central width=0.9}
$\binom{60}{30}$ sayısının çarpanlara ayrılması: $p \leq 60$ olan her asal $p$ için yüksekliği $\log p^{v_p}$ olan bir çubuk. Hiçbir çubuk kesikli $\log 60$ çizgisini geçmez. $(20, 30]$ aralığındaki asallar $\binom{60}{30}$ sayısını bölmez, $(30, 60]$ aralığındaki her asal onu bir kez böler.
:::

$\theta$ ve $\pi$ cinsinden, önerme ve sınırlar iki tahmin verir. 3. madde gereğince $(n, 2n]$ aralığındaki asalların çarpımı $N$'yi böler, bu yüzden şunu elde ederiz:
$$
\theta(2n) - \theta(n) \leq \log N < n \log 4 .
$$
1\. madde gereğince $N \leq (2n)^{\pi(2n)}$ olur, yani $\pi(2n) \log 2n \geq \log N \geq n \log 4 - \log 2n$. @sec:cheb-bounds kısmı bunları Chebyshev sınırlarına dönüştürür.

::: check chk:cheb-central
1. $\binom{20}{10} = 184\,756$ sayısını asal çarpanlarına ayırın ve @prop:cheb-central-primes önermesinin her maddesini kontrol edin.
2. $\binom{2n}{n}$ sayısı her $n \geq 1$ için neden çifttir?
3. $p \leq 100$ olan hangi asallar $\binom{100}{50}$ sayısını birden fazla kez böler?
:::
