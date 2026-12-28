---
title: Çarpma döndürür ve uzatır
source: content/S23-vectors-and-complex-numbers/08-polar-form/03-multiplication.md
source_hash: "16be31a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6'da $a + bi$ ile $c + di$ sayılarını $i^2 = -1$ kuralıyla çarptık. $(ac - bd) + (ad + bc)i$ sonucunun açık bir resmi yoktur. Kutupsal biçimde çarpım basitleşir.

::: theorem thm:polar-product (Çarpımın kutupsal biçimi)
$z = r(\cos\alpha + i\sin\alpha)$ ve $w = s(\cos\beta + i\sin\beta)$ olsun. O zaman şu eşitlik geçerlidir:
$$ zw = rs\big(\cos(\alpha + \beta) + i\sin(\alpha + \beta)\big). $$ {#eq:polar-product}
:::

İspatın planı: çarpımı açarız ve gerçek kısımda ve sanal kısımda @eq:polar-addition toplam formüllerini buluruz.

::: proof
Çarpım kuralına göre şu eşitlik geçerlidir:
$$ zw = rs\big[(\cos\alpha\cos\beta - \sin\alpha\sin\beta) + i(\sin\alpha\cos\beta + \cos\alpha\sin\beta)\big]. $$
@eq:polar-addition gereğince köşeli parantez içindeki gerçek kısım $\cos(\alpha + \beta)$, sanal kısım $\sin(\alpha + \beta)$ olur.
:::

::: lean thm:polar-product
:::

Demek ki iki karmaşık sayıyı çarpmak için modülleri çarparız ve argümanları toplarız. $rs > 0$ olduğundan @eq:polar-product, $zw$ için bir kutupsal biçimdir ve buradan iki sonuç okuruz.

::: corollary cor:polar-mod-arg (Çarpımın modülü ve argümanı)
$z \ne 0$ ve $w \ne 0$ karmaşık sayıları için:

1. $|zw| = |z|\,|w|$;
2. $\alpha$, $z$'nin bir argümanı ve $\beta$, $w$'nin bir argümanı ise $\alpha + \beta$, $zw$'nin bir argümanıdır.
:::

::: lean cor:polar-mod-arg
:::

Birinci sonuç $z = 0$ ya da $w = 0$ için de geçerlidir, çünkü o zaman iki taraf da $0$ olur.

## Resim

$w = s(\cos\beta + i\sin\beta)$ sayısını sabitleyin ve her $z$ karmaşık sayısını $w$ ile çarpın. $z$'nin modülü $s$ ile çarpılır, argümanı $\beta$ kadar artar. Yani $w$ ile çarpma, düzlemi $0$ noktası etrafında $\beta$ açısı kadar döndürür ve $0$'dan olan her uzaklığı $s = |w|$ çarpanıyla uzatır (@fig:polar-product).

::: figure fig:polar-product {fig=s23-polar-product width=0.95}
$|w| = 2$ ve $\arg w = \pi/3$ olan $w = 1 + \sqrt{3}\,i$ ile çarpma, $z = 1 + i$ sayısına uygulanmıştır. (a) İki sayı. (b) $z$'yi $0$ etrafında $\pi/3$ kadar döndürün. (c) Sonucun uzunluğunu $2$ katına çıkarın. Son nokta $zw = (1 - \sqrt{3}) + (1 + \sqrt{3})i$ olur.
:::

::: example ex:polar-product
$z = 1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$ ve $w = 1 + \sqrt{3}\,i = 2\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$ olsun. @thm:polar-product gereğince şunu buluruz:
$$ zw = 2\sqrt{2}\left(\cos\frac{7\pi}{12} + i\sin\frac{7\pi}{12}\right). $$
Çarpımı açarsak $zw = 1 + \sqrt{3}\,i + i - \sqrt{3} = (1 - \sqrt{3}) + (1 + \sqrt{3})i$ olur. Gerçek kısımları karşılaştırın: $2\sqrt{2}\cos\frac{7\pi}{12} = 1 - \sqrt{3}$. Böylece tam değeri bulduk: $\cos 105^\circ = \frac{1 - \sqrt{3}}{2\sqrt{2}} = \frac{\sqrt{2} - \sqrt{6}}{4}$.
:::

$i = \cos\frac{\pi}{2} + i\sin\frac{\pi}{2}$ sayısının modülü $1$'dir. Bu yüzden $i$ ile çarpma, $0$ etrafında uzatmasız bir çeyrek dönüştür (@fig:polar-times-i). Bileşenlerle $i(a + bi) = -b + ai$ olur. Bu, Bölüm 3'teki @sec:angle kısmında geçen $(a, b)$ noktasının $(-b, a)$ noktasına dönmesidir. Aynı biçimde $-1$ ile çarpma yarım dönüş, $-i$ ile çarpma ise saat yönünde çeyrek dönüştür.

::: figure fig:polar-times-i {fig=s23-polar-times-i width=0.5}
$i$ ile çarpma bir çeyrek dönüştür: $z = 3 + i$, $iz = -1 + 3i$, $i^2 z = -3 - i$ ve $i^3 z = 1 - 3i$. Dört çeyrek dönüş $i^4 z = z$ verir.
:::

Pozitif bir gerçek $s$ sayısı ile çarpma yalnızca uzatır, çünkü $\arg s = 0$ olur. Modülü $1$ olan bir sayı ile çarpma ise yalnızca döndürür.

::: remark rem:polar-similar
$z$ ile çarpma $0$'ı $0$'a, $1$'i $z$'ye ve $w$'yi $zw$'ye gönderir. Tüm düzlemi döndürüp uzattığı için köşeleri $0$, $1$, $w$ olan üçgen ile köşeleri $0$, $z$, $zw$ olan üçgen benzerdir (@fig:polar-similar-triangles). Bu, çarpımın cetvel ve pergelle çizimini verir: $0$'dan $z$'ye giden kenarın üzerine, $0$, $1$, $w$ üçgenine benzer bir üçgen çizin.
:::

::: figure fig:polar-similar-triangles {fig=s23-polar-similar-triangles width=0.45}
$w = 1 + i$ için $0$, $1$, $w$ üçgeni ve $z = 2 + i$ ile çarpma altındaki görüntüsü olan $0$, $z$, $zw$ üçgeni. Her kenar $\theta = \arg z$ kadar döner ve $|z| = \sqrt{5}$ çarpanıyla uzar.
:::

## Bölümler

Bölme, bir tersle çarpmadır. Bu yüzden modülleri böler ve argümanları çıkarır.

::: proposition prop:polar-quotient (Bölümün kutupsal biçimi)
$z = r(\cos\alpha + i\sin\alpha)$ ve $w = s(\cos\beta + i\sin\beta)$ olsun. O zaman şu eşitlikler geçerlidir:
$$ \frac{1}{w} = \frac{1}{s}\big(\cos(-\beta) + i\sin(-\beta)\big) \quad\text{ve}\quad \frac{z}{w} = \frac{r}{s}\big(\cos(\alpha - \beta) + i\sin(\alpha - \beta)\big). $$
:::

::: proof
@thm:polar-product gereğince $w$ ile birinci eşitliğin sağ tarafının çarpımı $s \cdot \frac{1}{s}(\cos 0 + i\sin 0) = 1$ olur. Yani birinci sağ taraf $1/w$'dir. Sonra $z/w = z \cdot (1/w)$ ve @thm:polar-product ikinci formülü verir.
:::

::: lean prop:polar-quotient
:::

Örneğin $\dfrac{1 + \sqrt{3}\,i}{1 + i} = \dfrac{2}{\sqrt{2}}\left(\cos\left(\dfrac{\pi}{3} - \dfrac{\pi}{4}\right) + i\sin\left(\dfrac{\pi}{3} - \dfrac{\pi}{4}\right)\right) = \sqrt{2}\left(\cos\dfrac{\pi}{12} + i\sin\dfrac{\pi}{12}\right)$.

## Çarpımın esas argümanı

@cor:polar-mod-arg, $\arg z + \arg w$ toplamının $zw$'nin bir argümanı olduğunu söyler. Bunun esas argüman olduğunu söylemez.

::: remark rem:polar-arg-product
$z = w = -1 + i$ olsun. O zaman $\arg z + \arg w = 3\pi/4 + 3\pi/4 = 3\pi/2$ olur ve bu $\pi$'den büyüktür. Çarpım $zw = (-1 + i)^2 = -2i$ olur ve $\arg(zw) = -\pi/2$'dir (@fig:polar-arg-sum). İki açı $2\pi$ kadar farklıdır. Doğru kural şudur:
$$ \arg(zw) = \arg z + \arg w + 2\pi k, $$
burada $k$ tam sayısı $-1$, $0$ ya da $1$ olur ve sağ taraf $(-\pi, \pi]$ aralığında kalacak biçimde seçilir. $\arg z + \arg w$ toplamı $-2\pi$ ile $2\pi$ arasındadır, bu yüzden $k$'nin bu üç değerinden biri her zaman işe yarar.
:::

::: figure fig:polar-arg-sum {fig=s23-polar-arg-sum width=0.45}
$z = w = -1 + i$ için esas argümanların toplamı $3\pi/2$'dir ve $zw = -2i$ çarpımı için $\arg(zw) = -\pi/2$ olur. İki açı aynı ışın üzerinde biter.
:::

Mathlib'de bu kural, mod $2\pi$ alınan açılar için ifade edilir: bir çarpımın argümanı, argümanların toplamıdır; bu bir açı olarak doğrudur, ama gerçek sayı olarak doğru değildir.

::: check chk:polar-product
1. $2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) \cdot 3\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$ çarpımını hesaplayın.
2. Çarpmayı açmadan $|(3 + 4i)(5 - 12i)|$ değerini bulun.
3. $-2$ ile ve $3i$ ile çarpmayı bir dönüş ve bir uzatma olarak anlatın.
4. $z = w = -i$ olsun. $\arg z + \arg w$ ve $\arg(zw)$ değerlerini bulun.
:::
