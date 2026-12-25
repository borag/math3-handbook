---
title: Herhangi bir halka üzerinde sol modüller
source: content/A6-modules/01-modules-over-rings/02-lmod-left.md
source_hash: "d783ddfa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bundan sonra bir $R$ halkası bir $1$ elemanına sahiptir ama değişmeli olmak zorunda değildir. Bu, A4, @def:rng-ring içindeki gibidir. Aklımızdaki halkalar $M_n(k)$ matrisleri, $\mathbb{H}$ kuaterniyonları ve bir vektör uzayının endomorfizmalarıdır. Bir modülün tanımı bir seçim ister: skalerler hangi yandan etki eder.

## Tanım

::: definition def:lmod-left-module (Sol modül)
$R$ bir halka olsun. $R$ üzerinde bir **sol modül** (left module), yani bir sol $R$-modül, bir $(M, +)$ değişmeli grubu ile $(r, m) \mapsto rm$ biçiminde yazılan bir $R \times M \to M$ çarpımından oluşur. Bu çarpım, her $r, s \in R$ ve $m, n \in M$ için şunları sağlar:

1. $r(m + n) = rm + rn$;
2. $(r + s)m = rm + sm$;
3. $(rs)m = r(sm)$;
4. $1m = m$.
:::

::: lean def:lmod-left-module
:::

Aksiyomlar, kelimesi kelimesine A4, @def:modh-module içindekilerdir. Yeni olan, $rs$ ile $sr$'nin farklı olabilmesidir ve 3. aksiyom sırayı belirler: $rs$ ile etki etmek için önce $s$ ile, sonra $r$ ile etki edin. İşaret kuralları aynı ispatla geçerlidir (A4, @prop:modh-signs). Halkanın bir ada ihtiyacı olduğunda ${}_R M$ yazarız. Aksini söylemedikçe bu kitapta “modül” sol modül demektir.

[[submodule|Alt modüller]], [[quotient-module|bölüm modülleri]] ve [[module-homomorphism|homomorfizmalar]] A4'teki gibi tanımlanır ve @sec:lmod-carry-over nelerin aktarıldığını kontrol eder. Bir $R$ halkası, soldan çarpmayla kendi üzerinde bir sol modüldür ve alt modülleri sol idealleridir. Sol idealler, her $r \in R$ için $rI \subseteq I$ olan $I$ alt gruplarıdır.

## Sütunlara etki eden matrisler

::: example ex:lmod-columns (Sütunlar, matrisler üzerinde bir modüldür)
$k$ bir cisim ve $R = M_n(k)$ olsun. $k^n$ sütunları bir sol $R$-modül oluşturur ve $Av$, bir matris ile bir sütunun çarpımıdır. 3. aksiyom, $(AB)v = A(Bv)$ birleşme özelliğidir. Alt modüller yalnızca $0$ ve $k^n$'dir. Gerçekten, $N$, $v \neq 0$ vektörü olan bir alt modül olsun. Her $w \in k^n$ için $Av = w$ olan bir $A$ matrisi vardır: $v_j \neq 0$ ise $j$. sütunu $w/v_j$ ve diğer sütunları $0$ olan matrisi alın. Böylece $w \in N$ ve $N = k^n$ olur.
:::

Aynı sütunlar daha küçük halkalar üzerinde de bir modüldür. Üst üçgen $2 \times 2$ matrislerin $T_2(k)$ halkası üzerinde $k^2$'nin alt modülleri $0$, $\langle e_1 \rangle$ ve $k^2$'dir, çünkü $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix} e_1 = ae_1$. $aI$ skaler matrislerinin alt halkası üzerinde ise bu, $k^2$ vektör uzayıdır ve $k$ sonsuz olduğunda sonsuz sayıda alt modülü vardır. Halka ne kadar küçükse alt modül o kadar çoktur.

$M_n(k)$ halkası da kendi üzerinde bir sol modüldür. Sütunları tek tek davranır: $A, X \in M_n(k)$ için $AX$'in $j$. sütunu, $A$ ile $X$'in $j$. sütununun çarpımıdır. Böylece $M_n(k)$, $n$ tane $L_1, \dots, L_n$ alt modülünün direkt toplamıdır. Burada $L_j$, $j$. sütunun dışında sıfır olan matrislerin kümesidir ve her $L_j$, $k^n$'nin bir kopyasıdır. Bunlar $M_n(k)$'nin sol idealleridir ve iki yanlı ideal değildir, çünkü sağdan çarpmak bir sütunu hareket ettirir.

## Grup cebiri

Sonlu bir grup, düzgün bir çokgenin dönmelerinin düzlemde etki etmesi gibi, vektör uzaylarına matrislerle etki eder. Tek bir halka bütün bu etkileri tutar.

::: definition def:lmod-group-algebra (Grup cebiri)
$G$ sonlu bir grup ve $k$ bir cisim olsun. **Grup cebiri** (group algebra) $k[G]$, $k$ üzerinde, tabanı $G$ olan vektör uzayıdır. Elemanları, $a_g \in k$ olmak üzere $\sum_{g \in G} a_g g$ biçimindeki formal toplamlardır. Çarpımı, $G$'nin çarpımını dağılma özellikleriyle genişletir:
$$ \Bigl(\sum_{g} a_g g\Bigr)\Bigl(\sum_{h} b_h h\Bigr) = \sum_{g, h} a_g b_h \, gh . $$
:::

::: lean def:lmod-group-algebra
:::

$G$'nin birim elemanı $k[G]$'nin $1$'idir ve $k$, $k[G]$ içinde $1$'in katları olarak yer alır. $k[G]$'nin birleşme özelliği $G$'ninkinden gelir, dolayısıyla $k[G]$, $k$ üzerinde $|G|$ boyutlu bir halkadır. Ancak ve ancak $G$ değişmeli ise değişmelidir. $C_n = \langle g \rangle$ devirli grubu için $x \mapsto g$ ile verilen $k[x] \to k[C_n]$ dönüşümü örtendir ve çekirdeği $(x^n - 1)$'dir, dolayısıyla $k[C_n] \cong k[x]/(x^n - 1)$.

::: proposition prop:lmod-group-action (Bir grup cebiri üzerindeki modüller) {lean="none: this library has only the direction from a representation to a module"}
$G$ sonlu bir grup ve $k$ bir cisim olsun. Bir sol $k[G]$-modül, $k$ üzerinde bir $V$ vektör uzayı ile bir $\rho: G \to \mathrm{GL}(V)$ grup homomorfizmasından oluşan yapıyla aynı şeydir. İki yapı $gv = \rho(g)v$ ve $\bigl(\sum a_g g\bigr)v = \sum a_g \rho(g)v$ ile ilişkilidir.
:::

::: proof
$V$ bir $k[G]$-modül olsun. $V$, $k \subseteq k[G]$ üzerinde bir vektör uzayıdır ve her $g$ doğrusal bir $\rho(g)$ dönüşümüyle etki eder, çünkü 1. aksiyomdan ve $k[G]$ içinde $ga = ag$ olmasından $g(av + w) = a(gv) + gw$ çıkar. 3. aksiyom $\rho(gh) = \rho(g)\rho(h)$ verir ve 4. aksiyom $\rho(1) = I$ verir. Böylece $\rho(g)\rho(g^{-1}) = I$ olur, her $\rho(g)$ tersinirdir ve $\rho$, $\mathrm{GL}(V)$ içine bir homomorfizmadır.

Tersine, $\rho$ verilsin ve $\bigl(\sum a_g g\bigr)v = \sum a_g \rho(g) v$ tanımlansın. 1, 2 ve 4. aksiyomlar açıktır. 3. aksiyom için dağılma özellikleri gereğince $g$ ve $h$ gibi iki taban elemanını almak yeterlidir ve bu durumda aksiyom $\rho(gh)v = \rho(g)\rho(h)v$ der.
:::

Bir $\rho: G \to \mathrm{GL}(V)$ homomorfizması, $G$'nin bir temsilidir. Bu, A8'in konusudur. Yani $G$'nin $k$ üzerindeki temsilleri $k[G]$-modüllerdir ve alt modüller, her $\rho(g)$'nin kendi içine gönderdiği alt uzaylardır.

::: example ex:lmod-group-modules (Küçük grup cebirleri üzerindeki modüller)
1. $C_2 = \{1, g\}$. Bir $k[C_2]$-modül, $T^2 = I$ olan bir $T = \rho(g)$ doğrusal dönüşümüyle birlikte bir $V$ vektör uzayıdır. $k = \mathbb{F}_2$ üzerinde, $T$ iki koordinatın yer değiştirmesi olmak üzere $k[C_2]$ modülünün kendisinin, $T$'nin sabit bıraktığı tek bir $\langle 1 + g \rangle$ doğrusu vardır ve bu doğrunun tümleyeni yoktur. Diğer karakteristiklerde $V$ özuzaylarına ayrışır (@exr:lmod-c2-modules).
2. $C_3 = \langle g \rangle$, $\mathbb{R}^2$ üzerinde etki etsin ve $g$, $2\pi/3$ kadar dönme olsun. Bu durumda alt modüller yalnızca $0$ ve $\mathbb{R}^2$'dir (@exr:lmod-rotation-c3). $\mathbb{R}[C_3]$ modülünün kendisinin burada önemli iki alt modülü vardır. Biri, $C_3$'ün her elemanının birim dönüşüm olarak etki ettiği $\langle 1 + g + g^2 \rangle$ doğrusudur. Öteki, uygun bir tabanda $g$'nin bu dönme olarak etki ettiği $\{a_0 + a_1 g + a_2 g^2 : a_0 + a_1 + a_2 = 0\}$ düzlemidir (@fig:lmod-group-action). Her biri bir alt modüldür, çünkü $g$ ile çarpma onu kendi içine gönderir.
3. $S_3$, koordinatları permüte ederek $k^3$ üzerinde etki eder ve bu, $k^3$'ü bir $k[S_3]$-modül yapar. $L = \langle (1, 1, 1) \rangle$ doğrusu ve $P = \{v : v_1 + v_2 + v_3 = 0\}$ düzlemi alt modüllerdir. $k$'nin karakteristiği 3 değilse $k^3 = L \oplus P$ olur. Karakteristik 3 ise $(1, 1, 1)$, $P$ içinde yer alır, yani $L \subset P$ olur ve $k^3$, $L \oplus P$ değildir.
:::

::: figure fig:lmod-group-action {fig=a6-lmod-group-action width=0.9}
Solda: $C_3$ grubu $\mathbb{R}^2$ üzerinde etki ediyor ve $g$ üreteci $2\pi/3$ kadar bir dönme. Bir vektör ve onun iki görüntüsü bir eşkenar üçgen oluşturur. Sağda: $g$'nin eksenleri bir devirle permüte ettiği $\mathbb{R}[C_3] = \mathbb{R}^3$ modülü. Bu modül, $g$'nin sabit bıraktığı, $(1, 1, 1)$'den geçen doğruya ve $g$'nin sol paneldeki dönme olarak etki ettiği $x + y + z = 0$ düzlemine ayrışır.
:::

Karakteristik 2 ve 3'teki başarısızlıklar tesadüf değildir. A8, Maschke teoremini ispatlar: $k$'nin karakteristiği $|G|$'yi bölmediğinde bir $k[G]$-modülün her alt modülünün tümleyeni vardır. Bölüm 10 bunu ifade eder.

## Kuaterniyonlar ve Weyl cebiri

A4, Kısım 1.2'deki $\mathbb{H}$ kuaterniyonları, sıfırdan farklı her elemanın tersi olduğu bir halkadır, yani bir [[division-ring|bölme halkası]]dır. Kendi üzerlerinde soldan çarpmayla ve A4'teki karmaşık matrisler aracılığıyla $\mathbb{C}^2$ üzerinde etki ederler: $z, w \in \mathbb{C}$ için $q = z + wj$ elemanı $\begin{pmatrix} z & w \\ -\bar w & \bar z \end{pmatrix}$ ile etki eder. Bir $D$ bölme halkası üzerindeki sol modüle $D$ üzerinde vektör uzayı denir ve @sec:lmod-free, tabanlarının bir cisimde olduğu gibi aynı sayıda elemana sahip olduğunu gösterir.

Son örnek, polinomlar üzerindeki bir operatörler halkasıdır. $k$ bir cisim olsun ve $k[x]$ üzerinde $X$, $x$ ile çarpma, $\partial$ ise $d/dx$ türevi olsun. Çarpım kuralı gereğince $\partial(xf) = f + x\partial f$ olduğundan
$$ \partial X - X \partial = 1 . $$ {#eq:lmod-weyl}

::: definition def:lmod-weyl-algebra (Weyl cebiri)
**Weyl cebiri** (Weyl algebra) $A_1(k)$, $\operatorname{End}_k(k[x])$ halkasının $k$, $X$ ve $\partial$ tarafından üretilen alt halkasıdır. Elemanları, polinom katsayılı $\sum_{i} f_i(x) \partial^i$ diferansiyel operatörleridir ve $k[x]$ bir sol $A_1(k)$-modüldür.
:::

::: lean def:lmod-weyl-algebra
:::

Her $\partial$, @eq:lmod-weyl ile sağa taşındığında $X$ ve $\partial$'nin her çarpımı bu biçimi alır.

::: proposition prop:lmod-weyl-no-finite (Weyl cebiri için küçük modül yoktur)
$k$ karakteristiği 0 olan bir cisim olsun. Sıfırdan farklı her sol $A_1(k)$-modülün $k$ üzerinde boyutu sonsuzdur.
:::

::: proof
$V$, $n$ boyutlu bir modül olsun ve $P$ ile $Q$, $\partial$ ile $X$'in onun üzerinde etki ettiği matrisler olsun. @eq:lmod-weyl gereğince $PQ - QP = I$ olur. $PQ - QP$'nin izi $0$'dır ve $I$'nın izi $n$'dir. Böylece $k$ içinde $n = 0$ olur ve karakteristik 0 olduğundan $n = 0$ bulunur.
:::

::: lean prop:lmod-weyl-no-finite
:::

::: pitfall pit:lmod-order (Çarpanların sırası)
Bir sol modülde $(rs)m$, “önce $s$, sonra $r$” demektir. $(rs)m = s(rm)$ kuralı bunun yerine bir sağ modülü tanımlar (@sec:lmod-right). $k^n$ sütunları birinci kuralı sağlar, ikincisini sağlamaz.
:::

::: check chk:lmod-left
1. $k[C_3]$ içinde $(1 + g)(1 - g + g^2)$ çarpımını hesaplayın.
2. $\mathbb{F}_2^2$ $T_2(\mathbb{F}_2)$-modülünün bütün alt modüllerini bulun ve üç tane olduğunu kontrol edin.
3. Türevin, $k[x]$ $k[x]$-modülünün bir modül homomorfizması olmadığını gösterin.
:::
