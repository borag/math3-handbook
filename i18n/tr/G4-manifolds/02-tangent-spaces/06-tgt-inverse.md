---
title: Manifoldlarda ters fonksiyon teoremi
source: content/G4-manifolds/02-tangent-spaces/06-tgt-inverse.md
source_hash: "fa5e6b6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, $\mathbb{R}^n$ içindeki açık kümeler arasındaki dönüşümler için ters fonksiyon teoremini ispatladı. Manifoldlar haritalarda $\mathbb{R}^n$ içindeki açık kümelere benzediği için teorem yeni bir çalışma gerektirmeden aktarılır. Bu kısım teoremi söyler, projektif düzlemde kullanır ve Bölüm 1'in iki sözünü tutar.

## Teorem

::: theorem thm:tgt-inverse-function (Manifoldlarda ters fonksiyon teoremi) {lean="none: Mathlib has the inverse function theorem only for maps of normed spaces"}
$F \colon M \to N$, aynı $n$ boyutlu iki manifold arasında pürüzsüz bir dönüşüm olsun ve $p \in M$ olsun. $dF_p \colon T_pM \to T_{F(p)}N$ bir izomorfizma ise, $F|_U \colon U \to V$ bir difeomorfizma olacak biçimde $U \ni p$ ve $V \ni F(p)$ açık kümeleri vardır.
:::

::: proof
$p$ noktasında $(U_0, \varphi)$ haritasını ve $F(p)$ noktasında $F(U_0) \subseteq V_0$ olacak biçimde $(V_0, \psi)$ haritasını alın ve $\hat{F} = \psi \circ F \circ \varphi^{-1}$ olsun. @eq:tgt-differential-coordinates gereğince $D\hat{F}(\varphi(p))$ Jacobi matrisi $dF_p$'nin matrisidir, dolayısıyla tersinirdir. N2'deki ters fonksiyon teoremi (@thm:inverse-function) gereğince, $\hat{F} \colon W \to W'$ pürüzsüz bir tersi olan birebir örten bir dönüşüm olacak biçimde $W \ni \varphi(p)$ ve $W' \ni \psi(F(p))$ açık kümeleri vardır. $U = \varphi^{-1}(W)$ ve $V = \psi^{-1}(W')$ olsun. O zaman $F|_U = \psi^{-1} \circ \hat{F} \circ \varphi$, $U \to W \to W' \to V$ difeomorfizmalarının bileşkesidir.
:::

$M$'nin her noktasının, $F(U)$ açık ve $F|_U \colon U \to F(U)$ bir difeomorfizma olacak biçimde açık bir $U$ komşuluğu varsa, pürüzsüz $F$ dönüşümüne [[local-diffeomorphism|yerel difeomorfizma]] denir. Bu, N2'deki kavramdır; yalnızca açık kümelerin yerini manifoldlar alır. @thm:tgt-inverse-function ve zincir kuralı gereğince, $F$ ancak ve ancak $dF_p$ her $p$ noktasında bir izomorfizma ise bir yerel difeomorfizmadır. Yerel difeomorfizma açık bir dönüşümdür, çünkü her küçük açık kümeyi bir açık kümenin üzerine gönderir.

Yerel difeomorfizmanın birebir olması gerekmez. $\mathbb{R}$'den $S^1$'e giden $\theta \mapsto (\cos\theta, \sin\theta)$ dönüşümü bir yerel difeomorfizmadır ve doğruyu çemberin etrafına sonsuz kez sarar. Birebir örten bir yerel difeomorfizma bir difeomorfizmadır, çünkü tersi her noktanın yakınında pürüzsüzdür.

## Projektif düzlemin çift örtüsü

::: proposition prop:tgt-double-cover (Küre projektif düzlemi iki kez örter) {lean="none: the statement uses the smooth structure of the projective plane, which this library has not defined yet"}
$\pi \colon S^2 \to \mathbb{R}P^2$ bölüm dönüşümü bir yerel difeomorfizmadır. Her $[\mathbf{x}]$ noktasının tam iki ters görüntüsü vardır: $\pm\mathbf{x}/\lVert \mathbf{x} \rVert$. Her afin harita tanım kümesi $U_i = \{ x^i \ne 0 \}$ için ters görüntü $\{ x^i > 0 \} \cup \{ x^i < 0 \}$ olur; bunlar iki açık yarım küredir ve $\pi$ her yarım küreyi $U_i$ üzerine difeomorf olarak gönderir.
:::

::: proof
İki ters görüntü @def:smf-real-projective-space tanımından gelir. $i = 3$ alın; yani $U_3 = \{ z \ne 0 \}$ ve harita $\varphi_3[x : y : z] = (x/z, y/z)$ olsun. Açık üst yarım küre $H_+ = \{ z > 0 \}$ üzerinde $\varphi_3 \circ \pi$ dönüşümü $(x, y, z) \mapsto (x/z, y/z)$'dir ve pürüzsüzdür. Tersi $\mathbf{a} \mapsto (\mathbf{a}, 1)/\sqrt{1 + \lVert \mathbf{a} \rVert^2}$'dir; bu, $(\mathbf{a}, 1)$ noktasından geçen doğru üzerindeki $H_+$ noktasıdır. Bu ters, $\mathbb{R}^3$'e giden pürüzsüz bir dönüşümdür, dolayısıyla her stereografik haritada $S^2$'ye giden pürüzsüz bir dönüşümdür. Yani $\pi|_{H_+} \colon H_+ \to U_3$ bir difeomorfizmadır. Aynısı $H_- = \{ z < 0 \}$ için de geçerlidir; tersi $\mathbf{a} \mapsto -(\mathbf{a}, 1)/\sqrt{1 + \lVert \mathbf{a} \rVert^2}$'dir. Öteki afin haritalar da aynı biçimde çalışır ve altı açık yarım küre $S^2$'yi örter.
:::

Bunu @eq:tgt-quotient-local yerel temsilcisinde de görebiliriz: $s = \lVert \mathbf{u} \rVert^2$ olmak üzere $\hat{\pi}(\mathbf{u}) = 2\mathbf{u}/(s - 1)$. Jacobi matrisi şudur:
$$ D\hat{\pi}(\mathbf{u}) = \frac{2}{s - 1} \, I - \frac{4}{(s - 1)^2} \, \mathbf{u}\mathbf{u}^{\mathsf T} . $$
$\mathbf{u}$ vektörü, $2/(s - 1) - 4s/(s - 1)^2 = -2(s + 1)/(s - 1)^2$ özdeğerli bir özvektördür ve $\mathbf{u}$'ya ortogonal bir vektörün özdeğeri $2/(s - 1)$'dir. Dolayısıyla şu eşitlik vardır:
$$ \det D\hat{\pi}(\mathbf{u}) = -\frac{4(s + 1)}{(s - 1)^3} , $$ {#eq:tgt-double-cover-det}
ve bu değer $s \ne 1$ olan yerde hiçbir zaman sıfır olmaz. $\mathbf{u} = (2, 0)$ için değeri $-20/27$, $\mathbf{u} = (0.5, 0)$ için $320/27$'dir. `examples/G4/tangent` paketi Jacobi matrisini @alg:tgt-pushforward ile hesaplar ve $-0.740741$ ile $11.851852$ değerlerini bulur; bunlar altı basamağa kadar aynı değerlerdir.

Determinantın işareti, $\varphi_N$ haritasının $s < 1$ ve $s > 1$ yarım küreleri arasında değişir; bunlar güney ve kuzey yarım kürelerdir. Antipodal dönüşüm birini ötekine gönderir ve $\pi$ bunları birbirinden ayıramaz. Bölüm 9 bunu $\mathbb{R}P^2$'nin yönlendirilebilir olmadığının ispatına dönüştürür. @fig:tgt-double-cover içindeki resim, $\mathbf{p}$ ve $-\mathbf{p}$ çevresindeki, $\mathbb{R}P^2$'nin bir diskinin üzerine giden iki küçük diski gösterir.

::: figure fig:tgt-double-cover {fig=g4-tgt-double-cover width=1.0}
$S^2 \to \mathbb{R}P^2$ çift örtüsü. (a) $S^2$ üzerinde $\mathbf{p}$ ve $-\mathbf{p}$ antipodal noktalarının çevresindeki iki küçük disk; her birinde işaretli bir yön vardır. (b) Bunların $\mathbb{R}P^2$'nin $\varphi_3$ afin haritasındaki ortak görüntüsü. İki işaretli yön zıt yönlerde dönmüş olarak gelir, çünkü antipodal dönüşüm kürenin yönlendirmesini tersine çevirir.
:::

## Boyutun ve sınırın değişmezliği

Bölüm 1, ispatlamadığı iki olguyu kullandı. Birincisi, pürüzsüz bir manifoldun boyutunun iyi tanımlı olmasıdır. İkincisi, sınırı olan bir manifoldun hiçbir noktasının hem iç nokta hem de sınır noktası olmamasıdır. İkisi de diferansiyelin doğrusal cebirinden çıkar.

::: theorem thm:tgt-invariance (Boyutun ve sınırın değişmezliği) {lean="none: this library has not stated it yet"}
1. $\mathbb{R}^m$ içindeki boş olmayan bir açık küme, $\mathbb{R}^n$ içindeki bir açık kümeye difeomorf ise $m = n$ olur. Yani boş olmayan pürüzsüz bir manifoldun tek bir boyutu vardır.
2. $M$ pürüzsüz ve sınırı olan bir manifold olsun. $M$'nin hiçbir noktası hem iç nokta hem sınır noktası değildir. Yani $M$, $\operatorname{Int} M$ ile $\partial M$'nin ayrık birleşimidir.
:::

::: proof
1. $F \colon U \to V$ bir difeomorfizma ve $\mathbf{a} \in U$ olsun. @thm:tgt-chain-rule gereğince $dF_{\mathbf{a}} \colon T_{\mathbf{a}}U \to T_{F(\mathbf{a})}V$ bir izomorfizmadır. @thm:tgt-basis gereğince iki uzayın boyutları $m$ ve $n$'dir, dolayısıyla $m = n$ olur. Bir manifoldun aynı noktada $\mathbb{R}^m$ ve $\mathbb{R}^n$ içine giden haritaları olsaydı, bunların geçiş dönüşümü $\mathbb{R}^m$ ve $\mathbb{R}^n$ içindeki boş olmayan açık kümeler arasında bir difeomorfizma olurdu.

2. $p$ noktasının, $\varphi(p)$ noktası $\{ x^n > 0 \}$ açık kümesinde olan bir $(U, \varphi)$ haritası ve $\psi(p) \in \partial\mathbb{H}^n$ olan bir $(V, \psi)$ haritası olduğunu varsayın. $U$'yu, $U \subseteq V$ ve $\varphi(U) \subseteq \{ x^n > 0 \}$ olacak biçimde küçültün. O zaman $\varphi(U)$, $\mathbb{R}^n$ içinde açıktır. $\tau = \psi \circ \varphi^{-1} \colon \varphi(U) \to \mathbb{H}^n$ dönüşümü pürüzsüzdür ve değerleri $\mathbb{H}^n$ içindedir. Tersi $\sigma = \varphi \circ \psi^{-1}$, Bölüm 1'deki anlamda $\psi(U)$ üzerinde pürüzsüzdür: $\psi(p)$ yakınında, $\mathbb{R}^n$'nin bir açık kümesi üzerinde pürüzsüz bir $\tilde{\sigma}$ dönüşümüne genişler. $\varphi(p)$ yakınında $\tilde{\sigma} \circ \tau = \mathrm{id}$ olmasından ve zincir kuralından $D\tilde{\sigma}(\psi(p)) \, D\tau(\varphi(p)) = I_n$ çıkar. Yani $D\tau(\varphi(p))$ kare matrisi tersinirdir. @thm:inverse-function gereğince $\tau$, $\varphi(p)$'nin bir komşuluğunu, $\psi(p)$'yi içeren ve $\mathbb{R}^n$ içinde açık olan bir kümenin üzerine gönderir. $\mathbb{R}^n$'nin, $x^n = 0$ olan bir nokta içeren her açık kümesi, $x^n < 0$ olan noktalar da içerir. Ama $\tau$ değerlerini $\mathbb{H}^n$ içinde alır; bu bir çelişkidir.
:::

Topolojik manifoldlar için de her iki önerme doğrudur ama diferansiyel kullanılamaz. G5 bunları homolojiyle ispatlar. Yukarıdaki pürüzsüz ispatlar diferansiyelin tipik kullanımını gösterir: dönüşümler hakkındaki bir soru doğrusal dönüşümler hakkında bir soruya dönüşür ve doğrusal cebir onu yanıtlar.

::: check chk:tgt-inverse
1. $F(x, y) = (e^x \cos y, e^x \sin y)$ dönüşümü $\mathbb{R}^2$'nin hangi noktalarında yerel difeomorfizmadır? Görüntüsü üzerine bir difeomorfizma mıdır?
2. Karmaşık gösterimde $S^1 \to S^1$, $z \mapsto z^2$ dönüşümünün yerel difeomorfizma olduğunu gösterin ve her noktanın ters görüntülerini sayın.
3. @thm:tgt-invariance teoreminin 1. maddesi difeomorfizmalar hakkındadır. İspatı, $\mathbb{R}^m$ ve $\mathbb{R}^n$ içindeki açık kümeler arasındaki homeomorfizmalar için neden işlemez?
:::
