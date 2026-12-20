---
title: Paketlemek, boyamak ve üst üste dizmek
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/05-nets-wrap-and-paint.md
source_hash: "448b65a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yüzey alanı, bir hediyeyi sarmak için ne kadar kâğıt gerektiğini, bir duvarı boyamak için ne kadar boya gerektiğini ve bir kutu yapmak için ne kadar karton gerektiğini söyler. Bu kısımda böyle problemleri çözeceksiniz. Toplamadan önce her zaman hangi yüzlere ihtiyacınız olduğunu sorun.

## Her yüz gerekmez

Bazen bir problem yüzlerin yalnızca bir kısmını kullanır. Kapağı olmayan bir kutunun beş yüzü vardır. Bir odanın duvarları, tabanı ve tavanı vardır ama tabanı boyamayız.

::: example ex:nets-no-lid (Kapağı olmayan bir kutu)
Kapağı olmayan bir kutu 20 cm uzunluğunda, 10 cm genişliğinde ve 5 cm yüksekliğindedir. Taban $20 \times 10 = 200\ \text{cm}^2$ eder. Ön ve arka yüzler $2 \times 20 \times 5 = 200\ \text{cm}^2$ eder. İki yan yüz $2 \times 10 \times 5 = 100\ \text{cm}^2$ eder. Kutu için gereken karton $200 + 200 + 100 = 500\ \text{cm}^2$ olur.
:::

Bir oda da bir kutudur. @fig:nets-room bir odanın açınımını gösteriyor.

::: figure fig:nets-room {fig=s7-nets-room width=0.55}
Uzunluğu 5 m, genişliği 4 m, yüksekliği 2.5 m olan bir odanın açınımı. Taban ortadadır ve dört duvar onun çevresinden yukarı katlanır. Tavan arka duvardan sarkar. Bir duvarda 2 m yüksekliğinde ve 1 m genişliğinde bir kapı, başka bir duvarda 1.5 m genişliğinde ve 1 m yüksekliğinde bir pencere vardır.
:::

::: example ex:nets-room (Bir odayı boyayın)
Ben, @fig:nets-room içindeki odanın dört duvarını ve tavanını boyamak istiyor, ama kapıyı, pencereyi ve tabanı boyamayacak. Uzun duvarların her biri $5 \times 2.5 = 12.5\ \text{m}^2$, kısa duvarların her biri $4 \times 2.5 = 10\ \text{m}^2$ eder. Dört duvar $2 \times 12.5 + 2 \times 10 = 45\ \text{m}^2$ eder. Tavan $5 \times 4 = 20\ \text{m}^2$ eder. Kapının alanını ($2 \times 1 = 2\ \text{m}^2$) ve pencerenin alanını ($1.5 \times 1 = 1.5\ \text{m}^2$) çıkarın. Ben $45 + 20 - 2 - 1.5 = 61.5\ \text{m}^2$ boyar. Bir kutu boya $10\ \text{m}^2$ kaplar, bu yüzden 6 kutu yetmez. 7 kutuya ihtiyacı vardır.
:::

## Bir hediyeyi sarmak

Bir hediyenin kâğıdı bütün yüzleri örtmeli, kenarların üst üste binmesi için de biraz fazla olmalıdır. Önce yüzey alanını bulun. Bu, kullanabileceğiniz en az kâğıttır.

::: example ex:nets-present (Bir hediye)
Bir hediye, 30 cm uzunluğunda, 20 cm genişliğinde ve 10 cm yüksekliğinde bir kutudur. @prop:nets-box-surface kuralına göre yüzey alanı $2 \times (600 + 300 + 200) = 2 \times 1100 = 2200\ \text{cm}^2$ olur. 50 cm'ye 40 cm'lik bir kâğıdın alanı $2000\ \text{cm}^2$'dir. Bu, yüzey alanından azdır, bu yüzden kâğıt kutuyu örtemez.
:::

## Farklı kutularda on iki küp

Kim'in ayrıtları 1 cm olan 12 küpü var. @fig:nets-twelve içindeki gibi 12 küpün hepsiyle dört farklı kutu yapıyor. Her kutunun hacmi aynıdır: 12 küp. Yüzey alanları da aynı mı?

::: figure fig:nets-twelve {fig=s7-nets-twelve width=1}
Her biri ayrıtları 1 cm olan 12 küpten yapılmış dört kutu. (a) 12'ye 1'e 1. (b) 6'ya 2'ye 1. (c) 4'e 3'e 1. (d) 3'e 2'ye 2.
:::

::: example ex:nets-twelve (Kutuları karşılaştırın)
Her kutu için @prop:nets-box-surface kuralını kullanın.

- (a) $2 \times (12 + 12 + 1) = 50\ \text{cm}^2$.
- (b) $2 \times (12 + 6 + 2) = 40\ \text{cm}^2$.
- (c) $2 \times (12 + 4 + 3) = 38\ \text{cm}^2$.
- (d) $2 \times (6 + 6 + 4) = 32\ \text{cm}^2$.

Kutuların hepsinin hacmi aynıdır ama yüzey alanları farklıdır. Uzun ve ince kutunun yüzey alanı en büyüktür. Küpe en yakın kutunun yüzey alanı en küçüktür.
:::

## Küpleri birbirine yapıştırın

İki küpü yüz yüze yapıştırın. Her küpün 6 yüzü vardır, bu da 12 eder. Ama birbirine değen iki yüz artık içeridedir, bu yüzden yeni cismin dışında $12 - 2 = 10$ yüz vardır.

::: proposition prop:nets-tower (Bir sıra küp)
Yüz yüze yapıştırılmış $n$ küpten oluşan bir sıranın dışında $4 \times n + 2$ kare vardır.
:::

::: proof (Neden işe yarar)
$n$ küpün $6 \times n$ karesi vardır. $n$ küpten oluşan bir sırada iki küpün birbirine değdiği $n - 1$ yer vardır ve her yer 2 kareyi gizler. Böylece dışta $6 \times n - 2 \times (n - 1) = 6 \times n - 2 \times n + 2 = 4 \times n + 2$ kare vardır.
:::

Sıra hâlinde 12 küp için bu, $4 \times 12 + 2 = 50$ verir. Bu, @fig:nets-twelve içindeki (a) kutusunun cevabıyla aynıdır.

## Boyanmış küp

@fig:nets-cube-grid içindeki gibi, her ayrıtında 3 küçük küp olacak şekilde 27 küçük küpten büyük bir küp yapın. Büyük küpün dışını boyayın. Sonra küpü sökün. Kaç küçük küpün 3 yüzü, 2 yüzü, 1 yüzü boyalıdır ya da hiçbir yüzü boyalı değildir?

::: example ex:nets-painted (Boyalı yüzleri sayın)
Büyük küpün bir köşesindeki küçük küpün 3 yüzü boyalıdır. 8 köşe vardır, yani 8 küp. Bir ayrıtın ortasındaki küçük küpün 2 yüzü boyalıdır. 12 ayrıt vardır, yani 12 küp. Bir yüzün ortasındaki küçük küpün 1 yüzü boyalıdır. 6 yüz vardır, yani 6 küp. Bir küp merkezdedir ve boyası yoktur. Kontrol: $8 + 12 + 6 + 1 = 27$. Boyalı yüzlerin toplamı $8 \times 3 + 12 \times 2 + 6 \times 1 = 54$ eder. Bu, büyük küpün kare sayısı cinsinden yüzey alanıdır.
:::

::: check chk:nets-wrap
1. Kapağı olmayan bir kutu 10 cm uzunluğunda, 10 cm genişliğinde ve 6 cm yüksekliğindedir. Ne kadar karton kullanır?
2. Ayrıtları 1 cm olan 5 küpten oluşan bir sıranın yüzey alanını bulun.
3. Kim'in ayrıtları 1 cm olan 8 küpü var. 8 küpün hepsiyle yapılan hangi kutunun yüzey alanı en azdır? Bulun.
:::
