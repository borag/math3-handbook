---
title: Özet
source: content/P3-probability-theory/01-measure-foundations/summary.md
source_hash: "ff5d96fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Hilesiz bir madenî paranın sonsuz kez atılmasının üç modeli vardır: $\{0, 1\}^{\mathbb{N}}$ üzerindeki madenî paraların çarpımı, $[0, 1)$ içinden düzgün seçilen bir noktanın ikili basamakları ve bir tohumla çalışan bir program. Bu üç model aynı olaylara aynı olasılıkları verir (@prop:pspace-three-models).
- Bir olasılık uzayı, sıfır olasılıklı olayların alt kümeleri eklenerek tamamlanabilir (@prop:pspace-complete). Bir π-sistemi üzerinde aynı olan iki olasılık, onun ürettiği σ-cebir üzerinde de aynıdır. Bu yüzden $\mathbb{R}$ üzerindeki bir dağılım, yarı doğrular üzerindeki değerleriyle belirlenir (@thm:pspace-law-unique).
- $(E, \mathcal{E})$'nin bir rastgele elemanı, ölçülebilir bir dönüşümdür (@def:pspace-random-element). Bir üretecin ters görüntülerini kontrol etmek yeterlidir (@prop:pspace-measurable-generator). Rastgele vektörler, diziler ve sürekli fonksiyonlar rastgele elemandır.
- $X$'in dağılımı, $\mu_X = \mathbb{P} \circ X^{-1}$ görüntü ölçüsüdür (@def:pspace-law). Aynı dağılıma sahip iki rastgele eleman, farklı uzaylarda olsalar bile dağılımca eşittir.
- $\sigma(X) = \{ X^{-1}(B) \}$ σ-cebiri, $X$'in belirlediği olayları içerir (@def:pspace-generated). Sayılabilir çoklukta değer alan bir değişken için bu olaylar, düzey kümelerinin birleşimleridir.
- Doob-Dynkin lemması: $Y$, ancak ve ancak ölçülebilir bir $g$ için $Y = g(X)$ ise $\sigma(X)$-ölçülebilirdir (@thm:pspace-doob-dynkin). İspat, gösterge fonksiyonlarından basit değişkenlere, oradan da limitlere doğru ilerler.
- $\mathbb{R}$ üzerindeki bir dağılım, bir dağılım fonksiyonuyla aynı şeydir. Sıçramaları atomlardır ve bunlar sayılabilir çoklukta bulunur.
- $\sum_j 2 b_j 3^{-j}$ değişkeninin Cantor dağılımının atomu yoktur ve uzunluğu $0$ olan Cantor kümesi üzerinde yaşar. Dağılım fonksiyonu Cantor fonksiyonudur, beklenen değeri $1/2$, varyansı $1/8$'dir (@prop:pspace-cantor-law). Bu, tekil sürekli bir dağılımdır (@def:pspace-singular-law).
- $\mathbb{R}$ üzerindeki her dağılım; bir kesikli, bir mutlak sürekli ve bir tekil sürekli kısmın toplamıdır ve bu kısımlar tektir (@thm:pspace-lebesgue-decomposition-law).
- Kantil dönüşümü $F^{-1}(U)$, düzgün bir $U$ değişkeninden herhangi bir dağılımı örnekler (@alg:pspace-quantile). Tek bir düzgün sayının ikili basamakları sonsuz sayıda oyuncuya dağıtılırsa, istenen dağılımlara sahip bağımsız değişkenlerden oluşan bir dizi elde edilir (@prop:pspace-quantile-sample).
- P3, P1'in ek koşullar altında ispatladığı limit teoremlerini genel olarak ispatlar. Hesaplar aynı kalır ve onların altındaki zemin, N6'nın ölçü teorisidir.
