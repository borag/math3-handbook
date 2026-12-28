---
title: Harmonik eşlenikler
source: content/N5-complex-analysis/08-harmonic/01-harm-conjugates.md
source_hash: "b61ffcb0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2'de, bir $U \subseteq \mathbb{R}^2$ açık kümesi üzerinde $C^2$ sınıfından bir $u$ fonksiyonu, $\Delta u = u_{xx} + u_{yy} = 0$ olduğunda harmoniktir (@def:harmonic). $\mathbb{R}^2$ ile $\mathbb{C}$'yi özdeşleştiririz ve $z = x + iy$ için $u(z) = u(x, y)$ yazarız. Bu bölümde harmonik fonksiyonlar gerçek değerlidir.

Bölüm 1, harmonik fonksiyonları holomorf fonksiyonların kısımları arasında buldu (@cor:hol-harmonic-parts). Bu kısım soruyu tersine çevirir: hangi harmonik fonksiyonlar holomorf bir fonksiyonun gerçek kısmıdır?

## Gerçek kısımlar harmoniktir

::: definition def:harm-conjugate (Harmonik eşlenik)
$u$, bir $U$ açık kümesi üzerinde harmonik olsun. $U$ üzerinde $u + iv$ holomorf olduğunda, $U$ üzerindeki harmonik bir $v$ fonksiyonuna $u$'nun **harmonik eşlenik**i (harmonic conjugate) denir.
:::

::: lean def:harm-conjugate
:::

Cauchy-Riemann denklemleri gereğince, $v$ ancak ve ancak $U$ üzerinde $u_x = v_y$ ve $u_y = -v_x$ ise $u$'nun harmonik eşleniğidir.

::: theorem thm:harm-real-part (Gerçek ve sanal kısımlar)
$f = u + iv$, bir $U$ açık kümesi üzerinde holomorf olsun. O zaman $u$ ve $v$, $U$ üzerinde harmoniktir, $v$, $u$'nun harmonik eşleniğidir ve $-u$, $v$'nin harmonik eşleniğidir.
:::

::: proof
@thm:cif-analytic gereğince $f$'nin her mertebeden türevi vardır, bu yüzden $u$ ve $v$, $C^\infty$ sınıfındandır. Sonra @cor:hol-harmonic-parts bunların harmonik olduğunu gösterir. $-if = v - iu$ fonksiyonu holomorftur, bu yüzden $-u$, $v$'nin harmonik eşleniğidir.
:::

::: lean thm:harm-real-part
:::

Bir bölge üzerindeki harmonik eşlenik, eklenen bir sabit farkıyla tektir. $v_1$ ve $v_2$, $u$'nun harmonik eşlenikleri ise $(u + iv_1) - (u + iv_2) = i(v_1 - v_2)$ fonksiyonu, gerçek kısmı $0$ olan holomorf bir fonksiyondur, bu yüzden @prop:hol-modulus-constant gereğince sabittir.

Holomorf bir fonksiyonun gerçek ve sanal kısımları dik açıyla kesişir. Cauchy-Riemann denklemleri $\nabla u \cdot \nabla v = u_x v_x + u_y v_y = -u_x u_y + u_y u_x = 0$ verir. Yani $f' \ne 0$ olan yerlerde $u$'nun seviye eğrileri, $v$'nin seviye eğrilerini dik açıyla keser.

## Basit bağlantılı bölgelerde varlık

::: theorem thm:harm-conjugate-exists (Harmonik eşleniğin varlığı) {lean="none: this library has the statement only for a disc, not for a simply connected region"}
$U$ basit bağlantılı bir bölge ve $u$, $U$ üzerinde harmonik olsun. O zaman $u$'nun $U$ üzerinde bir harmonik eşleniği vardır. Yani $U$ üzerinde holomorf bir $f$ fonksiyonu için $u = \operatorname{Re} f$ olur ve $f$, eklenen bir sanal sabit farkıyla tektir.
:::

::: proof
$g = u_x - i u_y$ olsun. Gerçek kısmı $u_x$ ve sanal kısmı $-u_y$'nin sürekli kısmi türevleri vardır ve bunlar Cauchy-Riemann denklemlerini sağlar:
$$ (u_x)_x = u_{xx} = -u_{yy} = (-u_y)_y , \qquad (u_x)_y = u_{xy} = u_{yx} = -(-u_y)_x . $$
@thm:hol-cr-sufficient gereğince $g$, $U$ üzerinde holomorftur. @thm:cint-simply-connected gereğince $g$'nin $U$ üzerinde bir ilkeli $F = U_1 + iV_1$ vardır. $F$ için Cauchy-Riemann denklemleri $F' = \partial_x U_1 - i \, \partial_y U_1$ verir. $F' = g$ olduğundan $\nabla U_1 = \nabla u$ buluruz, bu yüzden $U_1 - u$, $U$ bölgesi üzerinde bir $c$ sabitidir. O zaman $f = F - c$ holomorftur ve $\operatorname{Re} f = u$ olur, $v = \operatorname{Im} f$ ise bir harmonik eşleniktir.
:::

İspat bir tariftir. Aranan $f$'nin türevi $u_x - iu_y$'dir ve $f$, bunun bir ilkelidir. @ex:hol-find-conjugate içinde aynı ilkeli $x$ ve $y$ üzerinden integral alarak bulmuştuk.

Bir disk yıldız biçimlidir, bu yüzden teorem her diskte geçerlidir. Bu nedenle her harmonik fonksiyon, her noktanın yakınında holomorf bir fonksiyonun gerçek kısmıdır. @thm:cif-analytic ile birlikte bu, tanımdan açık olmayan bir sonuç verir: her harmonik fonksiyon $C^\infty$ sınıfındandır.

::: example ex:harm-conjugate-polynomial (Bir üçüncü dereceden polinom)
$u = x^3 - 3xy^2$ olsun, yani $\Delta u = 6x - 6x = 0$. O zaman $g = u_x - iu_y = 3x^2 - 3y^2 + 6ixy = 3z^2$ olur, bir ilkeli $z^3$'tür ve $v = 3x^2 y - y^3$ bulunur. Gerçekten de $z^3 = (x^3 - 3xy^2) + i(3x^2 y - y^3)$.
:::

## Modülün logaritması

$U$ üzerindeki varsayım gereklidir. $u = \log |z| = \frac{1}{2} \log(x^2 + y^2)$ fonksiyonu $\mathbb{C} \setminus \{0\}$ üzerinde harmoniktir. Yarıklı düzlem üzerinde esas logaritmanın gerçek kısmıdır (@def:cps-principal-log). Ama delinmiş düzlemin tamamında harmonik eşleniği yoktur.

::: example ex:harm-log-modulus ($\log |z|$ için eşlenik yoktur)
$v$'nin, $\mathbb{C} \setminus \{0\}$ üzerinde $\log |z|$'nin bir harmonik eşleniği olduğunu varsayalım ve $f = \log |z| + iv$ alalım. Yukarıdaki ispattaki gibi,
$$ f'(z) = u_x - iu_y = \frac{x - iy}{x^2 + y^2} = \frac{\bar z}{|z|^2} = \frac{1}{z} . $$
Yani $f$, delinmiş düzlemde $1/z$'nin bir ilkelidir ve $\oint_{|z| = 1} dz/z = 0$ olur. Ama bu integral @prop:cint-circle-powers gereğince $2\pi i$'dir. Bu yüzden böyle bir $v$ yoktur.
:::

Her yarıklı düzlemde, argümanın sürekli bir seçimiyle $\arg z$ fonksiyonu, $\log |z|$'nin bir harmonik eşleniğidir. Orijin çevresinde $\arg z$, $2\pi$ kadar artar ve delinmiş düzlemin tamamında sürekli bir seçim yoktur. @fig:harm-conjugate, iki fonksiyonun seviye eğrilerini gösteriyor.

::: figure fig:harm-conjugate {fig=n5-harm-conjugate width=0.45}
$\log |z|$'nin seviye eğrileri olan $|z| = 0.5, 1, 1.5, 2$ çemberleri ve $\arg z$'nin seviye eğrileri olan $k\pi/6$ açılarındaki ışınlar. Dik açıyla kesişirler. Kesikli çizilen negatif gerçek eksen çıkarılmış yarıklı düzlemde $\operatorname{Arg} z$, $\log |z|$'nin bir harmonik eşleniğidir. Yarığın bir yanından öbür yanına geçerken $2\pi$ kadar sıçrar.
:::

Basit bağlantılı olmayan bir bölgede de eşlenik bulunabilir. $\mathbb{C} \setminus \{0\}$ üzerinde $u = x/(x^2 + y^2) = \operatorname{Re}(1/z)$ fonksiyonunun eşleniği $-y/(x^2 + y^2)$'dir. Teorem, gerekli olmayan ama yeterli olan bir koşul verir.

::: check chk:harm-conjugates
1. $\mathbb{C}$ üzerinde $u = e^x \cos y$ fonksiyonunun bir harmonik eşleniğini bulun.
2. $u = x^2 + y^2$, bir disk üzerinde holomorf bir fonksiyonun gerçek kısmı mıdır?
3. $\log |z - 1| - \log |z + 1|$ fonksiyonunun, gerçek eksenin $[-1, 1]$ doğru parçası çıkarılmış düzlemde bir harmonik eşleniği olduğunu gösterin. İpucu: $(z - 1)/(z + 1)$ hangi noktalarda $(-\infty, 0]$ içinde değer alır?
:::
