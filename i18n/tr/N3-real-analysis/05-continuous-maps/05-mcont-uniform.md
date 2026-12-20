---
title: Düzgün süreklilik ve Lipschitz dönüşümleri
source: content/N3-real-analysis/05-continuous-maps/05-mcont-uniform.md
source_hash: "e6947411"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:mcont-continuous içinde $\delta$ sayısı $x$ noktasına bağlı olabilir. $(0, 1]$ üzerinde $1/x$ fonksiyonu süreklidir ve $0$ yakınında aynı $\varepsilon$ için gittikçe daha küçük $\delta$ ister. Bölüm 3'te, bütün noktalarda ortak bir $\delta$'nın işe yaradığı dönüşümlerle karşılaşmıştık ve dönüşümleri tamlamaya genişletmek için onları kullanmıştık (@thm:cmpl-extension). Bu kısım onları inceler.

::: definition def:mcont-uniformly-continuous (Düzgün sürekli dönüşüm)
Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $f \colon X \to Y$ dönüşümüne **düzgün sürekli dönüşüm** (uniformly continuous map) denir:
$$ d_Y(f(x), f(y)) < \varepsilon \quad \text{şu koşulu sağlayan her } x, y \in X \text{ için: } d_X(x, y) < \delta . $$
:::

::: lean def:mcont-uniformly-continuous
:::

Süreklilikten tek fark, sözcüklerin sırasıdır. Süreklilik şunu söyler: her $x$ ve her $\varepsilon$ için bir $\delta$ vardır. Düzgün süreklilik şunu söyler: her $\varepsilon$ için bütün $x$'ler için işe yarayan bir $\delta$ vardır. Bir aralık üzerindeki gerçek fonksiyonlar için bu, N1'deki @def:uniformly-continuous tanımıdır. Düzgün sürekli bir dönüşüm süreklidir.

İki dizi, bir dönüşümün düzgün sürekli olmadığını gösterir. Bir $\varepsilon > 0$ ve $d(x_n, y_n) \to 0$ ile $d(f(x_n), f(y_n)) \ge \varepsilon$ koşullarını sağlayan $x_n, y_n$ noktaları varsa, bu $\varepsilon$ için hiçbir $\delta$ işe yaramaz. $(0, 1]$ üzerinde $x_n = 1/n$ ve $y_n = 1/(n + 1)$ noktaları, $\varepsilon = 1$ ile bunu $1/x$ için gösterir. $\mathbb{R}$ üzerinde $x_n = n$ ve $y_n = n + 1/n$ noktaları bunu $x^2$ için gösterir (@exr:mcont-square-not-uniform).

::: theorem thm:mcont-heine-cantor (Heine-Cantor teoremi)
$K$ kompakt bir metrik uzay olsun. Her sürekli $f \colon K \to Y$ dönüşümü düzgün süreklidir.
:::

::: proof
$f$ düzgün sürekli olmasın. O zaman bir $\varepsilon > 0$ için hiçbir $\delta$ işe yaramaz. Yani her $n$ için $d(x_n, y_n) < 1/n$ ve $d(f(x_n), f(y_n)) \ge \varepsilon$ olan $x_n, y_n \in K$ noktaları vardır. $K$ dizisel kompakt olduğundan (@thm:cpt-sequential-equivalence), bir $x_{n_k}$ alt dizisi bir $x \in K$ noktasına yakınsar. O zaman $d(y_{n_k}, x) \le d(y_{n_k}, x_{n_k}) + d(x_{n_k}, x) \to 0$ olur, yani $y_{n_k} \to x$ de olur. $x$ noktasındaki süreklilikten dolayı hem $f(x_{n_k})$ hem $f(y_{n_k})$, $f(x)$'e yakınsar. Böylece $d(f(x_{n_k}), f(y_{n_k})) \to 0$ olur. Bu, $d(f(x_{n_k}), f(y_{n_k})) \ge \varepsilon$ ile çelişir.
:::

::: lean thm:mcont-heine-cantor
:::

$K = [a, b]$ için bu, N1'deki teoremdir (@thm:heine-cantor). @exr:mcont-heine-cantor-lebesgue alıştırması, bir Lebesgue sayısıyla ikinci bir ispat verir. Bu ispat, Heine'nin 1872 tarihli ispatına daha yakındır.

## Lipschitz ve Hölder dönüşümleri

Düzgün sürekliliği ispatlamanın en basit yolu, uzaklıklar arasında bir eşitsizlik kurmaktır.

::: definition def:mcont-lipschitz (Lipschitz dönüşümü)
Şu koşulu sağlayan bir $L \ge 0$ sayısı varsa, $f \colon X \to Y$ dönüşümüne **Lipschitz dönüşümü** (Lipschitz map) denir:
$$ d_Y(f(x), f(y)) \le L\, d_X(x, y) \quad \text{şu değerlerin her biri için: } x, y \in X . $$
Böyle bir $L$, $f$'nin bir Lipschitz sabitidir.
:::

::: lean def:mcont-lipschitz
:::

$L > 0$ sabitli bir Lipschitz dönüşümü, $\delta = \varepsilon / L$ ile düzgün süreklidir. @sec:mcont-continuity kısmındaki örnekler Lipschitz dönüşümleridir. Bir kümeye uzaklığın sabiti $1$'dir. $d_\infty$ ile $C[a, b]$ uzayında bir noktadaki değerlendirmenin sabiti de $1$'dir. İntegralin sabiti $d_\infty$ için $b - a$, $d_1$ için $1$'dir. Bir izometrinin sabiti $1$'dir. N1'de Picard teoremi, tek değişkenli bir Lipschitz koşulu kullanmıştı (@def:lipschitz).

Bir aralıkta türevlenebilir ve her $x$ için $|f'(x)| \le L$ olan bir $f$ fonksiyonu için ortalama değer teoremi (@thm:mean-value) $|f(x) - f(y)| = |f'(\xi)|\, |x - y| \le L |x - y|$ verir. Bu yüzden $\sin$, $\mathbb{R}$ üzerinde $1$ sabitli bir Lipschitz fonksiyonudur. $x^2$ ise $[-R, R]$ üzerinde $2R$ sabitli bir Lipschitz fonksiyonudur. Tersine, türevlenebilir bir Lipschitz fonksiyonu için $|f'| \le L$ olur, çünkü her fark bölümünün mutlak değeri en çok $L$'dir.

Bazı fonksiyonlar, Lipschitz sabiti olmadan düzgün süreklidir. $[0, 1]$ üzerinde karekök, kompakt bir küme üzerinde süreklidir, dolayısıyla @thm:mcont-heine-cantor gereğince düzgün süreklidir. Lipschitz fonksiyonu değildir, çünkü $\sqrt{x}/x = 1/\sqrt{x}$ ifadesi $0$ yakınında sınırlı değildir. Bunun yerine, uzaklığın bir kuvvetini içeren bir eşitsizliği sağlar.

::: definition def:mcont-holder (Hölder sürekli dönüşüm)
$0 < \alpha \le 1$ olsun. Şu koşulu sağlayan bir $C \ge 0$ sayısı varsa, $f \colon X \to Y$ dönüşümüne $\alpha$ üssüyle **Hölder sürekli** (Hölder continuous) dönüşüm denir:
$$ d_Y(f(x), f(y)) \le C\, d_X(x, y)^\alpha \quad \text{şu değerlerin her biri için: } x, y \in X . $$
:::

::: lean def:mcont-holder
:::

$1$ üssü, Lipschitz dönüşümlerini verir. Hölder sürekli bir dönüşüm düzgün süreklidir. $C > 0$ olduğunda $\delta = (\varepsilon/C)^{1/\alpha}$ alınır. Üs en çok $1$'dir, çünkü daha büyük üsler bir aralıkta yeni bir şey vermez: $|f(x) - f(y)| \le C|x - y|^\alpha$ ve $\alpha > 1$ olan bir fonksiyonun her noktada türevi $0$'dır, dolayısıyla sabittir.

::: example ex:mcont-powers ($x^\alpha$ kuvvetleri)
$0 < \alpha \le 1$ olsun. $0 \le y \le x$ için şu eşitsizlik geçerlidir:
$$ x^\alpha - y^\alpha \le (x - y)^\alpha . $$
Bunu görmek için $s = y$ ve $t = x - y$ alın, $(s + t)^\alpha$ ile bölün. İddia, $u = s/(s + t)$ ve $v = t/(s + t)$ için $1 \le u^\alpha + v^\alpha$ eşitsizliğine dönüşür. Burada $u, v \in [0, 1]$ ve $u + v = 1$'dir. Bu doğrudur, çünkü $u^\alpha \ge u$ ve $v^\alpha \ge v$. Böylece $x \mapsto x^\alpha$ dönüşümü $[0, \infty)$ üzerinde $\alpha$ üssü ve $C = 1$ ile Hölder süreklidir. $[0, 1]$ üzerinde, $\beta > \alpha$ olan bir $\beta$ üssüyle Hölder sürekli değildir, çünkü $x^\alpha / x^\beta$ ifadesi $0$ yakınında sınırlı değildir.
:::

@fig:mcont-holder bu fonksiyonlardan üçünü gösteriyor. Üs ne kadar küçükse grafik $0$ yakınında o kadar diktir.

::: figure fig:mcont-holder {fig=n3-mcont-holder width=0.5}
$[0, 1]$ üzerinde $x$, $x^{1/2}$ ve $x^{1/4}$ fonksiyonlarının grafikleri. Her biri kendi $\alpha$ üssü için $|x^\alpha - y^\alpha| \le |x - y|^\alpha$ eşitsizliğini sağlar. Daha küçük üsler $0$'da daha dik bir yükselişe izin verir.
:::

## Süreklilik modülü

Düzgün sürekliliğin $\delta$ sabitleri tek bir fonksiyonda toplanabilir. Her $\delta$ adımı için, $f$'nin o adım boyunca en büyük değişimini alın.

::: definition def:mcont-modulus (Süreklilik modülü)
$f \colon X \to Y$ dönüşümünün **süreklilik modülü** (modulus of continuity) şu fonksiyondur:
$$ \omega_f(\delta) = \sup \{ d_Y(f(x), f(y)) : x, y \in X, \ d_X(x, y) \le \delta \} , \qquad \delta \ge 0 . $$
Değerleri $[0, \infty]$ aralığındadır.
:::

::: lean def:mcont-modulus
:::

Modül, $\delta$ büyüdükçe azalmaz ve $\omega_f(0) = 0$ olur. Bu kısmın bütün özelliklerini bir arada betimler.

::: proposition prop:mcont-modulus (Modül ile düzgün süreklilik)
$f \colon X \to Y$ olsun.

1. $f$ dönüşümü ancak ve ancak $\delta \to 0^+$ iken $\omega_f(\delta) \to 0$ ise düzgün süreklidir.
2. $f$ dönüşümü ancak ve ancak her $\delta \ge 0$ için $\omega_f(\delta) \le C \delta^\alpha$ ise $\alpha$ üssü ve $C$ sabitiyle Hölder süreklidir. Özel olarak, $f$ ancak ve ancak $\omega_f(\delta) \le L \delta$ ise $L$ sabitiyle bir Lipschitz dönüşümüdür.
:::

::: proof
1. $f$ düzgün sürekli ve $\varepsilon > 0$ olsun. $\delta$'yı @def:mcont-uniformly-continuous tanımındaki gibi seçin. $\eta < \delta$ için $d(x, y) \le \eta$ olan her çift için $d(f(x), f(y)) < \varepsilon$ olur, dolayısıyla $\omega_f(\eta) \le \varepsilon$ olur. Tersine, $\omega_f(\delta) \to 0$ ve $\varepsilon > 0$ olsun. $\omega_f(\delta) < \varepsilon$ olacak biçimde bir $\delta$ seçin. O zaman $d(x, y) < \delta$ ise $d(f(x), f(y)) \le \omega_f(\delta) < \varepsilon$ olur.
2. $\omega_f(\delta) \le C\delta^\alpha$ ise $\delta = d(x, y)$ alın. Tersine, $d(f(x), f(y)) \le C d(x, y)^\alpha$ ise $d(x, y) \le \delta$ olan her çift için $d(f(x), f(y)) \le C\delta^\alpha$ olur.
:::

::: lean prop:mcont-modulus
:::

::: example ex:mcont-sqrt-modulus (Karekökün modülü)
$[0, 1]$ üzerinde $f(x) = \sqrt{x}$ ve $0 \le \delta \le 1$ olsun. $\sqrt{a + \delta} - \sqrt{a} = \delta / (\sqrt{a + \delta} + \sqrt{a})$ farkı $a$ büyüdükçe azalır. Bu yüzden uzunluğu en çok $\delta$ olan bir adım boyunca en büyük değişim $a = 0$ noktasında olur ve
$$ \omega_f(\delta) = \sqrt{\delta} . $$
Bu, $0$'a yakınsar ve en çok $\delta^{1/2}$'dir ama küçük $\delta$ için hiçbir $L\delta$ sınırı geçerli değildir. @fig:mcont-sqrt-modulus iki adımı gösteriyor.
:::

::: figure fig:mcont-sqrt-modulus {fig=n3-mcont-sqrt-modulus width=0.6}
$[0, 1]$ üzerinde $\sqrt{x}$ grafiği ve aynı $\delta = 0.16$ uzunluğunda iki adım. $0$ noktasındaki adım boyunca grafik $\sqrt{\delta} = 0.4$ kadar yükselir. Bu, bu uzunluktaki bütün adımlar için en büyük yükseliştir. $0.6$ noktasındaki adım boyunca yaklaşık $0.097$ yükselir.
:::

$[0, 1]$ üzerinde $x^2$ için bir $\delta$ adımı boyunca en büyük değişim sağ uçtadır ve $\omega(\delta) = 1 - (1 - \delta)^2 = 2\delta - \delta^2$ olur. $[0, 1]$ üzerinde $x^\alpha$ için en büyük değişim $0$'dadır ve $\omega(\delta) = \delta^\alpha$ olur.

## Örneklerden modül

Uygulamada bir fonksiyon çoğu zaman yalnızca bir aralığın $x_1 < x_2 < \dots < x_n$ örnek noktalarındaki değerleriyle bilinir. Örneklerin bir $\delta$ adımındaki modülü, $x_j - x_i \le \delta$ olan çiftler üzerinden en büyük $|y_i - y_j|$ değeridir. Burada $y_i = f(x_i)$'dir. Bütün çiftleri denetlemek $n^2$ ile orantılı zaman alır. Örnekler boyunca kayan bir pencere daha iyisini yapar.

::: algorithm alg:mcont-modulus (Örneklenmiş değerlerin modülü)
1. girdi: $x_1 < \dots < x_n$ olan $(x_1, y_1), \dots, (x_n, y_n)$ örnekleri ve bir $\delta \ge 0$ adımı
2. $\ell = 1$, $\omega = 0$ olsun; $Q_{\max}$ ve $Q_{\min}$ boş indis kuyrukları olsun
3. $r = 1, 2, \dots, n$ için:
4. | $Q_{\max}$ kuyruğunun arkasından $y_i \le y_r$ olan $i$ indislerini çıkarın, sonra $r$'yi arkaya ekleyin
5. | $Q_{\min}$ kuyruğunun arkasından $y_i \ge y_r$ olan $i$ indislerini çıkarın, sonra $r$'yi arkaya ekleyin
6. | $x_r - x_\ell > \delta$ olduğu sürece $\ell$'yi $1$ artırın
7. | iki kuyruğun önünden $\ell$'den küçük indisleri çıkarın
8. | $\omega = \max(\omega, y_{Q_{\max} \text{ önü}} - y_{Q_{\min} \text{ önü}})$ olsun
9. $\omega$ değerini döndürün
:::

$r$ adımında pencere, $x_r$'nin solunda ona en çok $\delta$ uzaklıktaki örnekler olan $\ell, \dots, r$ indislerini içerir. $Q_{\max}$ kuyruğu, pencerenin, $y_i$ değerleri azalan sırada olan indislerini tutar. Sonraki bir indisin değeri en az o kadar büyükse bir indis kuyruktan çıkar. Böyle bir indis, sonraki indisi de içeren hiçbir pencerede bir daha en büyük olamaz. Bu yüzden $Q_{\max}$'ın önü penceredeki en büyük değerin indisidir, $Q_{\min}$'in önü de en küçük değerin indisidir. Aralarındaki fark, $r$'de biten çiftler arasındaki en büyük değişimdir. $x_j - x_i \le \delta$ olan her çift $r = j$ penceresinde yer alır, dolayısıyla $r$ üzerinden alınan maksimum modüle eşittir.

Her indis her kuyruğa bir kez girer ve en çok bir kez çıkar, $\ell$ ise yalnızca büyür. Bu yüzden toplam iş $n$ ile orantılıdır. Bu bölümün Go programı 4'ten 8'e kadar olan adımları şöyle uygular.

```go file=examples/N3/modulus/modulus.go region=window
for len(maxq) > 0 && ys[maxq[len(maxq)-1]] <= ys[r] {
    maxq = maxq[:len(maxq)-1] // r beats the last candidate for the maximum
}
maxq = append(maxq, r)
for len(minq) > 0 && ys[minq[len(minq)-1]] >= ys[r] {
    minq = minq[:len(minq)-1] // r beats the last candidate for the minimum
}
minq = append(minq, r)
for xs[r]-xs[lo] > delta {
    lo++ // the window keeps the samples within delta of xs[r]
}
for maxq[0] < lo {
    maxq = maxq[1:]
}
for minq[0] < lo {
    minq = minq[1:]
}
w = math.Max(w, ys[maxq[0]]-ys[minq[0]])
```

Paketin testleri $\sqrt{x}$ fonksiyonunu $i/1024$ biçimindeki $1025$ noktada örnekler ve $\delta = k/1024$ adımlarında $\omega(\delta) = \sqrt{\delta}$ değerini kesin olarak bulur. $\omega(\delta) \approx C\delta^\alpha$ ise $\log \omega(\delta) \approx \log C + \alpha \log \delta$ olur. Bu yüzden $(\log \delta, \log \omega(\delta))$ noktalarına uydurulan doğrunun eğimi, bir Hölder üssünü tahmin eder. $x^{1/4}$, $x^{1/2}$ ve $x$ için program $0.25$, $0.5$ ve $1$ eğimlerini bulur. @exr:mcont-modulus-compute alıştırması bunu, modülü bir kuvvet olmayan fonksiyonlara uygular.

::: check chk:mcont-uniform
1. $f(x) = 1/x$ fonksiyonunun $[1, \infty)$ üzerinde düzgün sürekli olduğunu gösterin ve bir Lipschitz sabiti bulun.
2. $\mathbb{R}$ üzerinde $f(x) = |x|$ ve $f(x) = \sin x$ fonksiyonlarının $\delta \le \pi$ adımındaki süreklilik modülünü bulun.
3. Düzgün sürekli bir $f \colon (0, 1) \to \mathbb{R}$ fonksiyonunun sınırlı olduğunu gösterin.
:::
