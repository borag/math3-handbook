---
title: Çözümler
source: content/G5-algebraic-topology/01-homotopy/solutions.md
source_hash: "2910c6db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:htpy-examples
1. $H(x, t) = (1 - t) x^2$. Süreklidir, $H_0(x) = x^2$ ve $H_1(x) = 0$.
2. Simitte dört köşenin dördü de aynı noktadır, bu yüzden $(1, 0)$, $(0, 1)$ ve $(1, 1)$ noktaları $(0, 0)$ noktasına yapıştırılır. Projektif düzlemde köşeler iki sınıf oluşturur: $(0, 0)$ noktası $(1, 1)$ noktasına, $(1, 0)$ noktası da $(0, 1)$ noktasına yapıştırılır.
3. Hayır. $q^{-1}(q(0))$ kümesi $\{ 0, 1 \}$ kümesidir, ama $J(0, t) = 0$, $J(1, t) = 1 - t$ ve $0 < t < 1$ için $q(1 - t) \ne q(0)$ olur. Bu yüzden $q \circ J$, $q^{-1}(y) \times \{ t \}$ kümeleri üzerinde sabit değildir.
:::

::: answer chk:htpy-classes
1. $z$'den $-z$'ye giden doğru parçası $0$'dan geçer: $t = 1/2$ anında doğru homotopisi $\tfrac12 z - \tfrac12 z = 0$ verir ve bu nokta $S^1$ içinde değildir.
2. Bir noktadan giden bir dönüşüm bir noktadır ve bu tür dönüşümlerin bir homotopisi bir yoldur. Yani $[\{ * \}, Y]$, $Y$'nin yol bileşenlerinin kümesidir. Bu kümenin $S^0$ için $2$, $S^1 \vee S^1$ için $1$ elemanı vardır.
3. $F$'nin $S^1$'e kısıtlaması $1$ sabit dönüşümüdür ve $F((1 - t) x)$ homotopisi $F(0) = 0$ sabit dönüşümünde biter.
:::

::: answer chk:htpy-equivalence
1. @prop:htpy-composition gereğince bir $f \colon X \to Y$ homotopi denkliği, $[x] \mapsto [f(x)]$ ile verilen bir $[\{ * \}, X] \to [\{ * \}, Y]$ bire bir örten dönüşümü verir. $[\{ * \}, \{ 1 \}]$ kümesinin $1$ elemanı, $[\{ * \}, \mathbb{R} \setminus \{ 0 \}]$ kümesinin ise her yarım doğru için bir tane olmak üzere $2$ elemanı vardır.
2. 1 rakamı büzülebilirdir. 0, 6 ve 9 rakamları çemberin homotopi tipine sahiptir. 8 rakamı sekiz şeklinin homotopi tipine sahiptir.
3. @prop:htpy-punctured-space önermesindeki $H(x, t) = (1 - t) x + t x / |x|$ radyal homotopisi dairesel halkayı kendi içinde tutar, çünkü $|H(x, t)| = (1 - t)|x| + t$ değeri $1$ ile $|x|$ arasındadır. Yani bu homotopi birim çember üzerine bir deformasyon retraksiyonudur ve @lem:htpy-deformation-equivalence lemması uygulanır.
:::

::: answer chk:htpy-retraction
1. Hayır: $[0, 1]$ bağlantılıdır ve bağlantılı bir uzayın bir dönüşüm altındaki görüntüsü bağlantılıdır, ama $\{ 0, 1 \}$ bağlantılı değildir. $\mathbb{R} \setminus \{ \tfrac12 \}$ için evet: $x < \tfrac12$ için $r(x) = 0$, $x > \tfrac12$ için $r(x) = 1$ olsun. İki yarım doğru da açık olduğundan $r$ süreklidir.
2. $H((z, s), t) = (z, (1 - t) s)$.
3. Yatay çubuk üzerinde $H((x, 1), t) = ((1 - t) x, 1)$ olsun ve $H$ gövdenin her noktasını sabit tutsun. İki formül, çubuğun gövdeyle buluştuğu $(0, 1)$ noktasında uyuşur, bu yüzden yapıştırma lemması gereğince $H$ süreklidir. $H$ birim dönüşümden başlar, gövdede biter ve gövdeyi sabit tutar.
:::

::: answer chk:htpy-cylinder
1. $M_{\mathrm{id}}$, $X \times I$ ile homeomorftur (@exr:htpy-cone-cylinder). $0$ noktasının $I$ içine içerme dönüşümü için dönüşüm silindiri, $(0, 1)$ ucu $I$'nın $0$ noktasına yapıştırılmış $\{ 0 \} \times I$ doğru parçasıdır. Bu, bir uçta birleşen iki doğru parçasıdır, yani yine kapalı bir doğru parçasıdır.
2. $z^2 = 1$ olan $(z, 1)$ noktaları, yani $(1, 1)$ ve $(-1, 1)$.
3. $S(I)$, kapalı $D^2$ diskine homeomorftur: $I$ üzerindeki koni bir üçgendir ve bir ayrıt boyunca yapıştırılan iki üçgen bir kare oluşturur.
:::

::: answer chk:htpy-extension
1. $n = 1$ için, $(0, 1)$ noktasında $|x| = 0 \le \tfrac12$ olur, yani $r = (0, 0)$. $(\tfrac12, 1)$ noktasında $|x| = \tfrac12 = 1 - \tfrac12$ olur ve iki formül de $(1, 0)$ verir. $(1, \tfrac12)$ noktasında $|x| = 1 \ge \tfrac34$ olur, yani $r = (1, 2 - \tfrac32) = (1, \tfrac12)$, bu da sabit bir noktadır.
2. $5$ köşeli tam çizgede $E = 10$ olur, yani $10 - 5 + 1 = 6$ çember elde edilir. $n$ köşeli bir döngüde $E = n$ olur, yani $1$ çember elde edilir.
3. $S^1/A$ bölüm uzayı yine bir çemberdir. $S^1$'i, köşeleri $A$'nın uçları, ayrıtları $A$ ve öbür yay olan bir çizge yapın. O zaman $A$ bütün köşeleri içeren bir alt çizgedir, yani @lem:htpy-graph-hep gereğince $(S^1, A)$ çifti bu özelliğe sahiptir ve $A$ büzülebilirdir. @thm:htpy-collapse gereğince $S^1 \to S^1/A$ bölüm dönüşümü bir homotopi denkliğidir.
:::

::: answer chk:htpy-finite
1. Açık kümeler aşağı kümelerdir: $\varnothing$, $\{ a \}$, $\{ b \}$, $\{ a, b \}$, $\{ a, b, c \}$, $\{ a, b, d \}$ ve $S$.
2. Evet. $m$ en büyük eleman ise $\mathrm{id} \le c_m$ olur, burada $c_m$, $m$ noktasındaki sabit dönüşümdür. Yani @lem:htpy-finite-order-homotopy gereğince $\mathrm{id} \simeq c_m$ olur ve uzay boş değildir.
3. $01$, $02$ ve $12$ ayrıtları. Her birinin üstündeki tek nokta $012$ olduğundan her biri bir yukarı vuruş noktasıdır. Bir köşe iki ayrıtın ve $012$'nin altındadır ve bu iki ayrıtın en küçük elemanı yoktur. $012$ noktası, en büyük elemanı olmayan altı noktanın üstündedir.
:::

## Alıştırmalar

::: solution exr:htpy-letters-word
T, L, G ve Y harfleri büzülebilirdir. O harfi (üç kez) ve P harfi çemberin homotopi tipine sahiptir. Yani sözcüğün harfleri iki sınıfa ayrılır: $\{ T, L, G, Y \}$ ve $\{ O, P \}$. O ve P harfleri aynı homotopi tipine sahiptir ama homeomorf değildir. O'dan herhangi bir nokta çıkarılırsa bağlantılı bir uzay kalır. P'den kuyruğun döngüyle buluştuğu nokta çıkarılırsa iki parça kalır: döngünün açık yayı ve kuyruk. Bir homeomorfizma bu özelliği korur, bu yüzden O ve P homeomorf değildir. Aynı şekilde T ve L homeomorf değildir: T'nin bir noktası onu üç parçaya ayırır, L'nin ise hiçbir noktası bunu yapmaz.
:::

::: solution exr:htpy-rn-contract
$H(x, t) = (1 - t) x + t c$ olsun. $H$'nin her koordinatı, $x$'in koordinatlarının ve $t$'nin bir polinomudur, bu yüzden $H$ süreklidir. O zaman $H_0 = \mathrm{id}$ olur, $H_1$ $c$ sabit dönüşümüdür ve $H(c, t) = (1 - t) c + t c = c$ olur.
:::

::: solution exr:htpy-retract-closed
$r \colon X \to A$ bir retraksiyon ve $i \colon A \to X$ içerme dönüşümü olsun. $x \in A$ ise $r(x) = x$ olur. $r(x) = x$ ise $r(x) \in A$ olduğundan $x \in A$ olur. Yani $A = \{ x : r(x) = x \}$. $x \notin A$ olsun. O zaman $r(x) \ne x$ olur ve $X$ Hausdorff olduğundan, $U \ni x$ ve $V \ni r(x)$ olan ayrık $U$ ve $V$ açık kümeleri vardır. $W = U \cap (i r)^{-1}(V)$ kümesi açıktır ve $x$'i içerir. $y \in W$ için $y \in U$ ve $r(y) \in V$ olur, bu yüzden $r(y) \ne y$ ve $y \notin A$ olur. Yani $A$'nın tümleyeni açıktır.

Hausdorff olmayan bir uzay için, açık kümeleri $\varnothing$, $\{ a \}$ ve $\{ a, b \}$ olan iki noktalı $a < b$ uzayını alın. $a$ noktasındaki sabit dönüşüm süreklidir, yani $\{ a \}$ üzerine bir retraksiyondur. Ama $\{ b \}$ açık olmadığından $\{ a \}$ kapalı değildir.
:::

::: solution exr:htpy-mobius-minus-core
$[0, 1] \times [-1, 1]$ karesinde $M \setminus C$ kümesi $U = \{ (s, y) : y \ne 0 \}$ kümesinden gelir. $U$ açıktır ve sınıfların birleşimidir, bu yüzden @ex:htpy-punctured-torus örneğindeki gibi, bölüm dönüşümünün $U$'ya kısıtlaması $M \setminus C$ üzerine bir bölüm dönüşümüdür. $U$ üzerinde şu homotopiyi alın:
$$ J((s, y), t) = \Big(s, \frac{y}{|y|} \big((1 - t) |y| + t\big)\Big) . $$
$J$ her noktayı kendi dikey doğru parçası boyunca $y = 1$ ya da $y = -1$ doğrusuna taşır ve $|y| = 1$ olan noktaları sabit tutar. İkinci koordinat $y$'nin tek fonksiyonudur, bu yüzden $J((0, y), t)$ noktası $J((1, -y), t)$ noktasına yapıştırılmıştır. @cor:htpy-quotient-homotopy gereğince $J$, $M \setminus C$'nin, $y = \pm 1$ iki kenarının görüntüsü olan $E$ üzerine bir deformasyon retraksiyonunu verir.

Yapıştırma $(0, 1)$ noktasını $(1, -1)$ noktasına, $(0, -1)$ noktasını da $(1, 1)$ noktasına bağlar, bu yüzden iki kenar tek bir çember oluşturur. $w(u) = (\cos 2 \pi u, \sin 2 \pi u)$ olmak üzere $(s, 1)$ noktasını $w(s/2)$ noktasına, $(s, -1)$ noktasını $w((s + 1)/2)$ noktasına gönderin. Bu dönüşüm yapıştırmaya uyar, bu yüzden @thm:spq-quotient-universal ve yukarıdaki argümanın kapalı kümeler için olan biçimi gereğince sürekli bir $E \to S^1$ bire bir örten dönüşümü verir. $E$ kompakttır ve $S^1$ Hausdorff'tur, yani @thm:tcpt-homeomorphism gereğince $E \cong S^1$.
:::

::: solution exr:htpy-lean-contractible
Mathlib'de `RealTopologicalVectorSpace.contractibleSpace` adlı bir `instance` vardır. Bu `instance`, her reel topolojik vektör uzayının büzülebilir olduğunu söyler. İspatı, `Convex.contractibleSpace` sonucunu bütün uzaya uygular. Lean, $\mathbb{R}^n$ için bu örneği kendisi bulur.

```lean
import Mathlib.Analysis.Convex.Contractible
import Mathlib.Analysis.InnerProductSpace.PiL2

example (n : ℕ) : ContractibleSpace (EuclideanSpace ℝ (Fin n)) := by
  infer_instance
```
:::

::: solution exr:htpy-punctured-explicit
Şu homotopiyi alın:
$$ H(x, t) = p + \Bigl( (1 - t) + \frac{t \rho}{|x - p|} \Bigr) (x - p) . $$
Büyük parantez içindeki çarpan pozitiftir, bu yüzden $H(x, t) \ne p$ olur ve $|x - p| > 0$ olduğundan $H$, $(\mathbb{R}^n \setminus \{ p \}) \times I$ üzerinde süreklidir. $H_0 = \mathrm{id}$ olur. $H_1(x) = p + \rho (x - p)/|x - p|$ noktası küre üzerindedir. $|x - p| = \rho$ ise çarpan $(1 - t) + t = 1$ olur, yani her $t$ için $H(x, t) = x$.
:::

::: solution exr:htpy-into-contractible
$G$, $\mathrm{id}_Y$'den $y_0$ noktasındaki sabit dönüşüme bir homotopi olsun. O zaman $G(f(x), t)$, $f$'den $y_0$ noktasındaki sabit dönüşüme bir homotopidir, yani $f$ sıfıra homotoptur. İki $f, g \colon X \to Y$ dönüşümünün ikisi de aynı sabit dönüşüme homotoptur, bu yüzden @thm:htpy-equivalence-relation gereğince $f \simeq g$ olur. Evet, büzülebilir bir $X$ uzayından giden her $f$ dönüşümü sıfıra homotoptur. $G$, $\mathrm{id}_X$'ten $x_0$ noktasındaki sabit dönüşüme bir homotopi ise $f(G(x, t))$, $f$'den $f(x_0)$ noktasındaki sabit dönüşüme bir homotopidir.
:::

::: solution exr:htpy-contractible-id
$f \colon X \to \{ * \}$ ve $g \colon \{ * \} \to X$ ile $X \simeq \{ * \}$ olsun. O zaman $X$, $g(*)$ noktasını içerir ve $\mathrm{id}_X \simeq g f$ olur, $g f$ de $g(*)$ noktasındaki sabit dönüşümdür. Tersine, $X$ boş olmasın ve $\mathrm{id}_X$, bir $x_0$ noktasındaki $c$ sabit dönüşümüne homotop olsun. $f$ noktaya giden dönüşüm ve $g(*) = x_0$ olsun. O zaman $f g = \mathrm{id}$ ve $g f = c \simeq \mathrm{id}_X$ olur.

$H$, $\mathrm{id}_X$'ten $x_0$ noktasındaki sabit dönüşüme bir homotopi olsun. Her $x$ için $t \mapsto H(x, t)$ yolu $x$'ten $x_0$'a gider. Yani $X$ yol bağlantılıdır.
:::

::: solution exr:htpy-solid-torus
$H((z, w), t) = (z, (1 - t) w)$ homotopisi $S^1 \times D^2$ içinde kalır, her $(z, 0)$ noktasını sabit tutar ve $(z, 0)$ noktasında biter. Yani $S^1 \times \{ 0 \}$ üzerine bir deformasyon retraksiyonudur.

$\Phi((\cos \theta, \sin \theta), (u, v)) = ((2 + u) \cos \theta, (2 + u) \sin \theta, v)$ olsun. $\Phi$ süreklidir ve $T$ dolu simidinin içine gönderir, çünkü görüntü noktasının $z$ eksenine uzaklığı $2 + u$ olur ve $(2 + u - 2)^2 + v^2 \le 1$ sağlanır. Tersi, $r = \sqrt{x^2 + y^2} \ge 1$ olmak üzere bir $(x, y, z) \in T$ noktasını $((x, y)/r, (r - 2, z))$ noktasına gönderir ve süreklidir. Yani $\Phi$ bir homeomorfizmadır.
:::

::: solution exr:htpy-projective-minus-point
$q \colon D^2 \to \mathbb{R}P^2$ bölüm dönüşümü ve $U = D^2 \setminus \{ 0 \}$ olsun. $U$ kümesi $D^2$ içinde açıktır ve sınıfların birleşimidir, bu yüzden @ex:htpy-punctured-torus örneğindeki gibi, $q$'nun $U$'ya kısıtlaması, $\mathbb{R}P^2$'den $0$'ın sınıfı çıkarılınca kalan uzay üzerine bir bölüm dönüşümüdür. $U$ üzerindeki $J(x, t) = (1 - t) x + t x / |x|$ homotopisi $S^1$'in her noktasını sabit tutar, bu yüzden $q \circ J$ her $\{ x, -x \}$ sınıfı üzerinde sabittir. @cor:htpy-quotient-homotopy gereğince bu, $q(U)$ üzerinde bir homotopi verir ve bu homotopi $q(S^1)$ üzerine bir deformasyon retraksiyonudur.

$q(S^1)$ görüntüsü, $z$ ile $-z$ noktaları yapıştırılmış $S^1$ çemberidir. $S^1$ çemberi $D^2$ içinde kapalıdır ve sınıfların birleşimidir, bu yüzden aynı şekilde $q$'nun $S^1$'e kısıtlaması $q(S^1)$ üzerine bir bölüm dönüşümüdür. $S^1$'den kendisine giden $z \mapsto z^2$ dönüşümü örtendir ve iki noktada ancak ve ancak bu noktalar böyle bir çift ise aynı değeri alır. @thm:spq-quotient-universal gereğince bu dönüşüm, $q(S^1)$'den $S^1$ üzerine sürekli bir bire bir örten dönüşüm verir. $q(S^1)$ kompakttır ve $S^1$ Hausdorff'tur, yani bu bir homeomorfizmadır (@thm:tcpt-homeomorphism).
:::

::: solution exr:htpy-cone-cylinder
$f$, $X$'i $*$ noktasına gönderen dönüşüm olsun. $M_f$ uzayı, her $(x, 1)$ noktası $*$ noktasına yapıştırılmış $X \times I$ ve $*$ uzayıdır. $X \times I \to M_f$ bölüm dönüşümü $X \times \{ 1 \}$ üzerinde sabittir, bu yüzden @thm:spq-quotient-universal gereğince bir $\alpha \colon C X \to M_f$ dönüşümü verir. Öbür yönde, $X \times I \to C X$ bölüm dönüşümü ve $* \mapsto$ tepe noktası dönüşümü yapıştırmaya uyar, bu yüzden bir $\beta \colon M_f \to C X$ dönüşümü verirler. $\alpha \beta$ ve $\beta \alpha$ dönüşümlerinin ikisi de $X \times I$ noktalarının ve $*$ noktasının sınıfları üzerinde birim dönüşümdür, yani $\alpha$ bir homeomorfizmadır.

$\mathrm{id}_X$ için $M_{\mathrm{id}}$ uzayı, her $(x, 1)$ noktası $x$ noktasına yapıştırılmış $X \times I$ ve $X$ uzayıdır. $X \times I \to M_{\mathrm{id}}$ dönüşümü süreklidir. Ayrık birleşimden $X \times I$'ya giden, $X \times I$ üzerinde birim dönüşüm olan ve $x \in X$ noktasını $(x, 1)$ noktasına gönderen dönüşüm yapıştırmaya uyar, bu yüzden bir $M_{\mathrm{id}} \to X \times I$ dönüşümü verir. Bu iki dönüşüm birbirinin tersidir.
:::

::: solution exr:htpy-core-compute
Test dosyasındaki `ExampleCore` fonksiyonu, yüz uzaylarının ve çekirdeklerinin nokta sayılarını veren şu tabloyu yazdırır.

| Kompleks | Nokta sayısı | Çekirdek |
|---|---|---|
| bir nokta | 1 | 1 |
| bir ayrıt | 3 | 1 |
| 3 köşeli bir yol | 5 | 1 |
| bir üçgenin sınırı | 6 | 6 |
| üçgen | 7 | 1 |
| bir karenin sınırı | 8 | 8 |
| bir ayrıtı ortak iki üçgen | 11 | 1 |
| bir köşesi ortak iki üçgen sınırı | 11 | 11 |
| teta çizgesi, bölünmüş | 11 | 11 |
| bir dörtyüzlünün sınırı | 14 | 14 |

Çekirdeği tek nokta olan kompleksler nokta, ayrıt, yol, üçgen ve bir ayrıtı ortak iki üçgendir. Bu kompleksler büzülebilirdir: ilk üçü ağaçtır (@lem:htpy-tree), son ikisi de düzlemde dışbükey kümeler olarak çizilebilir. Öbür komplekslerin homotopi tipleri $S^1$, $S^1 \vee S^1$ ve $S^2$'dir (çizgeler için @prop:htpy-graph-wedge) ve yüz uzayları kendi çekirdekleridir, bu yüzden @cor:htpy-core-unique gereğince bu yüz uzayları büzülebilir değildir. McCord'un teoremi (@exr:htpy-mccord) iki cevabın neden uyuştuğunu açıklar.
:::

::: solution exr:htpy-mapping-cylinder-proof
$\pi \colon (X \times I) \sqcup Y \to M_f$ bölüm dönüşümü olsun. $((X \times I) \sqcup Y) \times I$ üzerinde $J$ dönüşümünü $J((x, s), t) = \pi(x, (1 - t) s + t)$ ve $J(y, t) = \pi(y)$ ile tanımlayın. $J$, iki parçanın her birinde süreklidir. Yapıştırılmış bir noktada $J((x, 1), t) = \pi(x, 1) = \pi(f(x)) = J(f(x), t)$ olur. Yani $J$, her $(\pi \times \mathrm{id})^{-1}(z, t)$ kümesi üzerinde sabittir. @lem:htpy-quotient-product gereğince $\pi \times \mathrm{id}$ bir bölüm dönüşümüdür, bu yüzden @thm:spq-quotient-universal gereğince $J$, $M_f \times I$ üzerinde sürekli bir $H$ dönüşümü verir ve $H$ teoremdeki formülle verilen dönüşümdür.

O zaman $H_0 = \mathrm{id}$ olur. Ayrıca $H_1([x, s]) = [x, 1] = f(x)$ olur, yani $H_1$, $M_f$ uzayını $Y$ içine gönderir. Son olarak her $y \in Y$ ve her $t$ için $H(y, t) = y$ olur. Yani $H$, $Y$ üzerine bir deformasyon retraksiyonudur ve @lem:htpy-deformation-equivalence gereğince $M_f \simeq Y$.
:::

::: solution exr:htpy-disc-hep-proof
$(0, 2)$ ve $(x, t)$ noktalarından geçen doğru, $(\lambda x, 2 - \lambda (2 - t))$ noktalarının kümesidir. Bu doğru, son koordinatın $0$ olduğu tabanı $\lambda = 2/(2 - t)$ için $(2x/(2 - t), 0)$ noktasında keser. Bu nokta ancak ve ancak $|x| \le 1 - t/2$ ise $D^n$ içindedir. $x \ne 0$ için doğru, $|\lambda x| = 1$ olan yan yüzü $\lambda = 1/|x|$ için $(x/|x|, 2 - (2 - t)/|x|)$ noktasında keser. İki formül bunlardır.

$|x| = 1 - t/2 = (2 - t)/2$ olduğunda birinci formül $(x/|x|, 0)$ verir, ikinci formül de $(x/|x|, 2 - 2) = (x/|x|, 0)$ verir. Yani iki formül uyuşur. İki durumun kümeleri kapalıdır ve ikinci kümede $|x| \ge 1 - t/2 \ge \tfrac12$ olduğundan oradaki formül süreklidir. @thm:tmap-pasting gereğince $r$ süreklidir.

Birinci durumda $r(x, t)$ noktası $D^n \times \{ 0 \}$ içindedir. İkinci durumda $|x| \le 1$ olduğundan $(2 - t)/|x| \ge 2 - t \ge 1$ olur, $|x| \ge (2 - t)/2$ olduğundan da $(2 - t)/|x| \le 2$ olur. Yani son koordinat $[0, 1]$ içindedir ve $r(x, t) \in S^{n-1} \times I$. $|x| \le 1$ olan bir $(x, 0)$ noktası birinci durumdadır ve $r(x, 0) = (x, 0)$ olur. $|x| = 1$ olan bir $(x, t)$ noktası ikinci durumdadır ve $r(x, t) = (x, 2 - (2 - t)) = (x, t)$ olur. Yani $r$ bir retraksiyondur.
:::

::: solution exr:htpy-comb
$x_0 \in [0, 1]$ olsun. @sec:htpy-retraction kısmında $P$'yi büzen homotopinin ikinci yarısını, $t \ge \tfrac12$ için $H((x, y), t) = ((2 - 2t) x + (2t - 1) x_0, 0)$ ile değiştirin. Bu yarı, tabanı kendi içinde $(x_0, 0)$ noktasına taşır. İki yarı $t = \tfrac12$ anında uyuşur, bu yüzden yapıştırma lemması gereğince $H$ süreklidir. $H$ birim dönüşümden $(x_0, 0)$ noktasındaki sabit dönüşüme gider ve iki yarı da $(x_0, 0)$ noktasını sabit tutar.

Şimdi $0 < y_0 \le 1$ ve $c = (0, y_0)$ olsun ve $H$, $P$'nin $c$ üzerine bir deformasyon retraksiyonu olsun. $U$, $P$'nin $y > y_0/2$ olan noktalarının kümesi olsun. $U$, $P$ içinde açıktır ve $c$'yi içerir. $H^{-1}(U)$ kümesi açıktır ve $\{ c \} \times I$ kümesini içerir, bu yüzden @thm:tcpt-tube gereğince $c$'yi içeren bir $W$ açık kümesi için $W \times I$ kümesini içerir. Büyük $n$ için $q = (1/n, y_0)$ noktası $W$ içindedir ve $t \mapsto H(q, t)$ yolu $U$ içinde kalarak $q$'dan $c$'ye gider. Ama $U$, $\{ 1/m \} \times (y_0/2, 1]$ ve $\{ 0 \} \times (y_0/2, 1]$ doğru parçalarının birleşimidir ve $x = 1/n$ olan doğru parçası $U$ içinde hem açık hem kapalıdır. $U$ içinde bu doğru parçasında başlayan bir yol onun içinde kalır, bu yüzden $c$'ye ulaşamaz. Bu bir çelişkidir.
:::

::: solution exr:htpy-triangle-boundary-core
Noktalar $0$, $1$, $2$ köşeleri ve $01$, $02$, $12$ ayrıtlarıdır. Bir köşe, bir ayrıtın ucu olduğunda o ayrıtın altındadır. Hasse diyagramı, köşeler altta ve ayrıtlar üstte olmak üzere $0$, $01$, $1$, $12$, $2$, $02$ noktalarından geçip yeniden $0$'a dönen altı ayrıtlı bir döngüdür. Her köşe iki ayrıtın altındadır ve bu ayrıtların en küçük elemanı yoktur. Her ayrıt da iki köşenin üstündedir ve bu köşelerin en büyük elemanı yoktur. Yani vuruş noktası yoktur ve $X$, $6$ noktalı bir minimal sonlu uzaydır. Dolayısıyla çekirdeğin tanımı gereğince $X$ kendi çekirdeğidir. Bir homeomorfizma bire bir örten olduğundan $X$, dört noktalı çembere homeomorf değildir ve @thm:htpy-stong gereğince iki uzayın homotopi tipleri farklıdır. $4$ köşesi ve $4$ ayrıtı olan karenin sınırının yüz uzayı da aynı şekilde $8$ noktalı bir döngüdür ve vuruş noktası yoktur.
:::

::: solution exr:htpy-stong
$X$, en az iki noktası olan bağlantılı bir minimal sonlu uzay ve $x$ minimal bir nokta olsun. $\hat{F}_x$ boş olsaydı $\{ x \} = U_x$ açık olurdu, tümleyeni de bir aşağı küme, yani o da açık olurdu. $X$ bağlantılı olduğundan bu olamaz. Yani $\hat{F}_x$ boş değildir ve $x$ bir vuruş noktası olmadığından $\hat{F}_x$'in en küçük elemanı yoktur. Tek bir minimal elemanı olan sonlu bir kısmi sıralı kümede bu eleman en küçük elemandır, bu yüzden $\hat{F}_x$'in karşılaştırılamayan iki minimal elemanı $c \ne d$ vardır. $x$, $\hat{U}_c$ içinde maksimaldir: $x < z < c$ olan bir $z$ noktası $\hat{F}_x$ içinde $c$'nin altında olurdu. $c$ bir vuruş noktası olmadığından $\hat{U}_c$'nin $x$'ten farklı ikinci bir maksimal elemanı $b$ vardır. $b < c$ olduğundan ve $d$, $c$ ile karşılaştırılamadığından $b \ne d$ olur. Yani $x$, $b$, $c$ ve $d$ birbirinden farklı dört noktadır.

$X = \{ x, b, c, d \}$ olsun. $x$ ile $b$ karşılaştırılamaz, çünkü ikisi de $\hat{U}_c$ içinde maksimaldir. $\hat{U}_d$ kümesi $x$'i içerir ve en büyük elemanı yoktur, bu yüzden başka bir nokta da içerir. $c$, $d$ ile karşılaştırılamadığından bu nokta $b$'dir. Yani sıralama $x, b < c, d$ biçimindedir, başka bağıntı yoktur ve $X$ dört noktalı çemberdir.
:::

::: solution exr:htpy-mccord
$S$'nin açık kümeleri @chk:htpy-finite cevabında listelenmiştir ve $U_v$ kümeleri $\{ a \}$, $\{ b \}$, $\{ a, b, c \}$ ve $\{ a, b, d \}$ kümeleridir. $\mu^{-1}(\{ a \})$ ters görüntüsü, $a$ noktası ile $ac$ ve $ad$ ayrıtlarının içlerinden oluşur, yani $a$ etrafında açık bir yaydır. Aynı şekilde $\mu^{-1}(\{ b \})$, $b$ etrafında açık bir yaydır. $\{ a, b, c \}$ kümesinin ters görüntüsü $Q \setminus \{ d \}$, $\{ a, b, d \}$ kümesinin ters görüntüsü de $Q \setminus \{ c \}$ kümesidir. $S$'nin her açık kümesi $U_v$ kümelerinin bir birleşimidir, bu yüzden ters görüntüsü açıktır ve $\mu$ süreklidir. Açık bir yay açık bir aralığa homeomorftur, bir noktası çıkarılmış bir çember de açık bir aralığa homeomorftur, bu yüzden her $\mu^{-1}(U_v)$ ters görüntüsü büzülebilirdir. Genel durumda McCord, sonlu bir $T_0$ uzayının simpleksleri bu uzayın zincirleri olan *sıralama kompleksini* kullanır ve her noktayı, onu içeren açık simpleksin en küçük köşesine gönderir [@mccord1966].
:::
