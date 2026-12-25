---
title: Regüler ve tekil noktalar
source: content/N20-geometric-measure-theory/10-varifolds-allard/08-vrfd-singular.md
source_hash: "0594b58a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V$ ortalama eğriliği sınırlı bir integral varifold, $M$ de $\lVert V \rVert$ ölçüsünün desteği olsun. Bir $x \in M$ noktası için, $M \cap B(x, s)$ kümesi en az bir $s > 0$ için $C^1$ sınıfından ve $m$ boyutlu bir altmanifold ise bu noktaya *regüler* denir. $M$'nin öbür noktaları *tekil*dir. Tekil noktaların kümesi ne kadar büyüktür?

::: corollary cor:vrfd-dense (Regüler noktalar yoğundur) {lean="none: Mathlib has no varifolds"}
$V$, $U$ içinde ortalama eğriliği $\Lambda$ ile sınırlı bir integral varifold, $M$ de $\lVert V \rVert$ ölçüsünün desteği olsun. Regüler noktaların kümesi $M$ içinde açıktır ve $M$ içinde yoğundur.
:::

::: proof
Küme, tanım gereği açıktır. $\mu = \lVert V \rVert$ ve $\Theta(x) = \Theta^m(\mu, x)$ olsun, $W \subset U$ da $M$ ile kesişen bir açık küme olsun. O zaman $\mu(W) > 0$ olur. $W$ içinde bir regüler nokta arıyoruz.

*Katlılığın sabit olduğu daha küçük bir küme.* Yoğunluk, $\mu$-hemen her noktada pozitif bir tam sayıdır. $k$, $\{ x \in W : \Theta(x) = k \}$ kümesinin ağırlığını pozitif yapan en küçük tam sayı olsun. O zaman $W$ içinde hemen her yerde, @cor:vrfd-density gereğince de $M \cap W$ kümesinin her noktasında $\Theta \ge k$ olur. $\Theta(x) = k$ olan bir $x \in M \cap W$ seçelim. Yoğunluk üstten yarı süreklidir, bu yüzden $W' = B(x, s) \subset W$ biçiminde, $W'$ içinde $\Theta < k + 1$ olan bir yuvar vardır. Dolayısıyla $W'$ içinde hemen her yerde $\Theta = k$ olur.

*$k$ ile bölme.* $W'$ içindeki $V' = \frac1k V$ varifoldunun yoğunluğu hemen her yerde $1$'dir, bu yüzden bu varifold integraldir ve aynı desteğe ve aynı $\vec H$'ye sahiptir. @cor:hcov-lebesgue-points gereğince hemen her $x' \in M \cap W'$, $y \mapsto P_{T_yM}$ dönüşümünün bir Lebesgue noktasıdır. Yoğunluğu $1$ olan böyle bir $x'$ ve $T = T_{x'}M$ için, $V'$ varifoldunun $B(x', r)$ içindeki $T$'ye göre fazlalığı $r \to 0$ iken $0$'a yakınsar. $\frac{\lVert V' \rVert(B(x', r))}{\omega_m r^m}$ oranı $1$'e yakınsar ve $\Lambda r \to 0$ olur. Demek ki @thm:vrfd-allard, küçük $r$ için $B(x', r)$ içinde $V'$ varifolduna uygulanır ve $x'$ regülerdir.
:::

Yoğun bir açık kümenin ölçüsü küçük olabilir. Bu yüzden sonuç, hemen her noktanın regüler olduğunu söylemez ve sınırlı bir ortalama eğrilik için bu yanlıştır.

::: example ex:vrfd-big-singular (Ölçüsü pozitif olan bir tekil küme)
$K \subset \mathbb{R}^m$, ölçüsü pozitif olan ve iç noktası bulunmayan bir kompakt küme olsun, örneğin uzunluğu pozitif olan Cantor kümelerinin bir çarpımı. $\mathbb{R}^m$ üzerinde $C^\infty$ sınıfından, türevleri sınırlı ve $\{ u = 0 \} = K$ olan bir $u \ge 0$ fonksiyonu vardır. Onu bulmak için $K$'nin tümleyenini sayılabilir sayıda $B_j$ yuvarıyla örtün, tam olarak $B_j$ üzerinde pozitif olan pürüzsüz $b_j$ fonksiyonlarını alın ve bunları küçük çarpanlarla toplayın. $T = \mathbb{R}^m \times \{0\}$ olsun, $V$ de $\mathbb{R}^{m+1}$ içinde $\mathbf{v}(T)$ ile $\mathbf{v}(\operatorname{graph} u)$ varifoldlarının toplamı olsun.

Her iki parçanın da ortalama eğriliği sınırlıdır, bu yüzden @eq:vrfd-bounded-curvature $V$ için geçerlidir. İki parçanın teğet düzlemleri $K$ üzerinde aynıdır, çünkü $u$ orada bir minimuma sahiptir. Demek ki $V$ integraldir ve katlılığı $K \times \{0\}$ üzerinde $2$, başka yerlerde $1$'dir.

$K \times \{0\}$ kümesinin her $x$ noktası tekildir. $M$ desteğinin $x$ yakınında $m$ boyutlu bir altmanifold olduğunu varsayalım. Bu destek $m$ boyutlu $T$ düzlemini içerir, bu yüzden $x$ yakınında $T$'ye eşittir. Ama $x$ çevresindeki her yuvar, grafiğin $u > 0$ olan noktalarını içerir. Bu bir çelişkidir. Tekil kümenin ölçüsü $\mathcal{H}^m(K) > 0$ olur.
:::

Bu varifold durağan değildir. Regüler noktalar, yakınında bir yaprağın öbüründen ayrı durduğu noktalardır.

## Bir noktanın büyütülmesi

$V$'nin ortalama eğriliği sınırlı olsun ve $x \in U$ olsun. Bir $r_j \to 0$ dizisi için $(\eta_{x, r_j})_\# V$ varifoldlarının bir limitine $V$'nin $x$ noktasındaki bir *teğet varifoldu* denir.

::: proposition prop:vrfd-tangent-varifold (Teğet varifoldların ağırlığı koniktir) {lean="none: Mathlib has no varifolds"}
Her $r_j \to 0$ dizisinin öyle bir alt dizisi vardır ki bu alt dizi için $(\eta_{x,r_j})_\# V$, $\mathbb{R}^n$ içinde bir $V_0$ varifolduna yakınsar. Bu varifold durağandır, bütün $r > 0$ için $\lVert V_0 \rVert(B(0, r)) = \Theta^m(\lVert V \rVert, x) \, \omega_m r^m$ olur ve bütün $A$ Borel kümeleri ve $\lambda > 0$ için $\lVert V_0 \rVert(\lambda A) = \lambda^m \lVert V_0 \rVert(A)$ olur.
:::

::: proof
@cor:vrfd-density gereğince $V_j = (\eta_{x, r_j})_\# V$ varifoldlarının $B(0, r)$ içindeki kütleleri $\Theta^m(\lVert V \rVert, x) \, \omega_m r^m$ değerine yakınsar. $V_j$'nin ortalama eğriliği $\Lambda r_j \to 0$ ile sınırlıdır. $V_j$ varifoldları, büyüyerek $\mathbb{R}^n$'yi dolduran açık kümeler üzerinde yaşar. Böylece @thm:vrfd-compactness ve bir köşegen dizi, durağan bir $V_0$ limiti verir. Bu limitin kütleleri bunlardır, çünkü $\Theta^m(\lVert V \rVert, x) \, \omega_m r^m$ ifadesi $r$'ye göre süreklidir. Oranı sabittir ve @thm:vrfd-monotonicity, $V_0$-hemen her $(y, S)$ için $P_{S^\perp} y = 0$ olduğunu verir.

$\psi$, $\mathbb{R}^n \setminus \{0\}$ üzerinde $\lambda > 0$ için $\psi(\lambda y) = \psi(y)$ koşulunu sağlayan bir $C^1$ fonksiyonu olsun ve $g \in C_c^1((0, \infty))$ olsun. $X = g(|y|) \psi(y) y$ alanı ve $P_S y = y$ için $\operatorname{div}_S X = \psi \cdot (m g + |y| g')$ buluruz, çünkü $P_S y \cdot \nabla \psi = y \cdot \nabla \psi = 0$ olur. $\nu$, $\psi \lVert V_0 \rVert$ ölçüsünün $y \mapsto |y|$ altındaki görüntüsü olsun. O zaman $\int (m g + s g') \, d\nu(s) = 0$ olur. $g(s) = s^{-m} k(s)$ ile bu, bütün $k \in C_c^1((0, \infty))$ için $\int k'(s) s^{1-m} \, d\nu(s) = 0$ demektir. Demek ki bir $c$ sabitiyle $d\nu = c \, s^{m-1} ds$ olur. Bu her $\psi$ için geçerlidir ve $0$ noktasını içermeyen $A$ kümeleri için son iddianın kendisidir. $0$ noktasının ağırlığı $0$'dır.
:::

$V$ integral ise @thm:vrfd-integral-compactness gereğince $V_0$ integraldir. Bu yüzden ağırlığı onu belirler ve homotetiler onu değiştirmez: o bir konidir. Genel bir varifold için düzlemler bir ölçekten sonrakine değişebilir.

Regüler bir noktada yalnız bir teğet varifold vardır: sabit katlılıklı teğet düzlem. Üç yarı düzlem ve ayrıtın bir noktası için teğet varifold $V$'nin kendisidir. Taylor, $\mathbb{R}^3$ içindeki sabun zarlarını Almgren'in tanımladığı bir sınıfın kümeleri olarak inceledi. Bunların yalnızca iki tür tekil teğet konisi vardır: üç yarı düzlem ve bir düzgün dörtyüzlünün ayrıtları üzerindeki koni [@taylor1976].

## Çözülmemiş olanlar

$V$ *durağan* bir integral varifold olsun. Tekil kümesinin $\mathcal{H}^m$ ölçüsü sıfır mıdır? 2025'te Brena, Decio ve De Lellis bunu çözülmemiş bir sanı olarak, boyutun en çok $m - 1$ olduğunu da daha güçlü bir sanı olarak listeledi [@brenadeciodelellis2025]. Üç yarı düzlemin tekil kümesinin boyutu $m - 1$'dir, bu yüzden daha iyi bir sınır olanaklı değildir. OpenAI'ın iki ön baskısı ispat iddiasında bulunuyor: Eylül 2026'da ölçünün sıfır olduğu için [@openai2026sa], Ekim 2026'da da boyut için verilen sınır için [@openai2026sb]. Bunlar hakem değerlendirmesinden geçmemiştir ve bu kitaptaki hiçbir şey onlara dayanmaz. *En küçük* alanlı yüzeyler için çok daha fazlası bilinmektedir. Bölüm 11 hiperyüzeyler durumunu ele alır.

::: check chk:vrfd-singular
1. @cor:vrfd-dense ispatı neden her noktadaki yoğunlukla değil de $k$ ile böler?
2. $V$, düzlemde $0$ noktasında kesişen iki doğru olsun. Tekil kümeyi ve $0$ noktasındaki bütün teğet varifoldları bulun.
3. Durağan bir integral varifold için yoğunluğu $1$ olan her nokta regüler midir?
:::
