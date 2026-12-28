---
title: "Şeritte büyüme"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/05-anzf-growth.md
source_hash: "763958f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şeridin biraz sağında, $\sigma = 1 + \delta$'da, $\zeta$ sınırlıdır. Biraz solunda, $\sigma = -\delta$'da, @eq:anzf-factor ve @prop:anzf-factor-size gereğince büyüklüğü $|t|^{1/2 + \delta}$'dır. $|t|$'nin üsleri yaklaşık $0$ ve $\frac12$'dir. Demek ki $\sigma = \frac12$'deki üssün en çok ortalama, yani $\frac14$ olduğu tahmin edilebilir. Böyle bir tahminin aracı maksimum ilkesidir. Ama bir şerit sınırlı değildir ve ilkeye sonsuzda yardım gerekir.

::: example ex:anzf-pl-failure (Kenarlarda sınırlı, içeride büyük)
$-\frac\pi2 \le \sigma \le \frac\pi2$ şeridinde $f(s) = e^{\cos s}$ olsun. $\operatorname{Re} \cos(\sigma + it) = \cos \sigma \cosh t$ olduğundan iki kenarda da $|f(s)| = 1$'dir. Orta doğruda $f(it) = e^{\cosh t}$'dir. Bu, $t = 2$'de $43$, $t = 4$'te $7.2 \cdot 10^{11}$'dir.
:::

Örnekteki fonksiyon $e^{\frac12 e^{|t|}}$ gibi büyür. Sıradaki teorem, bu şeritte maksimum ilkesini bozan bir fonksiyonun aşağı yukarı bu kadar hızlı büyümesi gerektiğini söyler.

::: theorem thm:anzf-phragmen-lindelof (Şerit için Phragmén-Lindelöf teoremi)
$a < b$ olsun. $f$, $a \le \sigma \le b$ için sürekli ve $a < \sigma < b$ için holomorf olsun. Şunu sağlayan $C > 0$ ve $0 < c < \frac{\pi}{b - a}$ sabitlerinin bulunduğunu varsayın:
$$ |f(\sigma + it)| \le \exp\big( C e^{c|t|} \big) \qquad \text{şeritte.} $$ {#eq:anzf-pl-growth}
$\sigma = a$ ve $\sigma = b$ doğrularının ikisinde de $|f(s)| \le M$ ise bütün şeritte $|f(s)| \le M$'dir.

$a \le \sigma \le b$, $t \ge t_0$ yarım şeridi için de, bütün sınırında $|f(s)| \le M$ ise, aynısı geçerlidir.
:::

Bu, **şerit için Phragmén-Lindelöf teoremi** (Phragmén-Lindelöf theorem for a strip) adını taşır. Örnekte $b - a = \pi$ ve $c = 1$'dir, dolayısıyla $c$ üzerindeki koşul zayıflatılamaz.

::: proof
$f$'yi, $1$'e yakın olan ve $f$'nin büyüyebileceğinden daha hızlı $0$'a yakınsayan bir fonksiyonla çarparız. $M > 0$ olduğunu varsayabiliriz. $m = \frac{a + b}{2}$ olsun, $c < d < \frac{\pi}{b - a}$ olan bir $d$ seçin ve $\varepsilon > 0$ olsun. $g(s) = f(s) \exp\big( -\varepsilon \cos(d(s - m)) \big)$ koyun. Şeritteki $s$ için $|d(\sigma - m)| \le \frac{d(b - a)}{2} < \frac\pi2$'dir. $\kappa = \cos\frac{d(b - a)}{2} > 0$ ile $\operatorname{Re} \cos(d(s - m)) = \cos(d(\sigma - m)) \cosh(dt) \ge \kappa \cosh(dt) > 0$ elde ederiz. Demek ki $|g| \le |f|$ ve $|g(s)| \le \exp\big( C e^{c|t|} - \frac12 \varepsilon \kappa e^{d|t|} \big)$'dir. $d > c$ olduğundan bu, $|t| \to \infty$ iken $0$'a yakınsar. $|t| \ge T$ için $|g(s)| \le M$ olacak biçimde $T$ seçin. $a \le \sigma \le b$, $|t| \le T$ dikdörtgeninin sınırında $|g| \le M$'dir ve @cor:cif-maximum-boundary gereğince bu içeride de geçerlidir. Demek ki bütün şeritte $|g(s)| \le M$'dir. Sabit tutulan $s$ için $\varepsilon \to 0$ alın. O zaman $g(s) \to f(s)$ ve $|f(s)| \le M$ olur. Bir yarım şeritte $t_0 \le t \le T$ dikdörtgenini kullanın.
:::

## Dışbükeylik sınırı

$\zeta$ için iki engel vardır. Birincisi $1$'deki kutuptur. Bu, $s - 1$ çarpanıyla kaldırılabilir veya bizim yaptığımız gibi $t \ge 1$ olan bir yarım şeritle dışarıda bırakılabilir. İkincisi, $\zeta$'nın sol kenarda sınırlı olmamasıdır. Bu yüzden onu beklenen büyüklükte holomorf bir fonksiyona böleriz.

::: theorem thm:anzf-convexity (Dışbükeylik sınırı)
$\varepsilon > 0$ olsun. $0 \le \sigma \le 1$ ve $|t| \ge 1$ için,
$$ \zeta(\sigma + it) = O_\varepsilon\big( |t|^{\frac{1 - \sigma}{2} + \varepsilon} \big) . $$ {#eq:anzf-convexity}
Özel olarak $\zeta(\frac12 + it) = O_\varepsilon(|t|^{1/4 + \varepsilon})$'dur.
:::

::: proof
$\zeta(\bar s) = \overline{\zeta(s)}$ olduğundan $t \ge 1$ alalım. $\varepsilon \le \frac12$ olduğunu varsayabiliriz ve $\delta = 2\varepsilon$ koyarız. $-\delta \le \sigma \le 1 + \delta$, $t \ge 1$ ile verilen $H$ yarım şeridinde $-is = t - i\sigma$ sayısının gerçek kısmı pozitiftir. Demek ki $G(s) = \zeta(s) \exp\big( -\frac12 (1 + \delta - s) \log(-is) \big)$, $H$'de holomorftur. $(1 + \delta - s) \log(-is)$'nin gerçek kısmı $(1 + \delta - \sigma) \log|s| + t \arg(-is)$'dir ve $|t \arg(-is)| = |t \arctan\frac\sigma t| \le |\sigma| \le 2$'dir. Demek ki
$$ |G(s)| = |\zeta(s)| \cdot |s|^{-\frac{1 + \delta - \sigma}{2}} \cdot e^{\eta} \qquad \text{burada } |\eta| \le 1 . $$ {#eq:anzf-convexity-weight}
$H$'nin sınırını inceleriz. $\sigma = 1 + \delta$ için kuvvet $1$'dir ve $|\zeta(s)| \le \zeta(1 + \delta)$'dır. $\sigma = -\delta$ için @prop:anzf-factor-size gereğince $|\zeta(s)| = |X(s)| \, |\zeta(1 + \delta - it)| = O_\delta(t^{1/2 + \delta})$'dır ve @eq:anzf-convexity-weight formülündeki kuvvetin üssü $-\frac12 - \delta$'dır. $t = 1$'deki doğru parçası kompakttır. Demek ki sınırda $|G| \le M$'dir ve $M$ yalnızca $\delta$'ya bağlıdır. @cor:anzf-polynomial-growth gereğince $\zeta$, $H$'de en çok $t$'nin bir kuvveti gibi büyür, dolayısıyla @eq:anzf-pl-growth her $c > 0$ için geçerlidir. Phragmén ve Lindelöf teoremi gereğince $H$'de $|G| \le M$'dir. $|s| \le 3t$ olduğundan bu, $\zeta(s) = O_\delta(t^{(1 + \delta - \sigma)/2})$ verir ve $\frac\delta2 = \varepsilon$'dur.
:::

Kritik doğru üzerindeki $\frac14$ üssüne **dışbükeylik sınırı** (convexity bound) denir, çünkü üsler iki kenar arasındaki bir doğru parçası üzerindedir (@fig:anzf-growth). Sayılar, gerçeğin daha aşağıda olduğunu düşündürür. $1 \le t \le T$ için $|\zeta(\frac12 + it)|$'nin en büyük değeri $T = 10$ için $1.55$, $T = 100$ için $4.48$ ve $T = 1000$ için $9.41$'dir.

::: figure fig:anzf-growth {fig=t3-anzf-growth width=0.75}
$\zeta(\sigma + it) = O_\varepsilon(|t|^{a + \varepsilon})$ olan $a$ üsleri. $\sigma \ge 1$ ve $\sigma \le 0$ için üs bilinir (düz çizgi). Aralarında dışbükeylik sınırı doğru parçasıdır (kesik çizgi). Lindelöf hipotezi olanaklı en alçak eğriyi verir (noktalı). $\sigma = \frac12$'deki nokta $\frac{13}{84}$ değeridir.
:::

Burada üç olgu ispatsız ifade edilir. Kritik doğru üzerindeki $\frac16$ üssü Hardy, Littlewood ve Weyl'e aittir [@titchmarsh1986, Bölüm 5]. 2026'da bilinen en iyi üs $\frac{13}{84} = 0.1547\ldots$'dir [@bourgain2017]. Lindelöf hipotezi üssün $0$ olduğunu, yani $\zeta(\frac12 + it) = O_\varepsilon(|t|^\varepsilon)$ olduğunu söyler [@lindelof1908]. Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir ispatı yoktur. Bölüm 12 onun Riemann hipotezinden çıktığını gösterir. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, Riemann hipotezini öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. $|\zeta(\frac12 + it)|$'nin $1 \le t \le T$ için maksimumu, @exr:anzf-unbounded gereğince, $T$ büyürken sınırlı değildir.

## 1 doğrusunun yakınında

Bölüm 3 ve 6, $\sigma = 1$ doğrusuna yakın çalışır. Orada kuvvetin yerini bir logaritma alır.

::: proposition prop:anzf-near-one (1 doğrusunun yakınında sınırlar)
$A > 0$ olsun. $|t| \ge 2$, $\sigma \ge \frac12$ ve $\sigma \ge 1 - \frac{A}{\log|t|}$ için,
$$ \zeta(\sigma + it) = O_A(\log |t|) , \qquad \zeta'(\sigma + it) = O_A(\log^2 |t|) . $$ {#eq:anzf-near-one}
:::

::: proof
$\sigma \ge 2$ için iki fonksiyon da $2$'deki değerleriyle sınırlanır. $\sigma \le 2$ için birinci sınırı, $\sigma \ge \frac18$ ve $|t| \ge \frac32$ olan daha geniş bir bölgede ispatlarız. @lem:anzf-approximation içinde $x = |t|$ alın. $n \le |t|$ için $n^{-\sigma} \le n^{-1} n^{A/\log|t|} \le \frac{e^A}{n}$'dir, dolayısıyla toplam en çok $e^A (1 + \log|t|)$'dir. Sonraki terim en çok $\frac{|t|^{1 - \sigma}}{|t|} \le 1$'dir ve hata $O(1)$'dir.

Türev için $\sigma \le 2$ ve $r = \frac{1}{4 \log|t|} \le 0.37$ olsun. $|s' - s| = r$ olan bir $s' = \sigma' + it'$ noktası için $\sigma' \ge \frac18$ ve $|t'| \ge \frac32$'dir. Üstelik $\log|t'| \le 2 \log|t|$'dir, dolayısıyla $\sigma' \ge 1 - \frac{A + 1}{\log|t|} \ge 1 - \frac{2A + 2}{\log|t'|}$'dir. Demek ki birinci sınır $s'$'de, $A$ yerine $2A + 2$ ile geçerlidir. Çember üzerindeki Cauchy kestirimi @eq:cif-estimates, $|\zeta'(s)| \le \frac1r O_A(\log|t|) = O_A(\log^2|t|)$ verir.
:::

::: check chk:anzf-growth
1. @thm:anzf-convexity, $\zeta(\frac34 + it)$ için ne verir?
2. Bir fonksiyon $0 \le \sigma \le 1$ şeridinde holomorftur ve mutlak değerce en çok $e^{|t|}$'dir; iki kenarda da mutlak değerce en çok $5$'tir. İçeride ne kadar büyük olabilir?
3. $-1 \le \sigma \le 2$ şeridinde $\zeta$'nın kendisi için @thm:anzf-phragmen-lindelof neden kullanılamaz?
:::
