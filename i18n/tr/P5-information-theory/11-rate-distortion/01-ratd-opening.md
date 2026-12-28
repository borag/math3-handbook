---
title: Her bit için yarım bit
source: content/P5-information-theory/11-rate-distortion/01-ratd-opening.md
source_hash: "e6fc0ae3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz bir parayı 1000 kez atıyor ve sonuçları saklamak istiyorsunuz. Ama yalnızca 500 bitlik yeriniz var. Bölüm 1, her şeyi saklayamayacağınızı söyler, çünkü entropi 1000 bittir. Bu yüzden hataları kabul ediyor ve onların olabildiğince az olmasını istiyorsunuz.

İlk fikir, ilk 500 sonucu saklamak ve ötekileri tahmin etmektir. Her tahmin $\frac12$ olasılıkla yanlıştır. Bu, ortalama 250 hata, yani 0.25'lik bir pay demektir.

Daha iyisini yapabilir miyiz? Daha küçük bir duruma, üç sonuç için saklanan bir bite bakalım.

::: example ex:ratd-three-bits (Bir bitte üç atış)
Üç bitin ilkini saklar ve öteki ikisini tahmin edersek ortalama 1 hata yaparız. Şimdi üç bitin *çoğunluğunu* saklayın ve onun üç kopyasını geri verin. 000 ve 111 kelimeleri hatasız geri gelir. Öteki altı kelimenin her birinde, çoğunluktan farklı bir bit vardır. Demek ki ortalama hata sayısı $\frac68 = 0.75$'tir, yani pay 0.25'tir.

İki durumda da oran $\frac13$'tür ve hataların payı 0.333'ten 0.25'e düşer.
:::

Çoğunluk, saklanan biti daha iyi kullanır. Birinci plan bir yer hakkında gerçeğin tamamını söyler, ötekiler hakkında hiçbir şey söylemez. İkinci plan hataları bütün yerlere yayar. Bedel olarak her bit hakkında küçük bir yalan söyler ve hiçbir yer salt bir tahmin değildir.

1000 bit için aynı fikir çok daha ileri gider. Bir tabloyu, hepsi para atışlarıyla seçilen 1000 bitlik $2^{500}$ kelimeyle doldurun. Bir kelimeyi saklamak için tablodaki en yakın kelimeyi arayın ve onun numarasını tutun. Bu numara 500 bittir. En yakın kelimeye olan uzaklık, hataların sayısıdır.

::: proposition prop:ratd-random-table (Rastgele bir tablonun hatası) {lean="none: not in Mathlib"}
Bütün bitler bağımsız olmak üzere, $n$ hilesiz bitlik $M$ kelime çekin. $V_t = 2^{-n} \sum_{k=0}^t \binom nk$, rastgele bir kelimenin verilen bir kelimeden $t$ ya da daha az yerde farklı olma olasılığı olsun. Her $x^n$ kelimesi için, tablonun en yakın kelimesine olan ortalama uzaklık şudur:
$$ \sum_{t=0}^{n-1} (1 - V_t)^M . $$ {#eq:ratd-random-table}
:::

::: proof
$N$ en küçük uzaklık olsun. Değerleri $\{0, \ldots, n\}$ içindedir, demek ki $\mathbb{E} N = \sum_{t=0}^{n-1} \mathbb{P}(N > t)$'dir. $N > t$ olayı, $M$ bağımsız kelimenin her birinin $x^n$'ye uzaklığının $t$'den büyük olduğunu söyler. Bunun olasılığı $(1 - V_t)^M$'dir.
:::

Program toplamı $M = 2^{n/2}$ için, yani her bit için yarım bitle hesaplar.

| $n$ | 10 | 20 | 100 | 1000 | 10 000 |
| --- | --- | --- | --- | --- | --- |
| ortalama hata | 1.84 | 3.06 | 12.19 | 111.72 | 1102.5 |
| pay | 0.1845 | 0.1531 | 0.1219 | 0.1117 | 0.1103 |

Demek ki 1000 sonuç için 500 bit, ortalama 250 değil 112 hatayla yeterlidir. Tablonun seçimi üzerinde hiç düşünmedik. Daha iyi bir tablo daha az hata yapabilir. Ne kadar daha az? Cevap bu bölümün sonuçlarından biridir: hiçbir yöntem ortalama 110.02'den az hata yapmaz. $D = 0.11003$ payı şu denklemin çözümüdür:
$$ 1 - h(D) = \frac12 , $$ {#eq:ratd-half}
burada $h$ ikili entropidir. Herhangi bir uzunluktaki kelimeler için pay bu sayının altına düşemez ve uzun kelimeler için ona istediğimiz kadar yaklaşırız.

Bölüm 9'daki gibi bir bedel vardır. Hiç kimse $2^{500}$ satırlı bir tabloyu tarayamaz. Teorem bize neyin mümkün olduğunu söyler. Bunu nasıl hızlı yapacağımızı söylemez.

## Bir teori için ihtiyacımız olanlar

Örneğin üç parçası vardır ve bunların her biri değişebilir.

- *Kaynak.* Atışlar bağımsızdır. Başka kaynakların başka dağılımları vardır; örneğin olasılığı 0.2 olan bir para ya da normal bir değişken.
- *Hasarın ölçüsü.* Yanlış bitleri saydık. Bir sıcaklık için farkın karesi daha doğaldır, boşluklu bir kelime için ise eksik bir harf yanlış bir harften daha az zarar verir.
- *Cevaplar.* Çözücü, “bilinmiyor” gibi, kaynakta bulunmayan harfler kullanabilir.

@sec:ratd-function bunların hepsi için $R(D)$ fonksiyonunu tanımlar. @sec:ratd-converse hiçbir kodun oranının onun altına inemediğini, @sec:ratd-coding ise kodların ona ulaştığını gösterir.

::: check chk:ratd-opening
1. Beş hilesiz bit için bir bitiniz var ve çoğunluğu saklıyorsunuz. Hataların ortalama payı nedir? Bunu ilk biti saklayan planla karşılaştırın.
2. Bir para 0.1 olasılıkla tura geliyor. Hiçbir şey saklamıyorsunuz. En iyi durumda hataların payı ne olur?
3. @eq:ratd-random-table toplamını $n = 2$ ve $M = 2$ için hesaplayın.
:::
