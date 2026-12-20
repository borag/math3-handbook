---
title: "Örneklemler değişir: örnekleme dağılımları"
source: content/S22-statistics/08-sampling-distributions/index.md
source_hash: "3ad8d670"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyük bir okulda öğrencilerin %40'ı okula yürüyerek gidiyor. Bir sınıftaki otuz öğrenci bu sayıyı bilmiyor. Her biri okuldan rastgele 25 öğrencilik bir örneklem seçip örneklemdeki yürüyerek gidenlerin oranını buluyor. @fig:sdi-opening, bu sınıfın bir simülasyonundan çıkan 30 sonucu gösteriyor.

::: figure fig:sdi-opening {fig=s22-sdi-opening width=1}
Her biri 25 öğrencilik rastgele bir örneklemden elde edilen otuz örneklem oranı. Kesikli çizgi, bütün okulun oranı olan 0.4'tür.
:::

Otuz örneklemden yalnızca altısı tam olarak 0.40 veriyor. Diğerleri 0.20 ile 0.56 arasında sayılar veriyor. Hiçbir öğrenci yanlış bir şey yapmadı: rastgele bir örneklem şansın sonucudur, bu yüzden verdiği sayı da şansın sonucudur. Ama sonuçlar gelişigüzel değil. Çoğu 0.28 ile 0.48 arasında yer alıyor ve gerçek değerin yakınında yığılıyor. Tek bir örneklemin verdiği sayı gerçek değerden ne kadar uzak olabilir? Bu bölümde bu soruyu S21'deki olasılıkla cevaplıyoruz. Cevap, Bölüm 9 ve 10'un temelidir.

::: note {for=teachers}
Kısım 1, bir evrenin parametresini bir örneklemin istatistiğinden ayırır. Kısım 2, öğrencilerin örneklem değişkenliğini madenî paralarla ya da bir hesap tablosuyla yapılan bir simülasyonda görmesini sağlar ve örnekleme dağılımını tanımlar. Kısım 3, bağımsız rastgele değişkenlerin toplamının varyansının varyansların toplamı olduğunu ispatlar ve bir örneklem oranının standart hatası olan $\sqrt{p(1 - p)/n}$ değerini bulur. Kısım 4, aynısını bir örneklem ortalaması için yapar. Kısım 5, merkezî limit teoremini ispatsız olarak verir ve kesin hesaplarla kontrol eder. En yaygın hata, verinin standart sapmasını bir istatistiğin standart hatasıyla karıştırmaktır. Her seferinde sorun: “Neyin yayılımı?”
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. parametreyi istatistikten ayırmak ve bir çalışmadaki sayılardan hangisinin hangisi olduğunu söylemek;
2. bir örneklem oranının örnekleme dağılımını madenî paralarla ya da bir hesap tablosuyla simüle etmek ve merkezini, yayılımını ve biçimini anlatmak;
3. bir örneklem oranının beklenen değerinin $p$, standart hatasının $\sqrt{p(1 - p)/n}$ olduğunu ve bir örneklem ortalamasının beklenen değerinin $\mu$, standart hatasının $\frac{\sigma}{\sqrt{n}}$ olduğunu ispatlamak;
4. hatanın örneklemin büyüklüğüyle nasıl değiştiğini söylemek için karekök kuralını kullanmak;
5. bir örneklem oranının ya da örneklem ortalamasının verilen bir aralığa düşme olasılığını bulmak için normal eğriyi kullanmak.

## Başlamadan önce

S13'ten [[population|evren]], [[sample-of-population|örneklem]], [[random-sample|rastgele örneklem]], [[sampling-variation|örneklem değişkenliği]] ve [[histogram|histogram]] kavramlarına ihtiyacınız var. S21'den rastgele değişkenler, [[expected-value|beklenen değer]], beklenen değerin doğrusallığı, bir rastgele değişkenin varyansı ve standart sapması, bağımsız olaylar ve binom dağılımı gerekir. Bölüm 3'ten bir listenin $\mu$ ortalaması ve $n$ bölenli $\sigma$ standart sapması gerekir. Bölüm 4'ten normal eğri ve $z$'nin solundaki $\Phi(z)$ alanı gerekir. Özellikle $-1.96$ ile 1.96 arasındaki alan 0.95'tir.
