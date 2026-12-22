---
title: Sonsuz çarpımlar
source: content/N5-complex-analysis/11-entire/01-ent-products.md
source_hash: "c37bb0d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsuz sayıda sayının çarpımı, bir seri gibi, sonlu çarpımların limitidir. Bir fark vardır. $0$ limiti, hepsi $0$'dan farklı olan çarpanlardan da gelebilir; $\prod 1/2$ buna örnektir. Böyle bir çarpım sıfırlar hakkında bir şey söylemez, bu yüzden onu yakınsak saymayız.

## Yakınsaklık

::: definition def:ent-infinite-product (Sonsuz çarpım)
$p_1, p_2, \dots$ karmaşık sayılar olsun. Yalnızca sonlu sayıda $p_n$ sıfırsa ve son sıfır çarpanın ötesindeki bir $n_0$ için $\prod_{n = n_0}^{N} p_n$ kısmi çarpımlarının $N \to \infty$ iken bir $Q \ne 0$ limiti varsa, $\prod_{n=1}^{\infty} p_n$ **sonsuz çarpım**ı (infinite product) *yakınsar* denir. Bu durumda çarpımın değeri şudur:
$$ \prod_{n=1}^{\infty} p_n = \lim_{N \to \infty} P_N , \qquad P_N = \prod_{n=1}^{N} p_n , $$
ve bu değer $p_1 \cdots p_{n_0 - 1} Q$'ya eşittir. Aksi durumda çarpım ıraksar.
:::

::: lean def:ent-infinite-product
:::

Yakınsak bir çarpımın değeri, ancak ve ancak çarpanlarından biri $0$ ise $0$'dır. Tanım, $n_0$ seçiminden bağımsızdır. Çarpım yakınsarsa büyük $n$ için $p_n = P_n/P_{n-1} \to Q/Q = 1$ olur. Bu yüzden çarpanları $a_n \to 0$ olmak üzere $p_n = 1 + a_n$ biçiminde yazarız.

En basit iki durumda çarpanlar birbirini götürür. $\prod_{n \ge 1} (1 + \frac{1}{n})$ çarpımında $P_N = \frac{2}{1} \cdot \frac{3}{2} \cdots \frac{N + 1}{N} = N + 1$ olur, dolayısıyla çarpım ıraksar. $\prod_{n \ge 2} (1 - \frac{1}{n^2})$ çarpımının çarpanları $\frac{(n - 1)(n + 1)}{n \cdot n}$'dir ve
$$ \prod_{n=2}^{N} \Big( 1 - \frac{1}{n^2} \Big) = \frac{1 \cdot 3}{2 \cdot 2} \cdot \frac{2 \cdot 4}{3 \cdot 3} \cdots \frac{(N - 1)(N + 1)}{N \cdot N} = \frac{N + 1}{2N} \to \frac{1}{2} . $$
Fark, $a_n$'lerin büyüklüklerindedir: $\sum 1/n$ serisi ıraksar, $\sum 1/n^2$ serisi yakınsar.

Sıradaki kestirim, bir çarpımı $|a_n|$'lerin toplamıyla karşılaştırır. Sonlu sayıda $a_1, \dots, a_N$ sayısı için şu eşitsizlikler geçerlidir:
$$ \Big| \prod_{n=1}^{N} (1 + a_n) - 1 \Big| \le \prod_{n=1}^{N} (1 + |a_n|) - 1 \le e^{\sum_{n=1}^{N} |a_n|} - 1 . $$ {#eq:ent-product-bound}
Birinci eşitsizlik $N = 1$ için geçerlidir. $N$ için geçerliyse $P_{N+1} - 1 = (P_N - 1)(1 + a_{N+1}) + a_{N+1}$ yazın ve üçgen eşitsizliğini uygulayın. İkinci eşitsizlik, $x \ge 0$ için $1 + x \le e^{x}$ eşitsizliğinden çıkar.

::: theorem thm:ent-product-convergence (Mutlak yakınsak çarpımlar)
$\sum_n |a_n| < \infty$ olsun. O zaman $\prod_n (1 + a_n)$ çarpımı yakınsar. Değeri, ancak ve ancak bir $n$ için $a_n = -1$ ise $0$'dır.
:::

::: proof
$\sum_{n \ge n_0} |a_n| \le \frac{1}{2}$ olacak biçimde bir $n_0$ alın. O zaman $n \ge n_0$ için $|a_n| < 1$ olur, dolayısıyla $n_0$'ın ötesindeki hiçbir çarpan $0$ değildir. $Q_N = \prod_{n = n_0}^{N} (1 + a_n)$ olsun. @eq:ent-product-bound gereğince $|Q_N - 1| \le e^{1/2} - 1 < 0.65$ olur, yani $|Q_N| \le 2$ ve $|Q_N| \ge 1 - 0.65 = 0.35$. $M > N \ge n_0$ için
$$ |Q_M - Q_N| = |Q_N| \, \Big| \prod_{n = N + 1}^{M} (1 + a_n) - 1 \Big| \le 2 \big( e^{\sum_{n > N} |a_n|} - 1 \big) . $$
Sağ taraf $N \to \infty$ iken $0$'a yakınsar, dolayısıyla $Q_N$'ler bir Cauchy dizisi oluşturur ve bir $Q$ limitleri vardır. $|Q_N| \ge 0.35$ olduğundan $|Q| \ge 0.35$ olur ve $Q \ne 0$'dır.
:::

::: lean thm:ent-product-convergence
:::

$a_n \ge 0$ için karşıtı da geçerlidir. Çarpımı açın: $\prod_{n \le N} (1 + a_n) \ge 1 + \sum_{n \le N} a_n$. Demek ki $1 + a_n$ çarpanlarının çarpımı, ancak ve ancak $\sum a_n$ yakınsarsa yakınsar. Karmaşık $a_n$ için $\sum a_n$ serisi yakınsarken çarpım ıraksayabilir (@exr:ent-products-converge).

Logaritmalar ikinci bir bakış sağlar. $|a_n| < 1$ ise esas logaritma (@def:cps-principal-log) $1 + a_n = e^{\operatorname{Log}(1 + a_n)}$ verir ve $P_N = \exp \sum_{n \le N} \operatorname{Log}(1 + a_n)$ olur. @prop:cps-log-series gereğince $|a| \le \frac{1}{2}$ için $|\operatorname{Log}(1 + a) - a| \le |a|^2$ olur. Bu yüzden mutlak yakınsak $\sum a_n$ için logaritmalar serisi de mutlak yakınsar.

## Holomorf fonksiyonların çarpımları

::: theorem thm:ent-product-holomorphic (Holomorf fonksiyonların çarpımları)
$U$ açık olsun ve $f_n = 1 + g_n$, $U$ üzerinde holomorf olsun. Her kompakt $K \subseteq U$ için $\sum_n \sup_K |g_n| < \infty$ olduğunu varsayın. O zaman:

1. $F_N = f_1 \cdots f_N$ kısmi çarpımları, $U$ üzerinde yerel düzgün olarak holomorf bir $F$ fonksiyonuna yakınsar.
2. Bir $a \in U$ noktası, ancak ve ancak bir $f_n$'nin sıfırı ise $F$'nin sıfırıdır. Bu noktanın $F$'nin sıfırı olarak mertebesi, $f_n$'lerin sıfırı olarak mertebelerinin toplamıdır ve bu mertebelerden yalnızca sonlu tanesi pozitiftir.
3. $F \ne 0$ olduğu kümede şu eşitlik geçerlidir:
$$ \frac{F'}{F} = \sum_{n=1}^{\infty} \frac{f_n'}{f_n} , $$ {#eq:ent-log-derivative}
ve seri orada yerel düzgün yakınsar.
:::

::: proof
1. $K$ kompakt ve $S = \sum_n \sup_K |g_n|$ olsun. @eq:ent-product-bound gereğince $K$ üzerinde $|F_N| \le e^{S}$ olur ve $M > N$ için şu eşitsizlik geçerlidir:
$$ |F_M - F_N| \le |F_N| \, \Big| \prod_{n = N + 1}^{M} f_n - 1 \Big| \le e^{S} \big( e^{\sum_{n > N} \sup_K |g_n|} - 1 \big) \quad \text{şu küme üzerinde: } K . $$
Demek ki $(F_N)$, $K$ üzerinde düzgün Cauchy'dir. $F$ limiti @thm:cif-weierstrass gereğince holomorftur.

2. $a \in U$ olsun ve $U$ içinde $a$ merkezli kapalı bir $K$ diski alın. $\sum_{n \ge n_0} \sup_K |g_n| \le \frac{1}{2}$ olacak biçimde $n_0$ seçin. @thm:ent-product-convergence ispatı, $Q_N = \prod_{n = n_0}^{N} f_n$ çarpımının $K$ üzerinde $|Q| \ge 0.35$ olan bir $Q$ fonksiyonuna düzgün yakınsadığını gösterir. $K$'nin iç kısmında $F = f_1 \cdots f_{n_0 - 1} \, Q$ olur ve $Q$'nun sıfırı yoktur. Dolayısıyla $F$'nin $a$ yakınındaki sıfırları ilk $n_0 - 1$ çarpanın sıfırlarıdır ve mertebeleri toplanır (@prop:cif-factor).

3. $K$'nin iç kısmında, $f_1, \dots, f_{n_0 - 1}$ çarpanlarının sıfırları dışında şu eşitlikler geçerlidir:
$$ \frac{F'}{F} = \sum_{n < n_0} \frac{f_n'}{f_n} + \frac{Q'}{Q} , \qquad \frac{Q_N'}{Q_N} = \sum_{n = n_0}^{N} \frac{f_n'}{f_n} . $$
@thm:cif-weierstrass gereğince $Q_N' \to Q'$ yerel düzgün yakınsar. $|Q_N| \ge 0.35$ olduğundan $Q_N'/Q_N$ oranları $Q'/Q$'ya yerel düzgün yakınsar.
:::

::: lean thm:ent-product-holomorphic
:::

Çarpımlarla toplamların bu kadar yakın olmasının nedeni @eq:ent-log-derivative formülüdür: logaritmik türev (@def:argp-log-derivative) bir çarpımı bir toplama çevirir. @sec:ent-sine kısmında bu formül sinüs için kullanılıyor.

::: check chk:ent-products
1. $\prod_{n \ge 1} (1 + \frac{1}{n^3})$ yakınsar mı? $\prod_{n \ge 1} (1 - \frac{1}{n + 1})$ yakınsar mı?
2. $\prod_{n \ge 1} (1 + \frac{z}{n^2})$ çarpımının bir tam fonksiyon olduğunu gösterin ve sıfırlarını bulun.
3. $F = \prod_{n \ge 1} (1 - z^2/n^2)$ olsun. $F'/F$'yi bir seri olarak yazın.
:::
