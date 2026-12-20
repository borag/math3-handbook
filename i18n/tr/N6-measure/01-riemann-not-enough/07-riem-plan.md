---
title: Cildin planı
source: content/N6-measure/01-riemann-not-enough/07-riem-plan.md
source_hash: "6e42c093"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım onarımı bölüm bölüm ortaya koyar ve cildin ulaşmaya çalıştığı teoremi verir.

## Bazı kümeleri ölçün, hepsini değil

@sec:riem-vitali bir yol açık bıraktı: uzunluğu, öteleme altında değişmezliği ve sayılabilir toplamsallığı koruyun, ama her kümeyi ölçmekten vazgeçin. Ölçülen kümeler yine de limitlerin kullandığı her işleme izin vermelidir. Limitlerin dilimleri sayılabilir birleşimlerdir (@eq:riem-union-of-slices) ve $\{f \le t\}$ kümesi $\{f > t\}$ kümesinin tümleyenidir. Bu yüzden ölçülen kümeler aralıkları içermeli, tümleyenler ve sayılabilir birleşimler altında kapalı olmalıdır. Bölüm 2 böyle bir topluluğa $\sigma$-cebir der. $\sigma$, “sayılabilir toplamlar” içindir. Bölüm 2 böyle bir topluluk üzerinde tanımlı, sayılabilir toplamsal bir fonksiyona da ölçü der. Aralıkları içeren en küçük $\sigma$-cebir, Borel kümeleri topluluğudur. Bu topluluk, bu bölümde karşılaştığımız her kümeyi içerir. Yalnızca Vitali kümesi ve @sec:riem-paradoxes içindeki parçalar dışarıda kalır. İçerdiği kümeler şunlardır: $\mathbb{Q}$, @prop:riem-level-sets-open içindeki $\{f > t\}$ açık kümeleri, şişman Cantor kümesi ve @sec:riem-length içindeki $U$ kümesi.

## Yol

Bölümler adımları şu sırayla atar.

| Adım | Neyi onarır | Bölüm |
| --- | --- | --- |
| $\sigma$-cebirler ve ölçüler | limitlerin ürettiği kümelerin büyüklükleri | 2 |
| Lebesgue ölçüsü | Borel kümelerinde uzunluk, L1 ile L3 birlikte | 3 |
| ölçülebilir fonksiyonlar | dilimleri ölçülen fonksiyonlar | 4 |
| Lebesgue integrali | kesin hâle getirilmiş Lebesgue toplamları | 5 |
| yakınsaklık teoremleri | @thm:riem-limit-not-integrable | 6 |
| Fubini-Tonelli | dilimlerden alanlar, @eq:riem-layer-cake | 7 |
| $L^p$ uzayları | @thm:riem-not-complete | 8 |
| Radon-Nikodym | ölçülerin yoğunlukları | 9 |
| türev alma | Volterra'nın fonksiyonu, @rem:riem-volterra | 10 |
| değişken değiştirme | pürüzsüz dönüşümler altında integraller | 11 |
| Riesz temsili | fonksiyonel olarak ölçüler | 12 |
| Hausdorff ölçüsü | fraktal kümelerin büyüklükleri | 13 |

## Varış noktası

Cilt, ana çizgisini Bölüm 10'da ortalamalar hakkında bir teoremle bitirir. @fig:riem-milestone en basit durumu gösteriyor. $f = \mathbf{1}_{[0, 1]}$ olsun ve $h > 0$ için şunu tanımlayalım:
$$ A_h f(x) = \frac{1}{2h} \int_{x - h}^{x + h} f = \frac{|[x - h, x + h] \cap [0, 1]|}{2h} , $$
Bu, $f$'nin $x$ çevresindeki yarı genişliği $h$ olan pencere üzerindeki ortalamasıdır. $x = \frac12$ noktasında $h \le \frac12$ olur olmaz pencere $[0, 1]$ içinde kalır, bu yüzden $A_h f(\frac12) = 1$ olur. $x = -\frac14$ noktasında $h < \frac14$ olur olmaz pencere $[0, 1]$'i kaçırır, bu yüzden $A_h f(-\frac14) = 0$ olur. $x = 0$ noktasında, $h \le 1$ olan her pencerenin yarısı $[0, 1]$ içinde yer alır, bu yüzden $A_h f(0) = \frac12$ olur.

::: figure fig:riem-milestone {fig=n6-riem-milestone width=0.95}
Solda: $f = \mathbf{1}_{[0, 1]}$ ve eksenin altında $x = -\frac14$, $0$ ve $\frac12$ çevresinde yarı genişliği $h = 0.2$ olan pencereler. Sağda: aynı üç nokta için $A_h f(x)$ ortalamalarının $h$'ye göre grafiği. $h \to 0$ iken ortalamalar $0 = f(-\frac14)$ değerine, $1 = f(\frac12)$ değerine ve $f(0) = 1$ olan $x = 0$ sıçramasında $\frac12$ değerine yakınsar.
:::

Ortalamalar, $0$ ve $1$ sıçramaları dışında her yerde $f(x)$'i geri verir. Bu iki nokta sıfır ölçülü bir küme oluşturur. Varış noktası teoremi, her integrallenebilir fonksiyon için olanın bu olduğunu söyler.

::: remark rem:riem-milestone (Lebesgue'in türev alma teoremi)
$\mathbb{R}$ üzerindeki her Lebesgue integrallenebilir $f$ fonksiyonu için şu eşitlik geçerlidir:
$$ \lim_{h \to 0} \frac{1}{2h} \int_{x - h}^{x + h} f = f(x) \qquad \text{şu değerlerin hemen hepsi için: } x . $$
Bölüm 10 bunu Hardy ve Littlewood'un maksimal fonksiyonuyla ispatlar. Bu, Lebesgue integrali için analizin temel teoremini verir: $F(x) = \int_a^x f$ ise hemen her yerde $F' = f$ olur. Türevi sınırlı olan bir $F$ fonksiyonu için, örneğin @rem:riem-volterra içindeki Volterra fonksiyonu için, $\int_a^b F' = F(b) - F(a)$ olur. Burada var olmayan Riemann integralinin yerini Lebesgue integrali alır.
:::

Dirichlet fonksiyonu için ortalamalar $0$'dır ve her irrasyonel $x$ için $D(x)$ değerine yakınsar.

::: check chk:riem-plan
1. $f = \mathbf{1}_{[0, 1]}$ ve $0 < h \le 1$ için $A_h f(1)$ değerini hesaplayın.
2. @sec:riem-limits içindeki üç eksikliğin her birine hangi bölüm cevap verir?
3. Her $t$ için $\{D > t\}$ kümesi bir Borel kümesi midir? Bu küme nedir?
:::
