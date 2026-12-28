---
title: "Klasik cebirler"
source: content/A9-lie-algebras/01-lie-algebras/03-lalg-classical.md
source_hash: "6a4667aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İzi sıfır olan matrisler

::: definition def:lalg-classical (Klasik Lie cebirleri)
$V$, $k$ üzerinde boyutu $n$ olan bir vektör uzayı olsun.

1. $V \to V$ doğrusal dönüşümlerinin, $[x, y] = xy - yx$ paranteziyle birlikte $\mathfrak{gl}(V)$ uzayına **genel doğrusal Lie cebiri** (general linear Lie algebra) denir. Matris biçimi, aynı parantezle birlikte $k$ üzerindeki $n \times n$ matrislerden oluşan $\mathfrak{gl}_n$'dir.
2. $\operatorname{tr} x = 0$ olan $x \in \mathfrak{gl}_n$ elemanlarının $\mathfrak{sl}_n$ uzayına **özel doğrusal Lie cebiri** (special linear Lie algebra) denir.
3. $\beta$, $V$ üzerinde dejenere olmayan bir çift doğrusal form olsun. $\beta$ simetrik ise, bütün $v, w \in V$ için $\beta(xv, w) + \beta(v, xw) = 0$ olan $x \in \mathfrak{gl}(V)$ elemanlarının $\mathfrak{so}(V, \beta)$ uzayına **ortogonal Lie cebiri** (orthogonal Lie algebra) denir. $\beta$ alterne ise aynı koşulun tanımladığı $\mathfrak{sp}(V, \beta)$'ya **simplektik Lie cebiri** (symplectic Lie algebra) denir.
:::

::: lean def:lalg-classical
:::

@prop:lalg-associative gereğince $\mathfrak{gl}(V)$ ve $\mathfrak{gl}_n$ Lie cebirleridir. $\mathfrak{sl}_n$ için, @def:trace tanımındaki iz $\operatorname{tr}(xy) = \operatorname{tr}(yx)$ eşitliğini sağlar, dolayısıyla $\operatorname{tr}[x, y] = 0$'dır. Formlar için, $x$ ve $y$ koşulu sağlıyorsa $\beta(xyv, w) = -\beta(yv, xw) = \beta(v, yxw)$ ve aynı biçimde $\beta(yxv, w) = \beta(v, xyw)$ olur. Çıkarın: $\beta([x, y]v, w) = -\beta(v, [x, y]w)$ olur; bu, $[x, y]$ için koşulun kendisidir.

$E_{ij}$ matris birimleri $\mathfrak{gl}_n$'nin bir tabanını oluşturur; $E_{ij} E_{kl} = \delta_{jk} E_{il}$'dir ve şu geçerlidir:
$$ [E_{ij}, E_{kl}] = \delta_{jk} E_{il} - \delta_{li} E_{kj} . $$ {#eq:lalg-matrix-units}
$n = 2$ için, @eq:lalg-efh ile verilen $e$, $h$, $f$ matrisleri $\mathfrak{sl}_2$'nin bir tabanını oluşturur ve şunlar geçerlidir:
$$ [h, e] = 2e, \qquad [h, f] = -2f, \qquad [e, f] = h . $$ {#eq:lalg-sl2-table}
(@fig:lalg-sl2-table). Bölüm 2, $\mathfrak{sl}_2$'nin bütün temsillerini bu üç kuraldan kurar.

::: figure fig:lalg-sl2-table {fig=a9-lalg-sl2-table width=0.7}
$\mathfrak{sl}_2$'nin parantez tablosu, bir üçgen olarak: $h$, $e$'yi $2$ ile, $f$'yi $-2$ ile ölçekler ve $[e, f] = h$'dir. Sağdaki tablo $[x, y]$'yi, $x$ satırda olmak üzere, listeler.
:::

## Bir formu koruyan matrisler

$\beta$'nın $V$'nin bir tabanındaki matrisi $S$ olsun (@def:form-matrix). O zaman $v$ ve $w$ koordinat sütunları için $\beta(v, w) = v^{\mathsf T} S w$'dir ve @def:lalg-classical tanımındaki koşul, $x$ matrisi için $x^{\mathsf T} S + S x = 0$ biçimini alır. $S^{\mathsf T} = \pm S$ olduğundan bu, $(Sx)^{\mathsf T} = x^{\mathsf T} S^{\mathsf T} = \pm x^{\mathsf T} S = \mp S x$ demektir. Demek ki $x \mapsto Sx$, cebirden, $\beta$ simetrik olduğunda çarpık simetrik matrislerin üzerine, $\beta$ alterne olduğunda ise simetrik matrislerin üzerine birebir örten bir doğrusal dönüşümdür. $S = I_n$ için koşul $x^{\mathsf T} = -x$'tir ve çarpık simetrik $n \times n$ matrisler için $\mathfrak{so}_n$ yazarız. A2'nin standart alterne formunun
$$ J_n = \begin{bmatrix} 0 & I_n \\ -I_n & 0 \end{bmatrix} $$
matrisi (@thm:form-symplectic-basis) için, $x^{\mathsf T} J_n + J_n x = 0$ olan $2n \times 2n$ matrislere $\mathfrak{sp}_{2n}$ yazarız.

::: proposition prop:lalg-classical-dimensions (Klasik cebirlerin boyutları) {lean="none: this library has only the dimension of the algebra of all matrices, not of the other classical algebras"}
Her cisim üzerinde $\dim \mathfrak{gl}_n = n^2$ ve $\dim \mathfrak{sl}_n = n^2 - 1$'dir ve $\dim V = 2m$ olduğunda $\mathfrak{sp}(V, \beta)$'nın boyutu $m(2m + 1)$'dir. $k$'nin karakteristiği $2$ değilse, $\dim V = n$ olduğunda $\mathfrak{so}(V, \beta)$'nın boyutu $n(n - 1)/2$'dir.
:::

::: proof
Matris birimleri $\dim \mathfrak{gl}_n = n^2$ verir. İz, $\mathfrak{gl}_n$'yi $k$'nin üzerine gönderir, dolayısıyla çekirdeği olan $\mathfrak{sl}_n$'nin boyutu $n^2 - 1$'dir.

İfadeden önceki açıklama gereğince $\mathfrak{sp}(V, \beta)$'nın boyutu, simetrik $2m \times 2m$ matrislerin boyutu olan $2m(2m + 1)/2 = m(2m + 1)$'dir. Karakteristik $2$ dışında, çarpık simetrik bir matrisin köşegeni sıfırdır, dolayısıyla $\mathfrak{so}(V, \beta)$'nın boyutu $n(n - 1)/2$'dir.
:::

Satırları $(a, b)$ ve $(c, d)$ olan $x$ için $J_1 x$'in satırları $(c, d)$ ve $(-a, -b)$'dir ve bu matris ancak ve ancak $d = -a$ ise simetriktir. Demek ki $\mathfrak{sp}_2 = \mathfrak{sl}_2$'dir.

::: example ex:lalg-block-shapes (Blok şekilleri)
Bir $2n \times 2n$ matrisi, $n \times n$ bloklarla $x = \begin{bmatrix} A & B \\ C & D \end{bmatrix}$ olarak bloklar hâlinde yazın. O zaman $J_n x = \begin{bmatrix} C & D \\ -A & -B \end{bmatrix}$ olur. Bu, ancak ve ancak $B^{\mathsf T} = B$, $C^{\mathsf T} = C$ ve $D = -A^{\mathsf T}$ ise simetriktir. Demek ki
$$ \mathfrak{sp}_{2n} = \left\{ \begin{bmatrix} A & B \\ C & -A^{\mathsf T} \end{bmatrix} : B^{\mathsf T} = B, \ C^{\mathsf T} = C \right\} . $$
Sayım $n^2 + n(n + 1) = n(2n + 1)$ verir. Matrisi $S = \begin{bmatrix} 0 & I_n \\ I_n & 0 \end{bmatrix}$ olan simetrik form için aynı hesap $Sx = \begin{bmatrix} C & D \\ A & B \end{bmatrix}$ verir. Bu, ancak ve ancak $B$ ve $C$ çarpık simetrik ve $D = -A^{\mathsf T}$ ise çarpık simetriktir; bu da karakteristik $2$ dışında $n^2 + n(n - 1) = 2n(2n - 1)/2$ boyut verir (@fig:lalg-classical-shapes).
:::

::: figure fig:lalg-classical-shapes {fig=a9-lalg-classical-shapes width=0.95}
$n = 3$ için blok şekilleri: köşe blokları çarpık simetrik olan, $S$'nin ortogonal cebiri (solda) ve köşe blokları simetrik olan $\mathfrak{sp}_6$ (sağda). Serbest elemanlar gölgelidir, başkalarının belirlediği elemanlar beyazdır ve zorunlu sıfırlar $0$ ile işaretlenmiştir.
:::

$S' = P^{\mathsf T} S P$ ise $x \mapsto P^{-1} x P$, $S$'nin cebirini $S'$'nün cebirinin üzerine götürür ve parantezleri korur. $\mathbb{C}$ üzerinde dejenere olmayan her simetrik formun ortogonal bir tabanı vardır (@thm:form-orthogonal-basis). Bu tabandaki her $v$'yi, formun $(v, v)$ üzerindeki değerinin bir kareköküne bölmek tabanı ortonormal yapar, dolayısıyla yukarıdaki $S$'nin cebiri $\mathfrak{so}_{2n}(\mathbb{C})$'nin bir kopyasıdır.

## Üçgensel matrisler ve Heisenberg cebiri

Üst üçgen $n \times n$ matrisler bir $\mathfrak{b}_n$ Lie cebiri, kesin üst üçgen olanlar ise $\mathfrak{n}_n$'yi oluşturur. $\mathfrak{b}_n$'deki her parantez $\mathfrak{n}_n$ içindedir.

::: definition def:lalg-heisenberg (Heisenberg Lie cebiri) {lean="none: Mathlib has no Heisenberg Lie algebra in v4.36.0"}
$k$ üzerinde, tabanı $x, y, z$ ve parantezleri $[x, y] = z, [x, z] = 0, [y, z] = 0$ olan Lie cebirine **Heisenberg Lie cebiri** (Heisenberg Lie algebra) denir.
:::

@prop:lalg-jacobi-basis gereğince tek bir test yeter: $[x, [y, z]] + [y, [z, x]] + [z, [x, y]] = [z, z] = 0$. Bu cebir $\mathfrak{n}_3$'tür: @eq:lalg-matrix-units gereğince $x = E_{12}$, $y = E_{23}$ ve $z = E_{13}$, $[E_{12}, E_{23}] = E_{13}$, $[E_{12}, E_{13}] = 0$ ve $[E_{23}, E_{13}] = 0$ eşitliklerini sağlar (@fig:lalg-heisenberg).

::: figure fig:lalg-heisenberg {fig=a9-lalg-heisenberg width=0.8}
$\mathfrak{n}_3$ olarak Heisenberg cebiri; $x = E_{12}$, $y = E_{23}$ ve $z = E_{13}$ köşegenin üstündedir. Oklar, sıfırdan farklı biricik parantez olan $[x, y] = z$'yi gösterir.
:::

## Dönmeler ve vektörel çarpım

$\mathbb{R}$ üzerinde, @eq:lalg-l-matrices ile verilen $L_1$, $L_2$, $L_3$ matrisleri $\mathfrak{so}_3$'ün bir tabanını oluşturur. $\mathbf{v} = (v_1, v_2, v_3)$ için şunu koyun:
$$ \hat{\mathbf{v}} = v_1 L_1 + v_2 L_2 + v_3 L_3 = \begin{bmatrix} 0 & -v_3 & v_2 \\ v_3 & 0 & -v_1 \\ -v_2 & v_1 & 0 \end{bmatrix} . $$ {#eq:lalg-hat}

::: proposition prop:lalg-so3-cross ($\mathfrak{so}_3$ vektörel çarpımdır) {lean="none: this library has only that the map keeps the bracket, not that it is a bijection onto the skew-symmetric matrices"}
$\mathbf{v} \mapsto \hat{\mathbf{v}}$ dönüşümü birebir örten bir $\mathbb{R}^3 \to \mathfrak{so}_3$ doğrusal dönüşümüdür. Bütün $\mathbf{v}, \mathbf{w} \in \mathbb{R}^3$ için
$$ \hat{\mathbf{v}} \mathbf{w} = \mathbf{v} \times \mathbf{w} \qquad \text{ve} \qquad \widehat{\mathbf{v} \times \mathbf{w}} = [\hat{\mathbf{v}}, \hat{\mathbf{w}}] . $$
Demek ki vektörel çarpımla birlikte $\mathbb{R}^3$, $\mathfrak{so}_3$ gerçek Lie cebirine izomorftur.
:::

::: proof
Dönüşüm doğrusaldır ve $L_1$, $L_2$, $L_3$ bir taban oluşturduğundan birebir örtendir. $\hat{\mathbf{v}} \mathbf{w}$'nin elemanları $v_2 w_3 - v_3 w_2$, $v_3 w_1 - v_1 w_3$ ve $v_1 w_2 - v_2 w_1$'dir; bunlar @def:cross-product tanımındaki $\mathbf{v} \times \mathbf{w}$'nin elemanlarıdır.

Son kuralın her iki tarafı da çift doğrusal ve alternedir, dolayısıyla onu $(\mathbf{e}_1, \mathbf{e}_2)$, $(\mathbf{e}_2, \mathbf{e}_3)$, $(\mathbf{e}_3, \mathbf{e}_1)$ ikilileri üzerinde kontrol etmek yeter. $\hat{\mathbf{e}}_i = L_i$ olduğundan, Kısım 1.1 ve @eq:lalg-cross-basis, $\widehat{\mathbf{e}_1 \times \mathbf{e}_2} = L_3 = [L_1, L_2]$ verir; öteki ikisi de aynı biçimdedir.
:::

@exr:lalg-so3-cross ikinci bir ispat verir. Bu, açılıştaki resmi açıklar: iki küçük dönmenin parantezi, eksenlerinin vektörel çarpımı etrafındaki küçük dönmedir.

::: check chk:lalg-classical
1. $\mathfrak{so}_4$'ün bir tabanını yazın ve boyutunu @prop:lalg-classical-dimensions ile karşılaştırarak kontrol edin.
2. $\mathfrak{gl}_3$ içinde $[E_{13}, E_{32}]$ ve $[E_{13}, E_{31}]$'i @eq:lalg-matrix-units ile hesaplayın.
3. $\mathbf{v} = (1, 2, 3)$ için $\hat{\mathbf{v}}$'yi bulun ve $\hat{\mathbf{v}} \mathbf{v} = \mathbf{0}$ olduğunu kontrol edin.
:::
