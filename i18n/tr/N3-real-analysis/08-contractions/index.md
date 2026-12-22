---
title: Büzülme dönüşümü ilkesi ve kullanımları
source: content/N3-real-analysis/08-contractions/index.md
source_hash: "60a9647f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analizdeki pek çok denklem $x = f(x)$ biçimindedir. Burada bilinmeyen $x$ bir sayı, bir vektör, bir fonksiyon ya da bir küme olabilir. Bir çözüm, $f$ fonksiyonunun bir sabit noktasıdır. $f$ noktaları sabit bir çarpanla birbirine yaklaştırıyorsa basit bir yöntem çözümü bulur: herhangi bir yerden başlayın ve $f$ fonksiyonunu tekrar tekrar uygulayın. @fig:cmap-opening içinde kosinüsün $[0, 1]$ üzerindeki yinelemeleri bir sarmal çizer ve grafiğin köşegenle kesiştiği tek noktaya yakınsar.

::: figure fig:cmap-opening {fig=n3-cmap-opening width=0.6}
$x_0 = 0$ noktasından başlayan $x_{n+1} = \cos x_n$ yinelemeleri. Dikey bir adım $x_n$ noktasından grafiğe gider, yatay bir adım ise köşegene, $x_{n+1}$ noktasına geri döner. Her adımın boyu bir öncekinin en çok $\sin 1 \approx 0.84$ katıdır ve sarmal $p \approx 0.739$ sabit noktasına kapanır.
:::

N1 bu yöntemi kapalı bir aralıkta ispatladı. İspat yalnızca uzaklığı ve doğrunun tamlığını kullandı, bu yüzden her tam metrik uzayda işe yarar. Bu, Banach'ın büzülme dönüşümü ilkesidir. Bölüm onu hata için iki sınırla ispatlar, sonra önceki bölümlerin tam uzaylarında uygular.

Operatörlerin bir Banach uzayında bu ilke, $T$ küçük olduğunda $I - T$ operatörünü tersine çeviren Neumann serisini, $\mathbb{R}^n$ içinde ise doğrusal denklem sistemleri için Jacobi yinelemesini verir. $C[a, b]$ içinde integral denklemlerini ve onlarla birlikte $y' = f(t, y)$, $y(a) = y_0$ başlangıç değer problemini çözer. Ağırlıklı bir norm, integral operatörünü bütün aralıkta bir büzülme yapar, bu yüzden $f$'nin $y$ değişkenine göre bir Lipschitz fonksiyonu olduğu her yerde çözüm vardır. Aynı sınırlar, çözümün veriye sürekli bağlı olduğunu gösterir.

Son uygulama kümeler üzerinedir. Tam bir uzayın boş olmayan kompakt kümeleri, Hausdorff uzaklığıyla tam bir uzay oluşturur. Sonlu bir büzülme ailesi bu uzayda tek bir büzülme gibi etki eder ve sabit noktası Cantor kümesi, Sierpiński üçgeni ya da bir eğrelti otu gibi bir fraktaldır. Bölüm, büzülmeden değil, kompaktlıktan ve bağlantılılıktan gelen sabit noktalarla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün büzülme olduğunu kontrol etmek ve hata için bir önsel ya da bir sonsal sınırla yineleme yoluyla sabit noktasını bulmak;
- $I - T$ operatörünü Neumann serisiyle tersine çevirmek ve köşegen baskın bir doğrusal denklem sistemini Jacobi yinelemesiyle çözmek;
- Fredholm ve Volterra integral denklemlerini yineleme yoluyla çözmek;
- Picard-Lindelöf teoremini ağırlıklı bir normla bütün aralıkta ispatlamak ve verideki bir değişimin etkisi için bir üst sınır bulmak;
- Hausdorff uzaklıklarını hesaplamak ve yinelenen bir fonksiyon sisteminin çekicisini bulmak;
- bir çekiciyi bir programla, kaos oyunuyla ve kümelerin yinelenmesiyle çizmek.

## Ön koşullar

Bölüm 3'ten tam uzayları ve bir Cauchy dizisinin geometrik adımlarını bilmeniz gerekir (@def:cmpl-complete, @prop:cmpl-geometric-steps, @thm:cmpl-closed-subspace). Bölüm 4 ve 5'ten kompakt kümeleri, tümüyle sınırlılığı ve Lipschitz dönüşümlerini bilmeniz gerekir (@def:cpt-compact, @cor:cpt-closed-totally-bounded, @thm:mcont-compact-image, @def:mcont-lipschitz). Bölüm 7'den Banach uzaylarını, $L(V)$ uzayını ve integral operatörlerini bilmeniz gerekir (@def:nsp-banach-space, @thm:nsp-ck-banach, @thm:nsp-absolute-series, @thm:nsp-bounded-continuous, @sec:nsp-operators). N1'den bir aralıkta sabit noktaları, yamuk kuralını ve Grönwall eşitsizliğiyle başlangıç değer problemini bilmeniz gerekir (@thm:contraction-fixed-point, @thm:trapezoidal-error, @thm:picard-lindelof, @thm:gronwall).
