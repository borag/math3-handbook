---
title: "Tek fonksiyonlar"
source: content/S17-functions-and-graphs/03-symmetry/02-eo-odd.md
source_hash: "f6d755d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^3$ grafiği $y$ eksenine göre simetrik değildir: solda $x$ ekseninin altında, sağda $x$ ekseninin yukarısındadır. Grafiğin başka bir simetrisi vardır. $(2, 8)$ ve $(-2, -8)$ noktaları grafik üzerindedir ve orijin, bu iki nokta arasındaki doğru parçasının orta noktasıdır. Grafiğe orijin etrafında yarım dönüş (180° dönme) yaptırın: kendi üzerine düşer. Bunun nedeni $(-x)^3 = -x^3$ kuralıdır.

## Tanım

::: definition def:eo-odd (Tek fonksiyon)
$f$, tanım kümesi $D$ simetrik olan bir fonksiyon olsun. $D$ içindeki her $x$ için $f(-x) = -f(x)$ ise $f$ tektir.
:::

Bu türden fonksiyonlara **tek fonksiyon**lar denir. $x$, $x^3$, $x^5$, $\frac1x$ ve $\frac{1}{x^3}$ fonksiyonları tektir. Örneğin her $x \ne 0$ için $\frac{1}{-x} = -\frac1x$ olur. $mx$ fonksiyonu her $m$ sayısı için tektir, bu yüzden orijinden geçen her doğru, düşey doğru dışında, bir fonksiyonun grafiğidir ve bu fonksiyon tektir.

## Tek fonksiyonun grafiği

Orijin etrafındaki yarım dönüş $(p, q)$ noktasını $(-p, -q)$ noktasına gönderir. Bir nokta kümesi, yarım dönüş onu kendi üzerine gönderiyorsa orijine göre simetriktir.

::: theorem thm:eo-odd-graph (Tek fonksiyonun grafiği)
$f$, tanım kümesi simetrik olan bir fonksiyon olsun. $f$, ancak ve ancak grafiği orijine göre simetrikse tektir: grafiğin her $(p, q)$ noktası için $(-p, -q)$ noktası da grafik üzerindedir.
:::

::: proof
$f$ tek fonksiyon olsun ve $(p, q)$ grafik üzerinde olsun, yani $q = f(p)$. $-p$ sayısı tanım kümesindedir ve $f(-p) = -f(p) = -q$ olur. Böylece $(-p, -q)$ grafik üzerindedir.

Şimdi grafik bu özelliğe sahip olsun ve $x$ tanım kümesinde olsun. $(x, f(x))$ noktası grafik üzerindedir, bu yüzden $(-x, -f(x))$ de grafik üzerindedir. Grafiğin $-x$ üzerindeki noktasının yüksekliği $f(-x)$'tir. Demek ki $f(-x) = -f(x)$ olur ve $f$ tek fonksiyondur.
:::

Bölüm 2'nin diliyle, $f$ ancak ve ancak $-f(-x) = f(x)$ ise, yani grafiğin yarım dönüşle elde edilen görüntüsü grafiğin kendisiyse tektir.

::: example ex:eo-cubic
$f(x) = x^3 - 3x$ olsun. O zaman $f(-x) = -x^3 + 3x = -(x^3 - 3x) = -f(x)$ olur. Demek ki $f$ tek fonksiyondur. @fig:eo-odd grafiği gösteriyor. $(1, -2)$ noktası grafik üzerindedir, bu yüzden $(-1, 2)$ de grafik üzerindedir. $x(x^2 - 3) = 0$ denkleminden kökler $0$ ve $\pm\sqrt3$ bulunur. Grafiğin $y$ ekseninin solunda bir tepe noktası, sağında bir çukur noktası vardır ve yarım dönüş bunları birbirinin yerine getirir.
:::

::: figure fig:eo-odd {fig=s17-eo-odd width=0.8}
$y = x^3 - 3x$ tek fonksiyonu. Orijin etrafındaki yarım dönüş grafiği kendi üzerine gönderir. $(1, -2)$ ve $(-1, 2)$ noktaları bir nokta çiftidir ve orijin, aralarındaki doğru parçasının orta noktasıdır.
:::

## 0'da tanımlı bir tek fonksiyonun grafiği orijinden geçer

::: proposition prop:eo-odd-zero (Sıfırdaki değer)
$f$ tek fonksiyon olsun ve 0 tanım kümesinde olsun. O zaman $f(0) = 0$ olur.
:::

::: proof
$f(-x) = -f(x)$ eşitliğinde $x = 0$ koyun. Bu $f(0) = -f(0)$ verir, yani $2f(0) = 0$ ve $f(0) = 0$ olur.
:::

Bu önerme hızlı bir kontrol verir. $x^3 + 1$ fonksiyonunun 0'daki değeri 1'dir, bu yüzden tek fonksiyon değildir. $\frac1x$ fonksiyonu tektir ve grafiği orijinden geçmez, ama 0 tanım kümesinde değildir. @fig:eo-reciprocal ikisini de gösteriyor.

::: figure fig:eo-reciprocal {fig=s17-eo-reciprocal width=1}
(a) $y = \frac1x$ tek fonksiyonu: iki kolu, yarım dönüş altında birbirinin görüntüsüdür. (b) $y = x^3 + 1$ fonksiyonu tek değildir: $(0, 1)$ noktasından geçer ve grafiğin yarım dönüşle elde edilen görüntüsü (kesikli çizgi) başka bir eğridir.
:::

::: example ex:eo-range-odd
Tek fonksiyon $q$ değerini alıyorsa $-q$ değerini de alır: $f(x) = q$ ise $f(-x) = -q$ olur. Bu yüzden tek fonksiyonun görüntü kümesi simetrik bir kümedir. Bölüm 1'de $\frac{x}{x^2 + 1}$ fonksiyonunun görüntü kümesinin $\left[-\frac12, \frac12\right]$ olduğunu bulmuştuk (@prop:dom-range-discriminant). Bu fonksiyon tek fonksiyondur: $\frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1}$. Demek ki görüntü kümesinin simetrik olması bir rastlantı değildir.
:::

## Çift, tek ya da ikisi de değil

Çoğu fonksiyon ne çifttir ne de tektir. $x^2 + x$ fonksiyonunda $f(1) = 2$ ve $f(-1) = 0$ olur. $f(-1) \ne f(1)$ olduğu için çift değildir, $f(-1) \ne -f(1)$ olduğu için de tek değildir. Hem çift hem tek olan fonksiyon yalnızca sıfır fonksiyonudur: her simetrik tanım kümesinde bir tane vardır.

::: proposition prop:eo-both (Çift ve tek)
$f$'nin tanım kümesi $D$ simetrik olsun. $f$ hem çift hem tek ise $D$ içindeki her $x$ için $f(x) = 0$ olur.
:::

::: proof
$D$ içindeki $x$ için, $f$ çift olduğundan $f(-x) = f(x)$, tek olduğundan $f(-x) = -f(x)$ olur. Böylece $f(x) = -f(x)$ ve $f(x) = 0$ olur.
:::

::: pitfall pit:eo-not-opposite (Çift olmamak tek olmak demek değildir)
Bu sözcükler sayılardan gelir ve her tam sayı çifttir ya da tektir. Fonksiyonlarda bu geçerli değildir: $x^2 + x$ ne çifttir ne de tektir. Bir fonksiyonun tek fonksiyon olduğunu göstermek için $f(-x) = -f(x)$ eşitliğini ispatlayın. Çift olmadığını söyleyerek sonuca varmayın.
:::

::: check chk:eo-odd
1. Bunlardan hangileri en geniş tanım kümelerinde tek fonksiyondur: $5x^3 - x$, $x^3 + x^2$, $\frac{x}{x^2 - 4}$, $x^3 - 2$, $\frac{1}{x}$?
2. Bir $f$ tek fonksiyonu için $f(3) = 4$'tür. $f(-3)$ değerini bulun. 0 tanım kümesindeyse $f(0)$ kaçtır?
3. $f$ tek fonksiyonunun grafiği $(-2, 5)$ noktasından geçiyor. Grafiğin başka bir noktasını söyleyin.
4. $f(x) = x|x|$ fonksiyonunun çift mi, tek mi, yoksa ikisi de değil mi olduğuna karar verin.
:::
