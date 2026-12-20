---
title: Madenî paranın hafızası yoktur
source: content/S13-data-and-chance/10-fair-games/04-fair-memory.md
source_hash: "e5c2de66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo bir madenî parayı beş kez atıyor ve beş kez tura geliyor. Bir sonraki atış için yazı bahis oynuyor, çünkü yazının sırası geldiğini düşünüyor. @sec:frq-settle içinde bu düşüncenin yanlış olduğunu deneylerden görmüştük. Şimdi bunu çarpma kuralıyla ispatlayabiliriz.

## Bir sonraki atış

::: proposition prop:fair-memory (Bir sonraki atış)
Hileli olmayan bir madenî parayı $n + 1$ kez atın ve L, $n$ sonuçtan oluşan herhangi bir liste olsun. O zaman “L, sonra tura” ve “L, sonra yazı” çıktılarının her birinin olasılığı $\tfrac{1}{2^{n + 1}}$'dir.
:::

::: proof
Çarpma kuralına göre $n + 1$ atışın $2 \times 2 \times \ldots \times 2 = 2^{n + 1}$ çıktısı vardır ve bunlar eş olasılıklıdır. $n + 1$ sonuçtan oluşan her liste bu çıktılardan tam olarak biridir. Bu yüzden “L, sonra tura” ve “L, sonra yazı” çıktılarının her birinin olasılığı $\tfrac{1}{2^{n + 1}}$'dir.
:::

Leo için $n = 5$ ve L, TTTTT listesidir. TTTTTT ve TTTTTY çıktılarının ikisinin de olasılığı $\tfrac{1}{64}$'dir. Altışar atıştan oluşan çok sayıda küme düşünün. İlk beşi tura olanlar, uzun vadede, turayla da yazıyla da aynı sıklıkta biter. Madenî para beş turayı hatırlamaz. Her atışta, öncesinde ne gelmiş olursa olsun, tura gelme olasılığı $\tfrac{1}{2}$'dir. Bu yüzden Leo'nun yazı bahsi turaya bahisten daha iyi değildir, yalnızca onun kadar iyidir. Aynısı zarlar ve çarklar için de geçerlidir.

::: example ex:fair-lists (Bir örnek: altılı iki liste)
Mai, TYYTYT listesinin karışık göründüğü için TTTTTT listesinden daha olası olduğunu düşünüyor. Oysa her liste, eş olasılıklı 64 çıktıdan biridir, bu yüzden her birinin olasılığı $\tfrac{1}{64}$'dir. Genel olarak karışık bir liste altı turadan daha olasıdır, çünkü çok sayıda karışık liste vardır ve altı turalık yalnızca bir liste vardır.
:::

::: example ex:fair-bag-memory (Örnek olmayan bir durum: bir torba hatırlar)
Bir torbada 2 kırmızı ve 2 mavi pul var. Mai pulları geri koymadan çekiyor. İki kırmızı puldan sonra bir sonraki pul kesinlikle mavidir. Burada önceki sonuçlar bir sonraki olasılığı değiştirir, çünkü torbanın içindekileri değiştirir. Bir madenî para ise her atıştan sonra aynı kalır.
:::

## Seriler

::: definition def:fair-streak (Seri) {lean="none: the school name for a maximal block of equal consecutive terms in a finite sequence"}
Bir sonuç listesinde **seri**, yan yana duran eşit sonuçlardan oluşan bir bloktur. Bloğun her iki yanında farklı bir sonuç ya da listenin sonu bulunur. Serinin uzunluğu, içindeki sonuçların sayısıdır.
:::

TTYTTTY listesinin serileri TT, Y, TTT ve Y'dir ve uzunlukları 2, 1, 3 ve 1'dir. Değişim, bir sonucun kendinden önceki sonuçtan farklı olduğu yerdir. Bu listede 3 değişim ve $3 + 1 = 4$ seri vardır.

::: proposition prop:fair-change (Her yerde bir değişim)
Hileli olmayan bir madenî paranın atışlarında yan yana iki atışın farklı olma olasılığı $\tfrac{1}{2}$'dir.
:::

::: proof
İki atışın eş olasılıklı 4 çıktısı vardır: TT, TY, YT ve YY. Atışlar TY ve YT çıktılarında farklıdır, bu yüzden olasılık $\tfrac{2}{4} = \tfrac{1}{2}$'dir.
:::

40 atışlık bir listede 39 komşu ikili vardır. @prop:fair-change uyarınca gerçek bir listede bunların yaklaşık yarısı, yani yaklaşık 20 tanesi değişimdir. Bir atış listesi uyduran kişiler sonucu çoğunlukla fazla sık değiştirir ve uzun serilerden kaçınır. @fig:fair-streaks gerçek bir listeyi ve uydurulmuş bir listeyi gösteriyor.

::: figure fig:fair-streaks {fig=s13-fair-streaks width=0.95}
Boyalı kare tura, beyaz kare yazıdır. (a) Mai'nin gerçek 40 atışı. (b) Leo'nun para kullanmadan uydurduğu 40 sonuç. Küme parantezleri her listenin en uzun serisini gösterir.
:::

::: example ex:fair-fake (Hangi liste uydurulmuş?)
@fig:fair-streaks içindeki iki listede de 21 tura ve 19 yazı var. Hangi liste uydurulmuş?

Adım 1. Değişimleri sayın. Mai'nin listesinde 20, Leo'nun listesinde 30 değişim var.

Adım 2. @prop:fair-change ile karşılaştırın. 40 atışlık gerçek bir listede yaklaşık $39 \div 2 = 19.5$ değişim vardır. Mai'nin listesi buna yakındır, Leo'nun listesi ise bunun çok üstündedir.

Adım 3. En uzun serileri bulun. Mai'nin listesinde 6 yazılık bir seri var, Leo'nun listesinde ise 2'den uzun seri yok. 40 atışlık gerçek listelerin yaklaşık 4'te 3'ünde bir seri 5 ya da daha uzundur. Bu yüzden uydurulmuş olan Leo'nun listesidir.
:::

::: pitfall pit:fair-streak-unfair (Bir seri, hileli bir para göstermez)
Beş turalık bir seriden sonra Mai, paranın hileli olması gerektiğini düşünüyor. Oysa belirli beş atışın hepsinin eşit olma olasılığı $\tfrac{2}{32} = \tfrac{1}{16}$'dir ve 40 atışlık bir listede böyle bir bloğun başlayabileceği 36 yer vardır. Hileli olmayan bir parayla uzun seriler sık görülür. Bir parayı test etmek için çok sayıda atışın bağıl sıklığını kullanın.
:::

::: check chk:fair-memory
1. Bir zar üst üste üç kez 6 geliyor. Bir sonraki atışın 6 olma olasılığını bulun.
2. Bir madenî para dört kez atılıyor. TTTT ile TYTY çıktılarından hangisi daha olasıdır?
3. YYTYYYTT listesinin serilerini yazın. Kaç değişimi var?
4. Bir madenî para 21 kez atılıyor. Yaklaşık kaç değişim beklersiniz?
:::
