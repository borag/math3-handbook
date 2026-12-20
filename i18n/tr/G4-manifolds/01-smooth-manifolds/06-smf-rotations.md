---
title: Dönme grubu
source: content/G4-manifolds/01-smooth-manifolds/06-smf-rotations.md
source_hash: "0c9d0937"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzayın dönmeleri, $A^{\mathsf T} A = I$ ve $\det A = 1$ koşullarını sağlayan $3 \times 3$ boyutlu $A$ matrislerinden oluşan $SO(3)$ grubunu oluşturur. Böyle her $A$ bir [[orthogonal-matrix|ortogonal matris]]tir ve dönmelerin çarpımları ile tersleri de dönmedir (@prop:orth-matrix-group). $SO(3)$'e $\mathbb{R}^9$'un alt uzay topolojisini veriyoruz. O zaman $SO(3)$ Hausdorff ve ikinci sayılabilirdir, ayrıca kompakttır: sürekli fonksiyonların sıfır kümesi olarak kapalıdır ve her sütun bir birim vektör olduğundan sınırlıdır. Bu kısım $SO(3)$'ün haritalarını bulur. Önce her dönmeyi bir eksen ve bir açıyla betimleriz.

## Eksen ve açı

Bir $\mathbf{w} = (w^1, w^2, w^3)$ vektörü için şunu tanımlayın:
$$ \hat{\mathbf{w}} = \begin{pmatrix} 0 & -w^3 & w^2 \\ w^3 & 0 & -w^1 \\ -w^2 & w^1 & 0 \end{pmatrix} , \qquad \hat{\mathbf{w}} \mathbf{v} = \mathbf{w} \times \mathbf{v} . $$
Her çarpık simetrik $3 \times 3$ matris, tek bir $\mathbf{w}$ için $\hat{\mathbf{w}}$'dir. Bir $\mathbf{n}$ birim vektörü ve bir $\theta$ açısı için $K = \hat{\mathbf{n}}$ alın ve
$$ R(\mathbf{n}, \theta) = I + \sin\theta \, K + (1 - \cos\theta) \, K^2 . $$ {#eq:smf-rodrigues}
tanımlayın. Bu, Rodrigues formülüdür. $R(\mathbf{n}, \theta)$'nın uzayı $\mathbf{n}$ etrafında $\theta$ kadar döndürdüğünü kontrol edelim. $K\mathbf{n} = \mathbf{n} \times \mathbf{n} = \mathbf{0}$ olduğundan $\mathbf{n}$'yi sabit bırakır. $\mathbf{a} \perp \mathbf{n}$ olan bir birim vektör $\mathbf{a}$ için $\mathbf{b} = \mathbf{n} \times \mathbf{a}$ alın. O zaman $K\mathbf{a} = \mathbf{b}$ ve $K^2\mathbf{a} = \mathbf{n} \times \mathbf{b} = -\mathbf{a}$ olur, dolayısıyla $R(\mathbf{n}, \theta)\mathbf{a} = \cos\theta \, \mathbf{a} + \sin\theta \, \mathbf{b}$ elde edilir. Aynı biçimde $R(\mathbf{n}, \theta)\mathbf{b} = -\sin\theta \, \mathbf{a} + \cos\theta \, \mathbf{b}$ olur. $\mathbf{a}, \mathbf{b}, \mathbf{n}$ ortonormal tabanında matris, $\mathbf{a}$ ile $\mathbf{b}$'nin düzleminde $\theta$ kadar bir dönmedir ve üçüncü eksen sabit kalır. Yani $R(\mathbf{n}, \theta) \in SO(3)$ ve izi $1 + 2\cos\theta$'dır.

::: lemma lem:smf-axis (Her dönmenin bir ekseni vardır)
Her $A \in SO(3)$, bir $\mathbf{n}$ birim vektörü ve bir $\theta \in [0, \pi]$ açısı için $R(\mathbf{n}, \theta)$'ya eşittir. Açı, $\operatorname{tr} A = 1 + 2\cos\theta$ ile belirlenir. $0 < \theta < \pi$ için $\mathbf{n}$ ekseni $A - A^{\mathsf T} = 2\sin\theta \, \hat{\mathbf{n}}$ ile belirlenir. $\theta = \pi$ için eksen, işaret farkıyla $A = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I$ ile belirlenir ve $\theta = 0$ için her $\mathbf{n}$ için $A = I$'dır.
:::

::: proof
Önce $1$, $A$'nın bir özdeğeridir. Gerçekten, [[determinant|determinant]] kurallarıyla,
$$ \det(A - I) = \det(A - A A^{\mathsf T}) = \det A \, \det(I - A^{\mathsf T}) = \det(I - A) = -\det(A - I) , $$
çünkü $I - A$ matrisi $3 \times 3$'tür. Yani $\det(A - I) = 0$. $A\mathbf{n} = \mathbf{n}$ olan bir $\mathbf{n}$ birim vektörü alın. İç çarpımları koruduğu için $A$, $\mathbf{n}^\perp$ düzlemini kendisine götürür. Düzlemin $\mathbf{a}, \mathbf{b} = \mathbf{n} \times \mathbf{a}$ ortonormal tabanında matrisi ortogonaldir ve determinantı $\det A = 1$'dir. Dolayısıyla bu matris, düzlemin bir $\theta \in (-\pi, \pi]$ açısı kadar dönmesinin matrisidir. $\theta < 0$ ise $\mathbf{n}$ yerine $-\mathbf{n}$, $\mathbf{b}$ yerine $-\mathbf{b}$ alın; bu, $\theta$'yı $-\theta$ yapar. Şimdi $A$ ve $R(\mathbf{n}, \theta)$, $\mathbf{a}, \mathbf{b}, \mathbf{n}$ tabanında aynı değerleri alır, yani eşittirler.

İz $\cos\theta$'yı verir, dolayısıyla $\theta \in [0, \pi]$. @eq:smf-rodrigues eşitliğinden, $K$ çarpık simetrik ve $K^2$ simetrik olduğu için $A - A^{\mathsf T} = 2\sin\theta \, K$ olur. $\theta = \pi$ için $A = I + 2K^2$ ve $K^2\mathbf{v} = \mathbf{n} \times (\mathbf{n} \times \mathbf{v}) = (\mathbf{n} \cdot \mathbf{v})\mathbf{n} - \mathbf{v}$ olduğundan $K^2 = \mathbf{n}\mathbf{n}^{\mathsf T} - I$'dır. $\mathbf{n}\mathbf{n}^{\mathsf T}$ matrisi $\mathbf{n}$'yi işaret farkıyla belirler.
:::

## $\pi$ yarıçaplı yuvar

Lemma bir resim önerir. $R(\mathbf{n}, \theta)$ dönmesini, uzunluğu $\theta \le \pi$ olan $\theta\mathbf{n}$ vektörüne gönderin. Açısı $\pi$'den küçük her dönme, $\pi$ yarıçaplı açık yuvarın bir noktasını, açısı $\pi$ olan her dönme ise sınır küresinin iki karşıt noktasını alır.

::: proposition prop:smf-so3-ball (Bir yuvar olarak dönme grubu)
$\bar B$, $\mathbb{R}^3$ içinde $\pi$ yarıçaplı kapalı yuvar olsun ve $F \colon \bar B \to SO(3)$ dönüşümünü $F(\mathbf{v}) = R(\mathbf{v}/\lVert \mathbf{v} \rVert, \lVert \mathbf{v} \rVert)$ ve $F(\mathbf{0}) = I$ ile tanımlayın.

1. $F$ süreklidir ve örtendir; ayrıca $\mathbf{v} \ne \mathbf{w}$ için ancak ve ancak $\lVert \mathbf{v} \rVert = \pi$ ve $\mathbf{w} = -\mathbf{v}$ ise $F(\mathbf{v}) = F(\mathbf{w})$ olur.
2. $F$, sınır küresinin her noktasını karşıt noktasıyla yapıştıran $\bar B/{\sim}$ bölüm uzayından $SO(3)$ üzerine bir homeomorfizma verir.
3. $\bar B/{\sim}$, $\mathbb{R}P^3$'e homeomorftur. Dolayısıyla $SO(3)$, $\mathbb{R}P^3$'e homeomorftur.
:::

::: proof
1. $\mathbf{v} = \theta\mathbf{n}$ ile @eq:smf-rodrigues şöyle yazılır:
$$ F(\mathbf{v}) = I + \frac{\sin \lVert \mathbf{v} \rVert}{\lVert \mathbf{v} \rVert} \, \hat{\mathbf{v}} + \frac{1 - \cos \lVert \mathbf{v} \rVert}{\lVert \mathbf{v} \rVert^2} \, \hat{\mathbf{v}}^2 . $$
İki katsayı, $\mathbf{v} = \mathbf{0}$ noktasında $1$ ve $1/2$ değerleriyle sürekli fonksiyonlara genişler. Yani $F$ süreklidir. @lem:smf-axis gereğince örtendir. $F(\mathbf{v}) = F(\mathbf{w})$ ise izler $\lVert \mathbf{v} \rVert = \lVert \mathbf{w} \rVert$ verir. Bu ortak uzunluk $(0, \pi)$ içindeyse çarpık simetrik kısımlar $\mathbf{v}/\lVert \mathbf{v} \rVert = \mathbf{w}/\lVert \mathbf{w} \rVert$ verir, yani $\mathbf{v} = \mathbf{w}$. Uzunluk $\pi$ ise eksenler işaret farkıyla aynıdır. Ayrıca $R(\mathbf{n}, \pi) = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I = R(-\mathbf{n}, \pi)$.

2. Madde 1 gereğince $F$, $\sim$ sınıflarında sabittir, dolayısıyla $\bar B/{\sim}$'dan $SO(3)$'e sürekli ve birebir örten bir dönüşüm verir. Bölüm, $\bar B$'nin görüntüsü olarak kompakttır ve $SO(3)$ Hausdorff'tur. Kompakt bir uzaydan Hausdorff bir uzaya giden sürekli ve birebir örten bir dönüşüm, G1 gereğince bir homeomorfizmadır.

3. $G(\mathbf{v}) = \big( \sin(\lVert \mathbf{v} \rVert/2) \, \mathbf{v}/\lVert \mathbf{v} \rVert, \ \cos(\lVert \mathbf{v} \rVert/2) \big)$ ve $G(\mathbf{0}) = (0, 0, 0, 1)$ olsun. Bu, $\bar B$'den $\{ \mathbf{x} \in S^3 : x^4 \ge 0 \}$ kapalı üst yarım küresi üzerine bir homeomorfizmadır; tersi $\mathbf{x} \mapsto 2\arccos(x^4) \, (x^1, x^2, x^3)/\lVert (x^1, x^2, x^3) \rVert$ ve $(0, 0, 0, 1) \mapsto \mathbf{0}$'dır. $\lVert \mathbf{v} \rVert = \pi$ için $G(-\mathbf{v}) = -G(\mathbf{v})$ olur ve bu, $x^4 = 0$ ekvatorunun bir noktasıdır. $\mathbb{R}^4$ içinde $0$'dan geçen her doğru kapalı üst yarım küreyle bir noktada ya da ekvatorun iki karşıt noktasında kesişir. Yani $\mathbb{R}P^3$, ekvatorunun karşıt noktaları yapıştırılmış kapalı üst yarım küredir; bu, @sec:smf-four-examples içindeki $\mathbb{R}P^2$ gibidir. $G$ aracılığıyla bu, $\bar B/{\sim}$'dır.
:::

@fig:smf-so3-ball resmi gösteriyor. Açısı $\pi$'den küçük bir dönmenin yakınında açık yuvar iyi bir haritadır. Açısı $\pi$ olan bir dönmenin yakınında küçük bir komşuluk, bir çapın karşıt uçlarında duran ve düz yüzleriyle yuvarın merkezinden geçerek yapıştırılan iki yarım yuvardır. Dolayısıyla resim orada bir harita değildir ve başka haritalara ihtiyacımız vardır.

::: figure fig:smf-so3-ball {fig=g4-smf-so3-ball width=0.55}
$\pi$ yarıçaplı kapalı yuvar olarak dönme grubu. Merkez, birim matris $I$'dır. $R_1$ noktası düşey eksen etrafında $\pi/2$ kadar dönmedir, $R_2$ ise okuyucuya doğru bir eksen etrafında $2\pi/3$ kadar dönmedir. Kesikli çapın iki ucu tek bir $R_3$ dönmesidir: birinci koordinat ekseni etrafında $\pi$ kadar dönme.
:::

Yuvar, matrislerden görmesi zor bir olguyu gösterir. $I$'dan başlayıp bir çap boyunca sınıra doğru ilerleyin. Zıt uca varırsınız ve $I$'ya geri dönersiniz. Bu dönme döngüsü, yani bir eksen etrafında $0$'dan $2\pi$'ye kadar olan dönmeler, $SO(3)$ içinde $I$'ya büzülemez; aynı döngü iki kez izlenirse büzülebilir. Fizikteki “kemer hilesi”nin nedeni budur ve Bölüm 12 bunu, döngüleri $S^3 \to SO(3)$ çift örtüsü üzerinden kaldırarak ispatlar.

## Cayley haritaları

Bir $A$ dönmesinin açısı ancak ve ancak $-1$ bir özdeğer ise, yani $\det(I + A) = 0$ ise $\pi$'dir. $V = \{ A \in SO(3) : \det(I + A) \ne 0 \}$ olsun; bu, açısı $\pi$'den küçük dönmelerin açık kümesidir.

::: proposition prop:smf-cayley (Cayley haritası)
$\hat{\mathbf{w}} = (I - A)(I + A)^{-1}$ olacak şekilde $c(A) = \mathbf{w}$ dönüşümü, $V$'den $\mathbb{R}^3$ üzerine bir homeomorfizmadır ve tersi $\mathbf{w} \mapsto (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}$'dir. $\mathbf{n}$ etrafında $\theta < \pi$ kadar dönme için,
$$ c\big( R(\mathbf{n}, \theta) \big) = -\tan(\theta/2) \, \mathbf{n} . $$ {#eq:smf-cayley}
:::

::: proof
$A \in V$ ve $S = (I - A)(I + A)^{-1}$ olsun. $I \pm A$ matrisleri değişmeli olduğu için $I - A$ ile $(I + A)^{-1}$ de değişmelidir. $A^{\mathsf T} = A^{-1}$ ile,
$$ S^{\mathsf T} = (I + A^{-1})^{-1}(I - A^{-1}) = (I + A)^{-1} A \, A^{-1}(A - I) = -(I + A)^{-1}(I - A) = -S , $$
yani $S$ çarpık simetriktir ve $c(A)$ tanımlıdır. Tersine, $S$ çarpık simetrik olsun. $(I + S)\mathbf{x} = \mathbf{0}$ ise $\mathbf{x} \cdot \mathbf{x} = -\mathbf{x} \cdot S\mathbf{x} = 0$ olur, yani $I + S$ tersinirdir. $A = (I - S)(I + S)^{-1}$ alın. Çarpanlar değişmeli olduğu ve $S^{\mathsf T} = -S$ olduğu için,
$$ A^{\mathsf T} A = (I - S)^{-1}(I + S)(I - S)(I + S)^{-1} = I , \qquad \det A = \frac{\det(I - S)}{\det(I + S)} = \frac{\det (I + S)^{\mathsf T}}{\det(I + S)} = 1 . $$
Ayrıca $I + A = 2(I + S)^{-1}$ tersinirdir, yani $A \in V$. $A(I + S) = I - S$ denklemi $S(I + A) = I - A$ denklemine denktir. Böylece iki dönüşüm birbirinin tersidir. İkisi de süreklidir; elemanları, paydaları $0$ olmayan polinom oranlarıdır.

@eq:smf-cayley için, @eq:smf-rodrigues sonrasındaki hesabın $\mathbf{a}, \mathbf{b}, \mathbf{n}$ tabanını kullanın. $A$, $\mathbf{n}$'yi sabit bıraktığı için $S\mathbf{n} = \mathbf{0}$. $\mathbf{a}$ ile $\mathbf{b}$'nin düzleminde, $\mathbf{a} \mapsto 1$ ve $\mathbf{b} \mapsto i$ ile $\mathbb{C}$ ile özdeşleştirildiğinde $A$, $e^{i\theta}$ ile çarpmadır ve $K = \hat{\mathbf{n}}$, $i$ ile çarpmadır. Yani $S$ şu sayıyla çarpmadır:
$$ \frac{1 - e^{i\theta}}{1 + e^{i\theta}} = \frac{e^{-i\theta/2} - e^{i\theta/2}}{e^{-i\theta/2} + e^{i\theta/2}} = -i\tan(\theta/2) , $$
yani $S = -\tan(\theta/2) \, K$.
:::

Harita, $\pi$ yarıçaplı açık yuvarı bütün $\mathbb{R}^3$ üzerine uzatır. Her ışın boyunca $\theta$ uzunluğunu, işaret farkıyla $\tan(\theta/2)$'ye gönderir: $3$ radyanlık dönme $\tan 1.5 \approx 14.10$ uzaklığına, $3.14$ radyanlık dönme ise yaklaşık $1256$'ya gider. Açısı $\pi$ olan dönmeler sonsuza gitmiştir.

$SO(3)$'ün tamamını örtmek için haritayı grup yardımıyla kaydırırız. $B \in SO(3)$ için $V_B = \{ A : B^{\mathsf T} A \in V \}$ ve $c_B(A) = c(B^{\mathsf T} A)$ olsun.

::: theorem thm:smf-so3 (Dönme grubu pürüzsüz bir manifolddur)
$B \in SO(3)$ için Cayley haritaları $(V_B, c_B)$, $SO(3)$'ün pürüzsüz bir atlasını oluşturur. $B = I$ ve $B = R(\mathbf{e}_i, \pi)$, $i = 1, 2, 3$, olan dört harita $SO(3)$'ü zaten örter. Dolayısıyla $SO(3)$, $3$ boyutlu kompakt bir pürüzsüz manifolddur.
:::

::: proof
$V_B$ kümesi, sürekli $\det(I + B^{\mathsf T} A)$ fonksiyonunun $0$ olmadığı küme olarak açıktır. $A \mapsto B^{\mathsf T} A$ dönüşümü, $V_B$'yi $V$ üzerine götüren, $SO(3)$'ün bir homeomorfizmasıdır, dolayısıyla $c_B$, $V_B$'den $\mathbb{R}^3$ üzerine bir homeomorfizmadır. Geçiş dönüşümü
$$ c_{B'} \circ c_B^{-1}(\mathbf{w}) = c\big( B'^{\mathsf T} B \, c^{-1}(\mathbf{w}) \big) $$
elemanları $\mathbf{w}$'nin polinomları olan matrislerin çarpımlarından, toplamlarından ve terslerinden oluşur; determinantları tanım kümesinde $0$ değildir. Yani pürüzsüzdür.

$A \in SO(3)$ olsun. Açısı $\pi$'den küçükse $A \in V_I$. Değilse @lem:smf-axis gereğince $A = 2\mathbf{n}\mathbf{n}^{\mathsf T} - I$. $n^i \ne 0$ olacak şekilde $i$ seçin ve $B = R(\mathbf{e}_i, \pi) = 2\mathbf{e}_i\mathbf{e}_i^{\mathsf T} - I$ alın. O zaman
$$ \operatorname{tr}(B^{\mathsf T} A) = \operatorname{tr}\big( 4 (\mathbf{e}_i \cdot \mathbf{n}) \, \mathbf{e}_i\mathbf{n}^{\mathsf T} - 2\mathbf{e}_i\mathbf{e}_i^{\mathsf T} - 2\mathbf{n}\mathbf{n}^{\mathsf T} + I \big) = 4(n^i)^2 - 1 > -1 , $$
yani $B^{\mathsf T} A$'nın açısı $\pi$'den küçüktür ve $A \in V_B$.
:::

Bölüm 3 daha fazlasını gösterir: $SO(3)$, $\mathbb{R}^9$'un bir altmanifoldudur ve bu yapı teoremdeki yapıdır. Bölüm 12, $SO(3)$'ü Lie gruplarının ilk örneği yapar.

## Dönmelerle hesap yapmak

`examples/G4/atlas` paketi bu formülleri koda döker. Eksen ve açı, $A$'nın izinden ve çarpık simetrik kısmından gelir; yalnızca $\pi$ açısının yakınında çarpık simetrik kısım $0$'a yakındır ve bunun yerine eksen $A + I = 2\mathbf{n}\mathbf{n}^{\mathsf T}$ matrisinden bulunur.

::: algorithm alg:smf-axis-angle (Bir dönmenin ekseni ve açısı)
Girdi: bir $A \in SO(3)$ dönmesi.

1. $\theta = \arccos\big( (\operatorname{tr} A - 1)/2 \big)$ alın; argümanı $[-1, 1]$ aralığına kırpın. $\theta$ yuvarlama hatası farkıyla $0$ ise $\mathbf{0}$ döndürün.
2. $\theta$ değeri $\pi$'ye yakın değilse $\mathbf{w}$'yi $(A - A^{\mathsf T})/2$ çarpık simetrik kısmının vektörü alın ve $\mathbf{n} = \mathbf{w}/\sin\theta$ yazın.
3. Aksi hâlde $\mathbf{n}$'yi $A + I$'nın en uzun sütunu alıp normalleştirin. Yapışan iki noktadan birini seçmek için, sıfır olmayan ilk elemanı negatifse $\mathbf{n}$ yerine $-\mathbf{n}$ alın.
4. $\pi$ yarıçaplı yuvarın $\theta\mathbf{n}$ noktasını döndürün.
:::

```go file=examples/G4/atlas/rotation.go region=axisangle
// Identity returns the 3 by 3 identity matrix.
func Identity() Mat3 { return Mat3{{1, 0, 0}, {0, 1, 0}, {0, 0, 1}} }

// Hat returns the skew-symmetric matrix K of the vector w, with K v = w x v.
func Hat(w Vec3) Mat3 {
    return Mat3{{0, -w[2], w[1]}, {w[2], 0, -w[0]}, {-w[1], w[0], 0}}
}

// Vee returns the vector w of a skew-symmetric matrix K = Hat(w), from the part K - K^T of any matrix K.
func Vee(k Mat3) Vec3 {
    return Vec3{(k[2][1] - k[1][2]) / 2, (k[0][2] - k[2][0]) / 2, (k[1][0] - k[0][1]) / 2}
}

// Mul returns the product a b.
func Mul(a, b Mat3) (c Mat3) {
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            for k := 0; k < 3; k++ {
                c[i][j] += a[i][k] * b[k][j]
            }
        }
    }
    return c
}

// Add returns a + s b.
func Add(a Mat3, s float64, b Mat3) (c Mat3) {
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            c[i][j] = a[i][j] + s*b[i][j]
        }
    }
    return c
}

// Rotation returns the rotation by the angle theta about the unit vector n, by the formula of Rodrigues
// R = I + sin(theta) K + (1 - cos(theta)) K^2 with K = Hat(n).
func Rotation(n Vec3, theta float64) Mat3 {
    k := Hat(n)
    return Add(Add(Identity(), math.Sin(theta), k), 1-math.Cos(theta), Mul(k, k))
}

// Ball returns the point theta n of the closed ball of radius pi for a rotation R of SO(3): the angle theta in
// [0, pi] from the trace, and the axis n from the skew part of R, or from R + I when theta = pi. At theta = pi the two
// points pi n and -pi n give the same rotation; Ball returns the one whose first nonzero entry is positive.
func Ball(r Mat3) Vec3 {
    c := (r[0][0] + r[1][1] + r[2][2] - 1) / 2
    c = math.Max(-1, math.Min(1, c))
    theta := math.Acos(c)
    if theta < 1e-12 {
        return Vec3{}
    }
    var n Vec3
    if math.Pi-theta > 1e-6 {
        w := Vee(r)
        s := math.Sin(theta)
        n = Vec3{w[0] / s, w[1] / s, w[2] / s}
    } else {
        // R + I = 2 n n^T at the angle pi: take the column of largest length.
        best := -1.0
        for j := 0; j < 3; j++ {
            col := Vec3{r[0][j], r[1][j], r[2][j]}
            col[j]++
            if l := math.Sqrt(col[0]*col[0] + col[1]*col[1] + col[2]*col[2]); l > best {
                best = l
                n = Vec3{col[0] / l, col[1] / l, col[2] / l}
            }
        }
        n = canonical(n)
    }
    l := math.Sqrt(n[0]*n[0] + n[1]*n[1] + n[2]*n[2])
    return Vec3{theta * n[0] / l, theta * n[1] / l, theta * n[2] / l}
}

// canonical returns n or -n, whichever has its first entry that is not zero positive.
func canonical(n Vec3) Vec3 {
    for _, x := range n {
        if math.Abs(x) > 1e-12 {
            if x < 0 {
                return Vec3{-n[0], -n[1], -n[2]}
            }
            return n
        }
    }
    return n
}

// FromBall returns the rotation of the point v of the ball of radius pi: the angle |v| about the axis v/|v|.
func FromBall(v Vec3) Mat3 {
    t := math.Sqrt(v[0]*v[0] + v[1]*v[1] + v[2]*v[2])
    if t == 0 {
        return Identity()
    }
    return Rotation(Vec3{v[0] / t, v[1] / t, v[2] / t}, t)
}
```

Testler, $F$ dönüşümünün algoritmayı yuvarın rastgele noktalarında geri aldığını ve $\pi$ açısında $\pm\pi\mathbf{n}$ noktalarının tek bir $2\mathbf{n}\mathbf{n}^{\mathsf T} - I$ matrisini verdiğini kontrol eder. Cayley haritası ve tersi birkaç satır daha tutar. Testler @eq:smf-cayley eşitliğini $1000$ rastgele dönmede kontrol eder. Örneğin $z$ ekseni etrafında $\pi/2$ kadar dönmenin Cayley vektörü $(0, 0, -1)$'dir.

```go file=examples/G4/atlas/rotation.go region=cayley
// Inverse returns the inverse of a, by the adjugate, and its determinant.
func Inverse(a Mat3) (Mat3, float64) {
    var adj Mat3
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            i1, i2 := (j+1)%3, (j+2)%3
            j1, j2 := (i+1)%3, (i+2)%3
            adj[i][j] = a[i1][j1]*a[i2][j2] - a[i1][j2]*a[i2][j1]
        }
    }
    det := a[0][0]*adj[0][0] + a[0][1]*adj[1][0] + a[0][2]*adj[2][0]
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            adj[i][j] /= det
        }
    }
    return adj, det
}

// Cayley returns the Cayley chart of a rotation A of angle less than pi: the vector of the skew-symmetric matrix
// (I - A)(I + A)^{-1}. It equals -tan(theta/2) n for the rotation by theta about n.
func Cayley(a Mat3) Vec3 {
    inv, _ := Inverse(Add(Identity(), 1, a))
    return Vee(Mul(Add(Identity(), -1, a), inv))
}

// CayleyInv returns the rotation (I - S)(I + S)^{-1} of the skew-symmetric matrix S = Hat(w), the inverse of the
// Cayley chart. It is defined for every w in R^3.
func CayleyInv(w Vec3) Mat3 {
    s := Hat(w)
    inv, _ := Inverse(Add(Identity(), 1, s))
    return Mul(Add(Identity(), -1, s), inv)
}

// Dist returns the largest entry of |a - b|.
func Dist(a, b Mat3) float64 {
    d := 0.0
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            d = math.Max(d, math.Abs(a[i][j]-b[i][j]))
        }
    }
    return d
}
```

::: check chk:smf-rotations
1. $A = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$ dönmesinin açısını ve eksenini bulun.
2. $\mathrm{diag}(-1, -1, 1)$ dönmesi, $\pi$ yarıçaplı yuvarın hangi noktasıdır?
3. $x$ ekseni etrafında $\pi/2$ kadar dönmenin Cayley vektörünü bulun.
:::
