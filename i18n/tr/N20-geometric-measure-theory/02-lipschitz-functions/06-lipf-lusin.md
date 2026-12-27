---
title: Lipschitz fonksiyonları neredeyse sürekli türevlenebilirdir
source: content/N20-geometric-measure-theory/02-lipschitz-functions/06-lipf-lusin.md
source_hash: "e9e4f4c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küçük ölçülü bir küme çıkararak bir Lipschitz dönüşümünü $C^1$ sınıfından bir dönüşüm hâline getirebiliriz. Türev ölçülebilir bir fonksiyondur, bu yüzden büyük bir kompakt küme üzerinde süreklidir. Fark bölümleri büyük bir kompakt küme üzerinde düzgün yakınsar. Sonra Whitney teoremi dönüşümü genişletir.

## Ölçüler için Lusin teoremi

N6'da bir gerçek fonksiyon için bu türden teoremler vardır (@thm:mfn-lusin ve @prop:rmk-lusin). Bize verilen bir kümenin içindeki kompakt kümeler ve dönüşümler gerekir.

::: lemma lem:lipf-lusin-measure (Sonlu ölçülü bir küme üzerinde Lusin teoremi)
$\mu$, $\mathbb{R}^n$ üzerinde kompakt kümelerde sonlu olan bir Borel ölçüsü olsun. $A \subseteq \mathbb{R}^n$, $\mu(A) < \infty$ olan bir Borel kümesi, $h \colon A \to \mathbb{R}^k$ bir Borel dönüşümü ve $\varepsilon > 0$ olsun. Öyle bir $K \subseteq A$ kompakt kümesi vardır ki $\mu(A \setminus K) < \varepsilon$ olur ve $h$'nin $K$'ye kısıtlaması süreklidir.
:::

::: proof
$j \ge 1$ için $\mathbb{R}^k$'yi, kenarı $2^{-j}$ olan ve köşeleri $2^{-j} \mathbb{Z}^k$ kümesinin noktalarında bulunan yarı açık küplere bölelim. $h_j(x)$, $h(x)$'i içeren küpün alt köşesi olsun. O zaman $|h_j - h| \le \sqrt k \, 2^{-j}$ olur ve $h_j$'nin sayılabilir sayıda değeri vardır. Böylece $A$, üzerlerinde $h_j$'nin sabit olduğu sayılabilir sayıda ayrık $A_{j,1}, A_{j,2}, \dots$ Borel kümesinin birleşimidir.

$\mu(A) < \infty$ olduğundan öyle bir $m$ sayısı vardır ki $i > m$ olan $A_{j,i}$ kümelerinin birleşiminin ölçüsü $2^{-j-1} \varepsilon$'dan küçüktür. @thm:rmk-regular gereğince $\mu$ ölçüsü Borel kümeleri üzerinde içten düzenlidir. Bu yüzden $i \le m$ için $\mu(A_{j,i} \setminus K_{j,i}) < \frac1m 2^{-j-1} \varepsilon$ olacak şekilde $K_{j,i} \subseteq A_{j,i}$ kompakt kümeleri vardır. $K_j$ bunların birleşimi olsun. Bu küme kompakttır ve $\mu(A \setminus K_j) < 2^{-j} \varepsilon$ olur. $K_{j,1}, \dots, K_{j,m}$ kümeleri kompakt ve ayrıktır, bu yüzden aralarındaki uzaklıklar pozitiftir ve $h_j$, $K_j$ üzerinde süreklidir.

$K = \bigcap_j K_j$ kümesi kompakttır ve $\mu(A \setminus K) < \sum_j 2^{-j} \varepsilon = \varepsilon$ olur. $K$ üzerinde sürekli $h_j$ fonksiyonları $h$'ye düzgün yakınsar, bu yüzden $h$, $K$ üzerinde süreklidir.
:::

$A$ ve $h$ yalnızca $\mu$'nün tamlamasına göre ölçülebilirse lemma yine geçerlidir. $\mu(A \setminus A') = 0$ olan öyle bir $A' \subseteq A$ Borel kümesi vardır ki $h$ bu küme üzerinde bir Borel dönüşümüdür.

## Yaklaşım

::: theorem thm:lipf-lusin (Lipschitz dönüşümlerine C^1 dönüşümlerle yaklaşım)
$f \colon \mathbb{R}^n \to \mathbb{R}^N$ Lipschitz ve $\varepsilon > 0$ olsun. $C^1$ sınıfından öyle bir $g \colon \mathbb{R}^n \to \mathbb{R}^N$ dönüşümü vardır ki $f(x) \ne g(x)$ olan veya $f$'nin türevlenebilir olmadığı veya $Df(x) \ne Dg(x)$ olan $x$ noktalarının kümesinin ölçüsü $\varepsilon$'dan küçüktür.
:::

Buna bir Lipschitz dönüşümünün **Lusin yaklaşımı** (Lusin approximation) denir.

::: proof
$D$, $f$'nin türevlenebilir olduğu noktaların kümesi olsun. @thm:lipf-rademacher ve @lem:lipf-borel gereğince bu, tümleyeninin ölçüsü $0$ olan bir Borel kümesidir ve $Df$, $D$ üzerinde bir Borel dönüşümüdür. $j \in \mathbb{N}$ ve $x \in D$ için şöyle tanımlayalım:
$$ \eta_j(x) = \sup \Big\{ \frac{|f(x + v) - f(x) - Df(x) v|}{|v|} : 0 < |v| \le \tfrac1j \Big\} . $$ {#eq:lipf-lusin-remainder}
Bölüm $v$'ye göre süreklidir, bu yüzden rasyonel koordinatlı $v$ vektörleri aynı supremumu verir. Dolayısıyla $\eta_j$ bir Borel fonksiyonudur. Türevin tanımı gereğince $D$ üzerinde $\eta_j \to 0$ olur.

*Her kabukta bir kompakt küme.* $i \ge 1$ için $A_i = \{x \in D : i - 1 \le |x| < i\}$ olsun. Bu kümeler ayrık ve sınırlıdır, birleşimleri de $D$'dir. Egorov teoremi (@thm:mfn-egorov) gereğince $|A_i \setminus A_i'| < 2^{-i-1} \varepsilon$ olan ve üzerinde $\eta_j \to 0$ yakınsamasının düzgün olduğu ölçülebilir bir $A_i' \subseteq A_i$ kümesi vardır. Bunu bir Borel kümesi olarak alabiliriz, çünkü bir sıfır ölçülü kümeyi dışarıda bırakabiliriz. @lem:lipf-lusin-measure gereğince $|A_i' \setminus K_i| < 2^{-i-1} \varepsilon$ olan ve üzerinde $Df$'nin sürekli olduğu bir $K_i \subseteq A_i'$ kompakt kümesi vardır. $F$, bütün $K_i$ kümelerinin birleşimi olsun. O zaman $|\mathbb{R}^n \setminus F| \le \sum_i |A_i \setminus K_i| < \sum_i 2^{-i} \varepsilon = \varepsilon$ olur.

*Whitney koşulu.* Sınırlı bir küme yalnızca sonlu sayıda $K_i$ kümesiyle kesişir. Bu yüzden $F$ kapalıdır ve boş değildir, çünkü tümleyeninin ölçüsü sonludur. $K_i$ kümeleri ayrık ve kompakttır. Bu yüzden $K_i$'nin her noktasının, başka hiçbir $K_l$ ile kesişmeyen bir komşuluğu vardır ve $Df$, $F$ üzerinde süreklidir. Bir $K \subseteq F$ kompakt kümesi yalnızca sonlu sayıda $K_i$ ile kesişir, bu yüzden $K$ üzerinde $\eta_j \to 0$ yakınsaması düzgündür. $0 < |b - a| \le \frac1j$ olan $a, b \in K$ için $\frac{|f(b) - f(a) - Df(a)(b - a)|}{|b - a|} \le \eta_j(a)$ olur. Böylece $L = Df$ alındığında her koordinatta $t \to 0$ için $\rho_K(t) \to 0$ olur. @thm:lipf-whitney gereğince $F$ üzerinde $g = f$ ve $Dg = Df$ olan, $C^1$ sınıfından bir $g$ dönüşümü vardır. Kötü küme $\mathbb{R}^n \setminus F$ içinde kalır.
:::

İspat, hemen her noktada türevlenebilir olan her sürekli dönüşüm için işler. @thm:lipf-stepanov gereğince, sürekli bir dönüşümün fark bölümlerinin hemen her noktanın yakınında sınırlı olması yeterlidir.

::: example ex:lipf-lusin (Bir köşeyi yuvarlatmak)
Doğru üzerinde $f(x) = |x|$ ve $0 < \delta \le 1$ olsun. $g$ şu olsun:
$$ g(x) = \frac{x^2 + \delta^2}{2\delta} \text{ şunun için: } |x| < \delta , \qquad g(x) = |x| \text{ şunun için: } |x| \ge \delta . $$
$x = \pm\delta$ noktalarında değerler ve türevler uyuşur, bu yüzden $g \in C^1(\mathbb{R})$ olur. $|x| < \delta$ için $g(x) - f(x) = \frac{(\delta - |x|)^2}{2\delta} > 0$ olur. Bu yüzden $\{f \ne g\} = (-\delta, \delta)$ kümesinin ölçüsü $2\delta$'dır. @fig:lipf-lusin bunu beş köşe için gösterir.

$C^1$ sınıfından bir $g$ fonksiyonu $f$'ye hemen her yerde eşit olamaz. Hemen her yerde eşit olan iki sürekli fonksiyon her yerde eşittir ve $f$'nin bir köşesi vardır. Bu yüzden teoremdeki $\varepsilon$ sayısı $0$ olamaz.
:::

::: figure fig:lipf-lusin {fig=n20-lipf-lusin width=0.9}
Beş köşeli bir Lipschitz fonksiyonu (ince) ve $C^1$ sınıfından bir fonksiyon (kalın). Bunlar işaretli beş aralığın dışında eşittir; bu aralıklarda bir parabol, @ex:lipf-lusin içindeki gibi köşeyi yuvarlatır.
:::

::: check chk:lipf-lusin
1. İspat neden bütün $\mathbb{R}^n$ için tek bir kompakt küme değil de kabuklar kullanır?
2. $\{f \ne g\}$ kümesi açıktır. $C^1$ sınıfından olmayan bir $f$ fonksiyonu için boş olabilir mi?
3. $g$, $N = 1$ iken $f$ ve $\varepsilon$ için teoremdeki gibi olsun. $g$ her noktanın yakınında Lipschitz midir? Teoremin ifade edildiği hâliyle, $\mathbb{R}^n$ üzerinde Lipschitz olmak zorunda mıdır?
:::
