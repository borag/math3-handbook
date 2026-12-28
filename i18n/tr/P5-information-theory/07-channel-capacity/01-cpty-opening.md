---
title: Kötü bir daktilo
source: content/P5-information-theory/07-channel-capacity/01-cpty-opening.md
source_hash: "bbc756e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$ tuş, $Y$ de basılan harf olsun. Okuyucu tuşu biliyorsa çıktı, olasılıkları eşit olan iki harften biridir. Demek ki tuşların her dağılımı için $H(Y \mid X) = 1$'dir ve @eq:mutu-forms gereğince
$$ I(X; Y) = H(Y) - H(Y \mid X) = H(Y) - 1 . $$ {#eq:cpty-typewriter}

Tuşları birer atlayarak, her birini $\frac1{13}$ olasılıkla alın. 26 harfin hepsi $\frac1{26}$ olasılıkla basılır. Demek ki $H(Y) = \log 26$ ve
$$ I(X; Y) = \log 26 - 1 = \log 13 = 3.70 . $$

Şimdi 26 tuşun hepsine eşit sıklıkta basın. Çıktı yine düzgün dağılır ve @eq:cpty-typewriter aynı $\log 13$ sayısını verir. İki kat tuşla gönderici makineye $\log 26 = 4.70$ bit koyar ve bir bit kaybolur.

Başka bir dağılım daha iyisini yapabilir mi? Hayır. Çıktının 26 harfi vardır, bu yüzden @thm:entr-bounds gereğince tuşların her dağılımı için $H(Y) \le \log 26$'dır. @eq:cpty-typewriter gereğince bilgi en çok $\log 13$'tür. Bu, bir vuruş için soruyu kapatır. Birçok vuruş için gönderici, harfleri birbirine bağlı olan kelimeleri bütün olarak seçebilirdi. @sec:cpty-composition bunun da yardımcı olmadığını gösterir: $n$ vuruş en çok $n \log 13$ bit taşır.

## Gürültülü bir bit

Daktilo şanslı bir durumdur, çünkü tuşlarından 13'ü hiçbir zaman birbiriyle karıştırılmaz. Çoğu kanalın böyle tuşları yoktur. Bir bit 0.1 olasılıkla yanlış ulaşsın. İki girdi için de iki çıktı mümkündür, bu yüzden hiçbir çıktı girdinin kesin bir kanıtı değildir.

Akla ilk gelen plan tekrarlamaktır. Her biti üç kez gönderin ve kararı çoğunluk versin. İki ya da üç kopya yanlışsa karar yanlıştır ve bunun olasılığı şudur:
$$ 3 \cdot 0.1^2 \cdot 0.9 + 0.1^3 = 0.028 . $$
Beş kopyayla bu 0.00856'dır. Hatalar seyrekleşir, ama bedelini zamanla öderiz. Üç kopya bir bit için kanalı üç kez, beş kopya beş kez kullanır. Hata bu yolla 0'a yakınsayacaksa kullanım başına bit sayısı da 0'a yakınsar.

Formül başka bir hikâye anlatır. Hilesiz bir girdi biti bu kanal için $I(X; Y) = 1 - h(0.1) = 0.531$ verir (@ex:mutu-noisy-bit) ve başka hiçbir girdi dağılımının daha fazlasını vermediğini göreceğiz. Bilgi bir sıvı gibi davranıyorsa, hatalar istediğimiz kadar seyrek olmak üzere, kullanım başına yaklaşık 0.531 bit ulaşmalıdır. Bu, $\frac13$'ten ya da $\frac15$'ten çok daha fazladır. Bölüm 9 bunun mümkün olduğunu, Bölüm 8 ise 0.531'in üstünde hiçbir şeyin mümkün olmadığını ispatlar. İkisi de burada incelediğimiz sayıya ihtiyaç duyar.

::: check chk:cpty-opening
1. 26 tuşlu bir daktilo, her biri $\frac13$ olasılıkla, tuşun harfini, bir sonrakini ya da ondan sonrakini basıyor. $I(X; Y)$ ne kadar büyük olabilir?
2. Okuyucunun hiçbir zaman kuşkuya düşmemesi için bu makinenin kaç tuşunu kullanabilirsiniz? Bu sayının $\log$ değerini madde 1 ile karşılaştırın.
:::
