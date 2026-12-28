---
title: "Zamanda geriye"
source: content/S18-exponentials-and-logarithms/01-doubling/05-dbl-back-in-time.md
source_hash: "39192af1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bakteri kültüründe şimdi 1000 hücre var ve her saat ikiye katlanıyor. 3 saat sonra $1000 \cdot 2^3 = 8000$ hücre olur. Peki 3 saat önce kaç hücre vardı?

## Negatif adımlar

Bir saat geriye gitmek, 2 ile çarpmanın ters işlemidir, yani sayıyı 2'ye böler. Bir saat önce 500 hücre, iki saat önce 250 hücre, üç saat önce 125 hücre vardı. S15'teki [[negative-exponent|negatif üs]] ile (@def:exp-negative) üç saat önceki sayı şöyledir:
$$ 1000 \cdot 2^{-3} = 1000 \cdot \frac18 = 125. $$
Demek ki $1000 \cdot 2^t$ kuralı, negatif $t$ değerleriyle geçmiş için de işe yarar (@fig:dbl-timeline).

::: figure fig:dbl-timeline {fig=s18-dbl-timeline width=0.95}
Saat cinsinden bir zaman çizgisi; $t = 0$ şimdidir. Her saatin üstünde kültürün $1000 \cdot 2^t$ sayısı yazıyor: geçmişte 125, 250, 500; şimdi 1000; gelecekte 2000, 4000, 8000. Sağa atılan her adım sayıyı ikiye katlar, sola atılan her adım yarıya böler.
:::

::: proposition prop:dbl-all-integers (Her tam sayı zamanında büyüme)
$a > 0$ ve $b > 0$ olsun ve her $t$ tam sayısı için $Q(t) = a \cdot b^t$ olsun. O zaman:

1. Pozitif, sıfır ya da negatif her $t$ tam sayısı için $Q(t + 1) = b \cdot Q(t)$ olur;
2. Tüm $s$ ve $t$ tam sayıları için $Q(s + t) = Q(s) \cdot b^t$ olur.
:::

::: proof
Üs kuralları bütün tam sayı üsleri için geçerlidir (@thm:exp-laws-integers). Bu yüzden $b^{t+1} = b^t \cdot b$ ve $Q(t + 1) = a \cdot b^t \cdot b = b \cdot Q(t)$ olur. Aynı biçimde $b^{s+t} = b^s \cdot b^t$ eşitliği $Q(s + t) = a \cdot b^s \cdot b^t = Q(s) \cdot b^t$ sonucunu verir.
:::

Önermenin 2. maddesi, başladığımız zamanın önemli olmadığını söyler. Herhangi bir $s$ zamanından $t$ adım daha sonra nicelik $b^t$ ile çarpılmış olur. $b^{s+t} = b^s b^t$ üs kuralı bir büyüme kuralıdır: $s$ adım büyüyüp sonra $t$ adım büyümek, $s + t$ adım büyümektir.

## Azalma, geriye doğru işleyen büyümedir

Yarılanma, geriye doğru işleyen ikiye katlanmadır. Sembollerle $\left(\frac12\right)^t = \frac{1}{2^t} = 2^{-t}$ yazılır. Genel olarak her $t$ tam sayısı için $\left(\frac1b\right)^t = b^{-t}$ olur. Yani başlangıç değerleri aynı ise, çarpanı $\frac1b$ olan bir azalmanın değerleri, çarpanı $b$ olan bir büyümenin değerlerinin sağdan sola okunmuş hâlidir (@fig:dbl-mirror).

::: figure fig:dbl-mirror {fig=s18-dbl-mirror width=0.8}
$t = -3, \dots, 3$ için $(t, 2^t)$ ve $\left(t, \left(\frac12\right)^t\right)$ noktaları. $\left(\frac12\right)^t = 2^{-t}$ olduğu için iki nokta kümesi, düşey eksene göre birbirinin yansımasıdır. İçi boş noktalar ikinci kümenin noktalarıdır; $(0, 1)$ iki kümede de vardır.
:::

## Adımı değiştirmek

Bir kültür her 20 dakikada ikiye katlanıyor. Bir saatte 20 dakikalık üç adım vardır, bu yüzden saat başına çarpan $2^3 = 8$'dir. 24 saatlik bir günde 72 adım vardır, bu yüzden gün başına çarpan $2^{72} \approx 4.7 \times 10^{21}$'dir. Kısa bir adımın çarpanı $b$ ise, böyle $k$ adımdan oluşan uzun bir adımın çarpanı, $\left(b^k\right)^n = b^{kn}$ kuralı gereği $b^k$'dir (@fig:dbl-steps).

::: figure fig:dbl-steps {fig=s18-dbl-steps width=0.9}
Bir saat, 20 dakikalık üç adım olarak. Her kısa adım 2 ile çarpar, bu yüzden saat $2 \cdot 2 \cdot 2 = 8$ ile çarpar. Aşağıda 10 dakikalık bir adım için soru var: iki kez kullanılınca 2 veren çarpan hangisidir?
:::

::: example ex:dbl-decade
Bir kasaba yılda $\%3$ büyüyor. 10 yılda hangi çarpanla büyür? 30 yılda?

Yıllık çarpan $1.03$'tür. 10 yıllık çarpan $1.03^{10} \approx 1.344$'tür, yani yaklaşık $\%34$ büyüme. 30 yıllık çarpan $1.03^{30} = \left(1.03^{10}\right)^3 \approx 1.344^3 \approx 2.43$'tür. 30 yılda kasaba iki katından fazla büyür.
:::

Şimdi ters yönde gidelim. Bir kültür her saat 8 çarpanıyla büyüyor. 20 dakika başına çarpanı nedir? $c^3 = 8$ olan bir $c$ sayısıdır, yani $c = 2$. 10 dakika başına çarpanı nedir? $c^6 = 8$ olan pozitif bir $c$ sayısıdır, yani $c^2 = 2$. Buradan $c = \sqrt2 \approx 1.414$ bulunur; bu, S15'teki kareköktür. Dakika başına çarpanı nedir? $c^{60} = 8$, yani $c^{20} = 2$ olan bir $c$ sayısı gerekir. Bölüm 2 bu sayıya $\sqrt[20]{2}$ kökü adını verir ve onu bir kuvvet olarak yazar: $2^{1/20}$.

::: pitfall pit:dbl-divide-factor (Çarpanı bölmeyin)
“Saat başına çarpan 8, öyleyse 20 dakika başına çarpan $\frac83$.” Bu yanlıştır: $\frac83$ çarpanıyla üç adım $\left(\frac83\right)^3 \approx 19$ verir, 8 değil. Adımların çarpanları çarpılır; bu yüzden bir saatin üçte biri kadar bir adımın çarpanının küpü 8'dir. Zamanı bölmek üssü böler, çarpanı değil.
:::

::: check chk:dbl-back-in-time
1. Bir nicelik şimdi 640'tır ve her yıl ikiye katlanıyor. 4 yıl önce kaçtı?
2. $\left(\frac13\right)^{-2}$ ve $3^{-2}$ ifadelerini kesir ya da doğal sayı olarak yazın.
3. Bir fiyat ayda $\%2$ artıyor. 12 aylık bir yıl için çarpanını yazın ve üç ondalık basamağa kadar hesaplayın.
4. Bir kültür her 30 dakikada üç katına çıkıyor. 2 saat başına çarpanı nedir? 15 dakika başına?
:::
