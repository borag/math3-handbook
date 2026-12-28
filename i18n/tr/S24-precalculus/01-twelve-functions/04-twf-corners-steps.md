---
title: "Köşeler ve basamaklar"
source: content/S24-precalculus/01-twelve-functions/04-twf-corners-steps.md
source_hash: "c56cf6d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On iki fonksiyondan ikisi, sayı doğrusunun farklı parçalarında farklı kurallarla verilir: mutlak değer ve tam değer. Grafiklerinde bir köşe ve sıçramalar vardır ve ikisi de modellerde işe yarar.

## Mutlak değer

S17'deki mutlak değer iki parçayla verilir:
$$ |x| = \begin{cases} x & \text{eğer } x \ge 0, \\ -x & \text{eğer } x < 0. \end{cases} $$
Bu, sayı doğrusunda $x$'ten 0'a olan uzaklıktır. Grafiği, @fig:twf-abs-floor içindeki resmin solunda, iki yarım doğrudan oluşur: $y$ ekseninin solunda $y = -x$ doğrusu, sağında $y = x$ doğrusu. Bu doğrular orijinde bir köşede kesişir. Fonksiyon her gerçek sayı için tanımlıdır, görüntü kümesi $y \ge 0$ olan sayılar kümesidir ve tek sıfırı $x = 0$'dır. $x \le 0$ için azalır, $x \ge 0$ için artar.

::: figure fig:twf-abs-floor {fig=s24-twf-abs-floor width=0.95}
Solda, köşesi orijinde olan $y = |x|$ grafiği. Sağda, $y = \lfloor x \rfloor$ grafiği. Her basamak sol ucunu (dolu nokta) içerir, sağ ucunu (boş nokta) içermez.
:::

::: proposition prop:twf-abs-root (Kök olarak mutlak değer)
Her gerçek sayı $x$ için $|x| = \sqrt{x^2}$ ve $|-x| = |x|$ olur. Yani mutlak değer çifttir.
:::

::: proof
$\sqrt{x^2}$ sayısı, $y^2 = x^2$ olan $y \ge 0$ sayısıdır. $|x|$ sayısı $\ge 0$'dır ve $|x|$, $x$ ya da $-x$ olduğundan $|x|^2 = x^2$ olur. Böylece $|x| = \sqrt{x^2}$ olur. Sonra $|-x| = \sqrt{(-x)^2} = \sqrt{x^2} = |x|$ bulunur.
:::

$y = x^2$ parabolü tepe noktasında yuvarlaktır ama $|x|$ grafiğinin keskin bir köşesi vardır. Bölüm 9, bir grafiğin dikliğini eğimlerle ölçer. $|x|$ grafiğinin köşesinde eğim $-1$'den 1'e sıçrar ve grafiğin köşe noktasında eğimi yoktur.

## Tam değer fonksiyonu

Bir $x$ gerçek sayısının tam değeri, $x$'e eşit ya da ondan küçük olan en büyük tam sayıdır. $\lfloor x \rfloor$ ile yazılır. Örneğin $\lfloor 2.7 \rfloor = 2$, $\lfloor 2 \rfloor = 2$ ve $\lfloor -2.3 \rfloor = -3$. Sayı doğrusunda $\lfloor x \rfloor$, $x$'in solundaki en yakın tam sayıdır; $x$ tam sayı ise $x$'in kendisidir.

$\lfloor x \rfloor$ grafiği, @fig:twf-abs-floor içindeki resmin sağında, bir merdivendir. $n \le x < n + 1$ aralığında fonksiyon sabit $n$ değerini alır. Her tam sayıda değer 1 sıçrar. Her basamağın sol ucundaki dolu nokta $\lfloor n \rfloor = n$ olduğunu, sağ ucundaki boş nokta ise basamağın $(n + 1, n)$ noktasını içermediğini gösterir.

::: proposition prop:twf-floor ($x - 1$ ile $x$ arasında)
Her gerçek sayı $x$ için
$$ x - 1 < \lfloor x \rfloor \le x. $$
:::

::: proof
$n = \lfloor x \rfloor$ olsun. Tanıma göre $n \le x$ olur. $n + 1$ sayısı $n$'den büyük bir tam sayıdır, bu yüzden $\le x$ değildir, çünkü $n$ böyle sayıların en büyüğüdür. Demek ki $n + 1 > x$, yani $n > x - 1$ olur.
:::

Demek ki merdiven, $y = x - 1$ ve $y = x$ doğrularının arasında kalır. Tam değer fonksiyonu her gerçek sayı için tanımlıdır. Görüntü kümesi bütün tam sayıların kümesidir. Sıfırları, $0 \le x < 1$ olan $x$ sayılarıdır: sıfırlardan oluşan bütün bir aralık. Fonksiyon hiçbir zaman azalmaz: $a < b$ ise $\lfloor a \rfloor \le \lfloor b \rfloor$ olur. Ama artan değildir, çünkü her basamakta sabittir.

::: pitfall pit:twf-floor-negative (Negatif bir sayının tam değeri)
Tam değer, “ondalıkları atılmış sayı” değildir. $2.7$ için ikisi aynıdır: ikisi de 2 verir. $-2.3$ için ondalıkları atmak $-2$ verir ama $-2 > -2.3$ olduğundan $-2$, $-2.3$'ün solunda değildir. Tam değer $\lfloor -2.3 \rfloor = -3$ olur. Aynı biçimde $\lfloor -0.5 \rfloor = -1$ iken $\lfloor 0.5 \rfloor = 0$ olur. Yani tam değer fonksiyonu ne çifttir ne de tektir.
:::

## Yuvarlama

Bir sayıyı en yakın tam sayıya yuvarlamak için ona en yakın tam sayıyı alırız ve sayı tam ortadaysa yukarı yuvarlarız. Tam değer fonksiyonuyla bu tek bir formüldür:
$$ r(x) = \left\lfloor x + \tfrac{1}{2} \right\rfloor. $$

::: example ex:twf-round (Tam değerle yuvarlama)
$r(1.3) = \lfloor 1.8 \rfloor = 1$, $r(1.7) = \lfloor 2.2 \rfloor = 2$ ve $r(2.5) = \lfloor 3 \rfloor = 3$. @prop:twf-floor gereğince $x + \frac{1}{2} - 1 < r(x) \le x + \frac{1}{2}$ olur, yani $|r(x) - x| \le \frac{1}{2}$ olur: yuvarlama bir sayıyı en çok yarım kadar kaydırır. @fig:twf-round, $r$ grafiğini gösteriyor. Bu, tam değer merdiveninin $\frac{1}{2}$ kadar sola ötelenmiş hâlidir.
:::

::: figure fig:twf-round {fig=s24-twf-round width=0.55}
En yakın tam sayıya yuvarlayan $r(x) = \lfloor x + \frac{1}{2} \rfloor$ grafiği. Her basamak $n - \frac{1}{2}$'den $n + \frac{1}{2}$'ye uzanır ve kesikli $y = x$ doğrusundan en çok $\frac{1}{2}$ uzakta kalır.
:::

## Ağırlığa göre fiyatlar

Birçok fiyat basamak basamak artar. Bir kargo şirketi, bir paketin her 20 g'ı için ücret alabilir ve başlanmış her 20 g'lık blok tam sayılır. Bir otopark, başlanmış her saat için ücret alabilir.

::: example ex:twf-postage (Ağırlığa göre bir paket)
Bir kargo şirketi, bir paket için başlanmış her 20 g'lık blok başına 1.20 lira alıyor. 45 g'lık bir paket üç blok başlatır: 0-20, 20-40 ve 40-60. Bu yüzden $3 \times 1.20 = 3.60$ lira tutar. 20'nin katı olmayan bir $w$ gram ağırlığı için başlanmış blok sayısı $\left\lfloor \frac{w}{20} \right\rfloor + 1$ olur ve fiyat şudur:
$$ P(w) = 1.20 \left( \left\lfloor \tfrac{w}{20} \right\rfloor + 1 \right). $$
$w = 45$ için bu, $1.20 \times (2 + 1) = 3.60$ verir. Tam 40 g'lık bir paket iki blok başlatır ama formül üç verir: 20'nin katı için ayrı bir kurala ihtiyaç vardır. @exr:twf-ceiling alıştırması bütün ağırlıklar için tek bir formül verir.
:::

::: check chk:twf-corners-steps
1. $\lfloor 3.99 \rfloor$, $\lfloor -3.99 \rfloor$, $\lfloor \pi \rfloor$ ve $\lfloor -\pi \rfloor$ değerlerini hesaplayın.
2. $\lfloor x \rfloor = -2$ denklemini çözün ve çözümü bir sayı doğrusunda çizin.
3. $|x - 1| = 3$ denklemini çözün.
4. @ex:twf-postage örneğinde 59 g'lık bir paket ne kadar tutar, 61 g'lık bir paket ne kadar tutar?
:::
