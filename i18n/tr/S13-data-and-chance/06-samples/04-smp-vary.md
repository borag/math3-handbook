---
title: Örneklemler değişir
source: content/S13-data-and-chance/06-samples/04-smp-vary.md
source_hash: "e85a9ab8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, 40 öğrenciden oluşan ikinci bir rastgele örneklem seçiyor ve bu örneklemde okuma süresinin aritmetik ortalaması 72 değil, 66 dakika çıkıyor. Mai bir hata mı yaptı? Hayır. Farklı rastgele örneklemler farklı öğrenciler içerir, bu yüzden farklı sonuçlar verir.

## Tek evrenden birçok örneklem

::: definition def:smp-variation (Örneklem değişkenliği) {lean="none: the school name for the differences between the results of different samples from the same population"}
Aynı evrenden alınan farklı örneklemlerin aritmetik ortalama ya da ortanca gibi sonuçları arasındaki farka **örneklem değişkenliği** denir.
:::

Örneklem değişkenliğini görmek için, bilinen bir evrenden birçok rastgele örneklem alabiliriz. @fig:smp-means, aritmetik ortalaması 70 dakika olan 7. sınıfın 60 öğrencisini kullanıyor. Bir bilgisayar 4 öğrencilik 30 rastgele örneklem ve 16 öğrencilik 30 rastgele örneklem aldı ve her örneklemin aritmetik ortalamasını buldu.

::: figure fig:smp-means {fig=s13-smp-means width=1}
7\. sınıfın 60 öğrencisinden alınan, 4 öğrencilik 30 rastgele örneklemin (üstte) ve 16 öğrencilik 30 rastgele örneklemin (altta) aritmetik ortalamaları. Her biri en yakın 5 dakikaya yuvarlanmıştır. Kesikli çizgi, 60 öğrencinin tamamının aritmetik ortalamasıdır: 70 dakika.
:::

Resim iki olguyu gösteriyor. Birincisi, örneklemlerin aritmetik ortalamaları 70'in iki yanında yer alır ve bir tarafa yatkınlık yoktur: rastgele örneklemler yanlı değildir. İkincisi, büyük örneklemlerin aritmetik ortalamaları birbirine çok daha yakındır. 4 kişilik örneklemlerin aritmetik ortalamaları 30 ile 145 dakika arasına, 16 kişilik örneklemlerin aritmetik ortalamaları ise yalnızca 50 ile 85 dakika arasına yayılır. Daha büyük bir rastgele örneklem genellikle gerçeğe daha yakın bir tahmin verir.

Bu ikinci olgu burada bir deneyim olgusudur. Sonraki ciltler bunu olasılık diliyle ispatlar. Ama bir kısmı şimdi ispatlanabilir: $n$ üyeli örneklemlerin alabileceği aritmetik ortalamalar, $n$ büyüdükçe daralan bir aralıkta bulunur.

::: proposition prop:smp-narrow (Örneklemlerin olası aritmetik ortalamaları daralır)
Bir evrenin $N$ değeri var. 1'den $N$'ye kadar her $n$ için $L_n$, en küçük $n$ değerin aritmetik ortalaması, $H_n$ ise en büyük $n$ değerin aritmetik ortalaması olsun. O zaman:

1. $n$ üyeli her örneklemin aritmetik ortalaması $L_n$ ile $H_n$ arasındadır;
2. $n$, $N$'den küçükken $L_n \leq L_{n+1}$ ve $H_{n+1} \leq H_n$ olur;
3. $L_N$ ve $H_N$ ikisi de evrenin aritmetik ortalamasına eşittir.
:::

::: proof
Evrenin değerlerini sıralayın: $x_1 \leq x_2 \leq \dots \leq x_N$.

1. $n$ üyeli bir örneklemin değerlerini sıralayın: $y_1 \leq y_2 \leq \dots \leq y_n$. Her $i$ için $y_1, \dots, y_i$ değerleri, evrenin $y_i$'den büyük olmayan $i$ değeridir. Bu yüzden evrenin $i$. en küçük değeri en çok $y_i$ kadardır, yani $x_i \leq y_i$. Toplarsak $y_1 + \dots + y_n \geq x_1 + \dots + x_n$ olur ve $n$'ye bölünce örneklemin aritmetik ortalamasının en az $L_n$ olduğu çıkar. Aynı biçimde aritmetik ortalama en çok $H_n$ kadardır.
2. $x_{n+1}$ değeri $x_1, \dots, x_n$ değerlerinin her birinden küçük değildir, bu yüzden bunların aritmetik ortalaması $L_n$'den küçük değildir. O zaman $L_{n+1} = \dfrac{n \times L_n + x_{n+1}}{n + 1} \geq \dfrac{n \times L_n + L_n}{n + 1} = L_n$ olur. Aynı biçimde $H_{n+1} \leq H_n$ bulunur.
3. En küçük $N$ değer ve en büyük $N$ değer, ikisi de evrenin bütün değerleridir.
:::

@fig:smp-funnel, aritmetik ortalaması 9 olan 10 değerlik bir evren için $L_n$ ile $H_n$ arasındaki aralıkları gösteriyor.

::: figure fig:smp-funnel {fig=s13-smp-funnel width=1}
Aritmetik ortalaması 9 olan 2, 3, 5, 6, 8, 9, 11, 12, 15, 19 evreni. Her $n$ için çubuk $L_n$ ile $H_n$ arasında uzanır: $n$ üyeli her örneklemin aritmetik ortalaması bu çubuk üzerindedir. $n$ büyüdükçe çubuklar kısalır ve $n = 10$ için 9 noktasına iner.
:::

::: example ex:smp-narrow (5 üyeli örneklemler için aralık)
@fig:smp-funnel içindeki evren için 5 üyeli örneklemlerin aritmetik ortalamalarının aralığını bulun.

Adım 1. En küçük 5 değer 2, 3, 5, 6, 8'dir ve toplamları 24'tür. Yani $L_5 = 24 \div 5 = 4.8$.

Adım 2. En büyük 5 değer 9, 11, 12, 15, 19'dur ve toplamları 66'dır. Yani $H_5 = 66 \div 5 = 13.2$.

Adım 3. @prop:smp-narrow gereği, 5 üyeli her örneklemin aritmetik ortalaması 4.8 ile 13.2 arasındadır. 1 üyeli örneklemler için aralık 2 ile 19 arasındaydı.
:::

::: example ex:smp-not-variation (Örnek olmayan bir durum: hata, örneklem değişkenliği değildir)
10 öğrencilik iki rastgele örneklem, okuma süresinin aritmetik ortalaması için 68 ve 95 dakika veriyor. Mai ikinci örneklemi kontrol ediyor ve bir öğrencinin 30 dakika dediğini, ama kendisinin 300 yazdığını görüyor. Doğru değerle aritmetik ortalama 68 dakika olur. 27 dakikalık fark verideki bir hataydı, örneklem değişkenliği değil. Örneklem değişkenliği yalnızca farklı üyelerin seçilmesinden gelir.
:::

::: pitfall pit:smp-one-small (Tek bir küçük örnekleme güvenmek)
Sam 4 öğrencilik bir rastgele örneklem alıyor ve aritmetik ortalamayı 135 dakika buluyor. Sınıfa 7. sınıf öğrencilerinin haftada yaklaşık 135 dakika okuduğunu söylüyor. @fig:smp-means içinde 4 kişilik bazı örneklemlerin aritmetik ortalamaları 70'ten çok uzaktır. Tek bir küçük örneklem, rastgele olsa bile çok yanılabilir. Daha büyük bir örneklem kullanın ya da okuyucuya örneklemin ne kadar küçük olduğunu söyleyin.
:::

::: check chk:smp-vary
1. 10 öğrencilik iki rastgele örneklemde boyların aritmetik ortalaması 151 cm ve 155 cm. Bu, birinin hata yaptığını gösterir mi?
2. @fig:smp-means içinde 4 kişilik örneklemlerin aritmetik ortalamalarının açıklığı ve 16 kişilik örneklemlerin aritmetik ortalamalarının açıklığı nedir?
3. Evren 1, 2, 3, 4, 5. 2 üyeli bir örneklemin en küçük ve en büyük olası aritmetik ortalaması nedir?
4. Mai 600 öğrencinin tamamından bir örneklem alıyor. Bu örneklemin aritmetik ortalaması evrenin aritmetik ortalamasından farklı olabilir mi?
:::
