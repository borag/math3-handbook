---
title: Beş harf, iki kod
source: content/P5-information-theory/05-source-coding/01-srcd-opening.md
source_hash: "7ee27cc2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a, b, c, d, e$ harflerinin olasılıkları 0.4, 0.2, 0.2, 0.1 ve 0.1'dir. Bir kod her harfe bir bit kelimesi verir ve metin, bu kelimelerin boşluksuz yazılmış listesi olur.

| Harf | Olasılık | Sabit uzunluk | A kodu | B kodu | C kodu |
| --- | --- | --- | --- | --- | --- |
| $a$ | 0.4 | 000 | 00 | 0 | 0 |
| $b$ | 0.2 | 001 | 01 | 10 | 1 |
| $c$ | 0.2 | 010 | 10 | 110 | 00 |
| $d$ | 0.1 | 011 | 110 | 1110 | 01 |
| $e$ | 0.1 | 100 | 111 | 1111 | 10 |
| ortalama uzunluk | | 3 | 2.2 | 2.2 | 1.4 |

Ortalama uzunluk, bir harf için ortalama bit sayısıdır. A kodu için $0.4 \cdot 2 + 0.2 \cdot 2 + 0.2 \cdot 2 + 0.1 \cdot 3 + 0.1 \cdot 3 = 2.2$'dir. B kodu için $0.4 \cdot 1 + 0.2 \cdot 2 + 0.2 \cdot 3 + 0.1 \cdot 4 + 0.1 \cdot 4$'tür ve bu yine 2.2'dir. Büyük sayılar yasası gereğince 1000 harflik bir metin, bu iki kodun her biriyle yaklaşık 2200 bit gerektirir. Sabit uzunlukla 3000 bit gerektirir.

C kodu, harf başına 1.4 bitle en iyisi gibi görünür. Ama okunamaz. 00 bitleri $aa$ ya da $c$ anlamına gelebilir ve metindeki hiçbir şey size hangisi olduğunu söylemez. Bir kod kelimesi nerede bittiğini de söylemelidir ve bunun maliyeti basamaklardır.

A ve B kodlarında böyle bir sorun yoktur. 0110110'ı B koduyla soldan okuyun. İlk bit olan 0, $a$'nın kod kelimesidir ve başka hiçbir kod kelimesi 0 ile başlamaz. Demek ki ilk harf $a$'dır. Sonra gelen 1 ve 11 kod kelimesi değildir, 110 ise $c$'dir. Geriye kalan yine $c$'dir. @fig:srcd-trees içindeki ağaçta kökten aşağı ineriz, her yaprakta bir harf yazar ve köke geri atlarız.

## Entropi ne diyor

Beş harfin entropisi şudur:
$$ H = 0.4 \log \tfrac1{0.4} + 2 \cdot 0.2 \log \tfrac1{0.2} + 2 \cdot 0.1 \log \tfrac1{0.1} = 2.122 . $$
Bölüm 1'de entropi, evet-hayır sorularının ortalama sayısı için bir alt sınırdı (@ex:entr-no-fewer). Bir kod kelimesinin bir biti bir sorunun cevabıdır, bu yüzden okunabilen her kod için 2.122 sınırını bekleriz. Ortalaması 1.4 olan C kodu, sınırın bu koşula ihtiyacı olduğunu gösterir.

2.122 ile 2.2 arasında bir boşluk vardır ve bu boşluk üç soruya yol açar.

1. A ve B kodlarından başka bir biçimde geri okunabilen ve daha kısa olan bir kod var mıdır? @sec:srcd-codes ve @sec:srcd-kraft, başka hiçbir biçimin yeni uzunluklar vermediğini gösterir.
2. Aynı türden, ortalaması 2.2'nin altında olan bir kod var mıdır? @sec:srcd-huffman hiç olmadığını gösterir. A ve B kodlarının ikisi de en iyidir.
3. Harf harf kodlamazsak 2.122'ye daha çok yaklaşabilir miyiz? Evet. Harf çiftleri, üçlüleri ve uzun bloklar için kodlar istediğimiz kadar yaklaşır (@cor:srcd-blocks) ve @sec:srcd-arithmetic bunu bütün blokların bir listesi olmadan yapar.

Bölüm 4 aynı türden bir soruyu başka bir kuralla cevapladı. Orada $n$ harf sabit sayıda bit alıyordu ve bütün metinlerin küçük bir kısmı kayboluyordu. Yaklaşık $nH$ bit yetiyordu. Burada hiçbir metin kaybolmaz. Bunun bedeli, saklanan metnin uzunluğunun rastgele olmasıdır.

::: check chk:srcd-opening
1. $abacad$ metnini A ve B kodlarıyla yazın. Kaç bite ihtiyacınız vardır?
2. 11101001111'i B koduyla okuyun.
3. Bir arkadaşınız, metin okunabilsin diye C kodunun her kelimesinden sonra bir virgül ekliyor. Şimdi kaç farklı işaret kullanıyor ve bir harf ortalama kaç işaret gerektirir?
:::
