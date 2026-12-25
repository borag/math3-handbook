---
title: Bölme içeren formüller
source: content/S11-expressions-and-equations/11-formulas/03-formulas-with-division.md
source_hash: "ce4c03a1"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir yolculuk $120$ km uzunluğunda. Yolculuğun süresi hıza bağlıdır. Saatte $60$ km hızla $2$ saat, saatte $40$ km hızla $3$ saat sürer. @fig:for-speed-table başka hızları da gösteriyor.

::: figure fig:for-speed-table {fig=s11-for-speed-table width=0.85}
$120$ km'lik bir yolculukta, km/sa cinsinden $v$ hızı ve saat cinsinden $t$ süresi. Her sütunda $v \cdot t = 120$. $v = 0$ için bir süre yoktur: araba asla varmaz.
:::

Hız, yolun süreye bölümüdür: $v = \frac{d}{t}$. Tablonun her sütununda $v \cdot t = 120$. Demek ki süre, yolun hıza bölümüdür: $t = \frac{120}{v}$. Şimdi bu değişkeni yalnız bırakma işlemini harflerle gösterelim.

::: example ex:for-time-subject (v = d/t formülünde t değişkenini yalnız bırakın)
$v = \frac{d}{t}$ formülünde $t$ değişkenini yalnız bırakın. Burada $t > 0$ ve $v > 0$.

$$
\begin{aligned} v&=\frac{d}{t}&& \text{başlangıç}\\ vt&=d&& \text{iki tarafı da } t \text{ ile çarpın}\\ t&=\frac{d}{v}&& \text{iki tarafı da } v \text{'ye bölün} \end{aligned}
$$

Tabloyla deneyin: $d = 120$ ve $v = 40$ değerleri $t = \frac{120}{40} = 3$ verir. Sağ tarafı kapatın ve adımları yeniden yapın.
:::

$t$ harfi kesir çizgisinin altındaydı. İlk adım onu yukarı getirir: iki tarafı da $t$ ile çarpın. Sonra $t$ bir çarpan olur ve $v$'ye bölmek onu yalnız bırakır.

::: proposition prop:for-divide-subject (v = d/t formülünde değişkeni yalnız bırakma)
$t \ne 0$ ve $v \ne 0$ olmak üzere $d$, $v$ ve $t$ birer sayı olsun. O zaman $v = \frac{d}{t}$ ancak ve ancak $t = \frac{d}{v}$ doğru olduğunda doğrudur.
:::

::: proof
$v = \frac{d}{t}$ olduğunu kabul edelim. İki tarafı da $t$ ile çarpalım: $vt = d$. $v \ne 0$ olduğu için iki tarafı da $v$'ye bölebiliriz: $t = \frac{d}{v}$. Şimdi de $t = \frac{d}{v}$ olduğunu kabul edelim. İki tarafı da $v$ ile çarpalım: $tv = d$. $t \ne 0$ olduğu için iki tarafı da $t$'ye bölebiliriz: $v = \frac{d}{t}$.
:::

::: lean prop:for-divide-subject
:::

## Bir hatırlatma aracı

Birçok öğrenci @fig:for-triangle içindeki üçgeni çizer. Yalnız bırakmak istediğiniz harfi kapatın. Diğer iki harf formülü gösterir: yan yana durmaları çarpma, biri öbürünün üstünde durması bölme demektir.

::: figure fig:for-triangle {fig=s11-for-triangle width=0.85}
(a) Üstte $d$, altta $v$ ve $t$ olan üçgen. (b) $d$'yi kapatın: $vt$ görürsünüz. (c) $v$'yi kapatın: üstte $d$, altta $t$ görürsünüz. (d) $t$'yi kapatın: üstte $d$, altta $v$ görürsünüz.
:::

Üçgen hatırlamanıza yardım eder ama gerekçe değildir. Gerekçe, ispattaki iki işlemdir: iki tarafı çarpmak ve iki tarafı bölmek. Üçgen yalnızca $d = vt$ ya da $A = lw$ gibi iki harfin bir çarpımını içeren formüllerde işe yarar. $F = 1.8C + 32$ için işe yaramaz, çünkü bu formülde ayrıca bir sayı eklenir. İki tarafa uygulanan işlemler her formülde işe yarar.

::: pitfall pit:for-divide-zero (0 olabilen bir harfe bölmeyin)
Şu yanlış akıl yürütmeye bakın: $0 \cdot 2 = 0 \cdot 5$, öyleyse iki tarafı da $0$'a bölün ve $2 = 5$ elde edin. Yanlış adım $0$'a bölmedir. İki tarafı da bir harfe böldüğünüzde bu harf $0$ olmamalıdır. $A = lw$ formülünden $w = \frac{A}{l}$ sonucunu yalnızca $l \ne 0$ için çıkarabiliriz. Yolculukta, @fig:for-speed-table içindeki son sütunun gösterdiği gibi, $t = \frac{120}{v}$ ifadesi $v = 0$ için tanımsızdır.
:::

::: pitfall pit:for-wrong-inverse (Doğru ters işlemi kullanın)
Bazı öğrenciler $v = \frac{d}{t}$ ifadesinden $t = dv$ ya da $t = \frac{v}{d}$ yazar. $d = 120$, $t = 2$ ve $v = 60$ değerleriyle deneyin. O zaman $dv = 7200$ ve $\frac{v}{d} = 0.5$ olur ama $t = 2$'dir. Denemeyi yalnızca $t = \frac{d}{v} = \frac{120}{60} = 2$ geçer. Sayılarla yapılan bir deneme hatayı çabuk yakalar.
:::

::: example ex:for-mean (Bir ortalamada b değişkenini yalnız bırakın)
$a$ ve $b$ notlarının ortalaması $m = \frac{a + b}{2}$'dir. $b$ değişkenini yalnız bırakın.

$$
\begin{aligned} m&=\frac{a+b}{2}&& \text{başlangıç}\\ 2m&=a+b&& \text{2 ile çarpın}\\ 2m-a&=b&& \text{iki taraftan da } a \text{ çıkarın}\\ b&=2m-a&& \text{iki tarafı değiştirin} \end{aligned}
$$

Deneme: $a = 12$ ise ve $m = 15$ ortalamasını istiyorsanız $b = 30 - 12 = 18$ gerekir. Kontrol: $\frac{12 + 18}{2} = 15$.
:::

::: check chk:for-division
1. $v = \frac{d}{t}$ formülünde $d$ değişkenini yalnız bırakın.
2. $150$ km'lik bir yolculuk saatte $50$ km hızla $t$ saat sürüyor. Bir formülle $t$'yi bulun.
3. $A = lw$ formülünde $l$ değişkenini yalnız bırakın. Hangi $w$ değeri için bu işleme izin verilmez?
4. Bir arkadaşınız $v = \frac{d}{t}$ ifadesinden $t = \frac{v}{d}$ yazıyor. Bunun yanlış olduğunu sayılarla gösterin.
:::
