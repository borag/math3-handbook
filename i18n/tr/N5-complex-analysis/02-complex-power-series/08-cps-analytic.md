---
title: Analitik fonksiyonlar
source: content/N5-complex-analysis/02-complex-power-series/08-cps-analytic.md
source_hash: "958e8534"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, bir noktanın yakınında bir kuvvet serisinin toplamı olan gerçek bir fonksiyona o noktada [[analytic-function|analitik]] demişti (@def:analytic-at). Aynı tanım karmaşık değişken için de verilirse, bu cildin geri kalanında incelenen fonksiyon sınıfı ortaya çıkar.

::: definition def:cps-analytic (Analitik fonksiyonlar)
$U \subseteq \mathbb{C}$ açık olsun. Bir $r > 0$ sayısı ve $a_n$ karmaşık sayıları için aşağıdaki eşitlik sağlanıyorsa $f : U \to \mathbb{C}$ fonksiyonuna $c \in U$ noktasında **analitik** denir:
$$ f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n \qquad \text{şu değerler için: } |z - c| < r . $$
$U$'nun her noktasında analitik olan $f$'ye $U$ üzerinde **karmaşık değişkenli analitik fonksiyon** (analytic function of a complex variable) denir.
:::

::: lean def:cps-analytic
:::

@prop:cps-coefficients gereğince $c$ noktasındaki katsayılar $a_n = f^{(n)}(c)/n!$ olur. Yani her noktadaki seri, $f$'nin o noktadaki Taylor serisidir.

## Merkezi kaydırmak

Sonraki teoremin ispatında her $(z - c)^n$ kuvveti yeni merkez etrafında açılır ve terimler başka bir sırayla toplanır.

::: lemma lem:cps-double-series (Çift seri)
$n, k \ge 0$ için $u_{n,k}$ karmaşık sayılar olsun ve $\sum_n \sum_k |u_{n,k}| < \infty$ olsun. O zaman aşağıdaki bütün iç toplamlar mutlak yakınsar ve
$$ \sum_{n=0}^{\infty} \sum_{k=0}^{\infty} u_{n,k} = \sum_{k=0}^{\infty} \sum_{n=0}^{\infty} u_{n,k} . $$
:::

::: proof
$|u_{n,k}| \ge 0$ terimleri için her yinelemeli toplam, sonlu $F$ kümeleri üzerindeki $\sum_{(n,k) \in F} |u_{n,k}|$ sonlu toplamlarının $S$ supremumuna eşittir. $A$ ve $B$ sol ve sağ taraf olsun, $\varepsilon > 0$ alalım. $\sum_{F} |u_{n,k}| > S - \varepsilon$ olacak biçimde sonlu bir $F$ kümesi seçelim. O zaman $A - \sum_F u_{n,k}$, $F$ dışındaki terimlerin yinelemeli toplamıdır. Bu yüzden modülü en çok $S - \sum_F |u_{n,k}| < \varepsilon$ olur. Aynısı $B$ için de geçerlidir, dolayısıyla $|A - B| < 2\varepsilon$ ve $A = B$ bulunur.
:::

::: lean lem:cps-double-series
:::

::: theorem thm:cps-recentering (Kuvvet serisi kendi diskinde analitiktir)
$f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n$ serisinin yarıçapı $R > 0$ olsun ve $|b - c| = r < R$ olsun. O zaman
$$ f(z) = \sum_{k=0}^{\infty} b_k (z - b)^k \quad \text{şu durumda: } |z - b| < R - r , \qquad b_k = \sum_{n=k}^{\infty} \binom{n}{k} a_n (b - c)^{n-k} = \frac{f^{(k)}(b)}{k!} . $$ {#eq:cps-recentering}
Yani $f$, yakınsaklık diskinde analitiktir.
:::

::: proof
$|z - b| = s < R - r$ olsun. Binom formülü şunu verir:
$$ a_n (z - c)^n = a_n \big( (z - b) + (b - c) \big)^n = \sum_{k=0}^{n} \binom{n}{k} a_n (b - c)^{n-k} (z - b)^k . $$
$k \le n$ için $u_{n,k} = \binom{n}{k} a_n (b - c)^{n-k} (z - b)^k$, $k > n$ için $u_{n,k} = 0$ yazalım. O zaman
$$ \sum_n \sum_k |u_{n,k}| = \sum_n |a_n| (r + s)^n < \infty , $$
çünkü $r + s < R$ ve seri kendi diskinin içinde mutlak yakınsar (@thm:cps-cauchy-hadamard). @lem:cps-double-series ile önce $n$ üzerinden toplayabiliriz. Bu, $f(z) = \sum_k b_k (z - b)^k$ sonucunu verir. $b_k$ için seri, çift serinin bir parçası olarak mutlak yakınsar. Yeni serinin yarıçapı en az $R - r$ olduğundan @prop:cps-coefficients, $b_k = f^{(k)}(b)/k!$ sonucunu verir.
:::

::: lean thm:cps-recentering
:::

$b$ etrafındaki gerçek yarıçap $R - r$'den büyük olabilir. @fig:cps-recentering, $c = 0$, $R = 1$ ve $b = -1/2$ ile $f(z) = 1/(1 - z)$ durumunu gösteriyor. Burada
$$ \frac{1}{1 - z} = \frac{1}{\frac32 - (z + \frac12)} = \sum_{k=0}^{\infty} \left( \frac23 \right)^{k+1} \left( z + \frac12 \right)^k , $$
yarıçap $3/2$'dir. Teorem ise yalnızca $1/2$ vaat eder.

::: figure fig:cps-recentering {fig=n5-cps-recentering width=0.65}
$\sum z^n = 1/(1 - z)$ serisinin $|z| < 1$ yakınsaklık diski, @thm:cps-recentering teoreminin $b = -\frac12$ etrafında vaat ettiği $|z + \frac12| < \frac12$ diski ve $b$ etrafındaki serinin gerçek diski $|z + \frac12| < \frac32$. Birim çember ve büyük çember $1$ kutbundan geçer, küçük çember ise birim çembere $-1$ noktasında değer.
:::

## Toplamlar, çarpımlar ve bölümler

::: proposition prop:cps-analytic-operations (Analitik fonksiyonlar üzerinde işlemler)
$f$ ve $g$, $c$ noktasında analitik olsun. O zaman $f + g$ ve $f g$, $c$ noktasında analitiktir. $g(c) \ne 0$ ise $1/g$ ve $f/g$ de $c$ noktasında analitiktir.
:::

::: proof
$f$ ve $g$ için ortak bir $|z - c| < r$ diskinde seriler alalım. Bu serilerin toplamı $f + g$ için bir seridir ve Cauchy çarpımları $f g$ için bir seridir (@thm:cauchy-product).

Bölüm için $g(z) = \sum b_n (z - c)^n$ ve $b_0 = g(c) \ne 0$ olsun. $g = b_0 (1 - u)$, $u(z) = -\sum_{n \ge 1} (b_n / b_0) (z - c)^n$ yazalım. $v(t) = \sum_{n \ge 1} |b_n / b_0| t^n$ olsun ve $v(\rho) < 1$ olacak biçimde $\rho > 0$ seçelim. $|z - c| < \rho$ için $|u(z)| < 1$ olur ve
$$ \frac{1}{g(z)} = \frac{1}{b_0} \sum_{m=0}^{\infty} u(z)^m . $$
Her $u^m$, katsayılarının modülleri en çok $v^m$'nin katsayılarının modülleri kadar olan bir kuvvet serisidir. $\sum_m v(|z - c|)^m < \infty$ olduğundan @lem:cps-double-series, $z - c$ kuvvetlerini toplamamıza izin verir. Bu, $1/g$ için bir kuvvet serisi verir. Sonra $f/g = f \cdot (1/g)$ olur.
:::

::: lean prop:cps-analytic-operations
:::

Dolayısıyla rasyonel fonksiyonlar paydanın $0$ olmadığı yerlerde analitiktir. $e^z$, $\sin z$ ve $\cos z$ ise @thm:cps-recentering ile $\mathbb{C}$ üzerinde analitiktir.

::: example ex:cps-log-analytic (Esas logaritma analitiktir)
$c$, yarıklı düzlem $\mathbb{C}^-$ içinde olsun. $|z - c| < |c|$ için şunu yazalım:
$$ F(z) = \operatorname{Log} c + \sum_{n=1}^{\infty} \frac{(-1)^{n-1}}{n c^n} (z - c)^n . $$
@thm:cps-holomorphic ve geometrik seri ile $F'(z) = 1/z$ olur. $D$, $c$ merkezli ve yarıçapı $c$'den $(-\infty, 0]$ kesimine olan uzaklığa eşit disk olsun. $D$ dışbükeydir ve $\mathbb{C}^-$ içinde yer alır. $D$ üzerinde $F - \operatorname{Log}$ fonksiyonunun türevi $0$'dır ve $c$ noktasında sıfırdır. Bu yüzden $D$ üzerinde $F = \operatorname{Log}$ olur (@thm:hol-zero-derivative). Yani $\operatorname{Log}$, yarıklı düzlemde analitiktir.
:::

::: corollary cor:cps-analytic-holomorphic (Analitik fonksiyonlar holomorftur)
Bir $U$ açık kümesi üzerinde analitik olan fonksiyon $U$ üzerinde holomorftur ve bütün türevleri $U$ üzerinde analitiktir. Her $c \in U$ noktasında kuvvet serisi, Taylor serisi $\sum_n f^{(n)}(c) (z - c)^n / n!$ olur.
:::

::: proof
@thm:cps-holomorphic ile $f$, her $c \in U$ noktasında karmaşık türevlenebilirdir ve $f'$, $c$ yakınında türev serisidir; bu da yine $c$ etrafında bir kuvvet serisidir. Tümevarım ve @prop:cps-coefficients gerisini verir.
:::

::: lean cor:cps-analytic-holomorphic
:::

Bölüm 4 bunun karşıtını ispatlar. Gerçek sayı doğrusunda karşıtı geçersizdir (@pit:cps-real-series).

::: check chk:cps-analytic
1. $1/(1 - z)$ fonksiyonunu $b = i$ etrafında açın ve yeni serinin yarıçapını bulun.
2. @eq:cps-recentering ile $e^z$ fonksiyonunun $b$ noktası etrafındaki serisini bulun.
3. $1/(1 + z^2)$, $\mathbb{C} \setminus \{i, -i\}$ üzerinde analitik midir? Neden?
:::
