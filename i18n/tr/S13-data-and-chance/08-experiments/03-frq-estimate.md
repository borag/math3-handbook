---
title: Verilerden bir olasılığı tahmin etmek
source: content/S13-data-and-chance/08-experiments/03-frq-estimate.md
source_hash: "9ba9abd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zar için 6 gelme olasılığını, zarı atmadan önce bulabiliriz. Mai'nin raptiyesi için bulamayız: raptiyenin simetrisi yoktur ve iki çıktısı eş olasılıklı değildir. @sec:frq-settle içindeki büyük sayılar yasası başka bir yol verir. Raptiyeyi çok kez atın ve göreli sıklığı kullanın.

## Deneysel olasılık

::: definition def:frq-experimental (Deneysel olasılık) {lean="none: the school name for a relative frequency of many trials used as an estimate of a probability"}
Bir olayın çok sayıda denemedeki göreli sıklığı, olasılığının bir tahmini olarak kullanıldığında **deneysel olasılık** adını alır.
:::

@fig:frq-opening içindeki Mai'nin 100 atışından, ucu yukarı gelmesinin deneysel olasılığı $\tfrac{62}{100} = 0.62$ bulunur. Bu bir tahmindir ve daha çok deneme daha iyi bir tahmin verir. Bölüm 7'deki olasılık, yani eş olasılıklı çıktılardan saydığımız olasılık, ikisini ayırmak için bazen teorik olasılık diye adlandırılır.

Bütün sınıf yardım edebilir. Beş grup, aynı cins raptiyeyi 20'şer kez atar. @fig:frq-pins onların ucu yukarı gelmesine ait göreli sıklıklarını gösteriyor.

::: figure fig:frq-pins {fig=s13-frq-pins width=0.85}
Beş grup bir raptiyeyi 20'şer kez attı. Ucu yukarı gelmesinin göreli sıklıkları 0.7, 0.55, 0.65, 0.45 ve 0.75'tir. Koyu sütun, 100 atışın hepsini birlikte gösterir ve 0.62'dedir.
:::

::: example ex:frq-pool (Beş grubun sonuçlarını birleştirmek)
Gruplarda raptiye 14, 11, 13, 9 ve 15 kez ucu yukarı düştü. Toplam, 100 atışta $14 + 11 + 13 + 9 + 15 = 62$ kezdir. Yani birleştirilmiş göreli sıklık $\tfrac{62}{100} = 0.62$'dir. Grupların sonuçları 0.45 ile 0.75 arasında değişir ve birleştirilmiş sonuç bunların arasındadır.
:::

Birleştirilmiş sonuç her zaman grupların en küçük ve en büyük sonucu arasında kalır.

::: proposition prop:frq-pool (Birleştirilmiş göreli sıklık grupların arasındadır)
Birkaç grup aynı deneyin denemelerini yapar. $m$, A olayının gruplardaki en küçük göreli sıklığı, $M$ ise en büyük göreli sıklığı olsun. O zaman A'nın bütün denemelerdeki toplu göreli sıklığı $m$ ile $M$ arasındadır.
:::

::: proof
Bir grup $n$ deneme yapsın ve bunların $f$ tanesinde A gerçekleşsin. Bu grubun göreli sıklığı $\tfrac{f}{n}$, en az $m$'dir, yani $f \geq m \times n$. Bu eşitsizlikleri bütün gruplar üzerinden toplayın. Sol tarafta $F$ elde ederiz: bütün gruplarda A'nın gerçekleştiği denemelerin sayısı. Sağ tarafta $m \times N$ elde ederiz: burada $N$ bütün denemelerin sayısıdır. Böylece $F \geq m \times N$, yani $\tfrac{F}{N} \geq m$. Aynı biçimde, her grup için $f \leq M \times n$ eşitsizliği $\tfrac{F}{N} \leq M$ sonucunu verir.
:::

Yani sonuçları birleştirmek, grupların sonuçlarının dışında bir sonuç vermez. 100 denemeyle, 20 denemelik herhangi bir gruptan daha iyi bir tahmin elde edilir.

## Bir sayıyı öngörmek

Bir olayın $p$ olasılığını bildiğimizde ya da tahmin ettiğimizde, olayın $n$ denemede kaç kez gerçekleşeceğini öngörebiliriz. Göreli sıklık $p$'ye yakın olmalıdır, bu yüzden sıklık $p \times n$'ye yakın olmalıdır.

::: example ex:frq-predict (500 atışta kaç kez?)
Leo aynı cins raptiyeyi 500 kez atacak. Yaklaşık kaç kez ucu yukarı gelir?

Adım 1. Olasılığın en iyi tahminini alın: birleştirilmiş sonuç 0.62.

Adım 2. Deneme sayısıyla çarpın: $0.62 \times 500 = 310$.

Adım 3. Ne anlama geldiğini söyleyin: yaklaşık 310 kez. Sayı büyük olasılıkla tam 310 olmayacaktır ve 300 ya da 320 çıkması şaşırtıcı olmaz.
:::

::: example ex:frq-five-throws (Örnek olmayan bir durum: beş atış)
Mai bir şişe kapağını 5 kez atar ve 4 kez “üstü yukarı” elde eder. Üstü yukarı gelme olasılığının 0.8 olduğunu söyler. Beş deneme çok azdır: @prop:frq-jump uyarınca her yeni deneme göreli sıklığı hâlâ $\tfrac{1}{6}$'e kadar değiştirebilir. @fig:frq-pins içindeki 20 atışlık bir grup, D grubunun yaptığı gibi 0.17 kadar sapabilir. Deneysel olasılık için çok sayıda deneme gerekir.
:::

Bir deney, inandığımız bir olasılığı sınamak için de kullanılabilir. Hilesiz bir zar, atışların yaklaşık altıda birinde 6 göstermelidir. Bir zar 600 atışın 160'ında 6 gösteriyorsa 0.27 olan göreli sıklık 0.17'den çok uzaktır ve zarın hilesiz olduğundan kuşku duymaya başlarız.

::: pitfall pit:frq-groups-differ (Farklı gruplar, farklı cevaplar)
D grubu 0.45, E grubu 0.75 buldu. Leo gruplardan birinin hata yaptığını düşünüyor. Öyle değil: 20 denemelik göreli sıklıklar, Mai'nin ve Leo'nun madenî para atışı dizilerinde olduğu gibi, gruptan gruba çok değişir. Daha iyi bir tahmin için sonuçları birleştirin.
:::

::: check chk:frq-estimate
1. Bir şişe kapağı 200 atışta 132 kez üstü yukarı geliyor. Üstü yukarı gelmesinin deneysel olasılığını bulun.
2. 1\. sorudaki cevabınızı kullanın. Kapak 50 atışta yaklaşık kaç kez üstü yukarı gelir?
3. Üç grup aynı olay için 0.3, 0.42 ve 0.35 göreli sıklıklarını buluyor. Birleştirilmiş göreli sıklık 0.45 olabilir mi?
4. Olasılığını bulmak için hangisi bir deney gerektirir: hilesiz bir zarda 6, eğri bir madenî parada tura ya da 3 kırmızı ve 5 mavi pulun olduğu bir torbadan çekilen kırmızı pul?
:::
