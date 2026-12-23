---
title: $C^k$ ve $C^\infty$ sınıfları
source: content/N2-multivariable-calculus/06-higher-derivatives/03-hder-classes.md
source_hash: "b5d5d104"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de tek değişkenli bir fonksiyon, $k$ tane türevi varsa ve sonuncusu sürekliyse $C^k$ sınıfındandır (@def:class-ck). Birden çok değişkende kısmi türevleri sayarız. $f$ fonksiyonunun $k$. mertebeden bir kısmi türevi, $\partial_{i_k} \cdots \partial_{i_2} \partial_{i_1} f$ fonksiyonudur. Burada önce $x_{i_1}$'e göre, sonra $x_{i_2}$'ye göre türev alırsınız ve böyle devam edersiniz; $i_1, \dots, i_k$ indisleri $1$ ile $n$ arasındadır. $n$ değişkenli bir fonksiyonun, varsa, $k$. mertebeden $n^k$ tane böyle türevi vardır.

::: definition def:class-ck-rn (Bir açık küme üzerinde $C^k$ sınıfları)
$U \subseteq \mathbb{R}^n$ açık olsun ve $k \ge 0$ bir tam sayı olsun. Bir $f \colon U \to \mathbb{R}$ fonksiyonunun mertebesi en çok $k$ olan bütün kısmi türevleri varsa ve $U$ üzerinde sürekliyse, $f$ fonksiyonu $U$ üzerinde $C^k$ sınıfındandır. Her $k$ için $C^k$ sınıfındaysa $C^\infty$ sınıfındandır ya da pürüzsüzdür. Bir $\mathbf{f} \colon U \to \mathbb{R}^m$ dönüşümünün her bileşeni $C^k$ sınıfındaysa dönüşüm de $C^k$ sınıfındandır. Bu fonksiyonların kümesini $C^k(U)$ ile yazarız.
:::

::: lean def:class-ck-rn
:::

$k = 0$ için sınıf, sürekli fonksiyonlardan oluşur. $k = 1$ için sınıf, @def:class-c1-rn ile verilen sınıftır. $C^1$ sınıfındaki her fonksiyon türevlenebilirdir (@thm:c1-implies-differentiable) ve türevlenebilir bir fonksiyon süreklidir. Bu, $k - 1$. mertebeden kısmi türevlere uygulandığında, sınıfların tek değişkendeki gibi bir merdiven oluşturduğunu gösterir:
$$ C^\infty(U) \subseteq \dots \subseteq C^2(U) \subseteq C^1(U) \subseteq C^0(U) . $$

::: example ex:hder-classes-examples (Sınıflara örnekler)
1. $x_1, \dots, x_n$ değişkenlerinde bir polinom $\mathbb{R}^n$ üzerinde pürüzsüzdür: bir polinomun her kısmi türevi bir polinomdur.
2. $e^x \cos y$ fonksiyonu $\mathbb{R}^2$ üzerinde pürüzsüzdür, çünkü her kısmi türevi $\pm e^x \cos y$ ya da $\pm e^x \sin y$ biçimindedir.
3. @ex:hder-peano-counterexample örneğindeki fonksiyon $C^1$ sınıfındandır ama $\mathbb{R}^2$ üzerinde $C^2$ sınıfında değildir, çünkü $f_{xy}$ orijinde sürekli değildir.
4. $\lVert \mathbf{x} \rVert$ normu, pozitif bir polinomun karekökü olduğu $\mathbb{R}^n \setminus \{\mathbf{0}\}$ üzerinde pürüzsüzdür. $\mathbf{0}$ noktasında türevlenebilir değildir.
:::

N1'deki toplam, çarpım ve bileşke kuralları burada da geçerlidir.

::: proposition prop:hder-ck-rules (Toplamlar, çarpımlar ve bileşkeler)
$k \ge 0$ ya da $k = \infty$ olsun ve $U \subseteq \mathbb{R}^n$ açık olsun.

1. $f, g \colon U \to \mathbb{R}$ fonksiyonları $C^k$ sınıfındaysa $f + g$ ve $fg$ de $C^k$ sınıfındandır. $g \ne 0$ olan yerde $f/g$ de öyledir.
2. $\mathbf{f} \colon U \to \mathbb{R}^m$ dönüşümü $C^k$ sınıfındaysa, $V \subseteq \mathbb{R}^m$ açık ve $\mathbf{f}(U) \subseteq V$ ise ve $\mathbf{g} \colon V \to \mathbb{R}^p$ dönüşümü $C^k$ sınıfındaysa, $\mathbf{g} \circ \mathbf{f}$ de $C^k$ sınıfındandır.
:::

::: proof
$k$ üzerinden tümevarım kullanırız. $k = \infty$ durumu sonlu durumlardan çıkar. $k = 0$ için önermeler, sürekli fonksiyonlara ilişkin kurallardır (@prop:top-continuity-rules). $k \ge 1$ olsun ve önermelerin $k - 1$ için geçerli olduğunu varsayalım.

1. Kısmi türevler, N1'in $x_i$ değişkenindeki kurallarına göre $\partial_i(f + g) = \partial_i f + \partial_i g$ ve $\partial_i(fg) = (\partial_i f) g + f (\partial_i g)$ olur. Sağdaki fonksiyonlar, $C^{k-1}$ sınıfındaki fonksiyonların toplamları ve çarpımlarıdır. Bu yüzden tümevarım hipotezine göre $C^{k-1}$ sınıfındandırlar. Böylece $f + g$ ve $fg$ fonksiyonlarının her $\partial_i$ türevi $C^{k-1}$ sınıfındadır. Bu da $f + g$ ve $fg$ fonksiyonlarının $C^k$ sınıfında olduğu anlamına gelir. Oran için, $1/g$ fonksiyonu $g$ ile $t \ne 0$ üzerinde pürüzsüz olan $t \mapsto 1/t$ fonksiyonunun bileşkesidir ve 2. madde uygulanır.
2. Klasik biçimdeki zincir kuralına göre (@eq:chain-classical), her $g_l \circ \mathbf{f}$ bileşeninin kısmi türevleri şöyledir:
$$ \partial_i (g_l \circ \mathbf{f}) = \sum_{q=1}^{m} \big( (\partial_q g_l) \circ \mathbf{f} \big) \, \partial_i f_q . $$
Burada $\partial_q g_l$, $V$ üzerinde $C^{k-1}$ sınıfındadır ve $\mathbf{f}$ de $C^{k-1}$ sınıfındadır. Bu yüzden $(\partial_q g_l) \circ \mathbf{f}$ tümevarım hipotezine göre $C^{k-1}$ sınıfındandır. $\partial_i f_q$ fonksiyonları $C^{k-1}$ sınıfındadır. $k - 1$ için 1. madde gereğince çarpımların toplamı $C^{k-1}$ sınıfındadır. Dolayısıyla $g_l \circ \mathbf{f}$ fonksiyonu $C^k$ sınıfındandır.
:::

::: lean prop:hder-ck-rules
:::

$C^k$ sınıfındaki fonksiyonlarda türev alma sırası, $k$'ye kadar her mertebede önemli değildir.

::: proposition prop:hder-order-free (Kısmi türevlerin sırası) {lean="none: Mathlib has the symmetry of second derivatives, but not the result for partial derivatives of higher order"}
$f$, $k \ge 2$ olmak üzere açık bir $U \subseteq \mathbb{R}^n$ kümesi üzerinde $C^k$ sınıfında olsun. O zaman $m \le k$ mertebeli bir $\partial_{i_m} \cdots \partial_{i_1} f$ kısmi türevi, yalnızca $1, \dots, n$ indislerinin her birinin $i_1, \dots, i_m$ arasında kaç kez geçtiğine bağlıdır. İndislerin sırasına bağlı değildir.
:::

::: proof
İndislerin her sırası, diğer her sıradan iki komşunun sonlu sayıda yer değiştirmesiyle elde edilir. Bu yüzden tek bir yer değiştirmenin türevi değiştirmediğini göstermek yeter. İndislerin $p$ ve $p + 1$ yerlerindeki yer değiştirmesi $\partial_{i_{p+1}} \partial_{i_p} g$ ifadesini $\partial_{i_p} \partial_{i_{p+1}} g$ ifadesine çevirir. Burada $g = \partial_{i_{p-1}} \cdots \partial_{i_1} f$ fonksiyonu, $k - p + 1 \ge 2$ olmak üzere $C^{k - p + 1}$ sınıfındadır. $g$'nin ikinci mertebeden kısmi türevleri sürekli olduğu için bu ikisi @thm:schwarz gereğince eşittir. Kalan $\partial_{i_m} \cdots \partial_{i_{p+2}}$ türevleri de sonra eşit fonksiyonlara uygulanır.
:::

Yani iki değişkenli $C^k$ sınıfında bir fonksiyonun, $m \le k$ mertebeden en çok $m + 1$ farklı kısmi türevi vardır: $x$'e göre alınan türev sayısı $j$ olmak üzere her $j$ için bir tane, $y$'ye göre $m - j$ türevle birlikte. @sec:hder-multi-index kısmında bunlar $n$ değişkende sayılır.

::: check chk:hder-classes
1. $f(x, y) = |x| y$ fonksiyonu $\mathbb{R}^2$ üzerinde $C^1$ sınıfında mıdır? $x > 0$ yarı düzleminde $C^1$ sınıfında mıdır?
2. $f$, $\mathbb{R}^2$ üzerinde $C^3$ sınıfında olsun. $f$'nin 3. mertebeden farklı kısmi türevlerini sıralayın.
:::
