---
title: Cauchy dizileri
source: content/N1-calculus/03-completeness/04-cpl-cauchy.md
source_hash: "e943144d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a_n \to L$ olduğunu tanımdan ispatlamak için $L$ sayısına ihtiyacınız vardır. Çoğu zaman bu sayı elinizde değildir. $\sum 1/k^2$ serisinin kısmi toplamları yakınsar, ama limiti olan $\pi^2/6$, insanlar bunların yakınsadığını bildikten bir yüzyıl sonra bulundu. Cauchy'nin fikri, terimleri bir limitle değil, birbirleriyle sınamaktır: yakınsak bir dizinin terimleri birbirine yaklaşır.

::: definition def:cauchy-sequence (Cauchy dizisi)
Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $N$ varsa, $(a_n)$ dizisine **Cauchy dizisi** (Cauchy sequence) denir:
$$ \lvert a_m - a_n \rvert < \varepsilon \quad \text{şu değerlerin her biri için: } m, n \ge N . $$
:::

::: lean def:cauchy-sequence
:::

Sözle söylersek: bir indisten itibaren herhangi iki terim birbirine $\varepsilon$'dan daha yakındır. Tanım bir limitten söz etmez. Yalnızca terimlerden söz eder, bu yüzden elinizdeki diziden kontrol edebilirsiniz. @fig:cpl-cauchy-tail, alterne harmonik serinin $s_n = 1 - \tfrac12 + \tfrac13 - \dots \pm \tfrac1n$ kısmi toplamları için bu koşulu gösteriyor.

::: figure fig:cpl-cauchy-tail {fig=n1-cauchy-tail width=1}
$1 - \tfrac12 + \tfrac13 - \tfrac14 + \dots$ serisinin $n = 1, \dots, 30$ için $s_n$ kısmi toplamları. $\varepsilon = 1/10$ ve $N = 10$ ile, $s_{10} \approx 0.6456$'dan itibaren bütün terimler $s_{10}$ ile $s_{11} \approx 0.7365$ arasında, yüksekliği $1/11 < \varepsilon$ olan bir bantta kalır. Yani kuyruğun herhangi iki terimi birbirinden $\varepsilon$'dan az farklıdır ve resim bunu göstermek için bir limite ihtiyaç duymaz.
:::

Resimdeki toplamlar $\tfrac1{11}, \tfrac1{12}, \tfrac1{13}, \dots$ adımlarıyla inip çıkar ve her adım bir öncekinin bir kısmını geri alır. Bu, $s_{10}$'dan itibaren kuyruğu bandın içinde tutar. Bölüm 4, bunu terimleri azalan bütün alterne seriler için ispatlar.

## Cauchy dizileri ve yakınsak diziler

::: proposition prop:cpl-convergent-cauchy (Yakınsak diziler Cauchy dizisidir)
Her yakınsak dizi bir Cauchy dizisidir.
:::

::: proof
$a_n \to L$ olsun ve $\varepsilon > 0$ verilsin. Her $n \ge N$ için $\lvert a_n - L \rvert < \varepsilon/2$ olacak şekilde bir $N$ alın. $m, n \ge N$ için üçgen eşitsizliği (@thm:reals-triangle) şunu verir:
$$ \lvert a_m - a_n \rvert \le \lvert a_m - L \rvert + \lvert L - a_n \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
:::

::: lean prop:cpl-convergent-cauchy
:::

::: proposition prop:cpl-cauchy-bounded (Cauchy dizileri sınırlıdır)
Her Cauchy dizisi sınırlıdır.
:::

::: proof
Tanımda $\varepsilon = 1$ alın. Her $n \ge N$ için $\lvert a_n - a_N \rvert < 1$ olacak şekilde bir $N$ vardır, dolayısıyla bu $n$ değerleri için $\lvert a_n \rvert < \lvert a_N \rvert + 1$ olur. O zaman her $n$ için $\lvert a_n \rvert \le \max\{ \lvert a_1 \rvert, \dots, \lvert a_{N-1} \rvert, \lvert a_N \rvert + 1 \}$ olur.
:::

::: lean prop:cpl-cauchy-bounded
:::

@prop:cpl-convergent-cauchy önermesinin karşıtı bu kısmın ana sonucudur. Bu sonuç tamlığı gerektirir.

::: theorem thm:cauchy-criterion (Cauchy ölçütü)
Bir gerçek sayı dizisi ancak ve ancak bir Cauchy dizisiyse yakınsar.
:::

::: proof
Bir yönü @prop:cpl-convergent-cauchy verir. Diğer yön için $(a_n)$ bir Cauchy dizisi olsun. Dizi @prop:cpl-cauchy-bounded gereğince sınırlıdır, dolayısıyla @thm:bolzano-weierstrass gereğince bir $x$ için $a_{n_k} \to x$ olan bir alt dizisi vardır. Dizinin tamamının $x$'e yakınsadığını göstereceğiz.

$\varepsilon > 0$ olsun. Her $m, n \ge N$ için $\lvert a_m - a_n \rvert < \varepsilon/2$ olacak şekilde bir $N$ alın ve her $k \ge K$ için $\lvert a_{n_k} - x \rvert < \varepsilon/2$ olacak şekilde bir $K$ alın. $k \ge \max\{K, N\}$ olan bir $k$ seçin. O zaman @eq:cpl-nk-ge-k gereğince $n_k \ge k \ge N$ olur. Her $n \ge N$ için şu sağlanır:
$$ \lvert a_n - x \rvert \le \lvert a_n - a_{n_k} \rvert + \lvert a_{n_k} - x \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
:::

::: lean thm:cauchy-criterion
:::

İspat, sık sık geri dönen bir örüntüyü gösterir: yakınsak bir alt dizisi olan bir Cauchy dizisi yakınsar, hem de alt diziyle aynı limite. Dizinin terimleri alt dizinin terimlerine yakındır, bunlar da $x$'e yakındır.

## Ölçütü kullanmak

::: example ex:cpl-squares-cauchy (1/k² toplamları bir Cauchy dizisi oluşturur)
$s_n = \sum_{k=1}^{n} 1/k^2$ olsun. $k \ge 2$ için $1/k^2 < 1/(k(k-1)) = 1/(k-1) - 1/k$ olur. Dolayısıyla $m > n$ için toplam teleskopik olarak sadeleşir:
$$ 0 < s_m - s_n = \sum_{k=n+1}^{m} \frac{1}{k^2} < \sum_{k=n+1}^{m} \Bigl( \frac{1}{k-1} - \frac{1}{k} \Bigr) = \frac{1}{n} - \frac{1}{m} < \frac{1}{n} . $$
$\varepsilon > 0$ verilsin ve $N > 1/\varepsilon$ alın. O zaman $m > n \ge N$ için $\lvert s_m - s_n \rvert < 1/N < \varepsilon$ olur. Yani $(s_n)$ bir Cauchy dizisidir ve @thm:cauchy-criterion gereğince yakınsar. İspat, limiti bilmeden onu $s_n$ ile $1/n$ hata payıyla belirler.
:::

::: example ex:cpl-harmonic-not-cauchy (Harmonik toplamlar Cauchy dizisi değildir)
$h_n = 1 + \tfrac12 + \dots + \tfrac1n$ olsun. $h_{2n} - h_n$ toplamında $n$ terim vardır ve her biri en az $1/(2n)$'dir, dolayısıyla şu sağlanır:
$$ h_{2n} - h_n = \frac{1}{n+1} + \frac{1}{n+2} + \dots + \frac{1}{2n} \ge n \cdot \frac{1}{2n} = \frac12 . $$
$\varepsilon = \tfrac12$ için hiçbir $N$ işe yaramaz, çünkü $m = 2N$ ve $n = N$ için $\lvert h_m - h_n \rvert \ge \tfrac12$ olur. Yani $(h_n)$ bir Cauchy dizisi değildir ve ıraksar. Dizi artandır, dolayısıyla @cor:cpl-monotone-infinity gereğince sonsuza ıraksar.
:::

::: pitfall pit:cpl-steps-to-zero (Küçük adımlar yetmez)
Tanım, yalnızca komşuları değil, bütün $m, n \ge N$ çiftlerini karşılaştırır. @ex:cpl-harmonic-not-cauchy örneğinde $h_{n+1} - h_n = 1/(n+1)$ adımları 0'a yakınsar, ama dizi ıraksar. Aynısı $a_n = \sqrt{n}$ için de olur: burada $a_{n+1} - a_n = 1/(\sqrt{n+1} + \sqrt{n}) \to 0$ olur.
:::

Adımlar hızla küçülüyorsa küçük adımlar yeter. Sıradaki test, bir özyinelemeyle verilen birçok diziyi kapsar.

::: proposition prop:cpl-geometric-steps (Geometrik adımlar bir Cauchy dizisi verir)
$C \ge 0$ ve $0 \le r < 1$ olsun ve her $n$ için $\lvert a_{n+1} - a_n \rvert \le C r^n$ olsun. O zaman $(a_n)$ bir Cauchy dizisidir. $L$ limiti için $\lvert a_n - L \rvert \le C r^n / (1 - r)$ olur.
:::

::: proof
$m > n$ için üçgen eşitsizliği ve geometrik dizinin toplamı şunu verir:
$$ \lvert a_m - a_n \rvert \le \sum_{k=n}^{m-1} \lvert a_{k+1} - a_k \rvert \le C (r^n + r^{n+1} + \dots + r^{m-1}) < \frac{C r^n}{1 - r} . $$
$r^n \to 0$ olduğundan (@prop:geometric-sequence-limit), uygun bir $N$ ile her $n \ge N$ için sağ taraf $\varepsilon$'dan küçüktür. $L$ için sınırı elde etmek üzere $\lvert a_m - a_n \rvert \le C r^n / (1 - r)$ eşitsizliğinde @prop:limit-preserves-le ile $m \to \infty$ alın.
:::

::: lean prop:cpl-geometric-steps
:::

## Ölçüt rasyonel sayılarda geçersizdir

Cauchy dizisi tanımı $\mathbb{Q}$ içinde de anlamlıdır, çünkü yalnızca farkları ve mutlak değerleri kullanır. @sec:cpl-monotone kısmındaki Heron dizisi $2, \tfrac32, \tfrac{17}{12}, \tfrac{577}{408}, \dots$ rasyonel sayılardan oluşan bir dizidir. $\mathbb{R}$ içinde yakınsar, dolayısıyla @prop:cpl-convergent-cauchy gereğince bir Cauchy dizisidir. Ama limiti $\sqrt{2}$ rasyonel değildir, bu yüzden $\mathbb{Q}$ içinde yakınsamayan bir Cauchy dizisidir. Cauchy ölçütü, tamlığın bir başka biçimidir. @exr:cpl-cauchy-implies-complete, Arşimet özelliğiyle birlikte bunun tamlık aksiyomunu gerektirdiğini gösterir.

Bu fikir Bölüm 1'de, @sec:constructions-of-r kısmında karşımıza çıktı: Cantor ve Méray, $\mathbb{R}$'yi rasyonel sayıların Cauchy dizilerinden kurdular ve orada tamlık, yeni sayıların her Cauchy dizisinin bir limiti olduğunu söyleyen teorem hâline gelir. Aynı fikir, uzaklığı olan başka uzayları da tamamlar ve sonraki ciltler bunu kullanır.

::: check chk:cpl-cauchy
1. $(a_n)$ dizisinin Cauchy dizisi olmamasının ne anlama geldiğini açıkça yazın.
2. $a_n = 1/n$ için, her $m, n \ge N$ olduğunda $\lvert a_m - a_n \rvert < 0.01$ olacak şekilde bir $N$ bulun.
3. $a_1 = 0$ ve $a_{n+1} = a_n + (-1)^n / 3^n$ olsun. @prop:cpl-geometric-steps yardımıyla $(a_n)$ dizisinin yakınsadığını gösterin ve $\lvert a_5 - L \rvert$ için bir sınır bulun.
:::
