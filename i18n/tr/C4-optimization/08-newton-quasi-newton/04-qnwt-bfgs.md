---
title: Yarı Newton yöntemleri ve BFGS
source: content/C4-optimization/08-newton-quasi-newton/04-qnwt-bfgs.md
source_hash: "a989e545"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Newton adımı için Hesse matrisi ve mertebesi $n^3$ olan bir çözüm gerekir. Bu kısımdaki yöntemler, Hesse matrisinin bir yaklaşığı olan $B_k$'yi tutar ve onu zaten hesapladıkları gradyanlarla düzeltir.

## Kiriş denklemi

$s_k = x_{k+1} - x_k$ ve $y_k = \nabla f(x_{k+1}) - \nabla f(x_k)$ yazalım. O zaman $y_k = \int_0^1 \nabla^2 f(x_k + \theta s_k) s_k \, d\theta$ olur. $s_k$ kısa olduğunda bu değer $\nabla^2 f(x_{k+1}) s_k$'ye yakındır.

::: definition def:qnwt-secant-equation (Kiriş denklemi)
$B_{k+1}$ için **kiriş denklemi** (secant equation) şudur:
$$ B_{k+1} s_k = y_k . $$ {#eq:qnwt-secant}
Bir **yarı Newton yöntemi** (quasi-Newton method), $B_k p_k = -\nabla f(x_k)$ olacak biçimde $x_{k+1} = x_k + t_k p_k$ adımlarını atar. Burada her $B_{k+1}$ simetrik pozitif tanımlıdır ve @eq:qnwt-secant eşitliğini sağlar.
:::

::: lean def:qnwt-secant-equation
:::

Tek değişkenli durumda bu denklem $b_{k+1}$'i $f'$ fonksiyonunun bir kirişinin eğimi yapar (@exr:qnwt-secant-one-dim). $s_k^{\mathsf T} y_k = s_k^{\mathsf T} B_{k+1} s_k$ olduğundan, bir yarı Newton yöntemi her adımda $s_k^{\mathsf T} y_k > 0$ ister.

## BFGS güncellemesi

$n > 1$ için kiriş denklemi $B_{k+1}$'i belirlemez. Rankı iki olan bir düzeltme seçeriz.

::: definition def:qnwt-bfgs (BFGS güncellemesi)
$B_k$ simetrik pozitif tanımlı olsun ve $s_k^{\mathsf T} y_k > 0$ olsun. BFGS güncellemesi şudur:
$$ B_{k+1} = B_k - \frac{B_k s_k s_k^{\mathsf T} B_k}{s_k^{\mathsf T} B_k s_k} + \frac{y_k y_k^{\mathsf T}}{y_k^{\mathsf T} s_k} . $$ {#eq:qnwt-bfgs-b}
Bu güncellemeyi kullanan yarı Newton yöntemine **BFGS yöntemi** (BFGS method) denir. Yöntem adını, onu 1970'te bulan Broyden, Fletcher, Goldfarb ve Shanno'dan alır [@broyden1970; @fletcher1970; @goldfarb1970; @shanno1970].
:::

::: lean def:qnwt-bfgs
:::

Güncelleme kiriş denklemini sağlar, çünkü $B_{k+1} s_k = B_k s_k - B_k s_k + y_k$ olur. Kiriş denklemini sağlayan simetrik matrisler arasında $B_{k+1}^{-1}$, ağırlıklı bir Frobenius normunda $B_k^{-1}$'e en yakın olandır [@nocedal2006, Kısım 6.1]. Aşağıda $s = s_k$, $y = y_k$ ve $\sigma_k = 1/(y^{\mathsf T} s)$ yazıyoruz.

::: proposition prop:qnwt-bfgs-inverse (Ters güncelleme) {lean="none: the matrix identity for the inverse is long to check in Lean, and Mathlib has no BFGS results"}
$B_k$ simetrik pozitif tanımlı olsun, $H_k = B_k^{-1}$ olsun ve $s^{\mathsf T} y > 0$ olsun. O zaman @eq:qnwt-bfgs-b ile verilen $B_{k+1}$ tersinirdir ve tersi şudur:
$$ H_{k+1} = (I - \sigma_k s y^{\mathsf T}) \, H_k \, (I - \sigma_k y s^{\mathsf T}) + \sigma_k s s^{\mathsf T} . $$ {#eq:qnwt-bfgs-h}
:::

::: proof
$\sigma = \sigma_k$ ve $V = I - \sigma y s^{\mathsf T}$ yazalım. Böylece $H_{k+1} = V^{\mathsf T} H_k V + \sigma s s^{\mathsf T}$ olur. $V y = 0$ olduğundan $H_{k+1} y = s$ buluruz. Dolayısıyla $H_{k+1} B_{k+1} s = H_{k+1} y = s$ olur. Şimdi $s^{\mathsf T} B_k z = 0$ olsun. O zaman $V B_k z = B_k z$ ve $B_{k+1} z = B_k z + \sigma (y^{\mathsf T} z) y$ olur. Buradan şu çıkar:
$$ H_{k+1} B_{k+1} z = V^{\mathsf T} z + \sigma (y^{\mathsf T} z) s = z . $$
$s^{\mathsf T} B_k s > 0$ olduğundan $s$ vektörü ve bu $z$ vektörleri $\mathbb{R}^n$'yi gerer. Dolayısıyla $H_{k+1} B_{k+1} = I$ olur.
:::

@eq:qnwt-bfgs-h ile $p_k = -H_k \nabla f(x_k)$ adımı için doğrusal bir sistem çözmek gerekmez ve her güncelleme $O(n^2)$ işlem tutar.

::: proposition prop:qnwt-bfgs-positive (BFGS pozitif tanımlılığı korur)
$H_k$ simetrik pozitif tanımlıysa ve $s^{\mathsf T} y > 0$ ise, @eq:qnwt-bfgs-h ile verilen $H_{k+1}$ simetrik pozitif tanımlıdır.
:::

::: proof
$H_{k+1}$ biçimi gereği simetriktir. $z \in \mathbb{R}^n$ olsun ve $w = (I - \sigma_k y s^{\mathsf T}) z = z - \sigma_k (s^{\mathsf T} z) y$ yazalım. O zaman şu olur:
$$ z^{\mathsf T} H_{k+1} z = w^{\mathsf T} H_k w + \sigma_k (s^{\mathsf T} z)^2 . $$
İki terim de en az $0$'dır. Toplam $0$ ise $s^{\mathsf T} z = 0$ ve $w = 0$ olur. Ama o zaman $w = z$ olduğundan $z = 0$ çıkar.
:::

::: lean prop:qnwt-bfgs-positive
:::

## Wolfe koşulları

Geri izleme (@alg:gdes-backtracking) $s^{\mathsf T} y > 0$ sağlamaz. İkinci bir koşul bunu sağlar. $p$, $x$ noktasında bir [[descent-direction|iniş yönü]] olsun. Yani $\varphi(t) = f(x + tp)$ için $\varphi'(0) = \nabla f(x)^{\mathsf T} p < 0$ olsun.

::: definition def:qnwt-wolfe (Wolfe koşulları)
$0 < c_1 < c_2 < 1$ olsun. Bir $t > 0$ adımı şu iki eşitsizliği sağlıyorsa, bu adım **Wolfe koşulları**nı (Wolfe conditions) sağlar:
$$ f(x + tp) \le f(x) + c_1 t \nabla f(x)^{\mathsf T} p , $$ {#eq:qnwt-armijo-w}
$$ \nabla f(x + tp)^{\mathsf T} p \ge c_2 \nabla f(x)^{\mathsf T} p . $$ {#eq:qnwt-curvature}
Birincisi @eq:gdes-armijo ile verilen [[armijo-condition|Armijo koşulu]], ikincisi **eğrilik koşulu**dur (curvature condition). Kuvvetli Wolfe koşulları, @eq:qnwt-curvature yerine $\lvert \nabla f(x + tp)^{\mathsf T} p \rvert \le c_2 \lvert \nabla f(x)^{\mathsf T} p \rvert$ koşulunu koyar [@wolfe1969].
:::

::: lean def:qnwt-wolfe
:::

Eğrilik koşulu fazla kısa olan, sonrasında $\varphi$'nin hâlâ dik düştüğü adımları eler. $s = tp$ için $s^{\mathsf T} y = t (\varphi'(t) - \varphi'(0)) \ge (c_2 - 1) t \varphi'(0) > 0$ elde edilir. Böylece @prop:qnwt-bfgs-positive gereğince, Wolfe adımlarıyla çalışan BFGS her $H_k$'yi pozitif tanımlı tutar. Olağan sabitler $c_1 = 10^{-4}$ ve $c_2 = 0.9$'dur [@nocedal2006, Kısım 3.1]. @fig:qnwt-wolfe içindeki resim her iki koşulu da sağlayan adımları gösterir.

::: figure fig:qnwt-wolfe {fig=c4-qnwt-wolfe width=0.8}
$\varphi(t) = 1 - 1.35 t + 1.8 t^2 - 0.85 t^3 + 0.125 t^4$ için $c_1 = 0.1$ (doğru görünsün diye büyük) ve $c_2 = 0.5$ ile Wolfe adımları. Eğrilik koşulu $t < 0.220$ için sağlanmaz. @eq:qnwt-armijo-w ile verilen kesikli doğru, $(1.578, 1.8)$ aralığında ve $t > 3.422$ için $\varphi$'nin altındadır. Boyalı adımlar $[0.220, 1.578] \cup [1.8, 3.422]$ kalır.
:::

::: theorem thm:qnwt-wolfe-exists (Wolfe adımları vardır) {lean="none: the proof needs a long argument with the intermediate value and mean value theorems"}
$f$ sürekli türevlenebilir olsun, $\nabla f(x)^{\mathsf T} p < 0$ olsun ve $\varphi(t) = f(x + tp)$, $(0, \infty)$ üzerinde alttan sınırlı olsun. $0 < c_1 < c_2 < 1$ ise, $t > 0$ adımlarından oluşan bir açık aralık kuvvetli Wolfe koşullarını, dolayısıyla Wolfe koşullarını sağlar.
:::

İspatın üç adımı vardır [@nocedal2006, Lemma 3.1]. Ayrıntılar @exr:qnwt-wolfe-exists-proof alıştırmasında istenir.

1. $\ell(t) = \varphi(0) + c_1 t \varphi'(0)$ doğrusu alttan sınırsızdır ve $0^+$ yakınında $\varphi < \ell$ olur. Bu yüzden $\varphi(t') = \ell(t')$ olacak biçimde en küçük bir $t' > 0$ vardır.
2. Ortalama değer teoremi gereğince bir $t'' \in (0, t')$ için $\varphi'(t'') = (\varphi(t') - \varphi(0))/t' = c_1 \varphi'(0)$ olur. O zaman $c_2 \varphi'(0) < \varphi'(t'') < 0$ çıkar.
3. Böylece $t''$ her iki kuvvetli Wolfe koşulunu da kesin olarak sağlar ve süreklilik gereğince $t''$'ye yakın her $t$ de sağlar.

## Wolfe koşulları için bir doğru araması

::: algorithm alg:qnwt-wolfe-search (Kuvvetli Wolfe koşulları için doğru araması) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $\varphi(t) = f(x + tp)$ ve $\varphi'$ ($\varphi'(0) < 0$) ile $0 < c_1 < c_2 < 1$.
1. $t_- = 0$ ve $t = 1$ olsun
2. şunu tekrarlayın:
3. | @eq:qnwt-armijo-w sağlanmıyorsa ya da $t_- > 0$ ve $\varphi(t) \ge \varphi(t_-)$ ise: zoom$(t_-, t)$ döndürün
4. | $\lvert \varphi'(t) \rvert \le c_2 \lvert \varphi'(0) \rvert$ ise: $t$ döndürün
5. | $\varphi'(t) \ge 0$ ise: zoom$(t, t_-)$ döndürün
6. | $t_- = t$ ve $t = 2t$ olsun
7. zoom$(lo, hi)$: şunu tekrarlayın:
8. | $t = (lo + hi)/2$ olsun
9. | @eq:qnwt-armijo-w sağlanmıyorsa ya da $\varphi(t) \ge \varphi(lo)$ ise: $hi = t$ olsun
10. | değilse: $\lvert \varphi'(t) \rvert \le c_2 \lvert \varphi'(0) \rvert$ ise $t$ döndürün; $\varphi'(t)(hi - lo) \ge 0$ ise $hi = lo$ olsun; $lo = t$ olsun
:::

Arama, kabul edilebilir bir adımı çevreleyene kadar $t$'yi ikiye katlar, sonra çevreleyen aralığı yarılar. zoom içinde $lo$, @eq:qnwt-armijo-w koşulunu sağlayan şimdiye kadarki en iyi adımdır. `examples/C4/newton/` içindeki `Wolfe` fonksiyonu algoritmayı izler ve $60$ yarılamadan sonra durur.

Nocedal ve Wright deneme adımlarını bunun yerine interpolasyonla seçer [@nocedal2006, Algoritma 3.5 ve 3.6]. Rosenbrock fonksiyonunda $(-1.2, 1)$ noktasından $-\nabla f$ boyunca, $c_1 = 10^{-4}$ ve $c_2 = 0.9$ ile `Wolfe` fonksiyonu $12$ değerden sonra $t = 2^{-10}$ döndürür (`TestWolfe` bunları kaydeder).

## BFGS yöntemi

::: algorithm alg:qnwt-bfgs (BFGS yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, bir başlangıç noktası $x_0$ ve bir tolerans $\varepsilon$.
1. $x = x_0$, $H = I$ ve $g = \nabla f(x)$ olsun
2. $\lVert g \rVert \ge \varepsilon$ olduğu sürece $k = 0, 1, 2, \dots$ için:
3. | $p = -H g$ olsun ve $t$'yi $c_1 = 10^{-4}$ ve $c_2 = 0.9$ ile @alg:qnwt-wolfe-search algoritmasıyla bulun
4. | $s = tp$, $x = x + s$, $y = \nabla f(x) - g$ ve $g = \nabla f(x)$ olsun
5. | $k = 0$ ise $H = (s^{\mathsf T} y / y^{\mathsf T} y) \, I$ olsun
6. | $H$'yi @eq:qnwt-bfgs-h ile güncelleyin
7. $x$ döndürün
:::

Adım 5, $H_0$'ı ilk adım boyunca ters Hesse matrisinin büyüklüğüne ölçekler [@nocedal2006, denklem (6.20)]. `BFGS` fonksiyonu @eq:qnwt-bfgs-h eşitliğini açar:

```go file=examples/C4/newton/newton.go region=bfgs
sy := convex.Dot(s, y) // positive under the Wolfe conditions
if k == 0 {
    for i := range H { // scale H_0 = I to the size of the Hessian along s
        H[i][i] = sy / convex.Dot(y, y)
    }
}
sigma, Hy := 1/sy, matVec(H, y)
c := sigma*sigma*convex.Dot(y, Hy) + sigma
for i := range H { // H = (I − σ s yᵀ) H (I − σ y sᵀ) + σ s sᵀ
    for j := range H {
        H[i][j] += -sigma*(Hy[i]*s[j]+s[i]*Hy[j]) + c*s[i]*s[j]
    }
}
```

Rosenbrock fonksiyonunda $(-1.2, 1)$ noktasından başlayınca BFGS, $\lVert \nabla f \rVert$ değerini $33$ adımda $10^{-8}$'in altına, $f$'yi $99$ kez hesaplayarak $34$ adımda $10^{-10}$'un altına indirir. Sönümlü Newton $21$ adım, gradyan inişi $19435$ adım ister (`TestRosenbrock`).

Kesin doğru aramalarıyla kesin dışbükey bir kuadratik üzerinde BFGS, en çok $n$ adımda minimum noktasına ulaşır. $n$ adım atarsa $B_n$ Hesse matrisidir [@nocedal2006, Bölüm 6] (@fig:qnwt-bfgs).

::: figure fig:qnwt-bfgs {fig=c4-qnwt-bfgs width=0.7}
$\frac12 x^{\mathsf T} A x$ üzerinde BFGS'nin $z^{\mathsf T} B_k z = 1$ elipsleri. $A$'nın satırları $(6, 2)$ ve $(2, 3)$'tür, başlangıç $x_0 = (1, 1.5)$, $B_0 = I$ ve doğru aramaları kesindir. $B_1$'in özdeğerleri $0.985$ ve $6.978$'dir, $B_2 = A$'dır. $B_1 s_0 = A s_0$ olduğundan, $B_1$ ve $A$ elipsleri $s_0$ doğrusu üzerinde buluşur (kesikli).
:::

Daha eski DFP güncellemesi [@davidon1959], @eq:qnwt-bfgs-h eşitliğinde $H$ yerine $B$ konup $y$ ile $s$'nin yerleri değiştirilerek elde edilir. Kötü bir matrisi daha yavaş düzeltir [@nocedal2006, Kısım 6.1]. $v = y - B_k s$ olmak üzere $B_{k+1} = B_k + v v^{\mathsf T} / (v^{\mathsf T} s)$ simetrik rank-bir güncellemesi kiriş denklemini sağlar ama pozitif tanımlılığı kaybedebilir (@exr:qnwt-sr1).

## Süperlineer yakınsama

$x_k \to x^*$ olan bir dizi için $\lVert x_{k+1} - x^* \rVert / \lVert x_k - x^* \rVert \to 0$ ise dizide **süperlineer yakınsama** (superlinear convergence) vardır denir. Bu, her doğrusal hızdan daha hızlıdır.

::: proposition prop:qnwt-dennis-more (Dennis ve Moré) {lean="none: Mathlib has no results on superlinear convergence"}
$f$ iki kez sürekli türevlenebilir olsun ve $B_k p_k = -\nabla f(x_k)$, $p_k \ne 0$ olmak üzere $x_{k+1} = x_k + p_k$ olsun. $x_k \to x^*$ olsun; burada $\nabla f(x^*) = 0$ ve $\nabla^2 f(x^*)$ pozitif tanımlıdır. O zaman ancak ve ancak şu eşitlik sağlanıyorsa yakınsama süperlineerdir:
$$ \lim_{k \to \infty} \frac{\lVert (B_k - \nabla^2 f(x^*)) \, p_k \rVert}{\lVert p_k \rVert} = 0 . $$ {#eq:qnwt-dennis-more}
:::

Bunu ispatlamıyoruz [@dennis1974]. $B_k$ matrisleri Hesse matrisine yakınsamak zorunda değildir; adımlar boyunca doğru olmaları gerekir.

::: theorem thm:qnwt-bfgs-superlinear (BFGS'nin yakınsaması) {lean="none: Mathlib has no convergence results for the BFGS method"}
BFGS'yi iki kez sürekli türevlenebilir bir $f$ üzerinde, Wolfe adımlarıyla, $c_1 < \frac12$ alarak ve önce $t = 1$ adımını deneyerek çalıştırın.

1. $\{ x : f(x) \le f(x_0) \}$ düzey kümesi dışbükeyse ve bu küme üzerinde $m > 0$ için $m I \preceq \nabla^2 f(x) \preceq M I$ ise, $x_k$ her simetrik pozitif tanımlı $H_0$ için $x^*$ minimum noktasına yakınsar.
2. $x_k \to x^*$ ise, $\nabla^2 f(x^*)$ pozitif tanımlıysa, $\nabla^2 f$ de $x^*$ yakınında Lipschitz ise ve $\sum_k \lVert x_k - x^* \rVert < \infty$ ise, yeterince büyük her $k$ için $t_k = 1$ olur ve yakınsama süperlineerdir.
:::

Teoremi ispatsız veriyoruz [@nocedal2006, Teorem 6.5 ve 6.6]. Birinci maddenin varsayımları altında yinelemeler doğrusal yakınsar, bu yüzden ikinci maddedeki toplam sonludur ve ikinci maddenin ispatı @eq:qnwt-dennis-more koşulunu kontrol eder. Rosenbrock fonksiyonunda gradyanın normu, 26. adımdan sonra $1.1$ değerinden 33. adımdan sonra $10^{-8}$'in altına düşer (@fig:qnwt-rates). Dışbükey olmayan $f$ için BFGS'nin genel bir global yakınsama sonucu bilinmemektedir.

::: check chk:qnwt-bfgs
Tek değişkenli durumda $b_k = 2$, $s_k = 1$ ve $y_k = 3$ olsun. $b_{k+1}$'i @eq:qnwt-bfgs-b ile, $h_{k+1}$'i @eq:qnwt-bfgs-h ile hesaplayın. $y_k = -1$ olursa ne ters gider ve bir Wolfe doğru aramasının hangi koşulu bunu önler?
:::
