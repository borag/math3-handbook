---
title: "Hodge ayrışımı"
source: content/G6-riemann-surfaces/04-hodge-decomposition/05-hodg-decomposition.md
source_hash: "895ef4db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:hodg-smooth-parts gereğince, normu sonlu olan pürüzsüz bir formun @eq:hodg-three-spaces içindeki üç parçası pürüzsüz formlardır. Geriye bir adım kalır: $E$ kapanışının pürüzsüz bir elemanı, bütün $X$ üzerindeki bir $f$ fonksiyonu için $df$'dir.

## Tam formlar

::: lemma lem:hodg-exact (E'nin pürüzsüz elemanları tamdır) {lean="none: the proof needs the square integrable forms and the periods of closed forms on a surface, which Mathlib does not have"}
$X$, kompakt olan ya da olmayan bir Riemann yüzeyi ve $e \in E$, $X$ üzerinde pürüzsüz bir form olsun. O zaman $X$ üzerinde pürüzsüz bir $F$ fonksiyonu için $e = dF$'dir.
:::

::: proof
$\| df_n - e \| \to 0$ olan $f_n \in C^\infty_c(X)$ seçin. @prop:hodg-smooth-parts gereğince $e$ formu kapalıdır. $X$'i $S_i$ harita kareleriyle örtün ve $F_i$, $S_i$ üzerinde $dF_i = e$ olan pürüzsüz bir fonksiyon olsun; böyle bir fonksiyon Poincaré lemması (@thm:drc-poincare-lemma) gereğince vardır. Her $S_i$'yi, üzerinde $F_i$'nin tanımlı olduğu daha büyük bir harita karesinin içinde alabiliriz.

*Bir kare üzerinde bir sınır.* $S$, düzlemde kenarı $s$ olan bir kare ve $g$, $\bar S$ üzerinde ortalama değeri $c$ olan pürüzsüz bir fonksiyon olsun. O zaman
$$ \int_S |g - c|^2 \, dA \le s^2 \int_S (|g_x|^2 + |g_y|^2) \, dA . $$ {#eq:hodg-poincare}
$S$'deki $(x, y)$ ve $(x', y')$ için birinci noktadan ikinciye $(t, y)$ boyunca, sonra $(x', t)$ boyunca gidin. İntegraller için Cauchy-Schwarz gereğince
$$ |g(x, y) - g(x', y')|^2 \le 2 s \int |g_x(t, y)|^2 \, dt + 2 s \int |g_y(x', t)|^2 \, dt . $$
İki nokta üzerinden integral alın. Sağda iki integral $2 s \cdot s^3$ çarpanıyla çıkar. Solda integral $2 s^2 \int_S |g - c|^2 \, dA$'dır, çünkü $g - c$'nin çapraz terimlerinin integrali $0$'dır. Bu, @eq:hodg-poincare eşitsizliğidir.

*Sabitler.* @eq:hodg-poincare eşitsizliğini $S_i$ üzerinde $g = f_n - F_i$'ye uygulayın. Sağ taraf $0$'a gider, çünkü @thm:hodg-weyl teoreminin ispatındaki Adım 5 gereğince $\int_{S_i} (df_n - e) \wedge \star \overline{(df_n - e)} \le \| df_n - e \|^2$'dir. Demek ki şunu sağlayan $c_{n, i}$ sabitleri vardır:
$$ \int_{S_i} |f_n - F_i - c_{n, i}|^2 \, dA \to 0 \qquad (n \to \infty) . $$ {#eq:hodg-local-constants}
$W$, kapanışı $S_i \cap S_j$ içinde olan küçük bir disk olsun. Orada iki haritanın alanları birbirinden sınırlı bir çarpanla ayrılır. $d(F_i - F_j) = 0$ olduğundan $F_i - F_j$, $W$ üzerinde bir $k_W$ sabitidir. $i$ ve $j$ için @eq:hodg-local-constants gereğince $F_i + c_{n, i} - F_j - c_{n, j} = k_W + c_{n, i} - c_{n, j}$ sabitleri $0$'a gider. Demek ki $c_{n, i} - c_{n, j} \to - k_W$'dir. Sol taraf $W$'ye bağlı değildir, dolayısıyla $F_i - F_j$, $S_i \cap S_j$'nin tümü üzerinde aynı sabittir.

*Yapıştırma.* Bir $0$ indisini sabit tutun. $X$ bağlantılı olduğundan her $S_i$, komşuları kesişen bir kareler zinciriyle $S_0$'a bağlanır. Demek ki $c_{n, i} - c_{n, 0}$ bir $c_i$ sayısına yakınsar. $S_i \cap S_j$ üzerinde $F_i + c_i - F_j - c_j = \lim (F_i + c_{n, i} - F_j - c_{n, j}) = 0$ elde ederiz. Demek ki $F_i + c_i$ fonksiyonları birleşip $X$ üzerinde $dF = e$ olan pürüzsüz bir $F$ fonksiyonu oluşturur.
:::

## Teorem

::: theorem thm:hodg-decomposition (Hodge ayrışımı) {lean="none: the proof needs the lemma of Weyl and the square integrable forms on a surface, which Mathlib does not have"}
$X$ bir Riemann yüzeyi ve $\mathcal{H}(X)$, $X$ üzerinde normu sonlu olan harmonik diferansiyellerin uzayı olsun.

1. $L^2(X) = E \oplus E^\star \oplus \mathcal{H}(X)$'tir ve üç kapalı alt uzay birbirine ortogonaldir.
2. $X$ üzerinde $\| \omega \| < \infty$ olan her pürüzsüz $\omega$ $1$-formu için $X$ üzerinde pürüzsüz $f$ ve $g$ fonksiyonları ve bir $h \in \mathcal{H}(X)$ vardır ve şunlar sağlanır:
$$ \omega = h + df + \star dg , \qquad df \in E , \quad \star dg \in E^\star . $$ {#eq:hodg-decomposition}
$h$, $df$ ve $\star dg$ formları biriciktir ve $\| \omega \|^2 = \| h \|^2 + \| df \|^2 + \| \star dg \|^2$'dir.
3. Madde 2'de $\omega$ ancak ve ancak $\star dg = 0$ ise kapalıdır ve $\star \omega$ ancak ve ancak $df = 0$ ise kapalıdır.
:::

::: proof
1. Bu, @thm:hodg-weyl ile birlikte @eq:hodg-three-spaces eşitliğidir.
2. $e$, $e^\star$ ve $h$, $\omega$'nın parçaları olsun. $U = X$ ile @prop:hodg-smooth-parts gereğince $e$ ve $e^\star$ pürüzsüzdür. @lem:hodg-exact gereğince $e = df$'dir. $\star e^\star$ formu $E$'nin pürüzsüz bir elemanıdır, dolayısıyla pürüzsüz bir $g$ için $\star e^\star = - dg$ ve $e^\star = - \star \star e^\star = \star dg$'dir. Parçalar biriciktir ve ortogonaldir.
3. $\star dg = 0$ ise $\omega = h + df$ kapalıdır. $\omega$ kapalı ise @eq:hodg-by-parts gereğince $E^\star$'a ortogonaldir, dolayısıyla $\star dg$ parçası $0$'dır. İkinci iddia için bunu $\star \omega = \star h - dg + \star df$'ye uygulayın.
:::

Kompakt bir yüzey üzerinde her pürüzsüz formun normu sonludur ve $C^\infty_c(X)$ bütün pürüzsüz fonksiyonların uzayıdır. O zaman bütün pürüzsüz $1$-formların @eq:hodg-decomposition ayrışması, **kompakt yüzeyde Hodge ayrışımı**dır (Hodge decomposition on a compact surface).

::: proposition prop:hodg-closed-split (Kapalı formlar) {lean="none: the proof uses the Hodge decomposition on a surface, which Mathlib does not have"}
$X$ kompakt bir Riemann yüzeyi ve $\omega$, $X$ üzerinde kapalı bir $1$-form olsun. $\omega - h$'nin tam olduğu tek bir $h$ harmonik diferansiyeli vardır. $f$ pürüzsüz olmak üzere bütün $\omega + df$ formları arasında normu en küçük olan $h$'dir.
:::

::: proof
*Varlık.* @thm:hodg-decomposition gereğince $\omega = h + df$'dir.

*Biriciklik.* $\omega - h$ ve $\omega - h'$ tam ise $h - h'$ harmonik diferansiyeli pürüzsüz bir $F$ için $dF$'dir. O zaman $d \star dF = 0$'dır, dolayısıyla $F$ kompakt $X$ yüzeyi üzerinde harmoniktir ve @lem:hodg-harmonic-constant gereğince sabittir. Demek ki $h = h'$'dür.

*Norm.* Her $\omega + df_1$, $df_2 \in E$ olmak üzere $h + df_2$'dir, dolayısıyla normunun karesi $\| h \|^2 + \| df_2 \|^2 \ge \| h \|^2$'dir.
:::

Biriciklik için kompaktlık gerekir. $\mathbb{D}$ birim diski üzerinde $dz$ formu harmoniktir, normu $\sqrt{2 \pi}$'dir ve tamdır. Demek ki tam olan bir harmonik form $0$ olmayabilir ve $dz$, $\mathbb{D}$'nin $E$ uzayında değildir.

## Boyut

::: theorem thm:hodg-dimension (Harmonik diferansiyeller ve cins) {lean="none: the proof needs the Hodge decomposition and the genus of a surface, which Mathlib does not have"}
$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi olsun.

1. $H^1(X; \mathbb{C})$'deki her sınıf tek bir harmonik diferansiyel içerir ve $\dim_{\mathbb{C}} \mathcal{H}(X) = 2g$'dir.
2. $\mathcal{H}(X) = \Omega(X) \oplus \overline{\Omega(X)}$ ortogonal bir toplamdır ve $\dim_{\mathbb{C}} \Omega(X) = g$'dir.
3. Her $H_1(X, \mathbb{Z}) \to \mathbb{C}$ homomorfizması, $\alpha, \beta \in \Omega(X)$ olmak üzere tek bir $\alpha + \bar\beta$ formunun periyotlarını verir.
:::

::: proof
1. Birinci iddia @prop:hodg-closed-split önermesidir. Demek ki $\mathcal{H}(X) \to H^1(X; \mathbb{C})$ bir izomorfizmadır. Sağ tarafın karmaşık boyutu $H^1(X)$'in gerçek boyutudur. De Rham teoremi (@thm:drc-de-rham) gereğince bu, $H_1(X, \mathbb{Z})$'nin rankıdır ve @eq:rsurf-euler-genus gereğince $2g$'dir.
2. @prop:hodg-harmonic-split gereğince her harmonik diferansiyel yalnız bir biçimde $\alpha + \bar\beta$'dır. @prop:sdf-orthogonal gereğince iki parça ortogonaldir. Eşlenik almak $\Omega(X)$'i $\overline{\Omega(X)}$'e gönderir ve bir tabanı bir tabana götürür. Demek ki iki uzayın boyutu aynı $d$ sayısıdır ve $2d = 2g$'dir.
3. De Rham teoremi gereğince her homomorfizma kapalı bir formun periyot dönüşümüdür ve bu formun sınıfı @thm:sdf-period-map gereğince biriciktir. Madde 1 gereğince sınıf tek bir harmonik diferansiyel içerir ve madde 2, $\alpha$ ile $\beta$'yı verir.
:::

G4, de Rham teoremini ispatsız ifade eder. Onu $H^1(X)$'in boyutu için ve periyotları verilen kapalı bir formun varlığı için kullanırız; varlık ispatlarında başka hiçbir yerde kullanmayız.

Demek ki $X$'in topolojisi holomorf diferansiyellerin sayısını belirler. Cins $0$, $\Omega(\mathbb{P}^1) = 0$ verir ve bir simit için $\Omega = \mathbb{C} \, dz$'dir. @ex:hodg-l-shape örneğindeki $X_{a, b}$ yüzeyinin, $dz$'nin bir katı olmayan holomorf bir diferansiyeli vardır. Hipereliptik bir yüzey üzerinde $0 \le k \le g - 1$ olan $g$ tane $x^k \, dx/y$ diferansiyeli bir tabandır, çünkü bağımsızdırlar (@prop:sdf-hyperelliptic-differentials). $y^2 = x^5 - 1$ için bunlar $dx/y$ ve $x \, dx/y$'dir.

::: corollary cor:hodg-dbar (Bir form ne zaman ∂̄f'dir) {lean="none: the proof needs the Hodge decomposition and the Dolbeault operators on a surface, which Mathlib does not have"}
$X$ kompakt bir Riemann yüzeyi ve $\eta$, $X$ üzerinde $(0, 1)$ tipinde pürüzsüz bir form olsun. O zaman $X$ üzerinde pürüzsüz bir $f$ fonksiyonu için $\eta = \bar\partial f$ olması, ancak ve ancak bütün $\omega \in \Omega(X)$ için $\int_X \eta \wedge \omega = 0$ ise sağlanır.
:::

::: proof
$\omega \in \Omega(X)$ ve pürüzsüz $f$ için $\bar\partial f \wedge \omega = df \wedge \omega = d(f \omega)$'dır, çünkü $\partial f \wedge \omega = 0$ ve $d\omega = 0$'dır. Demek ki Stokes teoremi gereğince $\int_X \bar\partial f \wedge \omega = 0$'dır.

Tersine, $\eta = h + df_1 + \star df_2$'de $(0, 1)$ tipindeki parçaları alın. $h$'nin parçası, $\theta \in \Omega(X)$ olmak üzere $\bar\theta$'dır ve $\star$, $df_2$'nin $\bar\partial f_2$ parçasını $i$ ile çarpar. Demek ki $\eta = \bar\theta + \bar\partial (f_1 + i f_2)$'dir. $\int_X \eta \wedge \theta = 0$ ise ispatın birinci parçası gereğince $\int_X \bar\theta \wedge \theta = 0$'dır. Ama @thm:sdf-positivity gereğince $i \int_X \theta \wedge \bar\theta = \| \theta \|^2$'dir, dolayısıyla $\theta = 0$'dır.
:::

Demek ki $(0, 1)$ tipindeki formlar, $\bar\partial f$'ler modülünde, boyutu $g$ olan bir uzay oluşturur. Bölüm 6 bu sayımı Riemann-Roch teoremi için kullanır.

## Ayrık bir model

Aynı cebir, karelerden yapıştırılmış bir yüzey üzerinde de işler. $N_0$, $N_1$ ve $N_2$, her kenara bir yön verilmiş olarak, köşelerin, kenarların ve karelerin sayıları olsun. Ayrık bir fonksiyonun her köşede, ayrık bir $1$-formun her kenarda bir değeri vardır. $d_0$, bir $f$ fonksiyonunu kenarlar boyunca $f(\text{son}) - f(\text{baş})$ farklarına götürsün; $d_1$ de bir $1$-formu karelerin çevresindeki işaretli toplamlarına götürsün. O zaman $d_1 d_0 = 0$'dır. $\mathbb{R}^{N_1}$'in alışılmış iç çarpımıyla $\operatorname{im} d_0$ ve $\operatorname{im} d_1^{\mathsf T}$ alt uzayları ortogonaldir ve ikisine de ortogonal olan, $\ker d_1 \cap \ker d_0^{\mathsf T}$, yani ayrık harmonik formlardır. Demek ki

$$ \mathbb{R}^{N_1} = \operatorname{im} d_0 \oplus \operatorname{im} d_1^{\mathsf T} \oplus (\ker d_1 \cap \ker d_0^{\mathsf T}) . $$ {#eq:hodg-discrete}

Kompakt, bağlantılı ve yönlendirilmiş bir yüzey üzerinde $\ker d_0$ ve $\ker d_1^{\mathsf T}$ sabitlerdir. Demek ki ranklar $N_0 - 1$ ve $N_2 - 1$'dir ve harmonik formların boyutu $N_1 - (N_0 - 1) - (N_2 - 1) = 2 - \chi = 2g$'dir.

::: algorithm alg:hodg-discrete-hodge (Ayrık harmonik 1-formlar)
Girdi: karelerden yapıştırılmış, her karenin yönlü dört kenarıyla ve her kenarın iki ucuyla verilen bir yüzey. Çıktı: ayrık harmonik $1$-formların uzayının boyutu.

1. $N_1 \times N_0$ boyutlu $d_0$ ve $N_2 \times N_1$ boyutlu $d_1$ matrislerini kurun ve $d_1 d_0 = 0$ olduğunu kontrol edin.
2. $d_1$'i $d_0^{\mathsf T}$'nin üstüne koyup $N_1$ sütunlu bir $M$ matrisi oluşturun.
3. $M$'nin $r$ rankını kesin kesirlerle yok ederek hesaplayın. $N_1 - r$'yi döndürün.
:::

::: lean alg:hodg-discrete-hodge
:::

```go file=examples/G6/harmonic/harmonic.go region=hodge
// HarmonicDim returns the dimension of the space of the discrete harmonic
// 1-forms: the number of edges minus the rank of d_1 stacked on the
// transpose of d_0.
func HarmonicDim(s Surface) (int, error) {
    m := make([][]*big.Rat, len(s.Squares)+s.Vertices)
    for i := range m {
        m[i] = make([]*big.Rat, len(s.Edges))
        for e := range m[i] {
            m[i][e] = new(big.Rat)
        }
    }
    add := func(row, e int, v int64) {
        m[row][e].Add(m[row][e], big.NewRat(v, 1))
    }
    for i, sq := range s.Squares {
        sum := make([]int, s.Vertices) // d_0^T applied to row i of d_1
        for _, k := range sq {
            e, sign := k, 1
            if k < 0 {
                e, sign = ^k, -1
            }
            add(i, e, int64(sign))
            sum[s.Edges[e][1]] += sign
            sum[s.Edges[e][0]] -= sign
        }
        for _, v := range sum {
            if v != 0 {
                return 0, fmt.Errorf("harmonic: the sides of square %d do not close up", i)
            }
        }
    }
    for e, ends := range s.Edges {
        add(len(s.Squares)+ends[1], e, 1)
        add(len(s.Squares)+ends[0], e, -1)
    }
    return len(s.Edges) - rank(m), nil
}
```

Simidin $n \times n$ ızgarası üzerinde $N_0 = N_2 = n^2$ ve $N_1 = 2n^2$'dir, dolayısıyla boyut $2n^2 - 2(n^2 - 1) = 2$'dir. @ex:hodg-l-shape örneğindeki $X_{1, 1}$ yüzeyi üzerinde, her birim kare $k^2$ kareye kesildiğinde, $N_1 = 6k^2$, $N_2 = 3k^2$ ve $N_0 = 3k^2 - 2$'dir. Boyut $6k^2 - (3k^2 - 3) - (3k^2 - 1) = 4$'tür. Paketin testleri ikisini de doğrular.

::: check chk:hodg-decomposition
1. Kare simit üzerinde $\omega = (1 + \cos 2 \pi x) \, dx + 2 \, dy$'nin sınıfındaki harmonik diferansiyeli ve onun normunu bulun.
2. Kompakt olmayan $\mathbb{D}$ yüzeyi için @thm:hodg-dimension teoreminin 1. maddesinin doğru olmadığını $dz$ ile gösterin. Üç madde $\mathbb{P}^1$ için ne söyler?
3. Bir küpün altı karesinden yapıştırılmış küre üzerinde ayrık harmonik $1$-formların boyutunu hesaplayın.
:::
