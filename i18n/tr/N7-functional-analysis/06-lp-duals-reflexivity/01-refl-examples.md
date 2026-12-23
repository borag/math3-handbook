---
title: "Fonksiyonlarla verilen fonksiyoneller"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/01-refl-examples.md
source_hash: "c38dbeb9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hölder eşitsizliği $L^q$'nun her fonksiyonunu $L^p$ üzerinde sınırlı bir fonksiyonele dönüştürür. Bu kısım, bu fonksiyonelin normunu hesaplar ve normuna ulaşılan birim vektörü bulur.

$1 \le p \le \infty$ ve $g \in L^q(\mu)$ olsun. $f \in L^p(\mu)$ için şunu tanımlayın:
$$ \varphi_g(f) = \int f g \, d\mu . $$
@thm:lsp-holder gereğince $f g$ çarpımı integrallenebilirdir ve $|\varphi_g(f)| \le \lVert g \rVert_q \lVert f \rVert_p$ olur. Demek ki $\varphi_g$, $L^p(\mu)$ üzerinde $\lVert \varphi_g \rVert \le \lVert g \rVert_q$ olan sınırlı bir fonksiyoneldir ve $L^q$'dan $(L^p)^*$'a $g \mapsto \varphi_g$ dönüşümü doğrusaldır. $\mathbb{N}$ üzerindeki sayma ölçüsü için bu, Bölüm 3'ün $b \mapsto \varphi_b$ dönüşümüdür.

## Normlayan fonksiyon

::: definition def:refl-norming (Normlayan fonksiyon)
$1 < p < \infty$ olsun ve $f \ne 0$ olmak üzere $f \in L^p(\mu)$ olsun. $f$'nin normlayan fonksiyonu şudur:
$$ u_f = \frac{|f|^{p - 1} \operatorname{sgn} f}{\lVert f \rVert_p^{p - 1}} , $$
burada $\operatorname{sgn} f$; $f$'nin pozitif, sıfır ya da negatif olduğu noktalarda sırasıyla $1$, $0$ ya da $-1$'dir.
:::

::: lean def:refl-norming
:::

$(p - 1) q = p$ olduğundan $|u_f|^q = |f|^p / \lVert f \rVert_p^p$ ve $f u_f = |f|^p / \lVert f \rVert_p^{p - 1}$ olur. İntegral alırız ve şunu elde ederiz:
$$ \lVert u_f \rVert_q = 1 , \qquad \varphi_{u_f}(f) = \int f u_f \, d\mu = \lVert f \rVert_p . $$
Demek ki $\varphi_{u_f}$, @thm:hahn-norming teoreminin anlamında $f$'nin bir normlayan fonksiyonelidir ve burada bir formülü vardır. $p = 2$ için normlayan fonksiyon, Riesz-Fréchet teoremindeki (@thm:hilb-riesz-frechet) gibi, $f / \lVert f \rVert_2$ birim vektörüdür. Tanım, $p$ ile $q$'nun yerleri değiştirildiğinde $g \in L^q$ için de geçerlidir ve o zaman $u_g \in L^p$ olur.

@thm:lsp-holder teoremindeki eşitlik durumu gereğince, Hölder eşitsizliği ancak ve ancak $f g \ge 0$ ve $|f|^p$ ile $|g|^q$ orantılı ise bir eşitliktir. $|u_f|^q = |f|^p / \lVert f \rVert_p^p$ olduğundan $f$ ve $u_f$ çiftinde iki özellik de vardır. @fig:refl-holder-equality içindeki resim böyle bir çifti ve orantılı olmayan bir çifti gösteriyor.

::: figure fig:refl-holder-equality {fig=n7-refl-holder-equality width=0.9}
$L^3[0, 1]$'in $f(t) = 2 - 3t$ fonksiyonu ve $f g \ge 0$ olan iki $g$ fonksiyonu. Solda: $g = u_f$. $|f|^3$ ve $|g|^{3/2}$ eğrileri orantılıdır ve $\int_0^1 f g = \lVert f \rVert_3 \lVert g \rVert_{3/2}$ olur. Sağda: $g = f$. Eğriler orantılı değildir ve $\int_0^1 f g < \lVert f \rVert_3 \lVert g \rVert_{3/2}$ olur.
:::

## $\varphi_g$'nin normu

::: proposition prop:refl-holder-norm (Bir fonksiyonla verilen fonksiyonelin normu)
$1 \le p \le \infty$ ve $g \in L^q(\mu)$ olsun. $p = 1$ için $\mu$ $\sigma$-sonlu olsun. O zaman $\lVert \varphi_g \rVert = \lVert g \rVert_q$ olur. $1 < p < \infty$ ve $g \ne 0$ için norma, $L^p$'nin birim küresi üzerinde yalnızca $f = u_g$'de ulaşılır.
:::

::: proof
Hölder eşitsizliği $\lVert \varphi_g \rVert \le \lVert g \rVert_q$ verir ve $g \ne 0$ varsayabiliriz.

$1 < p < \infty$ olsun. O zaman $\lVert u_g \rVert_p = 1$ ve $\varphi_g(u_g) = \lVert g \rVert_q$ olur. Tersine, $\lVert f \rVert_p = 1$ ve $\int f g \, d\mu = \lVert g \rVert_q$ olsun. O zaman $\int f g \le \int |f g| \le \lVert f \rVert_p \lVert g \rVert_q$ eşitsizliğinin iki adımı da eşitliktir. İlki hemen her yerde $f g \ge 0$ verir. İkincisi, @thm:lsp-holder teoremindeki eşitlik durumu gereğince, hemen her yerde $|f|^p = |g|^q / \lVert g \rVert_q^q$ verir. Demek ki $|f| = |u_g|$'dir ve $f$'nin işareti $g$'ninkidir. Buradan $f = u_g$ çıkar.

$p = \infty$ ve $q = 1$ olsun. O zaman $f = \operatorname{sgn} g$ için $\lVert f \rVert_\infty \le 1$ ve $\varphi_g(f) = \int |g| \, d\mu = \lVert g \rVert_1$ olur.

$p = 1$, $q = \infty$ ve $0 < c < \lVert g \rVert_\infty$ olsun. $A = \{ |g| > c \}$ kümesi için $\mu(A) > 0$'dır. $\mu$ $\sigma$-sonlu olduğundan $A$'nın, $0 < \mu(B) < \infty$ olan bir $B$ alt kümesi vardır. $f = \mu(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$ olsun. O zaman $\lVert f \rVert_1 = 1$ ve $\varphi_g(f) = \mu(B)^{-1} \int_B |g| \, d\mu \ge c$ olur. Demek ki her $c < \lVert g \rVert_\infty$ için $\lVert \varphi_g \rVert \ge c$'dir.
:::

::: lean prop:refl-holder-norm
:::

Demek ki $g \mapsto \varphi_g$ normları korur ve birebirdir. $p = 1$ için $\mu$ üzerindeki varsayım gereklidir ve norma ulaşılmayabilir (@exr:refl-l1-not-attained).

::: example ex:refl-infinite-atom (Sonsuz ölçülü bir nokta)
$\mu(\{ a \}) = \infty$ olmak üzere $\Omega = \{ a \}$ olsun. $\int |f| \, d\mu < \infty$ olan bir $f$ fonksiyonu için $f(a) = 0$ olmalıdır, dolayısıyla $L^1(\mu) = \{ 0 \}$ olur. Her sabit $L^\infty(\mu)$ içindedir, dolayısıyla $L^\infty(\mu)$, $\mathbb{R}$ doğrusudur. Her $\varphi_g$, $L^1(\mu)$ üzerindeki $0$ fonksiyonelidir ve $g \ne 0$ için $\lVert \varphi_g \rVert = 0 < \lVert g \rVert_\infty$ olur.
:::

## Bölümün planı

$g \mapsto \varphi_g$ dönüşümü, $p = 1$ için $\mu$ $\sigma$-sonlu iken, $L^q$'dan $(L^p)^*$ içine bir izometridir. Soru, örten olup olmadığıdır. Kısım 6.2, $1 < p < \infty$ ve her ölçü için örten olduğunu ispatlar; Kısım 6.3 aynısını $p = 1$ ve $\sigma$-sonlu bir ölçü için yapar. $p = \infty$ için örten değildir. Sonra Kısım 6.4 refleksif uzayları tanımlar ve Kısım 6.5 ile 6.7 arası onları inceler.

$[0, 1]$ üzerindeki bir basamak fonksiyonu için normlayan fonksiyon yine bir basamak fonksiyonudur ve bir program onu hesaplayabilir. $f$, uzunluğu $1 / m$ olan $m$ aralığın $i$-incisinde $f_i$ değerini alsın.

::: algorithm alg:refl-norming (Bir basamak fonksiyonunun normlayan fonksiyonu)
1. girdi: $1 < p < \infty$ ve bir $f$ basamak fonksiyonunun, hepsi birden $0$ olmayan $f_1, \dots, f_m$ değerleri
2. $N = \big( \frac1m \sum_i |f_i|^p \big)^{1/p}$, yani $\lVert f \rVert_p$ normu olsun
3. her $i$ için $g_i = (|f_i| / N)^{p - 1} \operatorname{sgn} f_i$, yani $u_f$'nin $i$-inci aralıktaki değeri olsun
4. $g_1, \dots, g_m$ değerlerini ve $\frac1m \sum_i f_i g_i$ eşleşmesini döndürün
:::

```go file=examples/N7/lpdual/lpdual.go region=norming
m := float64(len(f))
n := 0.0
for _, v := range f {
    n += math.Pow(math.Abs(v), p)
}
n = math.Pow(n/m, 1/p)
g := make([]float64, len(f))
pair := 0.0
for i, v := range f {
    g[i] = math.Copysign(math.Pow(math.Abs(v)/n, p-1), v)
    pair += v * g[i] / m
}
return g, pair
```

Eşleşme, yuvarlama dışında $N$'ye eşittir; bu, $\int f u_f = \lVert f \rVert_p$ özdeşliğini kontrol eder. $1 - 2t$'nin $1000$ aralığın orta noktalarındaki değerleri ve $p = 3$ için program, $4^{-1/3}$'e yakın olan $N \approx 0.62996$ değerini verir.

::: check chk:refl-examples
1. $1 < p < \infty$ için $L^p[0, 1]$ içinde $\mathbf{1}_{[0, 1/2]}$'nin normlayan fonksiyonunu bulun.
2. $[0, 1]$ üzerinde $g(t) = t^2$ olsun. $L^4[0, 1]$ üzerinde $\varphi_g$'nin normunu ve norma ulaşılan birim vektörü bulun.
3. @ex:refl-infinite-atom örneğinde $1 < p < \infty$ için $L^p(\mu)$ nedir? Bu, @prop:refl-holder-norm önermesiyle çelişir mi?
:::
