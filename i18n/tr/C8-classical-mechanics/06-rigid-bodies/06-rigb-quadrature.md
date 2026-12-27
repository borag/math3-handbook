---
title: "İki takla arasındaki süre"
source: content/C8-classical-mechanics/06-rigid-bodies/06-rigb-quadrature.md
source_hash: "e96d0800"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç denklemin iki integrali geriye bir bilinmeyenli bir denklem bırakır. Bu denklem, kitabın takla atmadan önce ne kadar beklediğini söyler.

## Orta bileşen için bir denklem

$I_1 < I_2 < I_3$ olsun. @eq:rigb-integrals eşitliklerinden önce $\Omega_3$'ü, sonra $\Omega_1$'i yok edin:
$$ \begin{aligned} I_1(I_3 - I_1)\Omega_1^2 &= 2EI_3 - \lvert\mathbf{M}\rvert^2 - I_2(I_3 - I_2)\Omega_2^2 , \\ I_3(I_3 - I_1)\Omega_3^2 &= \lvert\mathbf{M}\rvert^2 - 2EI_1 - I_2(I_2 - I_1)\Omega_2^2 . \end{aligned} $$ {#eq:rigb-eliminate}
$A, B \ge 0$ sayılarını şöyle tanımlayın:
$$ A^2 = \frac{2EI_3 - \lvert\mathbf{M}\rvert^2}{I_2(I_3 - I_2)} , \qquad B^2 = \frac{\lvert\mathbf{M}\rvert^2 - 2EI_1}{I_2(I_2 - I_1)} . $$ {#eq:rigb-ab}
Demek ki $\lvert\Omega_2\rvert = A$ olan yerde $\Omega_1 = 0$, $\lvert\Omega_2\rvert = B$ olan yerde $\Omega_3 = 0$'dır. @eq:rigb-euler-components içindeki ikinci denklemin karesi şu olur:
$$ \Omega_2'^2 = \sigma^2(A^2 - \Omega_2^2)(B^2 - \Omega_2^2) $$ {#eq:rigb-quadrature-ode}
burada $\sigma$, @eq:rigb-rate içindekidir. Üstelik $A^2 - B^2$'nin işareti $2EI_2 - \lvert\mathbf{M}\rvert^2$'nin işaretidir, çünkü
$$ A^2 - B^2 = \frac{(I_3 - I_1)(2EI_2 - \lvert\mathbf{M}\rvert^2)}{I_2(I_3 - I_2)(I_2 - I_1)} . $$ {#eq:rigb-difference}

::: proposition prop:rigb-quadrature (Bir eliptik integral olarak orta bileşen)
$I_1 < I_2 < I_3$ olsun ve $\boldsymbol{\Omega}$, $A, B > 0$ olan bir çözüm olsun.

1. $A \ne B$ ise $a$ ikisinin küçüğü, $b$ büyüğü olsun. O zaman $\Omega_2$, $-a$ ile $a$ arasında salınır. Ardışık iki dönüş noktası arasında monotondur ve bunlar arasındaki süre şudur:
$$ T_f = \int_{-a}^{a}\frac{dx}{\sigma\sqrt{(b^2 - x^2)(a^2 - x^2)}} = \frac{2}{\sigma b}\,K\!\Bigl(\frac ab\Bigr) . $$ {#eq:rigb-flip-time}
Çözümün periyodu $2T_f$'dir.
2. $A = B$, yani $\lvert\mathbf{M}\rvert^2 = 2EI_2$ ise ve çözüm sabit değilse $\Omega_2(t) = \pm A\tanh\bigl(\sigma A(t - t_0)\bigr)$'dir. Dönüş noktası yoktur ve $-A$'dan $A$'ya gitmesi için sonsuz süre gerekir.
:::

::: proof
Madde 1. $A > B$, yani $a = B$, $b = A$ olsun; öbür durum, $\Omega_1$ ile $\Omega_3$ yer değiştirmek üzere, aynıdır. @eq:rigb-eliminate gereğince $\lvert\Omega_2\rvert \le a < b$'dir, dolayısıyla $\Omega_1$ hiçbir zaman sıfır olmaz ve işaretini korur. $\Omega_2 = a\sin\alpha$ ve $\Omega_3 = \pm\sqrt{I_2(I_2 - I_1)/(I_3(I_3 - I_1))}\;a\cos\alpha$ koyun. @eq:rigb-eliminate içindeki ikinci denklem, bunun pürüzsüz bir $\alpha(t)$ açısıyla olanaklı olduğunu söyler. İşareti, bir anda $\alpha' > 0$ olacak biçimde seçeriz. O zaman @eq:rigb-euler-components, bütün anlarda, şunu verir:
$$ \alpha' = \sigma\sqrt{b^2 - a^2\sin^2\alpha} > 0 $$
Demek ki $\alpha$ sınırsız büyür. $\Omega_2$ bileşeni, $\alpha$'nın $\pi/2$'nin tek sayı katı olduğu yerde geri döner. Böyle iki açı arasındaki süre, $K$ @eq:nwtn-k içindeki gibi olmak üzere, $\int_{-\pi/2}^{\pi/2}d\alpha/\alpha' = \frac{2}{\sigma b}K(a/b)$'dir. $x = a\sin\alpha$ değişken değiştirmesi öbür integrali verir. $\alpha$, $2\pi$ kadar büyüdükten sonra üç bileşen de eski değerine döner.

Madde 2. Şimdi $\Omega_2' = \pm\sigma(A^2 - \Omega_2^2)$'dir ve $\Omega_1\Omega_3 \ne 0$ olduğu sürece işaret sabittir. @eq:rigb-eliminate gereğince $\Omega_1\Omega_3 = 0$, $\lvert\Omega_2\rvert = A$ ve $\Omega_1 = \Omega_3 = 0$ demektir; bu ise sabit bir çözümdür. Demek ki işaret hiç değişmez ve bu denklemin $\lvert\Omega_2\rvert < A$ olan çözümleri verilenlerdir.
:::

::: lean prop:rigb-quadrature
:::

$A = 0$ ya da $B = 0$ ise çözüm, sırasıyla üçüncü ya da birinci eksen etrafında bir durağan dönmedir. Süredeki eliptik integral, Bölüm 1'deki sarkacınkiyle aynı fonksiyondur.

## Kitap için sayılar

Takla ile, $\Omega_2$'nin bir dönüş noktasından sonrakine, en büyük değerinden en küçük değerine ya da geriye, hareketini kastediyoruz. Demek ki $T_f$, ardışık iki dönüş noktası arasındaki süredir.

::: example ex:rigb-flip (Orta eksenin yakınından başlayışlar)
$I = (1, 2, 3)$ ve $\varepsilon > 0$ olmak üzere $\boldsymbol{\Omega}(0) = (\varepsilon, 1, 0)$ olsun. O zaman $2E = \varepsilon^2 + 2$ ve $\lvert\mathbf{M}\rvert^2 = \varepsilon^2 + 4$'tür, dolayısıyla @eq:rigb-ab, $A^2 = 1 + \varepsilon^2$ ve $B = 1$ verir. $\Omega_3(0) = 0$ olduğundan başlangıç, en büyük $\Omega_2 = 1$ değerinin alındığı bir dönüş noktasıdır. Sonraki dönüş noktasında $\Omega_2 = -1$'dir. Oraya kadar geçen süre şudur:
$$ T_f = \frac{2\sqrt3}{\sqrt{1 + \varepsilon^2}}\,K\!\Bigl(\frac{1}{\sqrt{1 + \varepsilon^2}}\Bigr) . $$ {#eq:rigb-flip-example}
$\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$ için bu, $12.76$, $20.75$ ve $28.73$'tür. Eksene uzaklığı onda birine inen bir başlangıç yaklaşık $2\sqrt3\ln10 = 7.98$ ekler. $\Omega_2(0) = 1$ olan zaman biriminde bir tur $2\pi$ sürer. Demek ki $10^{-3}$'lük bir hata bile, kitap takla atıncaya kadar beşten az tur verir.
:::

@fig:rigb-flip üç bileşeni gösteriyor. Sürenin büyük kısmında kitap orta ekseni etrafında neredeyse düzgün döner ve $1$'den $-1$'e geçiş kısadır.

::: figure fig:rigb-flip {fig=c8-rigb-flip width=0.9}
$I = (1, 2, 3)$ ve $\boldsymbol{\Omega}(0) = (10^{-3}, 1, 0)$ için $\boldsymbol{\Omega}$'nın bileşenleri. Orta bileşen $1$ ile $-1$ arasında sıçrar. Dönüş noktalarının arası $T_f = 28.73$'tür.
:::

::: check chk:rigb-quadrature
1. $I = (1, 2, 3)$ ve $\boldsymbol{\Omega}(0) = (1, 1, 1)$ için $A$ ve $B$'yi bulun. Hangi bileşen hiçbir zaman sıfır olmaz?
2. $(0, 1, \varepsilon)$ başlangıcı da orta eksenin yakınındadır. Şimdi $A$ ve $B$'den hangisi daha büyüktür ve cisim neyin etrafında döner?
3. $\varepsilon \to 0$ iken $T_f \to \infty$ olması neden orta eksenin kararsızlığıyla çelişmez?
:::
