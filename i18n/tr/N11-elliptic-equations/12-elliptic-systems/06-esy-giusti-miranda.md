---
title: "Pürüzsüz doğrusal olmayan sistemler"
source: content/N11-elliptic-equations/12-elliptic-systems/06-esy-giusti-miranda.md
source_hash: "f010a106"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Suç katsayıların sıçramasında mı?

De Giorgi'nin örneğinde katsayıların $0$'da bir tekil noktası vardır ve çözüm aynı yerde tekildir. @thm:esy-linear gereğince katsayıları pürüzsüz olan doğrusal bir sistemin çözümleri pürüzsüzdür. Ama uygulamalarda katsayılar, bir iletkenliğin sıcaklığa bağlı olması gibi, çözüme bağlıdır. O zaman çözüm kadar pürüzlüdürler.

Bir tek denklem için problemi Bölüm 9 çözer: çözüm Hölder süreklidir, dolayısıyla katsayılar da öyledir ve sonra @thm:esc-divergence uygulanır. Sistemler için bu uslamlamanın bir ilk adımı yoktur. De Giorgi ile aynı yıl, Giusti ve Miranda bunu gösteren bir sistem buldu [@giustimiranda1968].

::: proposition prop:esy-giusti-miranda (Tekil bir çözümü olan pürüzsüz bir sistem)
$n = N \ge 3$ olsun ve $z \in \mathbb{R}^n$ için şöyle tanımlayın:
$$ B(z) = I + \frac{4}{n - 2} \, \frac{z \otimes z}{1 + |z|^2} , \qquad A(z) \xi = \xi + (B(z) : \xi) \, B(z) . $$ {#eq:esy-gm-system}
$A$'nın katsayıları $z$'nin sınırlı ve pürüzsüz fonksiyonlarıdır ve $A$, $a_0 = 1$ ile Legendre koşulunu sağlar. $u(x) = \frac{x}{|x|}$ fonksiyonu $H^1(B_1; \mathbb{R}^n)$'dedir ve şunun bir zayıf çözümüdür:
$$ \operatorname{div} \big( A(u) \nabla u \big) = 0 \qquad \text{şurada: } B_1 . $$ {#eq:esy-gm-equation}
:::

@exr:esy-giusti-miranda-proof ispatı ister. İspat, son kısmın $\gamma = 1$ için hesabıdır. $z = u(x)$'te $|z| = 1$'dir, dolayısıyla $B(u(x)) = I + \frac{2}{n-2} \, \omega \otimes \omega$'dır. $B$ yerine bir $pI + q \, \omega \otimes \omega$ matrisi için akının diverjansı ancak ve ancak şu geçerliyse $0$'dır:
$$ 1 + p^2 = (n - 2) \, p q . $$ {#eq:esy-gm-condition}
$p = 1$ seçimi $q = \frac{2}{n-2}$ verir. $\frac{1}{1 + |z|^2}$ çarpanı birim küre üzerinde $\frac12$'dir ve bütün öteki $z$'ler için katsayıları sınırlı ve pürüzsüz tutar. @fig:esy-hedgehog çözümü gösteriyor.

::: figure fig:esy-hedgehog {fig=n11-esy-hedgehog width=0.95}
$u = \frac{x}{|x|}$ alanı. (a) $0$'dan geçen bir düzlem üzerinde: bütün okların uzunluğu $1$'dir. (b) Bu düzlem üzerinde birinci bileşen $u^1 = \cos\theta$, $\theta$ açısının bir fonksiyonu olarak. $0$'ın çevresindeki her küçük çember üzerinde aynı değerleri alır, dolayısıyla $u$'nun $0$'da limiti yoktur.
:::

::: example ex:esy-hedgehog-energy (Kirpinin enerjisi)
$n = 3$ olsun. $\gamma = 1$ ile @eq:esy-dg-gradient gereğince $\nabla u = \frac1r (I - \omega \otimes \omega)$ ve $|\nabla u|^2 = \frac{2}{r^2}$'dir. Demek ki
$$ \int_{B_r} |\nabla u|^2 \, dx = \int_0^r \frac{2}{s^2} \, 4\pi s^2 \, ds = 8\pi r . $$ {#eq:esy-hedgehog-energy}
$B_r$ yuvarındaki enerji $0$'a yakınsar, ama yalnızca $r$ hızıyla. Gradyanı sınırlı olan bir fonksiyon için en çok $C r^3$'tür.
:::

## Tekil bir nokta, tekil bir teori değil

İki örnekte de çözüm tek bir nokta dışında pürüzsüzdür. Kötü noktalar bir doğruyu, bir yüzeyi ya da bütün bir yuvarı doldurabilir mi? Bir sonraki kısım bunu @eq:esy-gm-equation biçimindeki sistemler için yanıtlar: kötü noktalar küçük bir küme oluşturur.

Giusti ve Miranda'nın makalesi $\int \big( |\nabla v|^2 + (B(v) : \nabla v)^2 \big) \, dx$ integralinden başlar. Bunun $u$'daki türevi $0$ ise $u$, @eq:esy-gm-equation denklemini, $B(v)$'nin $v$'ye göre türevinden gelen bir terim daha eklenmiş olarak sağlar. $u = \frac{x}{|x|}$ için bu terim de $0$'dır: $|z| = 1$ için $B$'nin $z$'de bir $h$ yönündeki türevi $h \otimes z + z \otimes h$ ile $z \otimes z$'nin bir bileşimidir ve ikisinin de $I - z \otimes z$ ile çarpımı $0$'dır. Demek ki pürüzsüz bir varyasyon integralinin tekil bir kritik noktası vardır.

@thm:edg-smooth teoreminin de sistemler için bir karşılığı yoktur. Pürüzsüz ve düzgün dışbükey bir $G$ ile $\int G(\nabla v) \, dx$ integrallerini en küçük yapan, pürüzsüz olmayan fonksiyonlar bulunabilir. Šverák ve Yan, bu türden, Lipschitz sürekli olmayan en küçük yapan fonksiyonlar buldu [@sverakyan2002]. Mooney ve Savin'in düşük boyutlarda örnekleri vardır [@mooneysavin2016].

::: check chk:esy-giusti-miranda
1. $\mathbb{R}^n$'de $u = \frac{x}{|x|}$ için $|\nabla u|^2$'yi hesaplayın. $B_1$'deki enerji hangi $n$'ler için sonludur?
2. @eq:esy-gm-condition eşitliğini @prop:esy-giusti-miranda önermesindeki $B$ matrisi için doğrulayın.
3. @eq:esy-gm-system sistemi için bütün $z$'lerde geçerli olan bir $a_1$ üst sınırı bulun.
:::
