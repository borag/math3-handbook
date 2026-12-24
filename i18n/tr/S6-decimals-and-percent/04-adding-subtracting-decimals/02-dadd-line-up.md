---
title: Noktaları alt alta getirin
source: content/S6-decimals-and-percent/04-adding-subtracting-decimals/02-dadd-line-up.md
source_hash: "fb069839"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayılarla işlem yaparken sayıları sütunlara yazarız: birler birlerin altına, onlar onların altına. Ondalık gösterimlerde de aynısını yaparız. Birler birlerin, onda birler onda birlerin, yüzde birler yüzde birlerin altına gelir. Böylece noktalar da alt alta gelir.

## Basamak tablosunu kullanın

Canan'ın ailesi markete 2.35 km, havuza 1.4 km gidiyor. Toplam kaç kilometre gidiyorlar? İki sayıyı @fig:dadd-place-chart içindeki gibi bir basamak tablosuna yazın. 2.35 sayısındaki 2 ile 1.4 sayısındaki 1 birler sütununa girer. 3 ile 4 onda birler sütununa girer. 5 yüzde birler sütununa girer. 1.4 sayısında yüzde bir yoktur, bu yüzden onun yüzde birler hücresi boştur.

::: figure fig:dadd-place-chart {fig=s6-dadd-place-chart width=0.6}
Birler, onda birler ve yüzde birler sütunlarından oluşan bir basamak tablosu. Satırlar 2.35 ve 1.4 sayılarını gösteriyor. Kalın çizginin altında 3.75 toplamı var. Her satırda birlerden sonra bir nokta duruyor.
:::

Şimdi her sütunu toplayın. Yüzde birler: 5 ile hiçbir şey toplanınca 5 olur. Onda birler: $3 + 4 = 7$. Birler: $2 + 1 = 3$. Demek ki $2.35 + 1.4 = 3.75$ km.

## Sayıları sütunlara yazın

Kâğıt üzerinde tabloyu çizmeyiz ama sütunlarını koruruz. @fig:dadd-line-up, $2.35 + 1.4$ işlemini yazmanın iki yolunu gösteriyor. (a) içinde son rakamlar alt alta gelir; Eren kurdelelerde böyle yapmıştı. (b) içinde noktalar alt alta gelir.

::: figure fig:dadd-line-up {fig=s6-dadd-line-up width=0.75}
2.35 + 1.4 işlemini sütunlara yazmanın iki yolu. (a) Son rakamlar alt alta ve toplam 2.49. Bu yanlış. (b) Noktalar alt alta, 1.4 sayısı 1.40 diye yazılmış ve toplam 3.75.
:::

\(a) içinde 1.4 sayısının 4 tane onda biri 2.35 sayısının 5 tane yüzde birinin altında, 1 birliği de 3 tane onda birinin altında durur. Bunlar farklı büyüklükte parçalardır, bu yüzden 2.49 toplamı yanlıştır. (b) içinde her rakam aynı basamaktaki bir rakamın altında durur ve 3.75 toplamı doğrudur.

::: proposition prop:dadd-line-up (Noktaları alt alta getirin)
İki ondalık gösterimi alt alta toplamak ya da çıkarmak için sayıları noktalar alt alta gelecek biçimde yazın. O zaman her sütunda tek bir basamağın rakamları bulunur ve sütunları doğal sayılardaki gibi toplarız ya da çıkarırız. Sonucun noktası da öbür noktaların altına gelir.
:::

::: proof (Neden işe yarar)
Noktalar alt alta olduğunda birler basamağı birler basamağının altındadır, çünkü birler basamağındaki rakam noktanın hemen solundaki rakamdır. Onda birler basamağındaki rakam noktanın sağındaki ilk rakamdır, bu yüzden onda birler de onda birlerin altındadır. Aynı biçimde her basamak aynı basamağın altındadır. @prop:dadd-same-place kuralına göre onda birler onda birlerle, yüzde birler yüzde birlerle toplanır. Böylece her sütun, @fig:dadd-place-chart içindeki basamak tablosunda olduğu gibi, kendi parçalarının doğru sayısını verir.
:::

## Boş basamakları sıfırla doldurun

@fig:dadd-line-up (b) içinde 1.4 sayısı 1.40 diye yazılmıştır. Bu 0, 1.4 sayısında yüzde bir olmadığını söyler. Sayıyı değiştirmez: 4 tane onda bir, 40 tane yüzde birdir, çünkü $\frac{4}{10} = \frac{40}{100}$. Bunu Bölüm 3'te görmüştünüz. Sıfır, sütunların okunmasını kolaylaştırır ve en çok çıkarmada işe yarar.

Bir doğal sayının da noktası vardır. Onu yazmayız ama birler basamağından sonra gelir. Yani 7, 7.0 ve 7.00 ile aynıdır.

::: example ex:dadd-whole-plus-decimal (Bir doğal sayı ve bir ondalık gösterim)
$7 + 0.35$ işlemini yapın. 7 sayısını, noktası 7'den sonra gelecek biçimde 7.00 diye yazın. Sonra noktaları alt alta getirin:
$$7.00 + 0.35 = 7.35.$$
7 birlik 7 birlik olarak kalır, 35 tane yüzde bir de 35 tane yüzde bir olarak kalır.
:::

::: example ex:dadd-three-numbers (Üç uzunluk)
Kim'in köpeğinin 1.2 m, 0.75 m ve 2.03 m uzunluğunda üç tasması var. Kim bunları uç uca bağlıyor. $1.20 + 0.75 + 2.03$ işlemini noktaları alt alta getirerek yazın. Yüzde birler: $0 + 5 + 3 = 8$. Onda birler: $2 + 7 + 0 = 9$. Birler: $1 + 0 + 2 = 3$. Üç tasma 3.98 m uzunluğundadır.
:::

::: pitfall pit:dadd-right-edge (Son rakamlar her zaman aynı basamakta değildir)
Doğal sayılarda son rakam her zaman birler basamağındadır, bu yüzden sağ kenarları hizalarız. Ondalık gösterimlerde son rakam bir sayıda onda bir, başka bir sayıda yüzde bir olabilir. Bu yüzden sağ kenarları hizalamayız. Noktaları hizalarız.
:::

::: check chk:dadd-line-up
1. $3.6 + 2.15$ işlemini noktaları alt alta getirerek sütunlara yazın ve toplamı bulun.
2. $5 + 1.25$ ve $0.8 + 0.08$ işlemlerini yapın.
3. Eren $4.5 + 1.25 = 1.70$ yazıyor. Hatasını bulun ve doğru toplamı bulun.
:::
