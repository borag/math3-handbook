---
title: "Yeniden simit"
source: content/G6-riemann-surfaces/07-abel-jacobi/01-ajac-torus.md
source_hash: "767d03b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5 bir simit üzerindeki esas bölenleri grup işlemiyle betimledi. Bu kısım aynı şeyi $dz$'nin integralleriyle, her kompakt yüzey üzerinde anlamlı olan bir biçimde söyler.

## İntegral olarak noktalar

$\Lambda \subset \mathbb{C}$ bir kafes ve $X = \mathbb{C}/\Lambda$ olsun. Bir $p_0 = [z_0]$ başlangıç noktasını sabit tutun. $\gamma$, $p_0$'dan bir $p$ noktasına bir yol olsun. $\mathbb{C}$'ye $z_0$'da başlayan yükseltmesi, $[z] = p$ olan bir $z$'de biter ve $\int_\gamma dz = z - z_0$'dır. $p_0$'dan $p$'ye başka bir yol, başka bir uç noktası olan bir yükseltme verir ve uç noktaların farkı $\Lambda$'nın bir elemanıdır. Demek ki
$$ A(p) = \int_{p_0}^p dz \bmod \Lambda $$ {#eq:ajac-torus-map}
sınıfı yola bağlı değildir ve $\mathbb{C}/\Lambda$ grubunda $A(p) = p - p_0$'dır. $p_0 = [0]$ ile $A$ dönüşümü $X$'in birim dönüşümüdür.

Şimdi $D = \sum_i n_i [a_i]$, $X$ üzerinde derecesi $0$ olan bir bölen olsun. @prop:divl-torus-classes gereğince bu bölen ancak ve ancak $\mathbb{C}/\Lambda$'da $\sum_i n_i a_i = 0$ ise esastır. @eq:ajac-torus-map gereğince bu şunu söyler:
$$ \sum_i n_i \int_{p_0}^{[a_i]} dz \in \Lambda . $$ {#eq:ajac-torus-abel}
$\sum_i n_i = 0$ olduğundan başlangıç noktasının önemi yoktur. $\Lambda$ kümesi de bir integraller kümesidir: $dz$'nin kapalı yollar boyunca periyotlarının kümesidir (@ex:sdf-torus-periods). Demek ki @eq:ajac-torus-abel yalnızca $dz$'nin integrallerinden söz eder.

## Cins $g$'de soru

$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi ve $\omega_1, \dots, \omega_g$, $\Omega(X)$'in bir tabanı olsun (@thm:hodg-dimension). Bir $\gamma$ yolu için $\big( \int_\gamma \omega_1 , \dots , \int_\gamma \omega_g \big) \in \mathbb{C}^g$ vektörünü alırız. Uçları aynı olan iki yol, farkları kapalı bir yolun vektörü olan vektörler verir. @thm:sdf-period-map gereğince kapalı bir yolun vektörü yalnızca yolun $H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$'deki sınıfına bağlıdır. Geriye üç soru kalır.

1. Kapalı yolların vektörleri $\mathbb{C}^g = \mathbb{R}^{2g}$'de bir kafes oluşturmalıdır. Kısım 7.2, 7.3 ve 7.4 bunu gösterir.
2. Derecesi $0$ olan bir bölen, ancak ve ancak karşılık gelen vektörler toplamı bu kafeste ise esas olmalıdır. Bu, Kısım 7.5'teki Abel teoremidir.
3. $\mathbb{C}^g$'deki her vektör, kafes modülünde, derecesi $0$ olan bir bölenin vektörü olmalıdır. Bu, Jacobi'nin ters çevirme problemidir ve Kısım 7.6 onu çözer.

$g = 0$ için sıfırdan farklı holomorf diferansiyel yoktur, $\mathbb{C}^0$ bir noktadır ve bütün koşullar boştur. İkinci sorunun öngördüğü gibi, $\mathbb{P}^1$ üzerinde derecesi $0$ olan her bölen esastır (@prop:divl-sphere-classes).

::: example ex:ajac-half-periods ($y^2 = x^5 - 1$ üzerinde yarım periyotlar)
$X$, $\omega_1 = dx/y$ ve $\omega_2 = x \, dx/y$ ile, cinsi $2$ olan $y^2 = x^5 - 1$ yüzeyi olsun. $\zeta = e^{2 \pi i/5}$ olsun ve $p = (1, 0)$ ile $q = (\zeta, 0)$ iki dallanma noktası olsun. $1$'den $\zeta$'ya doğru parçasını, $X$ üzerinde $p$'den $q$'ya bir $\gamma$ yoluna yükseltin. Doğru parçasının öteki yükseltmesi, $\sigma(x, y) = (x, -y)$ ile, $\sigma \circ \gamma$'dır. $\sigma^* \omega_j = - \omega_j$ olduğundan $\int_{\sigma \circ \gamma} \omega_j = - \int_\gamma \omega_j$'dir. Demek ki $\gamma$'yı izleyen ve $\sigma \circ \gamma$ boyunca geri dönen kapalı yolun integrali, iki $j$ için birden, $2 \int_\gamma \omega_j$'dir. Bu, ikinci soruya uyar, çünkü $2q - 2p$, $(x - \zeta)/(x - 1)$'in bölenidir. $q - p$ böleni esas değildir, çünkü tek bir basit kutbu olan bir fonksiyon yalnızca $\mathbb{P}^1$ üzerinde vardır (@cor:brc-simple-pole).
:::

Bir sonraki kısım, $H_1(X, \mathbb{Z})$'nin bir tabanını kurmak için, iki dal noktası arasındaki doğru parçalarının üzerindeki böyle kapalı yolları kullanır.

::: check chk:ajac-torus
1. $\Lambda = \mathbb{Z} + i \mathbb{Z}$ ve $D = [\frac{1}{2}] + [\frac{i}{2}] - 2 [a]$ olsun. $D$ hangi $a$'lar için esastır?
2. @eq:ajac-torus-abel içindeki toplam neden $p_0$'a bağlı değildir? Derecesi $1$ olan bir bölen için ne değişir?
3. @ex:ajac-half-periods örneğindeki noktalar için, böleni $5q - 5p$ olan bir fonksiyon bulun ya da böyle bir fonksiyonun olmadığını gösterin.
:::
