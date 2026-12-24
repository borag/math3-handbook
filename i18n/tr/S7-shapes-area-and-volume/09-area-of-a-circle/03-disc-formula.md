---
title: Kuralı kullanmak
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/03-disc-formula.md
source_hash: "fd6b6cdf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda kuralı bir yarıçapla, bir çapla ve ondalık sayılarla kullanacak ve en sık yapılan iki hatayla tanışacaksınız.

## Dört adım

Bir dairenin alanını bulmak için şu dört adımı izleyin:

1. Yarıçapı bulun. Çapı biliyorsanız onu ikiye bölün.
2. Yarıçapı kendisiyle çarpın: $r \times r$.
3. Çıkan sonucu 3.14 ile çarpın.
4. Birimi yazın. Yarıçap santimetre cinsindeyse alan santimetrekare cinsindedir.

::: example ex:disc-ten (Yarıçap 10 cm)
Yarıçap 10 cm. O hâlde $r \times r = 10 \times 10 = 100$ ve $3.14 \times 100 = 314$. Alan $314\ \text{cm}^2$'dir. Bunu aklınızda tutmanız iyi olur: yarıçapı 10 cm olan bir daire, 10 cm'ye 10 cm'lik 3 karenin biraz fazlasını kaplar.
:::

::: example ex:disc-play-circle (Oyun dairesi)
Okul bahçesine dönelim. Oyun dairesinin yarıçapı 3 m. O hâlde $r \times r = 3 \times 3 = 9$ ve $3.14 \times 9 = 28.26$. Alan $28.26\ \text{m}^2$'dir. Bir kutu boya $5\ \text{m}^2$ boyar ve $28.26 \div 5 = 5.652$. Beş kutu yetmez, bu yüzden sınıfa 6 kutu boya gerekir.
:::

3.14 ile çarpmak için onu parçalayabilirsiniz: $3.14 \times 9 = 3 \times 9 + 0.14 \times 9 = 27 + 1.26 = 28.26$. Ya da $314 \times 9 = 2826$ işlemini yapıp ondalık noktayı sağdan iki basamak sola gelecek biçimde geri koyabilirsiniz (S6).

## Çaptan başlamak

Birçok nesnenin genişliği ölçülür: tabak, boru, pizza, madenî para. O zaman yarıçapı değil, çapı bilirsiniz. Önce çapı ikiye bölün.

::: example ex:disc-plate (Bir tabak)
Bir tabağın çapı 24 cm. Yarıçapı $24 \div 2 = 12$ cm'dir. O hâlde $12 \times 12 = 144$ ve $3.14 \times 144 = 452.16$. Tabağın alanı yaklaşık $452\ \text{cm}^2$'dir.
:::

::: pitfall pit:disc-diameter (Önce çapı ikiye bölün)
Eren, tabağın çapını kuralda kullanıyor: $3.14 \times 24 \times 24 = 1808.64\ \text{cm}^2$. Bu sonuç 4 kat fazladır. Kural yarıçapı ister. Bir soru size çapı verdiğinde, başlamadan önce “$r = \ldots$” yazın.
:::

::: pitfall pit:disc-times-two (r çarpı r, r çarpı 2 değildir)
Canan, yarıçapı 3 cm olan bir dairenin alanını $3.14 \times 3 \times 2 = 18.84\ \text{cm}^2$ diye buluyor. Ama $r \times 2$ çaptır ve bir uzunluktur. Kural $r \times r$ ister, yani yarıçap karesinin alanını. @fig:disc-pitfall içindeki resme bakın. Yarıçap karesi 6 değil, $1\ \text{cm}^2$'lik $3 \times 3 = 9$ kare içerir. Alan $3.14 \times 9 = 28.26\ \text{cm}^2$'dir.
:::

::: figure fig:disc-pitfall {fig=s7-disc-pitfall width=0.6}
(a) Yarıçapı 3 cm olan bir daire ve yarıçap karesi; kare, 1 santimetrekarelik 9 kareye bölünmüş. (b) Aynı daire ve çapı, $3 \times 2 = 6$ cm.
:::

Hızlı bir kontrol iki hatayı da yakalar. @prop:disc-trap uyarınca alan $2 \times r \times r$ ile $4 \times r \times r$ arasında olmalıdır. Yarıçapı 3 cm olan daire için bu 18 ile 36 arasıdır. Canan'ın bulduğu 18.84, 18'e çok yakın, bu yüzden yeniden kontrol edin. Eren'in tabak için bulduğu 1808.64 ise $4 \times 12 \times 12 = 576$'nın çok üstündedir.

## Ondalık sayılar ve başka birimler

Kural her yarıçap için, ondalık sayı olan yarıçaplar için de işe yarar.

::: example ex:disc-decimal (Yuvarlak bir halı)
Yuvarlak bir halının yarıçapı 1.5 m. O hâlde $1.5 \times 1.5 = 2.25$ ve $3.14 \times 2.25 = 7.065$. Halı, iki ondalık basamağa yuvarlanınca yaklaşık $7.07\ \text{m}^2$ kaplar.
:::

Bütün uzunlukları aynı birimde tutun. Yarıçap 50 cm ise ve alanı metrekare cinsinden istiyorsanız, önce yarıçapı 0.5 m diye yazın: $3.14 \times 0.5 \times 0.5 = 0.785\ \text{m}^2$. Santimetrekare cinsinden $3.14 \times 50 \times 50 = 7850\ \text{cm}^2$ olur. İki cevap da doğrudur, çünkü $1\ \text{m}^2 = 10\,000\ \text{cm}^2$ (Bölüm 6).

## Bir büyük pizza mı, iki küçük pizza mı?

Bir dükkân yuvarlak pizzaları iki boyda satıyor. Büyük pizzanın genişliği 30 cm, küçük pizzanınki 20 cm. İki küçük pizza, bir büyük pizzayla aynı fiyata. Hangisi size daha çok pizza verir? @fig:disc-pizzas içindeki resme bakın.

::: figure fig:disc-pizzas {fig=s7-disc-pizzas width=0.7}
(a) Çapı 30 cm olan bir pizza. (b) Çapı 20 cm olan iki pizza. Üçü de aynı ölçekle çizilmiştir.
:::

::: example ex:disc-pizza (Pizzaları karşılaştırın)
Büyük pizzanın yarıçapı 15 cm. Alanı $3.14 \times 15 \times 15 = 3.14 \times 225 = 706.5\ \text{cm}^2$'dir. Bir küçük pizzanın yarıçapı 10 cm, yani alanı $314\ \text{cm}^2$ ve ikisi birlikte $628\ \text{cm}^2$ eder. Tek büyük pizza $78.5\ \text{cm}^2$ daha fazla verir. İki küçük pizzanın kenar hamuru daha çoktur ama pizzası daha azdır.
:::

Birçok kişi 20 cm'lik iki pizzanın daha çok olduğunu düşünür, çünkü $20 + 20 = 40$, 30'dan büyüktür. Ama alanlar uzunluklar gibi toplanmaz. Kısım 5 bunun nedenini gösterir.

## Alandan yarıçapa dönmek

Bazen alanı bilirsiniz ve yarıçapı istersiniz. O zaman adımları ters sırayla yapın. $r \times r$ sonucunu bulmak için alanı 3.14'e bölün. Sonra kendisiyle çarpıldığında $r \times r$ veren sayıyı bulun.

::: example ex:disc-back (Bir gölet)
Yuvarlak bir göletin alanı $78.5\ \text{m}^2$. O hâlde $r \times r = 78.5 \div 3.14 = 25$. Kendisiyle çarpıldığında 25 olan sayı 5'tir, çünkü $5 \times 5 = 25$. Yani yarıçap 5 m, çap 10 m'dir.
:::

::: check chk:disc-formula
1. Yarıçapı 4 cm olan bir dairenin alanını bulun.
2. Çapı 2 cm olan bir madenî paranın alanını bulun.
3. Bir dairenin yarıçapı 0.1 m. Alanını metrekare ve santimetrekare cinsinden bulun.
4. Yuvarlak bir kapağın alanı $1256\ \text{cm}^2$. Yarıçapını bulun.
:::
