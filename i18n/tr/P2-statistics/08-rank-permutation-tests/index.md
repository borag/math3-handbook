---
title: "Rank ve permütasyon testleri"
source: content/P2-statistics/08-rank-permutation-tests/index.md
source_hash: "6f325f91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sara'nın 8 fasulye bitkisi var. Yeni bir gübre vermek için rastgele 4 tanesini seçiyor. Üç hafta sonra bitki boyları santimetre cinsinden, gübre verilen bitkilerde 31, 32, 30, 28, ötekilerde 24, 22, 25, 29'dur. Gübre verilen bitkiler ortalamada 5.25 cm daha uzundur. Bunun nedeni gübre mi, yoksa gübre verilen gruba rastlantıyla daha büyük bitkiler mi düştü?

Bir $t$ testi bu soruyu bir modelle yanıtlardı: varyansları eşit iki normal örneklem. Sekiz değer böyle bir modeli doğrulayamaz. Sara'nın kendi rastgele seçimi başka bir yanıt verir. Gübre hiçbir etki yapmıyorsa her bitki iki grubun hangisinde olursa olsun aynı boya ulaşırdı ve Sara'nın çekilişi 8 boyun $\binom{8}{4} = 70$ bölünüşünün her birini eşit olasılıklı yaptı. @fig:perm-opening içindeki resim her bölünüş için ortalamaların farkını hesaplıyor. 70 bölünüşün yalnızca 2'si 5.25 ya da daha büyük bir fark verir; bu yüzden onunki kadar uç bir bölünüşün olasılığı $\frac{2}{70} = 0.029$'dur. Hesaba hiçbir normal dağılım girmedi.

::: figure fig:perm-opening {fig=p2-perm-opening width=0.82}
(a) Sara'nın 8 boyu; gübre verilen bitkiler dolu, ötekiler içi boş. (b) 8 boyun 4'er değerlik iki gruba 70 bölünüşünün hepsi için ortalamaların farkları, bir histogram olarak. 5.25 ya da daha büyük olan iki bölünüş, yani gözlenen ve bir başkası, koyu renklidir.
:::

Bu bölüm bu türden testler kurar. Düzeyleri her sürekli dağılım için geçerlidir ve tek bir varsayım isterler: hipotez altında verinin bir simetrisi. Bölüm değiştirilebilir değişkenlerle ve onların ranklarının düzgün dağılımıyla başlar. Sonra klasik rank testlerini, yani işaret testini, işaretli rank testini ve rank toplamı testini, kesin sıfır dağılımları ve kestiricileriyle birlikte verir. Permütasyon testi veri değerlerini tutar; onun kesin ve Monte Carlo sürümlerinin düzeylerini tuttuğunu ispatlıyoruz. Ardından birkaç grup ve bağımsızlık için testler, bütün bir dağılımı test eden Kolmogorov-Smirnov testi ve veri normal olduğunda bu testlerin neye mal olduğunun bir ölçüsü gelir.

## Hedefler

Bu bölümden sonra şunları yapabilirsiniz:

- değiştirilebilirliği açıklamak ve sürekli b.a.d. bir örneklemin ranklarının düzgün olduğunu ispatlamak;
- işaret testini, işaretli rank testini ve rank toplamı testini kesin sıfır dağılımları ve normal yaklaşımlarla uygulamak, karşılık gelen aralıkları ve Hodges-Lehmann kestirimini hesaplamak;
- kesin ve Monte Carlo permütasyon testlerini uygulamak ve bunların düzeylerini tuttuğunu ispatlamak;
- Kruskal-Wallis testini, Spearman ve Kendall rank korelasyonlarını ve Kolmogorov-Smirnov testini kullanmak;
- testleri asimptotik göreli etkinlikleriyle ve simülasyonla bulunan güçleriyle karşılaştırmak;
- kesin sıfır dağılımlarını Go ile dinamik programlamayla hesaplamak.

## Ön koşullar

P1'den binom ve hipergeometrik dağılımlar (@def:binomial, @def:hypergeometric, @prop:normal-approximation-binomial), üreten fonksiyonlar (@def:pgf, @thm:pgf-sum-independent), kantil fonksiyonu (@def:quantile-function), Monte Carlo kestirimleri (@def:monte-carlo-estimator, @thm:monte-carlo-error) ve Kolmogorov-Smirnov uzaklığı (@prop:sim-ks-free) gerekir. Bölüm 1'den sıra istatistikleri, ampirik dağılım fonksiyonu ve Glivenko-Cantelli teoremi (@def:desc-order-statistics, @def:desc-ecdf, @thm:desc-glivenko-cantelli) gerekir. Bölüm 2'den Slutsky teoremi (@thm:sdist-slutsky), Bölüm 5'ten kapsama ve Welch aralığı (@def:cint-coverage, @prop:cint-welch), Bölüm 9'dan parametrik bootstrap ve bir Monte Carlo testinin düzeyi (@def:boot-parametric, @prop:boot-test-level) gerekir. Bölüm 6'dan testlerin dili gerekir: hipotezler, test istatistikleri, p-değerleri, düzey ve güç (@def:hyt-hypotheses, @def:hyt-test, @def:hyt-p-value, @def:hyt-size, @def:hyt-power-function), rastgeleleştirilmiş testler (@def:hyt-randomized) ve $t$ testleri (@prop:hyt-t-test, @prop:hyt-two-sample).
