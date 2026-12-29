---
title: "Polinomlara göre dışbükeylik"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/08-dhol-polynomial.md
source_hash: "e3ae56a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Polinomlar en basit holomorf fonksiyonlardır. Bu kısımda yalnızca onlara izin vardır.

::: definition def:dhol-polynomial (Polinom örtüsü) {lean="none: not in Mathlib"}
$K \subset \mathbb{C}^n$ kompakt ve boş olmayan bir küme olsun. $K$'nin *polinom örtüsü* şudur:
$$ \hat K = \Bigl\{ z \in \mathbb{C}^n : \lvert p(z) \rvert \le \max_K \lvert p \rvert \text{ bütün polinomlar için: } p \Bigr\} . $$ {#eq:dhol-polynomial}
$\hat K = K$ ise $K$ kümesine **polinomlara göre dışbükey küme** (polynomially convex set) denir. Boş küme de polinomlara göre dışbükeydir.
:::

Bu örtü yeni değildir: $\hat K = \hat K_{\mathbb{C}^n}$'dir. Polinomlar tam fonksiyonlardır, dolayısıyla $\hat K_{\mathbb{C}^n} \subseteq \hat K$'dir. Tersine, $z \in \hat K$ olsun ve $f$ bir tam fonksiyon olsun. @thm:hsev-taylor gereğince $f$'nin 0'daki Taylor serisinin kısmi toplamları $K \cup \{z\}$ kompakt kümesi üzerinde $f$'ye düzgün yakınsar. Bunlar polinomdur, dolayısıyla limitte $\lvert f(z) \rvert \le \max_K \lvert f \rvert$'dir. @prop:dhol-hull gereğince $\hat K$ kompakttır ve $K$'nin kapalı dışbükey örtüsünün içindedir. Demek ki her kompakt dışbükey küme polinomlara göre dışbükeydir.

## Tek değişken

$K \subset \mathbb{C}$ kompakt olsun ve $U$, $\mathbb{C} \setminus K$'nin sınırlı bir bileşeni olsun. $U$'nun sınırı $K$'nin içindedir. @cor:cif-maximum-boundary gereğince her $p$ polinomu için $U$ üzerinde $\lvert p \rvert \le \max_K \lvert p \rvert$'dir. Demek ki $U \subseteq \hat K$'dir. Bu, bir teoremin bir yarısını ispatlar: düzlemde, polinomlara göre dışbükey olan bir kümenin tümleyeni bağlantılıdır. Öteki yarı da doğrudur ve Kısım 6.5 onu ispatlar: $\mathbb{C} \setminus K$ bağlantılıysa $K$ polinomlara göre dışbükeydir. Demek ki düzlemde polinomlara göre dışbükeylik, $\mathbb{C} \setminus K$'nin topolojisinin bir özelliğidir.

## İki çember

$\mathbb{C}^2$'de tümleyenin bağlantılı olması karar vermeye yetmez. @fig:dhol-circles içindeki iki çemberi karşılaştırırız.

::: example ex:dhol-circles (İki değişkende iki çember)
Şunlar verilsin:
$$ K_1 = \{ (\zeta, 0) : \lvert \zeta \rvert = 1 \} , \qquad K_2 = \{ (\zeta, \bar\zeta) : \lvert \zeta \rvert = 1 \} . $$ {#eq:dhol-circles}

*$K_1$'in örtüsü* $\{ (\zeta, 0) : \lvert \zeta \rvert \le 1 \}$ diskidir. $z$ ve $w$ polinomları, örtü üzerinde $\lvert z \rvert \le 1$ ve $w = 0$ olduğunu gösterir. $p(\cdot, 0)$ için maksimum ilkesi diskin tamamının örtüye ait olduğunu gösterir.

*$K_2$ kümesi kendi örtüsüdür.* $K_2$ üzerinde $zw = \zeta \bar\zeta = 1$'dir, dolayısıyla $zw - 1$ polinomu $K_2$ üzerinde ve örtü üzerinde 0'dır. Örtü üzerinde ayrıca $\lvert z \rvert \le 1$ ve $\lvert w \rvert \le 1$'dir. $\lvert z \rvert \lvert w \rvert = 1$'den $\lvert z \rvert = \lvert w \rvert = 1$ ve $w = \frac1z = \bar z$ çıkar. Demek ki örtünün her noktası $K_2$'dedir.
:::

$(z, w) \mapsto (z, w + \bar z)$ dönüşümü $\mathbb{C}^2$'den kendisine gerçek doğrusal, birebir örten bir dönüşümdür ve $K_1$'i $K_2$ üzerine götürür. Demek ki gerçek bir gözlemci için iki çember $\mathbb{C}^2$'de aynı biçimde durur ve tümleyenleri homeomorftur. Farkı yalnızca karmaşık yapı görür. $K_1$ çemberi holomorf bir diskin sınırıdır. Örnek gereğince sabit olmayan hiçbir holomorf diskin sınırı $K_2$ üzerinde değildir. Daha kesin olarak: $\varphi \colon \overline\Delta \to \mathbb{C}^2$ sürekli, $\Delta$ üzerinde holomorf ve $\varphi(\partial\Delta) \subseteq K_2$ ise maksimum ilkesi gereğince $\varphi(\overline\Delta) \subseteq \hat K_2 = K_2$'dir ve $\varphi$ sabittir, çünkü birinci bileşeninin modülü 1 sabitidir.

::: figure fig:dhol-circles {fig=n15-dhol-circles width=0.95 panels=2}
$z$ düzleminin üzerinde çizilmiş iki çember. Yükseklik, $w$'nin gerçek kısmıdır. Solda: $K_1$ çemberi ve örtüsü olan düz disk. Sağda: $K_2$ çemberi. $w = \bar z$ olan kapalı bir eğridir ve örtüde hiçbir şey eklenmez.
:::

## Bir polidiskin içinde bir çokyüzlü

$\hat K_\Omega = K$ olan her $K$ kompakt kümesinin çevresinde, @cor:dhol-polyhedra gereğince, küçük analitik çokyüzlüler vardır. $K$ polinomlara göre dışbükeyse o ispat polinomlarla da çalışır: bir $p \notin K$ noktası için, $p$'de, $K$ üzerindekinden daha büyük olan bir polinom vardır. Demek ki çokyüzlüdeki $f_1, \ldots, f_m$ fonksiyonları polinom olabilir. Oka'nın düşüncesi böyle bir kümeye daha yüksek bir boyuttan bakmaktır.

::: proposition prop:dhol-oka-map (Bir polidiskin altmanifoldları olarak çokyüzlüler) {lean="none: not in Mathlib"}
$P$, $\Omega \subseteq \mathbb{C}^n$ içinde $f_1, \ldots, f_m \in \mathcal{O}(\Omega)$ ile verilen bir analitik çokyüzlü olsun ve $R > 0$, her $z \in \overline P$ ve her $j$ için $\lvert z_j \rvert < R$ olacak kadar büyük olsun. Şunu koyun:
$$ \varphi \colon P \to \Delta^{n+m} , \qquad \varphi(z) = \Bigl( \frac{z_1}R, \ldots, \frac{z_n}R, f_1(z), \ldots, f_m(z) \Bigr) . $$ {#eq:dhol-oka-map}
O zaman $\varphi$ birebirdir ve $M = \varphi(P)$, $\Delta^{n+m}$'nin kapalı bir altkümesi ve boyutu $n$ olan bir karmaşık altmanifoldudur. $M \to P$ ters dönüşümü, $(u, v) \mapsto Ru$ doğrusal dönüşümünün kısıtlamasıdır.
:::

::: proof
İlk $n$ bileşen $z$'yi belirler. Bu, birebirliği ve ters dönüşümü verir.

*$M$ kapalıdır.* $z_k \in P$ ve $\varphi(z_k) \to (u, v) \in \Delta^{n+m}$ olsun. O zaman $z_k \to z = Ru \in \overline P \subset \Omega$'dır, dolayısıyla $f(z) = v$'dir ve her $j$ için $\lvert f_j(z) \rvert < 1$'dir. Demek ki $z$, @eq:dhol-polyhedron içindeki $N$ kümesindedir. @prop:dhol-operations önermesinin 6. maddesindeki gibi, $N$'nin $z$'yi içeren bileşeni $P$ ile kesişir, dolayısıyla $z \in P$ ve $(u, v) = \varphi(z) \in M$'dir.

*$M$ bir altmanifolddur.* $U = \{ (u, v) \in \Delta^{n+m} : Ru \in P \}$ kümesi açıktır ve $M$'yi içerir. $(u, v) \mapsto (u, v - f(Ru))$ dönüşümü $U$'dan bir açık küme üzerine biholomorftur ve tersi $(u, v') \mapsto (u, v' + f(Ru))$'dur. $M$'yi, bu açık kümenin son $m$ koordinatın 0 olduğu parçası üzerine götürür. Bu, @def:hsev-submanifold tanımıdır.
:::

Polidisk, bildiğimiz en basit bölgedir. Demek ki, $M$ üzerindeki fonksiyonlar polidiske genişlerse, $P$ üzerindeki bir problem $\Delta^{n+m}$ üzerindeki bir probleme dönüşür. Bölüm 10 bu dönüşüme geri döner.

::: check chk:dhol-polynomial
1. $\mathbb{C}$'deki $1 \le \lvert z \rvert \le 2$ dairesel halkasının polinom örtüsü nedir?
2. $\{ (\zeta, 1) : \lvert \zeta \rvert = 1 \} \subset \mathbb{C}^2$ polinomlara göre dışbükey midir?
3. $P$, $\Omega = \mathbb{C}$ içinde $f_1 = 2z$ ile verilen $D(0, \frac12)$ diski olsun ve $R = 1$ olsun. $M \subset \Delta^2$ kümesi nedir?
:::
