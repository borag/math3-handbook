---
title: "Uzatma ve sıkıştırma"
source: content/S17-functions-and-graphs/02-moving-graphs/03-tr-stretch.md
source_hash: "190a17e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öteleme, bir grafiği şeklini değiştirmeden taşır. Uzatma ise şekli değiştirir. Ekrandaki bir fotoğraf boyuna ya da enine çekilerek büyütülebilir. Aynı biçimde bir grafik $x$ ekseninden uzağa ya da $y$ ekseninden uzağa çekilebilir. Çıktıyı çarpmak birincisini yapar. Girdiyi çarpmak ikincisini yapar ve ötelemelerde olduğu gibi ters bir etki verir.

## Çıktıyı çarpmak

$a > 0$ olsun ve $f$'nin tanım kümesinde $g(x) = a f(x)$ olsun. Her değer $a$ ile çarpılır. Noktalar düşey doğrular boyunca hareket eder ve her nokta $x$ eksenine yaklaşır ya da ondan uzaklaşır. Bu kısımda bir nokta için $(p, q)$ yazarız, çünkü $a$ ve $b$ harfleri çarpanlardır.

::: theorem thm:tr-vertical-stretch (Düşey uzatma)
$f$ bir fonksiyon olsun, $a > 0$ olsun ve $f$'nin tanım kümesinde $g(x) = a f(x)$ olsun. O zaman $(p, q)$ noktası, ancak ve ancak $(p, aq)$ noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir.
:::

::: proof
$f$ ve $g$'nin tanım kümeleri aynıdır. $p$ bu kümede olsun. $(p, q)$ noktası, ancak ve ancak $q = f(p)$ ise $f$'nin grafiği üzerindedir. $a \ne 0$ olduğu için bu, ancak ve ancak $aq = a f(p) = g(p)$ ise, yani $(p, aq)$ noktası $g$'nin grafiği üzerindeyse doğrudur.
:::

Bu harekete $a$ çarpanıyla **düşey uzatma** denir. Her noktanın $x$ eksenine uzaklığı $a$ ile çarpılır. $a > 1$ için grafik daha yüksek olur. $0 < a < 1$ için daha basık olur ve bu harekete sıkıştırma diyebiliriz. $x$ ekseni üzerindeki noktalar yerinden oynamaz, bu yüzden $f$ ve $g$'nin kökleri aynıdır. Tanım kümesi değişmez, görüntü kümesi $a$ ile çarpılır.

::: example ex:tr-shape-tall
@fig:tr-vstretch, @fig:tr-shape içindeki $f$ fonksiyonu için $y = 2f(x)$ ve $y = \frac12 f(x)$ grafiklerini gösteriyor. $(-1, 3)$ noktası $(-1, 6)$ noktasına ve $(-1, 1.5)$ noktasına gider. $(1, 0)$ noktası olduğu yerde kalır. $[0, 3]$ görüntü kümesi $[0, 6]$ ve $\left[0, \frac32\right]$ olur.
:::

::: figure fig:tr-vstretch {fig=s17-tr-vstretch width=0.8}
$f$'nin grafiği (düz çizgi), $y = 2f(x)$ grafiği (kesikli çizgi, daha yüksek) ve $y = \frac12 f(x)$ grafiği (noktalı çizgi, daha basık). Her nokta düşey bir doğru boyunca hareket eder. $x$ ekseni üzerindeki $(1, 0)$ noktası yerinden oynamaz.
:::

## Girdiyi çarpmak

$b > 0$ olsun ve $g(x) = f(bx)$ olsun. $g$ makinesi girdiyi $b$ ile çarpar, sonra $f$'yi çalıştırır. Yani $g$, ancak ve ancak $f$ makinesi $bx$ sayısını kabul ederse $x$'i kabul eder.

::: theorem thm:tr-horizontal-stretch (Yatay uzatma)
$f$ bir fonksiyon olsun, $b > 0$ olsun ve $bx$'in $f$'nin tanım kümesinde olduğu her $x$ için $g(x) = f(bx)$ olsun. O zaman $(p, q)$ noktası, ancak ve ancak $\left(\frac{p}{b}, q\right)$ noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir.
:::

::: proof
$(p, q)$ noktası $f$'nin grafiği üzerinde olsun, yani $q = f(p)$. $x = \frac{p}{b}$ sayısı için $bx = p$ olur ve $p$, $f$'nin tanım kümesindedir. Ayrıca $g\left(\frac{p}{b}\right) = f(p) = q$. Yani $\left(\frac{p}{b}, q\right)$ noktası $g$'nin grafiği üzerindedir.

Şimdi $(c, q)$ noktası $g$'nin grafiği üzerinde olsun. $p = bc$ alın. O zaman $p$, $f$'nin tanım kümesindedir ve $q = g(c) = f(bc) = f(p)$. Yani $(p, q)$ noktası $f$'nin grafiği üzerindedir ve $(c, q) = \left(\frac{p}{b}, q\right)$.
:::

Bu harekete $\frac1b$ çarpanıyla **yatay uzatma** denir. Her noktanın $y$ eksenine uzaklığı $\frac1b$ ile çarpılır. Yani $f(2x)$, grafiği genişliğinin yarısına sıkıştırır, $f\left(\frac{x}{2}\right)$ ise iki katı genişliğe çeker. Nedeni ötelemelerdekiyle aynıdır. $f(2x)$ fonksiyonu $x = 1$ noktasında, $f$'nin 2 noktasında yaptığını yapar. Erken davranır ve her olay girdinin yarısında gerçekleşir. $y$ ekseni üzerindeki noktalar yerinden oynamaz. Görüntü kümesi değişmez, tanım kümesi $\frac1b$ ile çarpılır.

::: example ex:tr-shape-wide
@fig:tr-hstretch, $y = f(2x)$ ve $y = f\left(\frac x2\right)$ grafiklerini gösteriyor. $f(2x)$ için $(-1, 3)$ noktası $\left(-\frac12, 3\right)$ noktasına gider ve $[-3, 3]$ tanım kümesi $\left[-\frac32, \frac32\right]$ olur: $x$ girdisine, $-3 \le 2x \le 3$ olduğunda izin verilir. $f\left(\frac x2\right)$ için $(-1, 3)$ noktası $(-2, 3)$ noktasına gider ve tanım kümesi $[-6, 6]$ olur. Görüntü kümesi iki durumda da $[0, 3]$ kalır.
:::

::: figure fig:tr-hstretch {fig=s17-tr-hstretch width=1}
$f$'nin grafiği (düz çizgi), $y = f(2x)$ grafiği (kesikli çizgi, yarı genişlikte) ve $y = f\left(\frac x2\right)$ grafiği (noktalı çizgi, iki kat genişlikte). Her nokta yatay bir doğru boyunca hareket eder. $y$ ekseni üzerindeki $(0, 1.5)$ noktası yerinden oynamaz.
:::

## Bir hareket için iki ad

Bazı fonksiyonlarda yatay uzatma ile düşey uzatma aynı grafiği verir. $f(x) = x^2$ için $f(2x) = (2x)^2 = 4x^2 = 4f(x)$ olur. Yani $y = 4x^2$ grafiği, $y = x^2$ parabolünün genişliğinin yarısına sıkıştırılmış hâlidir ve aynı parabolün yüksekliğinin dört katına çekilmiş hâlidir. Aynı biçimde $x \ge 0$ için
$$ \sqrt{4x} = \sqrt4 \cdot \sqrt x = 2\sqrt x. $$
@fig:tr-squares iki durumu da gösteriyor. $a > 0$ olan bütün $y = ax^2$ parabolleri benzerdir: $y = x^2$ parabolünün her $(p, p^2)$ noktasının iki koordinatını da $\frac1a$ ile çarparsak $y = ax^2$ üzerindeki $\left(\frac pa, \frac{p^2}{a}\right)$ noktasını buluruz. Her biri, başka bir ölçekte görülen $y = x^2$ parabolüdür.

::: figure fig:tr-squares {fig=s17-tr-squares width=1}
(a) $y = x^2$ (düz çizgi) ve $y = (2x)^2 = 4x^2$ (kesikli çizgi). Genişliğin yarısına sıkıştırma ile yüksekliğin dört katına uzatma aynı eğriyi verir. (b) $y = \sqrt x$ (düz çizgi) ve $y = \sqrt{4x} = 2\sqrt x$ (kesikli çizgi).
:::

::: proposition prop:tr-power-stretch (Kuvvetlerin uzatılması)
$n$ pozitif bir tam sayı olsun, $f(x) = x^n$ olsun ve $b > 0$ olsun. O zaman her $x$ için $f(bx) = b^n f(x)$ olur. Yani $y = x^n$ grafiği için $\frac1b$ çarpanıyla yatay uzatma, $b^n$ çarpanıyla düşey uzatmadır.
:::

::: proof
$f(bx) = (bx)^n = b^n x^n = b^n f(x)$, çünkü bir çarpımın kuvveti, kuvvetlerin çarpımıdır.
:::

@fig:tr-shape içindeki $f$ fonksiyonu bu türden bir özelliğe sahip değildir. $y = f(2x)$ ve $y = 2f(x)$ grafiklerinin tanım kümeleri farklıdır, $\left[-\frac32, \frac32\right]$ ve $[-3, 3]$, bu yüzden grafikler farklıdır.

::: example ex:tr-replay
Bir ses kaydı, başlangıçtan $t$ saniye sonra mikrofondaki hava basıncını $P(t)$ olarak verir. İki kat hızla çalındığında $t$ anındaki ses, kaydın $2t$ anındaki sesidir, yani $P(2t)$'dir. Grafik genişliğinin yarısına sıkışır. 60 saniyelik bir kayıt 30 saniye sürer, çünkü $P(2t)$ için $0 \le 2t \le 60$ gerekir. Her dalga yarı kadar uzundur, bu yüzden ses daha incedir.
:::

::: pitfall pit:tr-factor-direction (Yatay uzatmanın çarpanı)
$f(3x)$ grafiğinin genişliği, $f$'nin grafiğinin genişliğinin üçte biridir, üç katı değil. $f$'nin $x = 6$ noktası $x = 2$ noktasına gider, çünkü $3 \cdot 2 = 6$. Ötelemelerde olduğu gibi bir noktayla deneyin: yeni fonksiyon, $f$'nin $p$ noktasında yaptığını nerede yapıyor? $3x = p$ denklemini çözün.
:::

::: check chk:tr-stretch
1. $(4, -2)$ noktası $f$'nin grafiği üzerindedir. $y = 3f(x)$ grafiği üzerinde hangi nokta, $y = f(4x)$ grafiği üzerinde hangi nokta vardır?
2. $f$'nin tanım kümesi $[-2, 6]$ ve görüntü kümesi $[1, 5]$'tir. $y = \frac12 f(x)$ ve $y = f(2x)$ için tanım kümesini ve görüntü kümesini bulun.
3. $\left(\frac x3\right)^2 = \frac19 x^2$ olduğunu gösterin. $y = \frac19 x^2$ grafiğini iki biçimde anlatın.
4. $y = \sqrt{9x}$ grafiği, $y = \sqrt x$ grafiğinin bir düşey uzatması mıdır? Hangi çarpanla?
:::
