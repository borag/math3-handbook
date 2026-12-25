---
title: "Klasik gruplar"
source: content/G12-lie-groups/01-lie-groups-and-algebras/02-gliea-classical.md
source_hash: "d7b48689"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G4, $SO(n)$, $U(n)$, $SL(n, \mathbb{R})$ ve üç grubun daha boyutlarını birer birer buldu (@prop:lgp-dimensions). Burada yeni olanlar, kuaterniyonlar üzerindeki gruplar ve bir formu koruyan bütün gruplar için ortak bir ispattır.

## Kuaterniyonik matrisler

$\mathbb{H}$ kuaterniyonların cebiri olsun. $\mathbb{H}^n$'nin vektörlerini skalerlerle sağdan çarparız. O zaman bir $A \in M(n, \mathbb{H})$ matrisi soldan etki eder ve $A(va) = (Av)a$ olur. $z, w \in \mathbb{C}^n$ olmak üzere $v = z + jw$ yazın. Bu, $\mathbb{H}^n$'yi $\mathbb{C}^{2n}$ ile özdeşleştirir. $i$ ile sağdan çarpma, $i$ karmaşık sayısıyla çarpmadır. $zj = j\bar z$ ve $jwj = -\bar w$ olduğundan $j$ ile sağdan çarpma şu dönüşümdür:
$$ J(z, w) = (-\bar w, \bar z) , \qquad J^2 = -I . $$ {#eq:gliea-j}
Bu dönüşüm eşlenik doğrusaldır: $\lambda \in \mathbb{C}$ için $J(\lambda v) = \bar\lambda J(v)$'dir.

::: proposition prop:gliea-quaternionic (Karmaşık matrisler olarak kuaterniyonik matrisler) {lean="none: this library has not stated it yet"}
$M(n, \mathbb{H})$ gerçek cebiri, $BJ = JB$ olan $B \in M(2n, \mathbb{C})$ matrislerinin cebirine izomorftur. $P, Q \in M(n, \mathbb{C})$ olmak üzere $A = P + jQ$ matrisine şu matris karşılık gelir:
$$ B = \begin{pmatrix} P & -\bar Q \\ Q & \bar P \end{pmatrix} , $$ {#eq:gliea-quaternionic}
$A^*$'a da $B^*$ karşılık gelir.
:::

::: proof
$\mathbb{H}^n$'nin gerçek doğrusal bir dönüşümü, ancak ve ancak $i$ ve $j$ ile sağdan çarpmalarla değişmeli ise $\mathbb{H}$ üzerindeki bir matrisle çarpmadır. Birinci koşul, dönüşümün karmaşık bir $B$ matrisi olduğunu, ikincisi ise $BJ = JB$ olduğunu söyler. $Pj = j\bar P$ ve $jQj = -\bar Q$'dan şunu elde ederiz:
$$ (P + jQ)(z + jw) = (Pz - \bar Q w) + j(Qz + \bar P w) , $$
bu, @eq:gliea-quaternionic eşitliğidir. Son olarak $(P + jQ)^* = P^* - Q^*j = P^* - jQ^{\mathsf{T}}$'dir. Bunun karmaşık matrisinin satırları $(P^*, Q^*)$ ve $(-Q^{\mathsf{T}}, P^{\mathsf{T}})$'dir ve bu $B^*$'dır.
:::

$n = 1$ ve $|P|^2 + |Q|^2 = 1$ için bunlar $SU(2)$'nin matrisleridir. Birim kuaterniyonlar yeni bir ailenin ilk durumudur.

::: definition def:gliea-sp (Kompakt simplektik grup)
$\mathbb{H}^n$ üzerindeki $v^*w$ formunu koruyan matrislerin $Sp(n) = \{ A \in M(n, \mathbb{H}) : A^*A = I \}$ grubuna **kompakt simplektik grup** (compact symplectic group) denir.
:::

::: lean def:gliea-sp
:::

Demek ki $Sp(1) = SU(2)$'dir. $Sp(2n, \mathbb{R})$ ve $Sp(2n, \mathbb{C})$ grupları, $A^{\mathsf{T}} J_n A = J_n$ olan gerçek ve karmaşık $2n \times 2n$ matrislerden oluşur; burada $J_n$'nin birinci satırındaki bloklar $0, I$, ikinci satırındaki bloklar $-I, 0$'dır.

::: pitfall pit:gliea-symplectic-names
Adlar birbirine benzer, gruplar benzemez. $Sp(n)$ kompakttır ve sayısı kuaterniyonik koordinatları sayar. $Sp(2n, \mathbb{R})$ kompakt değildir ve sayısı matrisin büyüklüğüdür. Bazı kitaplar bizim $Sp(n)$'miz için $Sp(2n)$ ya da $USp(2n)$, bizim $Sp(2n, \mathbb{R})$'miz için $Sp(n, \mathbb{R})$ yazar. $Sp(n)$, $U(2n)$ ile $Sp(2n, \mathbb{C})$'nin kesişimidir (@exr:gliea-sp-intersection).
:::

## Tek bir tablo

$I_{p,q}$, köşegeninde $p$ tane $1$, ardından $q$ tane $-1$ bulunan köşegen matris olsun. $O(p, q)$ grubu $\mathbb{R}$ üzerinde $A^{\mathsf{T}} I_{p,q} A = I_{p,q}$ olan matrislerden, $U(p, q)$ grubu $\mathbb{C}$ üzerinde $A^* I_{p,q} A = I_{p,q}$ olan matrislerden oluşur. Bir addaki $S$, $\det A = 1$ koşulunu ekler.

::: proposition prop:gliea-classical-dimensions (Klasik gruplar) {lean="none: Mathlib has the classical matrix groups, but not their structure as Lie groups"}
$n \ge 1$ ve $m = p + q \ge 1$ olsun. Tablodaki her grup, gösterilen boyut ve Lie cebiriyle bir [[matrix-lie-group|matris Lie grubudur]]. Son sütun grubun ne zaman kompakt olduğunu söyler.

| grup | boyut | Lie cebiri | kompakt |
| --- | --- | --- | --- |
| $GL(n, \mathbb{R})$, $GL(n, \mathbb{C})$, $GL(n, \mathbb{H})$ | $n^2$, $2n^2$, $4n^2$ | bütün matrisler | hiçbir zaman |
| $SL(n, \mathbb{R})$, $SL(n, \mathbb{C})$ | $n^2 - 1$, $2n^2 - 2$ | $\operatorname{tr} X = 0$ | $n = 1$ |
| $O(p, q)$, $SO(p, q)$ | $m(m - 1)/2$ | $X^{\mathsf{T}} I_{p,q} + I_{p,q} X = 0$ | $pq = 0$ |
| $O(n, \mathbb{C})$, $SO(n, \mathbb{C})$ | $n(n - 1)$ | $X^{\mathsf{T}} + X = 0$ | $n = 1$ |
| $U(p, q)$ | $m^2$ | $X^* I_{p,q} + I_{p,q} X = 0$ | $pq = 0$ |
| $SU(p, q)$ | $m^2 - 1$ | aynısı ve $\operatorname{tr} X = 0$ | $pq = 0$ |
| $Sp(2n, \mathbb{R})$, $Sp(2n, \mathbb{C})$ | $n(2n + 1)$, $2n(2n + 1)$ | $X^{\mathsf{T}} J_n + J_n X = 0$ | hiçbir zaman |
| $Sp(n)$ | $n(2n + 1)$ | $\mathbb{H}$ üzerinde $X^* + X = 0$ | her zaman |
:::

::: proof
$\mathbb{C}$ ve $\mathbb{H}$ üzerindeki matrisler daha büyük gerçek matrislerdir. $GL$ grupları açık matris kümeleridir.

*Bir formun grupları.* $\mathbb{K}$, $\mathbb{R}$, $\mathbb{C}$ ya da $\mathbb{H}$ olsun. $A^\tau$, $A^{\mathsf{T}}$ ($\mathbb{H}$ için değil) ya da $A^*$ olsun; böylece $(AB)^\tau = B^\tau A^\tau$ olur. $S$ tersinir olsun ve $\varepsilon = \pm 1$ olmak üzere $S^\tau = \varepsilon S$ olsun. Tabloda $A^\tau S A = S$ koşulu olan her grup bunun bir durumudur. $F(A) = A^\tau S A$ dönüşümü, $C^\tau = \varepsilon C$ olan $C$ matrislerinin $W$ gerçek uzayında değerler alır ve
$$ dF_A(B) = B^\tau S A + A^\tau S B . $$
$F(A) = S$ ve $C \in W$ olsun. O zaman $A^\tau S$ tersinirdir, dolayısıyla bir $B$ için $A^\tau S B = \frac12 C$'dir. $\tau$ almak $B^\tau S A = \varepsilon \cdot \frac12 C^\tau = \frac12 C$ verir. Demek ki $dF_A(B) = C$'dir ve $S$, $F$'nin bir regüler değeridir. @thm:sie-regular-level-set gereğince grup kapalı gömülü bir altmanifolddur ve $I$'daki teğet uzayı $\{ X : X^\tau S + SX = 0 \}$'dır.

*Boyutlar.* $(SX)^\tau = \varepsilon X^\tau S$ olduğundan $X \mapsto C = SX$ dönüşümü bu uzayı, $C^\tau = -\varepsilon C$ olan bütün $C$'lerin uzayı üzerine götürür. $A^{\mathsf{T}}$ ve $\varepsilon = 1$ için bunlar, $\mathbb{R}$ ya da $\mathbb{C}$ üzerinde boyutu $m(m-1)/2$ olan çarpık simetrik matrislerdir. $J_n$ için $\varepsilon = -1$'dir ve $C$, büyüklüğü $2n$ olan simetrik bir matristir; bu $n(2n+1)$ verir. $A^*$ ve $\varepsilon = 1$ için $C^* = -C$'dir. $\mathbb{C}$ üzerinde $m$ sanal köşegen elemanı ve $m(m-1)/2$ serbest karmaşık eleman vardır, dolayısıyla boyut $m^2$'dir. $\mathbb{H}$ üzerinde köşegende $3n$, onun üstünde $4 \cdot n(n-1)/2$ gerçek sayı vardır; toplam $n(2n+1)$'dir.

*Determinant 1.* $GL$ üzerinde $d(\det)_A(AB) = \det A \operatorname{tr} B$'dir, dolayısıyla $1$, $\det$'in bir regüler değeridir ve $SL$'nin $I$'daki teğet uzayı $\operatorname{tr} X = 0$'dır. $O(p, q)$ ve $O(n, \mathbb{C})$ için koşul $(\det A)^2 = 1$ verir. Demek ki $\det A = 1$ olan parça açık ve kapalıdır ve teğet uzayı aynıdır. $U(p, q)$ için koşul $|\det A| = 1$ verir ve $\det \colon U(p, q) \to S^1$ pürüzsüzdür. Bunun $A$'daki diferansiyeli $AX \mapsto \det A \operatorname{tr} X$'tir. Gerçek $s$ için $X = isI$ alınabildiğinden bu, $i\mathbb{R} \det A$ teğet doğrusu üzerine örtendir. Demek ki $SU(p, q)$'nun boyutu bir eksiktir.

*Kompaktlık.* $GL$ dışındaki bütün gruplar kapalı matris kümeleridir, dolayısıyla her biri ancak ve ancak sınırlı ise kompakttır. $A^*A = I$ ise bütün elemanların mutlak değeri en çok $1$'dir. Bu, $Sp(n)$'yi ve $pq = 0$ durumlarını kapsar. $n = 1$ için $SL$, $\{1\}$'dir ve $O(1, \mathbb{C})$, $\{1, -1\}$'dir. $GL$ grupları bütün $t > 0$ için $tI$'yı içerir. Öteki durumlarda şunları alın:
$$ \begin{pmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{pmatrix} , \qquad \begin{pmatrix} \cosh t & i\sinh t \\ -i\sinh t & \cosh t \end{pmatrix} , \qquad \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} . $$
Birincisi, bir pozitif ve bir negatif koordinatta alındığında, $SO(p, q)$ ve $SU(p, q)$ içindedir. İkincisi $SO(2, \mathbb{C})$ içindedir. Üçüncüsü, $1, 2$ koordinatlarında ya da $k, n + k$ koordinatlarında alındığında, $SL(2)$ ve $Sp(2n)$ içindedir. Hepsi $t \to \infty$ için sınırsızdır.
:::

::: example ex:gliea-dimensions (Dört boyut)
$SU(3)$'ün boyutu $9 - 1 = 8$, $Sp(2)$'ninki $2 \cdot 5 = 10$, $SO(5)$'inki $5 \cdot 4/2 = 10$ ve $SO(1, 3)$'ünki $4 \cdot 3/2 = 6$'dır. İki boyutun da $10$ olması bir rastlantı değildir: Bölüm 4, $Sp(2)$ ve $SO(5)$'in Lie cebirlerinin izomorf olduğunu gösterir.
:::

@fig:gliea-classical içindeki resim grupları skalerlere ve forma göre dizer.

::: figure fig:gliea-classical {fig=g12-gliea-classical width=1.0}
Bir formun grupları, gerçek boyutlarıyla. Her satır $\mathbb{R}$, $\mathbb{C}$, $\mathbb{H}$'den biri, her sütun bir form türüdür ve $m = p + q$'dur. Kompakt gruplar gölgelidir. $O(p, q)$ ve $U(p, q)$ grupları, kompakt olmadıkları $pq > 0$ durumu için çizilmiştir. $\mathbb{H}$ üzerinde yalnızca Hermitsel sütunu doludur, çünkü metin orada başka bir form kullanmaz.
:::

::: check chk:gliea-classical
1. $A^{\mathsf{T}} A = I$ olduğu hâlde $n \ge 2$ için $SO(n, \mathbb{C})$ neden kompakt değildir?
2. $Sp(1)$'in Lie cebirini hangi $X$ matrisleri oluşturur? $\mathfrak{su}(2)$ ile karşılaştırın.
3. $SU(2, 1)$'in ve $Sp(4, \mathbb{R})$'nin boyutlarını bulun.
:::
