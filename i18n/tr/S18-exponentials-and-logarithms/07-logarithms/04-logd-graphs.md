---
title: "Logaritmanın grafiği"
source: content/S18-exponentials-and-logarithms/07-logarithms/04-logd-graphs.md
source_hash: "ab7d5f72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sabit bir $b$ tabanı için her pozitif $x$ sayısının bir $\log_b x$ logaritması vardır. Yani logaritma $x$'in bir fonksiyonudur ve bir grafiği vardır. Bu kısımda onu, $b^x$ grafiğinin $y = x$ doğrusuna göre simetriği olarak çiziyoruz.

## Ters olarak logaritma

::: definition def:logd-function (Logaritma fonksiyonu)
$b > 0$ ve $b \ne 1$ olsun. Tanım kümesi $x > 0$ olan bütün sayılardan oluşan $x \mapsto \log_b x$ fonksiyonuna $b$ tabanlı **logaritma fonksiyonu** denir.
:::

@thm:expf-range gereğince $f(x) = b^x$ her pozitif değeri tam bir kez alır ($b > 1$ için bkz. @thm:expf-shape). Demek ki $f$ birebirdir ve görüntü kümesi bütün pozitif sayıların kümesidir. Bu yüzden $f$'nin tanım kümesi bütün pozitif sayılar olan bir [[inverse-of-function|ters fonksiyonu]] $f^{-1}$ vardır (@def:finv-inverse). $y > 0$ için $f^{-1}(y)$, $b^x = y$ olan $x$ sayısıdır ve bu sayı $\log_b y$'dir. Demek ki logaritma fonksiyonu, üstel fonksiyonun tersidir.

::: theorem thm:logd-inverse (Logaritma fonksiyonu, üstel fonksiyonun tersidir)
$b > 0$ ve $b \ne 1$ olsun ve $f(x) = b^x$ olsun. O zaman her $x > 0$ için $f^{-1}(x) = \log_b x$ olur ve:

1. $\log_b$ fonksiyonunun [[function-domain|tanım kümesi]] bütün pozitif sayıların kümesidir;
2. $\log_b$ fonksiyonunun [[function-range|görüntü kümesi]] bütün gerçek sayıların kümesidir;
3. $y = \log_b x$ grafiği, $y = b^x$ grafiğinin $y = x$ doğrusuna göre simetriğidir;
4. $b > 1$ için $\log_b$ fonksiyonu artandır, $0 < b < 1$ için azalandır.
:::

::: proof
Birinci ifade yukarıdaki gerekçedir. $f^{-1}$'in tanım kümesi $f$'nin görüntü kümesidir ve bu küme @thm:expf-range gereğince bütün pozitif sayıların kümesidir. $f^{-1}$'in görüntü kümesi $f$'nin tanım kümesidir, yani bütün gerçek sayıların kümesidir: her gerçek $t$ sayısı, $\log_b b^t$ logaritmasıdır (@prop:logd-cancel). Teoremin 3. maddesi @thm:finv-mirror teoremidir. 4. madde için, $f$ fonksiyonu $b > 1$ iken artandır (@thm:expf-shape), $0 < b < 1$ iken azalandır (Bölüm 3'teki sıralama kuralı). Artan ya da azalan bir fonksiyonun tersi de aynı özelliğe sahiptir (@prop:finv-increasing).
:::

@fig:logd-mirror bu simetriyi 2 tabanı için gösteriyor. $2^x$ grafiğindeki $(3, 8)$ noktası, $\log_2 x$ grafiğinde $(8, 3)$ noktası olur. $(0, 1)$ noktası $(1, 0)$ olur. $2^x$ grafiğinin sol uçtaki $y = 0$ yatay asimptotu, alt uçta $x = 0$ düşey doğrusu olur. Okul kitapları bunu şöyle yazar: $f: \mathbb{R} \to \mathbb{R}^+$, $f(x) = b^x$ fonksiyonu birebir ve örtendir; tersi $f^{-1}: \mathbb{R}^+ \to \mathbb{R}$, $f^{-1}(x) = \log_b x$ fonksiyonudur.

::: figure fig:logd-mirror {fig=s18-logd-mirror width=0.6}
$y = 2^x$ ve $y = \log_2 x$ grafikleri, kesikli $y = x$ doğrusuna göre birbirinin simetriğidir. Birinci grafikteki $(0, 1)$, $(1, 2)$ ve $(2, 4)$ noktaları, ikinci grafikteki $(1, 0)$, $(2, 1)$ ve $(4, 2)$ noktalarına karşılık gelir.
:::

Teoremin 4. maddesi eşitsizliklerde işe yarar. $b > 1$ ve $0 < u < v$ için $\log_b u < \log_b v$ olur; $0 < b < 1$ ise eşitsizlik yön değiştirir. Örneğin $\log_2 5 < \log_2 8 = 3$ ve $\log_{1/2} 5 > \log_{1/2} 8 = -3$.

## Asimptot ve yavaş büyüme

::: proposition prop:logd-asymptote (Logaritma her sayının altına iner, her sayının üstüne çıkar)
$b > 1$ olsun ve $n$ bir doğal sayı olsun. O zaman $0 < x < b^{-n}$ olan her $x$ için $\log_b x < -n$ olur ve $x > b^n$ olan her $x$ için $\log_b x > n$ olur.
:::

::: proof
$0 < x < b^{-n}$ olsun. $\log_b$ artan olduğundan (@thm:logd-inverse) $\log_b x < \log_b b^{-n} = -n$ olur. Aynı biçimde $x > b^n$ ise $\log_b x > \log_b b^n = n$ olur.
:::

Demek ki $y$ ekseninin yakınında $\log_b x$ grafiği her sayının altına düşer. $y$ ekseni grafiğin bir [[vertical-asymptote|düşey asimptotudur]], ama yalnızca sağ taraftan, çünkü tanım kümesi hiçbir $x \le 0$ içermez (@def:rfn-vertical ile karşılaştırın). Sağ tarafta grafik her sayının üstüne çıkar, bu yüzden yatay asimptotu yoktur. Ama yavaş yükselir. $n$ yüksekliğine ulaşmak için $\log_2 x$ grafiği $x = 2^n$ noktasına kadar gitmelidir. @fig:logd-slow, $\log_2 x$ değerinin $x = 1024$ noktasında yalnızca 10 olduğunu gösteriyor. Onluk logaritma bir milyonda yalnızca 6'dır.

::: figure fig:logd-slow {fig=s18-logd-slow width=1}
Logaritmanın yavaş büyümesi. (a) $0 < x \le 1100$ için $y = \log_2 x$ grafiği. 10 yüksekliğine ancak $x = 1024$ noktasında ulaşır. (b) $y$ eksenine yakın yerde aynı grafik dik biçimde düşer, $\left(\frac{1}{2}, -1\right)$ ve $\left(\frac{1}{16}, -4\right)$ noktalarından geçer. $x = \frac{1}{1024}$ noktasında $-10$'a ulaşır.
:::

::: pitfall pit:logd-ceiling
Bir öğrenci @fig:logd-slow içindeki grafiğe bakıp şöyle diyor: “$\log_2 x$ grafiği düzleşiyor, yani 12 gibi bir tavanın altında kalır.” Bu yanlıştır. @prop:logd-asymptote gereğince $x > 2^{12} = 4096$ olan her $x$ için $\log_2 x > 12$ olur ve her yükseklik için aynı şey geçerlidir. Yavaş büyüme, tavan demek değildir.
:::

## Logaritmaların ailesi

@fig:logd-family, 2, $e$, 10 ve $\frac{1}{2}$ tabanlı logaritmaları gösteriyor. $\log_b 1 = 0$ olduğu için bütün grafikler $(1, 0)$ noktasından, $\log_b b = 1$ olduğu için de $(b, 1)$ noktasından geçer. 1'den büyük tabanlarda, taban büyüdükçe grafik $x > 1$ için $x$ eksenine daha yakın olur.

::: figure fig:logd-family {fig=s18-logd-family width=0.85}
$y = \log_2 x$, $y = \ln x$, $y = \log x$ ve $y = \log_{1/2} x$ grafikleri. Hepsi $(1, 0)$ noktasından geçer. $\log_{1/2} x$ grafiği, $\log_2 x$ grafiğinin $x$ eksenine göre simetriğidir.
:::

::: proposition prop:logd-flip (1/b tabanı)
$b > 0$ ve $b \ne 1$ olsun. O zaman her $x > 0$ için $\log_{1/b} x = -\log_b x$ olur.
:::

::: proof
$t = -\log_b x$ olsun. O zaman @prop:logd-cancel gereğince $\left(\frac{1}{b}\right)^t = b^{-t} = b^{\log_b x} = x$ olur. Demek ki $t$, $\frac{1}{b}$ sayısını $x$ yapan üstür, yani $t = \log_{1/b} x$.
:::

Demek ki $\log_{1/b} x$ grafiği, $\log_b x$ grafiğinin [[reflection-x-axis|x eksenine göre yansımasıdır]] (@thm:tr-mirror-x). Özellikle tabanı 0 ile 1 arasında olan her logaritma fonksiyonu azalandır ve aynı tanım kümesine, görüntü kümesine ve asimptota sahiptir.

## Taşınmış grafikler

S17'deki hareketler, her grafikte olduğu gibi logaritmalarda da geçerlidir. $y = \log_2 (x - 3)$ grafiği, $\log_2 x$ grafiğinin 3 birim sağa taşınmış hâlidir. Tanım kümesi $x > 3$'tür ve düşey asimptotu $x = 3$ doğrusudur.

::: example ex:logd-shift
$g(x) = \log_2 (x - 3) + 1$ fonksiyonunun tanım kümesini, asimptotunu ve iki noktasını bulun.

Logaritma için $x - 3 > 0$ gerekir, bu yüzden tanım kümesi $x > 3$'tür ve asimptot $x = 3$ doğrusudur. $x = 4$ için $g(4) = \log_2 1 + 1 = 1$. $x = 7$ için $g(7) = \log_2 4 + 1 = 3$. Grafik, $\log_2 x$ grafiğinin 3 birim sağa ve 1 birim yukarı taşınmış hâlidir (@fig:logd-shift). $x$ eksenini nerede keser? $\log_2 (x - 3) = -1$ olmalıdır, bu yüzden $x - 3 = \frac{1}{2}$ ve $x = 3.5$ olur.
:::

::: figure fig:logd-shift {fig=s18-logd-shift width=0.85}
$y = \log_2 x$ grafiği ve taşınmış $y = \log_2 (x - 3) + 1$ grafiği, $x = 3$ asimptotuyla birlikte. $(1, 0)$ ve $(4, 2)$ noktaları $(4, 1)$ ve $(7, 3)$ noktalarına taşınır. Taşınmış grafik $x$ eksenini $x = 3.5$ noktasında keser.
:::

::: check chk:logd-graphs
1. $y = \log_5 x$ fonksiyonunun tanım kümesini ve görüntü kümesini yazın. Grafiği üzerinde ordinatı 1 olan nokta hangisidir?
2. $\log_3 10$ ile $\log_3 9$ sayılarından hangisi daha büyüktür? $\log_{1/3} 10$ ile $\log_{1/3} 9$ sayılarından hangisi daha büyüktür?
3. $y = \log (x + 2)$ fonksiyonunun tanım kümesini ve asimptotunu bulun.
4. Hangi $x$ değerleri için $\log_2 x > 20$ olur?
:::
