---
title: "Güçlü Nullstellensatz"
source: content/A7-commutative-algebra/06-nullstellensatz/04-nlst-strong.md
source_hash: "72a41f22"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V(J)$ üzerinde hangi polinomlar sıfır olur? A4'teki gibi $I(X)$, $X \subseteq k^n$ kümesinin her noktasında sıfır olan polinomların idealidir. Bu kısımda $P = k[x_1, \dots, x_n]$'dir ve $V(J)$, asalların değil, $k^n$'nin noktalarının bir kümesidir.

Bir $N \geq 1$ için $f^N \in J$ ise her $a \in V(J)$'de $f(a)^N = 0$, dolayısıyla $f(a) = 0$ olur. O hâlde her cisim üzerinde şu kapsama geçerlidir:
$$ \operatorname{rad}(J) \subseteq I(V(J)) $$ {#eq:nlst-easy-inclusion}
Örneğin $J = (x^2 + y^2 - 1, y - 1)$ olsun; bunlar bir çember ve bir teğet doğrudur. O zaman
$$ x^2 = (x^2 + y^2 - 1) - (y + 1)(y - 1) \in J , $$
dolayısıyla $x \in \operatorname{rad}(J)$ olur. İki eğri yalnızca $(0, 1)$'de kesişir ve orada $x$ sıfır olur. Ama $x \notin J$'dir, çünkü $J = (x^2, y - 1)$'dir. Doğru ile çemberin çift katlı değmesi $J$'de kayıtlıdır, $V(J)$'de ise kaybolur.

## Bir değişken daha

$f$'nin $\operatorname{rad}(J)$ içinde olup olmadığına karar vermek için Rabinowitsch'in bir yöntemi vardır [@rabinowitsch1930]. Yeni bir $t$ değişkeni ve $tf = 1$ denklemini ekleyin. $f(a) \neq 0$ olan bir $a \in V(J)$ noktasında bu denklemin $t = 1/f(a)$ çözümü vardır. $f$, $V(J)$ üzerinde sıfır olursa genişletilmiş sistemin çözümü yoktur. $J$'den $P[t]$'nin $(J, 1 - tf)$ idealine geçişe **Rabinowitsch hilesi** (Rabinowitsch trick) denir.

::: lemma lem:nlst-rabinowitsch (Radikalde üyelik)
$k$ herhangi bir cisim, $J$, $P$'nin bir ideali ve $f \in P$ olsun. O zaman ancak ve ancak $1$, $P[t]$'nin $(J, 1 - tf)$ idealinin içinde ise $f \in \operatorname{rad}(J)$ olur.
:::

::: proof
$f^N \in J$ olsun. O zaman
$$ 1 = t^N f^N + (1 - t^N f^N) , $$
ayrıca $1 - tf$, $1 - (tf)^N$'yi böler. Demek ki $1 \in (J, 1 - tf)$ olur.

Tersine, $f_i \in J$ ve $g_i, h \in P[t]$ olmak üzere $1 = \sum_i g_i f_i + h\,(1 - tf)$ olsun. $f = 0$ ise $f \in \operatorname{rad}(J)$ olur. $f \neq 0$ olsun. $t = 1/f$ koyun; bu, $P[t]$'den $P[1/f] \subseteq k(x_1, \dots, x_n)$'ye bir homomorfizmadır. Son terim $0$ olur ve şu elde edilir:
$$ 1 = \sum_i g_i(x_1, \dots, x_n, 1/f)\, f_i . $$
$N$, her $g_i$'nin $t$'ye göre derecesinden küçük olmasın. $f^N$ ile çarpmak paydaları yok eder. Demek ki $G_i = f^N g_i(x_1, \dots, x_n, 1/f) \in P$ olmak üzere $f^N = \sum_i G_i f_i$ ve $f^N \in J$ olur.
:::

::: lean lem:nlst-rabinowitsch
:::

Cebirde @fig:nlst-rabinowitsch içindeki $tf = 1$ yüzeyi, @prop:lclz-away-quotient önermesinin $P[t]/(1 - tf) \cong P[1/f]$ izomorfizmasıdır.

::: figure fig:nlst-rabinowitsch {fig=a7-nlst-rabinowitsch width=0.75}
Koordinatları $x$ ve $y$ olan düzlemde $f = x$ için Rabinowitsch hilesi. $f \neq 0$ olan her noktanın üzerinde $t f = 1$ yüzeyinin, $t = 1/f$ yüksekliğinde, tek bir noktası vardır. Yüzeyin $f = 0$ doğrusu üzerinde noktası yoktur ve bu doğruya yaklaşıldıkça yüzey sınırsız yükselir ya da alçalır.
:::

## Teorem

::: theorem thm:nlst-strong (Güçlü Nullstellensatz)
$k$ cebirsel kapalı bir cisim ve $J$, $P = k[x_1, \dots, x_n]$'nin bir ideali olsun. O zaman
$$ I(V(J)) = \operatorname{rad}(J) . $$
Başka bir deyişle, $f$, $J$'nin her ortak sıfırında sıfır olursa bir $N \geq 1$ için $f^N \in J$ olur.
:::

::: proof
Kapsamalardan biri @eq:nlst-easy-inclusion ile verilir. $f \in I(V(J))$ olsun. $(a, c) \in k^n \times k$'nin, $P[t]$'nin $(J, 1 - tf)$ idealinin bir sıfırı olduğunu varsayalım. O zaman $a \in V(J)$'dir, dolayısıyla $f(a) = 0$ ve $1 - c f(a) = 1 \neq 0$ olur; bu bir çelişkidir. Demek ki bu idealin $k^{n+1}$ içinde sıfırı yoktur. @thm:nlst-weak teoreminin 2. maddesi gereğince $1$'i içerir. @lem:nlst-rabinowitsch gereğince $f \in \operatorname{rad}(J)$ olur.
:::

::: lean thm:nlst-strong
:::

Teorem $\mathbb{R}$ üzerinde geçerli değildir; örneğin $V(J) = \emptyset$ olan $J = (x^2 + y^2 + 1)$ için bozulur. Herhangi bir $k$ cismi için değiştirilmiş bir biçimde geçerlidir. $f \in P$, $J$'nin $\overline{k}^n$ içindeki her sıfırında sıfır olursa $f \in \operatorname{rad}(J)$ olur. İspat aynıdır; @thm:nlst-weak yerine @cor:nlst-any-field sonucunun 2. maddesi kullanılır.

@cor:prsp-radical-primes gereğince $\operatorname{rad}(J)$, $J$'yi içeren bütün asalların kesişimidir. Burada $a \in V(J)$ olan $\mathfrak{m}_a$ maksimal idealleri yeterlidir.

## İdealler ve varyeteler

::: proposition prop:nlst-varieties (Radikal idealler ve afin varyeteler)
$k$ cebirsel kapalı bir cisim ve $P = k[x_1, \dots, x_n]$ olsun. $X \mapsto I(X)$ ve $J \mapsto V(J)$ dönüşümleri, $X \subseteq k^n$ afin varyeteleri ile $P$'nin $J$ radikal idealleri arasında birbirinin tersi olan birebir eşlemelerdir. Kapsamaları ters çevirirler. Bu birebir eşlemeler altında:

1. indirgenemez varyeteler asal ideallere karşılık gelir;
2. noktalar maksimal ideallere karşılık gelir.
:::

::: proof
$X = V(S)$ olsun. O zaman $S \subseteq I(X)$, dolayısıyla $V(I(X)) \subseteq V(S) = X$ olur; $X \subseteq V(I(X))$ ise tanım gereği geçerlidir. $I(X)$ ideali radikaldir, çünkü $k$ içinde $f(a)^N = 0$ olması $f(a) = 0$ olmasını gerektirir. $J$ bir radikal ideal ise @thm:nlst-strong gereğince $I(V(J)) = \operatorname{rad}(J) = J$ olur. Demek ki dönüşümler birbirinin tersidir. Tanımları gereği ikisi de kapsamaları ters çevirir.

1. $X$ indirgenemez olsun. O zaman $X \neq \emptyset$, dolayısıyla $1 \notin I(X)$ olur. $fg \in I(X)$ olsun. O zaman $X$, $X \cap V(f)$ ile $X \cap V(g)$ varyetelerinin birleşimidir, dolayısıyla bunlardan biri $X$'tir. O hâlde $f \in I(X)$ ya da $g \in I(X)$ olur ve $I(X)$ asaldır. Tersine, $I(X)$ asal olsun. O zaman $X \neq \emptyset$ olur. $W_1, W_2 \neq X$ varyeteleriyle $X = W_1 \cup W_2$ olduğunu varsayalım. O zaman $I(W_i) \neq I(X)$'tir, dolayısıyla $I(W_i)$ içinde, $I(X)$'in dışında kalan bir $f_i$ vardır. $f_1 f_2$ çarpımı $W_1$ üzerinde de $W_2$ üzerinde de sıfır olur, dolayısıyla $f_1 f_2 \in I(X)$ olur; bu, $I(X)$'in asal olmasıyla çelişir.
2. Bu, @thm:nlst-weak teoreminin 1. maddesidir. Bir maksimal ideal asaldır, dolayısıyla radikaldir.
:::

::: lean prop:nlst-varieties
:::

Her cisim üzerinde $X \mapsto I(X)$ birebirdir ve aynı argümanla $X$ ancak ve ancak $I(X)$ asal ise indirgenemezdir. @fig:nlst-dictionary sözlüğün dört çiftini gösterir.

::: figure fig:nlst-dictionary {fig=a7-nlst-dictionary width=0.85}
$k$ cebirsel kapalı iken $k[x, y]$'nin dört radikal ideali ve varyeteleri. Solda idealler aşağıdan yukarıya doğru büyür. Sağda varyeteler düzlemden boş kümeye doğru küçülür. İlk üç ideal asaldır ve varyeteleri indirgenemezdir. Üçüncüsü maksimaldir ve varyetesi bir noktadır.
:::

A4 her varyeteyi indirgenemez varyetelerin sonlu bir birleşimi olarak yazdı (A4, @prop:noeth-components). $X = V(J)$ için önerme, onun bileşenlerini $J$ üzerinde minimal olan asallara, yani @prop:pdec-isolated-minimal önermesindeki yalıtılmış asallara dönüştürür ve $\operatorname{rad}(J)$ bunların kesişimidir. Bu, @cor:prsp-minimal-components ile uyuşur. $J$'nin bir gömülü asalı (@def:pdec-embedded-prime) bileşen vermez.

## Koordinat halkası

::: definition def:nlst-coordinate-ring (Koordinat halkası)
$k$ bir cisim ve $X \subseteq k^n$ bir afin varyete olsun. $X$'in **koordinat halkası** (coordinate ring) şudur:
$$ k[X] = k[x_1, \dots, x_n]/I(X) . $$
:::

::: lean def:nlst-coordinate-ring
:::

İki polinomun $k[X]$ içindeki sınıfları ancak ve ancak bunlar $X$ üzerinde aynı değerleri alıyorsa aynıdır. Demek ki $k[X]$, polinomlarla verilen $X \to k$ fonksiyonlarının halkasıdır. $x_1, \dots, x_n$'nin sınıfları koordinat fonksiyonlarıdır ve halkayı üretirler. $k[X]$ halkası indirgenmiş bir afin cebirdir ve ancak ve ancak $X$ indirgenemez ise tamlık bölgesidir.

Şimdi $k$ cebirsel kapalı olsun. Her indirgenmiş $A$ afin cebiri bir koordinat halkasıdır. Gerçekten de $J$ radikal olmak üzere $A \cong P/J$ olur ve $J = I(V(J))$'dir, dolayısıyla $A \cong k[V(J)]$ olur. $k[X]$'in maksimal idealleri, $\mathfrak{m}_a \supseteq I(X)$ olan $\mathfrak{m}_a$ maksimal ideallerinin, yani $a \in X$ olanların görüntüleridir. Demek ki $X$'in noktaları $k[X]$'in maksimal idealleridir.

::: example ex:nlst-coordinate-rings
$k$ cebirsel kapalı olsun.

1. $y = x^2$ parabolünün koordinat halkası $k[x, y]/(y - x^2) \cong k[x]$'tir; bu, bir doğrununkiyle aynıdır.
2. $xy = 1$ hiperbolünün koordinat halkası $k[x, y]/(xy - 1) \cong k[x, 1/x]$'tir. Bu halka $k$-cebiri olarak $k[x]$'e izomorf değildir, çünkü sabit olmayan tersinir elemanları vardır.
3. $y^2 = x^3$ sivri noktalı eğrisinin koordinat halkası, @exr:intx-cusp-curve gereğince $k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$'tür. Bu bir tamlık bölgesidir, dolayısıyla eğri indirgenemezdir.
4. $xy = 0$ ile verilen iki eksenin koordinat halkası $k[x, y]/(xy)$'dir ve bu bir tamlık bölgesi değildir.

Her durumda ideal, tekrarlanan çarpanı olmayan bir polinom tarafından üretilir. $k[x, y]$ tek türlü çarpanlama bölgesinde böyle bir ideal radikaldir, dolayısıyla güçlü Nullstellensatz gereğince $I(X)$'tir.
:::

$k$-cebirlerinin bir $\varphi : k[Y] \to k[X]$ homomorfizması, @prop:nlst-residue-fields önermesinin 2. maddesi gereğince, ters yönde bir $X \to Y$ dönüşümü verir: $\mathfrak{n} \mapsto \varphi^{-1}(\mathfrak{n})$. $Y \subseteq k^r$ ise ve $\varphi$, $y_j$'nin sınıfını $p_j$'ye gönderiyorsa bu, $a \mapsto (p_1(a), \dots, p_r(a))$ dönüşümüdür. Sıradaki kısım bunu $Y = k^r$ için kullanır.

::: check chk:nlst-strong
1. $\mathbb{C}[x, y]$ içinde $J = (x^2 y^3)$ için $I(V(J))$'yi bulun.
2. $1 = t^2 x^2 + (1 + tx)(1 - tx)$ özdeşliğini kullanarak $x$'in $J = (x^2 + y^2 - 1, y - 1)$'in radikalinde olduğunu gösterin. $2$ üssü nereden gelir?
3. $k$ cebirsel kapalı olsun ve $f, g \in k[x, y]$, $V(f) = V(g)$ olan indirgenemez polinomlar olsun. Bir $c \neq 0$ sabiti için $g = cf$ olduğunu gösterin.
:::
