---
title: Grafikle çözmek
source: content/S14-linear-functions/06-two-conditions/02-tcs-graphs.md
source_hash: "7a6e7639"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki arkadaş düz bir yolda birbirine doğru yürüyor. Her birinin her dakikadaki yeri için bir kuralı var ve her kuralın grafiği bir doğrudur. İki kurala da uyan yerde ve dakikada karşılaşırlar. Resimde bu, iki doğrunun kesiştiği noktadır. Bu kısımda bir sistemin çözümlerinin iki grafiğin ortak noktaları olduğunu ispatlayacağız ve sistemleri çizerek çözeceğiz.

## Çözümler ortak noktalardır

$x$ ve $y$ cinsinden bir denklemin grafiği, koordinatları denklemi doğru yapan $(x, y)$ noktalarının kümesidir. Bölüm 3'e göre iki bilinmeyenli birinci dereceden bir denklemin grafiği bir doğrudur.

::: proposition prop:tcs-meet (Çözümler ve ortak noktalar)
$x$ ve $y$ cinsinden iki denklemden oluşan bir sistemde $(x, y)$ ikilisi, ancak ve ancak $(x, y)$ noktası her iki denklemin grafiği üzerindeyse sistemin bir çözümüdür. İki birinci dereceden denklem için sistemin çözümleri, iki doğrunun kesiştiği noktalardır.
:::

::: proof
$(x, y)$ ikilisi, ancak ve ancak hem birinci denklemi hem de ikinci denklemi doğru yapıyorsa sistemin çözümüdür. Birinci denklem, ancak ve ancak $(x, y)$ noktası birinci grafik üzerindeyse sağlanır; ikinci denklem de ancak ve ancak nokta ikinci grafik üzerindeyse sağlanır. Yani ikili, ancak ve ancak nokta her iki grafik üzerindeyse bir çözümdür. Birinci dereceden denklemlerde iki grafik de Bölüm 3'e göre doğrudur ve iki doğru üzerinde de bulunan noktalar, doğruların kesiştiği noktalardır.
:::

## Yöntem

Bir sistemi grafikle çözmek için dört adımı izleyin.

1. Her denklemi $y = mx + b$ biçiminde yazın; düşey bir doğru için $x = k$ biçiminde yazın.
2. Her doğrunun iki noktasını kullanarak iki doğruyu da kareli kâğıda çizin.
3. Doğruların kesiştiği noktanın koordinatlarını okuyun.
4. İkiliyi sistemin her iki denkleminde kontrol edin.

4\. adım yöntemin bir parçasıdır, fazladan bir şey değil. Bir çizim hiçbir zaman tam doğru sonuç vermez, bu yüzden noktanın bir çözüm olduğunu yalnızca kontrol ispatlar.

::: example ex:tcs-graph (Grafikle çözülen bir sistem)
$x + y = 6$, $x - y = 2$ sistemini çözün.

Adım 1. Birinci denklem $y = -x + 6$, ikinci denklem $y = x - 2$ verir.

Adım 2. Birinci doğru $(0, 6)$ ve $(6, 0)$ noktalarından geçer. İkinci doğru $(0, -2)$ ve $(2, 0)$ noktalarından geçer. @fig:tcs-graph iki doğruyu da gösteriyor.

Adım 3. Doğrular $(4, 2)$ noktasında kesişir.

Adım 4. Kontrol: $4 + 2 = 6$ ve $4 - 2 = 2$. İkisi de doğru, yani $(4, 2)$ bir çözümdür.

$-1$ ve 1 eğimleri farklıdır, bu yüzden Bölüm 5'e göre doğrular paralel değildir ve yalnızca bir noktada kesişir. Yani $(4, 2)$ tek çözümdür.
:::

::: figure fig:tcs-graph {fig=s14-tcs-graph width=0.55}
$y = -x + 6$ ve $y = x - 2$ doğruları $(4, 2)$ noktasında kesişir. $(4, 2)$ ikilisi, $x + y = 6$, $x - y = 2$ sisteminin çözümüdür.
:::

Düşey bir doğru da aynı biçimde işler. $x = 3$ doğrusu ile $y = 2x - 1$ doğrusu, $x = 3$ ve $y = 2 \times 3 - 1 = 5$ olduğu yerde kesişir. Yani $x = 3$, $y = 2x - 1$ sisteminin çözümü $(3, 5)$'tir.

## Grafik yalnızca bir tahmin verdiğinde

Kesişme noktasının koordinatları tam sayı olduğunda grafik noktayı iyi gösterir. Koordinatlar kesir olduğunda nokta ızgaranın çizgileri arasına düşer ve onu yalnızca tahmin edebiliriz.

::: example ex:tcs-estimate (Örnek olmayan bir durum: okumak çözmek değildir)
$y = 2x - 1$, $y = -x + 3$ sistemini çözün. @fig:tcs-estimate iki doğruyu gösteriyor. Doğrular $(1, 2)$ yakınında kesişiyor gibi görünür. Ama ikiliyi kontrol edin: $2 \times 1 - 1 = 1$, 2 değil. İkinci denklem sağlanır, çünkü $-1 + 3 = 2$, ama birincisi sağlanmaz. Yani $(1, 2)$ bir çözüm değildir.

Kesişme noktasının tam yeri Bölüm 5'teki ispattan gelir. İki doğru üzerinde de $y$ aynıdır, bu yüzden $2x - 1 = -x + 3$. Sonra $3x = 4$ ve $x = \tfrac{4}{3}$ bulunur. Bunu birinci denklemde yerine koyun: $y = \tfrac{8}{3} - 1 = \tfrac{5}{3}$. İkinciyi kontrol edin: $-\tfrac{4}{3} + 3 = \tfrac{5}{3}$. Çözüm $(\tfrac{4}{3}, \tfrac{5}{3})$'tir, yani ızgaranın çizgileri arasında bir nokta.
:::

::: figure fig:tcs-estimate {fig=s14-tcs-estimate width=0.55}
$y = 2x - 1$ ve $y = -x + 3$ doğruları, ızgaranın çizgileri arasında kalan $(\tfrac{4}{3}, \tfrac{5}{3})$ noktasında kesişir. Izgaranın en yakın noktası olan $(1, 2)$ birinci doğru üzerinde değildir.
:::

Demek ki bir grafik kaç çözüm olduğunu gösterir ve her biri için iyi bir tahmin verir. Tam değerler için Bölüm 7 ve 8'deki cebire ihtiyacımız var. Grafik bundan sonra da yararlı bir kontrol olarak kalır: çizimdeki kesişme noktasından uzak çıkan bir tam cevapta hata vardır.

::: pitfall pit:tcs-read-off (Bir grafikten okunan nokta)
Bao, $y = 3x - 5$ ve $y = -x + 2$ doğrularını çiziyor ve kesişme noktasını $(2, 1)$ olarak okuyor. Kontrol etmeden bunu cevap olarak yazıyor. Birinci denklem sağlanır, çünkü $6 - 5 = 1$, ama ikinci denklem $-2 + 2 = 0$ verir, 1 değil. Kesişme noktasının tam yeri $(\tfrac{7}{4}, \tfrac{1}{4})$'dir. Bir grafikten okunan her ikiliyi iki denklemde de yerine koyun. Bir kontrol tutmazsa ikili yalnızca bir tahmindir.
:::

::: check chk:tcs-graph
1. $y = x + 1$, $y = -x + 5$ sistemini grafikle çözün ve cevabınızı kontrol edin.
2. $2x + y = 4$, $x - y = -1$ sistemini grafikle çözün ve cevabınızı kontrol edin.
3. Canan, $y = 4x - 1$ ve $y = x + 2$ doğrularının grafiğinden $(1, 3)$ noktasını okuyor. Bu nokta sistemin bir çözümü mü? Tam çözümü bulun.
4. $x = -2$ ve $y = 3x + 4$ doğruları nerede kesişir?
:::
