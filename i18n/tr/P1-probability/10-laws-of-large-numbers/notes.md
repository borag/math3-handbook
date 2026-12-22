---
title: Notlar
source: content/P1-probability/10-laws-of-large-numbers/notes.md
source_hash: "d1be093f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Jakob Bernoulli, çok sayıda bağımsız denemede bir olayın göreli sıklığının onun olasılığına yakın olduğunu söyleyen teorem üzerinde yaklaşık yirmi yıl çalıştı. Teorem 1713'te, Bernoulli'nin ölümünden sonra, *Ars Conjectandi* adlı kitabının dördüncü kesiminde yayımlandı [@bernoulli1713]. Bernoulli limitte durmadı: göreli sıklığın belirli bir kesinlikle verilen bir aralığa düşmesi için kaç deneme gerektiğini hesapladı. Bulduğu deneme sayıları gerekenden çok daha büyüktü. Chebyshev, 1867'de varyansları sınırlı bağımsız değişkenler için zayıf yasayı, Bölüm 4'teki eşitsizlikle ispatladı [@chebyshev1867]. Aleksandr Khinchin 1929'da varyans koşulunu kaldırdı: sonlu bir ortalama yeter [@khinchin1929].

Güçlü yasa Émile Borel ile başladı. Borel 1909'da, rastgele bir sayının ikili basamaklarındaki birlerin göreli sıklığının hemen hemen kesin olarak $\frac12$'ye yakınsadığını ve hemen hemen her sayının normal olduğunu ispatladı [@borel1909]. Francesco Cantelli 1917'de dördüncü moment kullanan, @thm:strong-law-fourth-moment ile yakın bir güçlü yasa ispatladı [@cantelli1917]. Andrey Kolmogorov 1930'da yalnızca sonlu ortalamayla güçlü yasayı ispatladı ve onu 1933 tarihli kitabına koydu [@kolmogorov1933]. Nasrollah Etemadi 1981'de yalnızca ikişerli bağımsızlık isteyen kısa bir ispat buldu [@etemadi1981].

Sergei Bernstein, Weierstrass teoreminin ispatını 1912'de iki sayfalık bir makalede verdi [@bernstein1912]. Üstel sınırlar daha sonra geldi. Herman Chernoff 1952'de, istatistiksel testlerin karşılaştırılması için toplamların kuyruklarının kesin üstel hızını inceledi [@chernoff1952]. @thm:chernoff-bound teoremindeki sınır ondan önce biliniyordu ve gelenek gereği onun adını taşır. Wassily Hoeffding, sınırlı değişkenler için eşitsizliğini 1963'te ispatladı [@hoeffding1963]. Monte Carlo yöntemine adını Nicholas Metropolis ve Stanislaw Ulam verdi. Yöntemi Los Alamos'ta kullandılar ve 1949 tarihli makaleleri yöntemin kamuya açık ilk anlatımıdır [@metropolis1949].

## Buradan nereye

Bölüm 11, $\overline{X}_n$'in $\mu$'den ne kadar uzak olduğunu $\frac{\sigma}{\sqrt n}$ ölçeğinde sorar ve normal dağılımı bulur: merkezî limit teoremi. Ayrıca Monte Carlo için Hoeffding'inkilerden daha kısa ama yalnızca limitte geçerli hata çubukları verir. Bölüm 12, değişkenlerin bağımlı olduğu Markov zincirleri için bir büyük sayılar yasası ispatlar: bir durumda geçirilen sürenin oranı, o durumun durağan olasılığına yakınsar. Bölüm 13, Monte Carlo yöntemini bilgisayarın ürettiği rastgele sayılarla kullanır.

N6 analiz dersi @thm:strong-law teoremini sonlu ortalamayla ispatlar ve üç yakınsama türünün, ölçü teorisinde fonksiyonların yakınsama türlerinden üçü olduğunu gösterir. İstatistik, kestiricilerin gerçek değerlere yakınsadığını ispatlamak için büyük sayılar yasalarını kullanır. Öğrenme teorisi ise bir sınıflandırıcının yeni veri üzerindeki hatasını sınırlamak için Hoeffding eşitsizliğini kullanır.

## Başka kitaplar

William Feller (1968) zayıf yasayı, Bernoulli denemelerini ve kumarbaz yanılgılarını birçok örnekle tartışır [@feller1968]. Geoffrey Grimmett ve David Stirzaker (2020) yakınsama türlerini ve güçlü yasayı, kesme yöntemiyle ispatı da içinde olmak üzere tam olarak verir [@grimmett2020]. Patrick Billingsley (1995) Borel'in normal sayılar teoremini ilk kısmında, sonlu ortalamalı güçlü yasayı daha sonra ispatlar [@billingsley1995]. Joseph Blitzstein ve Jessica Hwang (2019) eşitsizlikleri ve yasaları simülasyonlarla verir [@blitzstein2019]. Charles Grinstead ve Laurie Snell (1997) büyük sayılar yasasını okuyucunun çalıştırabileceği programlarla ele alır [@grinstead1997]. Hoeffding'in 1963 tarihli makalesi kısa ve okunaklıdır [@hoeffding1963].

## Lean

Mathlib'de olasılıkta yakınsama `MeasureTheory.TendstoInMeasure` ile gösterilir ve `MeasureTheory.tendstoInMeasure_of_tendsto_ae`, @prop:as-implies-probability önermesidir. Dağılımda yakınsama `MeasureTheory.TendstoInDistribution` ile gösterilir. Güçlü yasa, değerleri bir Banach uzayında olan değişkenler için `ProbabilityTheory.strong_law_ae`, gerçek değerli değişkenler için `ProbabilityTheory.strong_law_ae_real` ile verilir. İkisi de ikişerli bağımsızlık ve `ProbabilityTheory.IdentDistrib` ister. `ProbabilityTheory.strong_law_Lp`, ortalamaların $L^p$ içinde yakınsamasını verir. Mathlib'de “zayıf yasa” adlı bir teorem yoktur. Zayıf yasa, güçlü yasadan `MeasureTheory.tendstoInMeasure_of_tendsto_ae` ile ya da Chebyshev eşitsizliği `ProbabilityTheory.meas_ge_le_variance_div_sq` ile `ProbabilityTheory.IndepFun.variance_sum` birlikte kullanılarak elde edilir. Chernoff sınırı `ProbabilityTheory.measure_ge_le_exp_mul_mgf` ile, kümülant üreten fonksiyonlu biçimi `ProbabilityTheory.measure_ge_le_exp_cgf` ile verilir. Hoeffding eşitsizliği alt-Gauss değişkenler üzerinden gelir: `ProbabilityTheory.HasSubgaussianMGF`, moment üreten fonksiyonun en çok bir normal değişkeninki kadar olduğunu söyler ve `ProbabilityTheory.HasSubgaussianMGF.measure_sum_ge_le_of_iIndepFun`, bu türden bağımsız değişkenlerin toplamının kuyruğunu sınırlar.
