---
title: Bir noktada süreklilik
source: content/N3-real-analysis/05-continuous-maps/01-mcont-continuity.md
source_hash: "170c74a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölüm boyunca $X$ ve $Y$, $d_X$ ve $d_Y$ metriklerine sahip metrik uzaylardır. Karışıklık olmadığında ikisi için de $d$ yazarız. Bir $f \colon X \to Y$ dönüşümü, $X$'in her noktasına $Y$'nin bir noktasını karşılık getirir.

::: definition def:mcont-continuous (Sürekli dönüşüm)
Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $f \colon X \to Y$ dönüşümü $x \in X$ noktasında süreklidir:
$$ d_Y(f(x'), f(x)) < \varepsilon \quad \text{şu koşulu sağlayan her } x' \in X \text{ için: } d_X(x', x) < \delta . $$
$f$ dönüşümü $X$'in her noktasında sürekli ise $f$'ye **sürekli dönüşüm** (continuous map) denir.
:::

::: lean def:mcont-continuous
:::

Yuvar diliyle, $f$ dönüşümünün $x$ noktasında sürekli olması, her $B(f(x), \varepsilon)$ yuvarının, $x$ çevresindeki bir yuvarın $f(B(x, \delta))$ görüntüsünü içermesi demektir. $|x - y|$ uzaklığıyla donatılmış, gerçek sayılardan oluşan bir küme üzerindeki bir fonksiyon için bu, N1'in tanımıdır (@def:continuous-at). $\delta$ sayısı $\varepsilon$'a ve $x$ noktasına bağlı olabilir.

$x$ noktasındaki süreklilik yalnızca $x$'e yakın noktalara bakar. Bu yüzden $x$, $X$'in bir yalıtılmış noktası ise (@def:mtop-isolated-point), $X$ üzerindeki her dönüşüm $x$ noktasında süreklidir: yalnızca $x$'i içeren bir $B(x, \delta)$ yuvarı her $\varepsilon$ için işe yarar. Özellikle ayrık metrikli bir uzaydan tanımlı her dönüşüm süreklidir. Her sabit dönüşüm süreklidir, $X$'in özdeşlik dönüşümü de öyledir.

## Dizi biçimi

N1'de bir fonksiyon ancak ve ancak $x$'e yakınsayan her diziyi $f(x)$'e yakınsayan bir diziye götürüyorsa $x$ noktasında süreklidir (@cor:cont-sequential). İspat yalnızca uzaklıkları kullanır, bu yüzden metrik uzaylara aynen taşınır.

::: proposition prop:mcont-sequential (Dizilerle süreklilik)
Bir $f \colon X \to Y$ dönüşümü ancak ve ancak $X$'te $x_n \to x$ olan her $(x_n)$ dizisi için $f(x_n) \to f(x)$ ise $x \in X$ noktasında süreklidir.
:::

::: proof
$f$ dönüşümü $x$ noktasında sürekli olsun, $x_n \to x$ olsun ve $\varepsilon > 0$ verilsin. @def:mcont-continuous tanımındaki gibi $\delta$ seçin, sonra $n \ge N$ için $d(x_n, x) < \delta$ olacak şekilde $N$ seçin. $n \ge N$ için $d(f(x_n), f(x)) < \varepsilon$ elde ederiz. Demek ki $f(x_n) \to f(x)$.

Tersine, $f$ dönüşümü $x$ noktasında sürekli olmasın. O zaman bir $\varepsilon > 0$ için hiçbir $\delta$ işe yaramaz. Yani her $n$ için $\delta = 1/n$ işe yaramaz ve $d(x_n, x) < 1/n$ ile $d(f(x_n), f(x)) \ge \varepsilon$ koşullarını sağlayan bir $x_n$ noktası vardır. $(x_n)$ dizisi $x$'e yakınsar, $(f(x_n))$ dizisi ise $f(x)$'e yakınsamaz.
:::

::: lean prop:mcont-sequential
:::

Dizi biçimi, sürekli dönüşümleri birleştirme kurallarını kısa hâle getirir.

::: proposition prop:mcont-composition (Bileşkeler ve işlemler)
1. $f \colon X \to Y$ dönüşümü $x$ noktasında, $g \colon Y \to Z$ dönüşümü ise $f(x)$ noktasında sürekli olsun; burada $Z$ bir metrik uzaydır. O zaman $g \circ f$, $x$ noktasında süreklidir. Yani iki sürekli dönüşümün bileşkesi süreklidir.
2. $f, g \colon X \to \mathbb{R}$ dönüşümleri $x$ noktasında sürekli olsun. O zaman $f + g$, $fg$, $\max(f, g)$ ve $\min(f, g)$ dönüşümleri $x$ noktasında süreklidir; $g$'nin sıfırı yoksa $f/g$ de öyledir.
:::

::: proof
1. $x_n \to x$ olsun. O zaman @prop:mcont-sequential gereğince $f(x_n) \to f(x)$ olur, yine @prop:mcont-sequential gereğince $g(f(x_n)) \to g(f(x))$ olur.
2. $x_n \to x$ olsun. O zaman $f(x_n) \to f(x)$ ve $g(x_n) \to g(x)$ olur. Gerçek sayı dizileri için limit kuralları $f(x_n) + g(x_n)$, $f(x_n) g(x_n)$ ve $f(x_n)/g(x_n)$ dizilerinin limitlerini verir. Maksimum için $\max(a, b) = \tfrac12 (a + b + |a - b|)$ eşitliğini ve mutlak değerin sürekliliğini kullanın.
:::

::: lean prop:mcont-composition
:::

## Örnekler

İlk örnekler metriğin kendisinden gelir. Her biri $d(f(x), f(y)) \le L\, d(x, y)$ biçiminde bir eşitsizliği sağlar. Böyle bir dönüşüm süreklidir ve her noktada $\delta = \varepsilon / L$ alınabilir. @sec:mcont-uniform kısmında bu dönüşümlere Lipschitz dönüşümü denir.

::: example ex:mcont-distance (Uzaklıklar)
$A$, $X$'in boş olmayan bir alt kümesi olsun. $X$'ten $\mathbb{R}$'ye giden $x \mapsto d(x, A)$ dönüşümü süreklidir, çünkü @prop:ms-distance-to-set-lipschitz gereğince $|d(x, A) - d(y, A)| \le d(x, y)$. $A = \{ p \}$ için $x \mapsto d(x, p)$ dönüşümü süreklidir. Böylece $B(p, r)$ açık yuvarı ve kapalı yuvar, sürekli bir fonksiyonun sırasıyla $r$'den küçük olduğu ve en çok $r$ olduğu kümelerdir.
:::

::: example ex:mcont-coordinates (Koordinatlar ve $\mathbb{R}^m$'ye giden dönüşümler)
$\mathbb{R}^m$'den $\mathbb{R}$'ye giden $x \mapsto x_j$ koordinat dönüşümü süreklidir, çünkü $|x_j - y_j| \le d_2(x, y)$. @prop:mcont-composition ile, $x_1, \dots, x_m$ değişkenlerindeki her polinom $\mathbb{R}^m$ üzerinde sürekli bir fonksiyondur. İki polinomun her oranı da paydanın sıfırları dışında süreklidir. $X$'ten $\mathbb{R}^m$'ye giden bir $f = (f_1, \dots, f_m)$ dönüşümü, ancak ve ancak her $f_j$ sürekli ise süreklidir. Bir yön koordinat dönüşümleriyle bileşkeden, öbür yön $d_2(f(x), f(y)) \le \sum_j |f_j(x) - f_j(y)|$ eşitsizliğinden gelir.
:::

Sonraki iki örnek, $[a, b]$ üzerindeki sürekli fonksiyonların $C[a, b]$ uzayında tanımlı dönüşümlerdir. Bu uzayın noktaları fonksiyonlardır ve aşağıdaki her dönüşüm bir fonksiyona bir sayı karşılık getirir. Bölüm 1 bu uzaya iki metrik verdi: düzgün uzaklık $d_\infty$ ve integral uzaklığı $d_1$ (@thm:ms-uniform-distance, @prop:ms-l1-distance ve @eq:ms-l1-uniform).

::: example ex:mcont-evaluation (Bir noktada değerlendirme)
$t \in [a, b]$ sabit olsun ve $f \in C[a, b]$ için $e_t(f) = f(t)$ olsun. Düzgün uzaklık için $|e_t(f) - e_t(g)| = |f(t) - g(t)| \le d_\infty(f, g)$ olur, yani $e_t$ süreklidir.

$d_1$ integral uzaklığı için $e_t$ dönüşümü hiçbir noktada sürekli değildir. $g_n$, $g_n(t) = 1$ olan, $t \pm 1/n$ noktalarında doğrusal olarak $0$'a inen ve dışarıda $0$ olan çadır fonksiyonu olsun. O zaman $d_1(g_n, 0) \le 1/n$ olur, yani $d_1$ için $g_n \to 0$ olur, oysa her $n$ için $e_t(g_n) = 1$'dir. Demek ki $e_t$, $0$'da sürekli değildir. Her $g_n$'ye sabit bir $f$ eklemek aynı durumu $f$ noktasında gösterir.
:::

Böylece aynı dönüşüm bir metrik için sürekli, başka bir metrik için sürekli olmayabilir. Küçük bir $d_1(f, g)$, $f - g$ için yüksek ve dar bir sivri uca izin verir ve $t$ noktasındaki değerlendirme bu sivri ucu görür.

::: example ex:mcont-integral (İntegral)
$f \in C[a, b]$ için $I(f) = \int_a^b f(t)\, dt$ olsun. O zaman
$$ |I(f) - I(g)| \le \int_a^b |f(t) - g(t)|\, dt = d_1(f, g) \le (b - a)\, d_\infty(f, g) . $$
Yani $I$, iki metrik için de süreklidir. İntegralin $d_\infty$ için sürekliliği, N1'deki düzgün limitin integrali teoreminin (@thm:uniform-limit-integral) bir biçimidir.
:::

::: check chk:mcont-continuity
1. $\mathbb{R}^2$'den $\mathbb{R}$'ye giden $(x, y) \mapsto x^2 y - \sin(xy)$ dönüşümünün sürekli olduğunu gösterin.
2. $x \ge 0$ için $f(x) = 1$, $x < 0$ için $f(x) = 0$ olsun. $f(x_n) \not\to f(0)$ olacak şekilde $x_n \to 0$ dizisi bulun. $f$'nin $\mathbb{Z}$ üzerindeki kısıtlaması sürekli midir?
3. $d_\infty$ metrikli $C[a, b]$'den $\mathbb{R}$'ye giden $f \mapsto \max_{[a, b]} f$ dönüşümünün sürekli olduğunu gösterin.
:::
