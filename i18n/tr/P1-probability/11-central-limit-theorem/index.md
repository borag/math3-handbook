---
title: Merkezî limit teoremi
source: content/P1-probability/11-central-limit-theorem/index.md
source_hash: "b8a787d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zar atın. 1'den 6'ya kadar her yüzün olasılığı $\frac16$'dır ve dağılımın çubuk grafiği düzdür. İki zar atıp toplayın. En olası toplam 7'dir ve grafik bir çadıra benzer. Beş zar, sonra yirmi zar atın. Grafik zara bağlı olmayan bir şekil alır: normal yoğunluğun çanı. @fig:clt-dice, her grafiği ortalaması 0 ve yayılımı 1 olacak biçimde ölçek değiştirerek bunu gösteriyor.

::: figure fig:clt-dice {fig=p1-clt-dice width=1}
$n = 1, 2, 5, 20$ için $n$ zarın toplamının standartlaştırılmış dağılımı. Olası her $k$ toplamı, $z = \frac{k - 3.5n}{s_n}$ noktasında bir çubuktur. Burada $s_n = \sqrt{35n/12}$ toplamın standart sapmasıdır. Çubukların toplam alanı 1 olsun diye çubuğun yüksekliği, $k$'nin olasılığının $s_n$ katıdır. Eğri, standart normal yoğunluktur. Bir çubuk ile eğri arasındaki en büyük fark 0.148, 0.033, 0.0125 ve 0.0032'dir.
:::

Aynı şey yazı tura için, bekleme süreleri için, ölçüm hataları için ve çok sayıda küçük bağımsız parçanın hemen her toplamı için de olur. Bölüm 10, bir değişkenin $n$ bağımsız kopyasının $\frac{S_n}{n}$ ortalamasının beklenen değer $\mu$'de yerleştiğini ispatladı. Bu yasa, hatanın büyüklüğü ve şekli hakkında hiçbir şey söylemez. $S_n - n\mu$ hatasının standart sapması $\sigma\sqrt n$'dir, yani hata büyür. Ortalamanın hatası ise $\frac{\sigma}{\sqrt n}$ gibi küçülür. Merkezî limit teoremi şekli verir: $\sigma\sqrt n$'ye bölündükten sonra, bir parçanın dağılımı ne olursa olsun, hata yaklaşık olarak standart normal dağılımlıdır.

Abraham de Moivre bunu 1733'te yazı tura atışı için, binom olasılıklarına bir yaklaşım olarak buldu ve 1738'de İngilizce olarak bastırdı [@demoivre1738]. Pierre-Simon Laplace bunu 1812'de herhangi bir dağılımlı hataların toplamlarına genişletti [@laplace1812]. Modern analizin ölçütlerini karşılayan ispatlar 1901'de Aleksandr Lyapunov'dan [@lyapunov1901] ve 1922'de Jarl Waldemar Lindeberg'den [@lindeberg1922] geldi. George Pólya teoreme adını 1920'de verdi: teorem merkezîdir, çünkü olasılığın ve istatistiğin büyük bir bölümü ona dayanır [@polya1920].

Bu bölüm önce teoremi ifade eder ve yakınsamanın türünü kesinleştirir. De Moivre ve Laplace'ın durumunu Stirling formülünden ispatlar. Sonra teoremi, 0 civarında bir moment üreten fonksiyonu bulunan değişkenler için, bu fonksiyonların süreklilik teoreminden ispatlar. Yalnızca sonlu bir varyansın bulunduğu genel teorem ifade edilir ve Lean'deki ispatıyla ilişkilendirilir. Bölüm, kullanımlarla (normal yaklaşımlar, güven aralıkları ve Monte Carlo hatası) ve yakınsamanın hızıyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir toplamı standartlaştırmak ve merkezî limit teoremini koşullarıyla ifade etmek;
- dağılımda yakınsamayı dağılım fonksiyonlarıyla ve yalnızca süreklilik noktalarının neden sayıldığını açıklamak;
- de Moivre ve Laplace teoremini Stirling formülünden ispatlamak ve Go'da bir Galton tahtasını simüle etmek;
- merkezî limit teoremini, moment üreten fonksiyonu olan değişkenler için Taylor açılımıyla ispatlamak;
- binom ve Poisson olasılıklarına süreklilik düzeltmesiyle yaklaşmak ve bir ortalama için güven aralığı oluşturmak;
- normal yaklaşımın hatasını Berry-Esseen sınırıyla kestirmek ve yaklaşımın ne zaman kötü olduğunu bilmek.

## Ön koşullar

Bölüm 4'ten varyans formülüne ve Chebyshev ile Jensen eşitsizliklerine (@prop:variance-formula, @thm:chebyshev-inequality, @thm:jensen) ihtiyacınız var. Bölüm 5'ten binom, geometrik ve Poisson dağılımlarına ve Poisson limit teoremine (@def:binomial, @def:geometric, @def:poisson, @thm:poisson-limit) ihtiyacınız var. Bölüm 10'dan dağılımda yakınsamaya (@def:convergence-in-distribution), zayıf yasaya (@thm:weak-law) ve Monte Carlo integraline (@alg:monte-carlo) ihtiyacınız var. Bölüm 6'dan normal dağılıma ve onun $\Phi$ dağılım fonksiyonuna (@def:normal-law, @def:standard-normal-cdf) ihtiyacınız var. Bölüm 7'den rastgele değişkenlerin bağımsızlığına (@def:independent-random-variables) ve bağımsız değişkenlerin varyanslarının toplandığı kurala (@thm:variance-of-sum) ihtiyacınız var. Bölüm 9'dan moment üreten fonksiyona, onun 0'daki türevlerine ve toplamlar için kurala (@def:mgf, @thm:mgf-moments, @thm:mgf-sum-independent) ve normal dağılımın moment üreten fonksiyonuna (@prop:mgf-normal) ihtiyacınız var. Analiz dersinden Stirling formülüne (@thm:stirling), Taylor teoremine (@thm:taylor-peano) ve $(1 + \frac{x}{n})^n \to e^x$ limitine (@prop:elem-exp-limit) ihtiyacınız var.
