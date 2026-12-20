---
title: Eş sürekli aileler
source: content/N3-real-analysis/10-arzela-ascoli/01-asc-equicontinuous.md
source_hash: "64a1f45a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$C[0, 1]$ içindeki kapalı ve sınırlı bir küme kompakt olmak zorunda değildir (@cor:nsp-compact-ball). $x^n$ fonksiyonları neyin ters gittiğini gösterir. Hepsi kapalı birim yuvarın içindedir ve her noktada yakınsarlar: $[0, 1)$ üzerinde $0$'a, $1$ noktasında $1$'e. Bu limit sürekli değildir, bu yüzden hiçbir alt dizi düzgün yakınsamaz. @fig:asc-power-functions nedeni gösterir. $x = 1$ yakınında grafikler $n$ ile birlikte dikleşir ve sabit bir $\delta$ için sonraki fonksiyonlar $[1 - \delta, 1]$ şeridinde neredeyse $1$ kadar değişir.

::: figure fig:asc-power-functions {fig=n3-asc-power-functions width=0.55}
$[0, 1]$ üzerinde $n = 2, 5, 12, 30$ ve $80$ için $x^n$ fonksiyonları. Hepsi $x = 1$ noktasında $1$ değerini alır. $\delta = 0.1$ olmak üzere taralı $[1 - \delta, 1]$ şeridinde sonraki fonksiyonlar neredeyse $0$'dan $1$'e yükselir. Daha küçük bir $\delta$ da daha büyük $n$ için aynı biçimde bozulur.
:::

Her $x^n$ fonksiyonu $1$ noktasında süreklidir, ama verilen bir $\varepsilon$ için gereken $\delta$, $n$ büyüdükçe küçülür. Bunu yasaklayan koşul, ailenin bütün fonksiyonlarına yeten ortak bir $\delta$ ister.

## Tanımlar

$X$ ve $Y$ metrik uzaylar olsun ve $\mathcal{F}$, $X \to Y$ dönüşümlerinden oluşan bir küme olsun. $\mathcal{F}$'ye bir dönüşüm ailesi diyoruz.

::: definition def:asc-equicontinuous-at (Bir noktada eş sürekli)
Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $\mathcal{F}$ ailesine $x_0 \in X$ noktasında **eş sürekli** (equicontinuous) denir:
$$ d_Y(f(x), f(x_0)) < \varepsilon \qquad \text{her } f \in \mathcal{F} \text{ ve şu koşulu sağlayan her } x \in X \text{ için: } d_X(x, x_0) < \delta . $$ {#eq:asc-equicontinuous-at}
:::

::: lean def:asc-equicontinuous-at
:::

::: definition def:asc-equicontinuous (Eş sürekli aile)
$\mathcal{F}$ ailesi $X$'in her noktasında eş sürekli ise ona bir **eş sürekli aile** denir.
:::

::: lean def:asc-equicontinuous
:::

@eq:asc-equicontinuous-at içindeki $\delta$ sayısı $\varepsilon$'a ve $x_0$'a bağlı olabilir, ama $f$'ye bağlı olamaz. Eş sürekli bir ailenin her dönüşümü süreklidir. $\{ f_n : n \ge 1 \}$ ailesi eş sürekli ise $(f_n)$ dizisine de eş sürekli denir. $\delta$ sayısı $x_0$'a da bağlı değilse düzgün biçimi elde ederiz.

::: definition def:asc-uniformly-equicontinuous (Düzgün eş sürekli aile)
Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $\mathcal{F}$ ailesine **düzgün eş sürekli** (uniformly equicontinuous) denir:
$$ d_Y(f(x), f(x')) < \varepsilon \qquad \text{her } f \in \mathcal{F} \text{ ve şu koşulu sağlayan her } x, x' \in X \text{ için: } d_X(x, x') < \delta . $$ {#eq:asc-uniformly-equicontinuous}
:::

::: lean def:asc-uniformly-equicontinuous
:::

@def:mcont-modulus diliyle, aile ancak ve ancak $\delta \to 0$ iken $\sup_{f \in \mathcal{F}} \omega_f(\delta) \to 0$ ise düzgün eş süreklidir. Yani dönüşümlerin ortak bir süreklilik modülü vardır. @fig:asc-equicontinuous-delta, eğimleri en çok $1$ olan üç fonksiyonu gösterir. $\delta = \varepsilon$ olmak üzere, genişliği $2\delta$ ve yüksekliği $2\varepsilon$ olan bir kutu her grafiğe her noktada uyar.

::: figure fig:asc-equicontinuous-delta {fig=n3-asc-equicontinuous-delta width=0.7}
$c = 0, 1, 2$ için eğimleri en çok $1$ olan üç fonksiyon: $0.6 \sin(1.5 x + c) + 0.9 c$. $x_0$ ve $x_1$ noktalarında her grafiğin çevresinde genişliği $2\delta$, yüksekliği $2\varepsilon$ olan bir kutu vardır; burada $\varepsilon = 0.3$ ve $\delta = \varepsilon$. Her grafik kutusunu iki düşey kenardan terk eder. Aynı $\delta$ her fonksiyona ve her noktaya yeter.
:::

::: example ex:asc-equicontinuous (Eş sürekli olan ve olmayan aileler)
1. Sürekli dönüşümlerin sonlu bir ailesi eş süreklidir. $x_0$ noktasında, ailenin dönüşümleri için bulunan $\delta$ sayılarının en küçüğünü alın.
2. $[0, 1]$ üzerindeki $f_n(x) = x^n$ fonksiyonları $x_0 < 1$ olan her noktada eş süreklidir, ama $1$ noktasında değildir. $q = (1 + x_0)/2$ olsun. $[0, q]$ üzerinde ortalama değer teoremi $|x^n - x_0^n| \le n q^{n-1} |x - x_0|$ verir. $n q^{n-1}$ sayıları $0$'a yakınsar, bu yüzden bir $C$ üst sınırları vardır. $\delta = \min(\varepsilon/C, q - x_0)$ için @eq:asc-equicontinuous-at koşulu bütün $n$ için sağlanır. $x_0 = 1$ noktasında $\delta > 0$ olsun; $n > 1/\delta$ ve $x = 1 - \tfrac1n$ alın. O zaman $|x - 1| < \delta$ ve $1 - x^n \ge 1 - e^{-1} > \tfrac12$ olur, çünkü $(1 - \tfrac1n)^n \le e^{-1}$. Yani $\varepsilon = \tfrac12$ için hiçbir $\delta$ yoktur.
3. $[0, \pi]$ üzerindeki $f_n(x) = \sin(nx)$ fonksiyonları hiçbir noktada eş sürekli değildir (@exr:asc-equicontinuous-or-not). $\mathbb{R}$ üzerindeki $\sin(x + n)$ fonksiyonlarının eğimleri en çok $1$'dir, bu yüzden bir sonraki önerme gereğince düzgün eş süreklidirler.
:::

## Lipschitz aileleri

Örnekler eğimlere dayalı bir test akla getirir. Ortak bir Lipschitz sabiti olan bir dönüşüm ailesi düzgün eş süreklidir.

::: proposition prop:asc-lipschitz-family (Ortak Lipschitz sabitli aileler)
$L \ge 0$ olsun ve her $f \in \mathcal{F}$ dönüşümü, bütün $x, x' \in X$ için $d_Y(f(x), f(x')) \le L \, d_X(x, x')$ koşulunu sağlasın. O zaman $\mathcal{F}$ düzgün eş süreklidir. Özel olarak, bir aralık üzerinde tanımlı ve her $f$ için $|f'| \le L$ olan türevlenebilir fonksiyonlardan oluşan bir aile düzgün eş süreklidir.
:::

::: proof
$\varepsilon > 0$ ve $\delta = \varepsilon/(L + 1)$ olsun. $d_X(x, x') < \delta$ ise her $f \in \mathcal{F}$ için $d_Y(f(x), f(x')) \le L\delta < \varepsilon$ olur. Bir aralık üzerindeki türevlenebilir fonksiyonlar için ortalama değer teoremi $|f(x) - f(x')| \le L |x - x'|$ verir.
:::

::: lean prop:asc-lipschitz-family
:::

Bu türden iki aile sık karşımıza çıkar. $\lVert g \rVert_\infty \le 1$ olan her $g \in C[a, b]$ için $F_g(x) = \int_a^x g$ fonksiyonu $|F_g(x) - F_g(x')| \le |x - x'|$ koşulunu sağlar. Yani $F_g$ fonksiyonlarının ailesi düzgün eş süreklidir. Ayrıca $|f| \le M$ iken $y' = f(t, y)$ denkleminin bir çözümünün eğimleri en çok $M$'dir, bu yüzden böyle bir denklemin çözümleri düzgün eş sürekli bir aile oluşturur. @sec:asc-peano bunu kullanır.

## Kompakt uzaylar

Kompakt bir uzayda her sürekli dönüşüm düzgün süreklidir (@thm:mcont-heine-cantor). Aynı ispat aileler için de işler.

::: theorem thm:asc-uniform-equicontinuity (Kompakt uzayda eş süreklilik düzgündür)
$K$ kompakt bir metrik uzay olsun ve $\mathcal{F}$, $K \to Y$ dönüşümlerinden oluşan eş sürekli bir aile olsun. O zaman $\mathcal{F}$ düzgün eş süreklidir.
:::

::: proof
Öyle olmadığını varsayalım. O zaman hiçbir $\delta$ sayısının @eq:asc-uniformly-equicontinuous koşulunu sağlamadığı bir $\varepsilon > 0$ vardır. $\delta = \tfrac1n$ ile şu koşulu sağlayan $x_n, x_n' \in K$ noktalarını ve $f_n \in \mathcal{F}$ dönüşümlerini buluruz:
$$ d(x_n, x_n') < \tfrac1n \qquad \text{ve} \qquad d(f_n(x_n), f_n(x_n')) \ge \varepsilon . $$
$K$ uzayı dizisel kompakttır (@thm:cpt-sequential-equivalence), bu yüzden bir $x_{n_k}$ alt dizisi bir $x \in K$ noktasına yakınsar. O zaman $x_{n_k}' \to x$ de olur. $x$ noktasındaki eş süreklilik, bütün $f \in \mathcal{F}$ ve $d(z, x) < \delta$ olan bütün $z$ için $d(f(z), f(x)) < \varepsilon/2$ olacak biçimde bir $\delta > 0$ verir. Büyük $k$ için hem $x_{n_k}$ hem $x_{n_k}'$ noktasının $x$'e uzaklığı $\delta$'dan küçüktür ve üçgen eşitsizliği $d(f_{n_k}(x_{n_k}), f_{n_k}(x_{n_k}')) < \varepsilon$ verir. Bu bir çelişkidir.
:::

::: lean thm:asc-uniform-equicontinuity
:::

$x^n$ ailesi, teoremin $K$'nin her noktasında, en zor olduğu noktalar da dâhil, eş süreklilik gerektirdiğini gösterir. $q < 1$ olmak üzere $[0, q]$ üzerinde bu fonksiyonlar eş süreklidir, dolayısıyla düzgün eş süreklidir.

::: check chk:asc-equicontinuous
1. $\mathbb{R}$ üzerindeki bütün sabit fonksiyonların ailesi eş sürekli midir? Sınırlı mıdır?
2. $\mathbb{R}$ üzerindeki fonksiyonların $\{ x \mapsto cx : |c| \le 3 \}$ ailesi düzgün eş sürekli midir? $\{ x \mapsto cx : c \in \mathbb{R} \}$ ailesi $0$ noktasında eş sürekli midir?
3. $\mathbb{R}$ üzerindeki $f_n(x) = x/n$ fonksiyonlarının, değerlerinin hepsini sınırlayan tek bir sayı olmasa da düzgün eş sürekli bir aile oluşturduğunu gösterin.
:::
