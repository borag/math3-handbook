---
title: Kare sayılar ve üçgensel sayılar
source: content/S8-patterns-rules-and-data/02-growing-patterns/04-grw-square-triangle.md
source_hash: "2a0261fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim noktaları kare biçiminde diziyor: 1 satırda 1 nokta, 2 satırda 2'şer nokta, 3 satırda 3'er nokta ve böyle devam eder. @fig:grw-squares ilk dört kareyi gösteriyor. Noktalar bu biçimde bir kare oluşturduğunda noktaların sayısı bir **kare sayı**dır. Kare sayılar $1 \times 1 = 1$, $2 \times 2 = 4$, $3 \times 3 = 9$, $4 \times 4 = 16$ ve böyle devam eder.

::: figure fig:grw-squares {fig=s8-grw-squares width=1}
1, 4, 9 ve 16 kare sayıları. Beyaz noktalar, her adımın kendinden önceki adıma eklediği noktalardır.
:::

Kare sayılar arasındaki farklar 3, 5, 7'dir. Bu farklar eşit değildir, bu yüzden kare sayılar bir adım kuralına uymaz. Ama farkların da bir örüntüsü var: bunlar tek sayılardır. @fig:grw-squares içindeki beyaz noktalar nedenini gösteriyor.

::: proposition prop:grw-square-gaps (Kare sayılar arasındaki farklar)
$n$ satırlı kareden $n + 1$ satırlı kareye geçmek için $n + n + 1$ nokta eklersiniz. Bu her zaman bir tek sayıdır: 3, 5, 7, 9 ve böyle devam eder.
:::

::: proof (Neden işe yarar)
$n$ noktalık $n$ satırdan oluşan kareyi alın. Üste $n$ noktalık yeni bir satır, sağa $n$ noktalık yeni bir sütun ekleyin. Bir köşe hâlâ boştur, bu yüzden 1 nokta daha ekleyin. Toplam $n + n + 1$ nokta eklediniz. $n + n$ parçası bir çift sayıdır, bu yüzden bir fazlası bir tek sayıdır.
:::

::: example ex:grw-odd-sums (Tek sayıları toplamak)
1 noktayla başlayın ve farkları toplayın: $1 + 3 = 4$, $1 + 3 + 5 = 9$, $1 + 3 + 5 + 7 = 16$. İlk 10 tek sayının toplamı 10. kare sayıdır: $10 \times 10 = 100$.
:::

Eren noktaları merdiven biçiminde diziyor: 1 noktalık bir satır, sonra 2 nokta, sonra 3 nokta ve böyle devam eder. Noktalar bu biçimde bir merdiven oluşturduğunda noktaların sayısı bir **üçgensel sayı**dır. @fig:grw-triangles (a) 1, 3, 6 ve 10'u gösteriyor. Her adım, kendinden önceki satırdan bir nokta fazla olan yeni bir satır ekler.

::: figure fig:grw-triangles {fig=s8-grw-triangles width=1}
(a) 1, 3, 6 ve 10 üçgensel sayıları; beyaz noktalar yeni satırdır. (b) 4 satırlı iki merdiven, 5'e 4 noktalık bir dikdörtgeni doldurur.
:::

10\. üçgensel sayıyı bulmak için $1 + 2 + 3 + \dots + 10$ toplamını yapabilirsiniz. Daha hızlı bir yol var. @fig:grw-triangles (b) 4 satırlı iki merdiveni bir araya getiriyor. İkisi, 5'er noktalık 4 satırdan oluşan bir dikdörtgeni doldurur: $4 \times 5 = 20$ nokta. Bir merdiven bunun yarısıdır: $20 \div 2 = 10$.

::: proposition prop:grw-triangle (Üçgensel sayılar)
$n$ satırlı üçgensel sayı $n \times (n + 1) \div 2$'dir.
:::

::: proof (Neden işe yarar)
$n$ satırlı iki merdiven alın. İkincisini ters çevirip birincinin yanına koyun. Şimdi her satırda $n + 1$ nokta var ve $n$ satır var. Böylece iki merdivende $n \times (n + 1)$ nokta var, bir merdivende bunun yarısı var.
:::

::: example ex:grw-tenth-triangle (10. üçgensel sayı)
10 satırlı üçgensel sayı $10 \times 11 \div 2 = 110 \div 2 = 55$'tir. Demek ki $1 + 2 + 3 + \dots + 10 = 55$.
:::

::: example ex:grw-cans (Konserve kutusu yığını)
Bir dükkân konserve kutularını merdiven biçiminde diziyor: en üstte 1 kutu, altındaki her satırda bir kutu daha fazla. 12 satırlı bir yığında $12 \times 13 \div 2 = 78$ kutu var.
:::

::: pitfall pit:grw-square-step (Kare sayılar farklı farklarla artar)
Eren “Kare sayılar 1, 4 diye başlıyor, yani 3'er 3'er artıyor. Sonraki 7” diyor. Kare sayıların farkları büyür: önce 3, sonra 5, sonra 7. Bir adım kuralı kullanmadan önce her zaman birden fazla farkı kontrol edin.
:::

::: check chk:grw-square-triangle
1. 1'den 100'e kadar olan kare sayıları yazın.
2. 20\. üçgensel sayı kaçtır?
3. 50 bir üçgensel sayı mı? 36 bir üçgensel sayı mı? 36 bir kare sayı mı?
:::
