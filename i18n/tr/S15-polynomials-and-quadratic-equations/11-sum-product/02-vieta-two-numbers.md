---
title: "Toplamlarından ve çarpımlarından iki sayı"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/02-vieta-two-numbers.md
source_hash: "651484e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Vieta formülleri bir denklemden köklerinin toplamına ve çarpımına gider. Bu kısımda geri dönüyoruz: bir toplamdan ve bir çarpımdan sayılara. Bu, bölümün başındaki soruları cevaplar.

## Karşıt

::: proposition prop:vieta-converse (Toplamı ve çarpımı verilen sayılar)
$S$ ve $P$ birer sayı olsun.

1. $u$ ve $v$ sayıları $u + v = S$ ve $uv = P$ koşullarını sağlıyorsa, $u$ ve $v$ şu denklemin kökleridir:
$$ t^2 - St + P = 0. $$
2. Böyle iki sayı ancak ve ancak $S^2 \ge 4P$ olduğunda vardır. O zaman bu sayılar, herhangi bir sırayla,
$$ \frac{S + \sqrt{S^2 - 4P}}{2} \quad \text{ve} \quad \frac{S - \sqrt{S^2 - 4P}}{2}, $$
sayılarıdır.
:::

::: proof
1. Her $t$ için
$$ (t - u)(t - v) = t^2 - (u + v)t + uv = t^2 - St + P. $$
Böylece ancak ve ancak $(t - u)(t - v) = 0$ ise, yani $t = u$ ya da $t = v$ ise $t^2 - St + P = 0$ olur.

2. $t^2 - St + P = 0$ denkleminin diskriminantı $S^2 - 4P$'dir. $S^2 < 4P$ olduğunu varsayalım. O zaman denklemin kökü yoktur, bu yüzden 1. maddeye göre böyle $u$ ve $v$ sayıları yoktur. $S^2 \ge 4P$ olduğunu varsayalım. $u$ ve $v$, kök formülünün verdiği iki kök olsun; bunlar yukarıdaki iki sayıdır. @thm:vieta-formulas uyarınca $u + v = -\frac{-S}{1} = S$ ve $uv = \frac{P}{1} = P$ olur. 1. maddeye göre toplamı ve çarpımı bunlar olan başka her ikili de bir kök ikilisidir, yani herhangi bir sırayla aynı ikilidir.
:::

Önermedeki formül, bölümün başındaki Babil yöntemidir. Onu şöyle yazın:
$$ \frac{S}{2} + \sqrt{\left(\frac{S}{2}\right)^2 - P} \quad \text{ve} \quad \frac{S}{2} - \sqrt{\left(\frac{S}{2}\right)^2 - P}. $$
Toplamın yarısını alın, karesini alın, çarpımı çıkarın ve kökünü alın. İki sayı, toplamın yarısına bu kökün eklenmesi ve çıkarılmasıyla bulunur.

::: example ex:vieta-two-numbers
(a) Toplam 10, çarpım 21. $t^2 - 10t + 21 = 0$ denkleminin kökleri $5 \pm \sqrt{25 - 21} = 5 \pm 2$'dir. Sayılar 7 ve 3'tür.

(b) Toplam 10, çarpım 20. Kökler $5 \pm \sqrt{25 - 20} = 5 \pm \sqrt5$'tir. Sayılar $5 + \sqrt5$ ve $5 - \sqrt5$'tir. Bunlar tam sayı değildir, bu yüzden hiçbir deneme onları bulamazdı.

(c) Toplam 10, çarpım 26. Burada $S^2 = 100 < 104 = 4P$ olduğundan, toplamı ve çarpımı bunlar olan iki gerçek sayı yoktur.
:::

\(c) şıkkı Bölüm 10 ile uyuşur. Toplamı 10 olan iki sayının çarpımı en çok 25'tir (@prop:mm-square-largest). @fig:vieta-rectangles, yarı çevresi 10 olan dikdörtgenleri gösteriyor: şekil kareye yaklaştıkça alanlar büyür ve hiçbir alan 25'i aşmaz.

::: figure fig:vieta-rectangles {fig=s15-vieta-rectangles width=1}
Yarı çevresi 10 olan dikdörtgenler (kenarların toplamı). Alanlar 9, 16, 21, 24 ve 25'tir. En büyük alan karenindir, bu yüzden bu türden hiçbir dikdörtgenin alanı 26 değildir.
:::

## Toplam ve çarpım düzlemi

Her $(S, P)$ ikilisi bir düzlemin noktasıdır. @prop:vieta-converse uyarınca ikili, ancak ve ancak $P \le \frac{S^2}{4}$ olduğunda, yani nokta $P = \frac{S^2}{4}$ parabolünün üzerinde ya da altında olduğunda iki gerçek sayıdan gelir (@fig:vieta-sp-plane). Parabolün üzerinde iki sayı eşittir: $u = v = \frac{S}{2}$.

::: figure fig:vieta-sp-plane {fig=s15-vieta-sp-plane width=0.8}
$S$ toplamlarının ve $P$ çarpımlarının düzlemi. $P = \frac{S^2}{4}$ parabolünün üzerindeki ve altındaki ikililer iki gerçek sayıdan gelir. $(10, 21)$ noktası 3 ve 7'den, $(10, 25)$ noktası 5 ve 5'ten gelir. $(4, 8)$ noktası parabolün yukarısındadır: toplamı 4 ve çarpımı 8 olan gerçek sayı yoktur.
:::

## Zihinden çözme

$x^2 + px + q = 0$ denklemi için @prop:vieta-converse şunu söyler: kökler, toplamı $-p$ ve çarpımı $q$ olan iki sayıdır. Kökler küçük tam sayılar olduğunda onları çoğu zaman yazmadan bulabilirsiniz.

::: example ex:vieta-mental
(a) $x^2 - 9x + 20 = 0$. Toplamı 9 ve çarpımı 20 olan iki sayı istiyoruz. Bunlar 4 ve 5'tir.

(b) $x^2 + 2x - 35 = 0$. Toplamı $-2$ ve çarpımı $-35$ olan sayıları istiyoruz. Çarpım negatiftir, bu yüzden sayıların işaretleri farklıdır: $5$ ve $-7$.

(c) $x^2 - 15x + 26 = 0$. Toplam 15, çarpım 26: sayılar 2 ve 13'tür.
:::

Bu, Bölüm 5'teki toplam ve çarpım kuralının kökler hakkında bir ifade olarak okunmasıdır.

::: pitfall pit:vieta-sign-sum (Toplamın işareti)
Kökleri $u$ ve $v$ olan denklem $t^2 - (u + v)t + uv = 0$'dır; toplamın önünde eksi işareti vardır. Kökleri $2$ ve $5$ olan denklem $t^2 - 7t + 10 = 0$'dır, $t^2 + 7t + 10 = 0$ değil. İkinci denklemin kökleri $-2$ ve $-5$'tir.
:::

## Kökleri verilen bir denklem

@prop:vieta-converse kökleri verilen bir denklemi de yazar. $S$ toplamını ve $P$ çarpımını hesaplayın ve $t^2 - St + P = 0$ yazın. Katsayıların tam sayı olmasını istiyorsanız, kesirlerden kurtulmak için bir sayıyla çarpın.

::: example ex:vieta-given-roots
(a) Kökler $2 + \sqrt3$ ve $2 - \sqrt3$. Toplam 4, çarpım $4 - 3 = 1$'dir. Denklem $x^2 - 4x + 1 = 0$'dır.

(b) Kökler $\frac23$ ve $-1$. Toplam $-\frac13$, çarpım $-\frac23$'tür. $x^2 + \frac13 x - \frac23 = 0$ denklemi 3 ile çarpılınca $3x^2 + x - 2 = 0$ olur.
:::

## Fark ve çarpım

@exr:vieta-babylon içindeki Babil problemi, iki sayının toplamını değil farkını verir. Bir dikdörtgenin alanı 60'tır ve uzunluğu genişliğinden 7 fazladır. @fig:vieta-babylon, yazıcının yöntemini alanlarla gösteriyor.

::: example ex:vieta-difference
$l - w = 7$ ve $lw = 60$ olacak şekilde $l$ uzunluğunu ve $w$ genişliğini bulun.

$l$ ve $-w$ sayılarının toplamı $l - w = 7$, çarpımı $-lw = -60$'tır. @prop:vieta-converse uyarınca bunlar $t^2 - 7t - 60 = 0$ denkleminin kökleridir. Diskriminant $49 + 240 = 289 = 17^2$'dir, bu yüzden kökler $\frac{7 \pm 17}{2}$, yani $12$ ve $-5$'tir. Uzunluk $l = 12$, genişlik $w = 5$'tir.
:::

::: figure fig:vieta-babylon {fig=s15-vieta-babylon width=1}
(a) Genişliği $w$ ve uzunluğu $w + 7$ olan bir dikdörtgen. Genişliği 7 olan fazla şeridi, genişliği 3.5 olan iki eş şeride ayırın. (b) Bu şeritlerden birini üste taşıyın. Şekil, köşesinde kenarı 3.5 olan bir kare eksik olan, kenarı $w + 3.5$ olan bir karedir. Böylece $(w + 3.5)^2 = 60 + 12.25 = 72.25$ ve $w + 3.5 = 8.5$ olur.
:::

::: check chk:vieta-two-numbers
1. Şu iki sayıyı bulun: (a) toplamı 11, çarpımı 30 (b) toplamı $-3$, çarpımı $-10$ (c) toplamı 6, çarpımı 10.
2. Zihinden çözün: (a) $x^2 - 7x + 12 = 0$ (b) $x^2 + x - 20 = 0$ (c) $x^2 + 9x + 14 = 0$.
3. Kökleri $\frac12$ ve $-\frac13$ olan, katsayıları tam sayı bir denklem yazın.
4. Bir dikdörtgenin çevresi 26 ve alanı 40'tır. Kenarlarını bulun.
:::
