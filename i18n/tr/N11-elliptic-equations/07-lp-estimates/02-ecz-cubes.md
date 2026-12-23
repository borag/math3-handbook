---
title: "Durma küpleri"
source: content/N11-elliptic-equations/07-lp-estimates/02-ecz-cubes.md
source_hash: "5685ccd6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kesin, bakın, durun

Bu bölümde bir *küpün* kenarları eksenlere paraleldir. Bir $Q$ küpü için $f_Q = \frac{1}{|Q|} \int_Q f \, dx$, $f$'nin ortalaması olsun.

$f$ bir $Q_0$ küpü üzerinde integrallenebilir olsun ve $t$, $|f|$'nin ortalamasının üstünde bir yükseklik olsun. $Q_0$'ı $2^n$ eşit küpe kesin. Her birine bakın: $|f|$'nin bu küp üzerindeki ortalaması $t$'nin üstündeyse durun ve küpü saklayın. Değilse onu yeniden kesin. Sonsuza kadar sürdürün.

Duran bir küpün ortalaması $t$'nin üstündedir, ama çok üstünde değildir. Kesildiği küp durmamıştır. Demek ki oradaki ortalama en çok $t$ idi ve hacmin $\frac{1}{2^n}$'lik bir parçası onu en çok $2^n t$'ye yükseltebilir. Hiçbir durma küpünde olmayan bir noktada bütün ortalamalar limitte en çok $t$'dir. Demek ki orada $|f| \le t$'dir. Duran küpler $f$'nin $t$ yüksekliğindeki **durma küpleri**dir (stopping cubes). @fig:ecz-cubes onları düzlemdeki bir fonksiyon için gösteriyor.

::: figure fig:ecz-cubes {fig=n11-ecz-cubes width=0.95}
Birim kare üzerindeki tek bir fonksiyonun iki yükseklikteki durma küpleri. Fonksiyon iki noktanın yakınında ve bir yay boyunca büyüktür; koyu, büyük demektir. (a) $t = 2$. (b) $t = 5$. Daha büyük yükseklikteki her küp, daha küçük yükseklikteki bir küpün içindedir.
:::

::: lemma lem:ecz-stopping-cubes (Durma küpleri)
$Q_0$ bir küp, $f \in L^1(Q_0)$, $t > 0$ ve $t \ge |f|_{Q_0}$ olsun ya da $Q_0 = \mathbb{R}^n$, $f \in L^1(\mathbb{R}^n)$ ve $t > 0$ olsun. $Q_0$'da, ortak iç noktaları olmayan ve şunu sağlayan sayılabilir çoklukta $Q_1, Q_2, \dots$ küpü vardır:
$$ t < |f|_{Q_k} \le 2^n t \quad \text{şunların hepsi için: } k , \qquad |f| \le t \quad \text{hemen her yerde, şunun dışında: } \textstyle\bigcup_k Q_k . $$ {#eq:ecz-stop}
Özellikle
$$ \sum_k |Q_k| \le \frac1t \int_{\bigcup Q_k} |f| \, dx \le \frac{\lVert f \rVert_1}{t} . $$ {#eq:ecz-stop-volume}
Ayrıca $f = g + b$'dir; burada küplerin dışında $g = f$ ve $Q_k$ üzerinde $g = f_{Q_k}$'dir. Bu fonksiyonlar şunu sağlar:
$$ |g| \le 2^n t \ \text{\ hemen her yerde} , \qquad \lVert g \rVert_1 \le \lVert f \rVert_1 , \qquad \int_{Q_k} b \, dx = 0 , \qquad \lVert b \rVert_1 \le 2 \lVert f \rVert_1 . $$ {#eq:ecz-split}
:::

::: proof
*Başlangıç.* $Q_0 = \mathbb{R}^n$ için uzayı, hacimleri en az $\lVert f \rVert_1 / t$ olan eşit küplerle örtün. $|f|$'nin bunların her biri üzerindeki ortalaması en çok $t$'dir. Demek ki her birini $Q_0$ olarak ele alabiliriz.

*Küpler.* Yukarıdaki gibi kesin ve durun. Her $Q$ durma küpü, $|f|_{Q'} \le t$ olan bir $Q'$ küpünden kesilmiştir. Demek ki
$$ t < |f|_Q \le \frac{1}{|Q|} \int_{Q'} |f| \, dx = 2^n |f|_{Q'} \le 2^n t . $$
Bütün adımlarda birlikte sayılabilir çoklukta küp vardır ve iki durma küpünün ortak iç noktası yoktur.

*Dışarısı.* $x$ hiçbir durma küpünde olmasın. O zaman $x$ her $m$ adımının bir $Q^{(m)}$ küpündedir ve $|f|_{Q^{(m)}} \le t$'dir. Bu küpler $x$'e iyi biçimde büzülür. $x$, $|f|$'nin bir Lebesgue noktasıysa ortalamalar @prop:ldiff-nicely gereğince $|f(x)|$'e yakınsar, dolayısıyla $|f(x)| \le t$'dir. Hemen her nokta bir Lebesgue noktasıdır (@thm:ldiff-lebesgue-differentiation).

*Hacim ve ayırma.* $|Q_k| < \frac1t \int_{Q_k} |f| \, dx$'i $k$ üzerinden toplayın. $Q_k$ üzerinde $|g| = |f_{Q_k}| \le |f|_{Q_k} \le 2^n t$ ve $\int_{Q_k} |g| \, dx \le \int_{Q_k} |f| \, dx$'tir. $b = f - f_{Q_k}$'nin $Q_k$ üzerindeki integrali $0$'dır.
:::

$g$ parçası *iyi* parçadır. Sınırlıdır ve hâlâ integrallenebilirdir, dolayısıyla $L^2$'dedir ve
$$ \lVert g \rVert_2^2 \le 2^n t \, \lVert f \rVert_1 . $$ {#eq:ecz-good-l2}
$b$ parçası *kötü* parçadır. Büyük olabilir, ama ölçüsü küçük bir küme üzerinde yaşar ve her küp üzerindeki ortalaması $0$'dır (@fig:ecz-split). İyi parça $L^2$'deki teoriye gider. Kötü parça için, ortalaması $0$ olan bir fonksiyonun pürüzsüz bir çekirdeğe karşı toplamının neredeyse birbirini götürdüğünü kullanırız.

::: figure fig:ecz-split {fig=n11-ecz-split width=0.95}
$(0, 1)$ üzerindeki bir fonksiyonun $t = 1$ yüksekliğinde (kesikli) ayrılması. (a) $f$, durma aralıkları gölgeli. (b) En çok $2t$ olan $g$ iyi parçası. (c) Her durma aralığı üzerindeki integrali $0$ olan $b$ kötü parçası.
:::

::: example ex:ecz-root (Tek bir aralık)
$Q_0 = (0, 1)$ üzerinde $f(x) = x^{-1/2}$ ve $t = 2$ olsun. $f$'nin $(0, a)$ üzerindeki ortalaması $2 a^{-1/2}$'dir. $a = 1$ için bu $2 = t$'dir, dolayısıyla başlayabiliriz. Birinci kesim, ortalaması $2\sqrt2 \approx 2.83 > 2$ olan $(0, \frac12)$'yi verir. Bu aralık durur. $(\frac12, 1)$'de $f \le \sqrt2$'dir, dolayısıyla orada hiçbir şey durmaz. Tek bir durma aralığı vardır, $(0, \frac12)$. İyi parça onun üzerinde $2\sqrt2$, geri kalanda $x^{-1/2}$'dir ve $2\sqrt2 \le 2t = 4$'tür.
:::

Örnekte $|f| > t$ olan küme $(0, \frac14)$'tür ve durma aralığının uzunluğu bunun iki katıdır. Genel resim budur. Durma küpleri $\{ |f| > t \}$'yi, sıfır ölçülü bir küme farkıyla, örter ve daha büyük olabilirler, çünkü küplerde $t$'ye yakın bir ortalama için yer olmalıdır. Sabitler farkıyla, $f$'nin maksimal fonksiyonunun büyük olduğu kümedirler (@exr:ecz-cubes-maximal).

::: check chk:ecz-cubes
1. $(0, \frac12)$'nin gösterge fonksiyonunun $(0, 1)$ üzerinde, $\frac12$ ve $\frac34$ yüksekliklerindeki durma aralıklarını bulun.
2. @ex:ecz-root örneğinde $t = 4$ alın. Hangi aralık durur?
3. @lem:ecz-stopping-cubes neden bir $Q_0$ küpü için $t \ge |f|_{Q_0}$ gerektirir?
4. $s < t$ olsun. $t$ yüksekliğindeki her durma küpünün $s$ yüksekliğindeki bir durma küpünün içinde olduğunu gösterin.
:::
