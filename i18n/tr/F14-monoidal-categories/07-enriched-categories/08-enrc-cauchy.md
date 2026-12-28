---
title: Cauchy tamlığı
source: content/F14-monoidal-categories/07-enriched-categories/08-enrc-cauchy.md
source_hash: "2a969adb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sqrt 2$ noktası $\mathbb{Q}$'da eksiktir. Ama rasyonel sayılar, her $x$'ten bu boşluğa olan $|x - \sqrt 2|$ uzaklığını bilir. Yoneda lemması gereğince bir nokta uzaklıklarıyla bilinir. Öyleyse bir $X$ uzayı üzerindeki hangi fonksiyonlar bir noktaya uzaklıklar gibi görünür ve her zaman böyle bir nokta var mıdır?

## Eşlenik çiftler

Bir $X$ Lawvere metrik uzayının bir $p$ noktası iki fonksiyon verir: $p$'*ye* uzaklık $f(x) = d(x, p)$ ve $p$'*den* uzaklık $g(y) = d(p, y)$. Üçgen eşitsizliği $f(x) \le d(x, y) + f(y)$ ve $g(y) \le g(x) + d(x, y)$ verir. Ayrıca $p$ üzerinden giden yolculuk için $d(x, y) \le f(x) + g(y)$ verir. Bir de $g(x) + f(x) = 0$ olan bir nokta, $p$'nin kendisi vardır. Son kuralda $p$'nin eksik olmasına izin veririz.

::: definition def:enrc-adjoint-pair (Eşlenik çift)
$X$ bir Lawvere metrik uzayı olsun. $X$ üzerinde bir *eşlenik çift*, $X$ içindeki bütün $x$ ve $y$ için şu koşulları sağlayan $f, g \colon X \to [0, \infty]$ fonksiyonlarından oluşur:
$$ f(x) \le d(x, y) + f(y) , \qquad g(y) \le g(x) + d(x, y) , $$ {#eq:enrc-modules}
$$ d(x, y) \le f(x) + g(y) , \qquad \inf_{x \in X} \bigl( g(x) + f(x) \bigr) = 0 . $$ {#eq:enrc-pair}
Bütün $x$ için $f(x) = d(x, p)$ ve $g(x) = d(p, x)$ ise bir $p$ noktası çifti *temsil eder*.
:::

Ad modüllerden gelir. @eq:enrc-modules gereğince $g$ bir $X \to [0, \infty]$ zenginleştirilmiş funktörüdür, $f$ de $X^{\mathrm{op}}$ üzerinde böyle bir funktördür. Kısım 8.6'nın diliyle bunlar $X$ ile bir nokta arasındaki iki profunktördür. @eq:enrc-pair içindeki birinci kural bir eşlenikliğin kobirimidir. İkincisi birimdir, yani $0$'dan $\inf (g + f)$ koucuna bir morfizmadır.

::: definition def:enrc-cauchy-complete (Cauchy tam)
Bir Lawvere metrik uzayı, üzerindeki her eşlenik çift bir noktayla temsil ediliyorsa $[0, \infty]$ üzerinde bir **Cauchy tam kategori**dir (Cauchy complete category).
:::

::: example ex:enrc-root-two ($\sqrt 2$'deki boşluk)
$|x - y|$ ile $\mathbb{Q}$ üzerinde $f(x) = g(x) = |x - \sqrt 2|$ olsun. @eq:enrc-modules kuralları ve @eq:enrc-pair içindeki birinci kural, $\mathbb{R}$ içindeki üçgen eşitsizlikleridir. $2 |x - \sqrt 2|$'nin $\mathbb{Q}$ üzerindeki infimumu $0$'dır. $x = 1.41$ için değer şimdiden $0.009$'dan küçüktür. Demek ki $(f, g)$ bir eşlenik çifttir. Onu temsil eden bir $p$ noktasında $f(p) = 0$ olurdu ve hiçbir rasyonel sayıda böyle değildir (@fig:enrc-cauchy).
:::

::: figure fig:enrc-cauchy {fig=f14-enrc-cauchy width=0.9}
Rasyonel sayılar üzerinde $f(x) = g(x) = |x - \sqrt 2|$ fonksiyonu. Büyük noktalar $1$, $1.5$, $1.4$, $1.42$ ve $1.41$ noktalarıdır, küçükler ise başka birkaç kesirdir. Halka boşluğu işaretler. Sağda boşluğun yakınındaki parça, büyütülmüş olarak.
:::

Bu örnekte $f = g$'dir. Simetri olmadan bu geçerli değildir: $d(x, y) = (y - x)^+$ ile $\mathbb{Q}$ üzerinde $\sqrt 2$'deki boşluk için $f(x) = (\sqrt 2 - x)^+$ ve $g(x) = (x - \sqrt 2)^+$ olur.

## Çiftler tamlamanın noktalarıdır

::: theorem thm:enrc-cauchy (Eşlenik çiftler ve tamlama)
$X$ bir metrik uzay (@def:ms-metric-space), $\widehat X$ de onun tamlaması (@def:cmpl-completion) olsun. $X$'i $\widehat X$'in bir alt kümesi olarak ele alırız; $d$, $\widehat X$'in metriğidir.

1. Her $p \in \widehat X$ için $X$ üzerindeki $f_p(x) = g_p(x) = d(x, p)$ fonksiyonları bir eşlenik çift oluşturur. Farklı $p$ noktaları farklı çiftler verir.
2. $(f, g)$, $X$ üzerinde bir eşlenik çift olsun. O zaman $X$ içinde $f(x_n) + g(x_n) \to 0$ olan $x_n$ noktaları vardır. Böyle her dizi bir Cauchy dizisidir ve $\widehat X$ içindeki $p$ limiti $f = f_p$ ve $g = g_p$ eşitliklerini sağlar.
3. Demek ki $p \mapsto (f_p, g_p)$, $\widehat X$'ten $X$ üzerindeki eşlenik çiftlere birebir örten bir fonksiyondur. $X$ uzayı ancak ve ancak $[0, \infty]$ üzerinde bir Cauchy tam kategori ise tamdır.
:::

::: proof
*Madde 1.* Üçgen eşitsizliği ve $\widehat X$'in simetrisi gereğince $d(x, p) \le d(x, y) + d(y, p)$, $d(y, p) \le d(x, p) + d(x, y)$ ve $d(x, y) \le d(x, p) + d(y, p)$ olur. $X$ kümesi $\widehat X$ içinde yoğundur, dolayısıyla $X$ içinde $d(x_n, p) \to 0$ olan $x_n$'ler vardır ve $\inf (g_p + f_p) = 0$ olur. $f_p = f_q$ olsun. Aynı $x_n$'ler için $d(x_n, q) = f_q(x_n) = f_p(x_n) = d(x_n, p) \to 0$ elde ederiz. Demek ki dizi hem $p$'ye hem $q$'ya yakınsar ve $p = q$ olur.

*Madde 2.* @eq:enrc-pair içindeki infimum $0$'dır, dolayısıyla her $n \ge 1$ için $g(x_n) + f(x_n) < 1/n$ olan bir $x_n$ noktası vardır. Şimdi $f(x_n) + g(x_n) \to 0$ olan herhangi bir dizi alın. Her iki fonksiyon da en az $0$'dır, dolayısıyla $f(x_n) \to 0$ ve $g(x_n) \to 0$ olur. @eq:enrc-pair içindeki birinci kural gereğince $d(x_m, x_n) \le f(x_m) + g(x_n)$ olur ve bu, büyük $m$ ve $n$ için verilen herhangi bir $\varepsilon > 0$'dan küçüktür. Demek ki $(x_n)$ bir Cauchy dizisidir (@def:cmpl-cauchy) ve tam $\widehat X$ uzayında bir $p$ limiti vardır. $x$, $X$'in bir noktası olsun. Bütün büyük $n$'ler için $f(x_n)$ ve $g(x_n)$ değerleri sonludur ve @eq:enrc-pair gereğince $d(x, x_n) - g(x_n) \le f(x)$, @eq:enrc-modules gereğince $f(x) \le d(x, x_n) + f(x_n)$ olur. $n \to \infty$ için her iki taraf $d(x, p)$'ye yaklaşır, dolayısıyla $f(x) = d(x, p)$ olur. Aynı biçimde $d(x_n, x) - f(x_n) \le g(x) \le g(x_n) + d(x_n, x)$, $g(x) = d(x, p)$ verir.

*Madde 3.* Madde 2 gereğince her çift bir noktadan, madde 1 gereğince de yalnızca bir noktadan gelir. $X$ tam ise $\widehat X$ içinde kapalı (@thm:cmpl-closed-subspace) ve yoğundur, dolayısıyla $X = \widehat X$ olur ve her çift $X$'in bir noktasıyla temsil edilir. Tersine, her çift $X$'in bir noktasıyla temsil edilsin. $p \in \widehat X$ için $(f_p, g_p)$ çifti bir $q \in X$ ile temsil edilir, dolayısıyla $f_p = f_q$ ve madde 1 gereğince $p = q$ olur. Demek ki $X = \widehat X$ tamdır.
:::

“Her eşlenik çift bir noktadan gelir” sözü her taban için anlamlıdır. Lawvere tamlığı böylece kategori teorisinin bir kavramı yaptı [@lawvere1973, Kısım 3].

## Başka tabanlar

$\mathcal{V}$ kapalı ve simetrik olsun ve bütün küçük limitleri ve kolimitleri olsun. Küçük bir $\mathcal{A}$ üzerindeki bir eşlenik çift, $f \colon \mathcal{A}^{\mathrm{op}} \to \mathcal{V}$ ve $g \colon \mathcal{A} \to \mathcal{V}$ $\mathcal{V}$-funktörleri ile iki morfizma ve iki üçgen özdeşliğinden oluşur. Morfizmalar, $x$ ve $y$'ye göre doğal bir $f(x) \otimes g(y) \to \mathcal{A}(x, y)$ kobirimi ve $I$'dan $g \otimes f$'nin koucuna bir birimdir. Her çift, bir $p$ için $\mathcal{A}(-, p)$, $\mathcal{A}(p, -)$ çiftine izomorf ise $\mathcal{A}$ Cauchy tamdır. $\mathcal{V} = \mathsf{Set}$ için bu, $\mathcal{A}$'nın bütün idempotentlerinin parçalandığını söyler. İspat Kısım 8.6'dadır.

`enriched` adlı Go paketi @def:enrc-adjoint-pair kurallarını sonlu sayıda nokta üzerinde, infimum yerine minimumla kontrol eder.

::: check chk:enrc-cauchy
1. $f(x) = |x - \sqrt 2| + 1$ fonksiyonu $\mathbb{Q}$ üzerinde @eq:enrc-modules içindeki birinci kuralı sağlar. $(f, g)$ bir eşlenik çift olacak şekilde bir $g$ var mıdır?
2. Sonlu bir Lawvere metrik uzayı üzerindeki her eşlenik çiftin bir noktayla temsil edildiğini gösterin.
:::
