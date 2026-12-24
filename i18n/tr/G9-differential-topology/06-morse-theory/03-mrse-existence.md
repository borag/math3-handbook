---
title: Birçok Morse fonksiyonu vardır
source: content/G9-differential-topology/06-morse-theory/03-mrse-existence.md
source_hash: "ed6eedf0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yatan halka bir istisnadır. Bu kısım, küçük bir doğrusal değişikliğin her fonksiyonu bir Morse fonksiyonu yaptığını gösterir. Sonra kritik değerleri birbirinden ayırır ve sınırı olan manifoldları ele alır.

## Doğrusal değişiklikler

::: theorem thm:mrse-existence (Hemen her doğrusal değişiklik bir Morse fonksiyonu verir) {lean="none: Mathlib has no Morse functions"}
$M \subseteq \mathbb{R}^N$ sınırı olmayan, kompakt olan ya da olmayan bir altmanifold ve $f \colon M \to \mathbb{R}$ pürüzsüz olsun. $\mathbf{a} \in \mathbb{R}^N$ için $l_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \cdot \mathbf{x}$ olsun. $f + l_{\mathbf{a}}|_M$ fonksiyonunun bir Morse fonksiyonu olmadığı bütün $\mathbf{a}$'ların kümesi $\mathbb{R}^N$ içinde sıfır ölçülüdür.
:::

::: proof
$n = \dim M$ olsun. $n = 0$ için her fonksiyon bir Morse fonksiyonudur. $n \geq 1$ ve $p \in M$ olsun. $dx_1, \dots, dx_N$ diferansiyelleri $T_pM$'nin dual uzayını gerer, dolayısıyla bunların $n$ tanesi bu uzayın bir tabanıdır. Ters fonksiyon teoremi gereğince $\mathbb{R}^N$'nin bu $n$ koordinatı, $p$'nin bir $U$ komşuluğu üzerinde $M$'nin bir haritasını verir. $M$ ikinci sayılabilir olduğundan, bu tür $U$ kümelerinin sayılabilir çokluktaki bir ailesi $M$'yi örter. Bu yüzden, $f + l_{\mathbf{a}}$'nın $U$ içinde yozlaşmış bir kritik noktasının olduğu bütün $\mathbf{a}$'ların $S$ kümesinin sıfır ölçülü olduğunu göstermek yeter.

Bir permütasyondan sonra $x_1, \dots, x_n$, $U$ üzerindeki harita, $\Omega \subseteq \mathbb{R}^n$ de bunun açık görüntüsü olsun. $U$ üzerinde $f$'yi ve $x_{n+1}, \dots, x_N$'yi $\mathbf{u} = (x_1, \dots, x_n) \in \Omega$ değişkeninin fonksiyonları olarak görürüz. $\mathbf{b} \in \mathbb{R}^n$ ve $\mathbf{c} \in \mathbb{R}^{N-n}$ olmak üzere $\mathbf{a} = (\mathbf{b}, \mathbf{c})$ yazalım. $\mathbf{c}$'yi sabit tutalım ve $g = f + c_1 x_{n+1} + \dots + c_{N-n} x_N$ olsun. O zaman şu geçerlidir:
$$ f + l_{\mathbf{a}} = g(\mathbf{u}) + \mathbf{b} \cdot \mathbf{u} . $$
Bir $\mathbf{u}$ noktası ancak ve ancak $\nabla g(\mathbf{u}) = -\mathbf{b}$ ise kritiktir. Oradaki Hesse matrisi, $\nabla g \colon \Omega \to \mathbb{R}^n$ dönüşümünün türevidir. Dolayısıyla ancak ve ancak $-\mathbf{b}$, $\nabla g$'nin bir kritik değeri ise yozlaşmış bir kritik nokta vardır. Sard teoremi (@thm:msrd-morse-sard) gereğince bu $\mathbf{b}$'lerin kümesi sıfır ölçülüdür.

Demek ki $S$'nin sabit tutulan bir $\mathbf{c}$ için her dilimi sıfır ölçülüdür. $S$ kümesi, $f + l_{\mathbf{a}}$'nın gradyanının ve Hesse matrisinin determinantının sıfır olduğu bütün $(\mathbf{u}, \mathbf{a}) \in \Omega \times \mathbb{R}^N$ ikililerinin kümesinin $\mathbb{R}^N$'ye izdüşüm altındaki görüntüsüdür. Bu küme $\Omega \times \mathbb{R}^N$ içinde kapalıdır, dolayısıyla kompakt kümelerin sayılabilir bir birleşimidir. O hâlde $S$ de böyle bir birleşimdir ve @lem:msrd-slices, $S$'nin sıfır ölçülü olduğunu gösterir. $N = n$ için $\mathbf{c}$ yoktur ve Sard teoremi yeter.
:::

$f = 0$ için teorem, bir noktaya yüksek dediğimiz hemen her yön için yüksekliğin bir Morse fonksiyonu olduğunu söyler. @ex:mrse-torus içindeki halka için yalnızca iki yön başarısız olur: ekseni boyunca olan iki yön.

*$f + l_{\mathbf{a}}$, $f$'ye ne kadar yakındır?* $M$'nin kompakt bir alt kümesi üzerinde $l_{\mathbf{a}}$'nın verilen bir mertebeye kadar bütün türevleri $\mathbf{a}$ ile birlikte $0$'a yaklaşır. Dolayısıyla kompakt bir $M$ üzerinde, Bölüm 2'deki her $d_r$ uzaklığına göre $f$'nin yakınında Morse fonksiyonları vardır. @cor:trnv-generic gereğince, kompakt bir $M$ üzerinde bir Morse fonksiyonuna $C^2$ anlamında yakın olan her fonksiyon da bir Morse fonksiyonudur. Kompakt olmayan bir $M$ üzerinde $l_{\mathbf{a}}$ fonksiyonu sınırsız olabilir ve yaklaşım yalnızca kompakt alt kümeler üzerinde elimizdedir.

::: figure fig:mrse-tilt {fig=g9-mrse-tilt width=0.95}
Simit üzerindeki yüksekliğin seviye eğrileri, @eq:mrse-torus ile verilen $u$ ve $v$ koordinatlarında. (a) Yatan halkanın kritik noktalardan oluşan iki çemberi vardır. (b) $\sin\alpha = 0.15$ ve $r/R = 0.4$ ile bir eğme işleminden sonra, indeksleri gösterildiği gibi olan dört kritik nokta vardır.
:::

::: corollary cor:mrse-proper (Uzaklık kareleri) {lean="none: Mathlib has no Morse functions"}
$M \subseteq \mathbb{R}^N$, kapalı bir alt küme olan, sınırı olmayan bir altmanifold olsun. Hemen her $\mathbf{p} \in \mathbb{R}^N$ için $M$ üzerindeki $L_{\mathbf{p}}(\mathbf{x}) = |\mathbf{x} - \mathbf{p}|^2$ fonksiyonu, değerleri $[0, \infty)$ içinde olan bir has Morse fonksiyonudur. Özel olarak, sınırı olmayan her manifoldun alttan sınırlı bir has Morse fonksiyonu vardır.
:::

::: proof
$\mathbf{a} = -2\mathbf{p}$ olmak üzere $L_{\mathbf{p}} = |\mathbf{x}|^2 + l_{\mathbf{a}}(\mathbf{x}) + |\mathbf{p}|^2$ olur. $f = |\mathbf{x}|^2$ için @thm:mrse-existence gereğince bu, hemen her $\mathbf{p}$ için bir Morse fonksiyonudur. $M$ içindeki $L_{\mathbf{p}} \leq c$ kümesi $\mathbb{R}^N$ içinde kapalı ve sınırlıdır, dolayısıyla kompakttır. @thm:msrd-whitney gereğince sınırı olmayan her manifold böyle bir $M$'ye difeomorftur.
:::

## Farklı kritik değerler

::: lemma lem:mrse-distinct (Kritik değerleri kaydırma) {lean="none: Mathlib has no Morse functions"}
$f$, sonlu sayıda $p_1, \dots, p_k$ kritik noktası olan bir Morse fonksiyonu, $U_i$, $p_i$'nin bir komşuluğu ve $\varepsilon > 0$ olsun. $|f - g| < \varepsilon$ koşulunu sağlayan, aynı kritik noktalara aynı indekslerle sahip olan ve $g(p_1), \dots, g(p_k)$ değerlerinin hepsi birbirinden farklı olan bir $g$ Morse fonksiyonu vardır. Üstelik $U_1 \cup \dots \cup U_k$ dışında $g = f$ olur ve $g - f$ her $p_i$'nin yakınında sabittir.
:::

::: proof
Bir $p = p_i$ kritik noktasındaki değeri değiştirir, ötekileri olduğu gibi bırakırız. $p$'deki bir haritada $p$ etrafında, $\overline{B_2}$ kompakt olacak, $U_i$ içinde kalacak ve başka kritik nokta içermeyecek şekilde $B_1 \subset B_2$ yuvarlarını alalım. $\beta$, değerleri $[0, 1]$ içinde olan, $\overline{B_1}$'in bir komşuluğunda $1$ ve $B_2$'nin kompakt bir alt kümesinin dışında $0$ olan pürüzsüz bir fonksiyon olsun. $\overline{B_2} \setminus B_1$ kompakt kümesi üzerinde $df$'nin haritadaki uzunluğu en az bir $m > 0$ sayısı kadardır ve $d\beta$'nın uzunluğu en çok bir $K$ sayısı kadardır. $|c| < \varepsilon/k$ ve $|c| K < m$ olacak şekilde bir $c$ alalım. $f + c\beta$ fonksiyonunun $\overline{B_2} \setminus B_1$ içinde kritik noktası yoktur. $B_1$ içinde $f$'den bir sabit kadar farklıdır, dolayısıyla orada biricik kritik noktası, aynı Hessiyen ile, $p$'dir. $p$'deki değeri $f(p) + c$'dir ve $c$'yi bu değer sonlu sayıdaki öteki kritik değerlerden farklı olacak şekilde seçebiliriz. Bunu $p_1, \dots, p_k$ için art arda yapalım.
:::

## Sınırı olan manifoldlar

Bölüm 7, sınırı olan bir manifoldu parçalara ayırır. Bunun için sınırın her parçası üzerinde sabit olan bir fonksiyona ihtiyaç duyar.

::: corollary cor:mrse-cobordism (İki sınır arasında bir Morse fonksiyonu) {lean="none: Mathlib has no Morse functions and no collar of a boundary"}
$X$, $\partial X = V \sqcup V'$ olan kompakt bir manifold olsun; burada $V$ ve $V'$, $\partial X$ içinde açık ve kapalıdır ve boş olabilir. $f^{-1}(0) = V$ ve $f^{-1}(1) = V'$ olan, $\partial X$'in bir komşuluğunda kritik noktası olmayan bir $f \colon X \to [0, 1]$ Morse fonksiyonu vardır. Bu fonksiyonun sonlu sayıda kritik noktası vardır ve bunların değerlerinin hepsi birbirinden farklıdır.
:::

::: proof
*Doğru sınır değerlerine sahip bir fonksiyon.* $\kappa \colon \partial X \times [0, 1) \to X$ bir yaka olsun (@thm:tubn-collar). $O = \kappa(V \times [0, 1))$, $O' = \kappa(V' \times [0, 1))$ ve $X \setminus \partial X$ kümeleri açıktır ve $X$'i örter. $(\psi, \psi', \psi_0)$ bu örtüye bağlı bir birimin ayrışımı olsun. $s$ yaka koordinatı ile şunu tanımlayalım:
$$ g = \psi \, s + \psi' \, (1 - s) + \tfrac12 \psi_0 . $$
$\psi_0$'ın ve $\psi'$'nün destekleri $V$ kompakt kümesiyle kesişmez, dolayısıyla $V$'nin yakınında $\psi = 1$ olur. Aynı şekilde $V'$'nün yakınında $\psi' = 1$ olur. Demek ki öyle bir $\delta \in (0, 1)$ vardır ki $\kappa(V \times [0, \delta])$ üzerinde $g = s$ ve $\kappa(V' \times [0, \delta])$ üzerinde $g = 1 - s$ olur. $\partial X$ dışında $g$'nin değeri $(0, 1)$ içindeki sayıların bir ortalamasıdır, dolayısıyla $(0, 1)$ içindedir.

*Yozlaşmamış kritik noktalar.* @thm:msrd-whitney gereğince $X \setminus \partial X$'i bir $\mathbb{R}^N$'nin altmanifoldu olarak görebiliriz. $0 < t \leq \delta$ için $K_t = X \setminus \kappa(\partial X \times [0, t))$ olsun; bu, $X \setminus \partial X$'in kompakt bir alt kümesidir. $\beta$, $X$ üzerinde, değerleri $[0, 1]$ içinde olan, $K_{\delta/2}$ üzerinde $1$ ve $K_{\delta/4}$ dışında $0$ olan pürüzsüz bir fonksiyon olsun. $f = g + \beta l_{\mathbf{a}}$ koyalım.

- $\kappa(\partial X \times [0, \delta/4))$ üzerinde $f = g$ ve $dg \neq 0$ olur.
- $\kappa(\partial X \times [\delta/4, \delta/2])$ kompakt kümesi üzerinde $dg$'nin bir Riemann metriğine göre uzunluğunun pozitif bir alt sınırı vardır. Küçük $\mathbf{a}$ için $d(\beta l_{\mathbf{a}})$'nın uzunluğu daha küçüktür. Dolayısıyla orada $df \neq 0$ olur.
- $K_{\delta/2}$ üzerinde $f = g + l_{\mathbf{a}}$ olur. @thm:mrse-existence gereğince bunun kritik noktaları hemen her $\mathbf{a}$ için yozlaşmamıştır.

$K_{\delta/4}$ kompakt kümesi üzerinde $g$'nin değerlerinin $0$'a ve $1$'e uzaklığı pozitiftir ve küçük $\mathbf{a}$ için aynısı $f$ için de geçerlidir. Demek ki sıfır ölçülü bir kümenin dışındaki küçük bir $\mathbf{a}$, sonuncusu dışında bütün özellikleri verir. Kritik noktalar yalıtılmıştır ve $K_{\delta/2}$ kompakt kümesi içindedir, dolayısıyla sonlu sayıdadır. Şimdi @lem:mrse-distinct, küçük bir $\varepsilon$ ile ve $X \setminus \partial X$ içindeki $U_i$ komşuluklarıyla, değerleri birbirinden ayırır.
:::

$\partial X = \emptyset$ için bu sonuç, kapalı bir manifold üzerinde kritik değerleri farklı olan bir Morse fonksiyonu verir. $X \neq \emptyset$ ve $V = \emptyset$ ise $f$'nin iç bölgede bir minimumu, yani $0$ indeksli bir kritik noktası vardır. $V$ ve $V'$ boş değilse, hiç kritik noktası olmayan fonksiyonlar bulunabilir, örneğin $V \times [0, 1]$ üzerinde. Bir sonraki kısım bunun başka örneği olmadığını gösterir.

::: check chk:mrse-existence
1. $M$, düzlemdeki $y = x^2$ parabolü olsun. Hangi $(a, b)$ yönleri için $ax + by$, $M$ üzerinde bir Morse fonksiyonudur?
2. $S^2 \subset \mathbb{R}^3$ küresi üzerinde hangi doğrusal fonksiyonlar Morse fonksiyonu değildir? Halka ile karşılaştırın.
3. @cor:mrse-cobordism ispatında neden $X$'in tamamı üzerinde $g + l_{\mathbf{a}}$ değil de $\beta$ kullanılır?
:::
