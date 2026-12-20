---
title: Düzlemin dönmeleri
source: content/S23-vectors-and-complex-numbers/08-polar-form/04-rotations.md
source_hash: "f51dc70a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemin bir dönmesi, her noktayı sabit bir merkez etrafında sabit bir açı kadar döndürür. Merkeze olan uzaklıklar aynı kalır. $0$ etrafındaki dönmeler birer çarpmadır, başka merkezler etrafındaki dönmeler için bir adım daha gerekir.

## Orijin etrafında dönmeler

$u = \cos\alpha + i\sin\alpha$ olsun. O zaman $|u| = 1$ olur ve $\arg u$ ile $\alpha$ arasındaki fark $2\pi$'nin bir katıdır. @thm:polar-product gereğince $u$ ile çarpmak her $z$ sayısını $0$ etrafında $\alpha$ kadar döndürür ve uzatmaz. Buna göre $0$ etrafında $\alpha$ kadar dönme şudur:
$$ z \mapsto uz, \qquad u = \cos\alpha + i\sin\alpha. $$
$0$ etrafında art arda iki dönme, önce $\alpha$ kadar sonra $\beta$ kadar, $\alpha + \beta$ kadar bir dönme verir. Sayılarla: $(\cos\beta + i\sin\beta)(\cos\alpha + i\sin\alpha) = \cos(\alpha + \beta) + i\sin(\alpha + \beta)$.

::: example ex:polar-rotate-origin
$z = 4 + 2i$ sayısını $0$ etrafında $\pi/3$ kadar döndürün. $u = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ ile şunu buluruz:
$$ uz = \left(\tfrac{1}{2} + \tfrac{\sqrt{3}}{2}\,i\right)(4 + 2i) = (2 - \sqrt{3}) + (1 + 2\sqrt{3})i. $$
Kontrol edin: $|uz|^2 = (2 - \sqrt{3})^2 + (1 + 2\sqrt{3})^2 = 7 - 4\sqrt{3} + 13 + 4\sqrt{3} = 20 = |z|^2$.
:::

## Herhangi bir merkez etrafında dönmeler

Bir $c$ noktası etrafında dönmek için $c$'yi $0$'a taşırız, $0$ etrafında döneriz ve $0$'ı yeniden $c$'ye taşırız (@fig:polar-rotate-about).

::: proposition prop:polar-rotate-about (Bir merkez etrafında dönme)
$c$ noktası etrafında $\alpha$ açısı kadar dönme, $z$ sayısını şuna gönderir:
$$ z' = c + u(z - c), \qquad u = \cos\alpha + i\sin\alpha. $$ {#eq:polar-rotate-about}
:::

::: proof
Dönme, $c$'ye olan uzaklığı korur ve $c$'den $z$'ye giden oku $\alpha$ kadar döndürür. $c$'den $z$'ye giden ok $z - c$ karmaşık sayısıdır, $c$'den $z'$'ye giden ok ise $z' - c$ sayısıdır. Yani $z' - c$, $z - c$ sayısının $0$ etrafında $\alpha$ kadar döndürülmüş hâlidir, yani $z' - c = u(z - c)$.
:::

::: lean prop:polar-rotate-about
:::

::: figure fig:polar-rotate-about {fig=s23-polar-rotate-about width=0.95}
$c = 3 + 2i$ etrafında $\pi/2$ kadar dönme, $z = 5 + 3i$ sayısına uygulanmıştır. (a) $c$'yi $0$'a taşıyın: $z - c = 2 + i$. (b) $0$ etrafında döndürün: $i(z - c) = -1 + 2i$. (c) $0$'ı yeniden $c$'ye taşıyın: $z' = c + i(z - c) = 2 + 4i$.
:::

::: example ex:polar-rotate
$z = 5 + 3i$ sayısını $c = 3 + 2i$ etrafında $\pi/2$ kadar döndürün. Burada $u = i$, $z - c = 2 + i$ ve $i(2 + i) = -1 + 2i$ olur. Böylece $z' = 3 + 2i + (-1 + 2i) = 2 + 4i$ bulunur. Kontrol edin: $|z' - c| = |-1 + 2i| = \sqrt{5} = |z - c|$.
:::

$c$ etrafındaki yarım dönüş ($u = -1$), $z$ sayısını $c - (z - c) = 2c - z$ sayısına gönderir. Bu, $c$ noktasına göre yansımadır ve $c$, $z$ ile $2c - z$ sayılarının orta noktasıdır.

## Kareler ve eşkenar üçgenler

Dönmeler, düzgün şekillerin köşelerini çabucak verir.

::: example ex:polar-equilateral
$a = 1 + i$ ve $b = 4 + 2i$ olsun. $ab$ kenarı üzerine kurulan bir eşkenar üçgenin üçüncü köşesi $c$'yi bulun.

$a$'dan $c$'ye giden kenar, $a$'dan $b$'ye giden kenarın $a$ etrafında $\pi/3$ kadar döndürülmüş hâlidir. $u = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ ve $b - a = 3 + i$ ile şunu buluruz:
$$ c = a + u(b - a) = 1 + i + \left(\tfrac{3 - \sqrt{3}}{2} + \tfrac{1 + 3\sqrt{3}}{2}\,i\right) = \frac{5 - \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i. $$
$-\pi/3$ kadar dönme, $ab$ kenarının öbür yanındaki ikinci üçgeni verir: $c' = a + \overline{u}(b - a)$ (@fig:polar-equilateral).
:::

::: figure fig:polar-equilateral {fig=s23-polar-equilateral width=0.5}
$a = 1 + i$ noktasından $b = 4 + 2i$ noktasına giden kenar üzerindeki iki eşkenar üçgen. Üçüncü köşe, $u = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$ ile $c = a + u(b - a)$ ya da $c' = a + \overline{u}(b - a)$ olur.
:::

$ab$ kenarı üzerine bir kare kurmak için bunun yerine $\pi/2$ kadar döndürün. $b$'ye komşu köşe $b + i(b - a)$, $a$'ya komşu köşe $a + i(b - a)$ olur. @exr:polar-square alıştırması iki kareyi de ister.

Bölüm 3'te dik açıları iç çarpımla test etmiştik. Burada bir dik açı, $i$ çarpanıdır: $c$'den farklı $p$ ve $q$ noktaları için $pcq$ açısı, ancak ve ancak sıfırdan farklı bir $t$ gerçek sayısı için $q - c = t\,i\,(p - c)$ ise dik açıdır. Bölüm 10'da, merkezi $0$ olan bir düzgün çokgenin köşeleri, modülü $1$ olan tek bir sayının kuvvetleridir.

::: check chk:polar-rotations
1. $3$ sayısını $0$ etrafında $\pi/3$ kadar döndürün.
2. $2 + i$ sayısını $1$ etrafında $\pi$ kadar döndürün.
3. $0$'dan $2$'ye giden doğru parçası, gerçek eksenin üstünde bulunan bir karenin kenarıdır. Karenin diğer iki köşesini bulun.
:::
