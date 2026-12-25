---
title: Orijinden geçen doğru
source: content/S9-ratio-and-rate/09-proportional/03-through-the-origin.md
source_hash: "4775538c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(x, y)$ değer ikilisi bir ızgara üzerinde bir noktadır: $x$ kadar sağa, $y$ kadar yukarı gidin. İki eksenin kesiştiği $(0, 0)$ noktasına ızgaranın orijini denir. Bölüm 4'te sabit bir hızın noktaları orijinden geçen bir doğru üzerindeydi. Bu, her doğru orantı için geçerlidir.

## 0'dan geçen bir doğru

::: proposition prop:prp-line (Grafik, orijinden geçen bir doğrudur)
$y = k \times x$ olsun ve $k$, 0'dan büyük olsun. O zaman $(x, y)$ noktaları orijinden geçen bir doğru üzerindedir. Sağa doğru atılan her 1 birimlik adım için doğru $k$ birim yukarı çıkar. Doğru $(1, k)$ noktasından geçer.
:::

::: proof
$x = 0$ için $y = k \times 0 = 0$ olur, bu yüzden orijin grafiğin üzerindedir. $x = 1$ için $y = k$ olur, bu yüzden $(1, k)$ grafiğin üzerindedir. $x$ ve $x + 1$ gibi herhangi iki değer alın. Bunların $y$ değerleri $k \times x$ ve $k \times x + k$ olur, yani sağa doğru atılan 1 birimlik bir adım, nereden başlarsa başlasın, $k$ birim yukarı çıkar. Aynı biçimde sağa doğru $\tfrac{1}{2}$ birimlik adım $\tfrac{k}{2}$ birim yukarı çıkar, sağa doğru $h$ birimlik adım ise $k \times h$ birim yukarı çıkar. Sağa doğru aynı büyüklükteki her adım aynı miktarda yukarı çıkar, bu yüzden grafik hiç bükülmez: bir doğrudur.
:::

@fig:prp-steps içindeki resim, $y = 1.5 \times x$ için adımları gösteriyor. Her adım 1 birim sağa ve 1.5 birim yukarı gider, adımlar da doğrunun altında bir merdiven oluşturur.

::: figure fig:prp-steps {fig=s9-prp-steps width=1}
$y = 1.5 \times x$ grafiği. Sağa doğru her 1 birimlik adım 1.5 birim yukarı çıkar. Bütün adımlar aynıdır, bu yüzden noktalar orijinden ve $(1, 1.5)$ noktasından geçen tek bir doğru üzerindedir.
:::

## Bir grafikten $k$ değerini okumak

Doğrunun $x = 1$ üzerindeki noktası $(1, k)$ noktasıdır. Yani $k$ değerini $x = 1$ noktasında okuyabilirsiniz. Bu noktayı okumak zorsa, doğrunun $x$ değeri 0 olmayan herhangi bir $(x, y)$ noktasını alın ve bölün: $k = y \div x$.

$k$ ne kadar büyükse, doğru sağa atılan her adım için o kadar çok yukarı çıkar. Yani daha büyük bir $k$ daha dik bir doğru verir. @fig:prp-steep içindeki resim üç doğruyu gösteriyor.

::: figure fig:prp-steep {fig=s9-prp-steep width=1}
Aynı ızgarada üç doğru orantı: $y = 0.5 \times x$, $y = x$ ve $y = 2 \times x$. Üçü de orijinden geçer. $x = 1$ üzerinde 0.5, 1 ve 2'dedirler; bunlar üç sabittir. Sabit ne kadar büyükse doğru o kadar diktir.
:::

::: example ex:prp-two-cars (Tek grafikte iki araba)
@fig:prp-compare içindeki resim, sabit hızla giden iki arabanın aldığı yolları gösteriyor. Hangi araba daha hızlıdır ve ne kadar?

A arabası $(2, 160)$ noktasından geçer, bu yüzden sabiti $160 \div 2 = 80$'dir: her saatte 80 km gider. B arabası $(3, 180)$ noktasından geçer, bu yüzden sabiti $180 \div 3 = 60$'tır. A arabası $80 - 60 = 20$ km/sa daha hızlıdır. Onun doğrusu daha diktir.
:::

::: figure fig:prp-compare {fig=s9-prp-compare width=1}
Sabit hızla giden iki arabanın süreye göre aldığı yol. A arabası $(2, 160)$ noktasından, B arabası $(3, 180)$ noktasından geçer. A arabasının doğrusu daha diktir, bu yüzden A arabası daha hızlıdır.
:::

## Orijinden geçen her doğru

Karşıtı da doğrudur: orijinden geçen bir doğru her zaman bir doğru orantının grafiğidir.

::: proposition prop:prp-line-converse (Orijinden geçen bir doğru, orantılı bir ilişkinin grafiğidir)
Bir ilişkinin $(x, y)$ noktaları orijinden geçen bir doğru üzerinde olsun ve bu doğru düşey eksen olmasın. O zaman $y$, $x$ ile orantılıdır.
:::

::: proof
Doğru düşey eksen değildir, bu yüzden $x = 1$ üzerindeki düşey doğruyu tek bir noktada keser. Bu noktaya $(1, k)$ deyin. @prop:prp-line uyarınca $y = k \times x$ grafiği, $(0, 0)$ ve $(1, k)$ noktalarından geçen bir doğrudur. Verilen iki noktadan yalnızca bir doğru geçer. Bu yüzden ilişkinin doğrusu $y = k \times x$ grafiğidir ve her ikilide $y = k \times x$ olur. @prop:prp-equation uyarınca $y$, $x$ ile orantılıdır.
:::

::: pitfall pit:prp-straight-not-enough (Bir doğru olması yetmez)
Orijinden geçmeyen bir doğru, bir doğru orantının grafiği değildir. @sec:same-ratio-every-time kısmındaki taksinin noktaları $(1, 7)$, $(2, 9)$ ve $(3, 11)$'dir. Bunlar bir doğru üzerindedir ama doğru düşey ekseni 0'da değil, 5'te keser. İkisini de kontrol edin: bir doğru olması ve orijinden geçmesi.
:::

::: check chk:prp-graph
1. Bir doğru orantının doğrusu $(4, 10)$ noktasından geçiyor. $k$ değerini ve $x = 6$ için $y$ değerini bulun.
2. $y = 3 \times x$ ve $y = 2.5 \times x$ doğrularından hangisi daha diktir? Bir gerekçe verin.
3. Bir doğru $(0, 0)$ ve $(5, 3)$ noktalarından geçiyor. Denklemini yazın.
:::
