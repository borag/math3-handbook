---
title: Fonksiyonun limiti
source: content/N1-calculus/05-continuity/01-cont-function-limits.md
source_hash: "95e67385"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x) = \dfrac{x^2 - 1}{x - 1}$ formülü $x = 1$ noktasında bir değer vermez, çünkü orada $0/0$ ister. 1'e yakın noktalarda ise sorunsuz değerler verir:

| $x$ | $0.9$ | $0.99$ | $0.999$ | $1.001$ | $1.01$ | $1.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $f(x)$ | $1.9$ | $1.99$ | $1.999$ | $2.001$ | $2.01$ | $2.1$ |

$x$ iki yandan da 1'e yaklaştıkça değerler 2'ye yaklaşır. Okulda bu $\lim_{x \to 1} f(x) = 2$ diye yazılır ve sadeleştirerek bulunur: $x \ne 1$ için $f(x) = x + 1$. Bir tablo limiti ispatlayamaz, çünkü yalnızca sonlu sayıda nokta gösterir. Dizinin limiti (@def:sequence-limit) gibi bir tanıma ihtiyacımız var; bu tanımda $n$ indisinin yerini $x$'in 1'e uzaklığı alır.

$a = 1$ yakınında $f(x) = x^2$ fonksiyonunu alın; burada değerler $L = 1$'e yaklaşır. İçinde sayı olan bir soru sorun: $x^2$'nin 1'e uzaklığı $0.5$'ten az olsun diye $x$ 1'e ne kadar yakın olmalıdır? $0.5 < x^2 < 1.5$, yani $0.707\dots < x < 1.224\dots$ olmalıdır. Demek ki $|x - 1| < 0.22$ olan her $x$ işe yarar. $0.2$ toleransı için aynı hesap $0.894\dots < x < 1.095\dots$ verir ve $|x - 1| < 0.09$ olan her $x$ işe yarar. @fig:cont-epsilon-delta iki cevabı kutular olarak çiziyor. Değerler üzerindeki tolerans yüksekliği $2\varepsilon$ olan yatay bir bant, izin verilen girdiler ise genişliği $2\delta$ olan dikey bir banttır. Dikey bandın üzerinde grafik, iki bandın kesiştiği kutunun içinde kalır.

::: figure fig:cont-epsilon-delta {fig=n1-epsilon-delta width=1}
$a = 1$ yakınında $x^2$'nin grafiği, $L = 1$. Yatay bant, $L$'ye uzaklığı $\varepsilon$'dan az olan değerleri tutar. Genişliği $2\delta$ olan dikey bandın üzerinde grafik kutunun içinde kalır. (a) $\varepsilon = 0.5$ için $\delta \le 0.22$ olan her $\delta$ işe yarar. (b) Daha küçük $\varepsilon = 0.2$ için kutu daha dar olmalıdır: $\delta \le 0.095$.
:::

Daha küçük bir $\varepsilon$ daha küçük bir $\delta$ ister. Her $\varepsilon$ için cevap verebiliyorsak limit $L$'dir. İki ayrıntıya dikkat etmek gerekir. Fonksiyonun $a$'da tanımlı olması gerekmez ve oradaki değeri hiçbir rol oynamaz, bu yüzden yalnızca $x \ne a$ noktalarına bakarız. Ayrıca $a$'nın yakınında tanım kümesinin noktaları bulunmalıdır, yoksa soru boştur.

::: definition def:function-limit (Fonksiyonun limiti)
$D$ gerçek sayılardan oluşan bir küme, $f : D \to \mathbb{R}$ bir fonksiyon ve $a$, $r > 0$ olan her $(a - r, a + r)$ aralığı $D$'nin $a$'dan farklı bir noktasını içerecek biçimde bir gerçek sayı olsun. Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $L$ sayısı $a$ noktasında **fonksiyonun limiti**dir (limit of a function) ve $\lim_{x \to a} f(x) = L$ ya da $x \to a$ iken $f(x) \to L$ yazılır:
$$ |f(x) - L| < \varepsilon \quad\text{şu koşulu sağlayan her } x \in D \text{ için: } 0 < |x - a| < \delta . $$ {#eq:cont-limit-def}
:::

::: lean def:function-limit
:::

$0 < |x - a|$ koşulu $a$ noktasının kendisini dışarıda bırakır. $a$ için konan koşul, birden fazla noktası olan bir aralığın her noktasında ve her uç noktasında sağlanır. Bu yüzden aralıklar üzerindeki fonksiyonlar için bir kısıtlama değildir. Bu koşulla bir fonksiyonun $a$'da en fazla bir limiti vardır.

::: proposition prop:cont-limit-unique (Limit tektir)
$\lim_{x \to a} f(x) = L$ ve $\lim_{x \to a} f(x) = M$ ise $L = M$ olur.
:::

::: proof
$L \ne M$ olduğunu varsayalım ve $\varepsilon = |L - M|/2 > 0$ alalım. İki limit bize $\delta_1$ ve $\delta_2$ sayılarını verir. $\delta$, bunların küçüğü olsun ve $0 < |x - a| < \delta$ olan bir $x \in D$ noktası seçelim. Böyle bir nokta $a$ için konan koşuldan dolayı vardır. O zaman $|L - M| \le |L - f(x)| + |f(x) - M| < 2\varepsilon = |L - M|$ olur ve bu yanlıştır.
:::

::: lean prop:cont-limit-unique
:::

$\lim_{x \to a} f(x) = L$ ispatı, her $\varepsilon$ değerini bir $\delta$ değerine çeviren bir tariftir. Tarifi dizilerde olduğu gibi buluruz: $|f(x) - L|$ ifadesini bir $|x - a|$ çarpanı ile başka bir ifadenin çarpımı olarak yazın ve o ifadeyi sınırlayın.

::: example ex:cont-limit-proofs (Tanımdan limitler)
1. $\lim_{x \to 3} (2x + 1) = 7$. Burada $|(2x + 1) - 7| = 2|x - 3|$ olur. $\varepsilon > 0$ verilsin ve $\delta = \varepsilon/2$ olsun. $0 < |x - 3| < \delta$ ise $|(2x + 1) - 7| < 2\delta = \varepsilon$ olur.
2. $\lim_{x \to 1} x^2 = 1$. Burada $|x^2 - 1| = |x - 1|\,|x + 1|$ olur. İkinci çarpan sabit değildir, bu yüzden önce $x$'i 1'in yakınında tutarız: $|x - 1| < 1$ ise $0 < x < 2$ ve $|x + 1| < 3$ olur. $\varepsilon > 0$ verilsin ve $\delta = \min(1, \varepsilon/3)$ olsun. $0 < |x - 1| < \delta$ ise $|x^2 - 1| < 3\delta \le \varepsilon$ olur. $\varepsilon = 0.5$ için bu $\delta = 1/6$ verir ve bu değer @fig:cont-epsilon-delta içindeki en iyi $\delta \approx 0.22$ değerinden küçüktür. İşe yarayan her $\delta$ yeterince iyidir.
3. $\lim_{x \to 1} \dfrac{x^2 - 1}{x - 1} = 2$. $x \ne 1$ için fonksiyon $x + 1$'e eşittir, bu yüzden $|f(x) - 2| = |x - 1|$ olur ve $\delta = \varepsilon$ işe yarar. Tanım hiçbir zaman $x = 1$ noktasına bakmaz.
4. $\lim_{x \to 2} \dfrac1x = \dfrac12$. Burada $\left|\dfrac1x - \dfrac12\right| = \dfrac{|x - 2|}{2|x|}$ olur. $|x - 2| < 1$ ise $x > 1$ olur ve kesir $|x - 2|/2$'den küçüktür. Böylece $\delta = \min(1, 2\varepsilon)$ işe yarar.
:::

::: example ex:cont-no-limit (Limiti olmayan bir fonksiyon)
$x < 0$ için $H(x) = 0$ ve $x \ge 0$ için $H(x) = 1$ olsun. $H$'nin 0'da limiti olmadığını gösterelim. $\lim_{x \to 0} H(x) = L$ olduğunu varsayalım ve $\varepsilon = \tfrac12$ alalım. Her $(-\delta, \delta)$ aralığı, $H(x) = 0$ olan bir $x < 0$ noktası ve $H(x) = 1$ olan bir $x > 0$ noktası içerir. İki değerin de $L$'ye uzaklığı $\tfrac12$'den az olurdu, bu yüzden $1 = |1 - 0| < \tfrac12 + \tfrac12$ olurdu ve bu yanlıştır.
:::

$H$'nin limiti yoktur, çünkü fonksiyon 0'ın iki yanında iki farklı şey yapar. Her yan kendi başına düzgün davranır ve tek yönlü bir limit yalnızca bir yanı görür. @fig:cont-one-sided, iki yanı iki farklı yüksekliğe yaklaşan bir fonksiyonu gösteriyor.

::: figure fig:cont-one-sided {fig=n1-one-sided-limits width=0.8}
$x < 1$ için $f(x) = 1 + x^2/2$ ve $x \ge 1$ için $f(x) = x - \tfrac12$ olan fonksiyon. Soldan değerler $\tfrac32$'e yaklaşır (içi boş nokta); sağdan $\tfrac12$'e yaklaşırlar ve bu sayı aynı zamanda $f(1)$'dir (içi dolu nokta). İki tek yönlü limit vardır ve birbirinden farklıdır, bu yüzden $\lim_{x \to 1} f(x)$ yoktur.
:::

::: definition def:one-sided-limit (Tek yönlü limitler)
$f : D \to \mathbb{R}$ olsun ve $a$, $r > 0$ olan her $(a, a + r)$ aralığı $D$'nin bir noktasını içerecek biçimde bir sayı olsun. Her $\varepsilon > 0$ için, $a < x < a + \delta$ olan her $x \in D$ için $|f(x) - L| < \varepsilon$ olacak biçimde bir $\delta > 0$ varsa, $L$ sayısı $f$'nin $a$'da sağdan **tek yönlü limit**idir (one-sided limit) ve $\lim_{x \to a^+} f(x) = L$ yazılır. Soldan limit $\lim_{x \to a^-} f(x)$ aynı biçimde, $a - \delta < x < a$ ile tanımlanır.
:::

::: lean def:one-sided-limit
:::

Yukarıdaki $H$ için $\lim_{x \to 0^-} H(x) = 0$ ve $\lim_{x \to 0^+} H(x) = 1$ olur: her yanda fonksiyon sabittir ve her $\delta$ işe yarar. Bir aralığın uç noktasında yalnızca bir yan vardır. Örneğin $\lim_{x \to 0^+} \sqrt x = 0$ olur, çünkü $0 < x < \varepsilon^2$ için $\sqrt x < \varepsilon$ olur.

::: proposition prop:cont-two-sides (Bir limit, iki eşit tek yönlü limittir)
Her $(a - r, a + r)$ aralığında $a$'nın iki yanında da $D$'nin noktaları bulunsun. O zaman $\lim_{x \to a} f(x) = L$ eşitliği ancak ve ancak $a$'daki iki tek yönlü limit de var ve $L$'ye eşitse sağlanır.
:::

::: proof
$\lim_{x \to a} f(x) = L$ ise bir $\varepsilon$ için bulunan $\delta$ her yan için işe yarar, çünkü $a < x < a + \delta$ ve $a - \delta < x < a$ koşullarının ikisi de $0 < |x - a| < \delta$ koşulunu gerektirir. Tersine, iki tek yönlü limit $L$ olsun ve $\varepsilon > 0$ verilsin. İki yan bize $\delta_1$ ve $\delta_2$ verir. $\delta = \min(\delta_1, \delta_2)$ ile $0 < |x - a| < \delta$ olan her $x$ iki yandan birinde bulunur, bu yüzden $|f(x) - L| < \varepsilon$ olur.
:::

::: lean prop:cont-two-sides
:::

Son tür limitte $x$ sınırsız büyür. $f(x) = \dfrac{2x + 1}{x + 1}$ fonksiyonu $x = 1, 5, 100$ noktalarında $1.5$, $1.833\dots$, $1.990\dots$ değerlerini alır. Değerler 2'ye yaklaşır ve @fig:cont-limit-at-infinity grafiğin 2 düzeyi çevresindeki bir bandın içine girip orada kaldığını gösteriyor. Şimdi soru “$a$'ya ne kadar yakın” değil, “ne kadar büyük” sorusudur.

::: figure fig:cont-limit-at-infinity {fig=n1-limit-at-infinity width=0.8}
$f(x) = (2x + 1)/(x + 1) = 2 - 1/(x + 1)$ fonksiyonunun grafiği. $\varepsilon = 0.2$ için grafik, $x > M = 4$ olan bütün $x$ değerlerinde $|y - 2| < \varepsilon$ bandının içinde kalır. Daha küçük bir $\varepsilon$, daha büyük bir $M$ ister.
:::

::: definition def:limit-at-infinity (Sonsuzda limit)
$f : D \to \mathbb{R}$ olsun ve $D$ üstten sınırlı olmasın. Her $\varepsilon > 0$ için, $x > M$ olan her $x \in D$ için $|f(x) - L| < \varepsilon$ olacak biçimde bir $M$ sayısı varsa, $L$ sayısı $f$'nin **sonsuzda limit**idir (limit at infinity) ve $\lim_{x \to \infty} f(x) = L$ yazılır. $\lim_{x \to -\infty} f(x)$ limiti, alttan sınırlı olmayan bir $D$ kümesi için aynı biçimde, $x < M$ ile tanımlanır.
:::

::: lean def:limit-at-infinity
:::

Örnekte $|f(x) - 2| = \dfrac{1}{x + 1}$ olur ve bu, $x > 1/\varepsilon - 1$ iken $\varepsilon$'dan küçüktür. Böylece $M = 1/\varepsilon - 1$ işe yarar ve $\varepsilon = 0.2$ için şekildeki gibi $M = 4$ olur. Bir $(a_n)$ dizisi $D = \{1, 2, 3, \dots\}$ kümesi üzerinde bir fonksiyondur ve bir dizi için @def:limit-at-infinity ile @def:sequence-limit aynı şeyi söyler.

::: remark rem:cont-infinite-limits (Sonsuz limitler)
Bir fonksiyon bir noktanın yakınında sınırsız da büyüyebilir. Her $K$ sayısı için, $0 < |x - a| < \delta$ olan her $x \in D$ için $f(x) > K$ olacak biçimde bir $\delta > 0$ varsa $\lim_{x \to a} f(x) = \infty$ yazarız. Örneğin $\lim_{x \to 0} 1/x^2 = \infty$ olur ve $K > 0$ için $\delta = 1/\sqrt K$ alınır. Sözcüklerde aynı değişiklik $\lim_{x \to \infty} f(x) = \infty$ tanımını ve tek yönlü biçimleri verir. Sonsuz limit, limitin var olmamasının bir biçimidir; yalnızca daha kesin tarif edilmiştir.
:::

::: pitfall pit:cont-plug-in
Okulda bir limit çoğu zaman $x = a$ değerini formülde yerine koyarak bulunur. Bu tanım değildir ve yanlış cevap verebilir. @ex:cont-no-limit içindeki $H$ için $H(0) = 1$ değeri vardır ama limit yoktur. $(x^2 - 1)/(x - 1)$ için limit vardır ama değer yoktur. Limit yalnızca $a$'nın yakınındaki noktalara bakar, hiçbir zaman $a$'ya bakmaz. $x = a$ koymak ancak ve ancak fonksiyon @sec:cont-continuity kısmındaki anlamda sürekliyse doğrudur.
:::

::: check chk:cont-function-limits
1. $\lim_{x \to 4} (5 - 3x) = -7$ için $\varepsilon = 0.03$ için işe yarayan bir $\delta$ verin ve $\delta$ için $\varepsilon$ cinsinden bir formül yazın.
2. $\lim_{x \to 0^-} \dfrac{|x|}{x}$ ve $\lim_{x \to 0^+} \dfrac{|x|}{x}$ limitlerini bulun. $\lim_{x \to 0} \dfrac{|x|}{x}$ var mıdır?
3. $\lim_{x \to \infty} \dfrac{x}{x + 3} = 1$ için $\varepsilon = 0.01$ için işe yarayan bir $M$ bulun.
:::
