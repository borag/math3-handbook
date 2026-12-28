---
title: Zayıf dualite
source: content/C4-optimization/04-lagrange-duality/02-ldual-weak.md
source_hash: "cc950a4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dual fonksiyonun her değeri $p^*$ için bir alt sınırdır. En iyi sınır, yeni bir problemin değeridir.

::: definition def:ldual-dual-problem (Dual problem)
Primal problemin **dual problem**i şudur:
$$ \text{maksimize edin: } q(\lambda, \nu) \quad \text{kısıtlar:} \quad \lambda \ge 0 . $$ {#eq:ldual-dual-problem}
$\lambda \ge 0$ ve $q(\lambda, \nu) > -\infty$ ise $(\lambda, \nu)$ ikilisine dual olurlu denir. Dualin optimal değeri $d^* = \sup \{ q(\lambda, \nu) : \lambda \ge 0 \}$'dir ve bu değere ulaşan ikiliye dual optimal denir.
:::

::: lean def:ldual-dual-problem
:::

Dual problem, Bölüm 3 anlamında bir dışbükey problemdir: dışbükey bir küme üzerinde içbükey bir fonksiyonu maksimize eder, bu da dışbükey $-q$ fonksiyonunu minimize etmekle aynıdır. Primal problem dışbükey olsa da olmasa da bu böyledir. Dualin her kısıt için bir tane olmak üzere $m + p$ değişkeni ve yalnızca $\lambda \ge 0$ işaret kısıtları vardır. $q > -\infty$ koşulu, @prop:ldual-lp-dual önermesinde olduğu gibi, çoğu zaman başka kısıtlar da getirir. Orada doğrusal programın duali, $\lambda = c + A^{\mathsf T} \nu$ değerinin $\ge 0$ olması gerektiğinden, “$A^{\mathsf T} \nu + c \ge 0$ kısıtıyla $-\langle b, \nu \rangle$ fonksiyonunu maksimize edin” olur. $y = -\nu$ ile bu, şu doğrusal programdır:
$$ \text{maksimize edin: } \langle b, y \rangle \quad \text{kısıtlar:} \quad A^{\mathsf T} y \le c , $$ {#eq:ldual-lp-dual}
yani Bölüm 5'teki dual program.

::: theorem thm:ldual-weak (Zayıf dualite)
$d^* \le p^*$.
:::

::: proof
$x$ olurlu ve $\lambda \ge 0$ olsun. O zaman $\lambda_i g_i(x) \le 0$ ve $h_j(x) = 0$'dır, dolayısıyla şu sağlanır:
$$ q(\lambda, \nu) \le \mathcal{L}(x, \lambda, \nu) = f(x) + \sum_i \lambda_i g_i(x) + \sum_j \nu_j h_j(x) \le f(x) . $$
Olurlu $x$ üzerinden infimumu, $\lambda \ge 0$ ve $\nu$ üzerinden supremumu alın.
:::

::: lean thm:ldual-weak
:::

Bu eşitsizliğe **zayıf dualite** (weak duality) denir. Dışbükey olsun olmasın her problem için geçerlidir ve hiçbir varsayım gerektirmez. $p^* = -\infty$ ise $d^* = -\infty$ çıkar, yani dualin hiçbir olurlu ikilisi yoktur. Dual üstten sınırsızsa primal olurlu değildir.

::: definition def:ldual-gap (Dualite boşluğu)
Her ikisi de sonlu olduğunda $p^* - d^*$ farkına problemin **dualite boşluğu** (duality gap) denir. Olurlu bir $x$ ve dual olurlu bir $(\lambda, \nu)$ ikilisi için $f(x) - q(\lambda, \nu) \ge 0$ sayısı, ikilinin boşluğudur.
:::

::: lean def:ldual-gap
:::

Bir ikilinin boşluğu bir programın hesaplayabileceği bir sayıdır ve optimal değere olan uzaklığı iki yandan sınırlar.

::: corollary cor:ldual-certificate (Dual noktalar sertifika olarak)
$x$ olurlu ve $(\lambda, \nu)$ dual olurlu olsun. O zaman
$$ q(\lambda, \nu) \le d^* \le p^* \le f(x) , $$
yani $x$'in değeri optimal değerden en çok $f(x) - q(\lambda, \nu)$ kadar uzaktır. İkilinin boşluğu $0$ ise $x$ primal optimaldir, $(\lambda, \nu)$ dual optimaldir ve $p^* = d^*$ olur.
:::

::: lean cor:ldual-certificate
:::

Yaklaşık bir minimum noktası bulduğunu ileri süren bir program, sertifika olarak dual olurlu bir ikili ekleyebilir. Herkes iki sayıyı hesaplayarak bu iddiayı kontrol edebilir. @sec:ldual-function kısmındaki program, kuadratik bir program için bu tür $q(\lambda)$ alt sınırlarını hesaplar. Bölüm 9'daki yöntemler, bir ikilinin boşluğu bir toleransın altına düşünce durur.

## Zor bir problem için bir sınır

Zayıf dualite, primal problem zor olduğunda en yararlıdır. Bölüntüleme problemi için @prop:ldual-partition-bound, tek bir özdeğerden $n \lambda_{\min}$ sınırını verir. $n = 10$ alın ve elemanları şöyle olan matrisi düşünün:
$$ W_{ij} = (ij \bmod 7) - 3 \quad (i \ne j) , \qquad W_{ii} = 0 , $$
burada $ij \bmod 7$, $ij$ sayısının $7$'ye bölümünden kalandır. Tüm $2^{10} = 1024$ işaret vektörünü deneyen bir program $p^* = -94$ bulur. $W$'nin en küçük özdeğeri yaklaşık $-10.04$'tür ve bu, $-100.4$ sınırını verir. En iyi dual sınır daha iyidir: $W + \operatorname{diag} \nu$ pozitif yarı tanımlı olacak biçimde $\nu$ üzerinde $q$'nun sayısal maksimizasyonu, $d^*$ değerini $-95.45$ civarında verir. Yani boşluk yaklaşık $1.45$'tir ve pozitiftir. $n = 40$ için arama $2^{40} \approx 10^{12}$ adım sürerdi, oysa özdeğer sınırı tek bir özdeğer hesabına, $d^*$ ise $40$ değişkenli bir dışbükey probleme mal olur.

Bölüntüleme probleminin duali bir yarı tanımlı programdır ve Bölüm 9 bu tür dualleri iç nokta yöntemleriyle hesaplar. M. Goemans ve D. Williamson, yakından ilişkili bir yarı tanımlı programın çözümünü yuvarlayarak iyi bir bölüntü elde etti.

::: check chk:ldual-weak
“$(x - 2)(x - 4) \le 0$ kısıtıyla $x^2 + 1$ fonksiyonunu minimize edin” problemi için $x = 2.1$ noktası olurludur. $p^*$ hakkında hiçbir şey bilmeden $f(2.1)$ değerinin $p^*$'dan ne kadar uzak olduğuna dair bir sınır vermek için $\lambda = 1.8$ kullanın.
:::
