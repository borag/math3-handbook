---
title: Sırada ne var
source: content/N3-real-analysis/13-lebesgue/07-leb-next.md
source_hash: "b7bd7370"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:leb-riesz-integral içindeki integral, Riemann integralini genişletir. Yerini limit teoremleriyle kazanır ve bu kısım o teoremleri ispatsız verir. İspatlar @thm:leb-monotone-lemmas içindeki iki lemmayı bir kez daha kullanır, bu kez basamak fonksiyonları yerine üst fonksiyonlar için. İspatlar, aynı integrali bir ölçüden kuran, ölçü ve integral konulu N6 cildine aittir.

## İntegral işareti altında limitler

::: theorem thm:leb-monotone-convergence (Monoton yakınsaklık)
$[a, b]$ üzerinde, hemen her yerde $f_1 \le f_2 \le \dots$ olan ve integralleri sınırlı olan Lebesgue integrallenebilir fonksiyonlar verilsin. O zaman $(f_n(x))$ hemen her $x$ için Lebesgue integrallenebilir bir $f$ fonksiyonuna yakınsar ve şu eşitlik geçerlidir:
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b f_n . $$
:::

::: theorem thm:leb-dominated-convergence (Baskın yakınsaklık)
$f_n$, $[a, b]$ üzerinde Lebesgue integrallenebilir fonksiyonlar olsun ve hemen her yerde $f_n \to f$ olsun. “hemen her yerde $|f_n| \le g$” koşulunu her $n$ için sağlayan, Lebesgue integrallenebilir bir $g$ fonksiyonu olduğunu varsayın. O zaman $f$ Lebesgue integrallenebilirdir ve şu eşitlik geçerlidir:
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b f_n . $$
:::

::: lean thm:leb-dominated-convergence
:::

Riemann integrali için Bölüm 7, limit ile integralin yerini düzgün yakınsaklık altında değiştirmişti (@prop:nsp-integral-limit). Lebesgue integrali ise yalnızca hemen her yerde yakınsaklığı ve bir sınırı ister. Örneğin $\mathbf 1_{S_k}$ azalarak $\mathbf 1_S$'ye yakınsar, hepsi $1$ ile sınırlıdır ve $\frac12 + 2^{-k-1}$ integralleri $\frac12 = \int_0^1 \mathbf 1_S$ değerine yakınsar. $g$ sınırı atlanamaz: $f_n = n \mathbf 1_{(0, 1/n)}$ fonksiyonları $[0, 1]$ içindeki her noktada $0$'a yakınsar, ama her $n$ için $\int_0^1 f_n = 1$ olur.

## Tamlık

Lebesgue integrallenebilir fonksiyonlar için $d_1(f, g) = \int_a^b |f - g|$ tanımlıdır ve @sec:leb-almost-everywhere içinde olduğu gibi, hemen her yerde eşit olan fonksiyonların sınıfları üzerinde bir metriktir. Bu sınıfların uzayı $L^1[a, b]$ ile yazılır.

::: theorem thm:leb-l1-complete ($L^1$ uzayı tamdır)
$d_1$ metriğiyle $L^1[a, b]$ uzayı tamdır ve basamak fonksiyonlarının sınıfları onda yoğundur. Yani $L^1[a, b]$, basamak fonksiyonlarının $d_1$ uzaklığıyla tamlamasıdır.
:::

::: lean thm:leb-l1-complete
:::

Bu, @prop:leb-l1-not-complete sorusunu yanıtlar. $(\mathbf 1_{S_k})$ Cauchy dizisinin $L^1[0, 1]$ içinde limiti $\mathbf 1_S$'dir. @thm:cmpl-completion-exists gereğince bir metrik uzayın herhangi iki tamlaması izometriktir. Demek ki hemen her yerde eşit olanlar bir sayılırsa, Lebesgue integrallenebilir fonksiyonlar, basamak fonksiyonlarının soyut tamlamasıdır ve integral süreklilikle genişletilmiştir. Riemann integrallenebilir fonksiyonlar ikisinin arasında yer alır ve tam değildir. @exr:leb-l1-complete, @thm:leb-l1-complete için @thm:leb-monotone-convergence kullanan bir ispatın ana hatlarını verir.

## Ölçü

Gösterge fonksiyonu Lebesgue integrallenebilir olan bir $A \subseteq [a, b]$ kümesinin Lebesgue ölçüsü şu sayıdır:
$$ \lambda(A) = \int_a^b \mathbf 1_A $$
Bir aralığın ölçüsü uzunluğudur, sıfır ölçülü bir kümenin ölçüsü $0$'dır ve şişman Cantor kümesinin ölçüsü $\frac12$'dir. Ölçü sayılabilir toplamsaldır: $A_1, A_2, \dots$ ayrık ise $\lambda(\bigcup_n A_n) = \sum_n \lambda(A_n)$ olur. Bu, @thm:leb-monotone-convergence teoreminin gösterge fonksiyonlarının kısmi toplamlarına uygulanmasından çıkar.

Ölçüyle, integral tanım kümesi yerine görüntü kümesini dilimleyerek hesaplanabilir. Lebesgue integralini bu biçimde anlatmıştı. $f$'nin değerlerini kapsayan $y_0 < y_1 < \dots < y_m$ düzeylerini seçin ve şu toplamı kurun:
$$ \sum_{i = 1}^{m} y_{i-1} \, \lambda \big( \{ x : y_{i-1} \le f(x) < y_i \} \big) . $$
Düzey kümelerinin ölçüsü olan sınırlı bir $f$ için, en büyük $y_i - y_{i-1}$ farkı $0$'a yakınsarken bu toplamlar $\int_a^b f$ değerine yakınsar. @fig:leb-slicing iki dilimleme yolunu karşılaştırıyor. N6 cildi ölçüden başlar. Ölçülebilir kümeleri ve fonksiyonları tanımlar ve uzunluktan başka ölçülere göre integral alır. Bunlara örnek, Bölüm 12'deki integratörlerin Lebesgue-Stieltjes ölçüleridir. P1 cildindeki yoğunluklu olasılık da aynı integrali kullanır.

::: figure fig:leb-slicing {fig=n3-leb-slicing width=0.9}
(a) Riemann integrali tanım kümesini parçalara böler ve her parçada $f$'nin bir değerini kullanır. (b) Lebesgue integrali görüntü kümesini $y_i$ düzeylerinde keser ve $y_{i-1} \le f < y_i$ olan noktaların kümesini ölçer. Bu kümenin üzerindeki çubukların yüksekliği $y_{i-1}$'dir. En yüksek iki düzey arasında küme iki aralığın birleşimidir ve eksen üzerinde işaretlenmiştir.
:::

@fig:leb-integrable-classes, bölümün örneklerini şimdiye kadar tanıdığımız fonksiyon sınıflarına yerleştiriyor.

::: figure fig:leb-integrable-classes {fig=n3-leb-integrable-classes width=0.75}
$[0, 1]$ üzerindeki fonksiyon sınıfları: sürekli fonksiyonlar, Riemann integrallenebilir fonksiyonların içindedir; onlar da Lebesgue integrallenebilir fonksiyonların içindedir. Thomae fonksiyonu ve basamak fonksiyonları Riemann integrallenebilirdir ve sürekli değildir. Şişman Cantor kümesinin gösterge fonksiyonu, Dirichlet fonksiyonu ve $x^{-1/2}$ Lebesgue integrallenebilirdir ve Riemann integrallenebilir değildir. $0$ noktasında değeri $0$ olan $1/x$ fonksiyonu Lebesgue integrallenebilir değildir.
:::

::: check chk:leb-next
1. İntegrali hesaplamadan $\lim_{n \to \infty} \int_0^1 x^n \, dx$ değerini bulmak için @thm:leb-dominated-convergence teoremini kullanın.
2. $f_n = n \mathbf 1_{(0, 1/n)}$ dizisi için $|f_n| \le g$ eşitsizliğini her $n$ için sağlayan integrallenebilir bir $g$ fonksiyonu neden yoktur?
3. $[0, 1]$ içindeki irrasyonel sayılar kümesinin $\lambda$ değeri nedir?
:::
