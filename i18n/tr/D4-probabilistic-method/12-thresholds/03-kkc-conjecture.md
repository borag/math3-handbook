---
title: "Sanı ve kesirli biçimi"
source: content/D4-probabilistic-method/12-thresholds/03-kkc-conjecture.md
source_hash: "bd5f411b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:kkc-q-le-pc $q(\mathcal{F}) \le p_c(\mathcal{F})$ verir, @prop:kkc-log-gap da $p_c$'nin $q$'dan $\ln \ell$ mertebesinde bir çarpanla büyük olabileceğini gösterir. Kahn ve Kalai, en kötü durumun bir logaritmik çarpan olduğunu tahmin etti.

::: remark rem:kkc-conjecture (Kahn ve Kalai sanısı, güçlü biçim)
2007'de Kahn ve Kalai, $|X| \ge 2$ olduğunda, bir $K$ sabiti için $p_c(\mathcal{F}) \le K \, q(\mathcal{F}) \, \ln |X|$ olduğu sanısını ortaya attı [@kahnkalai2007]. Bugün kullanılan biçimde $|X|$'in yerinde daha küçük olan $\ell(\mathcal{F})$ büyüklüğü vardır. Bu biçim, şu özelliğe sahip bir $K$ sabiti olduğunu söyler. Her sonlu $X$ kümesi ve $X$'in alt kümelerinden oluşan, aşikâr olmayan ve $\ell(\mathcal{F}) \ge 2$ olan her $\mathcal{F}$ yukarı kümesi için
$$ p_c(\mathcal{F}) \le K \, q(\mathcal{F}) \, \ln \ell(\mathcal{F}) . $$
Sabit, $X$'e ya da $\mathcal{F}$'ye bağlı değildir.
:::

$\ell \ge 2$ koşulu yalnızca $\ln 1 = 0$'dan kaçınmak içindir. $\ell = 1$ ise minimal elemanlar, $a$ noktalı bir $A$ kümesinin noktalarıdır ve $\mathcal{F}$, $A$ ile kesişen kümelerin ailesidir. O zaman $q = 1/(2a)$ ve $p_c = 1 - 2^{-1/a} \le (\ln 2)/a = 2 \ln 2 \cdot q$ olur. İki durum da @sec:kkc-park-pham kısmının $p_c \le K q \big( \lfloor \log_2 \ell \rfloor + 1 \big)$ biçimine uyar.

Sanı güçlüdür, çünkü $q$'yu sabit bir çarpan farkıyla bulmak çoğu zaman kolaydır. Bölümün başındaki mükemmel eşlemeler için bir köşedeki üçlüler bir örtü oluşturur, dolayısıyla $q \ge 1/\big((n - 1)(n - 2)\big)$'dir ve @sec:kkc-consequences, $q$'nun en çok $n^{-2}$ mertebesinde olduğunu gösterir. Demek ki sanı, $p_c$ için hemen $\ln n / n^2$ mertebesinde bir sınır verir; bu, Johansson, Kahn ve Vu'nun sonucudur. Zor olan, $\mathcal{F}$'nin yapısı hakkında hiçbir bilgi olmadan $p_c$ için bir üst sınır bulmaktır.

## Zayıf örtüler

M. Talagrand, sanının $q$ yerine daha büyük bir büyüklük kullanan bir biçimini önerdi [@talagrand2010]. Bir örtü her kümeyi bir kez kullanır. Zayıf bir örtü, bir kümeyi kesirli bir ağırlıkla kullanabilir.

::: definition def:kkc-fractional (Zayıf örtü, kesirli beklenen değer eşiği)
$\mathcal{F}$, minimal elemanlarının ailesi $\mathcal{H}$ olan, aşikâr olmayan bir yukarı küme olsun. $\mathcal{F}$'nin bir *zayıf örtüsü*, $X$'in alt kümelerinden $[0, \infty)$'a giden ve şunu sağlayan bir $g$ fonksiyonudur:
$$ \sum_{T \subseteq S} g(T) \ge 1 \quad \text{şu kümelerin her biri için: } S \in \mathcal{H} . $$
Onun $p$'deki bedeli $\sum_{T \subseteq X} g(T) \, p^{|T|}$'dir. $p$'de bedeli en çok $1/2$ olan bir zayıf örtüsü varsa yukarı küme *zayıf $p$-küçüktür*. $\mathcal{F}$'nin zayıf $p$-küçük olduğu $p \in [0, 1]$ sayılarının supremumuna **kesirli beklenen değer eşiği** (fractional expectation threshold) denir ve bu sayı $q_f(\mathcal{F})$ ile gösterilir.
:::

::: lean def:kkc-fractional
:::

Sabit bir zayıf örtünün bedeli $p$'ye göre azalmaz. Dolayısıyla $\mathcal{F}$ zayıf $p$-küçükse her $p' \le p$ için zayıf $p'$-küçüktür. Bir $\mathcal{G}$ örtüsünün göstergesi, yani $\mathcal{G}$ üzerinde $1$, öteki yerlerde $0$ olan fonksiyon, bedeli aynı olan bir zayıf örtüdür. Demek ki $p$-küçük olan her yukarı küme zayıf $p$-küçüktür.

::: proposition prop:kkc-fractional (Kesirli eşik ikisinin arasındadır) {lean="none: `q_f ≤ p_c` needs a duality argument; the proof is long"}
Aşikâr olmayan her $\mathcal{F}$ yukarı kümesi için $q(\mathcal{F}) \le q_f(\mathcal{F}) \le p_c(\mathcal{F})$ olur.
:::

::: proof
Yukarı küme $q = q(\mathcal{F})$'de $q$-küçüktür, dolayısıyla zayıf $q$-küçüktür ve supremumun tanımı gereğince $q \le q_f$'dir.

İkinci sınır için $g$, $p$'de bedeli en çok $1/2$ olan bir zayıf örtü ve $Y = \sum_{T \subseteq X_p} g(T)$ olsun. $X_p \in \mathcal{F}$ ise $X_p$ bir $S \in \mathcal{H}$ içerir ve $g \ge 0$ olduğundan $Y \ge \sum_{T \subseteq S} g(T) \ge 1$ olur. Markov eşitsizliği gereğince (@thm:markov-inequality)
$$ \mu_p(\mathcal{F}) \le \mathbb{P}(Y \ge 1) \le \mathbb{E}[Y] = \sum_{T \subseteq X} g(T) \, \mathbb{P}(T \subseteq X_p) = \sum_{T \subseteq X} g(T) \, p^{|T|} \le \frac{1}{2} . $$
$\mu_p(\mathcal{F})$ kesin artan olduğundan $p \le p_c(\mathcal{F})$ olur. Bu, $\mathcal{F}$'nin zayıf $p$-küçük olduğu her $p$ için geçerlidir, dolayısıyla $q_f(\mathcal{F})$ supremumu en çok $p_c(\mathcal{F})$'dir.
:::

Talagrand, $p_c \le K q_f \ln \ell$ sınırını sanı olarak ortaya attı. $q \le q_f$ olduğundan bu, Kahn ve Kalai sanısından daha zayıftır. Önce o ispatlandı: 2019'da K. Frankston, J. Kahn, B. Narayanan ve J. Park tarafından [@frankston2021]. @sec:kkc-park-pham kısmında daha güçlü teoremin bir sonucudur.

## Yayılmış ölçüler

$q_f$ için, dolayısıyla $q$ için bir üst sınır, hiçbir küçük kümeyi kayırmayan rastgele bir minimal elemandan gelir. @prop:kkc-log-gap önermesinin ispatı düzgün dağılımlı rastgele transversali bu biçimde kullandı.

::: definition def:kkc-spread (Yayılmış ölçü)
$\mathcal{H}$, $X$'in alt kümelerinden oluşan boş olmayan bir aile ve $\tau > 0$ olsun. $\mathcal{H}$ üzerindeki bir $\nu$ olasılık ölçüsü şu eşitsizliği sağlıyorsa ona $\tau$ parametreli bir **yayılmış ölçü** (spread measure) ya da $\tau$-yayılmış denir:
$$ \nu \big( \{ S \in \mathcal{H} : T \subseteq S \} \big) \le \tau^{|T|} \quad \text{şu kümelerin her biri için: } T \subseteq X . $$
$\mathcal{H}$ üzerindeki düzgün ölçü $\tau$-yayılmışsa $\mathcal{H}$ ailesi $\tau$-yayılmıştır.
:::

::: lean def:kkc-spread
:::

$T = \emptyset$ için koşul $1 \le 1$ olur. Bir tek $x$ noktası için, rastgele bir üyenin $x$'i en çok $\tau$ olasılıkla içerdiğini söyler. Daha büyük $T$ için sınır $|T|$ ile birlikte düşer; noktaları birbirinden bağımsız olarak $\tau$ olasılıkla seçilen bir küme için de böyle olurdu.

::: proposition prop:kkc-spread-bound (Yayılmış bir ölçü eşikleri sınırlar) {lean="none: a double count with the spread measure; the proof is long"}
$\mathcal{F}$, minimal elemanlarının $\mathcal{H}$ ailesi $\tau$-yayılmış bir ölçü taşıyan, aşikâr olmayan bir yukarı küme olsun. O zaman her $p \ge \tau$'da $\mathcal{F}$'nin her zayıf örtüsünün bedeli en az $1$'dir. Özel olarak $q_f(\mathcal{F}) \le \tau$ ve $q(\mathcal{F}) < \tau$ olur.
:::

::: proof
$\nu$ bu ölçü, $S$, $\mathcal{H}$'nin dağılımı $\nu$ olan rastgele bir üyesi ve $g$ bir zayıf örtü olsun. $S$'nin her değeri $\sum_{T \subseteq S} g(T) \ge 1$ eşitsizliğini sağlar. $S$ üzerinden beklenen değer alın:
$$ 1 \le \mathbb{E} \Big[ \sum_{T \subseteq S} g(T) \Big] = \sum_{T \subseteq X} g(T) \, \nu \big( \{ S : T \subseteq S \} \big) \le \sum_{T \subseteq X} g(T) \, \tau^{|T|} . $$
Demek ki $\tau$'daki bedel en az $1$'dir ve $p \ge \tau$'daki bedel en az onun kadardır. Dolayısıyla $\mathcal{F}$, $p \ge \tau$ için zayıf $p$-küçük değildir ve $q_f(\mathcal{F}) \le \tau$ olur. Bir örtü, bedeli aynı olan bir zayıf örtü verir, dolayısıyla @sec:kkc-expectation kısmındaki $c(p)$ en küçük bedeli $c(\tau) \ge 1 > 1/2$ eşitsizliğini sağlar. $\mathcal{F}$, $q = q(\mathcal{F})$'de $q$-küçük olduğundan $q(\mathcal{F}) \ne \tau$, dolayısıyla $q(\mathcal{F}) < \tau$ elde ederiz.
:::

Karşıtı da bir $2$ çarpanı farkıyla doğrudur. Doğrusal programların dualitesi gereğince, $\mathcal{F}$ zayıf $p$-küçük değilse $\mathcal{H}$ üzerinde, her $T$ için $\nu(\{ S : T \subseteq S \}) \le 2 p^{|T|}$ olan bir $\nu$ olasılık ölçüsü vardır. Demek ki $q_f$, minimal elemanlar üzerindeki en iyi ölçünün ne kadar yayılmış olabileceğini ölçer. Bu olguyu kullanmayız.

::: example ex:kkc-pm-spread ($K_n$'nin mükemmel eşlemeleri yayılmıştır)
$n$ çift sayı olsun ve $M$, $K_n$'nin düzgün dağılımlı rastgele bir mükemmel eşlemesi olsun. Eşleme olmayan bir $T$ ayrıt kümesi hiçbir mükemmel eşlemenin içinde değildir. $T$, $t$ ayrıtlı bir eşlemeyse $T$'yi içeren mükemmel eşlemeler, öteki $n - 2t$ köşenin mükemmel eşlemeleridir, dolayısıyla
$$ \mathbb{P}(T \subseteq M) = \frac{(n - 2t - 1)!!}{(n - 1)!!} = \frac{1}{(n - 1)(n - 3) \cdots (n - 2t + 1)} . $$
Payda, $(n - 1)!!$'in $n/2$ çarpanından en büyük $t$ tanesinin çarpımıdır. Bunların geometrik ortalaması en az, $n/2$ çarpanın hepsinin geometrik ortalaması olan $\big( (n - 1)!! \big)^{2/n}$'dir. Demek ki $\tau = \big( (n - 1)!! \big)^{-2/n}$ ile $\mathbb{P}(T \subseteq M) \le \tau^t$'dir ve düzgün ölçü $\tau$-yayılmıştır. @prop:kkc-spread-bound gereğince, mükemmel eşlemesi olan çizgelerin $\mathcal{F}$ yukarı kümesi için $q(\mathcal{F}) < \tau$ olur. @eq:kkc-pm-q-low ile birlikte bu, @fig:kkc-gap içindeki bandı verir; @fig:kkc-spread ise küçük $n$ için kökleri gösteriyor.
:::

::: figure fig:kkc-spread {fig=d4-kkc-spread width=1}
$K_n$'nin mükemmel eşlemeleri üzerindeki düzgün ölçü yayılmıştır. $n = 6$, $8$, $10$ ve $12$ için ve $t$ ayrıtlı bir $T$ eşlemesi için noktalar $\mathbb{P}(T \subseteq M)$'nin $t$'inci kökünü, aynı renkteki kesikli doğru $\tau = \big( (n - 1)!! \big)^{-2/n}$'yi gösterir. $n = 6$ için kökler $0.2$, $0.2582$ ve $0.4055 = \tau$'dur. Her eğri kendi doğrusuna, $T$'nin tam bir eşleme olduğu $t = n/2$'de ulaşır.
:::

Hiçbir küçük küme bir ailenin üyelerinin büyük bir kesrinin içinde değilse o aile iyi yayılmıştır. @sec:kkc-consequences kısmında küçük bir $\tau$, bir sonraki kısmın teoremi yoluyla eşikler verir.

::: check chk:kkc-conjecture
1. $\mathcal{H}$, $m$ noktalı bir kümenin $k$ büyüklüğündeki $\binom{m}{k}$ alt kümesinin ailesi olsun. $k = 2$ ve $m = 4$ iken $\mathcal{H}$'nin $\tau$-yayılmış olduğu en küçük $\tau$'yu bulun.
2. @ex:kkc-three-families örneğindeki $\mathcal{F}_3$ yukarı kümesinin, bir örtünün göstergesi olmayan bir zayıf örtüsünü verin.
3. $s \ge 1$ noktalı bir $S$ kümesi için $\mathcal{H} = \{ S \}$ olsun. $\mathcal{H}$'nin $\tau$-yayılmış olduğu en küçük $\tau$'yu bulun. @prop:kkc-spread-bound, $S$'yi içeren kümelerin yukarı kümesi için ne verir?
:::
