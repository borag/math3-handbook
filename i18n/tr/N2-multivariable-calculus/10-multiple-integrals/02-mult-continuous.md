---
title: Sürekli fonksiyonlar integrallenebilirdir
source: content/N2-multivariable-calculus/10-multiple-integrals/02-mult-continuous.md
source_hash: "e3146630"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[a, b]$ üzerinde sürekli bir fonksiyonun integrallenebilir olduğunun ispatında (@thm:continuous-integrable) tek bir olgu kullanıldı: kompakt bir küme üzerinde sürekli bir fonksiyon düzgün süreklidir. Bu olgu $\mathbb{R}^n$ içindeki her kompakt kümede geçerlidir (@thm:uniform-continuity-rn), bu yüzden ispat kutulara aynen taşınır. Bir sözcüğe daha ihtiyacımız var. Kenar uzunlukları $h_1, \dots, h_n$ olan bir $R$ kutusunun çapı $\operatorname{diam} R = \sqrt{h_1^2 + \dots + h_n^2}$ sayısıdır. Bu sayı, kutunun en uzun köşegeninin uzunluğudur. $R$'nin iki noktası $i$. koordinatta en çok $h_i$ kadar farklıdır, bu yüzden aralarındaki uzaklık en çok $\operatorname{diam} R$ olur.

::: theorem thm:continuous-integrable-box (Kutu üzerinde sürekli fonksiyonlar integrallenebilirdir)
$Q$, $\mathbb{R}^n$ içinde bir kutu olsun ve $f \colon Q \to \mathbb{R}$ sürekli olsun. O zaman $f$, $Q$ üzerinde integrallenebilirdir. Daha kesin olarak, her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki, bütün alt kutularının çapı $\delta$'dan küçük olan her $P$ bölüntüsü için $U(f, P) - L(f, P) \le \varepsilon \, v(Q)$ olur.
:::

::: proof
$Q$ kompakttır, bu yüzden $f$, @thm:extreme-value-rn gereğince $Q$ üzerinde sınırlıdır ve @thm:uniform-continuity-rn gereğince düzgün süreklidir. $\varepsilon > 0$ olsun ve $\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$ koşulunu sağlayan, $Q$ içindeki bütün $\mathbf{x}, \mathbf{y}$ için $|f(\mathbf{x}) - f(\mathbf{y})| < \varepsilon$ olacak biçimde bir $\delta > 0$ seçin. $P$, alt kutularının çapı $\delta$'dan küçük olan bir bölüntü olsun. Her $R$ alt kutusu kompakttır, bu yüzden @thm:extreme-value-rn gereğince $R$ içinde $f(\mathbf{x}) = M_R(f)$ ve $f(\mathbf{y}) = m_R(f)$ olan $\mathbf{x}$ ve $\mathbf{y}$ noktaları vardır. Aralarındaki uzaklık $\delta$'dan küçüktür, bu yüzden $M_R(f) - m_R(f) < \varepsilon$ olur. Dolayısıyla
$$ U(f, P) - L(f, P) = \sum_R \big( M_R(f) - m_R(f) \big) v(R) \le \varepsilon \sum_R v(R) = \varepsilon \, v(Q) , $$
eşitsizliği @lem:mult-volume-sum gereğince geçerlidir. Küçük alt kutulu bölüntüler vardır: her kenarı $k$ eşit parçaya bölün ve $k$'yi $\operatorname{diam} Q / k < \delta$ olacak kadar büyük seçin. $\varepsilon$ keyfî olduğundan, @prop:mult-riemann-criterion gereğince $f$ integrallenebilirdir.
:::

::: lean thm:continuous-integrable-box
:::

İspat, integrallenebilirlikten fazlasını verir. $P$ için her Riemann toplamı $S$ ve integral, $L(f, P)$ ile $U(f, P)$ arasında yer alır, bu yüzden bütün alt kutuların çapı $\delta$'dan küçük olur olmaz şu eşitsizlik geçerlidir:
$$ \Big| S - \int_Q f \Big| \le \varepsilon \, v(Q) $$ {#eq:mult-riemann-sum-error}
Sözle söylersek: sürekli bir fonksiyon için, alt kutular küçüldükçe, içlerinde hangi noktaları seçersek seçelim, Riemann toplamları integrale yakınsar. @sec:mult-cubature bunu integral hesaplamak için kullanır.

## İntegralin kuralları

N1'deki kurallar (@thm:integral-properties) kutularda da aynı ispatlarla geçerlidir.

::: theorem thm:mult-integral-properties (Bir kutu üzerinde integralin özellikleri)
$f$ ve $g$, $Q$ kutusu üzerinde integrallenebilir olsun ve $c$ bir gerçek sayı olsun.

1. $f + g$ ve $cf$ fonksiyonları integrallenebilirdir ve $\int_Q (f + g) = \int_Q f + \int_Q g$ ile $\int_Q cf = c \int_Q f$ olur.
2. $Q$ üzerinde $f \le g$ ise $\int_Q f \le \int_Q g$ olur.
3. $|f|$ fonksiyonu integrallenebilirdir ve $\big| \int_Q f \big| \le \int_Q |f|$ olur.
4. $Q$ üzerinde $m \le f \le M$ ise $m \, v(Q) \le \int_Q f \le M \, v(Q)$ olur.
5. $P$, $Q$'nun bir bölüntüsü ise $f$, $P$'nin her $R$ alt kutusu üzerinde integrallenebilirdir ve $\int_Q f = \sum_R \int_R f$ olur.
:::

::: proof
1'den 3'e kadar olan maddelerin ispatları, aralıklar yerine alt kutular alınarak @thm:integral-properties teoremindeki ispatlardır. 4. madde, 2. maddeden ve @chk:mult-boxes içindeki 2. maddeden çıkar. 5. madde için $\varepsilon > 0$ olsun ve $U(f, P') - L(f, P') < \varepsilon$ olan bir $P'$ bölüntüsü seçin. @lem:mult-refinement gereğince $P'$ yerine onun $P$ ile ortak inceltmesini alabiliriz, yani $P'$ bölüntüsünü $P$'nin bir inceltmesi olarak alabiliriz. $P'$ bölüntüsünün, $P$'nin bir $R$ alt kutusu içinde kalan alt kutuları, $R$'nin bir $P'_R$ bölüntüsünü oluşturur ve
$$ L(f, P') = \sum_R L(f, P'_R) , \qquad U(f, P') = \sum_R U(f, P'_R) . $$
Her $U(f, P'_R) - L(f, P'_R)$ terimi en az 0'dır ve bu terimlerin toplamı $\varepsilon$'dan küçüktür, bu yüzden her terim $\varepsilon$'dan küçüktür ve $f$, $R$ üzerinde integrallenebilirdir. $\int_Q f$ ve $\sum_R \int_R f$ sayılarının ikisi de $L(f, P')$ ile $U(f, P')$ arasında yer alır, bu yüzden aralarındaki fark $\varepsilon$'dan küçüktür. $\varepsilon$ keyfî olduğundan bu sayılar eşittir.
:::

::: lean thm:mult-integral-properties
:::

::: pitfall pit:mult-bounded-needed
@eq:mult-sums içindeki toplamların birer sayı olması için fonksiyonun sınırlı olması gerekir ve sınırlılık integrallenebilirlik için yeterli değildir. $Q = [0, 1]^2$ üzerinde, $x$ ve $y$ ikisi de rasyonel olduğunda $f(x, y) = 1$, aksi hâlde $f(x, y) = 0$ olsun. Her alt kutu her iki türden de nokta içerir, bu yüzden her bölüntü için $L(f, P) = 0$ ve $U(f, P) = 1$ olur ve $f$ integrallenebilir değildir. Bu, @prop:ri-dirichlet içindeki fonksiyonun iki değişkenli hâlidir.
:::

::: example ex:mult-midpoint-sum (Bir Riemann toplamı)
$Q = [0, 1]^2$ üzerinde $f(x, y) = e^{x + y}$ olsun. $Q$'yu kenarı $\frac12$ olan dört kareye bölün ve her karenin merkezini seçin. Merkezlerde $x + y$ değerleri $\frac12$, 1, 1 ve $\frac32$'tür, bu yüzden Riemann toplamı şudur:
$$ \tfrac14 \big( e^{1/2} + 2e + e^{3/2} \big) \approx 2.892 . $$
İntegral, @sec:mult-fubini kısmında gösterileceği gibi $(e - 1)^2 \approx 2.952$'dir, bu yüzden bu kaba toplam bile ona $0.07$'den daha yakındır.
:::

::: check chk:mult-continuous
1. $f$, $Q$ üzerinde sürekli olsun, $f \ge 0$ olsun ve $Q$'nun bir $\mathbf{a}$ noktasında $f(\mathbf{a}) > 0$ olsun. $\int_Q f > 0$ olduğunu gösterin.
2. $Q = [0, 1]^2$ üzerinde $f(x, y) = x^2 + y^2$ olsun. $U(f, P) - L(f, P) \le 0.01$ olması için alt kutular ne kadar küçük olmalıdır? $Q$ üzerinde $|f(\mathbf{x}) - f(\mathbf{y})| \le 2\sqrt2 \lVert \mathbf{x} - \mathbf{y} \rVert$ sınırını kullanın.
:::
