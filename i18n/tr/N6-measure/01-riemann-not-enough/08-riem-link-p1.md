---
title: "Bağlantı: olasılık da aynısına ihtiyaç duyar"
source: content/N6-measure/01-riemann-not-enough/08-riem-link-p1.md
source_hash: "e81d2e7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümü P1'in Bölüm 1'i ile karşılaştırır ve P1'in bu ciltte ispatlanan sonuçlarını listeler. Sonraki bölümler bu kısma dayanmaz.

## Olasılık da aynısına ihtiyaç duyar {#sec:riem-probability link=P1}

P1, @sec:riem-vitali içindeki engelle $[0, 1)$ üzerinde hilesiz bir çark olarak karşılaşmıştı. @sec:ps-vitali, bir [[vitali-set|Vitali kümesi]] (@def:ps-vitali-set) ile $[0, 1)$'in bütün alt kümeleri üzerinde bu özelliklere sahip hiçbir olasılığın bulunmadığını gösterir (@thm:no-uniform-all-subsets). İspat, @fig:riem-vitali-circle ile gösterilen çember üzerinde @thm:riem-vitali ispatının aynısıdır. Burada $1$ ve $3$ sınırları yerine toplam kütle $1$ alınır.

P1, @sec:riem-plan ile aynı sonuca varmıştı: [[uniform-probability|düzgün olasılık]] yalnızca Borel kümeleri üzerinde tanımlanır ve @thm:uniform-interval-exists bunun orada var olduğunu ve tek olduğunu söyler. P1 bunu ve başka birkaç sonucu ispatlamadan kabul etmişti. Her biri, gereken araçlara sahip bölümün Bağlantı kısmında ispatlanır.

1. Bölüm 3, @thm:uniform-interval-exists teoremini ispatlar: $[0, 1]$'in Borel kümeleri üzerindeki Lebesgue ölçüsü düzgün olasılıktır.
2. Bölüm 2, bir dağılım fonksiyonunun $\mathbb{R}$ üzerinde bir olasılığı belirlediğini (@thm:rv-uniqueness) ve bir ortak dağılım fonksiyonunun ortak dağılımı belirlediğini (@thm:jd-joint-cdf-determines) ve P1, Bölüm 7'deki gruplama iddiasını ispatlar.
3. Bölüm 7, sonsuz yazı tura atmayı (@thm:cp-coin-tossing) ve terimlerinin dağılımları keyfî olarak verilen bağımsız dizileri kurar, ayrıca $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$ kuyruk formülünü ispatlar. Bu formül, bir olasılık için @eq:riem-layer-cake katmanlı pasta formülüdür.
4. Bölüm 5 ve 6, @thm:exp-general-agrees teoremini ve beklenen değerler için monoton yakınsaklığı ispatlar.
5. Bölüm 9, @thm:conditional-expectation-exists teoremini Radon ve Nikodym teoremiyle ispatlar.
6. Bölüm 7 ve 8, büyük sayılar güçlü yasasını (@thm:strong-law) ispatlar.

Bir olasılık, toplam kütlesi $1$ olan bir ölçüdür, bu yüzden Bağlantı kısımları yalnızca çeviri yapar: bir olay ölçülebilir bir kümedir, bir rastgele değişken ölçülebilir bir fonksiyondur, bir beklenen değer bir integraldir.

::: check chk:riem-probability
1. Doğru üzerinde @thm:riem-vitali ispatı hem $1$ hem $3$ sınırlarına ihtiyaç duyarken, çember için ispat neden yalnızca $1$ sınırına ihtiyaç duyar?
2. $1$, $2$ ve $3$ değerlerini her biri $\frac13$ olasılıkla alan bir $X$ rastgele değişkeni için kuyruk formülünü yazın ve kontrol edin.
:::
