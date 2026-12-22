---
title: "Matris tamamlama"
source: content/C5-data-analysis/12-matrix-completion/index.md
source_hash: "895ea956"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3'ün 1797 rakamının piksellerinin yarısını rastgele gizleyin. @fig:mcp-opening içindeki resim altı rakamı gizlemeden önce ve sonra, ardından da gizlenen pikselleri bu bölümün bir yöntemiyle doldurulmuş olarak gösterir. Yöntem rakamlar hakkında hiçbir şey bilmez. Yalnızca bütün görüntülerin matrisinin yaklaşık olarak düşük ranklı olduğunu varsayar.

::: figure fig:mcp-opening {fig=c5-mcp-opening width=1}
İlk altı rakam (üstte), aynı rakamların 12 tohumlu maskeyle $\frac12$ oranında gizlenen pikselleri renkli gösterilmiş hâli (ortada) ve soft-impute ile tamamlanmış rakamlar (altta). 1797 rakamın tümü üzerinde tamamlamanın gizli piksellerdeki bağıl hatası 0.406'dır.
:::

$r$ ranklı bir matrisin serbest sayıları elemanlarından çok daha azdır, dolayısıyla elemanların bir kesri geri kalanları belirleyebilir. Rank dışbükey değildir ve örneklerle uyuşan en küçük ranklı matrisi aramak zordur. Onun yerini nükleer norm, yani tekil değerlerin toplamı alır. Proksimal operatörü tekil değerleri küçültür; bu küçültmeyi gizli elemanların doldurulmasıyla dönüşümlü yapan bir algoritma rakamları tamamlar. Az sayıda sütunu olan bir $U V^{\mathsf T}$ çarpanlara ayırması ikinci bir yöntemi, alterne en küçük kareleri verir; nükleer normun varyasyonel bir formülü onu birinciye bağlar.

Programlar `examples/C5/complete/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- nükleer normu ve alt diferansiyelini hesaplamak ve varyasyonel biçimini ispatlamak;
- nükleer normun proksimal operatörünün tekil değerleri yumuşak eşiklediğini ispatlamak;
- düşük ranklı bazı matrislerin neden tamamlanamayacağını bir örnekle açıklamak ve eşevresiz matrisler için geri kazanma teoremini ifade etmek;
- bir matrisi, cezalardan oluşan bir yol boyunca soft-impute ile tamamlamak ve her adımın amaç fonksiyonunu azalttığını ispatlamak;
- bir matrisi alterne en küçük karelerle, her satır için bir ridge regresyonuyla tamamlamak;
- bir matrisin düşük ranklı bir parça ile seyrek bir parçaya ayrışımını ifade etmek.

## Ön koşullar

A1'den [[singular-value|tekil değerler]], [[svd|tekil değer ayrışımı]] (@thm:svd) ve [[rank-of-matrix|rank]] gerekir. C3'ten [[schatten-norm|Schatten normları]] (@def:cond-schatten), von Neumann'ın iz eşitsizliği (@eq:cond-trace-inequality), [[dual-norm|dual norm]] (@def:cond-dual-norm) ve [[truncated-svd|kesik tekil değer ayrışımı]] (@prop:svdc-truncated-error) gerekir. C4'ten [[subdifferential|alt diferansiyel]] (@def:cvxf-subgradient, @prop:cvxf-optimality-subgradient), [[proximal-operator|proksimal operatör]] (@def:prox-operator, @prop:prox-characterization), [[soft-thresholding|yumuşak eşikleme]] (@def:prox-soft-thresholding) ve [[admm|çarpanların alternatif yön yöntemi]] (@def:prox-admm) gerekir. P2'den [[ridge-regression|ridge regresyonu]] (@prop:ols-ridge-svd) gerekir. Bu ciltten Bölüm 1'in eksik verisi (@def:dmx-missing-mechanisms) ve Bölüm 3'ün Eckart-Young-Mirsky teoremi (@thm:eym-mirsky-approximation) gerekir.
