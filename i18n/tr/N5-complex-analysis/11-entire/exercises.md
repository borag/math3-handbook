---
title: Alıştırmalar
source: content/N5-complex-analysis/11-entire/exercises.md
source_hash: "279262fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ent-products-converge {level=1}
Hangi çarpımların yakınsadığına karar verin ve mümkün olduğunda değerini bulun.

1. $\prod_{n \ge 2} \frac{n^3 - 1}{n^3 + 1}$. İpucu: $n^3 \pm 1$ ifadesini çarpanlara ayırın ve teleskopik sadeleşme arayın.
2. $\prod_{n \ge 1} \big( 1 + \frac{i}{n} \big)$. İpucu: kısmi çarpımların modüllerine ve argümanlarına bakın.
3. $\prod_{n \ge 2} \big( 1 + \frac{(-1)^n}{\sqrt{n}} \big)$, oysa $\sum (-1)^n/\sqrt{n}$ yakınsar. İpucu: $n = 2k$ ve $n = 2k + 1$ için çarpanları ikişer ikişer eşleyin.
:::

::: exercise exr:ent-zeros-order {level=1}
Sıfırları mertebeleriyle, fonksiyonun mertebesini ve sıfırların yakınsaklık üssünü bulun.

1. $e^{z} - 1$.
2. $\sin(z^2)$.
3. $\cosh \sqrt{z} = \sum_{n \ge 0} \frac{z^n}{(2n)!}$.
4. $\prod_{n \ge 1} (1 - z/2^n)$. Büyük $r$ için $\log M(r) \le C (\log r)^2$ olduğunu gösterin.
:::

::: exercise exr:ent-jensen-polynomial {level=1}
$p(z) = z^2 - 3z + 2$ olsun. @eq:ent-jensen eşitliğinin her iki tarafını $r = \frac{3}{2}$ ve $r = 3$ için hesaplayın. $|z| = r$ çemberi üzerinde $\log |z - a|$ değerinin ortalamasının $\log \max(r, |a|)$ olduğunu kullanın ve bu olguyu tek sıfırlı @eq:ent-jensen eşitliğinden ispatlayın.
:::

::: exercise exr:ent-dyadic {level=2}
$|z| < 1$ için şu eşitliğin geçerli olduğunu gösterin:
$$ \prod_{n = 0}^{\infty} \big( 1 + z^{2^n} \big) = \frac{1}{1 - z} . $$
İpucu: kısmi çarpımı $1 - z$ ile çarpın. Formül, tam sayıların ikili basamakları hakkında hangi olguyu ifade eder?
:::

::: exercise exr:ent-cos-product {level=2}
1. $\sin 2\pi z = 2 \sin \pi z \cos \pi z$ eşitliğini ve @eq:ent-sine-product eşitliğini kullanarak şunu gösterin:
$$ \cos \pi z = \prod_{k=1}^{\infty} \Big( 1 - \frac{4z^2}{(2k - 1)^2} \Big) . $$
2. $z^2$ katsayısından $\sum_{k \ge 1} \frac{1}{(2k - 1)^2} = \frac{\pi^2}{8}$ sonucunu çıkarın.
3. $\pi \tan \pi z$ için basit kesirleri bulmak üzere logaritmik türev alın.
:::

::: exercise exr:ent-order-sum-product {level=2}
$f$ ve $g$, mertebeleri $\rho_f$ ve $\rho_g$ olan tam fonksiyonlar olsun.

1. $fg$ ve $f + g$ fonksiyonlarının mertebesinin en çok $\max(\rho_f, \rho_g)$ olduğunu gösterin.
2. $\rho_f \ne \rho_g$ iken $f + g$ fonksiyonunun mertebesinin $\max(\rho_f, \rho_g)$ olduğunu gösterin.
3. $f'$ fonksiyonunun mertebesinin $f$ fonksiyonunun mertebesine eşit olduğunu gösterin. İpucu: yarıçapı $r + 1$ olan bir çember üzerinde Cauchy kestirimlerini ve $f(z) = f(0) + \int_0^z f'$ eşitliğini kullanın.
4. Mertebesi $1$ olan öyle $f$ ve $g$ verin ki $f + g$ fonksiyonunun mertebesi $0$ olsun.
:::

::: exercise exr:ent-blaschke-two {level=2}
1. Sıfırları $\frac{1}{2}$ ve $-\frac{1}{2}$ olan ve $B(0) > 0$ koşulunu sağlayan, derecesi $2$ olan $B$ Blaschke çarpımını bulun.
2. Diskin bir $\varphi$ otomorfizması için $B(z) = \varphi(z^2)$ olduğunu gösterin ve $\varphi$ fonksiyonunu bulun.
3. $\mathbb{D}$ içinde $B$ fonksiyonunun bir değeri, mertebe sayılmadan, yalnızca bir kez aldığı noktaları bulun. Orada @cor:ent-finite-blaschke sonucunu kontrol edin.
:::

::: exercise exr:ent-sinh-product {level=2}
1. $\prod_{n \ge 1} (1 + \frac{1}{n^2})$ çarpımını bulmak için @eq:ent-sine-product eşitliğinde $z = i$ alın.
2. $x$ gerçek olmak üzere $z = ix$ alın, logaritma alın ve $\sum_{n \ge 1} \frac{1}{n^2 + x^2}$ toplamını bulmak için türev alın.
3. Bu toplamın $x \to 0$ iken limitini bulun ve $\sum 1/n^2$ ile karşılaştırın.
:::

::: exercise exr:ent-gamma-preview {level=2}
$G(z) = z \prod_{n \ge 1} (1 + \frac{z}{n}) e^{-z/n}$ olsun.

1. $G$ fonksiyonunun $0, -1, -2, \dots$ noktalarında basit sıfırları olan, cinsi $1$ olan bir tam fonksiyon olduğunu gösterin.
2. $G(z) G(-z) = -\frac{z \sin \pi z}{\pi}$ olduğunu gösterin.
3. $\frac{G(z - 1)}{(z - 1) G(z)}$ ifadesinin sıfırı olmayan bir tam fonksiyona genişletilebildiğini gösterin. Bölüm 12, bunun $\gamma$ Euler sabiti olmak üzere $e^{\gamma}$ sabiti olduğunu gösterir.
:::

::: exercise exr:ent-compute-sine {level=2 compute=true}
@alg:ent-sine-product algoritmasını Go ile ya da başka bir dille kullanın.

1. $z = 0.5$, $2.5$ ve $0.5 + i$ için, $N = 10$, $100$, $1000$ ve $10^4$ değerlerinde $P_N(z)$ değerini ve $|P_N(z) - \sin \pi z|$ hatasını hesaplayın.
2. $N$ ile bağıl hatanın çarpımının $|z|^2$ değerine yakın olduğunu kontrol edin.
3. $n > N$ için çarpanların çarpımı $e^{-z^2/N}$ değerine yakındır. Bunu $P_N$ değerini düzeltmek için kullanın ve yeni hataları bulun.
:::

::: exercise exr:ent-lean-euler {level=2 lean=true}
Mathlib sinüs çarpımını `Complex.tendsto_euler_sin_prod` olarak ifade eder: her karmaşık $z$ için $\pi z \prod_{j < n} (1 - z^2/(j + 1)^2)$ kısmi çarpımları $\sin \pi z$ değerine yakınsar. Bunu genel bir $z$ için Lean'de yazın. Sonra $z = \frac{1}{2}$ noktasında kısmi çarpımların $1$ değerine yakınsadığını çıkarın.
:::

::: lean exr:ent-lean-euler
:::

::: exercise exr:ent-weierstrass-proof {level=3}
Bu alıştırma, @thm:ent-weierstrass teoremindeki $p_n$ seçimine bakar.

1. Bir $p \ge 0$ tam sayısı için $\sum_n |a_n|^{-(p + 1)} < \infty$ olsun. $p_n = p$ sabit seçiminin @eq:ent-weierstrass-condition koşulunu sağladığını gösterin.
2. $a_n = \log(n + 1)$ olsun. Hiçbir sabit $p$ değerinin @eq:ent-weierstrass-condition koşulunu sağlamadığını ve $p_n = n - 1$ seçiminin sağladığını gösterin.
3. Her $n \ge 1$ için $\sqrt{n}$ noktasında $n$ mertebeden bir sıfırı olan ve başka sıfırı olmayan bir tam fonksiyon kurun. Hangi sabit $p$ değerini kullanabilirsiniz?
:::

::: exercise exr:ent-mittag-leffler-proof {level=3}
$\Lambda = \{ m + ni : m, n \in \mathbb{Z} \}$ olsun.

1. Ancak ve ancak $s > 2$ ise $\sum_{\omega \in \Lambda, \, \omega \ne 0} |\omega|^{-s} < \infty$ olduğunu gösterin. İpucu: $\max(|m|, |n|) = k$ olan $\Lambda$ noktalarının sayısı $8k$'dır.
2. Şu serinin $\mathbb{C} \setminus \Lambda$ üzerinde yerel düzgün yakınsadığını ve $\Lambda$ içindeki her noktada çift katlı bir kutbu olan meromorf bir fonksiyon olduğunu gösterin:
$$ \wp(z) = \frac{1}{z^2} + \sum_{\omega \ne 0} \Big( \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \Big) $$
Bu seri, @thm:ent-mittag-leffler teoremindeki $q_n$ polinomlarından hangilerini kullanır?
3. $-\frac{1}{\omega^2}$ terimleri olmayan serinin mutlak yakınsamadığını gösterin.
:::

::: exercise exr:ent-jensen-proof {level=3}
1. $\int_0^{2\pi} \log |1 - e^{it}| \, dt = 0$ olduğunu gösterin. İpucu: @eq:ent-jensen eşitliğini $|z| = r < 1$ çemberi üzerinde $1 - z$ fonksiyonuna uygulayın ve $t = 0$ yakınında $\log|1 - re^{it}|$ için bir sınır kullanarak $r \to 1$ yapın.
2. $f$ fonksiyonunun $|z| = r$ çemberi üzerinde sıfırları olduğunda, integralin has olmayan integral olarak yakınsadığı durumda, @eq:ent-jensen eşitliğinin geçerli olduğunu çıkarın.
3. Madde 1'den ve $f(z) = c \prod (z - a_k)$ çarpanlara ayrılışından, polinomlar için @thm:ent-jensen teoreminin ikinci bir ispatını verin.
:::

::: exercise exr:ent-noninteger-proof {level=3}
1. $P$ sıfırdan farklı bir polinom ve $g$ derecesi $d$ olan bir polinom olsun. $P e^{g}$ fonksiyonunun mertebesinin $d$ olduğunu gösterin.
2. @cor:ent-noninteger-order sonucunu @thm:ent-hadamard teoreminden ispatlayın. İlk ifadeyi $f - w$ fonksiyonuna uygulayın.
3. $\cos \sqrt{z} = 2$ denkleminin bütün çözümlerini bulun ve sonsuz sayıda olduklarını kontrol edin.
:::

::: exercise exr:ent-hadamard-borel {level=4 source=titchmarsh1939}
Bu alıştırma, @thm:ent-hadamard teoreminin Titchmarsh'ın kitabındaki ispatının taslağını verir.

1. Borel ile Carathéodory'nin lemmasını ispatlayın. $g$, $\bar D(0, R)$ kümesinin bir komşuluğunda holomorf olsun ve $A(R) = \max_{|z| = R} \operatorname{Re} g(z)$ olsun. O zaman $r < R$ için şu eşitsizlik geçerlidir:
$$ \max_{|z| = r} |g(z)| \le \frac{2r}{R - r} A(R) + \frac{R + r}{R - r} |g(0)| . $$
İpucu: @prop:harm-schwarz-formula önermesini uygulayın ya da $g(0) = 0$ iken $(g - g(0)) / (2A - g)$ fonksiyonuna Schwarz lemmasını uygulayın.
2. $P$, mertebesi $\rho$ olan bir tam fonksiyonun sıfırlarının kanonik çarpımı olsun. Sonsuza ıraksayan bir $r$ yarıçap dizisi üzerinde, $|z| = r$ için $\log |P(z)| \ge -|z|^{\rho + \varepsilon}$ olduğunu gösterin.
3. Madde 1'i $g = \log(f/P)$ fonksiyonuna uygulayarak bu çemberler üzerinde $|g(z)| \le C r^{\rho + \varepsilon}$ olduğunu gösterin ve Cauchy kestirimleriyle sonuçlandırın.
:::

::: exercise exr:ent-quotient-region {level=4 source=weierstrass1876}
$U$ sınırlı bir bölge ve $f$, $U$ üzerinde meromorf olsun. Bu alıştırma, $U$ üzerinde holomorf $g$ ve $h$ ile $f = g/h$ olduğunu gösterir. Sonuç her bölge için geçerlidir ve genel durum bu duruma indirgenir.

1. $b_1, b_2, \dots$, $f$ fonksiyonunun kutupları olsun ve her biri mertebesi kadar tekrarlansın. Her $n$ için $b_n$ noktasına en yakın $c_n \in \mathbb{C} \setminus U$ noktasını alın. Sonsuz sayıda kutup olduğunda $|b_n - c_n| \to 0$ olduğunu gösterin.
2. $\prod_n E_n \big( \frac{b_n - c_n}{z - c_n} \big)$ çarpımının $U$ üzerinde yerel düzgün yakınsadığını ve sıfırlarının, mertebeleriyle birlikte, $f$ fonksiyonunun kutupları olduğunu gösterin.
3. @thm:ent-quotient teoremindeki gibi sonuçlandırın.
:::
