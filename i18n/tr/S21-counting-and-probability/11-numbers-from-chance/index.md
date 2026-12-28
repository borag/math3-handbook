---
title: "Rastgele değişkenler ve beklenen değer"
source: content/S21-counting-and-probability/11-numbers-from-chance/index.md
source_hash: "163d0e88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

30 öğrencilik bir sınıf bir oyun oynuyor. Her öğrenci adını bir karta yazıyor. Öğretmen 30 kartı karıştırıyor ve her öğrenciye bir kart veriyor. Kaç öğrenci kendi kartını alır? Cevap, her dağıtımda değişir. Bazen kimse kendi kartını almaz, bazen bir öğrenci alır, çok seyrek olarak da beş öğrenci alır. Peki ortalama olarak kaç öğrenci kendi kartını alır? Cevap tam olarak 1'dir ve 5 öğrencilik ya da 500 öğrencilik bir sınıf için de 1'dir.

::: figure fig:rvr-opening {fig=s21-rvr-opening width=0.85}
30 öğrenciden tam olarak $k$ tanesinin kendi kartını alma olasılığı, $k = 0$'dan 6'ya kadar. $k = 0$ ve $k = 1$ için sütunların ikisi de yaklaşık 0.368'dir. Öğrenci sayısının bu olasılıklarla ağırlıklandırılmış ortalaması tam olarak 1'dir.
:::

@fig:rvr-opening her öğrenci sayısı için olasılıkları gösterir. Bunları bulmak için Bölüm 6'daki düzensiz sıralamalar ve uzun bir toplam gerekir. Ortalamayı bulmak için ise yalnızca kısa bir akıl yürütme yeter ve bu bölüm onu @sec:rvr-linearity kısmında verir. Kendi kartını alan öğrenci sayısı, rastlantıdan gelen bir sayıdır. Böyle bir sayıya rastgele değişken deriz. S13'te bir oyunun ortalama kazancı olarak tanıştığınız beklenen değer, rastgele değişkenin değerlerinin ortalamada nerede toplandığını söyler. Standart sapması ise değerlerin ne kadar yayıldığını söyler.

::: note {for=teachers}
@sec:rvr-numbers, rastgele değişkeni sonlu bir örnek uzayın her çıktısına bir sayı veren bir kural olarak tanımlar. Öğrenciler çoğu zaman rastgele değişkenin değişen bir sayı olduğunu düşünür; kuralın sabit olduğunu, yalnızca çıktının rastlantısal olduğunu vurgulayın. @sec:rvr-distribution, $P(X = x)$ olasılıklarını $X$'in dağılımında toplar. @sec:rvr-expected, S13'teki beklenen değeri hatırlatır ve iki yolla hesaplar: değerler üzerinden ve çıktılar üzerinden. @sec:rvr-linearity, toplamın beklenen değerinin, hiçbir koşul olmadan, beklenen değerlerin toplamı olduğunu ispatlar ve dağılımı bilmeden ortalama bulmak için gösterge değişkenlerini kullanır. @sec:rvr-spread, yayılımı varyans ve standart sapma ile ölçer. Bölüm 12, binom dağılımı için bu beş kısmın hepsini kullanır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. rastgele değişkeni her çıktıya bir sayı veren bir kural olarak anlatmak ve $X = 2$ ya da $X \ge 2$ gibi olayları çıktı kümeleri olarak yazmak;
2. bir rastgele değişkenin dağılım tablosunu yapmak ve olasılıklarının toplamının 1 olduğunu kontrol etmek;
3. $E(X)$ beklenen değerini dağılımdan ya da çıktılardan bulmak ve $E(aX + b) = aE(X) + b$ eşitliğini kullanmak;
4. dağılımı bilmeden ortalama bulmak için beklenen değerin doğrusallığını ve gösterge değişkenlerini kullanmak;
5. bir rastgele değişkenin varyansını ve standart sapmasını bulmak ve iki rastgele değişkenin yayılımını karşılaştırmak için bunları kullanmak.

## Başlamadan önce

S13, Bölüm 10'dan bir oyunun [[expected-value]] kavramını bilmeniz gerekir. Bölüm 7'den [[sample-space-school|örnek uzay]], [[event-school|olaylar]] ve @sec:eql-model kısmındaki olasılık modelleri gerekir. Bölüm 6'dan bir örnek için [[derangement-school|düzensiz sıralamalar]], Bölüm 9'dan @sec:rvr-spread kısmındaki bir kural için [[independent-events-school|bağımsız olaylar]] gerekir.
