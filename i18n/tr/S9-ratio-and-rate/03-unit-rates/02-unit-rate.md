---
title: Bir birim için oran
source: content/S9-ratio-and-rate/03-unit-rates/02-unit-rate.md
source_hash: "653cc57d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir market 3 kg portakalı 12 liraya satıyor. Leo 5 kg istiyor. Ne öder? “3 kg için 12 lira” birimli oranı bunu ona hemen söylemez. Ama 1 kg'ın fiyatını bilirse soru kolaylaşır. @fig:urt-unit-bars bunu nasıl bulacağınızı gösteriyor.

::: figure fig:urt-unit-bars {fig=s9-urt-unit-bars width=1}
3 kg için 12 lira olan portakallar. (a) 12 liralık fiyatı, her kilogram için bir tane olmak üzere 3 eşit kutuya bölün: 1 kg için $12 \div 3 = 4$ lira. (b) O zaman 5 kg, 4 liralık 5 kutudur: 5 kg için $5 \times 4 = 20$ lira.
:::

\(a) resminde fiyat şeridi, her kilogram için bir kutu olacak biçimde 3 eşit kutuya bölünmüştür. Her kutu $12 \div 3 = 4$ lira eder. Demek ki 1 kg, 4 lira eder. (b) resminde 5 kg, böyle 5 kutudur ve $5 \times 4 = 20$ lira eder. Leo 20 lira öder.

## Birim oran

::: definition def:urt-unit-rate (Birim oran) {lean="none: school language for the first quantity of a rate when the second quantity is 1 unit"}
İkinci niceliğin 1 birim olduğu birimli orana **birim oran** denir. Birim oran, ikinci niceliğin 1 birimine birinci niceliğin ne kadarının karşılık geldiğini söyler.
:::

Bir birim oranı bulmak için birimli oranın birinci sayısını ikinci sayısına bölün. Portakallar için $12 \div 3 = 4$ ve birim oran kg başına 4 liradır. @sec:rates kısmındaki musluk için yine $12 \div 3 = 4$ ve birim oran dakikada 4 litredir.

::: example ex:urt-find-unit-rates (Birimli oranlardan birim oranlar)
- 2 saatte 150 km: $150 \div 2 = 75$, yani saatte 75 km.
- 4 dakikada 180 sözcük: $180 \div 4 = 45$, yani dakikada 45 sözcük.
- 15 saniyede 18 kalp atışı: $18 \div 15 = 1.2$, yani saniyede 1.2 atış.
- 100 km için 6 L yakıt: $6 \div 100 = 0.06$, yani km başına 0.06 L.
:::

Son iki satırdaki gibi bir birim oran ondalık gösterimli bir sayı olabilir. Bir kalp 1.2 kez atmaz, ama birim oran yine de doğrudur: 5 saniyede $5 \times 1.2 = 6$ atış olur.

## Her birimli oran için iki birim oran

Bir birimli oran iki niceliği karşılaştırır, bu yüzden birim oranı iki yolla bulabilirsiniz. Portakallar 3 kg için 12 lira eder. 1 kg'ın fiyatını bulabilirsiniz. 1 lira karşılığında aldığınız kütleyi de bulabilirsiniz. @fig:urt-two-unit-rates ikisini tek bir oran tablosunda gösteriyor.

::: figure fig:urt-two-unit-rates {fig=s9-urt-two-unit-rates width=1}
Tek bir birimli orandan iki birim oran. Her iki satırı 3'e bölün, 1 kg için 4 lira elde edersiniz. Her iki satırı 12'ye bölün, 1 lira için $\tfrac{1}{4}$ kg elde edersiniz.
:::

- Her iki sayıyı 3'e bölün: 4 lira için 1 kg. Bu, kg başına fiyattır.
- Her iki sayıyı 12'ye bölün: 1 lira için $\tfrac{1}{4}$ kg. Bu, lira başına kütledir. Gram olarak $\tfrac{1}{4}$ kg, 250 g'dır.

İki birim oran da aynı birimli orandan çıkar, bu yüzden ikisi de doğrudur. Hangisini kullanacağınız soruya bağlıdır. 5 kg'ın fiyatını bulmak için kg başına fiyatı kullanın. 10 liraya alabileceğiniz kütleyi bulmak için lira başına kütleyi kullanın: $10 \times \tfrac{1}{4} = 2.5$ kg.

::: example ex:urt-two-ways (Bir yazıcı, iki yolla)
Bir yazıcı 3 dakikada 90 sayfa basıyor. Dakikada kaç sayfa olarak birim oran $90 \div 3 = 30$ sayfadır. Sayfa başına kaç dakika olarak birim oran $3 \div 90 = \tfrac{1}{30}$ dakikadır. Bir dakika 60 saniyedir, bu yüzden bu $60 \div 30 = 2$ saniye eder. Yani sayfa başına 2 saniye.
:::

Bir birimli oranın iki birim oranı birbirinin çarpmaya göre tersidir: $4$ ve $\tfrac{1}{4}$, ya da $30$ ve $\tfrac{1}{30}$. Biri büyükse öbürü küçüktür.

## Birim oran toplam miktarı neden verir

Birim oran yararlıdır, çünkü tek bir çarpma her miktar için toplam miktarı verir. Bu, tekrar eden gruplarla ilgili bir olgudur.

::: proposition prop:urt-times-amount (Birim oran çarpı miktar)
Sabit bir birimli oranın birim oranı, ikinci niceliğin 1 biriminde birinci niceliğin $r$ birimi olsun. O zaman ikinci niceliğin $n$ birimine birinci niceliğin $n \times r$ birimi karşılık gelir.
:::

::: proof
İkinci niceliğin $n$ birimini 1 birimlik $n$ gruba bölün. Birimli oran sabit olduğu için 1 birimlik her gruba birinci niceliğin aynı miktarı karşılık gelir, bu da birim oran $r$'dir. Böyle $n$ grup vardır, bu yüzden toplam miktar $r$'lik $n$ gruptur. Çarpmanın anlamına göre $r$'lik $n$ grup $n \times r$ eder.
:::

İspat, $n$ bir doğal sayı olduğunda işler. S6'da $2.5 \times 4$ gibi bir çarpımın, 4'lük 2 grup ile 4'lük bir grubun yarısı demek olduğunu öğrenmiştiniz. Bu anlamla kural ondalık gösterimli bir miktar için de işler: 2.5 kg portakal $2.5 \times 4 = 10$ lira eder.

::: example ex:urt-typing (Bir mektup yazmak)
Mai dakikada 45 sözcük yazıyor. Mektubu 360 sözcük. Ne kadar süreye ihtiyacı var?

Adım 1. Birim oranı yazın: 1 dakikada 45 sözcük.

Adım 2. @prop:urt-times-amount gereği $n$ dakika $n \times 45$ sözcük verir. $n \times 45 = 360$ olmasını istiyoruz.

Adım 3. $n$'yi bölmeyle bulun: $360 \div 45 = 8$.

Adım 4. Kontrol edin: $8 \times 45 = 360$. Mai'nin 8 dakikaya ihtiyacı var.
:::

::: pitfall pit:urt-wrong-order (Bölmeyi ters sırayla yapmak)
Bir dükkân 4 kg pirinci 60 liraya satıyor. Leo $4 \div 60$ işlemini yapıyor ve yaklaşık 0.07 buluyor. 1 kg'ın fiyatının 0.07 lira olduğunu söylüyor. Bu olamaz: 1 kg, 4 kg'ın dörtte biridir, bu yüzden fiyatı 60 liranın dörtte biridir ve bu 0.07 liradan çok daha fazladır. $4 \div 60$ sayısı bir birim orandır, ama lira başına kütledir: 1 lira için yaklaşık 0.07 kg. kg başına fiyat $60 \div 4 = 15$ liradır. Bölmeden önce birim oranı sözcüklerle söyleyin: “kg başına fiyat”, “fiyatın kütleye bölünmesi” demektir.
:::

::: check chk:urt-unit-rate
1. Bir otobüs 120 km için 30 L yakıt harcıyor. km başına yakıtı ve litre başına yolu bulun.
2. Bir musluk 9 dakikada 45 L veriyor. 7 dakikada kaç litre verir?
3. Leo 40 dakikada 24 sayfa okuyor. “Dakikada kaç sayfa” birim oranı 1'den büyük mü, küçük mü?
4. 2 kg fasulye 20 lira ediyor. 3.5 kg'ın fiyatını bulun.
:::
