---
title: "Holomorf dönüşümler"
source: content/N15-several-complex-variables/01-holomorphic-functions/06-hsev-maps.md
source_hash: "e2dc7b87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega \subseteq \mathbb{C}^n$ açık olsun. Bir $F = (F_1, \ldots, F_m) \colon \Omega \to \mathbb{C}^m$ dönüşümünün bütün bileşenleri $\mathcal{O}(\Omega)$ içindeyse $F$ *holomorftur*. $z$'deki türevi, karmaşık $m \times n$ matrisidir:
$$ F'(z) = \bigl( \partial_j F_i(z) \bigr)_{i, j} . $$ {#eq:hsev-matrix}
$F$'nin gerçek türevi, $\mathbb{C}$ üzerinde doğrusal olan $h \mapsto F'(z) h$ dönüşümüdür. $G$, $F(z)$ yakınında holomorf ise @thm:chain-rule-rn, $G \circ F$'nin türevinin $h \mapsto G'(F(z)) F'(z) h$ olduğunu söyler. Bu, $\mathbb{C}$ üzerinde doğrusaldır. Demek ki $G \circ F$ holomorftur ve
$$ (G \circ F)'(z) = G'(F(z)) \, F'(z) . $$ {#eq:hsev-chain}

## İki determinant

$m = n$ için $F$ dönüşümünün iki determinantı vardır: karmaşık $n \times n$ matrisinin $\det F'(z)$ determinantı ve gerçek $2n \times 2n$ matrisinin $J_F(z)$ determinantı.

::: proposition prop:hsev-jacobian (Gerçek Jacobi determinantı) {lean="none: Mathlib has it for complex linear maps as LinearMap.det_restrictScalars"}
$F \colon \Omega \to \mathbb{C}^n$, $\Omega \subseteq \mathbb{C}^n$ açık kümesi üzerinde holomorf olsun. Gerçek koordinatları tanım uzayında ve hedef uzayda aynı sırada, örneğin $(x_1, \ldots, x_n, y_1, \ldots, y_n)$ ya da $(x_1, y_1, \ldots, x_n, y_n)$ olarak kullanın. O zaman
$$ J_F = \lvert \det F' \rvert^2 . $$ {#eq:hsev-jacobian}
:::

::: proof
Önce $(x_1, \ldots, x_n, y_1, \ldots, y_n)$ sırasını alın. $R$ ve $S$ gerçek $n \times n$ matrisleri olmak üzere $F'(z) = A = R + iS$ yazın. $x, y$ gerçek vektörleri için $A(x + iy) = (Rx - Sy) + i(Sx + Ry)$'dir. Demek ki gerçek matris buradaki ilk matristir:
$$ \begin{pmatrix} R & -S \\ S & R \end{pmatrix} , \qquad \begin{pmatrix} A & iA \\ S & R \end{pmatrix} , \qquad \begin{pmatrix} A & 0 \\ S & \bar A \end{pmatrix} . $$
Alt blok satırının $i$ katını üsttekine ekleyince ikinci matrise geçeriz. Sol blok sütununun $i$ katını sağdakinden çıkarınca, $R - iS = \bar A$ olduğundan, üçüncüye geçeriz. Bu adımlar determinantı değiştirmez. Devrik matris için @lem:inv-block-det gereğince determinant $\det A \cdot \det \bar A = \lvert \det A \rvert^2$'dir.

Tanım uzayında ve hedef uzayda başka bir sıra, satırların ve sütunların yerini aynı biçimde değiştirir. İki işaret birbirini götürür.
:::

Demek ki $J_F \ge 0$'dır: holomorf dönüşümler, $\det F' \ne 0$ olan yerde, $\mathbb{R}^{2n}$'nin yönlendirmesini korur. $F$ birebirse ve $\det F'$'nin $\Omega$ üzerinde sıfırı yoksa $F(\Omega)$ açıktır ve @thm:cvar-change-of-variables, $\lambda(F(\Omega)) = \int_\Omega \lvert \det F' \rvert^2 \, d\lambda$ hacmini verir.

::: example ex:hsev-fold (Görüntüsü açık olmayan bir dönüşüm)
$\mathbb{C}^2$ üzerinde $F(z, w) = (z, zw)$ olsun. O zaman
$$ F'(z, w) = \begin{pmatrix} 1 & 0 \\ w & z \end{pmatrix} , \qquad \det F' = z , \qquad J_F = \lvert z \rvert^2 . $$
Bütün $z = 0$ doğrusu orijine gider. $u \ne 0$ olan bir $(u, v)$ noktası yalnızca $(u, v/u)$'nun görüntüsüdür. Demek ki görüntü, $u \ne 0$ olan bütün $(u, v)$ noktalarından ve orijinden oluşur. $(0, 0)$'ı içerir ve $(0, \frac1k)$ noktalarının hiçbirini içermez, dolayısıyla açık değildir. Açık dönüşüm teoremi, $\mathbb{C}^2$'ye giden dönüşümler için geçerli değildir.
:::

## Ters ve kapalı fonksiyonlar

::: theorem thm:hsev-inverse (Ters ve kapalı fonksiyonlar) {lean="none: Mathlib has part 1 through HasStrictFDerivAt.toOpenPartialHomeomorph, without the same form of part 2"}
1. $\Omega \subseteq \mathbb{C}^n$ açık, $F \colon \Omega \to \mathbb{C}^n$ holomorf, $a \in \Omega$ ve $\det F'(a) \ne 0$ olsun. O zaman $F \colon U \to V$ birebir örten ve $F^{-1} \colon V \to U$ holomorf olacak biçimde, $a \in U$ olan $U \subseteq \Omega$ ve $V \subseteq \mathbb{C}^n$ açık kümeleri vardır. $z \in U$ için $(F^{-1})'(F(z)) = F'(z)^{-1}$'dir.

2. $\Omega \subseteq \mathbb{C}^n \times \mathbb{C}^k$ açık olsun, noktaları $(z, w)$ ile gösterilsin. $F \colon \Omega \to \mathbb{C}^k$, $F(a, b) = 0$ ile holomorf olsun ve $k \times k$ matrisi $\bigl( \partial F_i / \partial w_j (a, b) \bigr)$ tersinir olsun. O zaman $a \in W_0$, $b \in W$ ve $W_0 \times W \subseteq \Omega$ olan $W_0 \subseteq \mathbb{C}^n$ ve $W \subseteq \mathbb{C}^k$ açık kümeleri ile öyle bir $g \colon W_0 \to W$ holomorf dönüşümü vardır ki bütün $(z, w) \in W_0 \times W$ için
$$ F(z, w) = 0 \quad \text{ancak ve ancak şu koşulla:} \quad w = g(z) . $$ {#eq:hsev-implicit}
:::

::: proof
*Madde 1.* @prop:hsev-jacobian gereğince $F$'nin $a$'daki gerçek türevi tersinirdir. @thm:hsev-equivalent gereğince $F$ pürüzsüzdür. Gerçek değişkenli teorem, @thm:inverse-function, $U$ ve $V$'yi ve $V$ üzerinde $C^1$ sınıfından bir ters verir. Bu tersin $F(z)$'deki gerçek türevi, $F$'nin $z$'deki gerçek türevinin tersidir. Bu, $h \mapsto F'(z) h$ dönüşümünün tersidir, dolayısıyla $\mathbb{C}$ üzerinde doğrusaldır. Bu yüzden $F^{-1}$ holomorftur.

*Madde 2.* $\Omega$ üzerinde $\Phi(z, w) = (z, F(z, w))$ olsun. $\Phi'(a, b)$ matrisinin blokları üstte $I$ ve $0$, altta $\partial F / \partial z$ ve $\partial F / \partial w$'dir, dolayısıyla determinantı $\det (\partial F / \partial w)(a, b) \ne 0$'dır. Madde 1 gereğince $\Phi$, $(a, b)$'yi içeren bir $U$ açık kümesi üzerinde birebirdir ve açık $\Phi(U)$ kümesi üzerinde holomorf bir tersi vardır. $(a, b) \in W_1 \times W \subseteq U$ olan $W_1$ ve $W$ açık kümelerini seçin. O zaman $\Phi(W_1 \times W)$ açıktır ve şu küme de açıktır:
$$ W_0 = \{ z \in W_1 : (z, 0) \in \Phi(W_1 \times W) \} . $$
$\Phi(a, b) = (a, 0)$ olduğundan bu küme $a$'yı içerir. $z \in W_0$ olsun. O zaman bir $(z_1, w) \in W_1 \times W$ için $(z, 0) = \Phi(z_1, w)$'dir, dolayısıyla $z_1 = z$ ve $F(z, w) = 0$'dır. $\Phi$ birebir olduğundan böyle tam olarak bir $w \in W$ vardır. Ona $g(z)$ deyin. $g(z)$, $\Phi^{-1}(z, 0)$'ın son $k$ bileşeniyle verilir, dolayısıyla $g$ holomorftur.
:::

::: definition def:hsev-biholomorphic (Biholomorf dönüşümler) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ ve $D \subseteq \mathbb{C}^m$ açık olsun ve boş olmasın. Bir $F \colon \Omega \to D$ dönüşümü holomorf ve birebir örten ise ve $F^{-1}$ holomorf ise $F$ *biholomorftur*. Böyle bir dönüşüm varsa ve $\Omega$ bir bölgeyse $D$ de bir bölgedir ve ikisine **biholomorf bölgeler** (biholomorphic domains) denir. Biholomorf bir $\Omega \to \Omega$ dönüşümü $\Omega$'nın bir *otomorfizmasıdır*. Otomorfizmalar $\operatorname{Aut}(\Omega)$ grubunu oluşturur.
:::

@eq:hsev-chain gereğince $(F^{-1})'(F(z)) \, F'(z) = I$ ve $F'(z) (F^{-1})'(F(z)) = I$'dir. Demek ki $F'(z)$ tersinirdir ve $m = n$'dir. Örneğin $z \mapsto (a_1 + r_1 z_1, \ldots, a_n + r_n z_n)$ afin dönüşümü $\Delta^n$'yi $P(a, r)$'ye gönderir. Demek ki $\mathbb{C}^n$'deki bütün polidiskler birbirlerine biholomorftur. Bütün yuvarlar da $B_n$'ye biholomorftur.

$n = 1$ için, birebir bir holomorf fonksiyonun türevinin @prop:argp-univalent-derivative gereğince sıfırı yoktur, dolayısıyla tersi holomorftur. Aynısı $\mathbb{C}^n$'nin açık kümeleri arasındaki birebir holomorf dönüşümler için de doğrudur ve bunu Kısım 8.3 ispatlar.

## Karmaşık altmanifoldlar

::: definition def:hsev-submanifold (Karmaşık altmanifold) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $0 \le k \le n$ olsun. Şu koşul sağlanıyorsa bir $M \subseteq \Omega$ kümesine $k$ boyutlu bir *karmaşık altmanifold* denir: her $p \in M$ noktasının açık bir $U \subseteq \Omega$ komşuluğu ve $U$'dan bir $V \subseteq \mathbb{C}^n$ açık kümesi üzerine, şu eşitliği sağlayan biholomorf bir $F$ dönüşümü vardır:
$$ F(U \cap M) = \{ \zeta \in V : \zeta_{k+1} = \cdots = \zeta_n = 0 \} . $$ {#eq:hsev-flat}
:::

Karmaşık yapıyı unutursak $F$, gerçek koordinatlar $(x_1, y_1, \ldots, x_n, y_n)$ sırasındayken, G4 anlamında bir dilim haritasıdır, @def:sie-slice-chart. Demek ki $M$, $2k$ boyutlu gömülü bir gerçek altmanifolddur.

::: proposition prop:hsev-equations (Denklemlerle altmanifoldlar) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık, $M \subseteq \Omega$ ve $0 \le k \le n$ olsun. $M$ ancak ve ancak her $p \in M$ için, iki özelliği taşıyan açık bir $U \subseteq \Omega$ komşuluğu ve $h_1, \ldots, h_{n-k} \in \mathcal{O}(U)$ fonksiyonları varsa $k$ boyutlu bir karmaşık altmanifolddur. Bu fonksiyonların $U$ içindeki ortak sıfırlarının kümesi $M \cap U$'dur ve $\bigl( \partial_j h_i(p) \bigr)$ matrisinin rankı $n - k$'dir.
:::

::: proof
$M$ bir altmanifoldsa @eq:hsev-flat içindeki $F$'nin son $n - k$ bileşenini alın. Tersinir $F'(p)$ matrisinin satırları doğrusal bağımsızdır.

Tersine, koordinatları, matrisin son $n - k$ sütunu doğrusal bağımsız olacak biçimde numaralayın. $F(z) = (z_1, \ldots, z_k, h_1(z), \ldots, h_{n-k}(z))$ koyun. O zaman $\det F'(p) \ne 0$'dır. @thm:hsev-inverse teoreminin 1 numaralı maddesi gereğince $F$, $p$'nin daha küçük bir komşuluğundan bir açık küme üzerine biholomorftur ve @eq:hsev-flat orada geçerlidir.
:::

::: example ex:hsev-cross (Bir eğri ve bir haç)
$h = zw - c$ için matris $(w \;\; z)$'dir ve yalnızca orijinde 0'dır. Demek ki $c \ne 0$ ise $\{ zw = c \}$, $\mathbb{C}^2$'nin 1 boyutlu bir karmaşık altmanifoldudur. $c = 0$ için orijini çıkarılmış haç da öyledir.

$M$ haçı orijin yakınında bir karmaşık altmanifold değildir. $F$'nin, $p = 0$ ile @eq:hsev-flat içindeki gibi bir harita olduğunu varsayın. $M$, 0 yakınında bir noktadan ibaret değildir ve $\mathbb{C}^2$ içinde açık değildir, dolayısıyla $k = 1$'dir. O zaman $\mathbb{C}$ içindeki küçük bir disk, 0'ın $M$ içindeki bir $N$ komşuluğuna karşılık gelir. Bir noktası çıkarılmış disk bağlantılıdır. Ama 0'ı çıkarılmış $N$, içinde açık olan ve boş olmayan iki parçaya ayrılır; her doğru üzerinde bir parça vardır.
:::

::: check chk:hsev-maps
1. $F(z, w) = (z + w^2, w)$ olsun. $F'$'yi ve ters dönüşümü bulun. $F$ hacimlere ne yapar?
2. $F(z, w) = w^2 - z = 0$ denklemi $(1, 1)$'de ve $(0, 0)$'da geçerlidir. @thm:hsev-inverse teoreminin 2 numaralı maddesi hangi noktada uygulanır ve $g$ nedir?
3. $\{ (z, w) : z^2 + w^2 = 1 \}$, $\mathbb{C}^2$'nin bir karmaşık altmanifoldu mudur?
:::
