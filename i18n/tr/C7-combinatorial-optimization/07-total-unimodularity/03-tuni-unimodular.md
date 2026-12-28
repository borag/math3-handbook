---
title: Tümüyle unimodüler matrisler
source: content/C7-combinatorial-optimization/07-total-unimodularity/03-tuni-unimodular.md
source_hash: "89838ab8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:tuni-by-hand içindeki köşe tam sayılıydı, çünkü determinant $-1$'di. Cramer kuralı bunu açıklar: verileri tam sayı olan bir $Bz = d$ sistemi için çözümün her elemanı, bir tam sayının $\det B$'ye oranıdır (@cor:cramer). $\det B = \pm 1$ ise bütün elemanlar tam sayıdır. En iyi köşede hangi satırların eşitlikle sağlandığı maliyetlere bağlıdır. Bu yüzden daha fazlasını isteriz: *her* kare alt matris uysal olmalıdır.

## Tanım

::: definition def:tuni-tu (Tümüyle unimodüler matris)
Her kare alt matrisinin determinantı $0$, $1$ ya da $-1$ olan bir matrise **tümüyle unimodüler matris** (totally unimodular matrix) denir.
:::

Bir kare alt matris, bazı satırlarla ve aynı sayıda sütunla verilir; bunların yan yana olması gerekmez. @fig:tuni-minors bunların dördünü gösterir. Tek satırlı alt matrisler elemanlardır. Demek ki tümüyle unimodüler bir matrisin bütün elemanları $0$, $1$ ya da $-1$'dir.

::: figure fig:tuni-minors {fig=c7-tuni-minors width=0.95}
Aynı matrisin, determinantları $1$, $0$, $-1$ ve $-2$ olan dört alt matrisi. Sonuncusu 1, 2, 3 numaralı satır ve sütunlardan oluşur ve matrisin tümüyle unimodüler olmadığını gösterir.
:::

::: example ex:tuni-triangle-matrix (Üçgen)
Bir üçgenin köşeleri 1, 2, 3 ve ayrıtları 12, 13, 23 olsun. Her köşe için bir satırı ve her ayrıt için bir sütunu olan matris şudur:
$$ B = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{pmatrix}, \qquad \det B = 1 \cdot (0 - 1) - 1 \cdot (1 - 0) + 0 = -2 . $$
Daha küçük bütün alt matrislerin determinantları $0, 1, -1$'dir. $B$ matrisi, resimdeki (d) alt matrisidir. $Bz = (1, 1, 1)$ denklemlerinin çözümü $(\frac12, \frac12, \frac12)$'dir.
:::

Tanımla yapılan bir test, bütün kare alt matrisler üzerinde bir döngüdür:

```go file=examples/C7/integer/matrix.go region=determinants
for k := 1; k <= min(m, n); k++ {
    for r := uint(1); r < 1<<m; r++ {
        for c := uint(1); c < 1<<n; c++ {
            if bits.OnesCount(r) != k || bits.OnesCount(c) != k {
                continue
            }
            if d := Det(Submatrix(a, members(r), members(c))); d < -1 || d > 1 {
                return false, members(r), members(c)
            }
        }
    }
}
return true, nil, nil
```

$m \le n$ olan bir $m \times n$ matrisin bunlardan $2^m$'den fazlası olabilir, dolayısıyla bu yalnızca küçük matrisler içindir. Aynı nedenle, bilinenlerden yeni tümüyle unimodüler matrisler yapan kurallar isteriz.

::: lemma lem:tuni-operations (Özelliği koruyan işlemler) {lean="none: Mathlib has most of these facts, as Matrix.IsTotallyUnimodular.transpose, .submatrix, .reindex and Matrix.fromRows_one_isTotallyUnimodular_iff"}
$A$ tümüyle unimodüler olsun. O zaman aşağıdaki matrislerin her biri de tümüyle unimodülerdir:

1. $A$'nın devriği ve satırlarının ya da sütunlarının bir permütasyonundan sonra $A$;
2. bir satırı ya da bir sütunu silindikten, yinelendikten ya da $-1$ ile çarpıldıktan sonra $A$;
3. 0 olan ya da tek bir elemanı $1$ ya da $-1$, öbür elemanları sıfır olan yeni bir satır ya da sütun eklenmiş $A$.
:::

::: proof
$C$, yeni matrisin bir kare alt matrisi olsun. Onu $A$'nın bir alt matrisiyle karşılaştırırız.

*Madde 1.* Bir kare matrisin devriğinin determinantı aynıdır; satırların ya da sütunların bir permütasyonu da en çok işareti değiştirir.

*Madde 2.* Bir satırı silersek $C$, $A$'nın bir alt matrisidir. $C$ bir satırın iki kopyasını içeriyorsa $\det C = 0$'dır. Bir kopyasını içeriyorsa, satırların sırası farkıyla, $A$'nın bir alt matrisidir. $-1$ çarpanı en çok $\det C$'nin işaretini değiştirir. Madde 1 gereğince sütunlar için de aynısı geçerlidir.

*Madde 3.* $C$ yeni satıra değmiyorsa $A$'nın bir alt matrisidir. Yeni satıra yalnızca sıfırlarda değiyorsa $\det C = 0$'dır. Aksi hâlde $C$, bu satırın $\pm 1$ elemanını içerir. Satır boyunca açarız (@prop:cofactor-expansion): $C'$, $A$'nın bir alt matrisi olmak üzere $\det C$, $\pm \det C'$'dür ya da $C$'nin yalnızca bir satırı varsa $\pm 1$'dir. Sütunlar için madde 1'i kullanın.
:::

Demek ki $A$ tümüyle unimodülerse $(A, I)$, $\binom{A}{-I}$ matrisi ve $\binom{A}{-A}$ matrisi de öyledir. Sonuncusu için bütün satırları yineler ve kopyaları $-1$ ile çarparız. Doğrusal programların ihtiyaç duyduğu, bu üst üste konmuş matrislerdir: bilinmeyenlerin işaretleri, sınırlar ve denklemler yeni satırlardır.

## Bütün köşeler tam sayılıdır

::: lemma lem:tuni-integral (Tümüyle unimodüler sistemler) {lean="none: Mathlib has no faces of a system of inequalities"}
$M$ tümüyle unimodüler bir $m \times n$ matris ve $d \in \mathbb{Z}^m$ olsun. O zaman $\{x \in \mathbb{R}^n : Mx \le d\}$ çokyüzlüsü tam sayılıdır.
:::

::: proof
$F$ bir minimal yüz olsun. @thm:pldy-faces gereğince $F = \{x : M_I x = d_I\}$ olan bir $I$ satır kümesi vardır. $F$'de bir tam sayı noktası bulmalıyız. $r$, $M_I$'nın rankı olsun. $r = 0$ ise $M_I$'nın yalnızca sıfır satırları vardır ya da $I$ boştur. $F$ boş olmadığından $d_I$'nın bütün elemanları 0'dır ve $x = 0$, $F$'dedir.

$r \ge 1$ olsun. $r$ tane doğrusal bağımsız $R \subseteq I$ satırı seçin. $F$ boş olmadığından $M_I x = d_I$'nın öbür denklemleri $R$'nin denklemlerinden çıkar. $M_R$ matrisinin rankı $r$'dir, dolayısıyla $r$ tane doğrusal bağımsız $J$ sütunu vardır. $B$, satırları $R$ ve sütunları $J$ olan kare alt matris olsun. O zaman $\det B \neq 0$'dır, dolayısıyla $\det B = \pm 1$'dir. @cor:cramer gereğince $Bz = d_R$ sisteminin, elemanları tam sayı olan bir $z$ çözümü vardır, çünkü paylar tam sayılı matrislerin determinantlarıdır. $j \in J$ için $x_j = z_j$, öbür durumlarda $x_j = 0$ alın. O zaman $M_R x = d_R$'dir, dolayısıyla $x$, $F$'nin bir tam sayı noktasıdır.
:::

Karşıtı, verilen bir sağ taraf için yanlıştır: bir çokyüzlü şans eseri tam sayılı olabilir. Ama sistem *bütün* tam sayılı sağ taraflar için tam sayılıysa matris tümüyle unimodüler olmak zorundadır. Bu, Hoffman ve Kruskal teoremidir [@hoffmankruskal1956].

::: theorem thm:tuni-hoffman-kruskal (Hoffman ve Kruskal) {lean="none: Mathlib has the definition of totally unimodular, but no polyhedra of a system of inequalities"}
$A$ tam sayılı bir $m \times n$ matris olsun. O zaman $A$, ancak ve ancak $\{x \in \mathbb{R}^n : Ax \le b, \ x \ge 0\}$ çokyüzlüsü her $b \in \mathbb{Z}^m$ için tam sayılıysa tümüyle unimodülerdir.
:::

::: proof
$A$ tümüyle unimodüler olsun. Çokyüzlünün sistemi, $M = \binom{A}{-I}$ ve $d = \binom{b}{0}$ ile $Mx \le d$'dir. @lem:tuni-operations gereğince $M$ matrisi tümüyle unimodülerdir. Demek ki @lem:tuni-integral gereğince çokyüzlü tam sayılıdır.

Şimdi $A$ tümüyle unimodüler olmasın. Tam sayılı olmayan bir köşe veren bir sağ taraf arıyoruz. Satırları $R$, sütunları $J$ olan ve $\lvert \det B \rvert \ge 2$'yi sağlayan bir $B$ kare alt matrisi vardır. $k$, satırlarının sayısı olsun. $B^{-1}$'in yalnızca tam sayı elemanları olsaydı $\det B \cdot \det B^{-1} = 1$ iki tam sayının bir çarpımı olurdu ve $\det B$, $\pm 1$ olurdu. Demek ki en az bir $B^{-1}e_i$ sütunu tam sayılı değildir. Öyle büyük bir $t \ge 0$ tam sayısı seçin ki
$$ z = B^{-1}e_i + (t, t, \dots, t) $$
vektörünün negatif elemanı olmasın. $z$ vektörü tam sayılı değildir, ama $Bz = e_i + B(t, \dots, t)$ tam sayılıdır.

$\bar x$'i, $j \in J$ için $\bar x_j = z_j$ ve öbür sütunlar için $\bar x_j = 0$ ile tanımlayın. $b$'yi, $l \in R$ satırları için $b_l = a_l \bar x$ ve öbür satırlar için $b_l = \lceil a_l \bar x \rceil$ ile tanımlayın. $l \in R$ için $a_l \bar x$ sayısı $Bz$'nin bir elemanıdır. Demek ki $b$ bir tam sayı vektörüdür ve $\bar x$, $P = \{x : Ax \le b, \ x \ge 0\}$ çokyüzlüsünün bir noktasıdır.

$\bar x$ noktası bir köşedir. $l \in R$ olan $k$ tane $a_l x \le b_l$ satırını ve $j \notin J$ olan $n - k$ tane $x_j \ge 0$ satırını eşitlikle sağlar. Bu $n$ satır doğrusal bağımsızdır: $l \in R$ için $a_l x = 0$ ve $j \notin J$ için $x_j = 0$ ise $B x_J = 0$'dır, dolayısıyla $x = 0$'dır. @prop:cvxs-extreme-active gereğince $\bar x$ noktası bir köşedir. @thm:pldy-faces gereğince $\{\bar x\}$ kümesi bir minimal yüzdür. Hiç tam sayı noktası içermez, dolayısıyla $P$ tam sayılı değildir.
:::

::: example ex:tuni-bad-side (Üçgen için ispat)
$A = B$, @ex:tuni-triangle-matrix içindeki matris olsun. $B^{-1}$'in birinci sütunu $(\frac12, \frac12, -\frac12)$'dir; bunu bir çarpımla kontrol edebilirsiniz. $t = 1$ ile $z = (\frac32, \frac32, \frac12)$ ve $b = Bz = (3, 2, 2)$ elde ederiz. Demek ki koşulları $x_1 + x_2 \le 3$, $x_1 + x_3 \le 2$, $x_2 + x_3 \le 2$ ve $x \ge 0$ olan programın $(\frac32, \frac32, \frac12)$ köşesi vardır. Üç satırın toplamının yarısı $x_1 + x_2 + x_3 \le \frac72$ verir. Bu, köşenin değeridir ve tam sayı noktaları yalnızca 3'e ulaşır.
:::

## İki programda da tam sayılı cevaplar

Maliyetler teoremde geçmez. Aşağıdaki sonuç, en sık kullandığımız biçimdir.

::: corollary cor:tuni-both-integer (İki tarafta da tam sayılı çözümler) {lean="none: needs the duality theorem and the faces of a polyhedron"}
$A$ tümüyle unimodüler olsun ve
$$ \max cx \quad \text{kısıtlar:} \quad Ax \le b, \quad x \ge 0 $$ {#eq:tuni-primal}
programının sonlu bir optimumu olsun. $b$'nin elemanları tam sayıysa programın, elemanları tam sayı olan bir optimal çözümü vardır. $c$'nin elemanları tam sayıysa, $yA \ge c$, $y \ge 0$ kısıtlı $\min yb$ dual programının, elemanları tam sayı olan bir optimal çözümü vardır. Bazı satırlar denklemse ya da $\ge$ içeriyorsa, bazı bilinmeyenler serbestse ve $l_j \le x_j \le u_j$ sınırları varsa da aynısı geçerlidir. Sınırlar sağ tarafa aittir, dolayısıyla birinci iddia için tam sayı olmaları gerekir.
:::

::: proof
Birinci programı, $Mx \le d$ kısıtıyla $\max cx$ olarak yeniden yazın. $\ge$ içeren bir satır $-1$ ile çarpılır; bir denklem de $a_i$ ve $-a_i$ olmak üzere iki satır verir. Bir bilinmeyenin işareti ya da bir sınır bir $\pm e_j$ satırı verir. @lem:tuni-operations gereğince $M$ matrisi tümüyle unimodülerdir; $b$ ve sınırlar tam sayılıysa $d$ bir tam sayı vektörüdür. Optimal noktalar bir minimal yüz içerir (@cor:pldy-optimal-face) ve bu yüz, @lem:tuni-integral gereğince bir tam sayı noktası içerir. Bu, primal program için olan iddiadır.

@prop:pldy-duality gereğince dual programın da sonlu bir optimumu vardır. Satırları $A$'nın sütunlarıdır, sağ tarafı $c$'dir ve koşulları aynı türlerdendir. Sınırlar varsa her sınır için bir tane olmak üzere daha çok bilinmeyeni vardır ve bunların sütunları $\pm e_j$'dir. Demek ki matrisi, tümüyle unimodüler olan bir matrisin devriğidir ve ispatın birinci kısmı ona uygulanır.
:::

Demek ki bu matrisler için en iyi tam sayı noktası en iyi nokta kadar iyidir ve @prop:gopt-lp-certificate içindeki iyi karakterizasyon, iki tarafta da tam sayılı sertifikalarla geçerlidir. Kısım 7.5'in min-maks teoremleri böyle ortaya çıkar.

::: pitfall pit:tuni-right-side (Sağ taraf tam sayılı olmalıdır)
$b$ bir tam sayı vektörü değilse tümüyle unimodüler bir matris yardım etmez. $x \le \frac12$ kısıtlı $\max x$ programının matrisi $(1)$'dir. Ayrıca toplam ücrete konan bir sınır gibi fazladan bir satır, genellikle özelliği yok eder.
:::

Bir matrisin tümüyle unimodüler olduğunu bütün determinantları olmadan nasıl görürüz? Sonraki iki kısım iki cevap verir: satırların bir boyaması ve matrisin arkasındaki bir ağaç.

::: check chk:tuni-unimodular
1. $\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$ matrisi tümüyle unimodüler midir? $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ öyle midir?
2. $\{x \ge 0 : x_1 + x_2 \le b_1, \ -x_1 + x_2 \le b_2\}$ çokyüzlüsünün tam sayılı olmayan bir köşesi olacak biçimde bir $b \in \mathbb{Z}^2$ bulun.
3. $A$ tümüyle unimodüler olsun. $\{x : Ax = b, \ 0 \le x \le u\}$ çokyüzlüsü, bütün $b$ ve $u$ tam sayı vektörleri için neden tam sayılıdır?
4. @lem:tuni-integral için verilen ispat, $d$'nin bir tam sayı vektörü olduğunu nerede kullanır?
:::
