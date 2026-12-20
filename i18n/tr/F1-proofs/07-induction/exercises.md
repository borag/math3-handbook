---
title: Alıştırmalar
source: content/F1-proofs/07-induction/exercises.md
source_hash: "3cda1791"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ind-closed-sums {level=1}
Her formülü her $n \geq 1$ için tümevarımla ispatlayın. Önce $n = 1, 2, 3$ için kontrol edin.

1. $1^2 + 2^2 + \dots + n^2 = \dfrac{n(n + 1)(2n + 1)}{6}$.
2. $1^3 + 2^3 + \dots + n^3 = \left( \dfrac{n(n + 1)}{2} \right)^2$.
3. $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \dfrac{n(n + 1)(n + 2)}{3}$.
:::

::: exercise exr:ind-telescoping {level=1}
$\sum_{i=1}^{n} \frac{1}{i(i + 1)}$ toplamını $n = 1, 2, 3, 4$ için hesaplayın. Bir formül tahmin edin ve tümevarımla ispatlayın.
:::

::: exercise exr:ind-divisibility {level=1}
Her $n \in \mathbb{N}$ için tümevarımla ispatlayın:

1. 5, $6^n - 1$'i böler;
2. 9, $10^n - 1$'i böler;
3. 6, $n^3 - n$'yi böler. (Tümevarım adımında $(k + 1)^3 - (k + 1)$ ifadesini açın ve $k(k + 1)$'in çift olduğunu kullanın.)
:::

::: exercise exr:ind-compute-notation {level=1}
1. $\sum_{i=1}^{5} (2i - 1)$, $\sum_{i=0}^{4} 2^i$ ve $\prod_{i=1}^{5} 2$ değerlerini hesaplayın.
2. $\prod_{i=2}^{n} \left( 1 - \frac{1}{i} \right)$ çarpımını $n = 2, 3, 4, 5$ için hesaplayın. Bir formül tahmin edin ve $n = 2$'den başlayarak tümevarımla ispatlayın.
3. $7!/5!$ ve $10!/(8! \, 2!)$ değerlerini faktöriyelleri hesaplamadan bulun.
:::

::: exercise exr:ind-pascal-rows {level=1}
1. Pascal üçgeninin 8, 9 ve 10. satırlarını Pascal kuralıyla yazın ve $\binom{10}{4}$ değerini faktöriyel formülüyle kontrol edin.
2. $(2x - 1)^5$ ifadesini @thm:binomial-theorem ile açın.
3. $(1 + x)^{12}$ açılımında $x^3$'ün önündeki sayıyı bulun.
:::

::: exercise exr:ind-two-pow-square {level=2}
1. $n \in \{0, 1, \dots, 6\}$ içinde hangi $n$ değerleri için $2^n > n^2$ olur?
2. Her $n \geq 5$ için $2^n > n^2$ olduğunu ispatlayın. Tümevarım adımında $2k^2 > (k + 1)^2$, yani $k^2 > 2k + 1$ eşitsizliğine ihtiyacınız var. Önce bunu $k \geq 5$ için ispatlayın.
:::

::: exercise exr:ind-bernoulli-more {level=2}
1. Her gerçek $x \geq 0$ ve her $n \in \mathbb{N}$ için $(1 + x)^n \geq 1 + nx + \frac{n(n - 1)}{2} x^2$ olduğunu ispatlayın.
2. @prop:bernoulli-inequality önermesini kullanarak her $n \geq 1$ için $\left(1 - \frac{1}{2n}\right)^n \geq \frac{1}{2}$ olduğunu ispatlayın.
3. Madde 1'i kullanarak her $n$ için $2^n > \frac{n^2}{4}$ olduğunu ispatlayın.
:::

::: exercise exr:ind-power-laws {level=2}
Yalnızca $x^0 = 1$, $x^{k+1} = x^k \cdot x$ özyinelemeli tanımını ve gerçek sayılar için aritmetik kurallarını kullanın.

1. $m$ sabitken $n$ üzerinde tümevarımla, her $m, n \in \mathbb{N}$ için $x^{m+n} = x^m x^n$ olduğunu ispatlayın.
2. $n$ üzerinde tümevarımla $(x^m)^n = x^{mn}$ olduğunu ispatlayın.
3. $(xy)^n = x^n y^n$ olduğunu ispatlayın.
:::

::: exercise exr:ind-sqrt-three {level=2}
$\sqrt{3}$'ün rasyonel olmadığını ispatlamak için @ex:ind-sqrt-two örneğindeki ispatı uyarlayın. $b\sqrt{3} = a \in \mathbb{N}$ olan en küçük $b \geq 1$ sayısını alın ve $b' = a - b$ sayısını kullanın. $0 < b' < b$ ve $b'\sqrt{3} = 3b - a$ olduğunu gösterin. İspat $1 < \sqrt{3} < 2$ eşitsizliğini nerede kullanıyor?
:::

::: exercise exr:ind-hockey-stick {level=2}
$0 \leq k \leq n$ için $\sum_{i=k}^{n} \binom{i}{k} = \binom{n + 1}{k + 1}$ olduğunu, $n = k$'den başlayarak $n$ üzerinde tümevarımla ispatlayın. @fig:pascal-triangle içindeki resimde $k = 2$ ve $n = 6$ için toplamın terimlerini işaretleyin ve “hokey sopası” adının nedenini açıklayın.
:::

::: exercise exr:ind-find-flaw {level=2}
Bütün doğal sayıların eşit olduğunu iddia eden bu ispattaki hatayı bulun. “$P(n)$ şunu söylesin: $\max(a, b) = n$ olan her $a, b \in \mathbb{N}$ için $a = b$ olur. $\max(a, b) = 0$ ise $a = b = 0$'dır. $P(k)$'yi varsayalım ve $\max(a, b) = k + 1$ olsun. O zaman $\max(a - 1, b - 1) = k$ olur, dolayısıyla $P(k)$ ile $a - 1 = b - 1$ ve $a = b$ bulunur.”
:::

::: exercise exr:ind-lean-even-sum {level=2 lean=true}
@sec:induction-in-lean kısmındaki `odd_sum` ispatını kopyalayın ve yalnızca önermesini değiştirerek Lean'de $2 + 4 + \dots + 2n = n(n + 1)$ olduğunu ispatlayın:

```lean
theorem even_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 2) = n * (n + 1) := by
  sorry
```

Tümevarım adımında `ring` hangi hedefi kapatıyor?
:::

::: exercise exr:ind-fib-calls-compute {level=2 compute=true}
@sec:recursive-definitions kısmındaki `FibRec` ve `FibIter` Go fonksiyonlarını kullanın.

1. $n = 0, 1, \dots, 30$ için $F_n$ değerini ve `FibRec` çağrılarının sayısını yazdırın ve @prop:ind-fib-calls önermesini kontrol edin.
2. `FibRec(35)` ve `FibIter(35)` sürelerini ölçün. @prop:fibonacci-bound önermesini ve $F_{n+1} / F_n \approx 1.618$ oranını kullanarak `FibRec(n)` süresinin $n$ ile nasıl büyüyeceğini tahmin edin.
3. @sec:recursive-definitions kısmındaki disk bulmacasının hamlelerini sıralayan özyinelemeli bir Go fonksiyonu yazın ve $n \leq 20$ için $2^n - 1$ hamle yaptığını kontrol edin.
:::

::: exercise exr:ind-tromino-count {level=3}
1. @prop:ind-tromino önermesinin ispatını izleyerek 3. satır ve 6. sütundaki karesi çıkarılmış 8 çarpı 8 tahtayı döşeyin. Döşemeyi çizin.
2. $2^n$ çarpı $2^n$ tahtanın döşemesindeki tromino sayısına $t_n$ deyin. $t_n$ için bir özyineleme yazın ve $t_n = (4^n - 1)/3$ olduğunu tümevarımla ispatlayın.
3. Bir karesi çıkarılmış 6 çarpı 6 tahtanın 35 karesi vardır. İspatın bu tahta için neden işlemediğini ve tahtanın trominolarla neden hiçbir döşemesinin olmadığını açıklayın.
:::

::: exercise exr:ind-stamps-three-five {level=3}
1. 1 ile 15 sent arasındaki hangi tutarlar 3 ve 5 sentlik pullarla ödenebilir?
2. $n \geq 8$ olan her tutarın ödenebileceğini güçlü tümevarımla ispatlayın. Kaç başlangıç adımına ihtiyacınız var ve neden?
3. Sıradan tümevarımla ikinci bir ispat verin: $k$ sent için kullanılan pulları $k + 1$ sent için nasıl değiştireceğinizi gösterin. İki durum kullanın: 5 sentlik bir pul vardır ya da en az üç tane 3 sentlik pul vardır.
:::

::: exercise exr:ind-fibonacci-identities {level=3}
Fibonacci sayıları için ispatlayın:

1. Her $n \in \mathbb{N}$ için $F_1 + F_2 + \dots + F_n = F_{n+2} - 1$.
2. Her $n \geq 1$ için $F_{n+1} F_{n-1} - F_n^2 = (-1)^n$ (Cassini özdeşliği).
3. Her $m \geq 1$ ve $n \in \mathbb{N}$ için $F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$. İspatı $n$ üzerinde tümevarımla yapın.
4. Her $n \geq 1$ için $F_{2n} = F_n (F_{n+1} + F_{n-1})$. Sonra $F_n$'nin $F_{2n}$'i böldüğünü sonuç olarak çıkarın.
:::

::: exercise exr:ind-binet {level=3}
$\varphi = \frac{1 + \sqrt{5}}{2}$ ve $\psi = \frac{1 - \sqrt{5}}{2}$ olsun.

1. $\varphi^2 = \varphi + 1$ ve $\psi^2 = \psi + 1$ olduğunu gösterin.
2. Her $n \in \mathbb{N}$ için $F_n = \dfrac{\varphi^n - \psi^n}{\sqrt{5}}$ olduğunu güçlü tümevarımla ispatlayın.
3. Her $n \geq 1$ için $F_n \geq \varphi^{n-2}$ olduğunu ispatlayın.
:::

::: exercise exr:ind-binary-unique {level=3}
@ex:ind-powers-of-two, her $n \geq 1$ sayısının 2'nin farklı kuvvetlerinin toplamı olduğunu gösterir. Bu toplamın tek olduğunu ispatlayın: $a_1 > \dots > a_r$ ve $b_1 > \dots > b_s$ olmak üzere $2^{a_1} + \dots + 2^{a_r} = 2^{b_1} + \dots + 2^{b_s}$ ise $r = s$ ve her $i$ için $a_i = b_i$ olur. Toplamın değeri üzerinden güçlü tümevarım kullanın ve önce $2^0 + 2^1 + \dots + 2^{m-1} < 2^m$ olduğunu ispatlayın.
:::

::: exercise exr:ind-lean-geometric {level=3 lean=true}
@sec:induction-in-lean kısmında toplamlar `Finset.sum_range_succ` ile ispatlanıyor. @prop:finite-geometric-sum önermesinin $r = 3$ durumunu Lean'de bölme kullanmadan ispatlayın:

```lean
theorem geom_three (n : ℕ) :
    2 * (∑ i ∈ Finset.range n, 3 ^ i) + 1 = 3 ^ n := by
  sorry
```

Tümevarım adımında `Finset.sum_range_succ` ve `pow_succ` ile yeniden yazın, sonra tümevarım hipotezi ile sağdan sola, `← ih` ile yeniden yazın. `ring` hedefi kapatmadan önce bu son yeniden yazımın hedefe ne yaptığını açıklayın.
:::

::: exercise exr:ind-am-gm {level=4 source=cauchy1821}
Aritmetik ve geometrik ortalama eşitsizliği şunu söyler: $x_1, \dots, x_n$ pozitif gerçek sayıları için
$$ \sqrt[n]{x_1 x_2 \cdots x_n} \leq \frac{x_1 + x_2 + \dots + x_n}{n} . $$
Cauchy bunu 1821'de ileri ve geri giden bir tümevarımla ispatladı.

1. $n = 2$ durumunu $(\sqrt{x_1} - \sqrt{x_2})^2 \geq 0$ eşitsizliğinden ispatlayın.
2. İleri: $n$ durumunun $2n$ durumunu verdiğini ispatlayın. $n$ durumunu $x_1, \dots, x_n$ sayılarına ve $x_{n+1}, \dots, x_{2n}$ sayılarına uygulayın, sonra 2 durumunu bu iki ortalamaya uygulayın. Her $m$ için $n = 2^m$ durumunu sonuç olarak çıkarın.
3. Geri: $n \geq 3$ için $n$ durumunun $n - 1$ durumunu verdiğini ispatlayın. $n$ durumunu $x_1, \dots, x_{n-1}$ ve $x_n = A$ sayılarına uygulayın. Burada $A$, $x_1, \dots, x_{n-1}$ sayılarının aritmetik ortalamasıdır.
4. Madde 2 ile madde 3'ün birlikte eşitsizliği neden her $n \geq 1$ için ispatladığını açıklayın.
:::

## Konuşalım

- @fig:dominoes içindeki dominolar tümevarımın bir resmidir. Resim nerede yetersiz kalıyor? Sonsuz bir sırayı ve “hepsi devrilir” sözünün ne demek olduğunu düşünün.
- Sıradan tümevarım, güçlü tümevarım ve iyi sıralama ilkesi aynı şeyleri ispatlar. Hangisini en doğal buluyorsunuz ve bir ispat neden bir biçimde ötekinden daha iyi okunabilir?
- Bir bilgisayar bir formülü $n$'nin ilk bir milyon değeri için kontrol edebilir. Bu neden bir ispat değildir? @sec:natural-numbers kısmındaki $n^2 + n + 41$ polinomunu hatırlayın.
- $F_n$ için özyinelemeli fonksiyon doğrudur ama yavaştır. Doğru bir program yeterli midir? Bir program hakkındaki ispat başka neleri söylemelidir?
