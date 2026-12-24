---
title: Kendileriyle kesişen eğriler
source: content/G9-differential-topology/03-intersection-mod-2/04-mint-self.md
source_hash: "6c126449"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eğriyi biraz yana itin. Düzlemde itilen eğri ilk eğriyle kesişmez. Möbius şeridinde ise onunla kesişmemesi olanaksızdır. $S \cdot S$ sayısı bunu ölçer ve projektif düzlemde bir doğru için bu sayı $1$'dir.

## Kesitler ve kendisiyle kesişim

Bir $E \to B$ vektör demetinin sürekli bir $s$ kesiti $E$'nin içine bir dönüşümdür ve onun $B_0 \subset E$ sıfır kesitiyle buluşmalarını sayabiliriz. $s$, $b$ yakınında pürüzsüzse ve yerel bir çatıda $s$'nin bileşenlerinin $b$'deki türevi tersinirse, $s$'nin $b$ sıfırına *yozlaşmamış* denir. Bu, $s$'nin $b$'de $B_0$'a transversal olduğunu söyler.

::: lemma lem:mint-sections (Kesitlerin sıfırları) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$B$ sınırı olmayan kompakt bir manifold ve $E \to B$, rankı $\dim B$ olan pürüzsüz bir vektör demeti olsun.

1. $I_2(s, B_0)$ sayısı, $E$'nin bütün sürekli $s$ kesitleri için aynıdır. $s$'nin bütün sıfırları yozlaşmamışsa bu sayı, sıfırların sayısının paritesidir. Bir kesitin hiç sıfırı yoksa bu sayı $0$'dır.
2. $S$, sınırı olmayan bir $N$ manifoldunun sınırı olmayan kompakt bir altmanifoldu ve $\dim N = 2 \dim S$ olsun. O zaman $S \cdot S$, $\nu_S$ normal demeti için madde 1'deki sayıdır.
:::

::: proof
1. Sıfır kesiti $E$'nin kapalı bir alt kümesi ve $\dim B$ boyutlu bir altmanifoldudur; ayrıca $\dim E = 2 \dim B$. $(b, t) \mapsto (1 - t)s(b)$ homotopisi $s$'yi sıfır kesitine bağlar, bu yüzden bütün kesitler homotoptur. Şimdi @thm:mint-homotopy teoremini kullanalım ve $s$'nin kendisiyle sayalım.

2. @lem:trnv-compact-tube gereğince bir $c > 0$ ve $\nu_S$'nin $c$'den kısa vektörlerinden $S$'nin bir komşuluğu üzerine, $S$ üzerinde özdeşlik olan bir $e$ difeomorfizması vardır. Bu vektörlerin kümesine giden dönüşümler için @thm:trnv-homotopy gereğince $s_0$ sıfır kesiti, sıfır kesitine transversal olan bir $g$ dönüşümüne homotoptur. O zaman $e \circ g$, $S$'nin içerme dönüşümü olan $e \circ s_0$'a homotoptur. $S$'ye transversaldir ve $S$ üzerindeki noktaları, $g$'nin sıfır kesiti üzerindeki noktalarıdır. Demek ki her iki sayı da bu noktaların sayısının paritesidir.
:::

## Tek yanlı eğriler

::: definition def:mint-one-sided (Tek yanlı ve iki yanlı eğriler) {lean="none: Mathlib has no normal bundle of a submanifold"}
$C$, sınırı olmayan bir $N$ yüzeyinde $1$ boyutlu, sınırı olmayan, kompakt ve bağlantılı bir altmanifold olsun. $\nu_C$ normal demeti aşikârsa $C$'ye *iki yanlı eğri* denir. Değilse $C$'ye **tek yanlı eğri** (one-sided curve) denir.
:::

::: proposition prop:mint-one-sided (Bir sayı karar verir) {lean="none: Mathlib has no normal bundle of a submanifold"}
$C \subset N$, @def:mint-one-sided tanımındaki gibi olsun.

1. $C$ iki yanlıysa $C \cdot C = 0$ olur ve $C$'nin bir komşuluğu, $C$ eğrisi $S^1 \times \{0\}$'a karşılık gelecek şekilde $S^1 \times \mathbb{R}$'ye difeomorftur.
2. $C$ tek yanlıysa $C \cdot C = 1$ olur ve $C$'nin bir komşuluğu, $C$ sıfır kesitine karşılık gelecek şekilde @ex:vbd-mobius-band örneğindeki açık $E_1$ Möbius şeridine difeomorftur.
3. Yönlendirilebilir bir yüzeyde bu eğrilerin hepsi iki yanlıdır.
:::

::: proof
Eğri $S^1$'e difeomorftur. Bu yüzden $\gamma \colon \mathbb{R} \to C$, periyodu $2\pi$ olan bir parametreleme olsun. Bir metrik ve $\gamma(0)$'da $\nu_C$'nin bir $\mathbf{n}(0)$ birim vektörünü seçelim. $\nu_C$'nin her lifinde iki birim vektör vardır. Dolayısıyla $\gamma$ boyunca yalnız bir pürüzsüz $\mathbf{n}(t)$ devamı vardır ve bütün $t$ değerleri için aynı işaretle $\mathbf{n}(t + 2\pi) = \pm\mathbf{n}(t)$ olur.

İşaret $+$ ise $\mathbf{n}$, $\nu_C$'nin sıfırı olmayan bir kesitidir. Dolayısıyla $\nu_C$ aşikârdır ve @lem:mint-sections gereğince $C \cdot C = 0$ olur.

İşaret $-$ ise $[t, v] \mapsto v\,\mathbf{n}(t)$ bir $E_1 \to \nu_C$ izomorfizmasıdır. Şu formül bir kesit tanımlar:
$$ s(\gamma(t)) = \cos (t / 2)\,\mathbf{n}(t) $$ {#eq:mint-half-angle}
Çünkü $t$, $2\pi$ kadar arttığında her iki çarpan da işaret değiştirir. Bu kesitin $C$ üzerinde bir sıfırı vardır; bu sıfır $t = \pi$'dedir ve orada $\cos (t/2)$'nin türevi $-\frac12$'dir. Demek ki $C \cdot C = 1$ olur ve $\nu_C$ aşikâr değildir, çünkü aşikâr bir demetin sıfırı olmayan bir kesiti vardır.

Madde 1 ve 2'deki komşuluk, kısa vektörleri bütün vektörler üzerine götüren $v \mapsto v / \sqrt{1 - |v|^2/c^2}$ uzatmasından sonra, @lem:trnv-compact-tube ile verilen komşuluktur. Madde 3 için: @prop:stk-mobius gereğince $E_1$ yönlendirilebilir değildir ve yönlendirilebilir bir manifoldun açık bir alt kümesi yönlendirilebilirdir.
:::

@fig:mint-mobius içindeki (a) ve (b) iki işareti gösterir.

::: figure fig:mint-mobius {fig=g9-mint-mobius width=0.9}
Aynı işareti taşıyan kenarlar, oklar uyuşacak şekilde yapıştırılmıştır. (a) Bir Möbius şeridi, özü $C$ ve $C$'nin @eq:mint-half-angle ile itilmişi. Bir kez kesişirler. (b) Bir dairesel halka: burada itilmiş eğri özle kesişmez. (c) Kesilip açılmış $K$ Klein şişesi. Tek yanlı $A$ ve $A'$ eğrileri ayrıktır, $B$ ise iki yanlıdır.
:::

::: example ex:mint-klein (Klein şişesi)
$K = \mathbb{R}^2/G$, @ex:covr-klein örneğindeki Klein şişesi olsun; burada $G$, $a(x, y) = (x + 1, y)$ ve $b(x, y) = (-x, y + 1)$ ile üretilir. $A$, $x = 0$ doğrusunun görüntüsü olsun. Bu eğri $b$'nin bir adımından sonra kapanır ve $b$, $(1, 0)$ normal yönünü $(-1, 0)$'a çevirir. Demek ki $A$ tek yanlıdır ve $A \cdot A = 1$ olur. $x = \frac12$ doğrusunu $ab$ kendisine götürür ve $ab$ de normal yönü çevirir. Demek ki bu doğrunun $A'$ görüntüsü de tek yanlıdır ve $A$ ile kesişmez. $y = 0$ doğrusunun $B$ görüntüsü, $(0, 1)$ yönünü koruyan $a$'nın bir adımından sonra kapanır. Demek ki $B$ iki yanlıdır ve $B \cdot B = 0$ olur. $A$ ve $B$ eğrileri bir noktada kesişir, bu yüzden $A \cdot B = 1$ olur. @fig:mint-mobius içindeki (c) resmine bakın.
:::

## Projektif uzaylar

::: proposition prop:mint-projective (Doğrusal alt uzaylar) {lean="none: Mathlib has no smooth structure on real projective space"}
$V$ ve $W$, $\mathbb{R}^{n+1}$'in $\dim V + \dim W = n + 2$ koşulunu sağlayan doğrusal alt uzayları olsun. O zaman $P(V) \cdot P(W) = 1$ eşitliği $\mathbb{R}P^n$'de geçerlidir.
:::

::: proof
*Kesişim bir doğru ise.* $V \cap W = \mathbb{R}\mathbf{u}$ olsun. O zaman $V + W = \mathbb{R}^{n+1}$ olur ve $P(V)$ ile $P(W)$ yalnızca $\ell = \mathbb{R}\mathbf{u}$ noktasında kesişir. $\mathbb{R}P^n$'nin $\ell$'deki teğet uzayı $\mathbb{R}^{n+1}/\ell$'ye izomorftur; iki altmanifolda $V/\ell$ ve $W/\ell$ karşılık gelir. Bu ikisi onu gerer, bu yüzden sayı $1$'dir.

*Genel durum.* $\mathbf{u}, \mathbf{v}_1, \dots, \mathbf{v}_j$, $V \cap W$'nin bir tabanı olsun ve onu $\mathbf{v}_{j+1}, \dots, \mathbf{v}_k$ ile $V$'nin bir tabanına tamamlayalım. O zaman $\dim (V + W) = n + 1 - j$ olur. $\mathbf{w}_1, \dots, \mathbf{w}_j$, $V + W$'nin bir tümleyenini gersin. $0 \leq t \leq 1$ için $A_t \colon V \to \mathbb{R}^{n+1}$ doğrusal olsun ve şunları sağlasın:
$$ A_t\mathbf{v}_i = (1 - t)\mathbf{v}_i + t\mathbf{w}_i \quad (i \leq j) , \qquad A_t\mathbf{u} = \mathbf{u} , \quad A_t\mathbf{v}_i = \mathbf{v}_i \quad (i > j) . $$
$t > 0$ olsun. $A_t$, $V$'nin bir vektörünü $V + W$'nin içine gönderiyorsa bu vektörün $\mathbf{v}_1, \dots, \mathbf{v}_j$'deki katsayıları $0$'dır ve $A_t$ onu sabit bırakır. Demek ki $A_t$ birebirdir ve $A_1(V) \cap W = \mathbb{R}\mathbf{u}$ olur. Dolayısıyla $A_t$, içerme dönüşümünden $P(A_1 V)$ üzerine bir difeomorfizmaya, $P(V) \to \mathbb{R}P^n$ dönüşümlerinin bir homotopisini verir ve birinci durum uygulanır.
:::

Demek ki $\mathbb{R}P^2$'deki bir $L$ doğrusu için $L \cdot L = 1$ olur. Bu doğru tek yanlıdır ve ona homotop olan her kapalı eğri onunla kesişir. Ama $\mathbb{R}P^2 \setminus L$ afin düzlemdir ve bu düzlem bağlantılıdır. Genel olarak tek yanlı bir eğri, bağlantılı bir yüzeyi hiçbir zaman ayırmaz (@exr:mint-core-complement).

::: proposition prop:mint-bezout (Mod 2 Bézout teoremi) {lean="none: Mathlib has no intersection numbers of projective hypersurfaces"}
$p_1, \dots, p_n$, $x_0, \dots, x_n$ değişkenlerinde, dereceleri $d_1, \dots, d_n \geq 1$ olan homojen gerçek polinomlar olsun. $\mathbb{R}P^n$'deki her ortak sıfırda $p_1, \dots, p_n$'nin gradyanlarının doğrusal bağımsız olduğunu varsayalım. O zaman $\mathbb{R}P^n$'deki ortak sıfırların sayısı sonludur ve $d_1 d_2 \cdots d_n$ sayısına mod $2$ denktir.
:::

::: proof
$L_d$, $S^n \times \mathbb{R}$'de $(\mathbf{x}, v)$ ile $(-\mathbf{x}, (-1)^d v)$'yi özdeşleştirince ortaya çıkan, $\mathbb{R}P^n$ üzerindeki doğru demeti olsun. $d$ dereceli homojen bir $p$ için $p(-\mathbf{x}) = (-1)^d p(\mathbf{x})$ olur, bu yüzden $[\mathbf{x}] \mapsto [\mathbf{x}, p(\mathbf{x})]$, $L_d$'nin bir kesitidir. Dolayısıyla $p_1, \dots, p_n$, rankı $n$ olan $E = L_{d_1} \oplus \dots \oplus L_{d_n}$ demetinin bir $s$ kesitini verir. Bu kesitin sıfırları ortak sıfırlardır. Bir $\mathbf{x} \in S^n$ sıfırında Euler formülü $\mathbf{x} \cdot \nabla p_i(\mathbf{x}) = d_i p_i(\mathbf{x}) = 0$ verir. Demek ki bağımsız gradyanlar $S^n$'nin teğet uzayında bulunur ve sıfır yozlaşmamıştır. Böyle sıfırlar yalıtılmıştır ve $\mathbb{R}P^n$ kompakttır, bu yüzden sayıları sonludur.

@lem:mint-sections gereğince başka bir kesitle sayabiliriz. $d_i$ tek ise $p_i$ yerine $x_i$ alalım, $d_i$ çift ise $1$ sabitini alalım. Bir $d_i$ çift ise hiç sıfır yoktur. Hepsi tek ise yalnız bir sıfır, $x_1 = \dots = x_n = 0$, vardır; bu bir noktadır ve yozlaşmamıştır.
:::

::: example ex:mint-cubic-conic (Bir kübik ve bir konik)
$y = x^3$ ve $x^2 + y^2 = 1$ eğrilerinin homojen denklemleri $yz^2 = x^3$ ve $x^2 + y^2 = z^2$'dir. Sonsuzda, yani $z = 0$ için, ortak noktaları yoktur, çünkü $x = 0$ ve ardından $y = 0$ olur. Düzlemde $u = x^2$, $u + u^3 = 1$ denklemini sağlar. Sol taraf artandır, bu yüzden tek bir çözüm, $u \approx 0.6823$, ve iki nokta, $\pm(0.8260, 0.5636)$, vardır. Orada gradyanların determinantı $2x + 6x^2y = 2x(1 + 3x^4) \neq 0$'dır. Demek ki sayı $2 \equiv 3 \cdot 2$'dir. $6$ çözümün diğer $4$ tanesi karmaşıktır. @fig:mint-projective içindeki (c) iki noktayı gösterir.
:::

::: figure fig:mint-projective {fig=g9-mint-projective width=1.0}
Karşılıklı sınır noktaları yapıştırılmış bir disk olarak projektif düzlem. (a) İki doğru bir kez kesişir. (b) Bir doğru ve onun bükülerek itilmişi üç kez kesişir. (c) $y = x^3$ kübiği ve yarıçapı $1$ olan çember iki kez kesişir.
:::

::: example ex:mint-diagonal (Sabit noktalar)
$M$ sınırı olmayan kompakt bir manifold, $\Delta \subset M \times M$ köşegen ve $f \colon M \to M$ özdeşliğe homotop olsun. $x \mapsto (x, f(x))$ dönüşümü $\Delta$'nın içerme dönüşümüne homotoptur. Bu dönüşüm $\Delta$'ya ancak ve ancak $\operatorname{id} - df_x$ her $x$ sabit noktasında tersinir ise transversaldir. O zaman sabit noktaların sayısı $\Delta \cdot \Delta$'ya mod $2$ denktir.

$S^2$ için özdeşlikten farklı bir dönmenin böyle $2$ sabit noktası vardır, bu yüzden $\Delta \cdot \Delta = 0$ olur. $\mathbb{R}P^2$ için $\operatorname{diag}(1, 2, 3)$ matrisinin dönüşümünü alalım. Bu dönüşüm $\operatorname{diag}(1, 1 + t, 1 + 2t)$ aracılığıyla özdeşliğe homotoptur. Sabit noktaları üç koordinat eksenidir. Birincisinin yakınında $y/x$ ve $z/x$ koordinatlarında dönüşüm $\operatorname{diag}(2, 3)$'tür, diğerlerinde ise $\operatorname{diag}(\frac12, \frac32)$ ve $\operatorname{diag}(\frac13, \frac23)$'dir. Hiçbir özdeğer $1$ değildir, bu yüzden $\Delta \cdot \Delta = 1$ olur. Dolayısıyla özdeşliğe homotop olan her $\mathbb{R}P^2 \to \mathbb{R}P^2$ dönüşümünün bir sabit noktası vardır.
:::

::: check chk:mint-self
1. $\mathbb{R}P^2$'de bir çember bir diski sınırlıyor. Bu çember tek yanlı mıdır?
2. $\mathbb{R}P^2$'de iki gerçek kübik eğri transversal kesişiyor. Hiç ortak noktaları olmayabilir mi?
3. $E_1$ Möbius şeridinde, özle hiçbir noktada kesişmeyen ve bir diski sınırlamayan iki yanlı bir eğri bulun.
:::
