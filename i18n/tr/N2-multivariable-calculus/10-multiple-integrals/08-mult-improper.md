---
title: Has olmayan integraller ve Lebesgue integrali
source: content/N2-multivariable-calculus/10-multiple-integrals/08-mult-improper.md
source_hash: "2aeeb753"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün integrali, sınırlı bir küme üzerinde sınırlı bir fonksiyon ister. N1'deki gibi (@def:improper-integral) limitlerle daha ileri gidebiliriz. Bunu yalnızca negatif olmayan fonksiyonlar için yaparız, çünkü orada güvenlidir, ve yalnızca kısaca yaparız.

## Has olmayan integraller

$f \ge 0$, $\mathbb{R}^2$ üzerinde sürekli olsun. $f$'nin $Q_a = [-a, a]^2$ kareleri üzerindeki integralleri $a$ ile birlikte büyür. Sınırlı kalırlarsa $a \to \infty$ iken bir limitleri vardır ve şunu tanımlarız:
$$ \iint_{\mathbb{R}^2} f \, dA = \lim_{a \to \infty} \iint_{Q_a} f \, dA . $$
Daireler de aynı limiti verir. Orijin merkezli, yarıçapı $a$ olan $D_a$ dairesi $Q_a$ içinde yer alır ve $Q_a$ da $D_{a\sqrt2}$ içinde yer alır. $f \ge 0$ olduğundan şu eşitsizlikler geçerlidir:
$$ \iint_{D_a} f \, dA \le \iint_{Q_a} f \, dA \le \iint_{D_{a\sqrt2}} f \, dA , $$
bu yüzden daireler üzerindeki integraller ile kareler üzerindeki integraller aynı limite sahiptir ya da ikisi de sonsuza ıraksar. Aynı akıl yürütme, düzlemi dolduran ve her biri diğer ailenin bir üyesinin içinde kalan herhangi iki artan bölge ailesi için de geçerlidir.

::: example ex:mult-gaussian (Düzlem üzerinde Gauss fonksiyonu)
$f(x, y) = e^{-x^2 - y^2} = e^{-x^2} e^{-y^2}$ olsun. $Q_a$ karesi üzerinde @ex:mult-product şunu verir:
$$ \iint_{Q_a} e^{-x^2 - y^2} \, dA = \Big( \int_{-a}^a e^{-x^2} \, dx \Big)^2 \to \big( \sqrt{\pi} \big)^2 = \pi , $$
bu sonuç N1'deki Gauss integralinden gelir (@thm:gaussian-integral). Yani $\iint_{\mathbb{R}^2} e^{-x^2 - y^2} \, dA = \pi$. Bölüm 11, aynı integrali $D_a$ daireleri üzerinde kutupsal koordinatlarda, işin kolay olduğu yerde hesaplar ve böylece $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ için ikinci bir ispat verir.
:::

Aynı limitler, bir noktanın yakınında sınırsız olan bir fonksiyonu da ele alır. Örneğin orijini çıkarılmış birim daire üzerinde $f(x, y) = (x^2 + y^2)^{-p/2}$ için küçük bir $D_\varepsilon$ dairesini keser ve $\varepsilon \to 0$ yaparız. Bölüm 11, limitin ancak ve ancak $p < 2$ ise sonlu olduğunu gösterir.

::: pitfall pit:mult-improper-sign
Her iki işareti de alan fonksiyonlar için limit, kullandığımız bölgelere bağlı olabilir ve ardışık integraller, @pit:mult-fubini-unbounded içinde görüldüğü gibi birbirinden farklı olabilir. Güvenli durum, mutlak değerinin sonlu bir has olmayan integrali olan fonksiyondur. Bu durumda fonksiyonun kendisinin has olmayan integrali bölgelere bağlı değildir ve ardışık integraller birbiriyle uyuşur. @pit:mult-fubini-unbounded içinde mutlak değerin orijin yakınındaki integrali sonsuzdur.
:::

## Lebesgue integrali neyi değiştirir

Bu bölümün integrali, birkaç değişkenli Riemann integralidir. İnce kenarlı bölgeler üzerindeki sürekli fonksiyonlar için ve bu cilt için yeterlidir. Ama analizde ve olasılıkta önem taşıyan sınırları vardır ve Lebesgue integrali bu sınırları kaldırır. N6 Ölçü cildi onu kurar. İşte nelerin değiştiği.

::: remark rem:mult-lebesgue (Lebesgue integrali)
Lebesgue, kümeleri sonlu sayıda kutu yerine sayılabilir çoklukta kutuyla ölçer. Ölçüsü sıfır olan her küme (@rem:mult-measure-zero) ihmal edilebilir, bu yüzden karenin rasyonel noktalarında 1 olan fonksiyonun integrali 0'dır. Daha fazla kümenin hacmi vardır ve daha fazla fonksiyon integrallenebilirdir. Yukarıdaki fonksiyon bir örnektir: sınırlıdır ama karenin hiçbir noktasında sürekli değildir, bu yüzden @rem:mult-measure-zero içindeki ölçüt gereğince Riemann anlamında integrali yoktur. Limitler iyi davranır: her noktada $f_k \to f$ ise ve $\int g$ sonlu olacak biçimde $|f_k| \le g$ ise $\int f_k \to \int f$ olur. Sınırsız fonksiyonlar ve sınırsız kümeler için ayrı limitlere gerek yoktur. Fubini teoremi, $\mathbb{R}^{m+k}$ üzerindeki her integrallenebilir fonksiyon için geçerlidir ve Tonelli teoremi negatif olmayan fonksiyonlar için her sıraya izin verir. Mathlib bu integrali kullanır. Orada Fubini teoremi `MeasureTheory.integral_prod`, sıra değiştirme ise `MeasureTheory.integral_integral_swap` ile ifade edilir. Kutular üzerindeki sürekli fonksiyonlar için iki integral de aynı sayıyı verir, bu yüzden bu bölümdeki her hesap geçerliliğini korur.
:::

::: check chk:mult-improper
1. $\iint_{\mathbb{R}^2} e^{-x^2 - y^2} \, dA = \pi$ eşitliğini kullanarak $\iint_{\mathbb{R}^2} e^{-(x^2 + 4y^2)} \, dA$ değerini bulun.
2. $\iint_{[1,\infty)^2} \frac{dA}{x^2 y^2}$ integralinin sonlu olduğunu gösterin ve değerini bulun.
:::
