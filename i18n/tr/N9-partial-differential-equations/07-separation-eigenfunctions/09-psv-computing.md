---
title: "Özdeğerlerin hesaplanması"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/09-psv-computing.md
source_hash: "056300b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Beş noktalı matris

Düzlemdeki bir $U$ bölgesinin üzerine $h$ adımıyla bir ızgara koyun ve $u_{i,j}$ içerideki ızgara noktalarındaki değerler olsun. @sec:plp-discrete kısmındaki gibi $-\Delta u$'nun yerine şunu koyarız:
$$ (A u)_{i,j} = \frac{4 u_{i,j} - u_{i+1,j} - u_{i-1,j} - u_{i,j+1} - u_{i,j-1}}{h^2} , $$ {#eq:psv-five-point}
burada $U$'nun dışındaki her komşuda değer $0$'dır. $A$ matrisi simetrik ve pozitif tanımlıdır. En küçük özdeğeri $\lambda_1^h$, $\lambda_1$ için yaklaşık değerimizdir.

$h = \frac1n$ ile birim kare için sinüslerin çarpımları özvektörlerdir ve şu geçerlidir:
$$ \lambda_1^h = \frac{8}{h^2} \sin^2 \frac{\pi h}{2} = 2\pi^2 - \frac{\pi^4}{6} h^2 + O(h^4) . $$ {#eq:psv-square-discrete}
Bu, $2\pi^2 = 19.739$'a karşı, $h = \frac{1}{10}$ için $19.577$ ve $h = \frac{1}{20}$ için $19.699$'dur. $h$ yarıya indiğinde hata $4$'e bölünür.

## Ters yineleme

En küçük özdeğer için $A^{-1}$'i birçok kez uygulayın. Özvektörlerin koordinatlarında her adım $k$ numaralı koordinatı $\frac{1}{\lambda_k^h}$ ile çarpar, dolayısıyla, büyük $t$ için ısı denkleminde olduğu gibi, birinci koordinat kazanır.

::: algorithm alg:psv-inverse-iteration (İlk özdeğer için ters yineleme)
Girdi: ızgara ve adım sayısı. Çıktı: $\lambda_1^h$'nin ve onun $|u| = 1$ olan $u$ özvektörünün yaklaşık değerleri.

1. Uzunluğu $1$ olan, bütün elemanları eşit bir $u$ vektörüyle başlayın.
2. $A v = u$'yu, yalnızca $A$'nın vektörlerle çarpımlarını gerektiren eşlenik gradyan yöntemiyle çözün. $u$'nun yerine $\frac{v}{|v|}$ koyun.
3. Son adımdan sonra $\lambda = u \cdot Au$'yu ve $u$'yu döndürün.
:::

```go file=examples/N9/eigen/eigen.go region=inverse
// First returns the smallest eigenvalue of the five-point matrix and its
// eigenvector of length 1, by the given number of steps of inverse iteration.
func (g *Grid) First(steps int) (float64, []float64) {
    u := make([]float64, len(g.Near))
    for i := range u {
        u[i] = 1 / math.Sqrt(float64(len(u)))
    }
    lambda := 0.0
    for ; steps > 0; steps-- {
        v := g.Solve(u, 1e-8)
        size := math.Sqrt(dot(v, v))
        for i := range u {
            u[i] = v[i] / size
        }
        lambda = dot(u, g.Apply(u))
    }
    return lambda, u
}
```

$\lambda_1^h < \lambda_2^h$ ise ve başlangıç birinci özvektöre ortogonal değilse, her adım vektörün hatasını $\frac{\lambda_1^h}{\lambda_2^h}$ çarpanıyla küçültür. Rayleigh bölümünün hatası ikinci mertebedendir (@ex:psv-trial), dolayısıyla onun hatası bu çarpanın karesiyle düşer. Kare için bu, $h \to 0$ limitinde $\big( \frac25 \big)^2 = 0.16$'dır.

## Üç bölge

Paket şu ilk özdeğerleri verir. L biçimli bölge @fig:psv-general içindeki bölgedir.

| $h$ | birim disk | L biçimli bölge |
|---|---|---|
| $\frac{1}{10}$ | $5.5096$ | $9.6883$ |
| $\frac{1}{20}$ | $5.6183$ | $9.6670$ |
| $\frac{1}{40}$ | $5.6902$ | $9.6525$ |
| $\frac{1}{80}$ | $5.7404$ | $9.6453$ |
| kesin | $5.7832$ | $9.6397$ |

Disk için ızgara, çemberin yerine bir merdiven koyar. Hata yaklaşık olarak $h$ ile orantılıdır ve son değer hâlâ olması gerekenden $\%0.7$ küçüktür. L biçimli bölge için kenarlar ızgaraya uyar. Orada güçlük, içeri doğru bakan köşededir; $\varphi_1$'in gradyanı bu köşede sınırlı değildir. Burada değerler olması gerekenden $0.0486$, $0.0272$, $0.0128$ ve $0.0056$ kadar büyüktür. Bu hatalar karedekinden daha yavaş düşer; bunu @fig:psv-lshape gösteriyor.

::: figure fig:psv-lshape {fig=n9-psv-lshape width=0.8}
Üç bölge için, logaritmik ölçeklerde, $h$ adımına göre $|\lambda_1^h - \lambda_1|$ hatası. $h = \frac{1}{10}$'da bölgeler yukarıdan aşağıya birim disk, birim kare ve L biçimli bölgedir. Kesikli doğruların eğimleri, bu sırayla, $1$, $2$ ve $\frac43$'tür.
:::

Fox, Henrici ve Moler, L biçimli bölgenin ilk özdeğerlerini çok sayıda basamakla hesapladı [@foxhenricimoler1967]. Fikirleri bu bölüme yakındır. Köşenin çevresinde Bessel fonksiyonları ile sinüslerin çarpımlarının bileşimlerini aldılar. Bunların her biri $-\Delta u = \lambda u$ denklemini kesin olarak çözer, dolayısıyla geriye yalnızca sınır değerlerini uydurmak kalır. Genel bir bölge için $\lambda_1^h \to \lambda_1$ olduğunu ispatlamadık. Bu bölümün sınırları yine de bir kontrol verir: @cor:psv-monotone gereğince L biçimli bölge için $4.93 \le \lambda_1 \le 12.34$'tür.

::: check chk:psv-computing
1. Kare için Rayleigh bölümünün hatasını $10^{-6}$ çarpanıyla küçültmek için ters yinelemenin kaç adımı gerekir?
2. Ekstrapolasyon yapın: kare için değeri iyileştirmek üzere @eq:psv-square-discrete eşitliğini $h = \frac{1}{10}$ ve $h = \frac{1}{20}$ için kullanın.
:::
