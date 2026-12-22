---
title: Topolojik gruplar ve yörünge uzayları
source: content/G1-topology/03-subspaces-products-quotients/05-spq-groups.md
source_hash: "761708cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pek çok uzay bir grup işlemi taşır ve bu işlem süreklidir. Doğru, sayıları toplar, birim karmaşık sayılardan oluşan çember onları çarpar, tersinir $n \times n$ matrisler de çarpılır. Çarpım uzayları, işlemin sürekliliğinin ne anlama geldiğini söylememizi sağlar.

::: definition def:spq-topological-group (Topolojik grup)
Üzerinde bir topoloji olan bir $G$ grubunda $G \times G \to G$, $(g, h) \mapsto g h$ çarpma işlemi çarpım topolojisi için sürekliyse ve $G \to G$, $g \mapsto g^{-1}$ ters alma dönüşümü sürekliyse, $G$'ye **topolojik grup** (topological group) denir.
:::

::: lean def:spq-topological-group
:::

Örnekler şunlardır: $(\mathbb{R}^n, +)$, çarpma altında sıfırdan farklı gerçek sayılar, çarpma altında $S^1 = \{ z \in \mathbb{C} : |z| = 1 \}$ çemberi ve $\mathbb{R}^{n^2}$ uzayının alt uzayı olarak tersinir matrislerin oluşturduğu $GL_n(\mathbb{R})$ grubu. $GL_n(\mathbb{R})$ içinde bir çarpımın elemanları, çarpanların elemanlarının polinomlarıdır; tersin elemanları da polinomların, sıfır olmayan determinanta oranlarıdır. Her grup, ayrık topolojiyle bir topolojik gruptur. Bir topolojik grubun alt grubu, alt uzay topolojisiyle yine bir topolojik gruptur. Bu, @thm:spq-subspace-universal sonucundan çıkar.

$g \in G$ için $x \mapsto g x$ sol ötelemesi süreklidir, çünkü $x \mapsto (g, x)$ ile çarpmanın bileşkesidir. Tersi $g^{-1}$ ile ötelemedir, bu yüzden $G$'nin bir homeomorfizmasıdır. Bu dönüşüm birim eleman $e$'yi $g$'ye götürür. Dolayısıyla bir topolojik grup her noktasının yakınında aynı görünür: $g$'nin komşulukları, $N$ kümesi $e$'nin bir komşuluğu olmak üzere $g N$ kümeleridir.

Her $g \in G$, $e \cdot x = x$ ve $(g h) \cdot x = g \cdot (h \cdot x)$ olmak üzere $X$'in bir $x \mapsto g \cdot x$ homeomorfizmasını verdiğinde, $G$ grubu $X$ uzayı üzerinde homeomorfizmalarla etki eder. $G \cdot x = \{ g \cdot x : g \in G \}$ yörüngeleri, $x \sim g \cdot x$ bağıntısının sınıflarıdır.

::: definition def:spq-orbit-space (Yörünge uzayı)
Bir $G$ grubu bir $X$ uzayı üzerinde homeomorfizmalarla etki etsin. Bölüm topolojisiyle birlikte yörüngelerin kümesine **yörünge uzayı** (orbit space) denir ve $X/G$ ile gösterilir.
:::

::: lean def:spq-orbit-space
:::

Bir yörünge uzayının bölüm dönüşümü, genel bölüm dönüşümlerinde bulunmayan bir özelliğe sahiptir.

::: proposition prop:spq-orbit-open (Yörünge dönüşümü açıktır)
$G$, $X$ üzerinde homeomorfizmalarla etki etsin. $q \colon X \to X/G$ bölüm dönüşümü açıktır.
:::

::: proof
$U$, $X$'te açık olsun. $U$ ile kesişen yörüngelerin birleşimi $q^{-1}(q(U)) = \bigcup_{g \in G} g \cdot U$'dur. Her $x \mapsto g \cdot x$ bir homeomorfizma olduğundan bu, açık kümelerin birleşimidir. Böylece $q(U)$, $X/G$'de açıktır.
:::

::: lean prop:spq-orbit-open
:::

İlk örnek yine çemberdir. $\mathbb{Z}$ grubu, $\mathbb{R}$ üzerinde $x \mapsto x + n$ ötelemeleriyle etki eder ve yörünge uzayı $\mathbb{R}/\mathbb{Z}$'dir.

::: example ex:spq-r-mod-z (R/Z olarak çember)
$\mathbb{R}$'den $S^1$ üzerine giden $e(t) = (\cos 2\pi t, \sin 2\pi t)$ dönüşümü süreklidir ve ancak ve ancak $t - t' \in \mathbb{Z}$ ise $e(t) = e(t')$ olur. Dönüşüm açıktır: uzunluğu $1$'den kısa her açık aralığı bir açık yaya götürür ve $\mathbb{R}$'nin her açık kümesi böyle aralıkların birleşimidir. Böylece @prop:spq-closed-surjection gereğince $e$ bir bölüm dönüşümüdür ve @thm:spq-quotient-universal gereğince $\mathbb{R}/\mathbb{Z} \cong S^1$ olur. $\mathbb{Z}^2$ grubu $\mathbb{R}^2$ üzerinde ötelemelerle etki eder ve aynı yolla $\mathbb{R}^2/\mathbb{Z}^2 \cong S^1 \times S^1$ olur; bu simittir.
:::

Projektif uzaylar, $S^n \subseteq \mathbb{R}^{n+1}$ küresi üzerinde $x \mapsto -x$ ile etki eden $\{ 1, -1 \}$ grubundan gelir. $\mathbb{R}P^n = S^n/\{ \pm 1 \}$ yörünge uzayı, $n$ boyutlu gerçek projektif uzaydır. Her $\{ x, -x \}$ yörüngesi, orijinden geçen bir doğrunun küreyi kestiği iki noktadır. Bu yüzden $\mathbb{R}P^n$, $\mathbb{R}^{n+1}$'in orijininden geçen doğruların uzayıdır. $n = 1$ için birim karmaşık sayıların $z \mapsto z^2$ dönüşümü tam da $z$ ile $-z$'yi yapıştırır ve $\mathbb{R}P^1 \cong S^1$ verir. $n = 2$ için, @exr:spq-projective-plane alıştırması gereğince, @fig:spq-gluing-words içindeki projektif düzlemi elde ederiz.

Bir $G$ topolojik grubunun bir $H$ alt grubu, $G$ üzerinde $h \cdot x = x h^{-1}$ ile, yani sağ ötelemeyle etki eder. Yörüngeler $x H$ yan kümeleridir ve yörünge uzayı $G/H$ yan küme uzayıdır. Bölüm dönüşümü @prop:spq-orbit-open gereğince açıktır. $G/H$ uzayı kötü davranabilir: $\mathbb{R}/\mathbb{Q}$ aşikâr topolojiye sahiptir (@exr:spq-r-mod-q). $H$ kapalı olduğunda $G/H$'nin iki noktasının ayrık komşulukları vardır (@exr:spq-closed-subgroup).

::: check chk:spq-groups
1. $(\mathbb{Z}, +)$ grubunun sonlu tümleyenler topolojisiyle bir topolojik grup olmadığını gösterin. $(m, n) \mapsto m + n$ dönüşümünü ve $\mathbb{Z} \setminus \{ 0 \}$ açık kümesini kullanın.
2. $\{ 1, -1 \}$ grubu $\mathbb{R}$ üzerinde $x \mapsto -x$ ile etki eder. $\mathbb{R}/\{ \pm 1 \}$ uzayının $[0, \infty)$'a homeomorf olduğunu gösterin.
3. $G$ bir topolojik grup ve $U$, $G$'de açık olsun. Her $A \subseteq G$ için $U A = \{ u a : u \in U, a \in A \}$ kümesinin açık olduğunu gösterin.
:::
