---
title: Evren ve örneklem
source: content/S13-data-and-chance/06-samples/01-smp-population.md
source_hash: "b9e695d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her istatistiksel soru bir grupla ilgilidir. Müdürün sorusu okuldaki 600 öğrencinin tamamıyla ilgilidir, ama Mai onlardan yalnızca 40'ına soruyor. İki grup için de adlara ihtiyacımız var.

## Grubun tamamı ve bir parçası

::: definition def:smp-population (Evren ve örneklem) {lean="none: the school words for the whole group that a statistical question is about and for the part of it whose data are collected"}
Bir istatistiksel sorunun **evren**i, sorunun ilgili olduğu kişilerin ya da şeylerin tamamıdır. **Örneklem**, evrenin verilerini topladığımız bir parçasıdır. Evrenin her üyesine uygulanan ankete sayım denir.
:::

Müdürün sorusunda evren, okulun 600 öğrencisidir. Örneklem ise Mai'nin sorduğu 40 öğrencidir. Veri değerleri, bu 40 öğrencinin okuma dakikalarıdır.

Neden herkese sormuyoruz? Büyük bir evrende sayım çok zaman ve para ister. Bazen sayım yapmak mümkün bile değildir. Bir pilin ne kadar dayandığını test etmek için fabrikanın pili bitirmesi gerekir. Her pili test ederse satacak pil kalmaz. Bu yüzden fabrika bir pil örneklemini test eder.

::: example ex:smp-name (Evreni ve örneklemi adlandırmak)
1. Bir kasaba kaç ailenin köpeği olduğunu öğrenmek istiyor. 8000 ailenin 200'üne soruyor. Evren 8000 ailedir, örneklem sorulan 200 ailedir.
2. Kim, dedesinin ağacındaki elmaların aritmetik ortalama kütlesini öğrenmek istiyor. 15 elmayı tartıyor. Evren ağaçtaki bütün elmalardır, örneklem bu 15 elmadır.
3. Bir fabrika günde 3000 kalem üretiyor ve bunların 30'unu test ediyor. Evren günün 3000 kalemidir, örneklem test edilen 30 kalemdir.
:::

::: example ex:smp-not-sample (Örnek olmayan bir durum: evrenin dışındaki bir grup)
Mai'nin kuzeni başka bir okula gidiyor ve Mai oradaki 40 öğrenciye okuma alışkanlıklarını soruyor. Bu 40 öğrenci, müdürün sorusu için bir örneklem değildir. Onlar evrenin, yani Mai'nin okulundaki öğrencilerin bir parçası değildir. Cevapları ilginç olabilir ama farklı bir grubu anlatır.
:::

## Örneklemden evrene

Mai 40 öğrencisine okula nasıl geldiklerini soruyor ve 6'sı bisikletle geliyor. Bu, örneklemin $\tfrac{6}{40}$'sıdır. Örneklem evrene benziyorsa, 600 öğrencinin de yaklaşık aynı kesri bisikletle gelir. Böyle bir sayıya tahmin diyoruz.

::: example ex:smp-estimate (Bir sayıyı tahmin etmek)
Mai'nin 40 öğrencilik örnekleminde 6 öğrenci bisikletle geliyor. Okulda bisikletle gelen öğrenci sayısını tahmin edin.

Adım 1. Örneklemin kesri $\dfrac{6}{40} = \dfrac{3}{20}$'tür.

Adım 2. Evrenin aynı kesrini alın: $\dfrac{3}{20} \times 600 = 90$.

Adım 3. Cevabı bir tahmin olarak yazın: 600 öğrencinin yaklaşık 90'ı bisikletle geliyor.

:::

Mai, 90 sayısından ne kadar emin olabilir? 40 öğrencinin nasıl seçildiğini bilmeden pek az şeyden emin olabilir.

::: proposition prop:smp-sure (Bir örneklem kesin olarak neyi söyler)
Bir evrenin $N$ üyesi var ve bunlardan $n$ üyelik bir örneklemin $a$ üyesi bir özelliğe sahip. O zaman evrende bu özelliğe sahip üyelerin sayısı en az $a$, en çok $N - n + a$'dır.
:::

::: proof
Örneklemde özelliğe sahip olan $a$ üye evrenin de üyeleridir, bu yüzden evrende bu özelliğe sahip en az $a$ üye vardır. Örneklemde özelliğe sahip olmayan $n - a$ üye de evrenin üyeleridir. Yani evrende özelliğe sahip olmayan en az $n - a$ üye vardır. Geri kalanlar, yani en çok $N - (n - a) = N - n + a$ üye, özelliğe sahip olabilir.
:::

Mai'nin örneklemi için okuldaki bisikletli sayısı en az 6, en çok $600 - 40 + 6 = 566$'dır. Bu sınırlar kesindir ama neredeyse hiçbir şey söylemez. 90 tahmini çok daha yararlıdır ama kesin değildir. Örneklemin seçilme biçimi kadar iyidir. Sonraki iki kısım bu seçimle ilgilidir.

::: pitfall pit:smp-exact (Tahmin, kesin bir sayım değildir)
Eren şöyle bildiriyor: “Okulumuzda tam 90 öğrenci bisikletle geliyor.” 90 sayısı bir örneklemden geldiği için bir tahmindir. 40 öğrencilik başka bir örneklemde 5 ya da 8 bisikletli çıkabilir ve tahmin 75 ya da 120 olabilir. “Yaklaşık 90” yazın ve gerçek sayının farklı olabileceğini unutmayın.
:::

::: check chk:smp-population
1. Bir fabrika günde 5000 ampul üretiyor ve bunların 50'si test ediliyor. Evreni ve örneklemi adlandırın.
2. Fabrika neden her ampulü bozulana kadar test etmiyor?
3. 800 öğrencilik bir okulda 50 öğrencilik bir örneklemde 12 öğrenci gözlük takıyor. Okulda gözlük takan öğrenci sayısını tahmin edin.
4. 3\. soru için @prop:smp-sure ne söylüyor?
:::
