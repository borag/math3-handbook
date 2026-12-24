---
title: "Asal sayılar: parçalanmayan sayılar"
source: content/S4-big-numbers/09-prime-numbers/index.md
source_hash: "60739878"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan ile Eren, öğretmenlerine sınıftaki masalara kare karolar döşemekte yardım ediyor. Her masa üstü, boşluk olmadan ve artan karo kalmadan tam bir dikdörtgen olmalı. Canan 12 karo alıyor. Karoları dörderlik 3 satır hâlinde diziyor, sonra altışarlık 2 satır deniyor. İkisi de oluyor. Eren 7 karo alıyor. 2 satır deniyor, ama bir karo artıyor. 3 satır deniyor, yine bir karo artıyor. @fig:prime-opening içindeki resme bakın.

::: figure fig:prime-opening {fig=s4-prime-opening width=1}
İki karo takımı. (a) Canan'ın 12 karosu dörderlik 3 satır yapar, altışarlık 2 satır da yapar. (b) Eren'in 7 karosu 7'lik tek bir uzun satır yapar. Üçerlik 2 satırda bir karo artar.
:::

“Yedi inatçı bir sayı,” diyor Eren. “Yalnızca tek bir uzun satır yapıyor.” Kim parmaklarıyla sayıyor. “O hâlde 5 de inatçı, 11 de. Ama 12 değil.” Hangi sayılar inatçı ve neden? Bu bölümde bunu öğreneceksiniz. Bu sayıların bir adı var: asal sayılar. Bölümün sonunda göreceğiniz gibi, bütün öbür sayıların yapı taşlarıdırlar.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir karo takımının yapabildiği bütün dikdörtgenleri bulmak ve bunları sayının çarpanlarıyla ilişkilendirmek;
- bir sayının ne zaman asal, ne zaman bileşik olduğunu söylemek ve 1'in neden ikisi de olmadığını bilmek;
- bir sayıyı küçük sayılara bölmeyi deneyerek asal olup olmadığını anlamak;
- çift olan asal sayının yalnızca 2 olduğunu bilmek;
- Eratosthenes kalburuyla 100'e kadar olan bütün asal sayıları bulmak;
- bir bileşik sayıyı adım adım asal sayılara ayırmak, örneğin $60 = 2 \times 2 \times 3 \times 5$.

## Başlamadan önce

Çarpım tablosunu (S3, Bölüm 5) ve kalanlı bölmeyi (S3, Bölüm 6 ve 7) biliyorsunuz. $3 \times 7 = 21$ işleminde 3 ile 7'nin 21'in çarpanları olduğunu biliyorsunuz (S3, Bölüm 4). Satırları ve sütunları olan sayma pulu dizilimleri yapabiliyorsunuz (S3, Bölüm 2). Bölüm 8'de bir sayının bütün çarpanlarını çiftler hâlinde buldunuz ve bir sayının katlarıyla tanıştınız. Bu bölüm bu fikirleri yeniden kullanır.

::: note {for=parents}
Asal sayının tam olarak iki çarpanı vardır: 1 ve kendisi. Bu bölüm fikri karo dikdörtgenlerinden kurar, böylece çocuk asal sayıyı yalnızca tek bir dikdörtgen, yani tek bir satır yapan sayı olarak görür. İki yaygın hata, 1'e asal demek ve her tek sayının asal olduğunu düşünmektir: 9, 15 ve 21 tek sayıdır ve asal değildir. Eratosthenes kalburu, katların üstünü çizerek 100'e kadar olan asal sayıları bulur ve sakin bir öğleden sonra kurşun kalemle yapılacak iyi bir etkinliktir. Dördüncü kısım sayıları asal sayılara ayırır; bunun için kullanılan sözcükler ve asal sayıların her zaman aynı olduğunun ispatı S10'da gelir. Evde şunu sorun: “15 madenî parayla bir dikdörtgen yapabilir misin? 13 parayla?”
:::
