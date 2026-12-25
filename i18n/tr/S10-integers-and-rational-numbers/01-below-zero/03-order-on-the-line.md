---
title: Sayı doğrusunda sıralama
source: content/S10-integers-and-rational-numbers/01-below-zero/03-order-on-the-line.md
source_hash: "1af8305d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Salı sabahı sıcaklık $-7$ °C, sonraki haftanın pazar sabahı ise $-2$ °C idi. Hangi sabah daha soğuktu? Cevabı termometreden biliyorsunuz: $-7$ °C sıfırın daha çok altındadır, bu yüzden salı daha soğuktu. Leo emin değil. Şöyle diyor: “7, 2'den büyüktür, öyleyse $-7$, $-2$'den büyüktür.” Kimin dediği doğru ve [[negative-number|negatif sayılar]] için “daha büyük” ne anlama gelir?

## Soldaki daha küçüktür

0 ya da 0'dan büyük sayılar için, bir sayı sayı doğrusunda diğerinin solunda yer alıyorsa ondan küçük olduğunu bilirsiniz. Bu kuralı bütün sayılar için koruyoruz. Doğru üzerindeki iki sayıdan soldaki sağdakinden küçük, sağdaki de soldakinden büyüktür. “$a$, $b$'den küçüktür” için $a < b$, “$b$, $a$'dan büyüktür” için $b > a$ yazarız. Bu iki önerme aynı şeyi söyler.

Termometrede sol yön, aşağı yön olur. Daha düşük sıcaklık daha küçük bir sayı, daha yüksek sıcaklık daha büyük bir sayıdır. @fig:bz-order, $-7$ ve $-2$'yi gösterir. $-7$ noktası $-2$'nin solundadır, bu yüzden $-7 < -2$. Leo yanılıyor: $-7$ daha küçük sayıdır ve salı sabahı daha soğuktu.

::: figure fig:bz-order {fig=s10-bz-order width=1}
Sayı doğrusunda $-7$ ve $-2$ sayıları. $-7$ noktası soldadır, bu yüzden $-7 < -2$. Sola gittikçe sayılar küçülür, sağa gittikçe büyür.
:::

Sayı doğrusunun bu kuralı, sürekli kullanacağınız üç sonuç verir.

::: proposition prop:bz-order-rules (Sıralamanın üç kuralı)
1. Her negatif sayı 0'dan küçüktür; 0 da her pozitif sayıdan küçüktür.
2. Her negatif sayı her pozitif sayıdan küçüktür.
3. İki negatif sayıdan 0'a daha uzak olanı daha küçüktür.
:::

::: proof
Negatif sayılar 0'ın solunda, pozitif sayılar 0'ın sağında yer alır. Böylece bir negatif sayı 0'ın solunda, 0 da bir pozitif sayının solundadır. Bu, 1. kuralı verir. Bir negatif sayı 0'ın solunda, 0 da bir pozitif sayının solunda olduğundan negatif sayı pozitif sayının solundadır. Bu, 2. kuralı verir. 3. kural için iki negatif sayı alın. İkisi de 0'ın solundadır. 0'a daha uzak olan daha solda yer alır, bu yüzden daha küçüktür.
:::

Leo'nun yanıldığı nokta 3. kuraldır. $-7$ sayısının rakamları, onun 0'a uzaklığını söyler: 7 birim. Negatif tarafta 0'a daha büyük uzaklık, daha küçük sayı demektir. Böylece negatif sayıların sıralaması, rakamlarının sıralamasının tersidir: $3 < 7$, ama $-7 < -3$.

Kurallar, kesirle ya da ondalık gösterimle yazılan sayılar için de geçerlidir. @fig:bz-halves beş sayıyı aynı doğru üzerinde gösterir. Soldan sağa okuyunca şu elde edilir:
$$-5 < -1.5 < -\frac{1}{2} < 0 < 2.$$

::: figure fig:bz-halves {fig=s10-bz-halves width=1}
Aynı doğru üzerinde soldan sağa $-5$, $-1.5$, $-\tfrac{1}{2}$, $0$ ve $2$ sayıları. Bu yüzden $-5 < -1.5 < -\tfrac{1}{2} < 0 < 2$.
:::

::: example ex:bz-compare (İki sayıyı karşılaştırma)
1. $-3 < 1$, 2. kurala göre: negatif sayı pozitif sayıdan küçüktür.
2. $0 > -12$, 1. kurala göre.
3. $-9 < -4$, 3. kurala göre: $-9$, 0'a 9 birim uzakta; $-4$ ise 0'a yalnızca 4 birim uzakta.
4. $-0.8 > -1.2$, 3. kurala göre: $-0.8$'in 0'a uzaklığı bir birimden az, $-1.2$'nin 0'a uzaklığı ise bir birimden çok.
:::

::: example ex:bz-compare-non (Örnek olmayan bir durum)
6, 6.5'ten küçük olduğu için $-6 > -6.5$ yanlış mıdır? Hayır, önerme doğrudur. $-6.5$ sayısı 0'a daha uzaktır, bu yüzden daha solda yer alır ve $-6.5 < -6$ olur. Negatif sayılarda rakamları karşılaştırmak yanlış cevap verir.
:::

## Sayıları sıralamak

@fig:bz-week bir haftanın her gününde sabah 7'deki sıcaklığı gösterir. Doğrunun üzerindeki çubuklar sıfırın üstündeki sıcaklıkları, doğrunun altındaki çubuklar da sıfırın altındaki sıcaklıkları gösterir. Hangi gün en soğuk, hangi gün en sıcaktı?

::: figure fig:bz-week {fig=s10-bz-week width=0.9}
Bir haftanın her gününde sabah 7'deki sıcaklık, santigrat derece cinsinden: pazartesiden pazara $-3$, $-7$, $2$, $0$, $-1$, $4$ ve $-5$. Sıfırın altındaki günlere ait çubuklar, 0 doğrusundan aşağı iner.
:::

::: example ex:bz-order-list (Bir haftanın sıcaklıklarını sıralama)
$-3$, $-7$, $2$, $0$, $-1$, $4$, $-5$ sayılarını en küçükten en büyüğe sıralayın.

Adım 1. Listeyi üç gruba ayırın. Negatif sayılar $-3$, $-7$, $-1$, $-5$. 0 sayısı tek başına bir gruptur. Pozitif sayılar ise $2$ ile $4$.

Adım 2. Negatif sayıları sıralayın. 0'a en uzak olan önce gelir: $-7 < -5 < -3 < -1$.

Adım 3. Pozitif sayıları eskisi gibi sıralayın: $2 < 4$.

Adım 4. Grupları negatif, 0, pozitif sırasıyla yazın:
$$-7 < -5 < -3 < -1 < 0 < 2 < 4.$$
En soğuk sabah, $-7$ °C ile salı günüydü. En sıcak sabah, $4$ °C ile cumartesi günüydü.
:::

Sıralama ayrıca iki sayının arasında hangi tam sayıların bulunduğunu söyler. @fig:bz-between, $-3$ ile $4$ arasındaki tam sayıları gösterir. Bunlar $-2, -1, 0, 1, 2, 3$ sayılarıdır, yani 6 tanedir. $-3$ ve $4$ sayılarının kendileri, $-3$ ile $4$ arasında değildir. Bunları resim olmadan saymak için aradaki negatif tam sayıları, sonra 0'ı, sonra da aradaki pozitif tam sayıları sayın: $2 + 1 + 3 = 6$.

::: figure fig:bz-between {fig=s10-bz-between width=1}
$-3$ ile $4$ arasındaki tam sayılar: $-2$, $-1$, $0$, $1$, $2$ ve $3$ olmak üzere altı nokta. $-3$ ve $4$ noktalarındaki halkalar uçları gösterir; uçlar arada değildir.
:::

::: pitfall pit:bz-digits (Rakamları karşılaştırmayın)
“$-7 > -2$, çünkü $7 > 2$” demek, negatif sayılarla en sık yapılan hatadır. Bu düşünce sayıları değil, 0'a olan uzaklıkları karşılaştırır. Bunun yerine şunları sorun: Sayı doğrusunda hangi sayı daha solda? Hangi sıcaklık daha soğuk? Daha soğuk olan sıcaklık daha küçük sayıdır.
:::

::: check chk:bz-order-on-the-line
1. Sayıların arasına $<$ ya da $>$ yazın: $-8$ ve $3$; $-8$ ve $-3$; $0$ ve $-0.5$; $-\tfrac{1}{4}$ ve $-\tfrac{3}{4}$.
2. En küçükten en büyüğe sıralayın: $5$, $-6$, $-1.5$, $0$, $-10$, $2.5$.
3. $-5$ ile $2$ arasındaki bütün tam sayıları yazın. Kaç tane var?
4. Bir ülkenin en alçak noktası $-28$ m'de, başka bir ülkenin en alçak noktası $-105$ m'dedir. Hangi nokta daha alçaktır?
:::
