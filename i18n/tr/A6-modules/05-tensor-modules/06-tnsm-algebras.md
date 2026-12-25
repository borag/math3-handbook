---
title: Cebirlerin tensör çarpımı
source: content/A6-modules/05-tensor-modules/06-tnsm-algebras.md
source_hash: "bdf38368"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Değişmeli bir halka üzerinde cebirler

::: definition def:tnsm-algebra (Değişmeli bir halka üzerinde cebir)
$R$ değişmeli bir halka olsun. Görüntüsü $A$'nın merkezinde bulunan, yani her $r \in R$ ve $a \in A$ için $\iota(r)a = a\iota(r)$ koşulunu sağlayan bir $\iota : R \to A$ halka homomorfizmasıyla birlikte verilen bir $A$ halkasına **halka üzerinde cebir** (algebra over a ring), açıkça $R$ üzerinde bir cebir ya da kısaca bir **$R$-cebiri** ($R$-algebra) denir. $R$-cebirlerinin bir $A \to B$ homomorfizması, her $r$ için $f(\iota_A(r)) = \iota_B(r)$ olan bir $f$ halka homomorfizmasıdır.
:::

::: lean def:tnsm-algebra
:::

$A$ bir $R$-cebiri ise $ra = \iota(r)a$ ile $A$ bir $R$-modüldür ve $\iota(r)$ merkezde olduğu için çarpımı $R$-çift doğrusaldır. Tersine, birleşmeli çift doğrusal bir çarpımı ve bir $1$ birimi olan bir $R$-modül, $\iota(r) = r1$ ile bir $R$-cebiridir.

Örnekler: $\mathbb{R}$ üzerinde $\mathbb{C}$, $R[x]$, $\iota(r) = rI$ ile $M_n(R)$ ve @def:lmod-group-algebra içindeki $k[G]$ grup cebiri. Değişmeli halkaların bir $\varphi : R \to S$ homomorfizması $S$'yi bir $R$-cebiri yapar.

## Bir tensör çarpımı üzerindeki çarpım

::: theorem thm:tnsm-algebra (İki cebirin tensör çarpımı)
$A$ ve $B$, değişmeli bir $R$ halkası üzerinde cebirler olsun.

1. $A \otimes_R B$ üzerinde şu koşulu sağlayan tek bir $R$-çift doğrusal çarpım vardır:
$$ (a \otimes b)(a' \otimes b') = aa' \otimes bb' . $$ {#eq:tnsm-algebra-product}
Bu çarpımla $A \otimes_R B$, birimi $1 \otimes 1$ olan bir $R$-cebiridir. $A$ ve $B$ için bu cebire **cebirlerin tensör çarpımı** (tensor product of algebras) denir.
2. $a \mapsto a \otimes 1$ ile verilen $A \to A \otimes_R B$ dönüşümü ve $b \mapsto 1 \otimes b$ ile verilen $B \to A \otimes_R B$ dönüşümü $R$-cebiri homomorfizmalarıdır ve görüntüleri birbiriyle değişmelidir. $A$ ve $B$ değişmeli ise $A \otimes_R B$ de değişmelidir.
3. $A$, $B$ ve $C$ değişmeli olsun ve $f : A \to C$ ile $g : B \to C$, $R$-cebirlerinin homomorfizmaları olsun. $h(a \otimes b) = f(a)g(b)$ olan tek bir $h : A \otimes_R B \to C$ $R$-cebiri homomorfizması vardır.
:::

::: proof
1. Sabit $a'$ ve $b'$ için $(a, b) \mapsto aa' \otimes bb'$ çift doğrusal dönüşümü, $A \otimes_R B$ üzerinde bir $\mu_{a', b'}$ $R$-doğrusal dönüşümü verir (@thm:tnsm-universal). $(a', b') \mapsto \mu_{a', b'}$ dönüşümü de $R$-çift doğrusaldır ve bir $w' \mapsto \mu_{w'}$ $R$-doğrusal dönüşümü verir. $ww' = \mu_{w'}(w)$ alın. Bu çarpım $R$-çift doğrusaldır, @eq:tnsm-algebra-product koşulunu sağlar ve saf tensörler $A \otimes_R B$'yi ürettiği için tektir.

$(ww')w''$ ve $w(w'w'')$ her değişkende toplamsaldır ve saf tensörler üzerinde $aa'a'' \otimes bb'b''$'ye eşittir, bu yüzden çarpım birleşmelidir. Aynı biçimde $1 \otimes 1$ bir birimdir ve çift doğrusallık dağılma yasalarını verir.

2. $a \mapsto a \otimes 1$ ve $b \mapsto 1 \otimes b$ dönüşümleri toplamsal ve çarpımsaldır ve $\iota(r)$'yi $r(1 \otimes 1)$'e götürür. Görüntüleri birbiriyle değişmelidir, çünkü $(a \otimes 1)(1 \otimes b) = a \otimes b = (1 \otimes b)(a \otimes 1)$. $A$ ve $B$ değişmeli ise $ww'$ ve $w'w$ çift doğrusaldır ve saf tensörler üzerinde aynıdır, bu yüzden eşittir.

3. $(a, b) \mapsto f(a)g(b)$ dönüşümü $R$-çift doğrusaldır, bu yüzden @thm:tnsm-universal, $h(a \otimes b) = f(a)g(b)$ olan bir $R$-doğrusal $h$ verir. $C$ değişmeli olduğu için
$$ h\bigl((a \otimes b)(a' \otimes b')\bigr) = f(aa')g(bb') = f(a)g(b) \cdot f(a')g(b') = h(a \otimes b)\,h(a' \otimes b') . $$
Çift doğrusallıkla her yerde $h(ww') = h(w)h(w')$ olur ve $h(1 \otimes 1) = 1$'dir. Böyle her $h$ için $h(a \otimes b) = h(a \otimes 1)h(1 \otimes b) = f(a)g(b)$ olur, bu yüzden $h$ tektir.
:::

::: lean thm:tnsm-algebra
:::

Bir $R$-cebiri $A$'nın $S \otimes_R A$ baz değişimi bir $S$-cebiridir. @ex:tnsm-gaussian-mod-p içindeki $\mathbb{Z}[i]/(p)$ buna bir örnektir.

::: example ex:tnsm-polynomials (İki polinom halkası)
$k$ bir cisim olsun. 3. maddeyi $k[x]$ ve $k[y]$'nin $k[x, y]$ içine içerme dönüşümlerine uygularsak $h(x^i \otimes y^j) = x^i y^j$ bulunur. @prop:tnsm-direct-sums gereğince $x^i \otimes y^j$ elemanları $k[x] \otimes_k k[y]$'nin bir tabanıdır ve $h$ bunları $k[x, y]$'nin tek terimli tabanına götürür. Böylece şu izomorfizma vardır:
$$ k[x] \otimes_k k[y] \cong k[x, y] . $$
Aynı yöntem, değişmeli her $R$-cebiri $A$ için $A \otimes_R R[y] \cong A[y]$ verir.
:::

## Matris cebirleri

3\. madde değişmeli cebirler ister. Bu yüzden burada dönüşümü A2'nin Kronecker çarpımı (@def:tp-kronecker) verir.

::: proposition prop:tnsm-matrix-algebras (Matris cebirleri)
$k$ bir cisim olsun. $\kappa(A \otimes B) = A \otimes B$ (Kronecker çarpımı) ile verilen $\kappa : M_m(k) \otimes_k M_n(k) \to M_{mn}(k)$ dönüşümü bir $k$-cebiri izomorfizmasıdır.
:::

::: proof
Kronecker çarpımı $(A, B)$'de çift doğrusaldır, bu yüzden @thm:tnsm-universal gereğince $\kappa$ vardır. @prop:tp-kronecker-rules içindeki 1. kural şunu verir:
$$ \kappa\bigl((A \otimes B)(C \otimes D)\bigr) = \kappa(AC \otimes BD) = AC \otimes BD = (A \otimes B)(C \otimes D) , $$
bu yüzden $\kappa$ çift doğrusallıkla çarpımsaldır ve $\kappa(I_m \otimes I_n) = I_{mn}$'dir. @def:tp-kronecker gereğince $\kappa(E_{ij} \otimes E_{kl})$, $(i - 1)n + k$ satırı ile $(j - 1)n + l$ sütunundaki matris birimidir. Bu, $M_{mn}(k)$'nin her matris birimini bir kez verir. Böylece $\kappa$, kaynağın $E_{ij} \otimes E_{kl}$ tabanını (@thm:tnsm-free) bir tabana götürür.
:::

::: lean prop:tnsm-matrix-algebras
:::

Örneğin $(E_{12} \otimes E_{21})(E_{21} \otimes E_{11}) = E_{11} \otimes E_{21}$. @fig:tnsm-kronecker içinde bu, $M_4(k)$'de $E_{23}E_{31} = E_{21}$ olarak okunur.

::: figure fig:tnsm-kronecker {fig=a6-tnsm-kronecker width=0.8}
Matris birimleri üzerinde $M_2(k) \otimes M_2(k) \cong M_4(k)$ izomorfizması. $4 \times 4$ bir matrisin $r$ satırı ve $c$ sütunundaki hücre, içindeki etiketin görüntüsüdür. $(i, j)$ konumundaki blok, kendi renginde, $E_{ij} \otimes E_{kl}$ biçimindeki dört tensörü tutar.
:::

## Karmaşık sayıların iki kopyası

İki cismin tensör çarpımı bir cisim olmak zorunda değildir.

::: proposition prop:tnsm-cc ($\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ cebiri)
$\psi(z \otimes w) = (zw, z\bar w)$ ile verilen $\psi : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \to \mathbb{C} \times \mathbb{C}$ dönüşümü bir $\mathbb{R}$-cebiri izomorfizmasıdır. Şu elemanlar, $e_1 + e_2 = 1 \otimes 1$ ve $e_1e_2 = 0$ koşullarını sağlayan idempotent elemanlardır:
$$ e_1 = \tfrac{1}{2}(1 \otimes 1 - i \otimes i), \qquad e_2 = \tfrac{1}{2}(1 \otimes 1 + i \otimes i) $$
Ayrıca $\psi(e_1) = (1, 0)$ ve $\psi(e_2) = (0, 1)$ olur.
:::

::: proof
$f(z) = (z, z)$ ve $g(w) = (w, \bar w)$ dönüşümleri $\mathbb{R}$-cebiri homomorfizmalarıdır, bu yüzden @thm:tnsm-algebra teoreminin 3. maddesi $\psi(z \otimes w) = f(z)g(w)$'yi bir homomorfizma yapar. Gerçek taban üzerinde şunu verir:
$$ \psi(1 \otimes 1) = (1, 1), \quad \psi(1 \otimes i) = (i, -i), \quad \psi(i \otimes 1) = (i, i), \quad \psi(i \otimes i) = (-1, 1) . $$
Birincinin ve sonuncunun farkının yarısı ile toplamının yarısı $\psi(e_1) = (1, 0)$ ve $\psi(e_2) = (0, 1)$ verir. Ortadaki ikisi aynı biçimde $(i, 0)$ ve $(0, i)$ verir. Böylece $\psi$ örtendir. İki tarafın da $\mathbb{R}$ üzerinde boyutu $4$ olduğu için $\psi$ bir izomorfizmadır. O zaman $e_1$ ve $e_2$, görüntüleri bu özelliklere sahip olduğu için belirtilen özelliklere sahiptir.
:::

::: lean prop:tnsm-cc
:::

@fig:tnsm-cc, $\psi$'nin iki koordinatını gösteriyor. $\psi$, $\mathbb{C} \times \mathbb{C}$ üzerine bir halka izomorfizması olduğu için $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$'nin sıfır bölenleri vardır: $(i \otimes 1 - 1 \otimes i)(i \otimes 1 + 1 \otimes i) = -1 \otimes 1 + 1 \otimes 1 = 0$.

::: figure fig:tnsm-cc {fig=a6-tnsm-cc width=0.9}
Dört taban tensörü ve iki idempotent eleman için $\psi(z \otimes w) = (zw, z\bar w)$'nin koordinatları. (a) Birinci koordinat $zw$. (b) İkinci koordinat $z\bar w$. $1 \otimes 1$ ve $i \otimes i$ tensörleri (b)'de aynıdır, (a)'da ise zıttır. Bu yüzden farklarının yarısı olan $e_1$, (a)'da $1$, (b)'de $0$ olur. Toplamlarının yarısı $e_2$'dir.
:::

::: check chk:tnsm-algebras
1. Halka olarak $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}[x] \cong \mathbb{Q}[x]$ olduğunu gösterin.
2. $\kappa(E_{21} \otimes E_{12})$, $M_4(k)$'nin hangi matris birimidir?
3. $\psi(i \otimes 1 - 1 \otimes i)$ ve $\psi(i \otimes 1 + 1 \otimes i)$ değerlerini hesaplayın ve çarpımlarının $0$ olduğunu kontrol edin.
:::
