---
title: Sayı için bir kutu
source: content/S8-patterns-rules-and-data/07-missing-number/01-mbx-box.md
source_hash: "a5739eb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in $\square + 7 = 15$ cümlesinde bir eşittir işareti var, yani iki şeyin aynı sayı olduğunu söylüyor. Böyle bir cümleye denklem denir. Kutu, henüz bilmediğiniz bir sayının yerine geçer: bilinmeyen. Denklemi çözmek için cümleyi doğru yapan sayıyı bulursunuz.

Tek adımlı kutuları S1, S2 ve S3'ten tanıyorsunuz. Parçaları ve bütünü düşünün (@sec:find-a-part). $\square + 7 = 15$ denkleminde bütün 15, parçalardan biri 7'dir. O hâlde kutu diğer parçadır: $15 - 7 = 8$. @fig:mbx-box içindeki resim, tek adımlı dört kutu türünün her biri için bir şerit gösteriyor.

::: figure fig:mbx-box {fig=s8-mbx-box width=1}
Her kutu türü için bir şerit. (a) Kutu ile 7, 15 eder. (b) Kutudan 4 çıkarınca 9 kalır: kutu bütündür. (c) 4 eşit kutu 28 eder. (d) 3 eşit parçaya bölünen kutunun her parçasında 6 vardır.
:::

::: proposition prop:mbx-one-step (Bir adımı geri alın)
Kutuyu bulmak için diğer tarafa ters adımı uygulayın:

- $\square + a = b$ ise $\square = b - a$;
- $\square - a = b$ ise $\square = b + a$;
- $a \times \square = b$ ise $\square = b \div a$;
- $\square \div a = b$ ise $\square = b \times a$.
:::

::: proof (Neden işe yarar)
Şeritlere bakın. (a) şeridinde 15 bütündür ve kutu bir parçadır, bu yüzden diğer parçayı çıkarın. (b) şeridinde kutu bütündür ve parçaları 9 ile 4'tür, bu yüzden onları toplayın. (c) şeridinde 28, 4 eşit parçaya bölünmüştür ve kutu bir parçadır, bu yüzden 4'e bölün. (d) şeridinde kutu, her biri 6 olan 3 eşit parçaya bölünmüştür, bu yüzden kutu 6'nın 3 katıdır.
:::

Kutu bir harf de olabilir (@sec:ltr-number). $n + 7 = 15$ denklemi $\square + 7 = 15$ ile aynı şeyi söyler ve $n = 8$'dir. Birden fazla bilinmeyeniniz olduğunda ya da bilinmeyen bir kuralın içinde olduğunda harf işe yarar.

::: example ex:mbx-four (Dört kutu)
(a) $\square + 26 = 40$, bu yüzden $\square = 40 - 26 = 14$. (b) $\square - 15 = 27$, bu yüzden $\square = 27 + 15 = 42$. (c) $6 \times \square = 54$, bu yüzden $\square = 54 \div 6 = 9$. (d) $\square \div 5 = 7$, bu yüzden $\square = 7 \times 5 = 35$. Kontrol etmek için sayıyı kutuya koyun: $14 + 26 = 40$, $42 - 15 = 27$, $6 \times 9 = 54$ ve $35 \div 5 = 7$.
:::

::: pitfall pit:mbx-answer-sign (Eşittir işareti “cevap şudur” demek değildir)
$8 + 4 = \square + 5$ için Eren kutuya 12 yazıyor. Ama eşittir işareti iki tarafın da aynı sayı olduğunu söyler. Sol taraf 12'dir, bu yüzden $\square + 5$ de 12 olmalıdır ve kutu 7'dir. @fig:mbx-equal içindeki iki şeridin uzunluğu aynıdır.
:::

::: figure fig:mbx-equal {fig=s8-mbx-equal width=0.58}
$8 + 4$ ve $\square + 5$ şeritlerinin ikisi de 12 uzunluğundadır. Bu yüzden kutu 7'dir.
:::

::: check chk:mbx-box
1. Kutuyu bulun. (a) $\square + 18 = 50$ (b) $\square - 9 = 23$ (c) $7 \times \square = 63$ (d) $\square \div 4 = 12$
2. Kutuyu bulun: $6 + 9 = \square + 10$.
3. $n$'yi bulun: $n - 25 = 75$.
:::
