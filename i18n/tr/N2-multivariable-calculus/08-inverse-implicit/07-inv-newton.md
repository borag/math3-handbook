---
title: "$\\mathbb{R}^n$ içinde Newton yöntemi"
source: content/N2-multivariable-calculus/08-inverse-implicit/07-inv-newton.md
source_hash: "99d9d44f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ters fonksiyon teoreminin ispatı, $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ denklemini tek bir sabit matris olan $D\mathbf{f}(\mathbf{a})^{-1}$ ile yineleyerek çözer. Her adım hatayı en az yarıya indirir. Newton yöntemi ise bunun yerine o anki noktadaki Jacobi matrisini kullanır ve bir çözümün yakınında her adımda doğru basamak sayısını ikiye katlar. N1'de yöntemle tek bir denklem için tanışmıştınız (@alg:newton). Burada yöntem, $n$ bilinmeyenli $n$ denklemden oluşan bir sistemi çözer.

## Adım

$U \subseteq \mathbb{R}^n$ açık olsun ve $\mathbf{F} \colon U \to \mathbb{R}^n$ türevlenebilir olsun. $\mathbf{F}(\mathbf{p}) = \mathbf{0}$ olan bir $\mathbf{p}$ noktası istiyoruz. Bir $\mathbf{x}_k$ tahmininin yakınında dönüşüm, afin yaklaşımına yakındır: $\mathbf{F}(\mathbf{x}) \approx \mathbf{F}(\mathbf{x}_k) + D\mathbf{F}(\mathbf{x}_k)(\mathbf{x} - \mathbf{x}_k)$. Newton yöntemi, afin yaklaşımın sıfırını bir sonraki tahmin olarak alır. $D\mathbf{F}(\mathbf{x}_k)$ tersinir ise bu tahmin şudur:
$$ \mathbf{x}_{k+1} = \mathbf{x}_k - D\mathbf{F}(\mathbf{x}_k)^{-1}\mathbf{F}(\mathbf{x}_k) . $$ {#eq:inv-newton-step}
$n = 1$ için bu, N1'deki $x - f(x)/f'(x)$ adımıdır (@def:newton-iteration). Uygulamada ters matrisi hesaplamazsınız. $D\mathbf{F}(\mathbf{x}_k)\mathbf{s} = -\mathbf{F}(\mathbf{x}_k)$ doğrusal denklem sistemini $\mathbf{s}$ adımı için yok etme ile çözersiniz ve $\mathbf{x}_{k+1} = \mathbf{x}_k + \mathbf{s}$ alırsınız. LU ayrışımı ile yok etme (@alg:lu) yaklaşık $\tfrac23 n^3$ işleme mal olur. Bu, ters matrisin maliyetinin üçte biridir.

::: algorithm alg:newton-rn (Bir sistem için Newton yöntemi)
1. girdi: $\mathbf{F}$, Jacobi matrisi $D\mathbf{F}$, bir $\mathbf{x}_0$ başlangıç noktası, bir $\varepsilon > 0$ toleransı ve en büyük adım sayısı $N$
2. $\mathbf{x} = \mathbf{x}_0$ olsun
3. $k = 1, \dots, N$ için:
4. | $D\mathbf{F}(\mathbf{x})\mathbf{s} = -\mathbf{F}(\mathbf{x})$ sistemini satır değişimli bir LU ayrışımıyla çözün; $D\mathbf{F}(\mathbf{x})$ tekilse başarısızlıkla durun
5. | $\mathbf{x} = \mathbf{x} + \mathbf{s}$ olsun
6. | $\lVert \mathbf{s} \rVert \le \varepsilon$ ise $\mathbf{x}$ değerini döndürün
7. başarısızlıkla durun: $N$ adımda yakınsama yok
:::

Go dilindeki `Solve` fonksiyonu algoritmayı izler. A1'deki `lu` paketinin LU ayrışımını kullanır ve yakınsamayı izleyebilmeniz için bütün yinelemeleri döndürür:

```go file=examples/N2/newtonrn/newtonrn.go region=newton
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < maxIter; k++ {
    fx := f(x)
    for i := range fx {
        fx[i] = -fx[i]
    }
    perm, l, u, err := lu.FactorPivot(jac(x))
    if err != nil {
        return path, err // the Jacobian matrix is singular
    }
    s, err := lu.SolvePivot(perm, l, u, fx) // solve DF(x) s = -F(x)
    if err != nil {
        return path, err
    }
    next := make([]float64, len(x))
    for i := range x {
        next[i] = x[i] + s[i]
    }
    x = next
    path = append(path, x)
    if norm(s) <= tol {
        return path, nil
    }
}
return path, ErrNoConvergence
```

Adım 6'daki test $\mathbf{F}(\mathbf{x})$'e değil, adımın büyüklüğüne bakar. Bir çözümün yakınında $\mathbf{s}$ adımı, adımdan önceki $\mathbf{x}$'in hatası için iyi bir tahmindir. Bu yüzden döndürülen nokta $\mathbf{p}$'ye $\varepsilon$'dan bile daha yakındır.

## Bir örnek

::: example ex:inv-newton-circle (Bir çember ve bir hiperbol)
$x^2 + y^2 = 4$ çemberi ile $xy = 1$ hiperbolü dört noktada kesişir. $\mathbf{F}(x, y) = (x^2 + y^2 - 4, \ xy - 1)$ ile
$$ D\mathbf{F}(x, y) = \begin{bmatrix} 2x & 2y \\ y & x \end{bmatrix} . $$
$\mathbf{x}_0 = (2, 1)$ noktasından başlayın. O zaman $\mathbf{F}(\mathbf{x}_0) = (1, 1)$ olur ve ilk adım şu sistemi çözer:
$$ \begin{bmatrix} 4 & 2 \\ 1 & 2 \end{bmatrix} \mathbf{s} = \begin{bmatrix} -1 \\ -1 \end{bmatrix}, \qquad \mathbf{s} = (0, -0.5), \qquad \mathbf{x}_1 = (2, 0.5) . $$
Sonra $\mathbf{F}(\mathbf{x}_1) = (0.25, 0)$ olur ve ikinci adım şunu çözer:
$$ \begin{bmatrix} 4 & 1 \\ 0.5 & 2 \end{bmatrix} \mathbf{s} = \begin{bmatrix} -0.25 \\ 0 \end{bmatrix}, \qquad \mathbf{s} = \big(-\tfrac{1}{15}, \tfrac{1}{60}\big), \qquad \mathbf{x}_2 = \big(\tfrac{29}{15}, \tfrac{31}{60}\big) \approx (1.93333, 0.51667) . $$
Başlangıç noktasının yakınındaki çözüm $\mathbf{p} = (2\cos 15^\circ, 2\sin 15^\circ) = \big(\tfrac{\sqrt6 + \sqrt2}{2}, \tfrac{\sqrt6 - \sqrt2}{2}\big) \approx (1.9318517, 0.5176381)$ noktasıdır. Gerçekten $x^2 + y^2 = 4$ ve $xy = 4\cos 15^\circ \sin 15^\circ = 2\sin 30^\circ = 1$ olur. $e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$ hataları şöyledir:

| $k$ | $e_k$ | $e_k / e_{k-1}^2$ |
|---|---|---|
| 0 | $4.872 \cdot 10^{-1}$ | |
| 1 | $7.039 \cdot 10^{-2}$ | 0.30 |
| 2 | $1.772 \cdot 10^{-3}$ | 0.36 |
| 3 | $1.502 \cdot 10^{-6}$ | 0.48 |
| 4 | $1.128 \cdot 10^{-12}$ | 0.50 |

Doğru basamak sayısı her adımda yaklaşık iki katına çıkar ve $e_k/e_{k-1}^2$ oranı $0.5$ civarına yerleşir. Go testi bu hataları kontrol eder. @fig:inv-newton-rn-steps içindeki resim iki başka başlangıç noktasından gelen yinelemeleri gösterir. Diğer üç çözüm $-\mathbf{p}$ ve $\pm(2\sin 15^\circ, 2\cos 15^\circ)$ noktalarıdır ve Newton yöntemi bunların her birini, yakınındaki bir başlangıç noktasından bulur.
:::

::: figure fig:inv-newton-rn-steps {fig=n2-newton-rn-steps width=0.95}
$x^2 + y^2 = 4$, $xy = 1$ için Newton yöntemi. (a) Çember, hiperbol (kesikli) ve $(1, 0)$ ile $(0.2, 1.2)$ noktalarından gelen, iki farklı çözüme ulaşan yinelemeler. (b) $(2, 1)$ başlangıcından gelen $e_k$ hatası, logaritmik ölçekte. Eğri giderek daha dik biçimde aşağı doğru kıvrılır: bu karesel yakınsamadır.
:::

## Karesel yakınsama

Tablo, bir $K$ sabiti için $e_{k+1} \le K e_k^2$ olduğunu düşündürür. Aşağıdaki teorem bunu, Jacobi matrisi üzerinde bir Lipschitz koşulu altında ispatlar. Bu teorem, bir çözümün yakınındaki başlangıç noktaları hakkındadır: bir $\mathbf{p}$ çözümünün var olduğunu ve başlangıcın onun yakınında olduğunu varsayar.

::: theorem thm:newton-rn (Newton yönteminin karesel yakınsaması)
$U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{F} \colon U \to \mathbb{R}^n$ türevlenebilir olsun ve $\mathbf{p} \in U$, $\mathbf{F}(\mathbf{p}) = \mathbf{0}$ koşulunu sağlasın. $r > 0$, $\beta$ ve $\gamma$ sayılarının, $\bar B = \bar B(\mathbf{p}, r)$ kapalı yuvarı $U$ içinde kalacak ve $\bar B$ içindeki her $\mathbf{x}, \mathbf{y}$ için şu koşullar sağlanacak biçimde var olduğunu varsayın:
$$ D\mathbf{F}(\mathbf{x}) \text{ tersinirdir ve } \lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le \beta, \qquad \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert . $$
$K = \beta\gamma$ alın. $\rho = \min(r, 1/(2K))$ için $\lVert \mathbf{x}_0 - \mathbf{p} \rVert \le \rho$ ise @eq:inv-newton-step ile verilen Newton yinelemeleri $\bar B(\mathbf{p}, \rho)$ içinde kalır, $\mathbf{p}$'ye yakınsar ve şu eşitsizlik sağlanır:
$$ \lVert \mathbf{x}_{k+1} - \mathbf{p} \rVert \le K \lVert \mathbf{x}_k - \mathbf{p} \rVert^2 \quad \text{şu değerlerin her biri için: } k \ge 0 . $$ {#eq:inv-newton-quadratic}
:::

::: proof
$\mathbf{x}_k$, $\bar B(\mathbf{p}, \rho)$ içinde olsun ve $M = D\mathbf{F}(\mathbf{x}_k)$, $e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$ alalım. $\mathbf{F}(\mathbf{p}) = \mathbf{0}$ olduğundan şu eşitlik sağlanır:
$$ \mathbf{x}_{k+1} - \mathbf{p} = \mathbf{x}_k - \mathbf{p} - M^{-1}\big(\mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{p})\big) = M^{-1}\Big( M(\mathbf{x}_k - \mathbf{p}) - \big(\mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{p})\big) \Big) . $$
Büyük parantezi sınırlamak için $\mathbf{G}(\mathbf{x}) = \mathbf{F}(\mathbf{x}) - M\mathbf{x}$ diyelim. Parantez $-\big(\mathbf{G}(\mathbf{x}_k) - \mathbf{G}(\mathbf{p})\big)$ olur. $\mathbf{G}$'nin Jacobi matrisi $D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x}_k)$ olur. Yuvarın içinde kalan $[\mathbf{p}, \mathbf{x}_k]$ doğru parçası üzerinde bunun normu en çok $\gamma \lVert \mathbf{x} - \mathbf{x}_k \rVert \le \gamma e_k$ olur. Ortalama değer eşitsizliği (@thm:mean-value-inequality) $\lVert \mathbf{G}(\mathbf{x}_k) - \mathbf{G}(\mathbf{p}) \rVert \le \gamma e_k \cdot e_k$ verir. Böylece şu eşitsizlik elde edilir:
$$ e_{k+1} \le \lVert M^{-1} \rVert \, \gamma e_k^2 \le \beta\gamma e_k^2 = K e_k^2 . $$
$e_k \le \rho \le 1/(2K)$ olduğundan $e_{k+1} \le (K e_k) e_k \le \tfrac12 e_k$ olur, yani $\mathbf{x}_{k+1}$ de $\bar B(\mathbf{p}, \rho)$ içindedir. Tümevarımla bütün yinelemeler bu yuvardadır, @eq:inv-newton-quadratic her $k$ için geçerlidir ve $e_k \le 2^{-k} e_0 \to 0$ olur.
:::

::: lean thm:newton-rn
:::

$\mathbf{F}$, $C^2$ sınıfından ve $D\mathbf{F}(\mathbf{p})$ tersinir ise teoremdeki gibi $r$, $\beta$ ve $\gamma$ sayıları vardır. İkinci türevler küçük bir kapalı yuvarda sınırlıdır. Ortalama değer eşitsizliğini $D\mathbf{F}$'nin elemanlarına uygulayınca $\gamma$ elde edilir. $\beta$ sınırı, @thm:inverse-function teoreminin ispatındaki Adım 4'ün argümanından gelir: $\lVert D\mathbf{F}(\mathbf{p})^{-1} \rVert \, \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{p}) \rVert \le \tfrac12$ olan yerlerde $D\mathbf{F}(\mathbf{x})$ matrisi tersinirdir ve $\lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le 2 \lVert D\mathbf{F}(\mathbf{p})^{-1} \rVert$ olur (@exr:inv-perturbation). Demek ki Newton yöntemi, Jacobi matrisinin tersinir olduğu bir çözüme yeterince yakın her başlangıç noktasından karesel olarak yakınsar. N1'de @thm:newton-quadratic aynı şeyi tek denklem için söyler.

Teorem yeterince yakının ne kadar yakın olduğunu söylemez, çünkü $\mathbf{p}$'yi bildiğinizi varsayar. @exr:inv-kantorovich alıştırmasındaki Kantorovich teoremi yalnızca $\mathbf{x}_0$ başlangıcındaki nicelikleri kullanır ve bir çözümün var olduğunu ispatlar.

::: pitfall pit:inv-newton-singular
Newton yöntemi, Jacobi matrisinin tekil olduğu yerlerde başarısız olur. Çember ve hiperbol için $\det D\mathbf{F}(x, y) = 2(x^2 - y^2)$ olur ve bu, $y = \pm x$ doğruları üzerinde sıfırdır. $(0, 0)$ başlangıcında $D\mathbf{F}$ matrisi sıfırdır ve Go fonksiyonu sıfır pivot hatasını döndürür. Bu doğruların yakınında adımlar uzundur ve çok uzağa sıçrayabilir. Bütün çözümlerden uzak bir başlangıç noktası da bir döngüye ya da tanım kümesinin dışındaki noktalara götürebilir.
:::

## Havzalar

Newton yöntemi, verilen bir çözüme hangi başlangıç noktalarından ulaşır? Bu başlangıç noktalarının kümesi çözümün havzasıdır. Düzlemde bile havzalar karmaşık bir biçime sahip olabilir. Şu sistemi alın:
$$ x^3 - 3xy^2 = 1, \qquad 3x^2 y - y^3 = 0 , $$
Bu sistem $z = x + iy$ karmaşık sayısı için $z^3 = 1$ demektir, çünkü $(x + iy)^3 = x^3 - 3xy^2 + i(3x^2y - y^3)$ olur. Çözümleri üç tane 3. dereceden birim köktür: $(1, 0)$ ve $\big(-\tfrac12, \pm\tfrac{\sqrt3}{2}\big)$. Sol tarafların Jacobi matrisi şudur:
$$ \begin{bmatrix} 3x^2 - 3y^2 & -6xy \\ 6xy & 3x^2 - 3y^2 \end{bmatrix} , $$
Bu, $3z^2 = 3(x^2 - y^2) + 6ixy$ karmaşık sayısıyla çarpmanın matrisidir. Bu yüzden @eq:inv-newton-step ile verilen Newton adımı $3z^2$'ye bölmedir ve karmaşık sayılarda $z \mapsto z - (z^3 - 1)/(3z^2)$ biçiminde yazılır. Go dilindeki `Basin` fonksiyonu bunu bir başlangıç noktasından çalıştırır ve hangi köke ulaştığını bildirir:

```go file=examples/N2/basins/basins.go region=basin
for k := 0; k <= maxIter; k++ {
    for i, r := range Roots {
        if cmplx.Abs(z-r) < tol {
            return i, k
        }
    }
    if z == 0 {
        return -1, k // DF(0) is the zero matrix
    }
    z = Step(z)
}
return -1, maxIter
```

@fig:inv-newton-basins içindeki resim sonucu $200 \times 200$ başlangıç noktasından oluşan bir ızgarada gösterir. Her kökün yakınında havzası, @thm:newton-rn teoreminin öngördüğü gibi geniş bir bölgedir. Havzaların arasında resim her ölçekte ayrıntı taşır: bir havzanın sınırındaki her noktanın üç havzanın da sınırında olduğu ispatlanabilir. Cayley 1879'da bu havzaların betimlenmesini istemiş ve üçüncü dereceden denklemler için sorunun zor göründüğünü belirtmiştir [@cayley1879]. Cevap ancak yirminci yüzyılda rasyonel fonksiyonların yinelenmesi teorisiyle geldi.

::: figure fig:inv-newton-basins {fig=n2-newton-basins width=0.6}
İki gerçek denklemden oluşan bir sistem olarak yazılmış $z^3 = 1$ için Newton yönteminin havzaları, $[-2, 2]^2$ karesinde. Her başlangıç noktası, yöntemin kendisinden ulaştığı kökün rengindedir. Üç kök işaretlenmiştir. Havzalar, orijin etrafında $120^\circ$ dönmeye ve $x$ eksenine göre yansımaya göre simetriktir.
:::

::: check chk:inv-newton
1. $x^2 + y^2 = 4$, $xy = 1$ sistemi için $(1, 0)$ noktasından bir Newton adımı yapın ve @fig:inv-newton-rn-steps içindeki resimde $(2.5, 1)$ noktasını kontrol edin.
2. $A$ tersinir olmak üzere $A\mathbf{x} = \mathbf{b}$ doğrusal sistemi için, herhangi bir başlangıç noktasından çözüme ulaşmak kaç Newton adımı alır?
:::
