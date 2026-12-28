---
title: Seriler ve kısmi toplamları
source: content/N1-calculus/04-series/01-series-partial-sums.md
source_hash: "85d4e1f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1 metre ötedeki bir duvara doğru yürüyün. Önce uzaklığın yarısını, sonra geriye kalanın yarısını, sonra onun da yarısını yürüyün. $n$ adımdan sonra
$$ s_n = \frac12 + \frac14 + \dots + \frac1{2^n} = 1 - \frac1{2^n} $$
metre yürümüş olursunuz, çünkü geriye kalan kısım $1/2^n$'dir. @fig:ser-geometric-squares içindeki resim aynı toplamı bir birim karenin parçaları olarak gösteriyor: her parça, kalanın yarısıdır. $s_1, s_2, s_3, s_4$ sayıları $0.5$, $0.75$, $0.875$ ve $0.9375$'tir. Hiçbir zaman 1'e ulaşmazlar ama 1'e istediğimiz kadar yaklaşırlar, yani $s_n \to 1$. $\tfrac12 + \tfrac14 + \tfrac18 + \dots$ sonsuz toplamının 1'e eşit olduğunu söylemek doğaldır.

::: figure fig:ser-geometric-squares {fig=n1-geometric-squares width=0.5}
Alanları $\tfrac12, \tfrac14, \tfrac18, \dots$ olan parçalara kesilmiş birim kare: her parça, kalanın yarısıdır. $n$ parçadan sonra kalan kısmın alanı $1/2^n$'dir, bu yüzden alanların toplamı 1'dir.
:::

Genel düşünce aynıdır. Sonsuz sayıda sayıyı toplayamayız ama her $n$ için ilk $n$ tanesini toplayabiliriz. Sonra bu sonlu toplamların bir limiti olup olmadığını sorarız.

::: definition def:series (Seri)
$(a_n)_{n \ge 1}$ gerçek sayılardan oluşan bir dizi olsun. Terimleri $a_n$ olan **seri** (series), bu dizi ile kısmi toplamlarının dizisinden (@def:partial-sum) oluşan ikilidir. Bunu şöyle yazarız:
$$ \sum_{n=1}^{\infty} a_n \quad\text{ya da}\quad a_1 + a_2 + a_3 + \cdots . $$
:::

::: lean def:series
:::

::: definition def:partial-sum (Kısmi toplam)
$\sum_{n=1}^\infty a_n$ serisinin $n$'inci **kısmi toplam**ı (partial sum), şu sonlu toplamdır:
$$ s_n = a_1 + a_2 + \dots + a_n = \sum_{k=1}^{n} a_k . $$
:::

::: lean def:partial-sum
:::

::: definition def:series-converges (Yakınsak seri, toplam)
$\sum_{n=1}^\infty a_n$ serisinin kısmi toplamlar dizisi $(s_n)$ yakınsıyorsa seriye **yakınsak seri** (convergent series) denir ya da serinin yakınsadığı söylenir. $L = \lim_{n \to \infty} s_n$ limiti serinin toplamıdır ve $\sum_{n=1}^\infty a_n = L$ yazarız. Yakınsamayan bir seri ıraksar. $s_n \to \infty$ ise serinin sonsuza ıraksadığını söyleriz ve $\sum_{n=1}^\infty a_n = \infty$ yazarız.
:::

::: lean def:series-converges
:::

Demek ki bir seri, başka bir biçimde yazılmış bir dizidir. Terimler, toplama yoluyla kısmi toplamları verir: $s_n = s_{n-1} + a_n$. Kısmi toplamlar da çıkarma yoluyla terimleri geri verir: $a_n = s_n - s_{n-1}$ (burada $s_0 = 0$). Seriler hakkındaki her önerme, $(s_n)$ dizisi hakkında bir önermedir ve @def:sequence-limit onun limitinin ne anlama geldiğini söyler: her $\varepsilon > 0$ için öyle bir $N$ vardır ki, her $n \ge N$ için $|s_n - L| < \varepsilon$ olur.

$\sum_{n=1}^\infty a_n$ simgesinin iki işi vardır. Seri yakınsasın ya da yakınsamasın, seriyi adlandırır. Bir toplam varsa o toplamı da adlandırır. Hangisinin kastedildiğini bağlam her zaman gösterir. Bir seri $n = 0$'dan ya da başka bir indisten de başlayabilir, örneğin $\sum_{n=0}^\infty r^n$. O zaman $s_n$, $n$ indisine kadar olan terimlerin toplamıdır.

## Geometrik seri

Duvara yürüyüş, sonraki her bölümde karşımıza çıkan bir ailenin örneğidir. $r$ gerçek sayısı için, oranı $r$ olan **geometrik seri** (geometric series) şudur:
$$ \sum_{n=0}^{\infty} r^n = 1 + r + r^2 + r^3 + \cdots . $$

::: proposition prop:ser-geometric (Geometrik seri)
$r$ bir gerçek sayı olsun. $|r| < 1$ ise geometrik seri yakınsar ve
$$ \sum_{n=0}^{\infty} r^n = \frac{1}{1 - r} . $$ {#eq:ser-geometric}
$|r| \ge 1$ ise geometrik seri ıraksar.
:::

::: proof
$r \neq 1$ için $s_n = 1 + r + \dots + r^n$ kısmi toplamını $1 - r$ ile çarpın. İlk ve son terim dışında bütün terimler ikişer ikişer sadeleşir:
$$ (1 - r)s_n = (1 + r + \dots + r^n) - (r + r^2 + \dots + r^{n+1}) = 1 - r^{n+1} . $$
Böylece $s_n = (1 - r^{n+1})/(1 - r)$ olur. $|r| < 1$ ise @prop:geometric-sequence-limit gereğince $r^{n+1} \to 0$ olur ve limit kuralları (@thm:limit-algebra) $s_n \to 1/(1 - r)$ sonucunu verir.

$|r| \ge 1$ ise her $n$ için $|r^n| = |r|^n \ge 1$ olur, bu yüzden terimler 0'a yakınsamaz. Bir sonraki kısımda @prop:ser-terms-to-zero ile gösterileceği gibi, terimleri 0'a yakınsamayan bir seri ıraksar. ($r = 1$ için bunu doğrudan da görebiliriz: $s_n = n + 1 \to \infty$.)
:::

::: lean prop:ser-geometric
:::

Duvara yürüyüş, ilk terimi olmayan $r = \tfrac12$ durumudur: $\sum_{n=1}^\infty (1/2)^n = 1/(1 - \tfrac12) - 1 = 1$. İki örnek daha formülün nasıl işlediğini gösteriyor.

::: example ex:ser-decimal (Devirli bir ondalık gösterim)
$0.\overline{36} = 0.363636\ldots$ ondalık gösterimi, $\tfrac{36}{100} + \tfrac{36}{100^2} + \tfrac{36}{100^3} + \cdots$ serisi demektir. Bu, $r = \tfrac1{100}$ olan geometrik serinin $\tfrac{36}{100}$ katıdır, bu yüzden toplamı şudur:
$$ \frac{36}{100} \cdot \frac{1}{1 - \frac{1}{100}} = \frac{36}{99} = \frac{4}{11} . $$
Aynı biçimde $0.999\ldots = \tfrac{9}{10} \cdot \tfrac{1}{1 - 1/10} = 1$ bulunur. $0.999\ldots$ ve $1.000\ldots$ ondalık gösterimleri aynı gerçek sayıyı gösterir.
:::

::: example ex:ser-telescoping (Teleskopik bir seri)
$\sum_{n=1}^\infty \frac{1}{n(n + 1)}$ serisinin terimleri $\frac{1}{n(n+1)} = \frac1n - \frac1{n+1}$ biçiminde ayrışır. Kısmi toplamda her $-\tfrac1{k+1}$ terimi, sonraki $+\tfrac1{k+1}$ terimini sadeleştirir:
$$ s_n = \Bigl(1 - \frac12\Bigr) + \Bigl(\frac12 - \frac13\Bigr) + \dots + \Bigl(\frac1n - \frac1{n+1}\Bigr) = 1 - \frac{1}{n + 1} . $$
Böylece $s_n \to 1$ ve $\sum_{n=1}^\infty \frac{1}{n(n+1)} = 1$ olur. Kısmi toplamları böyle kısalıp çöken bir seriye teleskopik seri denir. Bu, toplamını elle hesaplayabildiğimiz az sayıdaki seri türünden biridir.
:::

::: example ex:ser-grandi (Kısmi toplamları sınırlı olduğu hâlde ıraksayan bir seri)
$1 - 1 + 1 - 1 + \cdots$ serisinin kısmi toplamları $1, 0, 1, 0, \dots$ olur. Bunlar 0 ile 1 arasında kalır ama limitleri yoktur, bu yüzden seri ıraksar. Terimleri $(1 - 1) + (1 - 1) + \cdots$ biçiminde ikişer ikişer gruplarsak 0, $1 + (-1 + 1) + \cdots$ biçiminde gruplarsak 1 buluruz. İki gruplama da kısmi toplamları başka olan yeni serilerdir, bu yüzden asıl seri hakkında bir şey söylemezler.
:::

## Yakınsak seriler için kurallar

Yakınsak iki seri terim terim toplanabilir ve yakınsak bir seri bir sabitle çarpılabilir. İki kural da dizilere ait aynı kurallardan gelir.

::: proposition prop:ser-linear (Serilerin toplamı ve katları)
$\sum a_n = A$ ve $\sum b_n = B$ yakınsak seriler, $c$ da bir gerçek sayı olsun. O zaman $\sum (a_n + b_n)$ ve $\sum c\,a_n$ yakınsar ve
$$ \sum_{n=1}^\infty (a_n + b_n) = A + B, \qquad \sum_{n=1}^\infty c\,a_n = cA . $$
:::

::: proof
$\sum (a_n + b_n)$ serisinin kısmi toplamları $\sum_{k=1}^n (a_k + b_k) = \sum_{k=1}^n a_k + \sum_{k=1}^n b_k$ olur, yani iki serinin kısmi toplamlarının toplamıdır. @thm:limit-algebra gereğince bunlar $A + B$'ye yakınsar. $\sum c\,a_n$ serisinin kısmi toplamları $\sum a_n$ serisinin kısmi toplamlarının $c$ katıdır ve $cA$'ya yakınsar.
:::

::: lean prop:ser-linear
:::

Bir serinin ilk terimleri toplamını değiştirir ama yakınsaklığını değiştirmez. Bu sayede sonraki testlerde “terimler $n \ge N$ için şunu sağlıyor” diyebiliriz.

::: proposition prop:ser-tail (Bir seri ve kuyrukları)
$N \ge 1$ olsun. $\sum_{n=1}^\infty a_n$ serisi, ancak ve ancak $\sum_{n=N+1}^\infty a_n$ kuyruğu yakınsıyorsa yakınsar ve bu durumda
$$ \sum_{n=1}^\infty a_n = (a_1 + \dots + a_N) + \sum_{n=N+1}^\infty a_n . $$
Özel olarak, yakınsak bir serinin $\sum_{n=N+1}^\infty a_n$ kuyrukları, $N \to \infty$ iken 0'a yakınsar.
:::

::: proof
$n > N$ için kuyruğun $t_n = a_{N+1} + \dots + a_n$ kısmi toplamı $s_n - s_N$'dir ve $s_N$ sabit bir sayıdır. Bu yüzden $(t_n)$, ancak ve ancak $(s_n)$ yakınsıyorsa yakınsar ve $\lim t_n = \lim s_n - s_N$ olur. Toplam $L$ ise $N$'den sonraki kuyruğun toplamı $L - s_N$'dir ve bu, $L - L = 0$'a yakınsar.
:::

::: lean prop:ser-tail
:::

::: pitfall pit:ser-sequence-or-series
Bir seri ile terimlerinin dizisi farklı şeylerdir. $1/n$ dizisi 0'a yakınsar. $\sum 1/n$ serisi ise sonraki kısımda gösterileceği gibi ıraksar. $1, -1, 1, -1, \dots$ dizisi ıraksar, seri de ıraksar. “Yakınsar” sözünü okuduğunuzda, bunun $a_n$ terimleri için mi yoksa $s_n$ kısmi toplamları için mi söylendiğine bakın.
:::

::: check chk:ser-partial-sums
1. $\sum_{n=1}^\infty (-\tfrac13)^n$ serisinin ilk dört kısmi toplamını ve toplamını bulun.
2. $0.\overline{7}$ ve $0.1\overline{2} = 0.1222\ldots$ sayılarını bir geometrik seriyle kesir olarak yazın.
3. Bir serinin kısmi toplamları $s_n = 3 - 2/n$'dir. $a_1$'i, $n \ge 2$ için $a_n$ genel terimini ve toplamı bulun.
:::
