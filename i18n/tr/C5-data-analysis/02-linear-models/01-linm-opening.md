---
title: "Yakıt ve ağırlık"
source: content/C5-data-analysis/02-linear-models/01-linm-opening.md
source_hash: "37036d8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

J. R. Quinlan, yakıt ekonomisini öngören yöntemleri karşılaştırmak için 1970-1982 model yıllarından 398 otomobillik bir tablo kullandı [@quinlan1993]. Bölüm 1 onu Auto MPG adıyla yükledi. Altı otomobilin beygir gücü eksiktir, bu yüzden bölüm boyunca 392 eksiksiz otomobili kullanırız.

$y$ yanıtı, galon başına mil (kısaca mpg) cinsinden yakıt ekonomisidir. Bir otomobilin sabit bir uzaklık için kullandığı yakıt $1/y$ ile orantılıdır ve @sec:linm-diagnostics, hangi ölçeğin doğrusal bir modele daha uygun olduğunu sorar.

## Doğru

@fig:linm-opening, yakıt ekonomisini ağırlığa karşı gösterir. Ağır otomobiller bir galonla daha az mil gider ve örneklem korelasyonu $-0.832$'dir. $i$ otomobilinin 1000 libre cinsinden ağırlığına $x_i$ deyin. S22'nin en küçük kareler doğrusu, noktalara olan düşey uzaklıkların kareleri toplamını en küçük yapan $b_0 + b_1 x$ doğrusudur. Otomobiller için bu doğru şudur:
$$ \hat y = 46.217 - 7.647\, x . $$ {#eq:linm-line}
Yani fazladan her 1000 libre ortalamada galon başına 7.6 mile mal olur ve doğru, 3000 librelik bir otomobil için 23.27 verir. Artıkların kareleri toplamı $\mathrm{RSS} = 7321.2$'dir. $\sum_i (y_i - \bar y)^2 = 23819.0$ toplam kareler toplamına karşı doğru, değişimin şu kesrini açıklar:
$$ R^2 = 1 - \frac{\mathrm{RSS}}{\sum_i (y_i - \bar y)^2} = 0.693 $$
Bu, korelasyonun karesidir.

## Doğrusal modeli anımsayalım

P2 Bölüm 10 bu doğruyu genel bir çerçeveye yerleştirdi. Bir [[linear-regression-model|doğrusal regresyon modeli]] şunu söyler:
$$ y = X \beta + \varepsilon , $$ {#eq:linm-model}
Burada $y \in \mathbb{R}^n$ yanıtları, $X \in \mathbb{R}^{n \times p}$ [[design-matrix|tasarım matrisi]] regresörleri tutar, $\beta \in \mathbb{R}^p$ bilinmez ve $\varepsilon$ hatalarının beklenen değeri 0'dır (@def:ols-design-matrix). Doğru için $X = [\mathbf{1} \ x]$ ve $p = 2$'dir. $X$'in rankı $p$ olduğunda [[least-squares-estimator|en küçük kareler kestiricisi]] şudur:
$$ \hat\beta = (X^{\mathsf T} X)^{-1} X^{\mathsf T} y , $$
Bu, $X^{\mathsf T} X \hat\beta = X^{\mathsf T} y$ [[normal-equations|normal denklemlerinin]] tek çözümüdür (@thm:normal-equations, @thm:ols-estimator-formula).

Uyum değerleri $\hat y = X \hat\beta = H y$'dir; burada $H = X (X^{\mathsf T} X)^{-1} X^{\mathsf T}$ [[hat-matrix|şapka matrisidir]]. P2, $H$'nin simetrik ve idempotent olduğunu ve izinin $p$ olduğunu ispatladı; demek ki $H$, $X$'in sütun uzayı üzerine [[orthogonal-projection|ortogonal izdüşümdür]] (@prop:ols-hat-properties). $r = y - \hat y = (I - H) y$ [[residual|artığı]] sütun uzayının [[orthogonal-complement|ortogonal tümleyenindedir]], bu yüzden $X^{\mathsf T} r = 0$'dır. $X$'in birlerden oluşan bir sütunu varsa artıkların toplamı 0'dır. @exr:linm-lean, tümleyen hakkındaki bu olguyu Lean'de ispatlar.

@eq:linm-model içindeki hiçbir şey, $X$'in sütunlarının ham ölçümler olmasını istemez. Bir sütun, verinin sabit herhangi bir fonksiyonu olabilir; örneğin bir kuvvet, bir logaritma, bir gösterge ya da iki sütunun çarpımı. Model $\beta$'ya göre doğrusal kalır ve P2'nin teorisi yine geçerlidir.

## İki öngörücü

Beygir gücü de yakıt ekonomisini öngörür. Doğrusu $\hat y = 39.936 - 0.1578\, \text{hp}$'dir ve $R^2 = 0.606$'dır; bu, ağırlığınkinden küçüktür. İki öngörücü birlikte ve ağırlık 1000 libre cinsinden alınırsa
$$ \hat y = 45.640 - 5.794\, \text{ağırlık} - 0.0473\, \text{hp} , \qquad \mathrm{RSS} = 6993.8 , \quad R^2 = 0.706 . $$ {#eq:linm-two}
Beygir gücü modele girince ağırlığın katsayısı $-7.65$'ten $-5.79$'a değişir, çünkü ağır otomobillerin motorları büyüktür. Bu katsayı, @eq:linm-two içinde beygir gücü aynı olan otomobilleri karşılaştırır.

## Doğrunun kaçırdıkları

- Uyum iyi hesaplanmalıdır; normal denklemler ise koşul sayısının karesini alır (@sec:linm-computing).
- Bulut bükülür; eğriler, bir fonksiyon tabanında doğrusal modellerdir (@sec:linm-basis).
- Otomobiller üç bölgeden gelir ve bu bölgelerin doğruları farklı olabilir (@sec:linm-categorical).
- Artıkların bir örüntüsü vardır ve yayılımları yakıt ekonomisiyle birlikte büyür (@sec:linm-diagnostics).
- Tek bir kötü değer, bir en küçük kareler uyumunu herhangi bir yere taşıyabilir (@sec:linm-robust).
- Bir alıcı, belli bir ağırlıktaki otomobillerin ortalamasıyla değil, en kötüleriyle ilgilenebilir (@sec:linm-quantile).

::: check chk:linm-opening
1. @eq:linm-line, 4000 librelik bir otomobil için hangi yakıt ekonomisini verir?
2. Sabit terimli bir modelin artıklarının toplamı neden 0'dır?
3. Beygir gücü modele girdiğinde ağırlığın katsayısı neden değişebilir?
:::
