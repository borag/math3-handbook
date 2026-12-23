---
title: "Bir Hadamard manifoldunda hesaplamak"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/09-chad-computing.md
source_hash: "06f6d5e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{H}^2$'de bütün uzaklıkların kapalı formülleri vardır. $\langle p, q \rangle_L = p_1 q_1 + p_2 q_2 - p_3 q_3$ formuyla hiperboloidi ve $\cosh d(p, q) = -\langle p, q \rangle_L$'yi kullanıyoruz (@ex:rmet-hyperbolic-distance). Yakın noktalar için bu formül bütün basamakları kaybeder, çünkü $\cosh d - 1 \approx \frac{1}{2} d^2$'dir. Farkın formu daha iyidir: $\langle p - q, p - q \rangle_L = 2 \cosh d - 2 = 4 \sinh^2 \frac{d}{2}$.

## Üçgenler

$z = (0, 0, 1)$ alın ve $x$ ile $y$, aralarındaki açı $\gamma$ olmak üzere $a$ ve $b$ uzaklıklarında olsun. O zaman $-\langle x, y \rangle_L$ şudur:
$$ \cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma . $$ {#eq:chad-law}
İki taraftan $\cosh(a - b)$'yi çıkarın ve $\cosh u - 1 = 2 \sinh^2 \frac{u}{2}$ ile $1 - \cos \gamma = 2 \sin^2 \frac{\gamma}{2}$'yi kullanın. Sonucun negatif terimi yoktur:
$$ \sinh^2 \tfrac{c}{2} = \sinh^2 \tfrac{a - b}{2} + \sinh a \sinh b \sin^2 \tfrac{\gamma}{2} . $$ {#eq:chad-half}
Açı için $s = \frac{1}{2}(a + b + c)$ olsun. @eq:chad-law eşitliğinden $2 \sin^2 \frac{\gamma}{2} \sinh a \sinh b = \cosh c - \cosh(a - b) = 2 \sinh(s - a) \sinh(s - b)$ elde ederiz. Aynı biçimde $2 \cos^2 \frac{\gamma}{2} \sinh a \sinh b = \cosh(a + b) - \cosh c = 2 \sinh s \sinh(s - c)$'dir. Oranları şudur:
$$ \tan^2 \tfrac{\gamma}{2} = \frac{\sinh(s - a) \sinh(s - b)}{\sinh s \sinh(s - c)} . $$ {#eq:chad-tangent}
Düzlemde aynı formül, $\sinh$ harfleri olmadan geçerlidir.

::: algorithm alg:chad-triangle (Hiperbolik üçgen)
Girdi: iki $a, b > 0$ kenarı ve aralarındaki $\gamma \in (0, \pi)$ açısı.

1. $c$'yi @eq:chad-half eşitliğinden hesaplayın.
2. Öbür iki açıyı, harflerin yerlerini değiştirerek @eq:chad-tangent eşitliğinden hesaplayın.
3. Karşılaştırma üçgeni için, aynı $a, b, c$ ile @eq:chad-tangent eşitliğinin düzlemdeki biçimini kullanın.
:::

```go file=examples/G8/hadamard/hadamard.go region=triangle
// ThirdSide returns the side opposite the angle gamma between the sides a and b.
func ThirdSide(a, b, gamma float64) float64 {
    u, v := math.Sinh((a-b)/2), math.Sin(gamma/2)
    return 2 * math.Asinh(math.Sqrt(u*u+math.Sinh(a)*math.Sinh(b)*v*v))
}

// Angles returns the angles opposite the sides a, b, c, which satisfy the strict triangle inequalities. With f = sinh
// they belong to the hyperbolic triangle, and with f(x) = x to the plane triangle.
func Angles(f func(float64) float64, a, b, c float64) [3]float64 {
    s := (a + b + c) / 2
    fs, fa, fb, fc := f(s), f(s-a), f(s-b), f(s-c)
    half := func(x, y, z float64) float64 { return 2 * math.Atan(math.Sqrt(y*z/(fs*x))) }
    return [3]float64{half(fa, fb, fc), half(fb, fc, fa), half(fc, fa, fb)}
}
```

$a = b = 1$ ve $\gamma = 60°$ için program $c = 1.11633$ verir. Bir test $1000$ rastgele nokta üçlüsü alır, neredeyse bir jeodezik üzerinde olan $16$ tanesini dışarıda bırakır ve öbür her üçgende on kiriş alır. Hiçbir açının ve hiçbir kirişin karşılaştırma üçgenindekinden büyük olmadığını denetler.

## Sonlu bir kümenin merkezi

@prop:chad-ball önermesinin merkezi, en büyük uzaklığın en küçük olduğu noktadır. $F$ fonksiyonu pürüzsüz değildir, ama basit bir kural yakınsar: gitgide küçülen adımlarla bir en uzak noktaya doğru gidin.

::: algorithm alg:chad-centre (En uzak nokta kuralı)
Girdi: boş olmayan sonlu bir $A \subset H$ kümesi, bir $c_1 \in H$ noktası ve bir $\varepsilon > 0$ hatası.

1. $R$, $c_1$'den $A$'nın bir noktasına en büyük uzaklık olsun.
2. $i = 1, 2, \dots$ için $A$'nın $c_i$'den en uzak bir $a_i$ noktasını bulun. $c_{i+1}$, $c_i$'den $a_i$'ye giden jeodeziğin $\frac{1}{i + 1}$ oranındaki noktası olsun.
3. $i \ge (R/\varepsilon)^2$ olur olmaz durun ve $c_i$'yi döndürün.
:::

::: proposition prop:chad-rate (Hata)
$c$, $A$'nın merkezi ve $r$ yarıçapı olsun. @alg:chad-centre algoritmasının noktaları şunu sağlar:
$$ d(c_i, c)^2 \le \frac{d(c_1, c)^2 + (i - 1) r^2}{i^2} . $$ {#eq:chad-rate}
Demek ki döndürülen nokta için $d(c_i, c) \le \varepsilon$'dur. $c_1 \in A$ ise $d(c_i, c)^2 \le r^2/i$'dir.
:::

::: proof
$e_i = d(c_i, c)$ ve $t = \frac{1}{i + 1}$ olsun. $d(c, a_i) \le r$'dir ve @eq:chad-centre gereğince $d(c_i, a_i)^2 = F(c_i) \ge r^2 + e_i^2$'dir. Dolayısıyla $c$ noktası ve $c_i$'den $a_i$'ye giden jeodezik için @eq:chad-cat0 şunu verir:
$$ e_{i+1}^2 \le (1 - t) e_i^2 + t r^2 - t(1 - t)(r^2 + e_i^2) = (1 - t)^2 e_i^2 + t^2 r^2 . $$
$(i + 1)^2$ ile çarpın. O zaman $(i + 1)^2 e_{i+1}^2 \le i^2 e_i^2 + r^2$'dir ve $i$ üzerinden toplam @eq:chad-rate eşitsizliğidir. @eq:chad-centre gereğince $r^2 + e_1^2 \le F(c_1) = R^2$'dir. Dolayısıyla $e_i^2 \le \frac{R^2}{i}$'dir ve bu, durma anında en çok $\varepsilon^2$'dir. $c_1 \in A$ ise $e_1 \le r$'dir.
:::

```go file=examples/G8/hadamard/hadamard.go region=walk
// Farthest returns the index of a point of A with the greatest distance from c, and this distance.
func Farthest(A []Point, c Point) (k int, r float64) {
    for i, a := range A {
        if d := Dist(c, a); d > r {
            k, r = i, d
        }
    }
    return k, r
}

// Walk returns c and the next n steps of the farthest point rule for A. The step i goes the
// fraction 1/(i+1) of the way to a farthest point of A.
func Walk(A []Point, c Point, n int) []Point {
    out := []Point{c}
    for i := 1; i <= n; i++ {
        k, _ := Farthest(A, c)
        c = Along(c, A[k], 1/float64(i+1))
        out = append(out, c)
    }
    return out
}
```

Kural yalnızca uzaklıkları ve jeodezikleri gerektirir, dolayısıyla bunların bilindiği her Hadamard manifoldunda işler. $\varepsilon$ hatası için yaklaşık $(R/\varepsilon)^2$ adım atar. `Walk` adımların sayısını girdi olarak alır. @fig:chad-centre içindeki (b) resminde gerçek hata sınırın çok altındadır, ama yine de yavaş düşer. $\mathbb{H}^2$'de sonlu bir yöntem de vardır.

::: proposition prop:chad-support (Yuvarı belirleyen noktalar)
$A \subset \mathbb{H}^2$ sonlu ve en az iki noktalı olsun. O zaman $A$'nın iki ya da üç noktasının en küçük yuvarı $A$'nınkiyle aynıdır.
:::

::: proof
$c$ merkez ve $r > 0$ yarıçap olsun. $d(c, a) = r$ olan her $a \in A$ için $u_a$, $c$'de $a$'yı gösteren birim vektör olsun. $0$'ın bu vektörlerin dışbükey örtüsünde olmadığını varsayalım ve $w \ne 0$, örtünün $0$'a en yakın noktası olsun. $T_c\mathbb{H}^2$'de @eq:chad-projection gereğince $|u_a|^2 \ge |w|^2 + |w - u_a|^2$'dir, dolayısıyla hepsi için $\langle w, u_a \rangle \ge |w|^2 > 0$'dır. Birinci varyasyon gereğince $c$, $w$ yönünde hareket ederse bu noktalara uzaklıklar azalır ve öbür noktalar $r$'den küçük uzaklıklarda kalır. Bu, $c$'nin seçimiyle çelişir.

Demek ki $0$ dışbükey örtüdedir. Bu örtü, köşeleri $u_a$ vektörleri arasında olan bir doğru parçası ya da bir çokgendir. Bir çokgen, köşeleri aynı olan üçgenlere kesilebilir. Demek ki $0$, vektörlerin ikisinin ya da üçünün pozitif katsayılı bir bileşimidir. $|u_a| = 1$ olduğundan tek bir vektör yetmez. $S$ bu iki ya da üç noktanın kümesi olsun. $z \ne c$ için $w = \exp_c^{-1}(z)$ olsun. Bir $a \in S$ için $\langle w, u_a \rangle \le 0$'dır ve o zaman @thm:chad-cosine gereğince $d(z, a)^2 \ge d(z, c)^2 + r^2 > r^2$'dir. Demek ki $c$, aynı yarıçapla, $S$'nin de merkezidir.
:::

İki nokta için merkez orta noktadır; bu, kendi uzunluğuna bölünmüş $p + q$'dur. Sınırdaki üç $p, q, s$ noktasının $x$ merkezi için $\langle x, p \rangle_L = \langle x, q \rangle_L = \langle x, s \rangle_L$'dir. Demek ki $x$, $\langle , \rangle_L$ formu için $p - q$'ya ve $p - s$'ye ortogonal olan vektörün bir katıdır. Paketin `Ball` fonksiyonu, $A$'nın tek bir noktasından oluşan bir $S$ kümesiyle başlar. Her turda $S$'ye, $A$'nın $S$'nin merkezinden en uzak bir noktasını ekler ve sonra yuvarı belirleyen iki ya da üç noktayı tutar. Eski yuvar yeni noktayı içermez, dolayısıyla yarıçap her turda büyür. Demek ki hiçbir $S$ kümesi geri gelmez ve yöntem durur. @exr:chad-hundred-centres onu @alg:chad-centre ile karşılaştırır.

::: check chk:chad-computing
1. $c$, $a + b$'ye giderse @eq:chad-tangent içindeki $\gamma$'ya ne olur?
2. $R = 1$ ve $\varepsilon = 0.01$ için @alg:chad-centre kaç adım atar?
3. $A$'nın iki noktası olsun ve $c_1$ bunlardan biri olsun. $c_2$ merkez midir? $c_3$ merkez midir?
:::
