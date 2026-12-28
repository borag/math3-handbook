---
title: "Grafiği hareket ettirmek: dönüşümler"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/03-expf-moving.md
source_hash: "8198b0b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S17 grafikleri hareket ettirdi: yukarı ve aşağı, sola ve sağa, uzatılmış ve yansıtılmış. Bu kısımda $y = b^x$ fonksiyonunun grafiğini hareket ettireceğiz. İlk olarak bir sürpriz var: üstel bir fonksiyonda yatay öteleme, düşey uzatmayla (ya da sıkıştırmayla) aynıdır.

## Öteleme bir uzatmadır

::: proposition prop:expf-shift-stretch (Öteleme bir uzatmadır)
$b > 0$ ve $b \ne 1$ olsun, $h$ de bir gerçek sayı olsun. O zaman şu eşitlik geçerlidir:
$$ b^{x + h} = b^h \cdot b^x \qquad \text{her gerçek sayı için: } x. $$
Yani $y = b^x$ grafiğinin $h$ birim sola ötelenmiş hâli, $y = b^x$ grafiğinin $b^h$ çarpanıyla düşey olarak uzatılmış hâlidir.
:::

::: proof
Bu eşitlik, gerçek sayı üsler için çarpım kuralıdır (@thm:rexp-laws). S17'ye göre $y = f(x + h)$ grafiği, $y = f(x)$ grafiğinin $h$ birim sola ötelenmiş hâlidir (@thm:tr-horizontal). $y = k \cdot f(x)$ grafiği ise $y = f(x)$ grafiğine $k$ çarpanıyla [[vertical-stretch|düşey uzatma]] uygulanmış hâlidir (@thm:tr-vertical-stretch). Burada ikisi de aynı fonksiyonu verir.
:::

::: example ex:expf-shift
$y = 2^{x + 1}$ grafiği, $y = 2^x$ grafiğinin 1 birim sola ötelenmiş hâlidir. Aynı zamanda $y = 2 \cdot 2^x$ grafiğidir: her yükseklik iki katına çıkar. Aynı biçimde $y = 3 \cdot 2^x$ grafiği, $y = 2^x$ grafiğinin $h$ birim sola ötelenmiş hâlidir; burada $2^h = 3$'tür. $2 < 3 < 4$ olduğundan bu sayı 1 ile 2 arasındadır ve Bölüm 7 ona $\log_2 3 \approx 1.585$ der. @fig:expf-same-curve iki ötelemeyi de gösterir.
:::

::: figure fig:expf-same-curve {fig=s18-expf-same-curve width=0.9}
(a) $y = 2^x$ grafiğini bir birim sola ötelemek, her yüksekliği iki katına çıkarmakla aynı eğriyi verir: $y = 2^{x + 1} = 2 \cdot 2^x$ eğrisi. (b) $y = 3 \cdot 2^x$ eğrisi, $y = 2^x$ grafiğinin yaklaşık 1.585 birim sola ötelenmiş hâlidir.
:::

Demek ki $a > 0$ ise, $b$ tabanı aynı olan bütün $y = a \cdot b^x$ eğrilerinin biçimi aynıdır: her biri $y = b^x$ grafiğinin yatay ötelenmiş hâlidir. Bu, parabollerde doğru değildir: $y = 2x^2$, $y = x^2$'den daha dardır ve hiçbir öteleme birini ötekine dönüştürmez.

## Yansımalar

::: proposition prop:expf-mirrors (İki yansıma)
$b > 0$ ve $b \ne 1$ olsun.

1. $y = b^{-x}$ grafiği, $y = b^x$ grafiğinin $y$ eksenine göre simetriğidir ve $b^{-x} = \left(\frac{1}{b}\right)^x$ olur.
2. $y = -b^x$ grafiği, $y = b^x$ grafiğinin $x$ eksenine göre simetriğidir. Görüntü kümesi bütün negatif sayıların kümesidir.
:::

::: proof
Önermenin 1. maddesi için, [[reflection-y-axis|y eksenine göre yansıma]] $f$ grafiğini $y = f(-x)$ grafiğine dönüştürür (@thm:tr-mirror-y). Kuvvet kuralına göre $b^{-x} = \left(b^{-1}\right)^x = \left(\frac{1}{b}\right)^x$ olur. 2. madde için, [[reflection-x-axis|x eksenine göre yansıma]] $f$ grafiğini $y = -f(x)$ grafiğine dönüştürür (@thm:tr-mirror-x). $-b^x$ değerleri pozitif sayıların negatifleridir, bu yüzden negatif sayıları doldururlar.
:::

Yani tabanı 0 ile 1 arasında olan fonksiyonlar yeni bir aile değildir: $0.5^x$ grafiği, $2^x$ grafiğinin $y$ eksenine göre simetriğidir. $y = -2^x$ gibi bir fonksiyon, tanımımıza göre üstel fonksiyon değildir ama hareket ettirilmiş bir üstel fonksiyondur.

## Yukarı ve aşağı: yeni bir asimptot

$y = b^x + k$ grafiği, $y = b^x$ grafiğinin $k$ birim yukarı ötelenmiş hâlidir. Her nokta hareket eder ve asimptot da onlarla birlikte hareket eder: $y = k$ doğrusu olur. Görüntü kümesi bütün $y > k$ sayıları olur.

::: example ex:expf-sketch
$y = 3 - 2^{x - 1}$ grafiğini kabaca çizin, asimptotunu, görüntü kümesini ve $x$-kesenini ve $y$-kesenini bulun.

Grafiği $y = 2^x$'ten üç hareketle kurun. Onu 1 birim sağa öteleyip $y = 2^{x - 1}$ elde edin. $x$ eksenine göre yansıtıp $y = -2^{x - 1}$ elde edin. 3 birim yukarı öteleyip $y = 3 - 2^{x - 1}$ elde edin.

İlk iki hareket $y = 0$ asimptotunu korur, çünkü yana öteleme ve $x$ eksenine göre yansıma bu doğruyu yerinde bırakır. Son hareket onu sol uçta $y = 3$ doğrusuna taşır. Görüntü kümesi bütün $y < 3$ sayılarıdır. $x = 0$ için $y = 3 - \frac{1}{2} = \frac{5}{2}$ bulunur. Grafik $x$ ekseniyle $2^{x - 1} = 3$ olduğu yerde kesişir. @thm:expf-range gereğince böyle tek bir $x$ vardır. $2^1 = 2 < 3 < 4 = 2^2$ olduğundan $1 < x - 1 < 2$, yani $2 < x < 3$ olur. Hesap makinesi $x \approx 2.585$ verir. @fig:expf-sketch üç hareketi gösterir.
:::

::: figure fig:expf-sketch {fig=s18-expf-sketch width=0.92}
@ex:expf-sketch örneğinin üç hareketi. (a) $y = 2^x$ ve bunun bir birim sağa ötelenmiş hâli $y = 2^{x - 1}$. (b) $x$ eksenine göre simetriği $y = -2^{x - 1}$. (c) Son grafik $y = 3 - 2^{x - 1}$, asimptotu $y = 3$, $y$ eksenini kestiği $\left(0, \frac{5}{2}\right)$ noktası ve 2.585 civarındaki sıfırıyla.
:::

::: pitfall pit:expf-asymptote (Asimptot 0'da kalır)
Canan $y = 2^x - 4$ grafiğini çiziyor ve eğriyi, $2^x$'te olduğu gibi solda $x$ eksenine yaklaştırıyor. Oysa her nokta 4 birim aşağı hareket etti ve asimptot da öyle: asimptot $y = -4$ doğrusudur. Eğri $x$ eksenini $2^x = 4$ olan $x = 2$'de keser. Asimptotu her zaman grafikle birlikte hareket ettirin.
:::

## Yatay uzatmalar tabanı değiştirir

[[horizontal-stretch|Yatay uzatma]] da yeni bir şey vermez. Kuvvet kuralına göre $b^{cx} = \left(b^c\right)^x$ olur. Yani $y = 2^{x/2}$ grafiği, $y = 2^x$ grafiğinin yatay olarak 2 katına uzatılmış hâlidir ve aynı zamanda tabanı $2^{1/2} = \sqrt{2}$ olan üstel fonksiyonun grafiğidir. @fig:expf-family içinde, tabanı 5 olan eğri yeni bir biçim değildir: tabanı 2 olan eğrinin yatay olarak sıkıştırılmış hâlidir.

::: proposition prop:expf-all-bases (Bütün tabanlar için tek biçim)
$b > 1$ olsun. $2^c = b$ olan tek bir $c > 0$ sayısı vardır ve her $x$ için $b^x = 2^{cx}$ olur. Yani $y = b^x$ grafiği, $y = 2^x$ grafiğine $\frac{1}{c}$ çarpanıyla yatay uzatma uygulanmış hâlidir.
:::

::: proof
@thm:expf-range gereğince $2^c = b$ olan tek bir $c$ gerçek sayısı vardır. $b > 1 = 2^0$ ve $2^x$ artan olduğundan $c > 0$ olur. Kuvvet kuralına göre $b^x = \left(2^c\right)^x = 2^{cx}$ olur. S17'ye göre $y = f(cx)$, $y = f(x)$ grafiğinin $\frac{1}{c}$ çarpanıyla yatay olarak uzatılmış hâlidir (@thm:tr-horizontal-stretch).
:::

::: check chk:expf-moving
1. $y = 5 \cdot 3^x$ fonksiyonunu $y = 3^{x + h}$ biçiminde yazın. $h$ hangi iki doğal sayı arasındadır?
2. $y = 2^{x + 3} - 1$ fonksiyonunun asimptotunu, görüntü kümesini ve $y$ eksenini kestiği noktayı bulun.
3. $y = 4^x$ grafiğini $y = \left(\frac{1}{4}\right)^x$ grafiğine hangi hareket dönüştürür? Ya $y = 2^x$ grafiğine?
4. $y = 1 - \left(\frac{1}{2}\right)^x$ grafiğini anlatın: asimptotunu, görüntü kümesini ve $x$ ekseniyle kesiştiği noktayı bulun.
:::
