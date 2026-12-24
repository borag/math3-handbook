---
title: Karelerle alan
source: content/S3-multiplying-and-dividing/09-counting-squares/02-area-in-squares.md
source_hash: "18805476"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir şeklin kapladığı düz yüzeyin büyüklüğüne **alan** denir. Alanı karelerle ölçeriz. Bir şeklin alanı, onu boşluk bırakmadan ve üst üste binmeden kaplayan karelerin sayısıdır. @fig:csq-cover içinde (a) şeklinin alanı 9 kare, (b) şeklinin alanı 10 karedir.

Alanları aynı olan şekiller farklı görünebilir. @fig:csq-same içindeki her şekil 6 kareden oluşur, bu yüzden her birinin alanı 6 karedir.

::: figure fig:csq-same {fig=s3-csq-same width=1}
Alanı 6 kare olan dört şekil: (a) 6 karelik bir satır; (b) üçer karelik 2 satır; (c) bir L; (d) bir basamak.
:::

::: proposition prop:csq-same (Kareleri taşıyın, alan aynı kalsın)
Bir şeklin karelerini taşıyarak yeni bir şekil yaparsanız ve hiçbir kare eklemez ya da çıkarmazsanız, yeni şeklin alanı aynıdır.
:::

::: proof (Neden işe yarar)
Alan, karelerin sayısıdır. Kareleri taşıdığınızda kaç tane olduklarını değiştirmezsiniz. Bu yüzden sayı da alan da aynı kalır.
:::

::: example ex:csq-cut (Kesip taşıyın)
Altışar kareden oluşan 2 satırlık bir şeridin alanı 12 karedir. Onu üçer karelik 2 satırdan oluşan iki parçaya kesin ve bir parçayı ötekinin üstüne koyun. Yeni şekil üçer kareden oluşan 4 satırdır ve alanı yine 12 karedir.
:::

::: pitfall pit:csq-count-twice (Her kareyi bir kez sayın)
Canan bir şeklin karelerini önce satır satır sayıyor, sonra ilk sütun boyunca aşağı doğru sayıyor. Köşedeki kareyi iki kez sayıyor ve bir fazla buluyor. Saydığınız her karenin içine bir nokta koyun. Böylece hangi kareleri saydığınızı görürsünüz.
:::

::: check chk:csq-same
1. Alanı 4 kare olan üç farklı şekil çizin.
2. Bir şekil ikişer kareden oluşan 3 satırdan oluşuyor. Canan bir kareyi bir satırın sonuna taşıyor. Yeni şeklin alanı kaçtır?
3. Uzun ve ince bir şekil ile bir karenin alanı aynı olabilir mi? Bir örnek verin.
:::
