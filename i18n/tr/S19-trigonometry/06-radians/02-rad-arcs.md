---
title: "Yaylar, daire dilimleri ve dönen tekerlekler"
source: content/S19-trigonometry/06-radians/02-rad-arcs.md
source_hash: "f04f65d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Derece kullandığımızda bir çemberin yayının uzunluğu $\frac{\pi a}{180}\, r$, bir daire diliminin alanı ise $\frac{a}{360}\pi r^2$ olur. Radyanla iki kuralda da bu zahmetli çarpanlar kalkar. Bu kısımda kuralları Dünya üzerindeki yaylar, bir pizzanın dilimleri ve dönen tekerlekler için kullanacağız.

## Yaylar ve daire dilimleri

::: proposition prop:rad-arc-sector (Radyanla yay ve daire dilimi)
Yarıçapı $r$ olan bir çemberin bir daire diliminin merkezdeki açısı radyan cinsinden $\theta$ olsun ve $0 < \theta \le 2\pi$ olsun. Bu durumda yayının uzunluğu $s$, daire diliminin alanı $A$ için şu eşitlikler geçerlidir:
$$ s = r\theta, \qquad A = \frac12 r^2 \theta = \frac12 r s . $$
:::

::: proof
Açı $a$ derece olsun, yani @prop:rad-convert gereğince $\theta = \frac{\pi a}{180}$ olur. @prop:rad-arc-degrees gereğince $s = \frac{\pi a}{180}\, r = r\theta$ bulunur. @prop:disc-sector önermesinde 3.14 yerine tam değer $\pi$ alınırsa alan $A = \frac{a}{360} \pi r^2 = \frac12 \cdot \frac{\pi a}{180} \cdot r^2 = \frac12 r^2\theta$ olur. Son olarak $\frac12 r^2\theta = \frac12 r \cdot r\theta = \frac12 rs$ olur.
:::

@fig:rad-sector içinde $r$, $\theta$ ve $s$ sayıları görülüyor. $A = \frac12 rs$ kuralı, tabanı $s$ ve yüksekliği $r$ olan bir üçgenin alanına benziyor. Daire dilimini birçok ince dilime bölün. Her biri yüksekliği $r$ olan bir üçgene çok yakındır ve tabanları toplanınca $s$ yayını verir.

::: figure fig:rad-sector {fig=s19-rad-sector width=0.4}
Yarıçapı $r$ ve açısı $\theta$ olan bir daire dilimi. Yayın uzunluğu $s = r\theta$, alan $A = \frac12 r^2\theta$ olur.
:::

::: example ex:rad-pendulum (Sarkaç)
@fig:rad-opening içindeki sarkaçta $r = 1$ m ve $\theta = 20^\circ = \frac{\pi}{9}$ olur. Sarkaç ağırlığı en alt noktadan sağ uca kadar $s = 1 \cdot \frac{\pi}{9} \approx 0.349$ m yol alır. Sol uçtan sağ uca giderken, yani yarım salınımda, $2 \cdot 0.349 \approx 0.698$ m yol alır.
:::

::: example ex:rad-pizza (Bir dilim pizza)
Bir pizzanın yarıçapı 15 cm ve bir dilimin merkezdeki açısı 0.8 olsun. Dilimin kenar kısmının uzunluğu $15 \cdot 0.8 = 12$ cm olur. Dilimin alanı $\frac12 \cdot 15^2 \cdot 0.8 = 90\ \text{cm}^2$ olur.
:::

Kural tersine de çalışır: yarıçapı $r$ olan bir çember üzerindeki $s$ yayı, $\theta = \frac{s}{r}$ açısına karşılık gelir.

::: example ex:rad-earth (Dünya üzerinde uzaklıklar)
Dünya, yarıçapı 6371 km olan bir küreye yakındır. Ankara yaklaşık $40^\circ$ kuzey enlemindedir. Ankara ile aynı meridyen üzerindeki ekvator noktası arasındaki, Dünya'nın merkezindeki açı $40^\circ = \frac{40\pi}{180}$ olur. Yani Ankara, meridyen boyunca ekvatordan yaklaşık $6371 \cdot \frac{40\pi}{180} \approx 4448$ km uzaklıktadır. Bir derecelik enlem yaklaşık $6371 \cdot \frac{\pi}{180} \approx 111$ km eder.

Bir yolun virajı, yarıçapı 200 m olan bir çemberin yayıdır. Yayın uzunluğu 150 m olsun. Yol $\frac{150}{200} = 0.75$ açısı kadar döner, bu da yaklaşık $42.97^\circ$ eder.
:::

::: pitfall pit:rad-arc-degrees (Radyan formülünde derece)
$s = r\theta$ ve $A = \frac12 r^2\theta$ kuralları yalnızca $\theta$ radyan cinsinden olduğunda geçerlidir. $20^\circ$'lik açı için $\theta = 20$ alsaydınız, 1 m uzunluğundaki bir iple sarkaç 20 m yol alırdı. Önce dereceyi radyana çevirin.
:::

## Açısal hız

Sabit hızla dönen bir tekerlek, eşit sürelerde eşit açılar kadar döner. Tekerleğin her noktası aynı açı kadar döner ama merkezden uzaktaki noktalar daha uzun yol alır.

::: definition def:rad-angular-speed (Açısal hız)
Bir tekerlek merkezi etrafında sabit hızla dönüyor olsun. $t$ sürede radyan cinsinden $\theta$ açısı kadar dönüyorsa **açısal hız**ı $\omega = \frac{\theta}{t}$ olur.
:::

Açısal hızın birimi saniyede radyan, dakikada radyan ya da saatte radyandır. Dakikada $n$ tam dönüş yapan bir tekerleğin açısal hızı dakikada $2\pi n$ radyandır.

::: proposition prop:rad-speed (Tekerlek üzerindeki bir noktanın hızı)
Açısal hızı $\omega$ olan bir tekerleğin merkezinden $r$ uzaklıktaki bir nokta, kendi çemberi boyunca $v = r\omega$ hızıyla hareket eder.
:::

::: proof
$t$ sürede tekerlek $\omega t$ açısı kadar döner. @prop:rad-arc-sector gereğince nokta kendi çemberi boyunca $r \cdot \omega t$ yayını alır. Hızı, yolun süreye bölümüdür: $\frac{r\omega t}{t} = r\omega$.
:::

::: example ex:rad-bicycle (Bir bisiklet tekerleği)
Bir bisiklet tekerleğinin yarıçapı 0.35 m olsun ve tekerlek saniyede 3 tur atsın. Açısal hızı $\omega = 3 \cdot 2\pi = 6\pi \approx 18.85$ radyan/saniyedir. Lastik yola değer, bu yüzden bisiklet lastik üzerindeki bir noktanın hızıyla ilerler. Hızı saniyede $v = 0.35 \cdot 6\pi \approx 6.60$ m olur. Bu da saatte yaklaşık 23.8 km eder.
:::

::: example ex:rad-rotation (Dönen Dünya)
Dünya kendi ekseni etrafında yaklaşık 24 saatte bir kez döner, yani $\omega = \frac{2\pi}{24} \approx 0.262$ radyan/saattir. Ekvator üzerindeki bir nokta yarıçapı 6371 km olan bir çember üzerinde saatte $6371 \cdot \frac{2\pi}{24} \approx 1668$ km hızla hareket eder. Ankara daha küçük bir çember üzerinde hareket eder. @prop:uci-point gereğince eksene uzaklığı $6371\cos 40^\circ$ olur, bu yüzden hızı saatte yaklaşık $6371 \cos 40^\circ \cdot \frac{2\pi}{24} \approx 1278$ km olur.
:::

@fig:rad-gears içindeki gibi iki tekerleği birbirine bağlayan bir zincir ya da kayış tek bir $v$ hızıyla hareket eder. Her tekerlek, kenarındaki noktalar bu hızla hareket edecek biçimde döner. Yani $r_1\omega_1 = r_2\omega_2 = v$ olur ve küçük tekerlek daha hızlı döner.

::: figure fig:rad-gears {fig=s19-rad-gears width=0.62}
Bir bisikletin zinciri, yarıçapı $r_1$ olan ön dişliyi yarıçapı $r_2$ olan arka dişliye bağlar. Zincir $v = r_1\omega_1 = r_2\omega_2$ hızıyla hareket eder.
:::

::: check chk:rad-arcs
1. Bir çemberin yarıçapı 6 cm'dir. Açısı $\frac{2\pi}{3}$ olan daire diliminin yayının uzunluğunu ve alanını bulun.
2. Yarıçapı 4 cm olan bir çemberin üzerinde uzunluğu 10 cm olan bir yay var. Açısını radyan ve derece cinsinden bulun.
3. Bir vantilatör dakikada 900 kez dönüyor ve kanatları 20 cm uzunluğunda. Açısal hızını saniyede radyan cinsinden ve kanat ucunun hızını bulun.
:::
