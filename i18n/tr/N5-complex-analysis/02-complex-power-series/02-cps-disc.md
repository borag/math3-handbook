---
title: Yakınsaklık diski
source: content/N5-complex-analysis/02-complex-power-series/02-cps-disc.md
source_hash: "e4c88fb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$c \in \mathbb{C}$ merkezli bir [[power-series]], karmaşık katsayıları $a_n$ ve karmaşık değişkeni $z$ olan şu biçimde bir seridir:
$$ \sum_{n=0}^{\infty} a_n (z - c)^n = a_0 + a_1 (z - c) + a_2 (z - c)^2 + \cdots $$ {#eq:cps-power-series}
N1, gerçek bir kuvvet serisinin yakınsadığı kümeyi bulmuştu: merkez çevresinde, uzunluğu Cauchy ve Hadamard formülüyle verilen bir aralık (@thm:cauchy-hadamard). Düzlemde aralık bir disk olur ve ispat aynıdır.

## Cauchy ve Hadamard teoremi

Hatırlayın: $x_n \ge 0$ olan bir dizinin $\limsup x_n$ değeri, alt dizilerin limitlerinin en büyüğüdür. $\rho = \limsup x_n$ sonluysa, her $q > \rho$ için yeterince büyük bütün $n$ değerlerinde $x_n < q$ olur. Her $q < \rho$ için de sonsuz sayıda $n$ değerinde $x_n > q$ olur (@prop:limsup-characterization).

::: theorem thm:cps-cauchy-hadamard (Cauchy-Hadamard formülü)
$\rho = \limsup_{n \to \infty} |a_n|^{1/n}$ olsun ve $R = 1/\rho$ olsun; burada $1/0 = \infty$ ve $1/\infty = 0$ alınır.

1. $|z - c| < R$ ise @eq:cps-power-series serisi mutlak yakınsar.
2. $|z - c| > R$ ise serinin terimleri $0$'a yakınsamaz ve seri ıraksar.
3. $0 \le r < R$ olan her $r$ için seri, $|z - c| \le r$ kapalı diskinde düzgün yakınsar.
:::

::: proof
$c = 0$ alın. $0 \le r < R$ olsun ve $r < s < R$ olacak biçimde bir $s$ seçin. O zaman $1/s > \rho$ olur, dolayısıyla her $n \ge N$ için $|a_n|^{1/n} < 1/s$ olur, yani $|a_n| < s^{-n}$. $|z| \le r$ ve $n \ge N$ için bu şunu verir:
$$ |a_n z^n| \le \left( \frac{r}{s} \right)^n , $$
ve $\sum (r/s)^n$ yakınsak bir geometrik seridir. @prop:cps-m-test ile verilen M-testini $n \ge N$ olan terimlere uygularsak, her noktada mutlak yakınsaklığı ve $|z| \le r$ üzerinde düzgün yakınsaklığı buluruz. $|z| < R$ olan her $z$ böyle bir diskin içindedir, dolayısıyla madde 1 ve 3 çıkar.

$|z| > R$ olsun. O zaman $1/|z| < \rho$ olur, dolayısıyla sonsuz sayıda $n$ için $|a_n|^{1/n} > 1/|z|$ olur. Bu $n$ değerleri için $|a_n z^n| > 1$ olur. Yani terimler $0$'a yakınsamaz ve seri ıraksar.
:::

::: lean thm:cps-cauchy-hadamard
:::

::: definition def:cps-disc-of-convergence (Yakınsaklık diski)
@thm:cps-cauchy-hadamard içindeki $R \in [0, \infty]$ sayısı, @eq:cps-power-series kuvvet serisinin [[radius-of-convergence|yakınsaklık yarıçapıdır]]. $D(c, R) = \{ z : |z - c| < R \}$ açık diskine, bu serinin **yakınsaklık diski** (disc of convergence) denir. $R = \infty$ ise yakınsaklık diski bütün düzlemdir, $R = 0$ ise boştur. $|z - c| = R$ çemberine yakınsaklık çemberi denir.
:::

::: lean def:cps-disc-of-convergence
:::

Teorem, yakınsaklık çemberi üzerindeki noktalar hakkında bir şey söylemez (@ex:cps-boundary). Katsayıların oranları yakınsıyorsa, üst limit olmadan yarıçapı verirler. Büyük $n$ için $a_n \ne 0$ ise ve $|a_n/a_{n+1}| \to L$ ise, N1'deki argümanın aynısıyla $R = L$ olur (@prop:ps-ratio-radius).

::: example ex:cps-radii (Yakınsaklık yarıçapları)
1. $\sum z^n/n!$ serisinde $|a_n/a_{n+1}| = n + 1 \to \infty$ olur, dolayısıyla $R = \infty$.
2. $\sum (2i)^n z^n/(n + 1)$ serisinde $|a_n|^{1/n} = 2/(n + 1)^{1/n} \to 2$ olur, dolayısıyla $R = 1/2$.
3. $\sum z^{n^2}$ serisinde $n$ bir tam kare ise $a_n = 1$, değilse $a_n = 0$ olur. Oranlar tanımlı değildir ama $\limsup |a_n|^{1/n} = 1$ olur, dolayısıyla $R = 1$.
:::

## Gerçek serilerin neden durduğu

$1/(1 + x^2)$ fonksiyonu gerçek sayı doğrusu üzerinde pürüzsüzdür ama $0$ etrafındaki serisi yalnızca $|x| < 1$ için yakınsar. Karmaşık değişken bunun nedenini açıklar.

::: example ex:cps-disc ($1/(1 + z^2)$ fonksiyonunun diski)
$|z| < 1$ için $-z^2$ cinsinden geometrik seri şunu verir:
$$ \frac{1}{1 + z^2} = \sum_{n=0}^{\infty} (-1)^n z^{2n} = 1 - z^2 + z^4 - \cdots . $$
Katsayılar $a_{2n} = (-1)^n$ ve $a_{2n+1} = 0$ olur, dolayısıyla $\limsup |a_n|^{1/n} = 1$ olur ve yarıçap $1$'dir. Fonksiyon $z = \pm i$ yakınında sınırlı değildir, oysa bir kuvvet serisinin toplamı kendi diski üzerinde süreklidir (@pit:cps-uniform-open). Bu yüzden disk, merkezden $1$ uzaklıktaki $\pm i$ noktalarına ulaşamaz.
:::

@fig:cps-disc bu diski gösteriyor.

::: figure fig:cps-disc {fig=n5-cps-disc width=0.45}
$1/(1 + z^2)$ fonksiyonunun $0$ etrafındaki serisinin yakınsaklık diski. Yarıçapı $1$'dir; bu, $0$ noktasının, fonksiyonun tanımlı olmadığı $\pm i$ noktalarına uzaklığıdır. Gerçek seri, diskin gerçek eksendeki parçası olan $(-1, 1)$ üzerinde yakınsar.
:::

## Yakınsaklık çemberi üzerinde

::: example ex:cps-boundary (Birim çember üzerinde üç seri)
1. Geometrik seri $\sum z^n$, terimlerinin modülü $1$ olduğu için çemberin her noktasında ıraksar.
2. $\sum_{n \ge 1} z^n/n^2$ serisi, $M_n = 1/n^2$ ile M-testine göre kapalı disk üzerinde mutlak ve düzgün yakınsar.
3. $\sum_{n \ge 1} z^n/n$ serisi $z = 1$ noktasında ıraksar; orada harmonik seridir. Çemberin diğer bütün noktalarında yakınsar.
:::

::: proof
Madde 3'ü ispatlayalım. $|z| = 1$ ve $z \ne 1$ olsun. $S_k = z + z^2 + \dots + z^k = z(1 - z^k)/(1 - z)$ olsun; böylece $|S_k| \le 2/|1 - z|$ olur. $z^k = S_k - S_{k-1}$ ile kısmi toplama yöntemi, $1 \le m < n$ için şunu verir:
$$ \sum_{k=m}^{n} \frac{z^k}{k} = \frac{S_n}{n} - \frac{S_{m-1}}{m} + \sum_{k=m}^{n-1} S_k \left( \frac{1}{k} - \frac{1}{k + 1} \right) . $$
$1/k - 1/(k + 1)$ farkları pozitiftir ve toplamları $1/m - 1/n$ eder. Bu yüzden toplamın modülü en çok şudur:
$$ \frac{2}{|1 - z|} \left( \frac{1}{n} + \frac{1}{m} + \frac{1}{m} - \frac{1}{n} \right) = \frac{4}{m \, |1 - z|} . $$
Bu, $m \to \infty$ iken $0$'a yakınsar ve Cauchy ölçütü yakınsaklığı verir.
:::

Bu sınır, çemberin $1$ noktasından uzak duran her yayı üzerinde düzgün yakınsaklığı verir. @sec:cps-logarithm, diskin içinde toplamın $-\operatorname{Log}(1 - z)$ olduğunu gösterir ve N1'deki Abel teoremi (@thm:abel) aynı değeri çember üzerinde de verir.

@fig:cps-boundary, kısmi toplamları üç noktada gösteriyor. Her yeni terimin modülü $1/n$'dir ve terim $z$'nin açısı kadar döner. Bu yüzden kısmi toplamlar, limitin etrafında dolanan ve ona yaklaşan bir spiral boyunca ilerler.

::: figure fig:cps-boundary {fig=n5-cps-boundary width=0.65}
$\sum z^n/n$ serisinin birim çemberin üç noktasındaki ilk 60 kısmi toplamı, sırayla birleştirilmiş olarak ve limitleri $-\operatorname{Log}(1 - z)$ (noktalar). $z = -1$ noktasında toplamlar gerçek eksen üzerinde $-\ln 2 = -0.693$ çevresinde ileri geri sıçrar. $z = i$ noktasında $-0.347 + 0.785i$ çevresinde, $z = e^{2\pi i/3}$ noktasında $-0.549 + 0.524i$ çevresinde döner. $z = 1$ noktasında toplamlar, sınırsız büyüyen harmonik sayılardır.
:::

## Yarıçapın kestirimi

Üst limit yalnızca dizinin kuyruğuna bağlıdır, bu yüzden hiçbir program yarıçapı katsayıların sonlu bir listesinden bulamaz. Yalnızca kestirebilir.

::: algorithm alg:cps-radius (Yakınsaklık yarıçapının kestirimi)
1. girdi: $a_0, a_1, \dots, a_N$ katsayıları
2. $N/2 \le n \le N$ ve $a_n \ne 0$ olan her $n$ için $|a_n|^{-1/n} = \exp(-\ln |a_n| / n)$ değerini hesaplayın
3. kök kestirimini bu sayıların en küçüğü olarak belirleyin
4. $N/2 \le n < N$ ve $a_n, a_{n+1} \ne 0$ olan her $n$ için $|a_n/a_{n+1}|$ oranını hesaplayın
5. oran kestirimini son oran, yayılımı da en büyük oran eksi en küçük oran olarak belirleyin
6. iki kestirimi ve yayılımı döndürün
:::

$a_n = n$ ve $N = 100$ için kök kestirimi $50^{-1/50} = 0.925$ ve oran kestirimi $0.99$ olur; gerçek yarıçap $1$'dir.

::: check chk:cps-disc
1. $\sum_{n \ge 0} \frac{(3 + 4i)^n}{n^2 + 1} z^n$ serisinin yakınsaklık yarıçapını bulun.
2. $\sum a_n z^n$ serisinin yarıçapı $2$'dir. $\sum a_n z^{2n}$ serisinin yarıçapı nedir?
3. $\sum_{n \ge 1} z^n/n$ serisi $z = -i$ noktasında yakınsar mı?
:::
