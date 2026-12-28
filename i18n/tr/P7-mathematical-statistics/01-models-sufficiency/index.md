---
title: İstatistiksel modeller, yeterlilik ve üstel aileler
source: content/P7-mathematical-statistics/01-models-sufficiency/index.md
source_hash: "8bce9ba7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir detektör, zayıf bir kaynaktan gelen parçacıkları on saniye boyunca sayıyor. On sayımın hepsini saklamak zorunda mıyız? Sayımlar, hızı bilinmeyen bir Poisson dağılımına uyuyorsa toplamları yeter. Bir bilgisayar toplamdan yola çıkarak ve hızı bilmeden, eskileriyle aynı dağılıma sahip on yeni sayım üretebilir. @fig:smod-ten-counts böyle üç kümeyi gösteriyor.

::: figure fig:smod-ten-counts {fig=p7-smod-ten-counts width=1.0 panels=4}
(a) Detektörün on sayımı; toplamları $36$. (b)-(d) Yeni sayımlardan oluşan üç küme. Her küme için bir program $36$ parçacık attı ve her birini aynı olasılıkla on saniyeden birine düşürdü.
:::

Bu özelliği taşıyan bir özete yeterli denir. Bu bölüm hangi yeterli istatistiğin en kısa olduğunu, hangilerinin gereksiz hiçbir parça taşımadığını ve hangi dağılım ailelerinin her örneklem büyüklüğü için kısa bir yeterli istatistiği olduğunu sorar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dağılım ailesinin ne zaman yoğunlukları olduğunu söylemek ve parametreye bağlı sıfır kümeleriyle çalışmak;
- bir istatistiğin yeterli olup olmadığına çarpanlara ayırma teoremiyle karar vermek ve ondan yeni bir örneklem üretmek;
- yoğunlukların oranlarından minimal yeterli bir istatistik bulmak;
- bir aileyi doğal biçiminde yazmak, ortalamaları ve kovaryansları log-normalleştiriciden bulmak;
- bir istatistiğin tam olduğunu ispatlamak ve bunu onun minimal olduğunu göstermek için kullanmak;
- iki istatistiğin bağımsız olduğunu Basu teoremiyle, ortak bir yoğunluk olmadan göstermek;
- koşullama yoluyla bir modelden bir parametreyi kaldırmak;
- bir üstel ailede en çok olabilirlik kestiriminin var olup olmadığına karar vermek ve onu hesaplamak.

## Ön koşullar

P2: @def:pest-sufficient, @def:pest-exponential-family, @def:pest-complete. P3: @def:cexp-regular, @thm:cexp-regular-exists, @thm:cexp-disintegration, @prop:chf-mgf-uniqueness, @prop:chf-vector-uniqueness. N2: @thm:inverse-function. N6: @thm:radn-radon-nikodym, @prop:radn-chain-rule, @thm:mct-parameter-derivative, @prop:omeas-quantile, @thm:fub-tonelli, @thm:lsp-holder, @thm:lsp-dense, @prop:lsp-riesz-subsequence. N7: @thm:hahn-separation-open.

Bu ciltte $X$ verinin tamamıdır ve değerleri olan $x$'ler $\mathcal{X}$ uzayındadır. Başka bir şey söylenmedikçe $\mathcal{X}$, bir Öklid uzayının Borel kümeleriyle birlikte alınan bir Borel alt kümesidir. Parametre $\theta$'dır ve bir $\Theta$ kümesinde yer alır. $X$'in dağılımını $P_\theta$ ile, bu dağılım altındaki ortalamaları ve kovaryans matrislerini $E_\theta$ ve $\operatorname{Cov}_\theta$ ile yazarız. İki vektörün skaler çarpımı $\langle \eta, t \rangle$'dir. Bütün logaritmalar doğaldır.

Programlar `examples/P7/expfamily/` klasöründedir.
