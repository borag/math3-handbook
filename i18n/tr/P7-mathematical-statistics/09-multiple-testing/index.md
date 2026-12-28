---
title: "Çok sayıda test ve Benjamini-Hochberg yöntemi"
source: content/P7-mathematical-statistics/09-multiple-testing/index.md
source_hash: "3d05d873"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir deneme on beş p-değeri bildiriyor. Her biri $0.05$ ile karşılaştırılırsa dokuz fark “anlamlı” çıkar, ama on beş testte hata yapılabilecek on beş yer de vardır. @fig:mltp-fifteen daha katı üç kural gösterir ve bu kurallar uyuşmaz. Bu bölüm, her birinin neyi vaat ettiğini ve bunu testlerin hangi bağımlılığı altında vaat ettiğini ispatlar.

::: figure fig:mltp-fifteen {fig=p7-mltp-fifteen width=0.8}
@eq:mltp-fifteen içindeki en küçük dokuz p-değeri, $k$ ranklarına karşı, üç kuralın sınırlarıyla birlikte: Benjamini ve Hochberg'in $\frac{0.05 k}{15}$ sınırı (düz), Holm ve Hochberg'in $\frac{0.05}{16 - k}$ sınırı (kesikli) ve Bonferroni'nin $\frac{0.05}{15}$ sınırı (gri). Dördüncü nokta yalnızca düz çizginin altındadır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hipotezlerin kesişimlerinin testlerinden, birçok hipotez için bir kural kurmak;
- Holm, Hochberg, Benjamini-Hochberg, Benjamini-Yekutieli ve Storey kurallarını uygulamak ve her birinin neye ihtiyaç duyduğunu söylemek;
- Benjamini-Hochberg yönteminin yanlış keşif oranını denetlediğini ispatlamak ve bu oranın neyi vaat etmediğini söylemek;
- kuyruk oranını yerel orandan ayırt etmek;
- $m$ etki arasındaki tek bir etkinin, bir testin onu görebilmesi için ne kadar büyük olması gerektiğini bulmak;
- veriye göre seçilmiş parametreler için aralıklar vermek;
- düzeltilmiş p-değerlerini hesaplamak.

## Ön koşullar

Bölüm 4: @thm:umpt-generalized. P1: @thm:union-bound, @thm:chebyshev-inequality. P2: @thm:desc-glivenko-cantelli, @def:hyt-fwer, @thm:hyt-p-uniform, @alg:hyt-holm, @prop:hyt-holm, @thm:hyt-duality, @pit:cint-selected, @prop:cint-bonferroni. P3: @prop:pspace-quantile-sample, @thm:wconv-slutsky, @thm:chf-clt, @prop:lind-gaussian-linear, @prop:lind-uncorrelated-independent, @thm:cexp-disintegration, @thm:mart-optional-stopping, @thm:mart-doob-maximal, @prop:brown-gaussian-tail.

Bu bölümde $\varphi_0$ ve $\Phi$, $N(0, 1)$'in yoğunluğu ve dağılım fonksiyonudur, $\phi$ değerleri $[0, 1]$'de olan bir testtir ve $z_\alpha$ sayısının sağındaki olasılık $\alpha$'dır. Bir testin düzeyi $\alpha$, bir oranın düzeyi $q$'dur.

Programlar `examples/P7/manytests/` klasöründedir.
