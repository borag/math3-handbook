---
title: Öğrenen bir kod
source: content/P5-information-theory/06-universal-coding/01-lziv-opening.md
source_hash: "871c9c14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir dosyanın $n = 1000$ biti vardır ve bunların 100 tanesi 1'dir. Bitler bir madenî paranın atışlarıdır, ama paranın 1 gösterme olasılığını bize kimse söylemiyor. Dosyayı saklamak için kaç bite ihtiyacımız vardır?

Olasılığın 0.1 olduğunu bilseydik @thm:srcd-arithmetic teoremindeki aritmetik kod yeterdi. 100 bir içeren her kelimenin olasılığı $0.1^{100} \cdot 0.9^{900} = 2^{-1000 \, h(0.1)}$'dir ve $1000 \, h(0.1) = 469.0$ bittir. Ölçütümüz budur. Olasılığı bilmiyoruz, bu yüzden başka bir yola ihtiyacımız vardır. İşte iki yol.

## Önce saymak

Bütün dosyayı bir kez okur ve birleri sayarız. Sonra sayımı göndeririz ve ardından, bu sayıma sahip kelimelerden hangisinin dosyamız olduğunu söyleriz.

- $k$ sayımı $0, 1, \ldots, 1000$ olmak üzere 1001 sayıdan biridir. Bu $\lceil \log 1001 \rceil = 10$ bit gerektirir.
- 100 bir içeren $\binom{1000}{100}$ kelime vardır. Bunları bir listeye koyar ve listedeki yeri göndeririz. Bu $\big\lceil \log \binom{1000}{100} \big\rceil = \lceil 464.42 \rceil = 465$ bit gerektirir.

Toplam 475 bittir. Okuyucu $n$'yi bilir. 10 bit okur, $k = 100$'ü bulur ve o zaman ikinci parçanın ne kadar uzun olduğunu bilir.

## Yolda öğrenmek

Birinci yöntemin, başlayabilmesi için bütün dosyaya ihtiyacı vardır. Bir telefon hattının ucundaki bir kodlayıcı bekleyemez. Sonraki bitin olasılığını, daha önce gördüğü bitlerden tahmin edebilir. Şimdiye kadar $a$ sıfır ve $b$ bir gelmiş olsun. İlk fikir, birlerin $\frac{b}{a + b}$ payıdır. Ama bu başta hiçbir şey söylemez ve 000 bitlerinden sonra 1'e 0 olasılığını verir. O zaman bir 1 gelirse metne hiçbir kod kelimesi ait olmaz. Bu yüzden her sayıma bir yarım ekleriz: sonraki bit
$$ \frac{b + \frac12}{a + b + 1} , $$ {#eq:lziv-first-rule}
olasılıkla 1, $\frac{a + \frac12}{a + b + 1}$ olasılıkla 0'dır. İlk bit $\frac12, \frac12$ olasılıklarını alır. 000 bitlerinden sonra 1'in olasılığı $\frac{1/2}{4} = \frac18$'dir. @fig:lziv-opening bu tahmini bir metin boyunca gösteriyor.

Okuyucunun sayımları bizden alması gerekmez. Sonraki biti okurken ondan önceki bütün bitler zaten elindedir. Demek ki aynı iki olasılığı hesaplar ve aritmetik kodlayıcıyı izleyebilir.

::: example ex:lziv-four-bits (Dört bit)
0010 metni $\frac12$, $\frac{3/2}{2} = \frac34$, $\frac{1/2}{3} = \frac16$ ve $\frac{5/2}{4} = \frac58$ olasılıklarını alır. Çarpım $\frac12 \cdot \frac34 \cdot \frac16 \cdot \frac58 = \frac5{128}$'dir. 1000 metni de $\frac12 \cdot \frac14 \cdot \frac12 \cdot \frac58 = \frac5{128}$ alır. Yoldaki olasılıklar farklı, çarpım aynıdır.
:::

Demek ki bitlerin sırası önemli değildir ve @sec:lziv-kt bunu ispatlar. Dosyamız için 1000 olasılığın çarpımı, bitlerin sırası ne olursa olsun, $2^{-474.31}$'dir. Aritmetik kod bunu $\lceil 474.31 \rceil + 1 = 476$ bitlik bir kod kelimesine dönüştürür.

## Bedel

Yuvarlamadan önce iki yöntem de 469.0 ölçütünden 5 ile 6 bit arasında fazla öder ve yuvarlama 2 bitten az ekler. Tablo bunu, birlerin oranı hep onda bir olmak üzere başka uzunluklar için tekrarlar. Sayılar yuvarlamadan önceki logaritmalardır: birinci yöntem için $\log (n + 1) + \log \binom nk$, ikincisi için 1 bölü çarpımın logaritması.

| $n$ | Bilinen olasılık | Önce saymak | Yolda öğrenmek | Fazladan bit | $\frac12 \log n$ |
| --- | --- | --- | --- | --- | --- |
| 100 | 46.90 | 50.64 | 50.56 | 3.66 | 3.32 |
| 1000 | 469.00 | 474.39 | 474.31 | 5.31 | 4.98 |
| 10 000 | 4689.96 | 4697.01 | 4696.93 | 6.97 | 6.64 |
| 100 000 | 46 899.56 | 46 908.28 | 46 908.19 | 8.63 | 8.30 |

Metin on kat uzarsa fazladan maliyet 1.66 bit artar ve bu $\frac12 \log 10$'dur. Olasılığı bilmemenin bedeli yaklaşık $\frac12 \log n$ bittir. Harf başına bu, 0'a yakınsayan $\frac{\log n}{2n}$'dir. @sec:lziv-kt ikinci yöntemin hiçbir zaman bundan çok fazlasını ödemediğini, @sec:lziv-price ise hiçbir yöntemin çok daha azını ödemediğini gösterir.

Bir bilinmeyen sayı kolaydı. Gerçek bir metnin harfleri önlerindeki harflere bağlıdır ve bunun ne kadar geriye gittiğini bilmeyiz. @sec:lziv-parsing kısmından başlayarak bunu sormayan kodları inceliyoruz.

::: check chk:lziv-opening
1. 0100 metni için çarpımı hesaplayın ve @ex:lziv-four-bits ile karşılaştırın.
2. Bir dosyada 1000 sıfır vardır. Birinci yöntem kaç bit gerektirir?
3. Kodlayıcı tahmini için neden yalnızca şimdiki bitten önceki bitleri kullanmalıdır?
:::
