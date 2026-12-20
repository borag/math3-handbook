---
title: Yüzler, ayrıtlar ve köşeler
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/01-nets-faces-edges-vertices.md
source_hash: "bf122f05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kutunun, bir zarın ve bir çadırın düz yüzleri vardır. Bu kısımda bu cisimlerin çizgilerine ve köşelerine verilen adları öğrenecek ve onları sayacaksınız.

## Bir cismin parçaları

@fig:nets-parts içindeki küpe bakın. Her yüz bir karedir. İki yüz bir çizgi boyunca buluşur. Bu çizgi, cismin bir **ayrıt**ıdır. Üç ayrıt küpün bir köşesinde buluşur. Ayrıtların buluştuğu bu noktaya cismin bir **köşe**si denir. (İngilizcede köşe “vertex”, birden fazla köşe “vertices” diye söylenir.)

::: figure fig:nets-parts {fig=s7-nets-parts width=0.45}
Bir yüzü boyalı, bir ayrıtı kalın çizilmiş ve bir köşesi noktayla işaretlenmiş bir küp. Kesikli çizgiler, göremediğiniz arka ayrıtlardır.
:::

Bir cismin çiziminde arkasını göremeyiz. Arkadaki ayrıtları sayabilmek için kesikli çizgilerle çizeriz.

::: example ex:nets-count-cube (Bir küpün parçalarını sayın)
Bir küpün 6 yüzü vardır: üst, alt, ön, arka, sol ve sağ. Üstte 4, altta 4 köşesi vardır, yani 8 köşesi vardır. Üst çevresinde 4, alt çevresinde 4 ve yanlardan yukarı çıkan 4 ayrıtı vardır, yani 12 ayrıtı vardır.
:::

Bir kutunun parçaları da küpünkilerle aynıdır. Yüzleri dikdörtgendir ve hepsinin kare olması gerekmez. Bir kutunun da 6 yüzü, 8 köşesi ve 12 ayrıtı vardır.

::: pitfall pit:nets-count-twice (Bir ayrıtı iki kez saymayın)
Ben, küpün ayrıtlarını yüz yüz sayıyor. Her yüzün 4 ayrıtı var ve $6 \times 4 = 24$. Ama her ayrıt iki yüzün üzerindedir, bu yüzden her ayrıtı iki kez sayıyor. Doğru sayı $24 \div 2 = 12$'dir. Ayrıtları saymak için önce üst çevreyi, sonra alt çevreyi, sonra yanlardan yukarı çıkanları sayın.
:::

## Prizmalar ve piramitler

@fig:nets-solids düz yüzlü daha fazla cisim gösteriyor. İlk ikisine bakın. Her birinin, uçlarda birer tane olmak üzere, aynı çokgen olan iki yüzü vardır. Öbür yüzler bu iki ucu birleştiren dikdörtgenlerdir. Böyle bir cisim bir **prizma**dır. Bir kutu, uçlarında dikdörtgenler olan bir prizmadır. Bir çadır ve her ucunda bir üçgen olan bir çikolata kalıbı üçgen prizmadır.

Şimdi son ikisine bakın. Her birinin altta bir yüzü vardır ve diğer bütün yüzleri üstte tek bir köşede buluşan üçgenlerdir. Böyle bir cisim bir **piramit**tir. Mısır'daki piramitlerin tabanı karedir, bu yüzden her biri bir kare piramittir.

::: figure fig:nets-solids {fig=s7-nets-solids width=1}
Düz yüzlü dört cisim. (a) Bir üçgen prizma. (b) Her ucunda bir altıgen bulunan bir altıgen prizma. (c) Bir kare piramit. (d) Bir üçgen piramit.
:::

Bir prizmanın ya da piramidin adını ucunun ya da tabanının biçiminden alırız: üçgen prizma, altıgen prizma, kare piramit. Silindir bir prizma değildir ve koni bir piramit değildir, çünkü bunların eğri bir yüzeyi vardır.

## Bir sayım tablosu

@fig:nets-solids içindeki cisimlerin yüzlerini, köşelerini ve ayrıtlarını sayın. Kesikli ayrıtları da kullanın. Tablo sayıları veriyor.

| Cisim | Yüz | Köşe | Ayrıt |
| --- | --- | --- | --- |
| küp | 6 | 8 | 12 |
| üçgen prizma | 5 | 6 | 9 |
| altıgen prizma | 8 | 12 | 18 |
| kare piramit | 5 | 5 | 8 |
| üçgen piramit | 4 | 4 | 6 |

Bir prizma için hızlı bir sayma yolu vardır. Prizmanın ucu $n$ kenarlı bir çokgen olsun.

::: proposition prop:nets-prism (Bir prizmanın parçaları)
Uçları $n$ kenarlı olan bir prizmanın $n + 2$ yüzü, $2 \times n$ köşesi ve $3 \times n$ ayrıtı vardır.
:::

::: proof (Neden işe yarar)
Uçtaki her kenar için bir dikdörtgen vardır, yani $n$ dikdörtgen vardır. İki uçla birlikte $n + 2$ yüz olur. Her ucun $n$ köşesi vardır ve prizmanın başka köşesi yoktur, bu yüzden $2 \times n$ köşesi vardır. Her ucun $n$ ayrıtı vardır. Ön ucun her köşesinden onun arkasındaki köşeye giden bir ayrıt da vardır, yani $n$ ayrıt daha. Bu, $n + n + n = 3 \times n$ ayrıt eder.
:::

Altıgen prizma için $n = 6$'dır. Tablodaki gibi $6 + 2 = 8$ yüzü, 12 köşesi ve 18 ayrıtı vardır. Aynı biçimde, tabanı $n$ kenarlı olan bir piramidin $n + 1$ yüzü, $n + 1$ köşesi ve $2 \times n$ ayrıtı vardır. İspatı alıştırmalardadır.

## Aranacak bir örüntü

Tablonun bir satırındaki yüz sayısını alın. Köşe sayısını ekleyin ve ayrıt sayısını çıkarın. Küp için $6 + 8 - 12 = 2$. Kare piramit için $5 + 5 - 8 = 2$. Öbür satırları deneyin. Her seferinde 2 elde edersiniz.

Bu, düz yüzlü ve deliği olmayan her cisim için doğrudur. Matematikçi Leonhard Euler bunu 1750'de yazdı ve buna Euler formülü denir [@richeson2008]. Bu kitapta onu ispatlamıyoruz ama bir sayımı kontrol etmek için kullanabilirsiniz. Bir cismin parçalarını sayarsanız ve cevap 2 değilse yeniden sayın.

::: check chk:nets-parts
1. Bir üçgen prizmanın kaç yüzü, köşesi ve ayrıtı vardır? Cevabınızı Euler formülüyle kontrol edin.
2. Bir prizmanın uçları 5 kenarlıdır. Kaç yüzü, köşesi ve ayrıtı vardır?
3. Bir piramidin tabanı 8 kenarlıdır. Kaç yüzü vardır?
4. Kim, bir kutunun 6 yüzü, 8 köşesi ve 14 ayrıtı olduğunu söylüyor. Euler formülünü kullanarak onun yanıldığını gösterin.
:::
