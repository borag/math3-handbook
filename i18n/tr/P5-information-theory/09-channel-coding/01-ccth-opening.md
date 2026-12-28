---
title: Üç tekrar israftır
source: content/P5-information-theory/09-channel-coding/01-ccth-opening.md
source_hash: "954a9996"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir radyo bağlantısı her biti 0.1 olasılıkla ters çevirir ve her ters çevirme ötekilerden bağımsızdır. 5000 bitlik bir sayfa göndermek istiyorsunuz. Koruma olmadan yaklaşık 500 bit yanlış ulaşır. Ne yapabilirsiniz?

İlk fikir her şeyi birkaç kez söylemektir. Her biti üç kez gönderin ve alınan üç bitin çoğunluğu karar versin.

::: example ex:ccth-repetition (Bir daha söylemek)
$n$ tek sayı olmak üzere $n$ kez gönderilen bir bit, kopyalarının yarısından çoğu ters çevrilirse yanlış ulaşır. $n = 3$ için bunun olasılığı $3 \cdot 0.1^2 \cdot 0.9 + 0.1^3 = 0.028$'dir. Bir binom dağılımının aynı türden toplamı öteki satırları verir. Bir sayfa, 5000 bitinden en az biri yanlışsa yanlıştır.

| kopya sayısı $n$ | oran $\frac1n$ | yanlış bit | yanlış sayfa | bir sayfa için kullanım |
| --- | --- | --- | --- | --- |
| 1 | 1 | 0.1 | 1.000 | 5000 |
| 3 | 0.333 | 0.028 | 1.000 | 15 000 |
| 5 | 0.2 | 0.00856 | 1.000 | 25 000 |
| 11 | 0.0909 | 0.000296 | 0.772 | 55 000 |
| 19 | 0.0526 | 0.00000393 | 0.0195 | 95 000 |

Sayfanın 0.98 olasılıkla doğru olması için on dokuz kopya gerekir. O zaman bağlantı, korumasız durumdakinin 19 katı süre çalışır.
:::

Tablo bir ödünleşme gösteriyor. @thm:hoeffding gereğince kopya sayısı büyüdükçe hata 0'a yakınsar. Ama $\frac1n$ oranı da 0'a yakınsar. Sabit bir $n$ için bir bitin hatası en az $0.1^n > 0$'dır; bu, bütün kopyaların ters çevrilmesi olasılığıdır. Demek ki tekrarlarla çok küçük bir hatanın bedeli çok küçük bir orandır ve tablodaki hiçbir şey daha iyi bir ödünleşmenin var olduğunu düşündürmez.

Shannon'ın teoremi daha iyi bir ödünleşmenin var olduğunu söyler. Bu kanalın kapasitesi kullanım başına $1 - h(0.1) = 0.531$ bittir. Teorem, 0.531'in altındaki her oranın, ne kadar küçük olursa olsun her hata için yeterli olduğunu vaat eder. 0.5 oranını alın. O zaman 10 000 kullanım bütün sayfayı taşır. @sec:ccth-one-shot kısmı, bu büyüklükteki bir kodun sayfayı en çok 0.00066 olasılıkla kaybettiğini gösterir. On dokuz kopya 95 000 kullanım gerektirir ve sayfanın yanlış olması olasılığı bunun yaklaşık 30 katıdır.

@fig:ccth-repetition iki dünyayı karşılaştırıyor. Tekrar, noktalar boyunca köşeye doğru ilerler. Teorem ise kapasitenin solundaki bütün bandı, 0 hatasına kadar açar.

## Kazanç nereden gelir

Bir tekrar kodu her biti tek başına korur. Daha iyi bir kod birçok biti birlikte korur. $n$ bitlik kelimelere bakın. Büyük sayılar yasası, gürültünün bunların yaklaşık $0.1 n$ tanesini ters çevirdiğini söyler; bu yüzden yaklaşık $2^{n h(0.1)}$ ters çevirme örüntüsünün gerçek bir şansı vardır. Her kod kelimesinin çevresinde yaklaşık $2^{n h(0.1)}$ çıktı kelimesinden oluşan bir bulut vardır ve toplam $2^n$ çıktı kelimesi vardır. Demek ki en çok yaklaşık $2^{n (1 - h(0.1))}$ bulut örtüşmeden sığar.

Bu sayım, Bölüm 8'deki karşıtın fikridir. $2^{nC}$'den çok mesajın işe yarayamayacağını söyler. $R < C$ olan $2^{nR}$ mesajın işe yaradığını söylemez, çünkü bulutları yerleştirmemiz gerekir. Shannon'ın cevabı kısadır: onları herhangi bir yere koyun. Kod kelimelerini para atışlarıyla seçin. O zaman bulutlar o kadar az örtüşür ki bütün bu kodların ortalama hatası küçük olur. Demek ki en az bir kod iyidir.

Bunun bir bedeli vardır. İspat iyi bir kodu adıyla söylemez ve çıktıyı bütün kod kelimeleriyle karşılaştıran bir çözücünün işi çok fazladır. @sec:ccth-one-shot ve @sec:ccth-exponent kelimelerin ne kadar uzun olması gerektiğini ölçer. @sec:ccth-linear ve @sec:ccth-polar kodları basitleştirir ve sonunda silinti kanalı için bir bilgisayarın çalıştırabileceği kodlar kurarız.

::: check chk:ccth-opening
1. Bir bit, gürültüsü 0.2 olan ikili simetrik kanaldan üç kez geçiyor. Çoğunluğun hatası nedir?
2. Bir bit, kayıp olasılığı $\alpha$ olan silinti kanalından $n$ kez geçiyor. Alıcı biti ne zaman söyleyemez? $\alpha = 0.1$ ve $n = 3$ için hatayı tablodaki sayıyla karşılaştırın.
3. Bir bit, sayfadaki kanaldan iki kez gönderiliyor ve iki farklı çıktı için alıcı hilesiz bir para atıyor. Hatanın yine 0.1 olduğunu gösterin.
:::
