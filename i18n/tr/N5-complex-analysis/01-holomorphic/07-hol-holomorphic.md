---
title: Holomorf fonksiyonlar
source: content/N5-complex-analysis/01-holomorphic/07-hol-holomorphic.md
source_hash: "9cb3dbd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir noktadaki karmaşık türev pek az şey söyler: $|z|^2$ fonksiyonunun $0$'da karmaşık türevi vardır ve başka hiçbir yerde yoktur. Karmaşık analizin incelediği fonksiyonların, bir açık kümenin her noktasında karmaşık türevi vardır. Bunlar bu kitabın ana konusudur.

::: definition def:hol-holomorphic (Holomorf fonksiyon)
$U \subseteq \mathbb{C}$ açık olsun. Bir $f \colon U \to \mathbb{C}$ fonksiyonu, $U$'nun her noktasında karmaşık türevlenebilir ise $f$'ye $U$ üzerinde **holomorf fonksiyon** (holomorphic function) denir. $U$ üzerindeki holomorf fonksiyonların kümesini $H(U)$ ile yazarız. Bir fonksiyon, bir $D(a, r)$ diski üzerinde holomorf ise $a$ noktasında holomorftur.
:::

::: lean def:hol-holomorphic
:::

::: definition def:hol-entire (Tam fonksiyon)
Bütün $\mathbb{C}$ üzerinde holomorf olan bir fonksiyona **tam fonksiyon** (entire function) denir.
:::

::: lean def:hol-entire
:::

Polinomlar tam fonksiyondur ve $p/q$ rasyonel fonksiyonu, $q \neq 0$ olan açık küme üzerinde holomorftur. @ex:hol-exponential-cr örneğindeki fonksiyon bir tam fonksiyondur. @prop:hol-rules gereğince, holomorf fonksiyonların toplamları, çarpımları ve bileşkeleri holomorftur. Paydasının sıfırı olmayan bölümler de holomorftur. Böylece $H(U)$ bir halkadır ve $\mathbb{C}$ üzerinde bir vektör uzayıdır. @sec:hol-complex-derivative gereğince, $\bar z$, $\operatorname{Re} z$ ve $|z|$ fonksiyonları hiçbir açık küme üzerinde holomorf değildir.

## Sabit fonksiyonlar

Bir aralıkta türevi $0$ olan bir gerçek fonksiyon, ortalama değer teoremi gereğince sabittir. Düzlemde aralık bir bölgeye dönüşür ve ispat @prop:hol-region-polygonal içindeki yollar boyunca ilerler.

::: theorem thm:hol-zero-derivative (Bir bölgede sıfır türev)
$U$ bir bölge olsun ve $f \in H(U)$, $U$ üzerinde $f' = 0$ olsun. O zaman $f$ sabittir.
:::

::: proof
$f = u + iv$ yazalım. @thm:hol-cauchy-riemann gereğince $u_x + i v_x = f' = 0$ ve $v_y - i u_y = f' = 0$ olur, dolayısıyla $u$ ve $v$'nin dört kısmi türevinin hepsi $U$ üzerinde sıfırdır. $[p, q]$, $U$ içinde gerçek eksene paralel bir doğru parçası olsun. Bu parça üzerinde $u$, türevi $u_x = 0$ olan bir $x$ fonksiyonudur. Bu yüzden N1'deki ortalama değer teoremi gereğince $u(p) = u(q)$ olur. Aynısı $v$ için de geçerlidir. Sanal eksene paralel doğru parçaları için $u_y = v_y = 0$ kullanırız. @prop:hol-region-polygonal gereğince, $U$'nun herhangi iki noktası bu türden doğru parçalarından oluşan bir yolla birleştirilir. Böylece $f$ her iki noktada da aynı değeri alır.
:::

::: lean thm:hol-zero-derivative
:::

Bölge olması önemlidir: @ex:hol-not-region örneğindeki fonksiyon için $f' = 0$ olduğu hâlde fonksiyon sabit değildir. @thm:hol-zero-derivative teoreminin birçok sonucu vardır, çünkü bir holomorf fonksiyon üzerindeki birçok koşul türevinin sıfır olmasını zorunlu kılar.

::: proposition prop:hol-modulus-constant (Sabit modül ya da gerçek kısım)
$U$ bir bölge olsun ve $f \in H(U)$ olsun. $U$ üzerinde $\operatorname{Re} f$, $\operatorname{Im} f$ ya da $|f|$ sabitse $f$ sabittir.
:::

::: proof
$f = u + iv$ yazalım. $u$ sabit ise $u_x = u_y = 0$ olur. Bu yüzden @eq:hol-cauchy-riemann gereğince $v_y = 0$ ve $v_x = 0$ olur ve $f' = u_x + i v_x = 0$ çıkar. @thm:hol-zero-derivative teoremini uygulayın. $v$ durumu aynıdır.

$U$ üzerinde $|f|^2 = u^2 + v^2 = c$ olsun. $c = 0$ ise $f = 0$ olur. Aksi hâlde $x$ ve $y$'ye göre türev alın ve @eq:hol-cauchy-riemann ile $v_x$ yerine $-u_y$, $v_y$ yerine $u_x$ koyun:
$$ u u_x - v u_y = 0, \qquad v u_x + u u_y = 0 . $$
Bu, determinantı $u^2 + v^2 = c \neq 0$ olan, $(u_x, u_y)$ için bir doğrusal denklem sistemidir. Böylece $U$ üzerinde $u_x = u_y = 0$ olur ve $u$, ilk durumdaki gibi @thm:hol-zero-derivative uygulanarak sabit bulunur.
:::

::: lean prop:hol-modulus-constant
:::

Dolayısıyla bir bölgede değerleri bir çember üzerinde olan holomorf fonksiyon sabittir. @exr:hol-line-constant aynı sonucu bir doğru üzerindeki değerler için gösterir. Bir bölgede gerçek değerli bir holomorf fonksiyon sabittir. Holomorf fonksiyonlar, gerçek türevlenebilir fonksiyonların olmadığı bir biçimde katıdır.

## Harmonik gerçek ve sanal kısımlar

$f = u + iv$, $U$ üzerinde holomorf olsun ve şimdilik $u$ ile $v$'nin sürekli ikinci kısmi türevleri olduğunu varsayalım. @eq:hol-cauchy-riemann içindeki birinci denklemin $x$'e göre, ikincisinin $y$'ye göre türevini alın:
$$ u_{xx} = v_{yx}, \qquad u_{yy} = -v_{xy} . $$
$v$'nin karışık kısmi türevleri Schwarz teoremi (@thm:schwarz) gereğince eşittir, dolayısıyla $u_{xx} + u_{yy} = 0$ olur. Aynı argüman $v$ için de işler.

::: corollary cor:hol-harmonic-parts (Gerçek ve sanal kısımlar harmoniktir)
$f = u + iv \in H(U)$ olsun ve $u$ ile $v$'nin sürekli ikinci kısmi türevleri olduğunu varsayalım. O zaman $u$ ve $v$, $U$ üzerinde harmoniktir: her biri, N2'deki anlamda (@def:harmonic) $\Delta u = \Delta v = 0$ olan bir [[harmonic-function|harmonik fonksiyondur]].
:::

::: lean cor:hol-harmonic-parts
:::

Bölüm 4, ikinci türevlerle ilgili varsayımın her holomorf fonksiyon için geçerli olduğunu gösterir: bir holomorf fonksiyonun her mertebeden türevi vardır. O zaman her holomorf fonksiyonun gerçek kısmı harmoniktir. Bölüm 8 ters yöne gider ve bir disk üzerinde harmonik bir $u$ için, $u + iv$ holomorf olacak şekilde harmonik bir $v$ bulur.

::: example ex:hol-find-conjugate (Gerçek kısmı verilen bir holomorf fonksiyon)
$u = x^2 - y^2 + x$ olsun; bu fonksiyon harmoniktir. $v_y = u_x = 2x + 1$ ve $v_x = -u_y = 2y$ olacak şekilde bir $v$ arıyoruz. Birinci denklem $v = 2xy + y + g(x)$ verir. İkinci denklem de $2y + g'(x) = 2y$ verir, yani $g$ bir $C$ sabitidir. O zaman $u + iv = z^2 + z + iC$ olur.
:::

::: check chk:hol-holomorphic
1. $f(z) = 1/(z^2 + 1)$ hangi açık küme üzerinde holomorftur?
2. $f$ bir bölgede holomorf olsun ve $f^2$ sabit olsun. $f$'nin sabit olduğunu gösterin.
3. $u = x^2 + y^2$ bir holomorf fonksiyonun gerçek kısmı mıdır?
:::
