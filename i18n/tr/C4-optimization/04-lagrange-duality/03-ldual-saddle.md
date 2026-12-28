---
title: Eyer noktaları ve minimaks
source: content/C4-optimization/04-lagrange-duality/03-ldual-saddle.md
source_hash: "3b9ac268"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Primal problem de dual problem de Lagrange fonksiyonuyla yazılabilir. Primal problemin kısıtları, fiyatlar üzerinden alınan bir supremumun içinde kaybolur.

::: proposition prop:ldual-sup-lagrange (Supremum olarak primal)
$x \in D$ için şu sağlanır:
$$ \sup_{\lambda \ge 0, \, \nu} \mathcal{L}(x, \lambda, \nu) = \begin{cases} f(x) & \text{eğer } x \text{ olurlu ise,} \\ +\infty & \text{aksi hâlde.} \end{cases} $$
Dolayısıyla $p^* = \inf_{x \in D} \sup_{\lambda \ge 0, \nu} \mathcal{L}(x, \lambda, \nu)$ ve $d^* = \sup_{\lambda \ge 0, \nu} \inf_{x \in D} \mathcal{L}(x, \lambda, \nu)$ olur.
:::

::: proof
Bir $i$ için $g_i(x) > 0$ ise diğer fiyatları $0$ tutup $\lambda_i \to \infty$ alın. $h_j(x) \ne 0$ ise $\nu_j$'yi $h_j(x)$'in işaretiyle $\pm\infty$'a götürün. Her iki durumda da $\mathcal{L} \to +\infty$ olur. $x$ olurlu ise her $\lambda_i g_i(x) \le 0$ ve her $h_j(x) = 0$ olduğundan $\mathcal{L}(x, \lambda, \nu) \le f(x)$ olur ve eşitlik $\lambda = 0$ için sağlanır. $d^*$ formülü ise $q$'nun tanımıdır.
:::

::: lean prop:ldual-sup-lagrange
:::

Demek ki primal problemde önce minimize eden taraf hamle yapar, fiyatları ise ardından rakibi seçer. Dual problemde fiyatlar önce hamle yapar. Zayıf dualite, ikinci hamleyi yapmanın hiçbir zaman daha kötü olmadığını söyler ve bu, iki değişkenli her fonksiyon için geçerlidir.

::: proposition prop:ldual-minimax-inequality (Minimaks eşitsizliği)
$X$ ve $Y$ herhangi iki küme ve $F \colon X \times Y \to \mathbb{R}$ olsun. O zaman şu sağlanır:
$$ \sup_{y \in Y} \inf_{x \in X} F(x, y) \le \inf_{x \in X} \sup_{y \in Y} F(x, y) . $$
:::

::: proof
Her $x' \in X$ ve $y' \in Y$ için $\inf_x F(x, y') \le F(x', y') \le \sup_y F(x', y)$ olur. Sol taraf $x'$ noktasına, sağ taraf $y'$ noktasına bağlı değildir. Solda $y'$ üzerinden supremum, sağda $x'$ üzerinden infimum alın.
:::

::: lean prop:ldual-minimax-inequality
:::

## Eyer noktaları

İki değere de ulaşıldığı durumda minimaks eşitsizliğinde eşitlik, iki tarafın da yerinden oynamak istemediği bir nokta çifti demektir.

::: definition def:ldual-saddle-point (Lagrange fonksiyonunun eyer noktası)
$x^* \in D$ ve $\lambda^* \ge 0$ olmak üzere şu koşulu sağlayan bir $(x^*, \lambda^*, \nu^*)$ üçlüsüne **Lagrange fonksiyonunun eyer noktası** (saddle point of the Lagrange function) denir:
$$ \mathcal{L}(x^*, \lambda, \nu) \le \mathcal{L}(x^*, \lambda^*, \nu^*) \le \mathcal{L}(x, \lambda^*, \nu^*) \quad \text{şu değerlerin her biri için: } x \in D , \ \lambda \ge 0 , \ \nu . $$ {#eq:ldual-saddle}
:::

::: lean def:ldual-saddle-point
:::

$x^*$ noktası $\mathcal{L}(\cdot, \lambda^*, \nu^*)$ fonksiyonunu minimize eder, $(\lambda^*, \nu^*)$ fiyatları ise $\mathcal{L}(x^*, \cdot, \cdot)$ fonksiyonunu maksimize eder. N2'deki bir [[saddle-point|eyer noktası]] da aynı biçimdedir, bazı yönlerde bir minimum, bazılarında bir maksimum; ama orada pürüzsüz bir fonksiyonun bir kritik noktasıydı. Burada iki değişken kümesinin rolleri sabittir ve türev gerekmez.

::: theorem thm:ldual-saddle (Eyer noktaları ve sıfır boşluk)
Bir $(x^*, \lambda^*, \nu^*)$ üçlüsü, ancak ve ancak $x^*$ primal optimal, $(\lambda^*, \nu^*)$ dual optimal ve $p^* = d^*$ ise Lagrange fonksiyonunun bir eyer noktasıdır.
:::

::: proof
$(x^*, \lambda^*, \nu^*)$ bir eyer noktası olsun. @eq:ldual-saddle içindeki birinci eşitsizlik gereğince $\mathcal{L}(x^*, \cdot, \cdot)$ fonksiyonunun fiyatlar üzerindeki supremumu, sonlu $\mathcal{L}(x^*, \lambda^*, \nu^*)$ sayısıdır. @prop:ldual-sup-lagrange gereğince $x^*$ olurludur ve bu sayı $f(x^*)$'tır. İkinci eşitsizlik gereğince $q(\lambda^*, \nu^*) = \mathcal{L}(x^*, \lambda^*, \nu^*)$'dir. Böylece $q(\lambda^*, \nu^*) = f(x^*)$ olur ve @cor:ldual-certificate üç iddiayı verir. Karşıt yön @exr:ldual-saddle-proof alıştırmasıdır.
:::

::: lean thm:ldual-saddle
:::

@fig:ldual-saddle içindeki resim, @eq:ldual-running ile verilen ve bölüm boyunca izlenen örneğin eyer noktasını düzey eğrilerinin bir kesişimi olarak gösterir. $(x^*, \lambda^*) = (2, 2)$ noktası N2 anlamında da bir eyer noktasıdır: $\mathcal{L}$ fonksiyonunun, yerel ekstremum olmayan bir kritik noktasıdır. Ama $\lambda$ üzerindeki maksimum kesin değildir. Kısıt aktiftir, yani $g(2) = 0$'dır ve $x = 2$ doğrusu üzerinde $\mathcal{L}(2, \lambda) = 5 + \lambda g(2) = 5$ fonksiyonu sabittir.

::: figure fig:ldual-saddle {fig=c4-ldual-saddle width=0.75}
$\mathcal{L}(x, \lambda) = x^2 + 1 + \lambda (x - 2)(x - 4)$ fonksiyonunun $3, 4, 5, 6$ ve $7$ düzeyleri için düzey eğrileri. $\mathcal{L} = 5$ düzey eğrisi (vurgulu), $x = 2$ doğrusu ile $\lambda = (x + 2)/(4 - x)$ eğrisinden oluşur ve ikisi $(2, 2)$ eyer noktasında kesişir. $\lambda = 2$ doğrusu boyunca $3(x - 2)^2 + 5$ fonksiyonu minimumunu $x = 2$ noktasında alır.
:::

## Oyunlar

Minimaks eşitsizliği önce oyunlar hakkında bir ifadeydi. İki oyuncu aynı anda seçim yapar. Satır oyuncusu $m \times n$ boyutlu $A$ matrisinin bir $i$ satırını, sütun oyuncusu bir $j$ sütununu seçer ve sütun oyuncusu satır oyuncusuna $A_{ij}$ öder. Satır oyuncusu ödemenin büyük, sütun oyuncusu küçük olmasını ister. Bir karma strateji bir olasılık vektörüdür: satır oyuncusu için $y \in \Delta_m$, sütun oyuncusu için $x \in \Delta_n$; beklenen ödeme $\langle y, Ax \rangle$'dir.

Satır oyuncusu önce $y$'yi açıklarsa sütun oyuncusu en iyi $x$ ile karşılık verir ve satır oyuncusu $\max_y \min_x \langle y, Ax \rangle$ değerini garanti edebilir. Sütun oyuncusu önce açıklarsa ödeme $\min_x \max_y \langle y, Ax \rangle$ olur. @prop:ldual-minimax-inequality gereğince birinci sayı en çok ikinci sayı kadardır.

::: theorem thm:ldual-von-neumann (von Neumann minimaks teoremi)
Her gerçek $m \times n$ boyutlu $A$ matrisi için şu sağlanır:
$$ \max_{y \in \Delta_m} \min_{x \in \Delta_n} \langle y, Ax \rangle = \min_{x \in \Delta_n} \max_{y \in \Delta_m} \langle y, Ax \rangle . $$
:::

::: lean thm:ldual-von-neumann
:::

Simpleksler kompakt ve fonksiyonlar sürekli olduğundan maksimumlar ve minimumlar vardır. J. von Neumann teoremi 1928'de ispatladı [@vonneumann1928a]. Bölüm 5 teoremi iki doğrusal programın dualitesi olarak yeniden ispatlar; @exr:ldual-von-neumann alıştırmasında ise teorem bir ayıran hiperdüzlemle ispatlanır. Ortak değere oyunun değeri denir. Her oyuncunun bu değeri güvence altına alan bir stratejisi vardır ve hiçbir açıklama rakibe yardım edemez.

*Yazı tura eşleştirme.* Her oyuncu bir madenî para gösterir. İki para eşleşirse sütun oyuncusu $1$ öder, eşleşmezse satır oyuncusu $1$ öder. Yani $A$ matrisinin satırları $(1, -1)$ ve $(-1, 1)$'dir. Saf stratejilerde $\max_i \min_j A_{ij} = -1$ ve $\min_j \max_i A_{ij} = 1$ olur, aradaki fark $2$'dir: önce açıklayan oyuncu kaybeder. Karma stratejilerde satır oyuncusu turayı $s$, sütun oyuncusu $r$ olasılığıyla göstersin. Beklenen ödeme şudur:
$$ F(s, r) = sr + (1 - s)(1 - r) - s(1 - r) - (1 - s) r = (2s - 1)(2r - 1) . $$
Sabit bir $s$ için sütun oyuncusu bunu $-\lvert 2s - 1 \rvert$ yapabilir. Bu yüzden satır oyuncusu en çok $0$'ı güvence altına alabilir ve bunu $s = \frac12$ ile sağlar. Aynı biçimde sütun oyuncusu $r = \frac12$ ile $0$'ı güvence altına alır. Değer $0$'dır ve $(\frac12, \frac12)$, @fig:ldual-pennies içindeki resimde gösterilen $F$ fonksiyonunun bir eyer noktasıdır.

::: figure fig:ldual-pennies {fig=c4-ldual-pennies width=0.6}
Yazı tura eşleştirmenin $[0, 1]^2$ karesi üzerindeki beklenen ödemesi $F(s, r) = (2s - 1)(2r - 1)$. Satır oyuncusunun kazandığı iki renkli karede ödeme pozitiftir. $F = \pm \frac14$ ve $F = \pm \frac12$ düzey eğrileri hiperbollerdir. $F = 0$ düzey eğrisi ise $(\frac12, \frac12)$ eyer noktasında kesişen iki doğrudur.
:::

::: check chk:ldual-saddle
$\mathbb{R} \times \mathbb{R}$ üzerinde $F(x, y) = \sin(x + y)$ olsun. Minimaks eşitsizliğinin iki tarafını da hesaplayın.
:::
