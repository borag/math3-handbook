---
title: "Yerel homoloji ve bölgenin değişmezliği"
source: content/G5-algebraic-topology/07-exact-sequences-excision/06-exc-invariance.md
source_hash: "3cb65c63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eksizyon, $A$'nın iyice içindeki bir kümeyi kesip çıkardığımızda bir $(X, A)$ çiftinin homolojisinin değişmediğini söyler. $A = X \setminus \{ x \}$ ile $H_n(X, A)$ grupları yalnızca $x$'in yakınındaki uzayı görür. Bir manifoldun bir iç noktasını bir sınır noktasından ayırt ederler ve Jordan'ın ve Brouwer'in $S^n$'deki küreler üzerine klasik teoremlerini verirler.

## Yerel homoloji

::: definition def:exc-local-homology (Yerel homoloji) {lean="none: the definition uses relative homology, which Mathlib does not have"}
$X$ bir uzay ve $x \in X$ olsun. $H_n(X, X - x)$ yazdığımız $H_n(X, X \setminus \{ x \})$ gruplarına $X$'in $x$'teki **yerel homoloji grupları** (local homology groups) denir.
:::

$X$ Hausdorff olsun, böylece $\{ x \}$ kapalıdır, ve $U$, $x$'i içeren bir açık küme olsun. O zaman $Z = X \setminus U$ kapalıdır ve $X - x$ açık kümesinin içindedir. Demek ki eksizyon (@thm:exc-excision) şunu verir:
$$ H_n(U, U - x) \cong H_n(X, X - x) . $$ {#eq:exc-local-excision}
Bir $f \colon X \to Y$ homeomorfizması $(X, X - x)$ çiftini $(Y, Y - f(x))$ üzerine gönderir, dolayısıyla yerel homoloji gruplarının izomorfizmalarını verir. @eq:exc-local-excision ile aynısı, $x$'in ve $f(x)$'in açık komşulukları arasındaki bir homeomorfizma için geçerlidir. Düzlemdeki iki durum @fig:exc-local-homology içindedir.

::: figure fig:exc-local-homology {fig=g5-exc-local-homology width=0.85}
Düzlemde yerel homoloji. (a) $\mathbb{R}^2$'nin bir $x$ noktasında, $x$'i çıkarılmış küçük bir diskin $x$'in çevresindeki bir çember üzerine bir deformasyon retraksiyonu vardır, dolayısıyla $H_2(\mathbb{R}^2, \mathbb{R}^2 - x) \cong \tilde{H}_1(S^1) \cong \mathbb{Z}$'dir. (b) $\mathbb{H}^2$ yarı düzleminin sınır doğrusunun bir $p$ noktasında, $p$'si çıkarılmış küçük bir yarım diskin bir yarım çember üzerine bir deformasyon retraksiyonu vardır ve bu yarım çember büzülebilirdir. Demek ki $p$'deki bütün yerel homoloji grupları $0$'dır.
:::

$\mathbb{H}^n = \{ y \in \mathbb{R}^n : y_n \ge 0 \}$, sınır hiperdüzlemi $y_n = 0$ olan kapalı yarı uzay olsun.

::: proposition prop:exc-manifold-local (Bir manifoldun yerel homolojisi) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$X$ bir Hausdorff uzayı, $x \in X$ ve $n \ge 1$ olsun.

1. $x$'in $\mathbb{R}^n$'ye homeomorf bir açık komşuluğu varsa $H_k(X, X - x)$, $k = n$ için $\mathbb{Z}$, $k \ne n$ için $0$'dır.
2. $x$'in, $\mathbb{H}^n$'nin bir açık alt kümesi üzerine bir $h$ homeomorfizması olan bir $U$ açık komşuluğu varsa ve $h(x)$, $y_n = 0$ hiperdüzleminin üzerindeyse bütün $k$ için $H_k(X, X - x) = 0$'dır.
:::

::: proof
1. @eq:exc-local-excision gereğince $X = \mathbb{R}^n$ ve $x = 0$ alabiliriz. Çiftin indirgenmiş dizisinde (@prop:exc-pair-sequence)
$$ \tilde{H}_k(\mathbb{R}^n) \to H_k(\mathbb{R}^n, \mathbb{R}^n - 0) \xrightarrow{\partial} \tilde{H}_{k-1}(\mathbb{R}^n - 0) \to \tilde{H}_{k-1}(\mathbb{R}^n) , $$
$\mathbb{R}^n$ büzülebilir olduğundan dıştaki gruplar $0$'dır. Demek ki $\partial$ bir izomorfizmadır. $\mathbb{R}^n - 0$ uzayı $S^{n-1}$'in homotopi tipine sahiptir (@prop:htpy-punctured-space) ve @thm:exc-spheres grupları verir.
2. $p = h(x)$ olsun ve $\varepsilon > 0$, $B = \{ y \in \mathbb{H}^n : |y - p| < \varepsilon \}$ yarım yuvarı $h(U)$'nun içinde olacak kadar küçük olsun. @eq:exc-local-excision iki kez uygulanınca $H_k(X, X - x) \cong H_k(B, B - p)$ olur. $B$ kümesi dışbükeydir, dolayısıyla büzülebilirdir. $B - p$ kümesi $q = p + \frac{\varepsilon}{2} e_n$'ye göre yıldız biçimlidir. $y \in B - p$'den $q$'ya giden doğru parçası $B$'dedir ve $y$ dışındaki noktalarının son koordinatı pozitiftir, dolayısıyla bu noktalar $p$ değildir. Demek ki $B - p$ büzülebilirdir ve çiftin indirgenmiş dizisi $H_k(B, B - p) = 0$ verir.
:::

Sınırı olan bir $n$-manifold, her noktasının, $\mathbb{H}^n$'nin bir açık alt kümesine homeomorf bir açık komşuluğu olan bir $M$ Hausdorff uzayıdır. Böyle bir homeomorfizma bir noktayı $y_n > 0$ olan bir noktaya gönderiyorsa o nokta bir iç noktadır, böyle bir homeomorfizma onu $y_n = 0$ olan bir noktaya gönderiyorsa bir sınır noktasıdır. G4, Kısım 1.7 sınırı tanımlamak için sıradaki sonucu kullanır.

::: corollary cor:exc-boundary (Sınır iyi tanımlıdır) {lean="none: the proof needs local homology, which Mathlib does not have"}
$M$, $n \ge 1$ olmak üzere, sınırı olan bir $n$-manifold olsun. $M$'nin hiçbir noktası hem bir iç nokta hem bir sınır noktası değildir. Sınırı olan manifoldların bir homeomorfizması sınır noktalarını sınır noktaları üzerine gönderir.
:::

::: proof
Bir iç noktada, görüntü noktasının çevresindeki küçük bir açık yuvar $\{ y_n > 0 \}$'ın ve haritanın açık görüntüsünün içindedir. Demek ki noktanın $\mathbb{R}^n$'ye homeomorf bir komşuluğu vardır ve @prop:exc-manifold-local önermesinin 1. maddesi gereğince $H_n(M, M - x)$ grubu $\mathbb{Z}$'dir. Bir sınır noktasında, madde 2 gereğince bütün yerel homoloji grupları $0$'dır. Homeomorfizmalar yerel homolojiyi korur, dolayısıyla ikinci iddia çıkar.
:::

Yerel homoloji bir çizgenin köşelerini de görür. $G$ bir çizge ve $v$, hiçbiri ilmek olmayan $k \ge 1$ ayrıtı olan bir köşe olsun. $v$'nin küçük bir $U$ açık yıldızı $k$ nokta üzerindeki bir konidir, dolayısıyla büzülebilirdir ve $U - v$, birbirinden ayrık $k$ açık yaydır. $(G, G - v)$'nin indirgenmiş dizisi $H_1(G, G - v) \cong \tilde{H}_0(U - v) \cong \mathbb{Z}^{k-1}$ verir. Bir ayrıtın içindeki bir nokta için, $k = 2$'deki gibi, $H_1 \cong \mathbb{Z}$'dir. Demek ki çizgelerin bir homeomorfizması, $k \ne 2$ ayrıtı olan köşeleri aynı sayıda ayrıtı olan köşelere gönderir.

## Bir kürenin içindeki küreler ve diskler

::: proposition prop:exc-complements (Bir diskin ya da bir kürenin tümleyeni) {lean="none: the proof needs the Mayer-Vietoris sequence, which Mathlib does not have"}
$n \ge 1$ olsun.

1. Her $h \colon I^k \to S^n$ gömmesi için $S^n \setminus h(I^k)$ kümesinde bütün $i$ için $\tilde{H}_i = 0$'dır.
2. $k < n$ olmak üzere her $h \colon S^k \to S^n$ gömmesi için $\tilde{H}_i(S^n \setminus h(S^k))$ grubu, $i = n - k - 1$ için $\mathbb{Z}$, öteki bütün $i$'ler için $0$'dır.
:::

::: proof
Kompakt bir kümenin görüntüsü kompakttır ve dolayısıyla $S^n$'de kapalıdır, yani bütün tümleyenler $S^n$'de açıktır. Boş değildirler, çünkü $I^k$ ve $S^k$, $S^n$'ye homeomorf değildir: $I^k$ büzülebilirdir, $S^n$ ise değildir (@thm:exc-spheres).

1. $k$ üzerinden tümevarım. $k = 0$ için, bir noktası çıkarılmış $S^n$ kümesi stereografik izdüşümle $\mathbb{R}^n$'ye homeomorftur, dolayısıyla büzülebilirdir. $k \ge 1$ olsun ve $\tilde{H}_i(S^n \setminus h(I^k))$'nin bir $\alpha \ne 0$ sınıfının var olduğunu varsayın. $A$ ve $B$, $h(I^{k-1} \times [0, \frac{1}{2}])$'nin ve $h(I^{k-1} \times [\frac{1}{2}, 1])$'in tümleyenleri olsun. O zaman $A \cap B$, $h(I^k)$'nin tümleyenidir. $A \cup B$ birleşimi $h(I^{k-1} \times \{ \frac{1}{2} \})$ diskinin tümleyenidir, dolayısıyla indirgenmiş grupları tümevarımla $0$'dır. @thm:exc-mayer-vietoris teoreminin indirgenmiş biçimi gereğince $\Phi$ bir izomorfizmadır, dolayısıyla $\alpha$, $\tilde{H}_i(A)$ ve $\tilde{H}_i(B)$'nin en az birinde sıfırdan farklıdır. Yarım aralıkla tekrarlayın. Uzunlukları $2^{-m}$ olan öyle $J_1 \supset J_2 \supset \cdots$ aralıkları elde ederiz ki $\alpha$, $h(I^{k-1} \times J_m)$'nin tümleyeninin homolojisinde $0$ değildir. $\{ t \}$ aralıkların kesişimi olsun. Tümevarımla $\alpha$, $h(I^{k-1} \times \{ t \})$'nin tümleyeninin homolojisinde $0$'dır. Demek ki $\alpha$'nın bir $z$ çevrimi orada bir $c$ zincirinin sınırıdır. $c$'nin $C$ görüntüsü kompakttır. $h(I^{k-1} \times J_m)$ kompakt kümeleri azalır ve kesişimleri $C$ ile kesişmez. Demek ki bunlardan biri $C$ ile kesişmez ve $\alpha$ onun tümleyeninin homolojisinde $0$'dır. Bu bir çelişkidir.
2. $k$ üzerinden tümevarım. $k = 0$ için, iki noktası çıkarılmış $S^n$ kümesi, bir noktası çıkarılmış $\mathbb{R}^n$'ye homeomorftur ve bu, $S^{n-1}$'in homotopi tipine sahiptir. $k \ge 1$ olsun ve $S^k$'yi, $S^{k-1}$'de kesişen iki disk olan kapalı üst ve alt yarım küreler $D_+$ ve $D_-$'nin birleşimi olarak yazın. $A = S^n \setminus h(D_+)$ ve $B = S^n \setminus h(D_-)$ olsun. O zaman $A \cap B = S^n \setminus h(S^k)$ ve $A \cup B = S^n \setminus h(S^{k-1})$'dir. Madde 1 gereğince $A$ ve $B$'nin indirgenmiş homolojisi yoktur. Ayrıca @thm:exc-spheres gereğince $S^k$, $S^n$'ye homeomorf olmadığından $A \cap B$ boş değildir. Demek ki indirgenmiş dizi $\tilde{H}_i(A \cap B) \cong \tilde{H}_{i+1}(A \cup B)$ verir ve tümevarım grupları verir.
:::

$k = 1$ ve $n = 3$ için, $S^3$'teki her düğümün tümleyeni bir çemberin homolojisine sahiptir: $\tilde{H}_1 \cong \mathbb{Z}$. Demek ki homoloji düğümleri birbirinden ayırmaz. Bölüm 3'teki temel grup bazı düğümleri birbirinden ayırabilir, örneğin yonca düğümünü aşikâr düğümden (@exr:exc-knot-complement).

## Jordan-Brouwer teoremi

::: theorem thm:exc-jordan-brouwer (Jordan-Brouwer ayırma teoremi) {lean="none: the proof needs the Mayer-Vietoris sequence, which Mathlib does not have"}
$n \ge 1$ olsun ve $h \colon S^{n-1} \to S^n$, görüntüsü $C$ olan bir gömme olsun. O zaman $S^n \setminus C$'nin tam iki yol bileşeni vardır. Bunlar açıktır ve $C$ her birinin sınırıdır.
:::

::: proof
@prop:exc-complements önermesinin $k = n - 1$ ile 2. maddesi gereğince $\tilde{H}_0(S^n \setminus C) \cong \mathbb{Z}$'dir. Demek ki $H_0 \cong \mathbb{Z}^2$'dir ve $W_1$ ve $W_2$ gibi iki yol bileşeni vardır (@thm:shom-h0). $S^n \setminus C$ kümesi $S^n$'de açıktır ve her noktasının çevresinde yol bağlantılı olan küçük bir yuvar vardır. Demek ki $W_1$ ve $W_2$ açıktır. $W_1$'in kapanışı $W_2$ açık kümesiyle kesişmez, dolayısıyla $W_1$'in sınırı $C$'nin içindedir. Tersine, $x = h(s) \in C$ olsun ve $N$, $x$'in bir açık komşuluğu olsun. $s$'nin çevresinde $h(D) \subseteq N$ olan küçük bir kapalı $D \subseteq S^{n-1}$ diski seçin. Kürenin geri kalanı, yani $S^{n-1} \setminus D$'nin kapanışı, bir kapalı disktir. Demek ki görüntüsü, @prop:exc-complements önermesinin 1. maddesi gereğince $S^n$'yi ayırmaz. $W_1$'in bir noktasından $W_2$'nin bir noktasına giden ve bu görüntüyle kesişmeyen bir $\gamma$ yolu alın. Yol $C$ ile kesişmek zorundadır ve $C$ ile kesiştiği ilk $t$ anı $\gamma(t) \in h(D) \subseteq N$ verir. $t$'ye yakın $s < t$ için $\gamma(s)$, $N$'de ve $W_1$'dedir. Demek ki $x$, $W_1$'in kapanışında ve sınırındadır. Aynısı $W_2$ için geçerlidir.
:::

$C$, $S^n$'nin bir noktasını içermiyorsa bu noktayı çıkarmak $\mathbb{R}^n$'yi verir. Demek ki boyutu $n - 1$ olan her gömülü $C \subseteq \mathbb{R}^n$ küresinin tümleyeninin iki bileşeni vardır. Biri büyük bir yuvarın dışını içerir, öteki sınırlıdır (@fig:exc-jordan). $n = 2$ için bu Jordan eğri teoremidir [@jordan1887; @veblen1905]. Alexander teoremi bütün boyutlarda homolojiyle, @prop:exc-complements önermesinin yöntemiyle ispatladı [@alexander1922]. $n = 3$ için parçalar yuvar olmak zorunda değildir: Alexander'ın boynuzlu küresinin dışı basit bağlantılı değildir.

::: figure fig:exc-jordan {fig=g5-exc-jordan width=0.75}
$n = 2$ için Jordan-Brouwer teoremi. Bir noktası çıkarılmış küre olan düzlem üzerinde çizilmiş, kendini kesmeyen kapalı bir $C$ eğrisi. Tümleyeninin iki parçası vardır: sınırlı olan $W_1$ içi ve $W_2$ dışı. $C$'nin her noktası, $W_1$'in noktalarının ve $W_2$'nin noktalarının bir limitidir.
:::

## Bölgenin değişmezliği

::: theorem thm:exc-invariance-domain (Bölgenin değişmezliği) {lean="none: Mathlib has no theorem of invariance of domain"}
$U \subseteq \mathbb{R}^n$ açık ve $f \colon U \to \mathbb{R}^n$ sürekli ve birebir olsun. O zaman $f(U)$ açıktır ve $f$, $U$'dan $f(U)$ üzerine bir homeomorfizmadır.
:::

Bu, Brouwer'in **bölgenin değişmezliği** (invariance of domain) teoremidir [@brouwer1912]. G4, Kısım 2.6 onu manifoldların haritaları için kullanır.

::: proof
$\mathbb{R}^n$'yi bir noktası çıkarılmış $S^n$ olarak görün. $x \in U$ olsun, $D \subseteq U$, $x$'in çevresinde kapalı bir yuvar ve $S$ onun sınır küresi olsun. $f$'nin $D$'ye ve $S$'ye kısıtlamaları @thm:tcpt-homeomorphism gereğince gömmelerdir. @thm:exc-jordan-brouwer gereğince $S^n \setminus f(S)$'nin iki yol bileşeni vardır. Bu küme, $S^n \setminus f(D)$ ile $f(D \setminus S)$'nin ayrık birleşimidir. $D$, $I^n$'ye homeomorf olduğundan, birinci küme @prop:exc-complements önermesinin 1. maddesi gereğince yol bağlantılıdır. İkincisi bir açık yuvarın görüntüsüdür, dolayısıyla yol bağlantılıdır. İki kümenin her biri tek bir bileşenin içindedir ve birlikte ikisini de doldururlar. Demek ki $f(D \setminus S)$ bir yol bileşenidir ve @thm:exc-jordan-brouwer gereğince açıktır. $f(x)$'i içerir ve $f(U)$'nun içindedir. Demek ki $f(U)$, $\mathbb{R}^n$'de açıktır. $U$'nun her açık alt kümesi için aynı argüman, $f$'nin açık kümeleri açık kümelere gönderdiğini gösterir. Demek ki $f$'nin tersi süreklidir.
:::

İki boyut aynı olmalıdır. $(0, 2 \pi)$ açık aralığından $t \mapsto (\cos t, \sin t)$ dönüşümü $\mathbb{R}^2$'ye sürekli ve birebirdir, ama görüntüsü açık değildir. Bölgenin değişmezliği @cor:exc-invariance-dimension sonucunu yeniden verir. $g \colon \mathbb{R}^n \to \mathbb{R}^m$, $m < n$ olan bir homeomorfizma olsun. O zaman $g$ ve ardından $\mathbb{R}^m$'nin $\mathbb{R}^n$'ye içerme dönüşümü sürekli ve birebirdir, ama görüntüsü bir hiperdüzlemin içindedir ve açık değildir.

::: check chk:exc-invariance
1. $\mathbb{R}$'nin bir noktadaki ve $[0, \infty)$ kapalı yarım doğrusunun $0$'daki yerel homoloji grupları nelerdir?
2. Gömülü bir çemberi çıkarılmış $S^4$'ün homolojisi nedir?
3. Sürekli ve birebir bir $\mathbb{R}^2 \to \mathbb{R}^2$ dönüşümünün görüntüsü $\mathbb{H}^2$ kapalı yarı düzlemi olabilir mi?
:::
