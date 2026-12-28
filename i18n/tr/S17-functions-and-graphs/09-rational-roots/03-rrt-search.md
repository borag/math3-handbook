---
title: Rasyonel köklerin aranması
source: content/S17-functions-and-graphs/09-rational-roots/03-rrt-search.md
source_hash: "84864963"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu polinomun bütün rasyonel köklerini bulun:
$$ f(x) = 2x^4 - x^3 - 8x^2 + x + 6. $$
Bir kökün payı 6'yı, paydası 2'yi böler. Bu yüzden on iki aday vardır: $\pm 1$, $\pm 2$, $\pm 3$, $\pm 6$, $\pm\frac{1}{2}$ ve $\pm\frac{3}{2}$. Dördüncü dereceden bir polinomun on iki değerini hesaplayabiliriz. Ama ilk kökten sonra bölme yapabiliriz ve bölümün derecesi daha küçüktür. Değerlerini hesaplamak daha kolaydır ve bulunacak daha az kök kalır. Bu kısımda aramayı bu biçimde düzenliyoruz.

## Aday kökler

::: definition def:rrt-candidate (Aday kök)
$f(x) = a_nx^n + \cdots + a_0$, tam sayı katsayılı bir polinom olsun; $n \ge 1$, $a_n \ne 0$ ve $a_0 \ne 0$ olsun. $f$'nin bir **aday kök**ü, $\frac{p}{q}$ ya da $-\frac{p}{q}$ biçiminde bir sayıdır. Burada $p$, $a_0$'ın pozitif bir böleni ve $q$, $a_n$'nin pozitif bir bölenidir.
:::

@thm:rrt-rational-root uyarınca, $f$'nin her rasyonel kökü bir aday köktür. Farklı ikililer aynı adayı verebilir, örneğin $\frac{2}{2} = \frac{1}{1}$. Her sayıyı listeye bir kez yazarız.

İki özellik aramayı kısaltır. İlki, bir bölmeden sonra hangi adaylara hâlâ ihtiyacımız olduğunu söyler.

::: proposition prop:rrt-quotient (Bölümün kökleri)
$f(x) = (x - a)\,g(x)$ olsun. O zaman $g$'nin her kökü $f$'nin bir köküdür ve $f$'nin $a$'dan farklı her kökü $g$'nin köküdür.
:::

::: proof
$g(b) = 0$ ise $f(b) = (b - a) \cdot 0 = 0$ olur. $f(b) = 0$ ve $b \ne a$ ise $(b - a)\,g(b) = 0$ ve $b - a \ne 0$ olur. Sıfır çarpım özelliğine (@thm:zp-zero-product) göre $g(b) = 0$ bulunur.
:::

Bir $a$ kökü bulup böldükten sonra, $f$'nin adaylarını $g$ bölümü üzerinde deneriz. $g$'nin her kökü $f$'nin de kökü olduğundan, $f$ için zaten başarısız olan adayları atlarız. $a$ bir tam sayı ise @prop:pdiv-integer uyarınca $g$ de tam sayı katsayılıdır.

İkinci özellik, bazı durumlarda bütün pozitif ya da bütün negatif adayları eler.

::: proposition prop:rrt-positive (Katsayıların işaretleri)
$f$, sıfır polinomu olmayan bir polinom olsun.

(a) $f$'nin hiçbir katsayısı negatif değilse $f$'nin pozitif kökü yoktur.

(b) $f(-x)$'in hiçbir katsayısı negatif değilse $f$'nin negatif kökü yoktur.
:::

::: proof
(a) $x > 0$ olsun. Her $a_kx^k$ terimi, $a_k \ge 0$ sayısı ile $x^k > 0$ sayısının çarpımıdır, yani negatif değildir. En az bir $a_k$ katsayısı pozitiftir ve onun terimi pozitiftir. Böylece $f(x) > 0$ olur ve $x$ bir kök değildir.

(b) $g(x) = f(-x)$ olsun. (a) uyarınca $g$'nin pozitif kökü yoktur. $b < 0$ sayısı $f$'nin kökü olsaydı $g(-b) = f(b) = 0$ olurdu ve $-b > 0$, $g$'nin pozitif kökü olurdu.
:::

$f(-x)$'i bulmak için derecesi tek sayı olan kuvvetlerin her katsayısının işaretini değiştirin. Örneğin $f(x) = 6x^3 - 11x^2 + 6x - 1$ ise $f(-x)$ şudur:
$$ f(-x) = -6x^3 - 11x^2 - 6x - 1. $$
Burada bütün katsayılar negatiftir. Bu yüzden $-f(-x)$'in negatif katsayısı yoktur ve kökleri $f(-x)$'in kökleriyle aynıdır. Böylece $f$'nin negatif kökü yoktur. Genel olarak, katsayıların işaretleri baş katsayıdan sabit terime kadar sırayla değişiyorsa ve hiçbir katsayı 0 değilse $f$'nin negatif kökü yoktur.

## İki arama

::: example ex:rrt-search-cubic (Üç kesirli kökü olan üçüncü dereceden bir polinom)
$f(x) = 6x^3 - 11x^2 + 6x - 1$ polinomunun köklerini bulun.

Pay 1'i, payda 6'yı böler. Bu yüzden adaylar $\pm 1$, $\pm\frac{1}{2}$, $\pm\frac{1}{3}$ ve $\pm\frac{1}{6}$'dir. Katsayıların işaretleri sırayla değişiyor, bu yüzden @prop:rrt-positive uyarınca negatif kök yoktur. @fig:rrt-search içindeki gibi dört aday kalır.

1'i deneriz: $6 - 11 + 6 - 1 = 0$. $x - 1$'e Horner yöntemiyle bölmek alt satır olarak $6, -5, 1, 0$ verir. Böylece
$$ f(x) = (x - 1)\left(6x^2 - 5x + 1\right) = (x - 1)(2x - 1)(3x - 1). $$
Kökler 1, $\frac{1}{2}$ ve $\frac{1}{3}$'tür. $\frac{1}{6}$ adayı kök değildir.
:::

::: figure fig:rrt-search {fig=s17-rrt-search width=0.8}
$6x^3 - 11x^2 + 6x - 1$ için adaylar. Katsayıların işaretleri sırayla değişir, bu yüzden dört negatif aday elenir. Pozitif adaylardan 1, $\frac{1}{2}$ ve $\frac{1}{3}$ köktür, $\frac{1}{6}$ kök değildir.
:::

::: example ex:rrt-search-quartic (Açılıştaki dördüncü dereceden polinom)
Şimdi on iki adayı olan $f(x) = 2x^4 - x^3 - 8x^2 + x + 6$ polinomuna dönelim.

1'deki değer $2 - 1 - 8 + 1 + 6 = 0$'dır. $2, -1, -8, 1, 6$ katsayılarını $x - 1$'e Horner yöntemiyle bölmek alt satır olarak $2, 1, -7, -6, 0$ verir. Böylece
$$ f(x) = (x - 1)\,g(x), \qquad g(x) = 2x^3 + x^2 - 7x - 6. $$
1'i şimdi $g$ içinde yeniden deneriz: $g(1) = 2 + 1 - 7 - 6 = -10$, yani 1, $g$'nin kökü değildir. Sonra $-1$'i deneriz: $g(-1) = -2 + 1 + 7 - 6 = 0$. $2, 1, -7, -6$ katsayılarını $x + 1$'e Horner yöntemiyle bölmek $2, -1, -6, 0$ verir. Böylece
$$ g(x) = (x + 1)\left(2x^2 - x - 6\right) = (x + 1)(x - 2)(2x + 3). $$
Son adım, S15'ten bildiğiniz ikinci dereceden bir polinomun çarpanlarına ayrılmasıdır. Hepsi bir arada,
$$ 2x^4 - x^3 - 8x^2 + x + 6 = (x - 1)(x + 1)(x - 2)(2x + 3). $$
Kökler 1, $-1$, 2 ve $-\frac{3}{2}$'dir. @fig:rrt-quotient, $f$ ve $g$'nin grafiklerini karşılaştırıyor.
:::

::: figure fig:rrt-quotient {fig=s17-rrt-quotient width=1}
(a) $f(x) = 2x^4 - x^3 - 8x^2 + x + 6$ fonksiyonunun grafiği $x$ eksenini $-\frac{3}{2}$, $-1$, 1 ve 2'de keser. (b) $x - 1$'e bölmeden sonra bulunan $g(x) = 2x^3 + x^2 - 7x - 6$ bölümü, diğer üç kökü korur.
:::

Aramanın adımları şunlardır:

1. Sabit terim 0 ise $x$ çarpanını mümkün olduğu kadar çok kez dışarı alın.
2. Adayları listeleyin. Mümkünse @prop:rrt-positive ile pozitif ya da negatif adayları eleyin.
3. Adayları deneyin; değerleri daha kolay hesaplandığı için önce tam sayıları deneyin.
4. Her $a$ kökü için Horner yöntemiyle $x - a$'ya bölün ve bölümle devam edin. $a$ kökünü bölümde yeniden deneyin.
5. Bölüm ikinci dereceden bir polinom olunca S15'teki çarpanlarına ayırmayı ya da formülü kullanın.

## Arama hiçbir şey bulmadığında

Hiçbir aday kök değilse polinomun rasyonel kökü yoktur. Üçüncü dereceden bir polinom için bu daha fazlasını söyler.

::: proposition prop:rrt-cubic-factor (Rasyonel kökü olmayan üçüncü dereceden polinom)
$f$, rasyonel katsayılı ve rasyonel kökü olmayan üçüncü dereceden bir polinom olsun. O zaman $f$, dereceleri en az 1 olan ve rasyonel katsayılı iki polinomun çarpımı değildir.
:::

::: proof
$f = gh$ olsun; burada $g$ ve $h$ rasyonel katsayılıdır ve dereceleri en az 1'dir. @prop:poly-degree-product uyarınca iki derece toplamı 3 eder. Bu yüzden biri 1'dir, diyelim ki $g(x) = cx + d$; burada $c \ne 0$ ve $d$ rasyoneldir. O zaman $-\frac{d}{c}$ rasyoneldir ve $f\left(-\frac{d}{c}\right) = 0 \cdot h\left(-\frac{d}{c}\right) = 0$ olur. Bu, $f$'nin rasyonel bir köküdür ve çelişki elde ederiz.
:::

::: example ex:rrt-no-rational (Aramanın kök bulmadığı bir örnek)
$f(x) = x^3 - 2$ olsun. Adaylar $\pm 1$ ve $\pm 2$'dir. Değerleri şunlardır:
$$ f(1) = -1, \qquad f(-1) = -3, \qquad f(2) = 6, \qquad f(-2) = -10. $$
Hiçbir aday kök değildir, bu yüzden arama bir çarpan bulmadan biter. @prop:rrt-cubic-factor uyarınca $x^3 - 2$, rasyonel katsayılı ve daha küçük dereceli polinomların çarpımı değildir. Gerçek kök $\sqrt[3]{2}$ irrasyoneldir. Bu polinom için yöntem yalnızca rasyonel kök olmadığını gösterir.
:::

::: pitfall pit:rrt-repeated (Bir kök geri gelebilir)
$f(x) = x^3 - 3x - 2$ olsun. Adaylar $\pm 1$ ve $\pm 2$'dir ve $f(-1) = -1 + 3 - 2 = 0$'dır. $1, 0, -3, -2$ katsayılarını $x + 1$'e Horner yöntemiyle bölmek $1, -1, -2, 0$ verir, yani bölüm $x^2 - x - 2$'dir. İlk başarıdan sonra $-1$'i listeden silerseniz, $-1$'in bölümün de kökü olduğunu gözden kaçırabilirsiniz: $x^2 - x - 2 = (x + 1)(x - 2)$. Böylece
$$ x^3 - 3x - 2 = (x + 1)^2(x - 2). $$
Bir kökü her zaman bölümde yeniden deneyin. Bölüm 10, grafiğin böyle tekrarlanan bir kökte eksene değdiğini gösterir.
:::

::: check chk:rrt-search
1. $3x^3 - 4x^2 - 5x + 2$ polinomunun bütün rasyonel köklerini bulun ve onu çarpanlarına ayırın.
2. $x^5 + 3x^3 + x + 7$ polinomunun neden pozitif kökü yoktur?
3. $x^3 - 4x + 2$ polinomunun, rasyonel katsayılı ve daha küçük dereceli iki polinomun çarpımı olmadığını gösterin.
:::
