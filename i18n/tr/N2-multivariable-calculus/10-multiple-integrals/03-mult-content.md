---
title: İçeriği sıfır olan kümeler
source: content/N2-multivariable-calculus/10-multiple-integrals/03-mult-content.md
source_hash: "fbf48bd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir disk, bir üçgen ya da bir eğrinin altındaki bölge üzerinde integral almak istiyoruz ve bunların hiçbiri bir kutu değildir. Plan, $D$ bölgesini bir $Q$ kutusuna koymak ve $f$ fonksiyonunu $D$'nin dışında 0 ile genişletmektir. Yeni fonksiyon $D$'nin kenarında sıçrar, bu yüzden sürekli değildir ve @thm:continuous-integrable-box uygulanamaz. Sıçramaların olduğu küme aşağıdaki anlamda küçükse sıçramaların zarar vermediğini göstereceğiz.

::: definition def:content-zero (İçeriği sıfır)
Bir $Z \subseteq \mathbb{R}^n$ kümesi için her $\varepsilon > 0$ verildiğinde şu koşulu sağlayan sonlu sayıda $B_1, \dots, B_k$ kutusu varsa $Z$'nin **içeriği sıfır**dır (content zero) denir:
$$ Z \subseteq B_1 \cup \dots \cup B_k \qquad \text{ve} \qquad v(B_1) + \dots + v(B_k) < \varepsilon . $$
:::

::: lean def:content-zero
:::

$\mathbb{R}^n$ içindeki bir noktanın içeriği sıfırdır: nokta kenarı $s$ olan bir küpün içindedir ve $s$ küçükken $s^n < \varepsilon$ olur. Bu yüzden her sonlu kümenin içeriği sıfırdır. İçeriği sıfır olan bir kümenin her alt kümesinin içeriği sıfırdır. İçeriği sıfır olan kümelerin sonlu bir birleşiminin içeriği sıfırdır: $m$ küme sayısı olmak üzere $j$-inci kümeyi toplam hacmi $\varepsilon/m$'den küçük kutularla örtün. $\mathbb{R}^2$ içinde bir eksene paralel olan bir doğru parçasının içeriği sıfırdır, çünkü bu parça ince bir dikdörtgenin içinde kalır. Aynı biçimde bir kutunun her yüzünün içeriği sıfırdır, dolayısıyla bir kutunun sınırının içeriği sıfırdır.

Tanımda $Z$'nin kutuların iç kısımlarının birleşiminde kalmasını isteyebiliriz. Gerçekten, her $B_j$ kutusunu aynı merkezli, kenarları biraz daha uzun ve hacmi $2 v(B_j)$'den küçük bir kutuyla değiştirin. Yeni kutuların toplam hacmi $2\varepsilon$'dan küçüktür ve iç kısımları $Z$'yi örter.

## Grafiklerin içeriği sıfırdır

Düzlemdeki eğriler başlıca örneklerdir. @fig:mult-content-zero bir grafiğin ince dikdörtgenlerle nasıl örtüleceğini gösteriyor.

::: figure fig:mult-content-zero {fig=n2-content-zero width=0.45}
$f(x) = x^2$ fonksiyonunun $[0, 1]$ üzerindeki grafiği, 8 dikdörtgenle örtülmüş. $[\frac{k-1}{8}, \frac{k}{8}]$ parçasının üzerindeki dikdörtgen, $f$'nin bu parçadaki en küçük değerinden en büyük değerine uzanır. Yükseklikler toplamı $f(1) - f(0) = 1$ eder, dolayısıyla toplam alan $\frac18$'dir. $n$ parçayla toplam alan $\frac1n$ olur.
:::

::: proposition prop:content-zero-graph (Grafiklerin içeriği sıfırdır) {lean="none: the proof needs a partition of the box into small boxes, and it is long"}
$K$, $\mathbb{R}^{n-1}$ içinde bir kutu ve $\varphi \colon K \to \mathbb{R}$ sürekli olsun. O zaman
$$ \Gamma = \{ (\mathbf{x}, \varphi(\mathbf{x})) : \mathbf{x} \in K \} \subseteq \mathbb{R}^n $$
grafiğinin içeriği sıfırdır.
:::

::: proof
$\varepsilon > 0$ olsun. $\varphi$ fonksiyonu kompakt $K$ kümesi üzerinde süreklidir, bu yüzden @thm:continuous-integrable-box gereğince $K$'nin $U(\varphi, P) - L(\varphi, P) < \varepsilon$ olan bir $P$ bölüntüsü vardır. $P$'nin her $S$ alt kutusu için, grafiğin $S$ üzerindeki kısmı şu kutunun içinde kalır:
$$ S \times [m_S(\varphi), M_S(\varphi)] \subseteq \mathbb{R}^n , $$
Bu kutunun hacmi $\big( M_S(\varphi) - m_S(\varphi) \big) v(S)$'dir. $m_S(\varphi) = M_S(\varphi)$ ise bunun yerine küçük bir $\eta > 0$ için $[m_S, m_S + \eta]$ kenarını kullanın. Bu kutular $\Gamma$'yı örter ve toplam hacimleri $U(\varphi, P) - L(\varphi, P) < \varepsilon$ artı en çok $\eta \, v(K)$ olur.
:::

Aynısı diğer koordinatlar üzerindeki grafikler için de geçerlidir, örneğin düzlemde $x = \psi(y)$. Dolayısıyla $x^2 + y^2 = 1$ çemberinin içeriği sıfırdır: çember, $[-1, 1]$ üzerinde $\pm\sqrt{1 - x^2}$ fonksiyonlarının grafiklerinin birleşimidir. Daha genel olarak, sürekli fonksiyonların sonlu sayıda grafiğinin birleşimi olan her eğrinin içeriği sıfırdır. Sonlu sayıda grafikten oluşan $\mathbb{R}^3$ içindeki her yüzey için de aynısı geçerlidir.

## Sıçramaları olan integrallenebilir fonksiyonlar

::: theorem thm:mult-integrable-content-zero (İçeriği sıfır olan bir kümede süreksizlikler) {lean="none: the statement uses integrability by lower and upper sums, which this library has not defined yet"}
$Q$ bir kutu ve $f \colon Q \to \mathbb{R}$ sınırlı olsun. $Q$ içinde $f$'nin sürekli olmadığı noktalar içeriği sıfır olan bir $Z$ kümesi oluştursun. O zaman $f$, $Q$ üzerinde integrallenebilirdir.
:::

::: proof
$Q$ üzerinde $|f| \le M$ ve $\varepsilon > 0$ olsun. $Z$'yi, toplam hacmi $\varepsilon$'dan küçük $B_1, \dots, B_k$ kutularıyla örtün, öyle ki $Z$ bu kutuların iç kısımlarının birleşimi $V$'nin içinde kalsın. $K = Q \setminus V$ kümesi kapalı ve sınırlıdır, dolayısıyla kompakttır. $f$, $K$'nin her noktasında süreklidir, bu yüzden $K$ üzerine kısıtlaması süreklidir ve @thm:uniform-continuity-rn gereğince düzgün süreklidir. $K$ içindeki $\mathbf{x}, \mathbf{y}$ için $\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$ olduğunda $|f(\mathbf{x}) - f(\mathbf{y})| < \varepsilon$ olacak biçimde bir $\delta > 0$ seçin.

$P$, $Q$ kutusunun, alt kutularının çapı $\delta$'dan küçük olan bir bölüntüsü olsun. Ayrıca $P$'nin $Q$'nun her kenarı üzerindeki noktaları, o kenarda bulunan bir $B_j$ kutusunun kenarının her uç noktasını içersin. $P$'nin bir $R$ alt kutusunu alın. Seçilen noktalar sayesinde $R$ ya bir $B_j$ içinde kalır ya da iç kısmı hiçbir $B_j$ ile kesişmez, bu durumda $R$ da $K$ içinde kalır. Birinci türden alt kutuların toplam hacmi en çok $v(B_1) + \dots + v(B_k) < \varepsilon$'dur ve bunların her birinde $M_R(f) - m_R(f) \le 2M$ olur. İkinci türden her alt kutuda, @thm:continuous-integrable-box ispatındaki gibi, $M_R(f) - m_R(f) \le \varepsilon$ olur. Bu nedenle
$$ U(f, P) - L(f, P) \le 2M\varepsilon + \varepsilon \, v(Q) . $$
Bu sayı istediğimiz kadar küçük olabilir, dolayısıyla @prop:mult-riemann-criterion gereğince $f$ integrallenebilirdir.
:::

Aynı bölüntü, ihtiyaç duyduğumuz bir olguyu daha ispatlar. $f$ sınırlıysa ve içeriği sıfır olan bir $Z$ kümesinin dışında $f = 0$ ise $f$ integrallenebilirdir ve $\int_Q f = 0$ olur. Gerçekten, ikinci türden bir alt kutu $Q \setminus V$ içinde kalır, bu yüzden $Z$ ile kesişmez ve üzerinde $f$ sıfırdır. Dolayısıyla $|L(f, P)|$ ve $|U(f, P)|$ en çok $M\varepsilon$ olur.

## Bölgeler üzerinde integraller

::: definition def:jordan-measurable (Jordan ölçülebilir küme)
Sınırlı bir $D \subseteq \mathbb{R}^n$ kümesinin $\partial D$ sınırının (@def:boundary) içeriği sıfırsa bu kümeye **Jordan ölçülebilir** (Jordan measurable) küme denir.
:::

::: lean def:jordan-measurable
:::

@prop:content-zero-graph gereğince disk, üçgen, çokgen ve sürekli iki fonksiyonun grafiği arasında kalan bölge Jordan ölçülebilirdir.

::: definition def:integral-over-region (Bir bölge üzerinde integral)
$D \subseteq \mathbb{R}^n$ Jordan ölçülebilir ve $f \colon D \to \mathbb{R}$ sınırlı olsun. $D$'yi içeren bir $Q$ kutusu seçin ve $f_D \colon Q \to \mathbb{R}$ fonksiyonunu $D$ üzerinde $f$, $Q \setminus D$ üzerinde 0 olarak tanımlayın. $f_D$, $Q$ üzerinde integrallenebilirse $f$, $D$ üzerinde integrallenebilirdir ve
$$ \int_D f = \int_Q f_D . $$
$D$'nin hacmi $v(D) = \int_D 1$'dir. $\mathbb{R}^2$ içinde buna $D$'nin alanı da deriz.
:::

::: lean def:integral-over-region
:::

İntegral kutuya bağlı değildir. $Q \subseteq Q'$, $D$'yi içeren iki kutu ise $Q'$ kutusunun, $Q$'yu alt kutularından biri olarak içeren bir bölüntüsünü alın. $f_D$ fonksiyonu diğer bütün alt kutularda 0'dır, bu yüzden @thm:mult-integral-properties teoreminin 5. maddesi $Q$ üzerinde ve $Q'$ üzerinde aynı integrali verir. Genel olarak iki kutu için, ikisini de, ikisini birden içeren bir kutuyla karşılaştırın.

::: proposition prop:mult-continuous-region (Bölgeler üzerinde sürekli fonksiyonlar)
$D$ Jordan ölçülebilir olsun ve $f$, $D$ üzerinde sınırlı olsun ve $D$'nin her iç noktasında sürekli olsun. O zaman $f$, $D$ üzerinde integrallenebilirdir. Özel olarak $v(D)$ tanımlıdır.
:::

::: proof
$\mathbf{a}$, $Q$'nun bir noktası olsun. $\mathbf{a}$, $D$'nin bir iç noktasıysa $\mathbf{a}$ çevresindeki bir yuvarda $f_D = f$ olur, dolayısıyla $f_D$ fonksiyonu $\mathbf{a}$'da süreklidir. $\mathbf{a}$, $D$'nin kapanışında değilse $\mathbf{a}$ çevresindeki bir yuvarda $f_D = 0$ olur, bu yüzden $f_D$ orada yine süreklidir. $Q$'nun diğer noktaları içeriği sıfır olan $\partial D$ içindedir. Şimdi @thm:mult-integrable-content-zero teoremini uygulayın.
:::

::: lean prop:mult-continuous-region
:::

::: proposition prop:volume-additive (Bölgeler üzerinde toplamsallık)
$D_1$ ve $D_2$ Jordan ölçülebilir olsun ve $D_1 \cap D_2$'nin içeriği sıfır olsun. O zaman $D_1 \cup D_2$ Jordan ölçülebilirdir. $f$, $D_1 \cup D_2$ üzerinde sınırlıysa ve $D_1$ ile $D_2$ üzerinde integrallenebilirse şu eşitlik geçerlidir:
$$ \int_{D_1 \cup D_2} f = \int_{D_1} f + \int_{D_2} f . $$
Özel olarak $v(D_1 \cup D_2) = v(D_1) + v(D_2)$.
:::

::: proof
$D_1 \cup D_2$'nin her sınır noktası $D_1$'in ya da $D_2$'nin bir sınır noktasıdır, bu yüzden $\partial(D_1 \cup D_2)$, içeriği sıfır olan $\partial D_1 \cup \partial D_2$ içinde kalır. $D = D_1 \cup D_2$ olsun. $D$'yi içeren bir $Q$ kutusu üzerinde şu eşitlik geçerlidir:
$$ f_D = f_{D_1} + f_{D_2} - f_{D_1 \cap D_2} . $$
Son fonksiyon sınırlıdır ve içeriği sıfır olan $D_1 \cap D_2$ kümesinin dışında sıfırdır. @thm:mult-integrable-content-zero teoreminden sonraki açıklama gereğince bu fonksiyon integrallenebilirdir ve integrali 0'dır. Kural, @thm:mult-integral-properties teoreminin 1. maddesinden çıkar.
:::

::: lean prop:volume-additive
:::

Demek ki yalnızca bir eğri boyunca kesişen iki bölgenin alanları, beklendiği gibi toplanır. Köşegeniyle kesilen bir kare iki üçgendir ve her birinin alanı karenin alanının yarısıdır.

::: pitfall pit:mult-not-jordan
Sınırlı her küme Jordan ölçülebilir değildir. $D$, $[0, 1]^2$ içinde iki koordinatı da rasyonel olan noktaların kümesi olsun. $[0, 1]^2$'nin her noktası $D$'nin bir sınır noktasıdır, dolayısıyla $\partial D = [0, 1]^2$ olur. Bunun alanı 1'dir, içeriği sıfır değildir. $1_D$ fonksiyonu @pit:mult-bounded-needed içindeki fonksiyondur ve integrallenebilir değildir, bu yüzden $D$'nin bu bölümün anlamında bir alanı yoktur.
:::

::: remark rem:mult-measure-zero (Sıfır ölçü)
Her $\varepsilon > 0$ için $\sum_j v(B_j) < \varepsilon$ olacak biçimde $Z$'yi örten sayılabilir çoklukta $B_1, B_2, \dots$ kutusu varsa $Z$ kümesi sıfır ölçülüdür. $[0, 1]$ içindeki rasyonel sayıların kümesi sıfır ölçülüdür: onları $q_1, q_2, \dots$ diye sıralayın ve $q_j$'yi uzunluğu $\varepsilon / 2^{j+1}$ olan bir aralıkla örtün. Bu kümenin içeriği sıfır değildir. Sonlu sayıda kapalı aralığın birleşimi kapalıdır, bu yüzden $[0, 1]$'in rasyonel sayılarını içeriyorsa bütün $[0, 1]$'i içerir ve uzunlukların toplamı en az 1 olur. Sıfır ölçülü kompakt bir kümenin içeriği, @thm:heine-borel ve @rem:top-open-covers gereğince sıfırdır. Lebesgue, bir kutu üzerinde sınırlı bir fonksiyonun ancak ve ancak süreksizlik noktaları sıfır ölçülü bir küme oluşturuyorsa integrallenebilir olduğunu ispatladı. @thm:mult-integrable-content-zero bu ölçütün ihtiyaç duyduğumuz yarısıdır.
:::

::: check chk:mult-content
1. Köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan üçgenin sınırının içeriğinin sıfır olduğunu gösterin.
2. $D = \{(x, y) : x^2 + y^2 \le 1\}$ olsun ve $x^2 + y^2 < 1$ ise $f(x, y) = 1$, çember üzerinde $f(x, y) = 5$ olsun. $f$, $D$ üzerinde integrallenebilir mi? 5 değeri $\int_D f$ değerini değiştirir mi?
:::
