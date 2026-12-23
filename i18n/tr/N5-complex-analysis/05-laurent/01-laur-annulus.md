---
title: Laurent serisi
source: content/N5-complex-analysis/05-laurent/01-laur-annulus.md
source_hash: "a97080ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kuvvet serisi bir diskte yakınsar. $z - a$'nın negatif kuvvetlerinden oluşan bir seri, $w = 1/(z - a)$ cinsinden bir kuvvet serisidir, bu yüzden bir diskin dışında yakınsar. Her iki türden kuvveti de içeren bir seri, iki parçanın da yakınsadığı yerde yakınsar ve bu küme bir halkadır.

## Dairesel halkalar ve Laurent serileri

::: definition def:laur-annulus (Dairesel halka)
$a \in \mathbb{C}$ ve $0 \le r < R \le \infty$ olsun. Merkezi $a$, yarıçapları $r$ ve $R$ olan **dairesel halka** (annulus) şu açık kümedir:
$$ A(a; r, R) = \{ z \in \mathbb{C} : r < |z - a| < R \} . $$
:::

::: lean def:laur-annulus
:::

$r = 0$ için dairesel halka, $D'(a, R) = D(a, R) \setminus \{a\}$ delinmiş diskidir. $R = \infty$ için kapalı $\bar D(a, r)$ diskinin dışıdır ve $A(a; 0, \infty)$, $a$ noktası çıkarılmış düzlemdir.

::: definition def:laur-laurent-series (Laurent serisi)
Merkezi $a$ olan bir **Laurent serisi** (Laurent series) şu biçimde bir seridir:
$$ \sum_{n = -\infty}^{\infty} c_n (z - a)^n $$ {#eq:laur-series}
Burada $c_n$, $n \in \mathbb{Z}$ için karmaşık katsayılardır. $\sum_{n \ge 0} c_n (z - a)^n$ ve $\sum_{n \ge 1} c_{-n} (z - a)^{-n}$ serilerinin ikisi de yakınsadığında seri $z$ noktasında yakınsar ve toplamı bu iki toplamın toplamıdır.
:::

::: lean def:laur-laurent-series
:::

İki parça, serinin negatif olmayan kısmı ve negatif kısmıdır. $1/R = \limsup |c_n|^{1/n}$ ve $r = \limsup |c_{-n}|^{1/n}$ olsun; limsuplar $n \to \infty$ için alınır. Cauchy-Hadamard formülü (@thm:cps-cauchy-hadamard) gereğince negatif olmayan kısım $|z - a| < R$ için mutlak yakınsar ve $|z - a| > R$ için ıraksar. Negatif kısım, $w = 1/(z - a)$ ile $\sum_{n \ge 1} c_{-n} w^n$ kuvvet serisidir ve yarıçapı $1/r$'dir. Bu yüzden $|z - a| > r$ için mutlak yakınsar ve $|z - a| < r$ için ıraksar.

$r < R$ ise Laurent serisi $A(a; r, R)$ dairesel halkasında mutlak yakınsar ve $r < \rho_1 \le \rho_2 < R$ olmak üzere her kapalı $\rho_1 \le |z - a| \le \rho_2$ halkasında düzgün yakınsar. Her parçanın toplamı holomorftur; bunu @thm:cps-holomorphic ve zincir kuralı verir. Böylece bir Laurent serisinin toplamı yakınsaklık halkasında holomorftur. Kapalı halkanın dışında seri ıraksar. $r > R$ ise hiçbir yerde yakınsamaz, $r = R$ ise yalnızca $|z - a| = r$ çemberi üzerinde yakınsayabilir.

::: example ex:laur-geometric (İki parçalı bir seri)
$\sum_{n \ge 1} z^{-n} 2^{-n} + \sum_{n \ge 0} z^n 3^{-n}$ serisinde $r = 1/2$ ve $R = 3$'tür. $1/2 < |z| < 3$ halkasında iki geometrik seri de yakınsar ve toplam şudur:
$$ \frac{1/(2z)}{1 - 1/(2z)} + \frac{1}{1 - z/3} = \frac{1}{2z - 1} + \frac{3}{3 - z} . $$
Toplam, kutupları $1/2$ ve $3$ noktalarında olan bir rasyonel fonksiyondur. Bu noktalar halkayı sınırlayan iki çemberin üzerindedir.
:::

## Laurent teoremi

Bunun karşıtı, bu kısmın ana teoremidir. Bir dairesel halka üzerinde holomorf olan her fonksiyon, orada bir Laurent serisinin toplamıdır. İspat, iki çember için Cauchy formülü olan @eq:cif-annulus ile başlar ve Bölüm 4'te tek çember için yapıldığı gibi her integrali bir geometrik seriye açar. @fig:laur-two-circles iki çemberi gösteriyor.

::: figure fig:laur-two-circles {fig=n5-laur-two-circles width=0.5}
$r = 1$ ve $R = 3$ olan $A(a; r, R)$ halkası, $\rho_1 = 1.5$ ve $\rho_2 = 2.5$ olan $C(a, \rho_1)$ ve $C(a, \rho_2)$ çemberleri ve aralarında $|z - a| = 2$ olan bir $z$ noktası. Dış çemberde $|z - a| / |\zeta - a| = 0.8$, iç çemberde $|\zeta - a| / |z - a| = 0.75$'tir. İki oran da $1$'den küçüktür, bu yüzden iki geometrik seri de yakınsar.
:::

::: theorem thm:laur-laurent (Laurent teoremi) {lean="none: Mathlib has no Laurent expansion on an annulus"}
$f$, $A = A(a; r, R)$ dairesel halkasında holomorf olsun. O zaman şu eşitlikler geçerlidir:
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n \quad (z \in A), \qquad c_n = \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{(\zeta - a)^{n + 1}} \, d\zeta , $$ {#eq:laur-coefficients}
Burada $\rho$, $r < \rho < R$ koşulunu sağlayan herhangi bir yarıçaptır. Katsayılar $\rho$'ya bağlı değildir. Seri $A$ üzerinde mutlak yakınsar ve $r < \rho_1 \le \rho_2 < R$ olmak üzere her kapalı $\rho_1 \le |z - a| \le \rho_2$ halkasında düzgün yakınsar.
:::

::: proof
Her $n$ için $\zeta \mapsto f(\zeta) (\zeta - a)^{-n - 1}$ fonksiyonu $A$ üzerinde holomorftur. @eq:cint-annulus gereğince, merkezi $a$ olan ve $A$ içinde kalan herhangi iki çember üzerindeki integralleri eşittir, bu yüzden $c_n$, $\rho$'ya bağlı değildir.

$z \in A$ olsun ve $r < \rho_1 < |z - a| < \rho_2 < R$ olacak biçimde $\rho_1$ ile $\rho_2$'yi seçin. $C_1 = C(a, \rho_1)$ ve $C_2 = C(a, \rho_2)$ yazalım. @eq:cif-annulus gereğince, $c$ yerine $a$ alınarak şunu buluruz:
$$ f(z) = \frac{1}{2\pi i} \oint_{C_2} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \frac{1}{2\pi i} \oint_{C_1} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$
$C_2$ üzerinde $q_2 = |z - a| / \rho_2 < 1$ olsun. Şu geometrik serinin
$$ \frac{1}{\zeta - z} = \frac{1}{\zeta - a} \cdot \frac{1}{1 - \frac{z - a}{\zeta - a}} = \sum_{n = 0}^{\infty} \frac{(z - a)^n}{(\zeta - a)^{n + 1}} $$
terimlerinin modülü en çok $q_2^n/\rho_2$'dir. Bunu $C_2$ üzerinde sınırlı olan $f(\zeta)$ ile çarpın. M-testi $C_2$ üzerinde düzgün yakınsaklık verir, bu yüzden terim terim integral alabiliriz (@prop:cint-uniform-limit). İlk integral $\sum_{n \ge 0} c_n (z - a)^n$ olur.

$C_1$ üzerinde $q_1 = \rho_1 / |z - a| < 1$ olsun. Şimdi $(\zeta - a)/(z - a)$'nın kuvvetlerine açarız:
$$ -\frac{1}{\zeta - z} = \frac{1}{z - a} \cdot \frac{1}{1 - \frac{\zeta - a}{z - a}} = \sum_{m = 1}^{\infty} \frac{(\zeta - a)^{m - 1}}{(z - a)^m} . $$
Terimlerin modülü en çok $q_1^{m-1}/|z - a|$'dir ve seri $C_1$ üzerinde düzgün yakınsar. Yine terim terim integral alın. İkinci terim şu olur:
$$ \sum_{m = 1}^{\infty} (z - a)^{-m} \, \frac{1}{2\pi i} \oint_{C_1} f(\zeta) (\zeta - a)^{m - 1} \, d\zeta = \sum_{m = 1}^{\infty} c_{-m} (z - a)^{-m} . $$
Böylece Laurent serisi $A$'nın her noktasında $f(z)$'ye yakınsar. O zaman iki parçası da $A$'nın tamamında yakınsar, dolayısıyla @def:laur-laurent-series sonrasındaki tartışmanın yarıçapları $1/\limsup |c_n|^{1/n} \ge R$ ve $\limsup |c_{-n}|^{1/n} \le r$ koşullarını sağlar. Mutlak ve düzgün yakınsaklık bu tartışmadan çıkar.
:::

$n \ge 0$ için @eq:laur-coefficients formülü, Taylor katsayıları için olan @eq:cif-coefficients formülüne benzer. Ama $f$'nin $a$'da tanımlı olması gerekmediği için $c_n$, $f^{(n)}(a)/n!$ değildir. $f$ bütün $D(a, R)$ diskinde holomorf ise $n \le -1$ için $f(\zeta)(\zeta - a)^{-n-1}$ integrandı disk üzerinde holomorftur ve Cauchy teoremi $c_n = 0$ verir. O zaman Laurent serisi Taylor serisidir.

## Teklik ve katsayıların büyüklüğü

::: proposition prop:laur-uniqueness (Laurent serisinin tekliği) {lean="none: needs the uniform convergence of a Laurent series on circles and an integration term by term; the proof is long"}
$\sum_{n \in \mathbb{Z}} b_n (z - a)^n$ serisi, $A(a; r, R)$ halkasının her noktasında $f(z)$'ye yakınsasın. O zaman bütün $n$ için $b_n = c_n$'dir; $c_n$, @eq:laur-coefficients içindeki gibidir.
:::

::: proof
Seri $A$ üzerinde yakınsar, bu yüzden yukarıdaki gibi, $r < \rho < R$ olan her $C(a, \rho)$ çemberi üzerinde düzgün yakınsar. Çember üzerinde sınırlı olan $(z - a)^{-k-1}$ ile çarpın ve terim terim integral alın. @prop:cint-circle-powers gereğince yalnızca $n - k - 1 = -1$ olan terim sıfırdan farklı bir integral verir ve şunu buluruz:
$$ \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(z)}{(z - a)^{k + 1}} \, dz = \sum_{n} b_n \, \frac{1}{2\pi i} \oint_{C(a, \rho)} (z - a)^{n - k - 1} \, dz = b_k . $$
:::

Yani $f$'nin dairesel halka üzerinde bir Laurent serisini veren her yöntem, fonksiyonun o halkadaki tek Laurent serisini verir. Sonraki kısım bunu, serileri integral almadan, bilinen kuvvet serilerinden hesaplamak için kullanır.

Katsayılar, bu kez pozitif ve negatif $n$ için, Cauchy kestirimlerine uyar.

::: proposition prop:laur-coefficients (Katsayılar için kestirimler)
$f$, $A(a; r, R)$ üzerinde holomorf olsun, $r < \rho < R$ olsun ve $M(\rho)$, $|f|$'nin $C(a, \rho)$ üzerindeki en büyük değeri olsun. O zaman bütün $n \in \mathbb{Z}$ için
$$ |c_n| \le \frac{M(\rho)}{\rho^n} . $$ {#eq:laur-estimate}
:::

::: proof
Çemberin uzunluğu $2\pi\rho$'dur ve çember üzerinde $|f(\zeta) (\zeta - a)^{-n-1}| \le M(\rho) \rho^{-n-1}$'dir. @eq:laur-coefficients eşitliğine @thm:cint-estimate uzunluk kestirimini uygulayın.
:::

::: lean prop:laur-coefficients
:::

$n < 0$ için sınır $M(\rho) \rho^{|n|}$'dir. $\rho$ küçükken ve $M(\rho)$ sınırlı kalırken bu sınır küçüktür. Riemann teoreminin fikri budur; bu teorem @sec:laur-classification kısmındadır.

::: pitfall pit:laur-which-annulus (Bir fonksiyonun birçok Laurent serisi vardır)
Bir Laurent serisi bir fonksiyona değil, bir dairesel halkaya aittir. $1/(z(z - 1))$ fonksiyonunun $0 < |z| < 1$ üzerinde bir Laurent serisi, $|z| > 1$ üzerinde başka bir Laurent serisi vardır; bunu sonraki kısım gösterir. Teklik her dairesel halka içinde geçerlidir, halkalar arasında geçerli değildir.
:::

::: check chk:laur-annulus
1. $\sum_{n \in \mathbb{Z}} 2^{-|n|} z^n$ nerede yakınsar? Toplamını bulun.
2. $f$, $A(0; 1, 3)$ üzerinde holomorf olsun ve orada $|f| \le 5$ olsun. Bütün $n$ için $|c_n| \le 5 \cdot 2^{-n}$ olduğunu gösterin.
3. Bir Laurent serisi neden $1 < |z| < 2$ üzerinde yakınsamadan hem $|z| < 1$ hem de $|z| > 2$ üzerinde yakınsayamaz?
:::
