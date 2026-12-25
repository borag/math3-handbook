---
title: Aynı karışım
source: content/S9-ratio-and-rate/02-equal-ratios/01-same-mix.md
source_hash: "7dd0d69b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, içeceğini her 3 bardak su için 2 bardak şurupla yapmayı sever. Bugün evinde arkadaşları var, bu yüzden daha büyük bir sürahiye ihtiyacı var. 4 bardak şurup ve 6 bardak su koyuyor. Yeni sürahinin tadı her zamanki bardağıyla aynı mı? Leo da bir sürahi hazırlıyor. Her terime 2 bardak ekliyor ve 4 bardak şurup ile 5 bardak su koyuyor. Onun sürahisinin tadı aynı mı?

## Kutuları bölmek ve grupları tekrarlamak

Mai'nin her zamanki karışımını şeritlerle çizin: 2 kutu şurup ve 3 kutu su, her kutuda 1 bardak. Şimdi @fig:eqr-same-mix içindeki gibi her kutuyu 2 eşit parçaya bölün. Her parça yarım bardak tutar. Şurup şeridinde 4 parça, su şeridinde 6 parça vardır. İçecekte hiçbir şey değişmedi: şeritlere yalnızca daha fazla çizgi çizdik. Yani 4 yarım bardak şurupla 6 yarım bardak su, $2 : 3$ ile aynı karışımdır.

::: figure fig:eqr-same-mix {fig=s9-eqr-same-mix width=0.85}
(a) Şeritlerle gösterilen $2 : 3$ karışımı. (b) Her kutusu ikiye bölünmüş aynı şeritler. Şimdi 4 parça şurup ve 6 parça su var, bu yüzden $4 : 6$, $2 : 3$ ile aynı karışımdır.
:::

Mai'nin büyük sürahisinde 4 tam bardak şurup ve 6 tam bardak su var. Bu, @prop:rat-groups içindeki gibi, $2 : 3$ oranından 2 gruptur. Her grubun tadı her zamanki bardağıyla aynıdır ve ikisi birlikte dökülünce de tat aynı kalır. Bu yüzden $2 : 3$ ve $4 : 6$ oranları aynı karışımı anlatır. Bu oranlara denk deriz.

::: definition def:eqr-equivalent (Denk oranlar) {lean="none: school language for a ratio as a scaled pair; the proposition below gives the rule"}
$a : b$ oranının her iki terimini aynı sayıyla çarparak $c : d$ oranını elde edebiliyorsanız $a : b$ ve $c : d$ oranlarına **denk oran**lar denir. $a : b$ oranının $c : d$ oranına denk olduğunu da söyleriz ve $a : b = c : d$ yazarız.
:::

Çarptığınız sayıya ölçek çarpanı denir. Çarpan bir doğal sayı, bir kesir ya da bir ondalık gösterim olabilir ama 0'dan büyük olmalıdır. $2 : 3$ ve $4 : 6$ için ölçek çarpanı 2'dir. $4 : 6$ ve $2 : 3$ için ölçek çarpanı $\tfrac{1}{2}$'dir, çünkü $4 \times \tfrac{1}{2} = 2$ ve $6 \times \tfrac{1}{2} = 3$. $\tfrac{1}{2}$ ile çarpmak 2'ye bölmekle aynıdır.

::: example ex:eqr-equivalent (2 : 3 oranına denk oranlar)
$2 : 3$ oranının her iki terimini 2, 3, 5 ve 10 ile çarpın:
$$2 : 3 = 4 : 6 = 6 : 9 = 10 : 15 = 20 : 30.$$
Her iki terimi $1.5$ ile çarpın: $2 \times 1.5 = 3$ ve $3 \times 1.5 = 4.5$, yani $2 : 3 = 3 : 4.5$. Bu oranların hepsi aynı karışımı anlatır. 6 bardak şurupla 9 bardak su, Mai'nin bardağıyla aynı tadı verir.
:::

::: proposition prop:eqr-same-mix (Her iki terimi çarpın ya da bölün)
Bir oranın her iki terimini 0'dan büyük aynı sayıyla çarparsanız denk bir oran elde edersiniz. Her iki terimi 0'dan büyük aynı sayıya bölerseniz yine denk bir oran elde edersiniz.
:::

::: proof
$a : b$ oranını, birinci nicelik için $a$ kutu ve ikinci nicelik için $b$ kutu olarak çizin; her kutuda aynı miktar olsun. Bir $n$ doğal sayısıyla çarpmak, şeritlerden $n$ grup almak demektir. Her grup aynı karışımdır, bu yüzden bütün gruplar birlikte de aynı karışımdır ve $n \times a$ ile $n \times b$ kutuları vardır. Şimdi $m$ bir doğal sayı olsun ve $a : b$ oranının her kutusunu $m$ eşit parçaya bölün. Şeritler değişmez ve birinci niceliğin $m \times a$ parçası, ikinci niceliğin $m \times b$ parçası olur. Yani $a : b$ ve $m \times a : m \times b$ aynı karışımdır. Şimdi bunu sağdan sola okuyun. Bir oranın her iki terimini $m$'ye bölmek öyle bir oran verir ki, onun şeritlerinde her kutu $m$ parçaya bölününce ilk oranın şeritleri elde edilir. Yani bölme de karışımı korur. $\tfrac{n}{m}$ kesriyle çarpmak, $n$ ile çarpıp ardından $m$'ye bölmektir ve her adım karışımı korur.
:::

İspat, kuralın neden işe yaradığını söyler. Bir oran, iki niceliğin aynı kutuları nasıl doldurduğunu anlatır. Kutuları bölmek ya da tam gruplar eklemek, bir niceliğin her parçasına karşılık diğerinden ne kadar olduğunu değiştirmez.

## Aynı miktarı eklemek karışımı değiştirir

Şimdi Leo'nun sürahisine bakın. $2 : 3$ ile başladı ve $4 : 5$ elde etmek için her terime 2 bardak ekledi. Mai'nin bardağında şurup 5 bardağın 2'sidir, yani içeceğin $\tfrac{2}{5}$'sidir. Leo'nun sürahisinde şurup 9 bardağın 4'üdür, yani içeceğin $\tfrac{4}{9}$'üdür. @fig:eqr-add-same iki içeceği aynı uzunlukta şeritler olarak gösteriyor.

::: figure fig:eqr-add-same {fig=s9-eqr-add-same width=0.85}
Her içeceğin şurup olan kısmı. (a) $2 : 3$ karışımı: şurup içeceğin $\tfrac{2}{5}$'sidir. (b) $4 : 5$ karışımı: şurup içeceğin $\tfrac{4}{9}$'üdür, bu daha fazladır. Kesik çizgi $\tfrac{2}{5}$'yi gösterir.
:::

Ortak payda 45 ile $\tfrac{2}{5} = \tfrac{18}{45}$ ve $\tfrac{4}{9} = \tfrac{20}{45}$ olur. Yani Leo'nun sürahisi Mai'nin bardağından daha yoğundur. Her iki terime aynı miktarı eklemek denk bir oran vermez.

::: example ex:eqr-not-equivalent (Denk olmayan oranlar)
$3 : 4$ oranı $5 : 6$ oranına denk mi? 3'ten 5'e 2 ekliyorsunuz, 4'ten 6'ya da 2 ekliyorsunuz. Ama 3'ten 5 elde etmek için $\tfrac{5}{3}$ ile çarpmanız gerekir ve $4 \times \tfrac{5}{3} = \tfrac{20}{3}$, bu da 6 değildir. $3 : 4$ oranının iki terimini birden $5 : 6$ oranının terimlerine götüren tek bir sayı yoktur. Yani bu oranlar denk değildir.
:::

İki oranı sınamak için, birinci terimi birinci terime götüren sayıyı bulun. Sonra aynı sayının ikinci terimi ikinci terime götürüp götürmediğini sınayın.

::: example ex:eqr-test (İki oranı sınamak)
Bir boya karışımında her 6 litre beyaz için 4 litre mavi var. Beyazın maviye oranı $15 : 10$ olan karışım aynı renk mi?

Adım 1. Birinci terimlerin ölçek çarpanını bulun. $15 \div 6 = 2.5$.

Adım 2. Bunu ikinci terime uygulayın. $4 \times 2.5 = 10$.

Adım 3. Karşılaştırın. Sonuç $15 : 10$ oranının ikinci terimidir, bu yüzden oranlar denktir ve iki karışım aynı renktedir.
:::

::: pitfall pit:eqr-add-same (Her iki terime aynı sayıyı eklemeyin)
$1 : 2$ ve $11 : 12$ karışımlarının her terimi arasında 10 fark vardır. Ama 1 bardak şurupla 2 bardak su yoğun bir içecektir, 11 bardak şurupla 12 bardak su ise neredeyse yarı yarıyadır. Denk oranlar, her iki terimi aynı sayıyla çarparak ya da bölerek elde edilir. Aynı sayıyı ekleyerek asla elde edilmez. Bu, @pit:rat-add-same içindeki hatanın yeni bir biçimidir.
:::

::: check chk:eqr-same-mix
1. $3 : 5$ oranına denk üç oran yazın.
2. $4 : 10$ oranı $6 : 15$ oranına denk mi? Ölçek çarpanını verin ya da böyle bir çarpan olmadığını gösterin.
3. Leo şöyle diyor: “$5 : 8$ oranı $7 : 10$ oranına denktir, çünkü her terime 2 ekledim.” Leo'nun dediği doğru mu? Açıklayın.
4. Bir tarif her 2 su bardağı un için 3 yumurta kullanıyor. Her 3 su bardağı un için 4.5 yumurta aynı tarif mi?
:::
