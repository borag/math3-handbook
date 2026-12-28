---
title: Dizisel ölçüt
source: content/N1-calculus/05-continuity/02-cont-sequential.md
source_hash: "f74402ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:cont-no-limit içindeki $H$ fonksiyonuna dönün: $x < 0$ için $H(x) = 0$ ve $x \ge 0$ için $H(x) = 1$. 0'a $x_n = -1/n$ dizisi boyunca yürüyün: $H(x_n)$ değerleri $0, 0, 0, \dots$ olur ve limit 0'dır. 0'a $y_n = 1/n$ boyunca yürüyün: değerler $1, 1, 1, \dots$ olur ve limit 1'dir. Aynı noktaya giden iki yol iki farklı limit verir ve bu, $H$'nin 0'da limiti olmadığının kısa bir ispatıdır.

Bu fikir genel olarak işe yarar. Bir fonksiyonun limiti, $a$'ya yakın bütün noktalar hakkında aynı anda bir önermedir. Bir dizinin limiti ise $a$'ya giden tek bir yol hakkında bir önermedir. Fonksiyonun limiti ancak ve ancak her yol $L$ veriyorsa $L$'dir.

::: theorem thm:sequential-criterion (Dizisel ölçüt)
$f : D \to \mathbb{R}$ olsun ve $a$, @def:function-limit içindeki gibi olsun. O zaman $\lim_{x \to a} f(x) = L$ eşitliği ancak ve ancak her $n$ için $x_n \ne a$ olan ve $a$'ya yakınsayan, $D$'nin noktalarından oluşan her $(x_n)$ dizisi için $f(x_n) \to L$ ise sağlanır.
:::

::: proof
Önce $\lim_{x \to a} f(x) = L$ olsun ve $(x_n)$, $D$ içinde $x_n \ne a$ ve $x_n \to a$ olan bir dizi olsun. $\varepsilon > 0$ olsun. $f$'nin limiti, $x \in D$ ve $0 < |x - a| < \delta$ olduğunda $|f(x) - L| < \varepsilon$ olacak şekilde bir $\delta > 0$ verir. $x_n \to a$ olduğundan, $n \ge N$ için $|x_n - a| < \delta$ olan bir $N$ vardır ve $x_n \ne a$ olduğundan $0 < |x_n - a|$ olur. Böylece $n \ge N$ için $|f(x_n) - L| < \varepsilon$ olur ve $f(x_n) \to L$ bulunur.

Öbür yön için karşıt tersini ispatlayalım. $x \to a$ iken $f(x)$'in $L$'ye yakınsamadığını varsayalım. O zaman tanım bir $\varepsilon > 0$ için sağlanmaz: bu $\varepsilon$ için hiçbir $\delta$ işe yaramaz. Özellikle her $n \ge 1$ için $\delta = 1/n$ işe yaramaz. Demek ki $D$ içinde şunu sağlayan bir $x_n$ noktası vardır:
$$ 0 < |x_n - a| < \frac1n \quad\text{ve}\quad |f(x_n) - L| \ge \varepsilon . $$
$(x_n)$ dizisi $D$ içindedir, $x_n \ne a$ sağlar ve sıkıştırma teoremi (@thm:squeeze) gereğince $a$'ya yakınsar. Ama $f(x_n)$'in $L$'ye uzaklığı hep en az $\varepsilon$'dur, bu yüzden $f(x_n)$ $L$'ye yakınsamaz.
:::

::: lean thm:sequential-criterion
:::

İspatın ilk yarısı doğrudan bir kontroldür. İkinci yarısı her $n$ için bir $x_n$ ister ve sonsuz sayıda boş olmayan kümenin her birinden bir eleman seçer; bu, F1, Bölüm 10'daki sayılabilir seçimdir. Teoremin iki kullanımı vardır, her yön için bir tane.

::: corollary cor:cont-no-limit-test (Limitin olmadığını gösteren bir test)
$D$ içinde, bütün terimleri $a$'dan farklı olan ve ikisi de $a$'ya yakınsayan $(x_n)$ ve $(y_n)$ gibi iki dizi varsa ve $f(x_n)$ ile $f(y_n)$ farklı limitlere yakınsıyorsa, $\lim_{x \to a} f(x)$ yoktur. $f(x_n)$'in yakınsamadığı böyle bir dizi varsa da aynısı geçerlidir.
:::

::: proof
$\lim_{x \to a} f(x) = L$ ise @thm:sequential-criterion $f(x_n) \to L$ ve $f(y_n) \to L$ verir; oysa bir dizinin limiti tektir (@thm:limit-unique).
:::

::: lean cor:cont-no-limit-test
:::

::: example ex:cont-sequential-no-limit (Limiti olmayan fonksiyonlar)
1. $x \ne 0$ için $g(x) = 1/x$ olsun. $x_n = 1/n$ dizisi 0'a yakınsar ve $g(x_n) = n$ yakınsamaz. Demek ki $g$'nin 0'da limiti yoktur.
2. Dirichlet fonksiyonu, rasyonel $x$ için $D(x) = 1$ ve irrasyonel $x$ için $D(x) = 0$ olarak tanımlanır. $a$ herhangi bir sayı olsun. Rasyonel sayıların yoğunluğuna (@thm:reals-rationals-dense) göre $a < x_n < a + 1/n$ olan rasyonel bir $x_n$ vardır. Aynı biçimde $a < y_n < a + 1/n$ olan irrasyonel bir $y_n$ vardır: $a/\sqrt2 < q < (a + 1/n)/\sqrt2$ olan rasyonel bir $q \ne 0$ alın ve $y_n = q\sqrt2$ olsun; $\sqrt2$ irrasyonel olduğu için $y_n$ de irrasyoneldir. O zaman her $n$ için $D(x_n) = 1$ ve $D(y_n) = 0$ olur, bu yüzden $D$'nin hiçbir noktada limiti yoktur.
3. ($\sin$ kullanır; Bölüm 16 onu tanımlar.) $x \ne 0$ için $s(x) = \sin(1/x)$ olsun. $x_n = 1/(2\pi n + \pi/2)$ boyunca değerler $\sin(2\pi n + \pi/2) = 1$ olur, $y_n = 1/(2\pi n)$ boyunca ise $0$ olur. Demek ki $s$'nin 0'da limiti yoktur. @fig:cont-failures (c) grafiği gösteriyor.
:::

Öbür yön, dizilerle ilgili teoremleri fonksiyonlarla ilgili teoremlere taşır. Bölüm 2'de dizilerin limitleri hakkındaki her olgu, fonksiyonların limitleri hakkında bir olgu verir ve hepsi için ispat aynıdır. $x_n \to a$ olan bir dizi alın, dizilerle ilgili olguyu $f(x_n)$'e uygulayın ve @thm:sequential-criterion kullanın. Sonraki kısım bunu toplamlar, çarpımlar ve oranlar için yapar.

::: remark rem:cont-sequential-variants (Başka limit türleri)
Aynı ispat, @sec:cont-function-limits kısmındaki öbür limitler için de bir dizisel ölçüt verir. Sağdan tek yönlü limit için $x_n > a$ olan dizileri kullanın. Sonsuzda limit için $x_n \to \infty$ olan dizileri kullanın; ispatın ikinci yarısında $|x_n - a| < 1/n$ yerine $x_n > n$ seçin. $\lim_{x \to a} f(x) = \infty$ için sonuç $f(x_n) \to \infty$ olur (@def:tends-to-infinity).
:::

::: pitfall pit:cont-one-sequence
Bir limiti ispatlamak için tek bir dizi yetmez. $x_n = 1/n$ boyunca Dirichlet fonksiyonunda her $n$ için $D(x_n) = 1$ olur, yani $D(x_n) \to 1$, ama $D$'nin 0'da limiti yoktur. Ölçüt, $a$'ya yakınsayan her diziyi ister. $f$'yi $k = 1, 2, 3, \dots$ için $a + 10^{-k}$ noktalarında hesaplayan bir bilgisayar tek bir diziyi test eder. Bu yüzden tablosu bir limitin varlığına işaret eder, ama hiçbir zaman ispat olmaz.
:::

::: check chk:cont-sequential
1. $\lim_{x \to 0} \dfrac{|x|}{x}$ limitinin olmadığını iki dizi kullanarak gösterin.
2. $f(x) = x^2$ fonksiyonunun 3'te limiti 9'dur. @thm:sequential-criterion, $f(3 + (-1)^n/n)$ hakkında ne söylüyor?
3. Öbür yönün ispatında $x_n \ne a$ olması neden gerekir? Bu, @def:function-limit içindeki hangi koşulu kullanır?
:::
