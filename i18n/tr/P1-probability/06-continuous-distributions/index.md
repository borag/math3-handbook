---
title: Klasik sürekli dağılımlar
source: content/P1-probability/06-continuous-distributions/index.md
source_hash: "a2c76b44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân her fiyatı en yakın sente yuvarlar. Bir otobüs rastgele bir anda gelir. Bir anket, kaç seçmenin yeni bir yasayı desteklediğini sorar. Her durumda sonuç bir gerçek sayıdır ve tek başına hiçbir değerin pozitif bir olasılığı yoktur. Bölüm 3 bu tür sonuçları yoğunluklarla anlattı (@def:density). Bu bölüm, bu tür durumları anlatan ve @fig:cl-laws içinde gösterilen altı yoğunluğu inceler.

::: figure fig:cl-laws {fig=p1-continuous-laws width=1}
Altı klasik yoğunluk. (a) $[-\frac12, \frac12]$ üzerinde düzgün. (b) Hızı 1 olan üstel. (c) Standart normal. (d) $\operatorname{Gamma}(3, 1)$. (e) $\operatorname{Beta}(2, 5)$. (f) Cauchy (renkli) ve standart normal dağılım (kesikli çizgi).
:::

Bu altı dağılım birbiriyle ilişkilidir. Düzgün dağılım, diğerlerinin hepsinin kaynağıdır, çünkü bir kantil fonksiyonu düzgün bir sayıyı istenen herhangi bir dağılıma sahip bir sayıya dönüştürür (@thm:quantile-transform). Üstel dağılım, Bölüm 5'teki geometrik dağılımın limitidir ve onun gibi belleksizdir. Gama dağılımı, negatif binom dağılımının limitidir. Normal dağılım hata yasasıdır; ki-kare ve Cauchy dağılımları ise normal sayılardan kareler ve oranlar yoluyla elde edilir.

En geniş yeri normal dağılım alır. Dağılım fonksiyonu $\Phi$'nin temel bir formülü yoktur, bu yüzden bir program onu Simpson kuralıyla hesaplar. Son kısım, bir bilgisayarın her dağılımdan nasıl örnek çektiğini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzgün, üstel, normal, gama, beta, ki-kare ve Cauchy dağılımlarını tanımak ve ortalamalarını ve varyanslarını hesaplamak;
- üstel dağılımın belleksiz olduğunu ve normal bir değişkenin afin bir fonksiyonunun normal olduğunu ispatlamak;
- $\Phi$'yi sayısal integralle hesaplamak ve tablosunu kullanmak;
- düzgün rastgele sayılarla her dağılımdan örnek çekmek.

## Ön koşullar

Bölüm 1'den bir aralık üzerindeki düzgün olasılığı bilmeniz gerekir (@def:uniform-interval). Bölüm 2'den bağımsız olayların tümleyenleriyle ilgili kuralı bilmeniz gerekir (@prop:cp-independent-complements). Bölüm 3'ten yoğunlukları, dağılım fonksiyonlarını, monoton bir fonksiyonun yoğunluğunu ve kantil dönüşümünü bilmeniz gerekir (@def:density, @thm:cdf-properties, @thm:density-transform, @thm:quantile-transform). Bölüm 4'ten yoğunluğu olan bir değişkenin beklenen değerini, bilinçsiz istatistikçi kuralını, varyansı ve kuyruk formülünü bilmeniz gerekir (@def:expectation-density, @thm:lotus, @prop:variance-formula, @prop:tail-formula). Bölüm 5'ten geometrik dağılımı ve belleksizlik özelliğini bilmeniz gerekir (@def:geometric, @thm:geometric-memoryless, @prop:dl-slots-limit). Analiz dersinden has olmayan integralleri, Gauss integralini (@thm:gaussian-integral), gama fonksiyonunu (@def:gamma-function) ve Simpson kuralını (@def:simpson-rule, @thm:simpson-error) bilmeniz gerekir.
