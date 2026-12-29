---
title: Abel ve Plana'nın formülü
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/08-eums-abel-plana.md
source_hash: "842a053e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün düzeltmelerin yerine bir integral

Önceki kısmın konturları 0'dan sonsuza bir toplam için de işe yarar. Konturun şimdi sanal eksen üzerinde bir kenarı vardır ve bu kenar yeni bir integral verir. Bu integral bütün düzeltmelerin yerini alır ve hiçbir şey ıraksamaz.

::: theorem thm:eums-abel-plana (Abel-Plana formülü) {lean="none: Mathlib has no Abel-Plana formula"}
$f$, $\operatorname{Re} z \ge 0$ kapalı yarı düzlemini içeren açık bir kümede holomorf olsun. Şunu sağlayan $C \ge 0$ ve $\delta > 0$ sabitlerinin bulunduğunu varsayın:
$$ |f(z)| \le C \, (1 + |z|)^{-1-\delta} \, e^{2\pi |\operatorname{Im} z|} \qquad \text{şu değerler için: } \operatorname{Re} z \ge 0 . $$ {#eq:eums-abel-plana-growth}
O zaman
$$ \sum_{n=0}^{\infty} f(n) = \int_0^\infty f(x) \, dx + \frac{f(0)}{2} + i \int_0^\infty \frac{f(iy) - f(-iy)}{e^{2\pi y} - 1} \, dy , $$ {#eq:eums-abel-plana}
burada toplam ve iki integral mutlak yakınsar.
:::

Bu, **Abel-Plana formülü**dür (Abel-Plana formula).

::: proof
Plan, $1, \dots, N$ üzerinden toplamı, 0'da küçük bir girintisi olan bir dikdörtgen üzerinde bir integral olarak yazmaktır. Alt ve üst yarıyı @thm:eums-trapezoid-periodic ispatındaki gibi ele alırız. Sonra girinti büzülür, yatay kenarlar sonsuza gider ve en son sağ kenar da aynısını yapar.

*Yakınsaklık.* Gerçek eksende $|f(x)| \le C (1 + x)^{-1-\delta}$'dır, dolayısıyla toplam ve birinci integral mutlak yakınsar. $f(iy) - f(-iy)$ farkı $y \to 0$ iken $O(y)$'dir ve $e^{2\pi y} - 1 \ge 2\pi y$'dir. Demek ki son integrand 0'ın yakınında sınırlıdır. $y \ge 1$ için en çok bir sabit çarpı $(1 + y)^{-1-\delta}$'dır.

*Kontur.* $N \ge 1$ bir tam sayı, $Y > 0$ ve $0 < \varepsilon < \min(1, Y)$ olsun. $R$, $|z| < \varepsilon$ yarım diski çıkarılmış $0 \le \operatorname{Re} z \le N + \frac12$, $|\operatorname{Im} z| \le Y$ dikdörtgeni olsun. $g(z) = \frac{1}{e^{2\pi i z} - 1}$ fonksiyonunun $R$ içinde, rezidüleri $\frac{1}{2\pi i}$ olan $1, \dots, N$ kutupları vardır; sınırın üzerinde kutbu yoktur. Demek ki $\sum_{n=1}^{N} f(n)$, $f g$'nin $\partial R$ üzerindeki integralidir. $\varepsilon$ ve $N + \frac12$ noktaları $\partial R$'yi, $\varepsilon$'dan $N + \frac12$'ye giden bir $L_-$ alt parçasına ve $N + \frac12$'den $\varepsilon$'a giden bir $L_+$ üst parçasına böler. $L_+$ üzerinde @eq:eums-two-sides özdeşliğinden $g(z) = -1 - \frac{1}{e^{-2\pi i z} - 1}$ eşitliğini kullanırız. Cauchy teoremi gereğince $-f$'nin $L_+$ üzerindeki integrali $\int_\varepsilon^{N + 1/2} f(x) \, dx$'tir. Demek ki
$$ \sum_{n=1}^{N} f(n) = \int_\varepsilon^{N + 1/2} f(x) \, dx + \int_{L_-} \frac{f(z)}{e^{2\pi i z} - 1} \, dz - \int_{L_+} \frac{f(z)}{e^{-2\pi i z} - 1} \, dz . $$ {#eq:eums-abel-plana-contour}

*Girinti.* 0'ın yakınında iki kesir $\frac{f(0)}{2\pi i z}$ ve $-\frac{f(0)}{2\pi i z}$ artı sınırlı fonksiyonlardır. İki çeyrek çember de saat yönünde dolanılır, dolayısıyla her birinde $\int \frac{dz}{z} = -\frac{\pi i}{2}$'dir. $\varepsilon \to 0$ iken @eq:eums-abel-plana-contour içinde alttaki $-\frac14 f(0)$ verir. Üstteki $-\big( +\frac14 f(0) \big)$ verir. İkisi birlikte $-\frac12 f(0)$'dır.

*Sanal eksen.* $L_-$ üzerinde, $y$ sayısı $\varepsilon$'dan $Y$'ye giderek, $z = -iy$ ve $dz = -i \, dy$'dir. $L_+$ üzerinde, $y$ sayısı $Y$'den $\varepsilon$'a giderek, $z = iy$ ve $dz = i \, dy$'dir. İki durumda da payda $e^{2\pi y} - 1$'dir. Demek ki bu kenarların katkısı şudur:
$$ i \int_\varepsilon^Y \frac{f(iy) - f(-iy)}{e^{2\pi y} - 1} \, dy , $$
ve $\varepsilon \to 0$ ve $Y \to \infty$ için bu, @eq:eums-abel-plana içindeki son integrale yakınsar.

*Yatay kenarlar.* Onların üzerinde paydalar mutlak değerce en az $e^{2\pi Y} - 1$ ve $|f(z)| \le C (1 + Y)^{-1-\delta} e^{2\pi Y}$'dir. Uzunluk $N + \frac12$'dir. Demek ki sabit $N$ için integraller $Y \to \infty$ iken 0'a yakınsar.

*Sağ kenar.* $y \ge 0$ ile $z = N + \frac12 \pm iy$ için payda $-e^{2\pi y} - 1$'dir. @eq:eums-abel-plana-growth gereğince kesir mutlak değerce en çok $C (1 + |z|)^{-1-\delta}$'dır ve $|z| \ge \frac12 (N + y)$'dir. Demek ki bu kenarın iki parçası en çok şunu verir:
$$ 2C \int_0^\infty \Big( 1 + \frac{N + y}{2} \Big)^{-1-\delta} dy = \frac{4C}{\delta} \Big( 1 + \frac N2 \Big)^{-\delta} . $$ {#eq:eums-abel-plana-right}
Bu, $N \to \infty$ iken 0'a yakınsar. @eq:eums-abel-plana-contour içinde önce $\varepsilon \to 0$, sonra $Y \to \infty$, sonra $N \to \infty$ alır ve iki tarafa $f(0)$ ekleriz.
:::

$\delta > 0$ koşulu iki kez kullanılır: toplamın ve integrallerin yakınsaklığı için ve dikdörtgenin sağ kenarı için. @exr:eums-abel-plana-sharp alıştırması, $\delta = 0$ için toplam ve integraller yakınsasa bile formülün yanlış olabileceğini gösterir. Oradaki fonksiyon, düşey yönde @eq:eums-abel-plana-growth sınırının izin verdiği en büyük büyümeye sahiptir ve dikdörtgenin sağ kenarının bütün $N$'ler için bir katkısı kalır.

::: example ex:eums-abel-plana-zeta (Karelerin terslerinin toplamı)
$f(z) = \frac{1}{(1 + z)^2}$ olsun. $\operatorname{Re} z \ge 0$ için $|1 + z|^2 \ge 1 + |z|^2 \ge \frac12 (1 + |z|)^2$'dir, dolayısıyla @eq:eums-abel-plana-growth, $C = 2$ ve $\delta = 1$ ile geçerlidir. Sol taraf $\zeta(2)$, birinci integral 1'dir ve
$$ i \big( f(iy) - f(-iy) \big) = i \, \frac{(1 - iy)^2 - (1 + iy)^2}{(1 + y^2)^2} = \frac{4y}{(1 + y^2)^2} . $$
Demek ki
$$ \zeta(2) = \frac32 + \int_0^\infty \frac{4y}{(1 + y^2)^2 (e^{2\pi y} - 1)} \, dy . $$
Sayısal integrasyon bu integral için $0.1449340668$ verir ve toplam $\frac{\pi^2}{6} = 1.6449340668$'dir.
:::

$f(z) = (1 + z)^{-s}$ ve $\operatorname{Re} s > 1$ ile aynı hesap Hermite'in bir formülünü verir:
$$ \zeta(s) = \frac12 + \frac{1}{s - 1} + 2 \int_0^\infty \frac{\sin(s \arctan y)}{(1 + y^2)^{s/2} (e^{2\pi y} - 1)} \, dy . $$ {#eq:eums-hermite}
İntegral her karmaşık $s$ için yakınsar. @thm:eums-zeta ispatındaki gibi, birim aralıklar üzerindeki integrallerin bir toplamı olarak $s$'nin bir tam fonksiyonudur. Demek ki formül bütün $s \ne 1$ için geçerlidir. Bu, devamın üçüncü bir kuruluşudur ve bütün düzlemde bir anda çalışır. $s = 0$ için integrand 0'dır ve $\zeta(0) = \frac12 - 1 = -\frac12$'dir.

## Düzeltmeler nasıl geri gelir

$f$'nin 0'daki Taylor serisi şunu verir:
$$ i \big( f(iy) - f(-iy) \big) = -2 \sum_{j=1}^{\infty} \frac{(-1)^{j-1} f^{(2j-1)}(0)}{(2j - 1)!} \, y^{2j-1} $$
Bu, küçük $y$ için geçerlidir. $\frac{1}{e^{2\pi y} - 1} = \sum_{k \ge 1} e^{-2\pi k y}$ açılımı, @thm:fub-tonelli ve @eq:eums-bernoulli-size ile, şunu verir:
$$ \int_0^\infty \frac{y^{2j-1}}{e^{2\pi y} - 1} \, dy = \frac{(2j - 1)!}{(2\pi)^{2j}} \, \zeta(2j) = \frac{(-1)^{j-1} B_{2j}}{4j} , \qquad j \ge 1 . $$ {#eq:eums-bose-integral}
Taylor serisinin terim terim integralini alırsak sonuç $-\sum_j \frac{B_{2j}}{(2j)!} f^{(2j-1)}(0)$'dır. Bunlar @eq:eums-tail içindeki düzeltmelerin 0 noktasındaki değerleridir. Bu adıma genel olarak izin yoktur, çünkü Taylor serisi yalnızca küçük $y$ için yakınsar; bu yüzden düzeltme serisi ıraksayabilir. Abel ve Plana'nın formülündeki integralde bu sorun yoktur. O, düzeltmelerin ulaşmaya çalıştığı kesin değerdir.

::: check chk:eums-abel-plana
1. $c > 0$ ile $f(z) = e^{-cz}$ için @thm:eums-abel-plana teoremini kullanarak $\frac{1}{1 - e^{-c}} - \frac1c - \frac12$'yi bir integral olarak yazın.
2. Teorem $f(z) = \frac{1}{1 + z}$ için neden kullanılamaz?
3. $\int_0^\infty \frac{y}{e^{2\pi y} - 1} \, dy$ integralini bulun.
:::
