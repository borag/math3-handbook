---
title: Simpleks yöntemi
source: content/C4-optimization/05-linear-programming/03-lpsx-simplex.md
source_hash: "4375f9d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diyet bölgesinin maliyeti $18$ olan $(6, 0)$ köşesinden başlayın. Bu köşeden iki ayrıt çıkar: biri $x_2 = 0$ ekseni boyunca, öbürü $x_1 + 3x_2 = 6$ doğrusu boyunca uzanır. Eksen boyunca maliyet artar. Doğru boyunca maliyet azalır ve ayrıt $(\frac32, \frac32)$ köşesinde bitene kadar azalmayı sürdürür. Bu kısım böyle bir yürüyüşü, herhangi bir boyuttaki problemler için cebire çevirir.

## İndirgenmiş maliyetler

Bir olurlu $B$ tabanı ve onun temel olurlu çözümü $x$ olsun. $Ax' = b$ denkleminin her $x'$ çözümü, temel olmayan elemanlarıyla belirlenir, çünkü $A_B x'_B = b - \sum_{j \in N} x'_j A_j$. O hâlde $x'$ noktasının maliyeti de temel olmayan elemanların bir fonksiyonudur ve katsayıları indirgenmiş maliyetlerdir.

::: definition def:lpsx-reduced-cost (İndirgenmiş maliyet)
$B$ bir taban olsun ve $y \in \mathbb{R}^m$, $A_B^{\mathsf T} y = c_B$ denkleminin çözümü olsun. Şu sayıya $j$ sütununun **indirgenmiş maliyet**i (reduced cost) denir:
$$ \bar c_j = c_j - \langle y, A_j \rangle = c_j - \langle c_B, A_B^{-1} A_j \rangle . $$ {#eq:lpsx-reduced-cost}
$y_i$ sayılarına $B$'nin simpleks çarpanları denir.
:::

::: lean def:lpsx-reduced-cost
:::

Temel sütunların indirgenmiş maliyetleri $0$'dır, çünkü $\langle y, A_{B(i)} \rangle = (A_B^{\mathsf T} y)_i = c_{B(i)}$.

::: proposition prop:lpsx-cost-identity (Maliyet, temel olmayan değişkenler cinsinden)
$x$, $B$'nin temel çözümü olsun. $Ax' = b$ koşulunu sağlayan her $x'$ için şu eşitlik geçerlidir:
$$ \langle c, x' \rangle = \langle c, x \rangle + \sum_{j \in N} \bar c_j x'_j . $$ {#eq:lpsx-cost-identity}
:::

::: proof
$\bar c = c - A^{\mathsf T} y$ ve $\bar c_B = 0$ olduğundan $\langle c, x' \rangle - \langle y, Ax' \rangle = \langle \bar c, x' \rangle = \sum_{j \in N} \bar c_j x'_j$ olur. Ayrıca $\langle y, Ax' \rangle = \langle y, b \rangle = \langle y, A_B x_B \rangle = \langle A_B^{\mathsf T} y, x_B \rangle = \langle c_B, x_B \rangle = \langle c, x \rangle$.
:::

::: lean prop:lpsx-cost-identity
:::

::: proposition prop:lpsx-optimality-test (Optimallik testi)
$x$, $B$'nin temel olurlu çözümüyse ve her $j$ için $\bar c_j \ge 0$ ise $x$ optimaldir.
:::

::: proof
$x' \in P$ için bütün $x'_j \ge 0$ olduğundan @eq:lpsx-cost-identity içindeki toplamın her terimi $\ge 0$'dır ve $\langle c, x' \rangle \ge \langle c, x \rangle$ olur.
:::

::: lean prop:lpsx-optimality-test
:::

Bir $\bar c_s < 0$ varsa @eq:lpsx-cost-identity şunu söyler: $x_s$ değişkeni $0$'dan büyürken ve öbür temel olmayan değişkenler $0$'da kalırken maliyet düşer. $d = A_B^{-1} A_s$ olsun. $x'_s = \theta$ ve öbür $j \in N$ için $x'_j = 0$ olan noktalar şunlardır:
$$ x'_B = x_B - \theta d , \qquad x'_s = \theta , \qquad \langle c, x' \rangle = \langle c, x \rangle + \theta \, \bar c_s . $$ {#eq:lpsx-edge}
Bu noktalar, $x_B - \theta d \ge 0$ olduğu sürece $P$ içinde kalır. Geometrik olarak, $\theta \ge 0$ olan noktalar $x$'ten çıkan bir ışın oluşturur ve bu ışın boyunca $j \in N$, $j \ne s$ için bütün $x_j = 0$ kısıtları aktif kalır. Bunlar $n - m - 1$ bağımsız kısıttır. Bu yüzden $x$, tam $n - m$ elemanı sıfır olan bir köşeyse ışın $P$'nin bir ayrıtı boyunca ilerler.

::: proposition prop:lpsx-ratio-test (Oran testi) {lean="none: the proof that the new list is a feasible basis needs long matrix algebra that Mathlib does not have"}
$B$ olurlu bir taban olsun, $\bar c_s < 0$ olsun ve $d = A_B^{-1} A_s$ vektörünün pozitif bir elemanı bulunsun. $\theta^*$ şu sayı olsun:
$$ \theta^* = \min \Big\{ \frac{x_{B(i)}}{d_i} : d_i > 0 \Big\} , $$ {#eq:lpsx-ratio}
$r$ de minimuma ulaşılan bir indis olsun. O zaman $B(r)$ yerine $s$ konarak elde edilen $B'$ listesi olurlu bir tabandır. Temel çözümü, $\theta = \theta^*$ için @eq:lpsx-edge noktasıdır ve maliyeti $\langle c, x \rangle + \theta^* \bar c_s$ olur. Bu maliyet, $\theta^* > 0$ ise $\langle c, x \rangle$'ten düşüktür.
:::

::: proof
$A_B$'nin sütunları $\mathbb{R}^m$'nin bir tabanıdır ve $A_s = A_B d = \sum_i d_i A_{B(i)}$ ile $d_r \ne 0$ geçerlidir. Demek ki $A_{B(r)}$, $A_s$ ile $B$'nin öbür sütunlarının bir bileşimidir ve $B'$ sütunları da $\mathbb{R}^m$'yi gerer. Dolayısıyla $A_{B'}$ tersinirdir. $x'$, $\theta = \theta^*$ için @eq:lpsx-edge noktası olsun. $d_i \le 0$ için $x'_{B(i)} = x_{B(i)} - \theta^* d_i \ge 0$ olur. $d_i > 0$ için $\theta^* \le x_{B(i)} / d_i$ eşitsizliği $x'_{B(i)} \ge 0$ verir ve $i = r$ için eşitlik vardır. Böylece $x' \ge 0$, $Ax' = b$ olur ve $x'$, $B'$ dışında $0$'dır. @eq:lpsx-basic gereğince bu, $B'$'nin temel çözümüdür.
:::

@eq:lpsx-ratio kuralına **oran testi** (ratio test) denir. $x_s$ büyürken $0$'a ilk ulaşan $x_{B(r)}$ temel değişkenini seçer ve bu değişken tabandan çıkar. $x_s$ değişkeni ise tabana girer. $d$'nin hiçbir elemanı pozitif değilse yürüyüşü hiçbir şey durdurmaz.

::: proposition prop:lpsx-unbounded (Sınırsızlık)
$B$ olurlu bir taban olsun, $\bar c_s < 0$ olsun ve $d = A_B^{-1} A_s \le 0$ olsun. O zaman @eq:lpsx-edge noktaları her $\theta \ge 0$ için $P$ içindedir ve $p^* = -\infty$ olur.
:::

::: proof
$d \le 0$ ve $\theta \ge 0$ için $x_B - \theta d \ge x_B \ge 0$ olur ve $\langle c, x \rangle + \theta \bar c_s$ maliyeti $-\infty$'a ıraksar.
:::

::: lean prop:lpsx-unbounded
:::

İspattaki ışın bir sınırsızlık sertifikasıdır: $Az = 0$, $z \ge 0$ ve $\langle c, z \rangle < 0$ koşullarını sağlayan bir $z$ yönüdür.

## Tablo

Tek bir adımı yineleyen şu yönteme **simpleks yöntemi** (simplex method) denir: indirgenmiş maliyetleri test edin, $\bar c_s < 0$ olan bir giren $s$ sütunu seçin, çıkan $r$ satırını oran testiyle bulun ve ikisinin yerini değiştirin. Adımın gereksindiği bütün sayılar tek bir tabloya sığar.

::: definition def:lpsx-tableau (Simpleks tablosu)
Olurlu bir $B$ tabanının **simpleks tablosu** (simplex tableau), $(m + 1) \times (n + 1)$ boyutlu şu tablodur:
$$ \begin{array}{c|c} A_B^{-1} A & A_B^{-1} b \\ \hline \bar c^{\mathsf T} & -\langle c_B, x_B \rangle \end{array} $$
Üst kısmın $i$. satırı $x_{B(i)}$ temel değişkenine aittir ve son elemanı $x_{B(i)}$'nin değeridir. Alt satır indirgenmiş maliyetleri ve son yerinde $x$'in maliyetinin negatifini taşır.
:::

::: lean def:lpsx-tableau
:::

Üst kısmın $j$ sütunu $A_B^{-1} A_j$ olduğundan $s$ sütunu, oran testindeki $d$ vektörüdür ve temel sütunlar bir birim matris oluşturur. $(r, s)$ elemanı üzerindeki pivot, Gauss-Jordan yok etmesinin bir adımıdır. $r$ satırını $d_r$'ye böler ve $s$ sütununun öbür elemanlarını sıfırlamak için bu satırın katlarını öbür satırlardan, alt satır dahil, çıkarır.

::: proposition prop:lpsx-pivot (Pivot bir sonraki tabloyu verir) {lean="none: the proof that the pivot gives the new tableau needs long row operation algebra"}
$B'$, @prop:lpsx-ratio-test içindeki taban olsun. $(r, s)$ elemanı üzerindeki pivot, $B$'nin tablosunu $B'$'nin tablosuna dönüştürür.
:::

::: proof
Satır işlemleri üst kısmı soldan tersinir bir $E$ matrisiyle çarpar. Yeni üst kısım, tersinir $M = E A_B^{-1}$ ile $M [A \mid b]$ olur. Bu matriste $B'$ sütunları, $B'$ sırasıyla, birim vektörlerdir. Yani $M A_{B'} = I$ ve $M = A_{B'}^{-1}$ olur. Alt satır başlangıçta $[c^{\mathsf T} - y^{\mathsf T} A \mid -\langle y, b \rangle]$ biçimindedir ve pivot, $[A \mid b]$ satırlarının bir bileşiminin katını çıkarır. Böylece alt satır, bir $y'$ için $[c^{\mathsf T} - y'^{\mathsf T} A \mid -\langle y', b \rangle]$ biçiminde kalır. $B'$ sütunlarındaki elemanları $0$'dır, dolayısıyla $A_{B'}^{\mathsf T} y' = c_{B'}$ olur. Bu, $y'$'yü $B'$'nin simpleks çarpanları vektörü yapar ve @prop:lpsx-cost-identity ispatındaki gibi $\langle y', b \rangle = \langle c_{B'}, x'_{B'} \rangle$ olur.
:::

$s$ seçimi kuralına pivot kuralı denir. Dantzig kuralı, indirgenmiş maliyeti en negatif olan sütunu alır. Bu, $x_s$'nin birimi başına en dik iniş kuralıdır. @sec:lpsx-degeneracy içindeki Bland kuralı, indirgenmiş maliyeti negatif olan ilk sütunu alır.

::: algorithm alg:lpsx-tableau (Tablo ile simpleks yöntemi) {lean="none: Mathlib has no simplex method, and a Lean version with a proof of correctness would be long"}
Girdi: olurlu bir $B$ tabanının tablosu ve bir pivot kuralı.
1. her $j$ için $\bar c_j \ge 0$ ise: durun, $x$ optimaldir
2. pivot kuralıyla $\bar c_s < 0$ olan bir $s$ seçin
3. üst kısımda $s$ sütununun pozitif elemanı yoksa: durun, $p^* = -\infty$
4. $r$'yi oran testiyle (@eq:lpsx-ratio) seçin; eşitlik varsa temel değişkeninin indisi en küçük olan satırı alın
5. $(r, s)$ üzerinde pivot yapın, $B(r) \leftarrow s$ olsun ve adım 1'e gidin
:::

`simplex` paketi, testlerin her elemanı denetleyebilmesi için tabloyu Go'nun `big.Rat` tipiyle kesin rasyonel aritmetikte saklar. Adım 5'teki pivot:

```go file=examples/C4/simplex/simplex.go region=pivot
p := new(big.Rat).Inv(t.T[r][s])
for j := range t.T[r] {
    t.T[r][j].Mul(t.T[r][j], p) // row r divided by the pivot
}
clear := func(row []*big.Rat) { // row − row[s] · (row r)
    f := new(big.Rat).Set(row[s])
    if f.Sign() == 0 {
        return
    }
    for j := range row {
        row[j].Sub(row[j], new(big.Rat).Mul(f, t.T[r][j]))
    }
}
for i := range t.T {
    if i != r {
        clear(t.T[i])
    }
}
clear(t.R)
t.Basis[r] = s
t.Pivots++
```

Giren sütunun iki kural altındaki seçimi ve oran testi:

```go file=examples/C4/simplex/simplex.go region=entering
s := -1
for j := 0; j < len(t.R)-1; j++ {
    if t.R[j].Sign() >= 0 {
        continue
    }
    if rule == Bland {
        return j // the first negative reduced cost
    }
    if s < 0 || t.R[j].Cmp(t.R[s]) < 0 {
        s = j // the most negative reduced cost
    }
}
return s
```

```go file=examples/C4/simplex/simplex.go region=ratio-test
n := len(t.R) - 1
r := -1
var best *big.Rat
for i := range t.T {
    if t.T[i][s].Sign() <= 0 {
        continue
    }
    ratio := new(big.Rat).Quo(t.T[i][n], t.T[i][s]) // how far x_s can rise before x_Basis[i] reaches 0
    if r < 0 || ratio.Cmp(best) < 0 || (ratio.Cmp(best) == 0 && t.Basis[i] < t.Basis[r]) {
        r, best = i, ratio
    }
}
return r
```

## Tablo ile diyet problemi

$(6, 0)$ köşesinin $x_1, s_1, s_2$ tabanından başlayın. $x_1, x_2, s_1, s_2, s_3$ sütunlarıyla tablosu şudur:
$$ \begin{array}{c|ccccc|c} & x_1 & x_2 & s_1 & s_2 & s_3 & \\ \hline x_1 & 1 & 3 & 0 & 0 & -1 & 6 \\ s_1 & 0 & 5 & 1 & 0 & -2 & 8 \\ s_2 & 0 & 2 & 0 & 1 & -1 & 3 \\ \hline & 0 & -7 & 0 & 0 & 3 & -18 \end{array} $$
$x_2$'nin indirgenmiş maliyeti $-7$'dir: ikinci yiyeceğin her birimi maliyeti $7$ düşürür, bu sırada $x_1$, $s_1$ ve $s_2$ denklemleri korumak için ayarlanır ve $s_3$, $0$ kalır. Bu yüzden $x_2$ girer. Sütunundaki oranlar $6/3 = 2$, $8/5$ ve $3/2$'dir. En küçüğü $s_2$ satırındaki $\frac32$'dir, bu yüzden $s_2$ çıkar ve ikinci gereksinim tam karşılanır. Pivot, maliyeti $18 - 7 \cdot \frac32 = \frac{15}2$ olan $(\frac32, \frac32)$ köşesini verir. Yeni tabloda yalnızca $s_3$'ün indirgenmiş maliyeti negatiftir: $-\frac12$. Oranları $3$ ve $1$'dir, bu yüzden $s_1$ çıkar ve yürüyüş, maliyeti $7$ olan $(1, 2)$ noktasında biter. Son alt satır $(0, 0, 1, 1, 0 \mid -7)$ olup negatif eleman içermez. @fig:lpsx-tableau üç tabloyu gösterir.

::: figure fig:lpsx-tableau {fig=c4-lpsx-tableau width=0.95}
Diyet probleminin üç tablosu: maliyeti $18$ olan $(6, 0)$ köşesinden, maliyeti $\frac{15}2$ olan $(\frac32, \frac32)$ köşesi üzerinden, maliyeti $7$ olan $(1, 2)$ köşesine. Her tabloda her temel değişken için bir satır ve altta indirgenmiş maliyetler satırı vardır. Pivot elemanları kutu içindedir: $x_2$ sütununda $2$ ve $s_3$ sütununda $\frac12$. Son alt satırda negatif eleman yoktur, bu yüzden son taban optimaldir.
:::

Yürüyüş iki pivot sürdü. @sec:lpsx-geometry kısmındaki sayım ise on sistem çözer. @fig:lpsx-vertices, $x + 2y + 3z$ ifadesinin maksimumu için @fig:cvxs-polytope içindeki $x + y + z \le \frac52$ ile kesilmiş $[0, 1]^3$ küpünde uzayda bir yürüyüş gösterir.

::: figure fig:lpsx-vertices {fig=c4-lpsx-vertices width=0.95}
Kesilmiş küp üzerinde simpleks yöntemi: orijinden, $x + 2y + 3z$ ifadesinin $(\frac12, 1, 1)$ noktasındaki, değeri $\frac{11}2$ olan maksimumuna. Her adım bir ayrıt boyunca ilerler. (a) Dantzig kuralı önce en büyük katsayılı değişken olan $z$'yi artırır ve $3$ pivot yapar. (b) Bland kuralı önce $x$'i artırır ve $4$ pivot yapar.
:::

## Sonlanma

$\theta^* > 0$ olan her pivot maliyeti düşürür. $\theta^* = 0$ ise taban değişir ama nokta yerinde kalır. Bu ancak bir temel değişken $0$ olduğunda olabilir.

::: theorem thm:lpsx-simplex-finite (Simpleks yöntemi sona erer) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
@eq:lpsx-standard probleminin her temel olurlu çözümünde $x_B > 0$ olsun. O zaman @alg:lpsx-tableau, herhangi bir pivot kuralıyla, sonlu sayıda pivottan sonra ya optimal bir temel olurlu çözümle ya da $p^* = -\infty$ olduğunu kanıtlayan bir sütunla durur.
:::

::: proof
Her pivotta $x_{B(r)} > 0$ ve $d_r > 0$ olduğundan $\theta^* > 0$ olur ve @prop:lpsx-ratio-test gereğince maliyet kesin olarak düşer. Bir taban noktasını ve maliyetini belirler, bu yüzden hiçbir taban iki kez görünmez. En çok $\binom{n}{m}$ taban vardır, dolayısıyla yöntem en çok $\binom{n}{m}$ pivottan sonra durur. Ya @prop:lpsx-optimality-test önermesinin uygulandığı adım 1'de ya da @prop:lpsx-unbounded önermesinin uygulandığı adım 3'te durur.
:::

$\binom{n}{m}$ sınırı, uygulamada olanın çok üstündedir. Diyet probleminde yöntem $2$ pivot yapar ve $10$ tabandan $3$'ünü ziyaret eder. @sec:lpsx-applications ise daha büyük problemlerde pivotları sayar.

::: check chk:lpsx-simplex
İlk diyet tablosunda ikinci yiyeceğin fiyatı $2$ yerine $5$ olsaydı, $x_2$'nin indirgenmiş maliyetini $(6, 0)$ köşesinde hesaplayın. Şimdi hangi değişken girer?
:::
