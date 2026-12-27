---
title: Gelfond-Schneider teoremi
source: content/T8-diophantine-approximation/05-gelfond-schneider/index.md
source_hash: "622fee27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^{\sqrt2}$ cebirsel midir? Bölüm 4'ün teoremleri burada hiçbir şey söylemez, çünkü $2^{\sqrt2} = e^{\sqrt2\log2}$ ifadesinde $e$'nin üssü cebirsel değildir. Bu bölüm, bu sayının aşkın olduğunu ve onunla birlikte, cebirsel $\alpha \neq 0, 1$ ve cebirsel irrasyonel $\beta$ ile yazılan her $\alpha^\beta$ kuvvetinin aşkın olduğunu ispatlar (@fig:dgsc-power).

::: figure fig:dgsc-power {fig=t8-dgsc-power width=0.8}
$2^x$ fonksiyonunun grafiği. İçi dolu noktalarda $x$ rasyonel, yükseklik cebirseldir. İçi boş noktada $x = \sqrt2$ olur. Bu bölümün teoremi gereğince bu noktanın koordinatlarından en az biri cebirsel değildir.
:::

İspat, bu cildin sonraki bütün bölümlerinde yeniden karşımıza çıkan bir kalıp kullanır. Sayının cebirsel olduğunu varsayarız ve çok sayıda sıfırı olan bir fonksiyon kurarız. Bu fonksiyonun değerlerinden biri sıfır değildir ve bu değeri iki yandan sınırlarız. Birbirini dışlayan iki sınır ispatı bitirir. Kalıbı iki kez uygularız: gerçek sayılar için bir determinantla, genel durumda ise Siegel lemmasıyla.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Gelfond-Schneider teoremini $\log\alpha$'nın değerlerine gereken özeni göstererek ifade etmek ve bir kuvvetin ya da logaritmaların oranının aşkın olup olmadığına karar vermek için kullanmak;
- sıfırdan farklı bir cebirsel sayıyı, paydası ve evi yardımıyla alttan sınırlamak;
- Siegel lemmasını $\mathbb{Z}$ üzerinde ve bir sayı cismi üzerinde ispatlamak ve verdiği sınırı hesaplamak;
- gerçek durumu bir interpolasyon determinantıyla ispatlamak;
- Gelfond'un ispatı boyunca her sabitin büyüklüğünü izlemek ve her varsayımın nerede kullanıldığını söylemek;
- altı üstel teoremini ifade etmek ve dört üstel üzerine sanının durumunu belirtmek.

## Ön koşullar

T2'den [[number-field|sayı cisimleri]], bunların gömmeleri, ev (@def:nfld-house), norm (@prop:nrmd-embeddings) ve tam tabanlar gerekir. N5'ten Cauchy integral formülü (@thm:cif-integral-formula) ve maksimum ilkesi (@cor:cif-maximum-boundary) gerekir. Bölüm 4'ten, cebirsel $\alpha \neq 0, 1$ için $\log\alpha$'nın aşkın olduğunu kullanırız (@cor:dlwt-functions), ama yalnızca ispatın neden onun kuvvetlerine böldüğünü açıklamak için. Bir alıştırma, T2'nin Bölüm 5'indeki doğrusal formlar üzerine Minkowski teoremini kullanır (@prop:geon-linear-forms).
