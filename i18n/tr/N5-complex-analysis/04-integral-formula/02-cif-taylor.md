---
title: Holomorf fonksiyonlar analitiktir
source: content/N5-complex-analysis/04-integral-formula/02-cif-taylor.md
source_hash: "68872f76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, bir kuvvet serisinin yakınsaklık diskinde holomorf olduğunu gösterdi (@thm:cps-holomorphic). Cauchy formülü bunun karşıtını verir. Holomorf bir fonksiyon, her noktanın yakınında bir kuvvet serisidir ve bu seri, o nokta çevresinde tanım kümesinin içinde kalan en büyük diskte yakınsar.

## Taylor serisi

Fikir, @eq:cif-formula içindeki $1/(\zeta - z)$ ağırlığını $z - a$ cinsinden bir geometrik seri olarak açmaktır. $|z - a| < |\zeta - a|$ için şu açılım geçerlidir:
$$ \frac{1}{\zeta - z} = \frac{1}{(\zeta - a) - (z - a)} = \frac{1}{\zeta - a} \cdot \frac{1}{1 - \frac{z - a}{\zeta - a}} = \sum_{n = 0}^{\infty} \frac{(z - a)^n}{(\zeta - a)^{n + 1}} . $$ {#eq:cif-geometric}

::: theorem thm:cif-analytic (Holomorf fonksiyonlar analitiktir)
$f$, $U$ açık kümesi üzerinde holomorf olsun ve $0 < R \le \infty$ için $D(a, R) \subseteq U$ olsun. O zaman şu eşitlikler geçerlidir:
$$ f(z) = \sum_{n = 0}^{\infty} a_n (z - a)^n \quad \text{şu değerler için: } |z - a| < R, \qquad a_n = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - a)^{n + 1}} \, d\zeta , $$ {#eq:cif-coefficients}
Burada $r$, $0 < r < R$ olan herhangi bir yarıçaptır. Katsayılar $r$'ye bağlı değildir ve $a_n = f^{(n)}(a)/n!$ olur.
:::

::: proof
$|z - a| < R$ olan bir $z$ seçin ve $|z - a| < r < R$ olacak şekilde $r$ seçin. $\bar D(a, r)$ kapalı diski $U$ içinde kalır, bu yüzden @eq:cif-formula geçerlidir. $C(a, r)$ üzerindeki $\zeta$ için $q = |z - a|/r < 1$ alın. @eq:cif-geometric serisinin $n$. teriminin $f(\zeta)$ ile çarpımının modülü en çok $M q^n / r$'dir. Burada $M$, $|f|$ fonksiyonunun çember üzerindeki en büyük değeridir. M-testi (@prop:cps-m-test) gereğince seri, çember üzerinde $\zeta$'ya göre düzgün yakınsar. Bu yüzden terim terim integral alınabilir (@prop:cint-uniform-limit):
$$ f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \sum_{n = 0}^{\infty} \frac{f(\zeta) (z - a)^n}{(\zeta - a)^{n + 1}} \, d\zeta = \sum_{n = 0}^{\infty} a_n(r) (z - a)^n , $$
Burada $a_n(r)$, @eq:cif-coefficients integralinin $C(a, r)$ üzerindeki değeridir. Böylece $D(a, r)$ üzerinde $f$, bir kuvvet serisinin toplamıdır ve @prop:cps-coefficients gereğince katsayıları $a_n(r) = f^{(n)}(a)/n!$ olur. Bu $r$'ye bağlı değildir, bu yüzden tek bir seri $D(a, R)$ içindeki bütün $z$ için yeterlidir.
:::

::: lean thm:cif-analytic
:::

Karmaşık analizi gerçek analizden ayıran teorem budur. Gerçek bir fonksiyonda, her noktada bir türevin olması ikinci bir türevi vermez. Hatta bütün türevleri olan bir fonksiyon bile Taylor serisinin toplamı olmak zorunda değildir (@ex:ps-flat). Karmaşık bir fonksiyonda ise açık bir kümenin her noktasında bir karmaşık türevin olması bütün türevleri verir.

::: corollary cor:cif-smooth (Her mertebeden türevler)
Açık bir $U$ kümesi üzerinde holomorf bir fonksiyonun $U$ üzerinde her mertebeden karmaşık türevi vardır ve bunların her biri holomorftur. Gerçek ve sanal kısımlarının her mertebeden sürekli kısmi türevleri vardır ve bu kısımlar harmoniktir.
:::

::: proof
Her noktanın yakınında $f$ bir kuvvet serisidir ve bir kuvvet serisinin kendi diskinde her mertebeden türevi vardır (@cor:cps-smooth). $u$ ve $v$'nin kısmi türevleri, $f' = u_x + i v_x = v_y - i u_y$ eşitliğinden, @thm:hol-cauchy-riemann teoreminin $f'$, $f''$ ve diğerlerine yeniden uygulanmasıyla elde edilir. Böylece hepsi süreklidir ve @cor:hol-harmonic-parts ek varsayımı olmadan uygulanır.
:::

::: lean cor:cif-smooth
:::

Demek ki holomorf ve analitik sözcükleri, açık kümeler üzerinde aynı fonksiyonları adlandırır. Bir yönü @cor:cps-analytic-holomorphic, öbür yönü @thm:cif-analytic verir.

## Türevler için formül

@eq:cif-coefficients katsayı formülü, $f^{(n)}(a)$ değerini $a$ çevresindeki bir çember üzerinde integral olarak verir. Aynı argüman, $a$ yerine $z$ çevresindeki açılımla, merkez olmayan noktalar için de bir formül verir.

::: theorem thm:cif-derivative-formula (Türevler için Cauchy formülü)
$f$, $\bar D(a, r)$ kümesini içeren açık bir küme üzerinde holomorf olsun. O zaman her $n \ge 0$ için ve $|z - a| < r$ olan her $z$ için,
$$ f^{(n)}(z) = \frac{n!}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - z)^{n + 1}} \, d\zeta . $$ {#eq:cif-derivatives}
:::

::: proof
$F(z)$, @eq:cif-formula formülünün sağ tarafı olsun. $n = 0$ için ifade @thm:cif-integral-formula teoremidir. İntegralin fark bölümü şudur:
$$ \frac{F(z + h) - F(z)}{h} = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - z - h)(\zeta - z)} \, d\zeta . $$
$h \to 0$ iken integrand, çember üzerinde $f(\zeta)/(\zeta - z)^2$ fonksiyonuna düzgün yakınsar, çünkü $|\zeta - z|$ en az $r - |z - a| > 0$ kalır. Böylece @prop:cint-uniform-limit gereğince $f'(z)$, paydasında kare bulunan integrale eşittir. Aynı adım, $n + 1$ kuvvetli integrale uygulanınca bir sonraki türevi $n + 1$ çarpanıyla verir ve $n$ üzerinden tümevarım ispatı tamamlar.
:::

::: lean thm:cif-derivative-formula
:::

Formül iki biçimde okunabilir. Türevleri bir çember üzerindeki değerlerden hesaplar, integralleri de türevlerden hesaplar. Örneğin şu eşitlikler geçerlidir:
$$ \oint_{|\zeta| = 1} \frac{e^{\zeta}}{\zeta^3} \, d\zeta = \frac{2\pi i}{2!} \, \frac{d^2}{d\zeta^2} e^\zeta \Big|_{\zeta = 0} = \pi i , \qquad \oint_{|\zeta| = 2} \frac{\sin \zeta}{(\zeta - 1)^2} \, d\zeta = 2\pi i \cos 1 . $$

## Taylor serisinin yarıçapı

@thm:cif-analytic, $a$ çevresindeki Taylor serisinin yakınsaklık yarıçapı için bir alt sınır verir: yarıçap, $a$ çevresinde $U$ içinde kalan en büyük diskin yarıçapından küçük değildir. $U \neq \mathbb{C}$ olduğunda bu, $a$'dan $U$'nun tümleyenine olan uzaklıktır. Bir tam fonksiyon için yarıçap $\infty$'dur, bu yüzden $e^z$, $\sin z$ ve her polinomun serisi bütün $\mathbb{C}$ üzerinde yakınsar.

::: example ex:cif-radius ($1/(1 + x^2)$ serisi neden $1$'de durur)
Gerçek sayı doğrusunda $f(x) = 1/(1 + x^2)$ fonksiyonunun her mertebeden türevi vardır ve grafiğinde $|x| = 1$ noktasında bir sorun görünmez. Yine de $0$ çevresindeki $\sum_n (-1)^n x^{2n}$ serisinin yarıçapı $1$'dir. Karmaşık düzlemde nedeni açıktır. $1/(1 + z^2)$ fonksiyonu $\mathbb{C} \setminus \{i, -i\}$ üzerinde holomorftur ve $|\pm i| = 1$'dir. Seri daha büyük bir diskte yakınsayamaz, çünkü bir kuvvet serisi daha küçük kapalı disklerde sınırlıdır, oysa $z \to i$ iken $|f(z)| \to \infty$ olur. $a = 1.5$ çevresinde yarıçap $|1.5 - i| = \sqrt{3.25} \approx 1.80$ olur.
:::

@fig:cif-taylor-disc iki diski gösteriyor. Aynı akıl yürütme birçok durumda yarıçapın kesin değerini verir: $f$, $D(a, R)$ üzerinde holomorfsa ve $C(a, R)$ çemberinin bir noktasının yakınında sınırsızsa, $a$ çevresindeki serisinin yarıçapı tam olarak $R$'dir.

::: figure fig:cif-taylor-disc {fig=n5-cif-taylor-disc width=0.55}
$1/(1 + z^2)$ fonksiyonu, delik olarak çizilen $\pm i$ noktaları dışında holomorftur. Bölgede $0$ çevresindeki en büyük diskin yarıçapı $1$'dir, $1.5$ çevresindeki en büyük diskin, gölgeli olanın, yarıçapı $\sqrt{3.25} \approx 1.80$'dir. Bunlar iki Taylor serisinin yarıçaplarıdır.
:::

::: check chk:cif-taylor
1. $\frac{1}{z^2 - 3z + 2}$ fonksiyonunun $0$, $3i$ ve $1.5$ çevresindeki Taylor serisinin yakınsaklık yarıçapını bulun.
2. $\oint_{|\zeta| = 1} \frac{\cos \zeta}{\zeta^5} \, d\zeta$ integralini hesaplayın.
3. $\mathbb{R}$ üzerinde $|x|^3$ fonksiyonunun iki sürekli türevi vardır. $D(0, r)$ diski üzerinde hiçbir holomorf fonksiyonun bu fonksiyonla $(-r, r)$ aralığında çakışamayacağını açıklayın.
:::
