---
title: Yalıtılmış tekil noktalar
source: content/N5-complex-analysis/05-laurent/03-laur-classification.md
source_hash: "40b090fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sin z / z$, $1/z^2$ ya da $e^{1/z}$ gibi bir fonksiyon $0$ yakınında holomorftur ama $0$'da tanımlı değildir. Noktanın çevresindeki delinmiş diskte yazılan Laurent serisi, fonksiyonun orada nasıl davrandığını söyler.

## Üç tür

::: definition def:laur-isolated (Yalıtılmış tekil nokta)
$f$, $r > 0$ olmak üzere $D'(a, r) = \{ 0 < |z - a| < r \}$ delinmiş diski üzerinde holomorf olsun. O zaman $a$ noktasına $f$'nin bir **yalıtılmış tekil nokta**sı (isolated singularity) denir. Fonksiyon $a$'da tanımlı olabilir ya da olmayabilir ve oradaki değerin önemi yoktur.
:::

::: lean def:laur-isolated
:::

$A(a; 0, r)$ halkasıyla @thm:laur-laurent gereğince fonksiyonun bir Laurent serisi vardır:
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n \quad (0 < |z - a| < r) . $$ {#eq:laur-punctured}

::: definition def:laur-principal-part (Esas kısım)
@eq:laur-punctured serisinin negatif kısmı olan $\sum_{n \ge 1} c_{-n} (z - a)^{-n}$ toplamına $f$'nin $a$ yalıtılmış tekil noktasındaki **esas kısım**ı (principal part) denir.
:::

::: lean def:laur-principal-part
:::

@def:laur-laurent-series sonrasındaki tartışmada $r = 0$ alınırsa, @eq:laur-punctured serisinin negatif kısmının $|z - a| > 0$ için yakınsadığı görülür. Yani esas kısım $P(z)$, $\mathbb{C} \setminus \{a\}$ üzerinde holomorftur ve $f - P$, $D'(a, r)$ üzerinde bir kuvvet serisinin toplamıdır. $a$'da $c_0$ değeri verilirse $f - P$ fonksiyonu bütün $D(a, r)$ diski üzerinde holomorf olur. $f$'nin $a$'daki bütün kötü davranışı esas kısımda toplanır ve aşağıdaki üç tür yalnızca bu kısımda birbirinden ayrılır.

::: definition def:laur-removable (Kaldırılabilir tekil nokta)
$f$'nin $a$ yalıtılmış tekil noktası, $D(a, r)$ üzerinde holomorf olan ve $D'(a, r)$ üzerinde $g = f$ koşulunu sağlayan bir $g$ fonksiyonu varsa bu noktaya bir **kaldırılabilir tekil nokta** (removable singularity) denir.
:::

::: lean def:laur-removable
:::

::: definition def:laur-pole (Kutup)
$f$'nin $a$ yalıtılmış tekil noktası, $f$'nin $a$'daki esas kısmında sıfırdan farklı en az bir ve yalnızca sonlu sayıda terim varsa bu noktaya bir **kutup** (pole) denir.
:::

::: lean def:laur-pole
:::

::: definition def:laur-essential (Esaslı tekil nokta)
$f$'nin $a$ yalıtılmış tekil noktası, $f$'nin $a$'daki esas kısmında sıfırdan farklı sonsuz sayıda terim varsa bu noktaya bir **esaslı tekil nokta** (essential singularity) denir.
:::

::: lean def:laur-essential
:::

Bir tekil nokta, ancak ve ancak esas kısmı $0$ ise kaldırılabilirdir. Esas kısım $0$ ise $g(a) = c_0$ olmak üzere $g = f - P$ genişlemedir. Bir $g$ genişlemesi varsa, $g$'nin $a$ çevresindeki Taylor serisi $D'(a, r)$ üzerinde $f$'ye yakınsar. Bu yüzden @prop:laur-uniqueness gereğince bu seri Laurent serisidir ve negatif kuvvet içermez. Böylece her yalıtılmış tekil nokta üç türden yalnızca birine aittir.

::: example ex:laur-types ($0$'da üç tür)
1. $z \neq 0$ için sinüs serisi $\frac{\sin z}{z} = 1 - \frac{z^2}{3!} + \frac{z^4}{5!} - \cdots$ verir. Esas kısım $0$'dır, bu yüzden $0$ bir kaldırılabilir tekil noktadır. Genişlemenin $0$'daki değeri $1$'dir.
2. $\frac{1 + z}{z^2} = z^{-2} + z^{-1}$ fonksiyonunun $0$'daki esas kısmı $z^{-2} + z^{-1}$'dir, bu yüzden $0$ bir kutuptur.
3. $e^{1/z}$ fonksiyonunun $0$'daki esas kısmı $\sum_{n \ge 1} z^{-n}/n!$'dir ve sonsuz sayıda terim içerir. Bu yüzden $0$ bir esaslı tekil noktadır.
:::

@fig:laur-removable birinci fonksiyonu gerçek eksen üzerinde gösteriyor. Grafiğinde $0$'da bir boşluk vardır ve genişleme onu doldurur.

::: figure fig:laur-removable {fig=n5-laur-removable width=0.6}
$-12 \le x \le 12$ için $\sin x / x$ grafiği. Fonksiyon $0$'da tanımlı değildir ama orada $1$'e yakınsar ve $(0, 1)$ noktası boşluğu doldurur. Sıfırlar $k \neq 0$ olmak üzere $x = k\pi$ noktalarındadır.
:::

## Riemann teoremi

Bir Laurent serisi hesaplamadan bir tekil noktanın kaldırılabilir olduğunu nasıl görebiliriz? $f$'nin noktanın yakınında sınırlı olması yeter.

::: theorem thm:laur-riemann-removable (Kaldırılabilir tekil noktalar üzerine Riemann teoremi)
$a$, $f$'nin bir yalıtılmış tekil noktası olsun. Bir $s > 0$ için $0 < |z - a| < s$ olduğunda $|f(z)| \le M$ olduğunu varsayın. O zaman $a$, $f$'nin bir kaldırılabilir tekil noktasıdır. Daha genel olarak, $z \to a$ iken $(z - a) f(z) \to 0$ olduğunda da sonuç geçerlidir.
:::

::: proof
Genel biçimi ispatlayalım. Küçük $\rho > 0$ için $M(\rho)$, $|f|$'nin $C(a, \rho)$ üzerindeki en büyük değeri olsun. Varsayım, $\rho \to 0$ iken $\rho \, M(\rho) \to 0$ olduğunu söyler. $n \ge 1$ için @prop:laur-coefficients şunu verir:
$$ |c_{-n}| \le M(\rho) \, \rho^{n} = \rho M(\rho) \cdot \rho^{n - 1} \le \rho M(\rho) \quad (\rho \le 1) . $$
Sağ taraf $0$'a yakınsar ve $c_{-n}$, $\rho$'ya bağlı değildir. Bu yüzden her $n \ge 1$ için $c_{-n} = 0$ olur ve esas kısım $0$'dır. Sınırlı bir fonksiyon $|(z - a) f(z)| \le M |z - a| \to 0$ koşulunu sağlar.
:::

::: lean thm:laur-riemann-removable
:::

Teoremin kullanışlı bir biçimi vardır. $f$, $D'(a, r)$ üzerinde holomorf olsun ve $a$'da sürekli olsun ya da yalnızca $a$ yakınında sınırlı olsun. O zaman $f$, $D(a, r)$ üzerinde holomorf bir fonksiyona genişler ve genişleme $a$'da analitiktir. $a$'daki türevler üzerine hiçbir koşul gerekmez.

::: example ex:laur-riemann (Kaldırılabilir noktası olan bir bölüm)
$z \neq 0$ için $f(z) = (e^z - 1 - z)/z^2$ olsun. $0$ yakınında seri $|e^z - 1 - z| \le |z|^2 \sum_{n \ge 2} |z|^{n-2}/n! \le |z|^2 e^{|z|}$ verir. Bu yüzden $0 < |z| < 1$ için $|f(z)| \le e$ olur ve @thm:laur-riemann-removable, $0$'ın kaldırılabilir olduğunu gösterir. Seri, genişlemenin $0$'daki değerini $\frac12$ olarak verir.
:::

::: pitfall pit:laur-real-bounded (Gerçek eksen üzerinde sınırlı olmak yetmez)
$f(z) = e^{-1/z^2}$ fonksiyonu, $x \ne 0$ gerçek olmak üzere $0 < f(x) \le 1$ koşulunu sağlar ve $x \to 0$ iken $f(x) \to 0$ olur. Ama $e^{-1/z^2} = \sum_n (-1)^n z^{-2n}/n!$ olduğundan $0$ bir esaslı tekil noktadır. Sanal eksen üzerinde $f(iy) = e^{1/y^2} \to \infty$ olur. Riemann teoremi, bütün bir delinmiş disk üzerinde bir sınır ister.
:::

::: check chk:laur-classification
1. $\frac{1 - \cos z}{z^2}$, $\frac{\cos z}{z^3}$ ve $z \sin \frac1z$ fonksiyonlarının $0$'daki tekil noktasını sınıflandırın.
2. $\frac{e^z}{z^2}$ fonksiyonunun $0$'daki esas kısmını bulun.
3. $f$, $D'(0, 1)$ üzerinde holomorf olsun ve $|f(z)| \le |z|^{-1/2}$ koşulunu sağlasın. $0$'ın kaldırılabilir olduğunu, dolayısıyla $f$'nin aslında $0$ yakınında sınırlı olduğunu gösterin.
:::
