---
title: Simülasyon
source: content/S13-data-and-chance/08-experiments/04-frq-simulation.md
source_hash: "24a4921c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo bir penaltıyı 0.7 olasılıkla gole çeviriyor. Bir oyundaki üç penaltının üçünü de ne sıklıkla gole çevirir? Bunu öğrenmek için binlerce penaltı atamaz. Ama bir zar, bir çark ya da rastgele rakamlardan oluşan bir liste deneyi onun yerine, çok daha hızlı yapabilir.

## Rakamlarla ve zarlarla deneyler

::: definition def:frq-simulation (Simülasyon) {lean="none: the school name for a model experiment with dice or random digits that has the same probabilities as the real experiment"}
Bir deneyin **simülasyon**u, birinci deneyle aynı olasılıklara sahip, zarlarla, madenî paralarla, çarklarla ya da rastgele rakamlarla yapılan ikinci bir deneydir. Simülasyonun çok sayıda denemesini yaparız ve bu denemelerin göreli sıklıklarını birinci deneyin deneysel olasılıkları olarak kullanırız.
:::

Rastgele rakamlar, 0 ile 9 arasındaki rakamlardır. Her biri eş olasılıklıdır ve birbirinden bağımsız seçilir. Bir bilgisayar ya da hesap makinesi bunları üretebilir. 10 eşit parçalı bir çark da üretebilir.

::: proposition prop:frq-digits (Bir olasılık için rakamlar)
On rakamdan $k$ tanesini seçin. O zaman bir rastgele rakamın seçilenlerden biri olma olasılığı $\tfrac{k}{10}$'dur. Aynı biçimde, 00'dan 99'a kadar yüz rakam ikilisinden $k$ tanesi $\tfrac{k}{100}$ olasılıkla gelir.
:::

::: proof
Bir rastgele rakamın eş olasılıklı on çıktısı vardır: 0, 1, ..., 9. “Seçilen $k$ rakamdan biri” olayı bunlardan $k$ tanesini içerir, bu yüzden olasılığı @sec:prb-ratio içindeki tanıma göre $\tfrac{k}{10}$'dur. Bir rastgele rakam ikilisinin eş olasılıklı yüz çıktısı vardır: 00, 01, ..., 99. Aynı akıl yürütme $\tfrac{k}{100}$ sonucunu verir.
:::

Böylece 0'dan 6'ya kadar olan rakamlar, yani on rakamdan yedisi, 0.7 olasılıklı bir gol verir. @fig:frq-sim, Leo'nun üç penaltısının 20 denemesini gösteriyor.

::: figure fig:frq-sim {fig=s13-frq-sim width=0.95}
Her biri üç penaltılık bir oyun için olan, üç rastgele rakamdan oluşan yirmi blok. 0'dan 6'ya kadar rakamlar golü, 7'den 9'a kadar rakamlar kaçırmayı gösterir. Boyalı yedi blokta üç gol vardır.
:::

::: example ex:frq-penalties (Üst üste üç gol)
Leo'nun üç penaltının üçünü de gole çevirme olasılığını tahmin edin.

Adım 1. Bir model seçin: her penaltı için bir rastgele rakam alın, 0'dan 6'ya kadar olanlar gol, 7'den 9'a kadar olanlar kaçırma olsun. @prop:frq-digits uyarınca bir golün olasılığı 0.7'dir.

Adım 2. Bir deneme seçin: üç rakamlık bir blok bir oyundur.

Adım 3. Denemeleri yapın. @fig:frq-sim içinde 20 blok var. Bir blokta 7, 8 ya da 9 yoksa üç gol vardır. Bunlar 420, 135, 062, 644, 032, 535 ve 363'tür: yedi blok.

Adım 4. Deneysel olasılık $\tfrac{7}{20} = 0.35$'tir. Bölüm 9 çıktıları sayar ve tam değeri 0.343 bulur.
:::

Bir zar eş olasılıklı altı çıktı verir, bu yüzden altıda birlerle ifade edilen olasılıkları simüle edebilir. Sıradaki örnek, bir simülasyonun ne kadar beklememiz gerektiği sorularını da cevaplayabileceğini gösterir.

::: example ex:frq-cards (Üç kart toplamak)
Her mısır gevreği kutusunda A, B ve C kartlarından biri bulunuyor ve her biri eş olasılıklı. Mai'nin üç kartı da toplaması için kaç kutu alması gerekir?

Adım 1. Model: her kutu için bir zar atın. 1 ve 2 yüzleri A kartını, 3 ve 4 yüzleri B kartını, 5 ve 6 yüzleri C kartını verir.

Adım 2. Deneme: üç kart da görünene kadar zar atın ve atışları sayın.

Adım 3. Mai beş deneme yapıyor. 1, 4, 2, 6 atışları 4 kutu, 3, 3, 5, 4, 1 atışları 5 kutu sürer. Sonra 6, 2, 3 atışları 3 kutu, 2, 1, 2, 5, 6, 4 atışları 6 kutu, 4, 5, 3, 3, 1 atışları 5 kutu sürer.

Adım 4. Beş sonucun aritmetik ortalaması $\tfrac{4 + 5 + 3 + 6 + 5}{5} = \tfrac{23}{5} = 4.6$ kutudur. Deneme sayısı arttıkça aritmetik ortalama bir değere oturur. Sonraki bir cilt, bu değerin 5.5 kutu civarında oturduğunu gösterir.
:::

::: example ex:frq-coin-model (Örnek olmayan bir durum: penaltılar için madenî para)
Mai, Leo'nun penaltılarını bir madenî parayla simüle etmek istiyor: tura gol, yazı kaçırma olsun. Bu, Leo'nun penaltılarının simülasyonu değildir, çünkü turanın olasılığı 0.5, golün olasılığı ise 0.7'dir. Model, gerçek deneyle aynı olasılıklara sahip olmalıdır.
:::

::: pitfall pit:frq-few-trials (Yirmi deneme bir başlangıçtır, bir cevap değil)
Yirmi blok 0.343'e yakın bir değer olan 0.35'i verdi. 20 blok daha alınsaydı sonuç 0.2 ya da 0.5 olabilirdi. Simülasyon ucuzdur, bu yüzden çok sayıda deneme yapın ya da @sec:frq-estimate içindeki gibi bütün sınıfın denemelerini birleştirin.
:::

::: check chk:frq-simulation
1. Olasılığı 0.4 olan bir olayı hangi rakamlar simüle edebilir?
2. Bir zar, kırmızı gelme olasılığı $\tfrac{1}{3}$ olan bir çarkı nasıl simüle edebilir?
3. Rakam ikilileri, olasılığı 0.35 olan bir olayı nasıl simüle edebilir?
4. @fig:frq-sim içinde kaç blokta Leo üç penaltıyı da kaçırdı? Bu olayın deneysel olasılığı nedir?
:::
