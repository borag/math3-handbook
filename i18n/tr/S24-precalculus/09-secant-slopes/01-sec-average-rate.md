---
title: "Ortalama değişim oranı ve kesen doğrular"
source: content/S24-precalculus/09-secant-slopes/01-sec-average-rate.md
source_hash: "ce435931"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taş yüksek bir köprüden düşüyor. $t$ saniye sonra, suya çarpmadığı sürece yaklaşık $d(t) = 5t^2$ metre düşmüş olur. Tablo, bazı zamanlardaki yolu veriyor.

| $t$ (s) | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $d(t)$ (m) | 0 | 5 | 20 | 45 | 80 |

$t = 1$ ile $t = 3$ arasında taş 2 saniyede $45 - 5 = 40$ metre düşer, bu yüzden ortalama hızı $\frac{40}{2} = 20$ metre bölü saniyedir. $t = 1$ ile $t = 2$ arasında 1 saniyede 15 metre, $t = 2$ ile $t = 3$ arasında ise 25 metre düşer. Taş hızlanır ve her ortalama hız bir zaman aralığına aittir, bir ana ait değildir.

## Ortalama değişim oranı

Ortalama hız, yoldaki değişimin zamandaki değişime bölümüdür. Aynı bölüm her fonksiyon için anlamlıdır.

::: definition def:sec-average (Ortalama değişim oranı)
$f$, $a$ ve $a + h$ sayılarını içeren bir aralıkta tanımlı bir fonksiyon olsun ve $h \ne 0$ olsun. $f$ fonksiyonunun $a$ ile $a + h$ arasındaki **ortalama değişim oranı** (ortalama değişim hızı da denir) şu sayıdır:
$$ \frac{f(a + h) - f(a)}{h}. $$
:::

$h$ sayısı adımdır. Negatif de olabilir: o zaman $a + h$, $a$'nın solundadır ve aralık $[a + h, a]$ olur. $b = a + h$ yazarsak bölüm $\frac{f(b) - f(a)}{b - a}$ olur. $a$ ile $b$'nin yerini değiştirmek payın ve paydanın işaretini değiştirir, bu yüzden bölüm aynı kalır. Ortalama değişim oranı aralığa aittir, uçlarının sırasına ait değildir.

Ortalama değişim oranının birimi, $f$'nin biriminin $x$'in birimine bölümüdür. Düşen taş için bu metre bölü saniyedir. Bir küvetteki su hacminin zamana göre değişimi için litre bölü dakikadır. Bir taksi yolculuğunun ücretinin mesafeye göre değişimi için lira bölü kilometredir (lira/km).

## Kesen doğru

$f$'nin grafiğini çizin ve $P = (a, f(a))$ ile $Q = (a + h, f(a + h))$ noktalarını işaretleyin. S16'da bir çemberin kesen doğrusu, çemberi iki noktada kesen bir doğruydu. Aynı biçimde $PQ$ doğrusuna grafiğin bir kesen doğrusu diyoruz.

::: proposition prop:sec-secant (Kesen doğru)
$P = (a, f(a))$ ve $Q = (a + h, f(a + h))$ noktalarından geçen kesen doğrunun eğimi şudur:
$$ m = \frac{f(a + h) - f(a)}{h}, $$
bu da $f$'nin $a$ ile $a + h$ arasındaki ortalama değişim oranıdır. Denklemi $y = f(a) + m(x - a)$ olur.
:::

::: proof
$h \ne 0$ olduğundan $P$ ve $Q$ noktalarının $x$ koordinatları farklıdır. S14'e göre bu noktalardan geçen doğrunun eğimi düşey değişimin yatay değişime bölümüdür, yani $\frac{f(a + h) - f(a)}{(a + h) - a}$ olur ve payda $h$'dir. $P$ noktasından geçen ve eğimi $m$ olan doğrunun [[point-slope-form|nokta-eğim biçimi]] $y - f(a) = m(x - a)$ ifadesidir.
:::

Böylece ortalama değişim oranı ile **kesenin eğimi** tek bir sayıdır ve iki biçimde okunur: tabloda bir hız olarak, resimde bir dikliğin ölçüsü olarak (@fig:sec-secant).

::: figure fig:sec-secant {fig=s24-sec-secant width=0.7}
$y = x^2$ grafiği ve $P = (1, 1)$ ile $Q = (2, 4)$ noktalarından geçen kesen doğru. Yatay değişim $h = 1$, düşey değişim $f(2) - f(1) = 3$ olduğundan kesenin eğimi 3'tür.
:::

::: example ex:sec-square (Karenin kesen eğimleri)
$f(x) = x^2$ ve $a = 1$ olsun. $h \ne 0$ için
$$ \frac{(1 + h)^2 - 1}{h} = \frac{2h + h^2}{h} = 2 + h. $$
$(1, 1)$ noktasından $(2, 4)$ noktasına giden kesen için $h = 1$ ve eğim 3'tür. $(1.5, 2.25)$ noktasına giden kesenin eğimi $2.5$'tir. $(0, 0)$ noktasına giden kesen için $h = -1$ ve eğim 1'dir. $2 + h$ formülü hepsini bir arada verir.
:::

$h \ne 0$ olduğu için $h$'ye bölmek serbesttir. Bölmeden sonra $2 + h$ formülü $h = 0$ için de anlamlıdır. Bunu @sec:sec-shrinking kısmında kullanacağız.

Bir doğru için bütün kesenler doğrunun kendisidir, bu yüzden bütün ortalama değişim oranları eşittir. Bunun karşıtı da doğrudur.

::: proposition prop:sec-linear (Sabit ortalama değişim oranı bir doğru demektir)
Bütün gerçek sayılarda tanımlı bir $f$ fonksiyonu için $f(x) = mx + c$ ise ortalama değişim oranı her aralıkta $m$'dir. Tersine, ortalama değişim oranı her aralıkta aynı $m$ sayısıysa bir $c$ sayısı için $f(x) = mx + c$ olur.
:::

::: proof
$f(x) = mx + c$ ise $\frac{f(a + h) - f(a)}{h} = \frac{m(a + h) + c - ma - c}{h} = \frac{mh}{h} = m$ olur. Tersine, her ortalama değişim oranının $m$ olduğunu varsayalım. $a = 0$ alın ve adım olarak $x \ne 0$ alın. O zaman $\frac{f(x) - f(0)}{x} = m$ olur, yani $f(x) = mx + f(0)$. Bu, $x = 0$ için de geçerlidir, dolayısıyla $c = f(0)$ ile $f(x) = mx + c$ olur.
:::

## Bağlam içinde hızlar

Düşen taş için $1$ ile $1 + h$ saniye arasındaki ortalama hız, metre bölü saniye cinsinden şudur:
$$ \frac{5(1 + h)^2 - 5}{h} = 5(2 + h) = 10 + 5h $$
Bu, @ex:sec-square örneğinden çıkar. $h = 2$ için 20, $h = 1$ için 15, $h = 0.5$ için $12.5$ olur. @fig:sec-speed, yolun zamana göre grafiğinde bu kesenlerden ikisini gösteriyor. Kesen ne kadar dikse taş o aralıkta o kadar hızlı düşer.

::: figure fig:sec-speed {fig=s24-sec-speed width=0.75}
Bir taşın düştüğü $d = 5t^2$ yolu, $t$ zamanına göre. $t = 1$ ile $t = 3$ arasındaki kesenin eğimi 20, $t = 1$ ile $t = 2$ arasındaki kesenin eğimi 15'tir: bunlar metre bölü saniye cinsinden ortalama hızlardır.
:::

::: example ex:sec-population (Büyüyen bir nüfus)
Bir bakteri kültüründe başlangıçta 1000 hücre var ve her saat ikiye katlanıyor, bu yüzden $t$ saat sonra $P(t) = 1000 \cdot 2^t$ hücre olur. İlk saatte ortalama değişim oranı $\frac{2000 - 1000}{1} = 1000$ hücre bölü saattir. İkinci saatte 2000, üçüncü saatte 4000 hücre bölü saattir. İlk üç saatin tamamında ise $\frac{8000 - 1000}{3} \approx 2333$ hücre bölü saattir. Hızın kendisi de, nüfus gibi, her saat ikiye katlanır. @sec:sec-slope-function bunu açıklar.
:::

::: pitfall pit:sec-average-of-rates (Ortalama hız, hızların ortalaması değildir)
Bir bisikletli 30 km uzaktaki bir kasabaya 15 km/sa hızla gidiyor ve 10 km/sa hızla dönüyor. Ortalama hız $\frac{15 + 10}{2} = 12.5$ km/sa değildir. Gidiş 2 saat, dönüş 3 saat sürer, bu yüzden ortalama hız $\frac{60}{5} = 12$ km/sa olur. Toplam değişimi toplam zamana bölün. “Hızların ortalamasını al” kuralı yalnızca zaman aralıklarının uzunlukları eşit olduğunda işe yarar.
:::

::: check chk:sec-average-rate
1. $f(x) = x^3$ fonksiyonunun 1 ile 3 arasındaki ve $-1$ ile 1 arasındaki ortalama değişim oranını bulun.
2. $y = \frac{1}{x}$ grafiğinin $x = 1$ ve $x = 4$ olan noktalarından geçen kesen doğrunun denklemini bulun.
3. Bir kasabada 2005'te 24 000, 2020'de 30 000 kişi yaşıyordu. Kasabanın nüfusunun ortalama değişim oranını birimiyle bulun.
4. $f(x) = x^2$ fonksiyonunun $a$ ile $a + h$ arasındaki ortalama değişim oranının $2a + h$ olduğunu gösterin.
:::
