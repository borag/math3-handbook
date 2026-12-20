---
title: Notlar
source: content/P1-probability/11-central-limit-theorem/notes.md
source_hash: "957e98a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Abraham de Moivre normal eğriyi 1733'te, $(1 + 1)^n$ iki terimlisinin terimlerinin toplamı üzerine yazdığı kısa bir Latince makalede buldu. İngilizce sürümünü 1738'de The Doctrine of Chances adlı kitabının ikinci baskısında yayımladı [@demoivre1738]. Bu çalışma için $n!$ ifadesinin asimptotik biçimine ihtiyaç duydu ve $\sqrt{2\pi}$ sabitini ona James Stirling verdi [@stirling1730]. Pierre-Simon Laplace sonucu her $p$ için, sonra da herhangi bir dağılıma sahip hataların toplamları için genişletti. İspatında bugün karakteristik fonksiyon dediğimiz şeyi kullandı ve ispat 1812 tarihli kitabında yer alır [@laplace1812]. Gauss ve Laplace normal dağılımı ölçüm hataları için kullandı ve bu dağılıma çoğu zaman Gauss'un adı verilir.

Tam titizlikteki ilk ispatlar Saint Petersburg okulundan geldi. Pafnuty Chebyshev ve Andrey Markov momentlerle ispatlar verdi. Aleksandr Lyapunov teoremi 1901'de kendi moment koşulu altında, karakteristik fonksiyonlarla ispatladı [@lyapunov1901]. Jarl Waldemar Lindeberg kendi koşulunu 1922'de buldu ve teoremi toplanan değişkenleri birer birer normal değişkenlerle değiştirerek ispatladı [@lindeberg1922]. William Feller 1935'te, hiçbir toplanan değişken büyük olmadığında bu koşulun gerekli de olduğunu ispatladı. George Pólya teoreme “merkezî limit teoremi” adını 1920'de, @prop:clt-polya önermesini içeren makalede verdi [@polya1920].

Francis Galton, quincunx adını verdiği tahtasını 1870'lerde yaptı ve 1889'da Natural Inheritance kitabında anlattı [@galton1889]. Normal dağılımdan öyle etkilendi ki ona “akılsızlığın en yüce yasası” dedi. Yakınsama hızını Andrew Berry 1941'de, Carl-Gustav Esseen 1942'de, birbirinden bağımsız olarak buldu [@berry1941] [@esseen1942]. En iyi sabiti arama çalışması hâlâ sürüyor; $0.4748$ değeri 2011'e aittir [@shevtsova2011]. Moment üreten fonksiyonlar için süreklilik teoremi 1942'de John Curtiss'e aittir [@curtiss1942].

## Buradan nereye

Bölüm 12, toplanan değişkenlerin bağımlı olduğu Markov zincirleri için bir merkezî limit teoremi verir: bir durumda geçirilen süre yaklaşık olarak normaldir ve varyansı korelasyonları içerir. Bölüm 13, simülasyonların hata çubukları için normal yaklaşımı kullanır ve teoremi tersine çevirir: düzgün değişkenlerin toplamı normal değişken üretmenin kaba bir yoludur ve daha iyi yöntemler vardır.

İstatistik bu teorem üzerine kuruludur. Güven aralıkları, hipotez testleri ve regresyonun hata çubukları normal yaklaşımlardır. P3 cildindeki çok değişkenli merkezî limit teoremi, rastgele vektörlerin toplamlarının, tek bir toplananın kovaryans matrisiyle yaklaşık olarak normal olduğunu söyler. Brown hareketi, adımları $\frac{1}{\sqrt n}$ büyüklüğünde olan bir rastgele yürüyüşün limitidir ve normal artışlarını merkezî limit teoremi verir. Fizikte bir molekülün hızının normal dağılımı ve ısının yayılması, çok sayıda küçük rastgele etkinin toplamından gelir.

## Başka kitaplar

William Feller (1968), de Moivre ve Laplace teoremini dikkatli hata terimleriyle ve birçok uygulamayla verir [@feller1968]. Patrick Billingsley (1995), süreklilik teoremlerini ile Lindeberg ve Lyapunov teoremlerini ispatlar ve Berry-Esseen sınırını tartışır [@billingsley1995]. Geoffrey Grimmett ve David Stirzaker (2020), karakteristik fonksiyonlarla ispatı eksiksiz verir [@grimmett2020]. Joseph Blitzstein ve Jessica Hwang (2019), teoremi simülasyonlarla ve istatistikten birçok örnekle açıklar [@blitzstein2019]. Charles Grinstead ve Laurie Snell (1997), Bernoulli durumunu ve genel durumu programlarla işler [@grinstead1997].

## Lean

Mathlib'de dağılımda yakınsama `MeasureTheory.TendstoInDistribution`, standart normal dağılım ise `ProbabilityTheory.gaussianReal 0 1` ile gösterilir. Merkezî limit teoremi `Mathlib/Probability/CentralLimitTheorem.lean` dosyasındadır. `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum`, ortalaması 0 ve varyansı 1 olan durumdur. `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub`, ikinci momenti sonlu olan genel durumdur; bu, @thm:clt teoreminin içeriğidir ve @exr:clt-lean alıştırması onu kullanır. İspat, @sec:clt-general kısmındaki gibi karakteristik fonksiyonlar üzerinden gider: `ProbabilityTheory.charFun_inv_sqrt_mul_sum` ölçeklenmiş toplamın karakteristik fonksiyonunu hesaplar ve Lévy'nin süreklilik teoremi ispatı bitirir. Sonlu boyutlu bir uzaydaki rastgele vektörler için de bir sürüm vardır. Moment üreten fonksiyon `ProbabilityTheory.mgf`, binom dağılımı ise `PMF.binomial` ile gösterilir. Berry-Esseen sınırı ile de Moivre ve Laplace teoremi Mathlib'de yoktur.
