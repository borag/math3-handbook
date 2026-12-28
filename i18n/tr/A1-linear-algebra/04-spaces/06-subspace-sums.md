---
title: Toplamlar ve kesişimler
source: content/A1-linear-algebra/04-spaces/06-subspace-sums.md
source_hash: "e8165369"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör uzayının iki alt uzayından yeni alt uzaylar kurabiliriz. Kesişimleri bir alt uzaydır. Vektörlerinin toplamlarından oluşan küme de bir alt uzaydır. Birleşim ise genel olarak bir alt uzay değildir. Bu kısım toplamı ve kesişimi inceler. Ayrıca toplamdaki her vektörün iki parçasına yalnızca tek yolla ayrıldığı durumu inceler.

::: definition def:subspace-sum (İki alt uzayın toplamı)
$U$ ve $W$, bir $V$ vektör uzayının alt uzayları olsun. $U$ ile $W$'nin toplamı, yani bu **iki alt uzayın toplamı** (sum of two subspaces), şu kümedir:
$$ U + W = \{\, \mathbf{u} + \mathbf{w} : \mathbf{u} \in U, \ \mathbf{w} \in W \,\}. $$
:::

::: lean def:subspace-sum
:::

$U \cap W$ kesişimi, hem $U$ içinde hem $W$ içinde bulunan vektörlerin kümesidir.

::: proposition prop:sum-intersection (Toplam ve kesişim)
$U$ ve $W$, bir $V$ vektör uzayının alt uzayları olsun. O zaman $U + W$ ve $U \cap W$, $V$'nin alt uzaylarıdır. $U + W$ toplamı, $U$ ve $W$'yi içeren en küçük alt uzaydır. $U \cap W$ kesişimi ise ikisinin de içinde kalan en büyük alt uzaydır.
:::

::: proof
@thm:subspace-test teoremini kullanırız. Toplam $\mathbf{0} = \mathbf{0} + \mathbf{0}$ vektörünü içerir. Toplamın iki vektörü için
$$ (\mathbf{u}_1 + \mathbf{w}_1) + (\mathbf{u}_2 + \mathbf{w}_2) = (\mathbf{u}_1 + \mathbf{u}_2) + (\mathbf{w}_1 + \mathbf{w}_2), \qquad c(\mathbf{u}_1 + \mathbf{w}_1) = c\mathbf{u}_1 + c\mathbf{w}_1 , $$
bu eşitlikler 1, 2 ve 7. kurallardan gelir. Ayrıca $\mathbf{u}_1 + \mathbf{u}_2$ ve $c\mathbf{u}_1$ vektörleri $U$ içindedir, $\mathbf{w}_1 + \mathbf{w}_2$ ve $c\mathbf{w}_1$ vektörleri ise $W$ içindedir. Demek ki $U + W$ bir alt uzaydır. Toplam, $U$'nun her $\mathbf{u} = \mathbf{u} + \mathbf{0}$ vektörünü ve $W$'nin her $\mathbf{w} = \mathbf{0} + \mathbf{w}$ vektörünü içerir. $U$ ve $W$'yi içeren bir $X$ alt uzayı, testin 2. koşulu gereği her $\mathbf{u} + \mathbf{w}$ toplamını içerir. Bu yüzden $U + W \subseteq X$ olur.

Kesişim, ikisinde de bulunan $\mathbf{0}$ vektörünü içerir. $\mathbf{v}_1$ ve $\mathbf{v}_2$ vektörleri hem $U$ içinde hem $W$ içindeyse, $U$ bir alt uzay olduğu için $\mathbf{v}_1 + \mathbf{v}_2$ ve $c\mathbf{v}_1$ vektörleri $U$ içindedir. Aynı nedenle $W$ içindedir. Demek ki $U \cap W$ bir alt uzaydır. Hem $U$ hem $W$ içinde kalan bir alt uzay, kesişimin tanımı gereği $U \cap W$ içinde kalır.
:::

::: lean prop:sum-intersection
:::

Germeler için toplamı tarif etmek kolaydır. $\operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k) + \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_l)$ içindeki bir vektör, $\mathbf{u}_i$ vektörlerinin bir doğrusal bileşimi ile $\mathbf{w}_j$ vektörlerinin bir doğrusal bileşiminin toplamıdır. Bu da birleştirilmiş listenin bir doğrusal bileşimidir. Yani
$$ \operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k) + \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_l) = \operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k, \mathbf{w}_1, \dots, \mathbf{w}_l). $$ {#eq:sum-of-spans}
Özellikle $\mathbb{R}^3$ içinde $U = \operatorname{span}(\mathbf{u})$ ve $W = \operatorname{span}(\mathbf{w})$ doğrularının toplamı $\operatorname{span}(\mathbf{u}, \mathbf{w})$ olur. Vektörlerden hiçbiri ötekinin katı değilse, bu toplam @fig:sum-of-lines içindeki gibi iki doğruyu da içeren, orijinden geçen düzlemdir.

::: figure fig:sum-of-lines {fig=a1-sum-of-lines width=0.7}
$\mathbb{R}^3$ içinde orijinden geçen $U$ ve $W$ doğrularının toplamı, ikisini de içeren düzlemdir. Düzlemin her $\mathbf{u} + \mathbf{w}$ vektörü, $U$'dan bir vektör ile $W$'den bir vektörün toplamıdır.
:::

Kesişimler denklemlerden gelir. $U$ ve $W$ homojen doğrusal denklemlerle veriliyorsa, $U \cap W$ bütün denklemlerin birlikte verdiği kümedir. Matrislerle $N(A) \cap N(B) = N\left(\begin{bmatrix} A \\ B \end{bmatrix}\right)$ olur. Sağdaki matrisin satırları önce $A$'nın, sonra $B$'nin satırlarıdır.

::: example ex:two-planes (İki düzlem bir doğruda kesişir)
$\mathbb{R}^3$ içinde $U$, $x + y + z = 0$ düzlemi ve $W$, $x - y = 0$ düzlemi olsun. Bir vektör iki denklemi de sağlıyorsa $U \cap W$ içindedir. İkinci denklem $y = x$ verir, sonra birinci denklem $z = -2x$ verir. Yani
$$ U \cap W = \{\, (x, x, -2x) : x \in \mathbb{R} \,\} = \operatorname{span}((1, 1, -2)) , $$
bu da @fig:intersection-planes içindeki doğrudur. $U + W$ toplamı $\mathbb{R}^3$'ün tamamıdır. $U$'nun $(1, -1, 0)$ vektörü $W$ içinde değildir. Bu yüzden $U + W$, $W$ düzleminden daha büyük bir alt uzaydır. @rem:subspaces-of-r3 gereğince böyle tek alt uzay $\mathbb{R}^3$'tür.
:::

::: figure fig:intersection-planes {fig=a1-intersection-planes width=0.7}
$x + y + z = 0$ ve $x - y = 0$ düzlemleri, $(1, 1, -2)$ vektörünün gerdiği doğruda kesişir. İşaretli nokta $\tfrac12 (1, 1, -2)$ noktasıdır.
:::

$U \cup W$ birleşimi genel olarak bir alt uzay değildir. @fig:subspace-or-not içindeki (c) panelinde iki eksenin birleşimi testin 2. koşulunu sağlamaz. Aslında iki alt uzayın birleşimi, ancak biri ötekini içerdiğinde bir alt uzaydır (@exr:union-of-two). $U + W$ toplamı, birleşimin yerini alan alt uzaydır: birleşimi içeren en küçük alt uzaydır.

## Direkt toplamlar

$U + W$ içindeki her vektör bir $\mathbf{u} + \mathbf{w}$ toplamıdır, ama iki parça tek olmak zorunda değildir. $\mathbb{R}^3$ içinde orijinden geçen ve bir doğruda kesişen iki düzlem alın. Bu doğru üzerindeki bir $\mathbf{v}$ vektörü hem $\mathbf{v} + \mathbf{0}$ hem de $\mathbf{0} + \mathbf{v}$ olarak yazılır. İki yazılışta da birinci terim birinci düzlemde, ikinci terim ikinci düzlemdedir. Parçaların tek olduğu toplamlar bir ada layıktır.

::: definition def:direct-sum-two (İki alt uzayın direkt toplamı)
$U$ ve $W$, bir $V$ vektör uzayının alt uzayları olsun. $U + W$ içindeki her vektör, $U$ içindeki bir $\mathbf{u}$ ile $W$ içindeki bir $\mathbf{w}$ için yalnızca tek yolla $\mathbf{u} + \mathbf{w}$ biçiminde yazılıyorsa, toplam direkttir. Bu durumda toplamı $U \oplus W$ ile yazarız. Toplam direktse ve $U + W = V$ ise, $V$ uzayı $U$ ile $W$'nin **direkt toplam**ıdır (direct sum) deriz ve $V = U \oplus W$ yazarız.
:::

::: lean def:direct-sum-two
:::

Aşağıdaki teorem, her ayrışmanın tekliğini tek bir alt uzay üzerinde bir teste çevirir.

::: theorem thm:direct-sum-criterion (Direkt toplam ölçütü)
$U$ ve $W$, bir $V$ vektör uzayının alt uzayları olsun. $U + W$ toplamı ancak ve ancak $U \cap W = \{\mathbf{0}\}$ ise direkttir. Dolayısıyla ancak ve ancak $U \cap W = \{\mathbf{0}\}$ ve $U + W = V$ ise $V = U \oplus W$ olur.
:::

::: proof
Toplamın direkt olduğunu varsayalım ve $\mathbf{v}$, $U \cap W$ içinde olsun. O zaman $\mathbf{v} = \mathbf{v} + \mathbf{0}$ yazılır; burada $\mathbf{v}$ vektörü $U$ içinde, $\mathbf{0}$ vektörü $W$ içindedir. Ayrıca $\mathbf{v} = \mathbf{0} + \mathbf{v}$ yazılır; burada $\mathbf{0}$ vektörü $U$ içinde, $\mathbf{v}$ vektörü $W$ içindedir. İki ayrışma aynı olmalıdır, bu yüzden $\mathbf{v} = \mathbf{0}$ olur.

Şimdi $U \cap W = \{\mathbf{0}\}$ olsun ve $\mathbf{u}_1 + \mathbf{w}_1 = \mathbf{u}_2 + \mathbf{w}_2$ olsun; burada $\mathbf{u}_1$ ile $\mathbf{u}_2$ vektörleri $U$ içinde, $\mathbf{w}_1$ ile $\mathbf{w}_2$ vektörleri $W$ içindedir. O zaman
$$ \mathbf{u}_1 - \mathbf{u}_2 = \mathbf{w}_2 - \mathbf{w}_1 . $$
Sol taraf $U$ içinde, sağ taraf $W$ içindedir. Bu yüzden ikisi de $U \cap W$ içindedir ve $\mathbf{0}$'a eşittir. Dolayısıyla $\mathbf{u}_1 = \mathbf{u}_2$ ve $\mathbf{w}_1 = \mathbf{w}_2$ olur. Teoremin ikinci cümlesi birinci cümleden ve tanımdan çıkar.
:::

::: example ex:direct-sums (Direkt toplamlar)
1. $\mathbb{R}^2$ içinde orijinden geçen iki farklı doğru. $U = \operatorname{span}((1, 0))$ ve $W = \operatorname{span}((1, 1))$ için, ikisinde de bulunan bir $t(1, 0) = s(1, 1)$ vektöründe ikinci elemandan $s = 0$, sonra $t = 0$ bulunur. Yani $U \cap W = \{\mathbf{0}\}$ olur. Her $(x, y)$ vektörü $(x - y)(1, 0) + y(1, 1)$ biçimindedir. Bu yüzden $U + W = \mathbb{R}^2$ ve $\mathbb{R}^2 = U \oplus W$ olur.
2. $\mathbb{R}^3$ içinde $xy$-düzlemi ve $z$-ekseni: $(x, y, z) = (x, y, 0) + (0, 0, z)$ olur ve ikisinde de yalnızca $\mathbf{0}$ bulunur. Yani $\mathbb{R}^3$, bir düzlemin ve bir doğrunun direkt toplamıdır.
3. Simetrik ve çarpık simetrik matrisler. @exr:symmetric-split gereğince her kare matris $A = \tfrac12(A + A^{\mathsf T}) + \tfrac12(A - A^{\mathsf T})$ biçimindedir: bir simetrik matris ile bir çarpık simetrik matrisin toplamı. İkisi de olan bir matris için $A = A^{\mathsf T} = -A$ olur, yani $A = 0$ olur. Dolayısıyla $\mathbb{R}^{n \times n}$, simetrik ve çarpık simetrik matrislerin direkt toplamıdır.
4. Çift ve tek fonksiyonlar. $\mathcal{F}(\mathbb{R})$ içindeki bir $f$ fonksiyonu, her $x$ için $f(-x) = f(x)$ ise çift, $f(-x) = -f(x)$ ise tektir. Her iki tür de alt uzay oluşturur ve
$$ f(x) = \frac{f(x) + f(-x)}{2} + \frac{f(x) - f(-x)}{2} $$
ifadesi $f$'yi bir çift kısma ve bir tek kısma ayırır. Hem çift hem tek olan bir fonksiyon için $f(x) = f(-x) = -f(x)$ olur, yani fonksiyon 0'dır. Böylece $\mathcal{F}(\mathbb{R})$, çift ve tek fonksiyonların direkt toplamıdır. $f(x) = e^x$ için iki parça $\tfrac12(e^x + e^{-x})$ ve $\tfrac12(e^x - e^{-x})$ olur.
:::

3\. ve 4. örneklerin örüntüsü aynıdır. İki kez uygulandığında başlangıca dönen bir işlem, burada devrik alma ve $x \mapsto -x$ değişimi, uzayı koruduğu vektörlere ve işaretini değiştirdiği vektörlere ayırır. @exr:even-odd bu örüntüyü daha ileri götürür.

::: pitfall pit:three-lines
Üç ya da daha fazla alt uzay için, herhangi ikisinin yalnızca $\mathbf{0}$'da kesişmesi yetmez. $\mathbb{R}^2$ içinde $(1, 0)$, $(0, 1)$ ve $(1, 1)$ vektörlerinden geçen doğruların ikişer ikişer kesişimi yalnızca $\mathbf{0}$'dır. Yine de
$$ (1, 0) + (0, 1) + (-1, -1) = \mathbf{0} = \mathbf{0} + \mathbf{0} + \mathbf{0} $$
eşitliği, $\mathbf{0}$'ı üç doğrudan alınan vektörlerin toplamı olarak iki yolla yazar. Çok sayıda alt uzay için doğru koşul, Bölüm 5'teki doğrusal bağımsızlığı kullanır.
:::

Bu kitabın Lean kütüphanesi $U + W$'yi, metindeki gibi toplamlar kümesi olarak tanımlar ve bunun Mathlib'deki `U ⊔ W` supremumuna eşit olduğunu ispatlar. Mathlib, $U \cap W$ için `U ⊓ W`, $\{\mathbf{0}\}$ için `⊥` ve $V = U \oplus W$ için `IsCompl U W` yazar. Bağlı teorem, @thm:direct-sum-criterion teoreminin iki kısmını da bu terimlerle ispatlar.

::: lean thm:direct-sum-criterion
:::

::: check chk:sums
1. $\mathbb{R}^3$ içinde $U$, $x$-ekseni ve $W$, $z = 0$ düzlemi olsun. $U + W$ ve $U \cap W$ nedir? Toplam direkt midir?
2. $\mathcal{P}_2$ içinde $U$ sabit polinomları, $W$ ise $p(0) = 0$ olan polinomları içersin. $\mathcal{P}_2 = U \oplus W$ olduğunu gösterin.
3. $(3, 1)$ vektörünü, $\operatorname{span}((1, 0))$ içindeki bir vektör ile $\operatorname{span}((1, 1))$ içindeki bir vektörün toplamı olarak ayırın.
:::
