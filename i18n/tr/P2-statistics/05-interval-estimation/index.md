---
title: "Güven aralıkları"
source: content/P2-statistics/05-interval-estimation/index.md
source_hash: "ce667c41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Student'in uyku çalışmasında on hasta, ikinci ilaçla birinci ilaca göre ortalama $\bar x = 1.58$ saat daha fazla uyudu (@ex:desc-sleep-data). 1.58 sayısı bir nokta kestirimidir. Başka on hasta başka bir ortalama verirdi, bu yüzden bir rapor için makul değerlerden oluşan bir aralık gerekir. Student'in yöntemi $[0.70, 2.46]$ saatlik aralığı verir. Yöntem, mümkün bütün örneklemler üzerinden yöntemin ürettiği aralıkların $\%95$'i gerçek ortalamayı içerecek biçimde kurulmuştur. @fig:cint-hundred-intervals, yöntemi simülasyonla üretilmiş 100 çalışmada iş başında gösteriyor.

::: figure fig:cint-hundred-intervals {fig=p2-cint-opening width=1}
Her biri, ortalaması $\mu = 1.58$ ve standart sapması $\sigma = 1.23$ olan, büyüklüğü 10 olan, simülasyonla üretilmiş bir normal örneklemden elde edilen $\%95$'lik yüz $t$ aralığı. Dikey doğru $\mu$'dür. Vurgu renginde gösterilen altı aralık onu ıskalıyor; beklenen sayı 5'tir.
:::

P1, ilk aralığı olan $\bar X_n \pm 1.96 \frac{S_n}{\sqrt n}$ aralığını, merkezî limit teoreminin bir uygulaması olarak tanıttı (@def:confidence-interval). Bu aralığın düzeyi yalnızca yaklaşıktır ve yalnızca büyük $n$ için geçerlidir. Bu bölüm, küçük normal örneklemler için kesin düzeyli aralıkları Bölüm 2'deki dağılımlardan kurar. İki örneklemi, bir oranı ve olabilirlik fonksiyonu olan her modeli ele alır. Ayrıca bir yöntemin belirtilen düzeyi büyük bir farkla tutturamayabileceğini ve gerçek düzeyin nasıl hesaplanacağını gösterir.

Bölüm, düzeyin bir yöntemin özelliği olarak anlamıyla başlar (@sec:cint-meaning). Bir pivot, bir dağılımı aralığa dönüştürür (@sec:cint-pivots); önce tek bir normal örneklem için, sonra iki örneklem için (@sec:cint-two-samples). Veriler kesikli olduğu için oranlar özen ister (@sec:cint-proportion). Büyük örneklemler için Bölüm 4'teki en çok olabilirlik kestiricisi, her düzenli modelde aralıklar verir; bunları ya kendi standart hatasından (@sec:cint-wald) ya da doğrudan olabilirlik fonksiyonundan (@sec:cint-likelihood) elde eder. Son iki kısım yeni bir gözlemi öngörür, bir örneklem büyüklüğü seçer ve birkaç aralığı aynı anda verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir güven aralığının düzeyinin ne anlama geldiğini ve ne anlama gelmediğini söylemek;
- bir pivottan aralık kurmak; $t$ aralığını, bir varyans için aralığı ve üstel bir hız için aralığı türetmek;
- iki ortalamayı birleştirilmiş, Welch ve eşleştirilmiş aralıklarla, iki varyansı da $F$ dağılımıyla karşılaştırmak;
- bir oran için Wald, Wilson ve Clopper-Pearson aralıklarını vermek ve gerçek kapsamalarını Go ile hesaplamak;
- en çok olabilirlik kestiricisinden Wald aralıkları ve olabilirlik aralıkları kurmak ve varyansı dengeleyen bir dönüşüm kullanmak;
- bir öngörü aralığı vermek, seçilen bir genişlik için örneklem büyüklüğünü bulmak ve birkaç aralığın aynı anda geçerli olmasını sağlamak.

## Ön koşullar

P1'den ilk güven aralığını (@def:confidence-interval), binom, Poisson, normal ve beta dağılımlarını (@def:binomial, @def:poisson, @def:normal-law, @def:beta-law), birleşim sınırını (@thm:union-bound), merkezî limit teoremini (@thm:clt) ve dağılımda yakınsamayı (@def:convergence-in-distribution) bilmeniz gerekir. Bölüm 1'den uyku verilerini (@ex:desc-sleep-pairs), bir sıra istatistiğinin dağılımını (@prop:desc-order-statistic-cdf) ve DKW eşitsizliğini (@thm:desc-dkw) bilmeniz gerekir. Bölüm 2'den bir normal örneklemin dağılımlarını (@thm:sdist-normal-sample, @cor:sdist-t-normal-sample), $t$ ve $F$ dağılımlarını (@def:sdist-t, @def:sdist-f), Slutsky teoremini (@thm:sdist-slutsky) ve delta yöntemini (@prop:sdist-delta-method) bilmeniz gerekir. Bölüm 4'ten Fisher bilgisini ve en çok olabilirlik kestiricisinin asimptotik normalliğini (@def:mle-fisher-information, @thm:mle-asymptotic-normal) bilmeniz gerekir. $z_\alpha$, $t_{k,\alpha}$, $\chi^2_{k,\alpha}$ ve $F_{m,n,\alpha}$ noktaları, cildin sonundaki tablolardadır (@sec:p2-tables).
