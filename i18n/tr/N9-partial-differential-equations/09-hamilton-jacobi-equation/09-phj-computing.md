---
title: "Uzaklıkları hesaplamak"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/09-phj-computing.md
source_hash: "94805e7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ızgara üzerinde minimum

$n = 1$ ve $H(p) = \frac12 p^2$ olsun; $g$, $0 \le j < N$ için $x_j = jh$ ızgara noktalarında bilinsin. $y$ üzerinden minimumun yerine ızgara üzerinden bir minimum koyarız:
$$ U_i = \min_{0 \le j < N} \Big\{ \frac{(x_i - x_j)^2}{2t} + g(x_j) \Big\} . $$ {#eq:phj-grid-min}
Hata ne kadar büyüktür? $y$, $u(x_i, t)$ için bir minimum noktası, $x_j$ de $|x_j - y| \le \frac h2$ olan bir ızgara noktası olsun. $u(x_i, t) \le U_i$ ve $|x_i - y| \le Kt$ olduğundan (@exr:phj-lipschitz-slope) şunu elde ederiz:
$$ 0 \le U_i - u(x_i, t) \le \frac{|x_i - y|}{t} \cdot \frac h2 + \frac{h^2}{8t} + \frac{Kh}{2} \le Kh + \frac{h^2}{8t} , $$ {#eq:phj-grid-error}
yeter ki $[x_i - Kt, x_i + Kt]$ ızgaranın aralığı içinde olsun.

Doğrudan hesap $N^2$ adım gerektirir. Sonraki yöntemde adım sayısı $N$ ile orantılıdır. Her $j$ bir $\frac{(x - x_j)^2}{2t} + g(x_j)$ parabolü verir ve $u$, bu parabollerin alt zarfıdır. Hepsinin başkatsayısı aynıdır, dolayısıyla herhangi ikisi tam bir kez buluşur. $x = \xi h$ ve $a = \frac{h^2}{2t}$ ile $i < j$ parabolleri şurada buluşur:
$$ \xi = \frac{i + j}{2} + \frac{g(x_j) - g(x_i)}{2a(j - i)} , $$ {#eq:phj-crossing}
ve bu noktanın sağında $j$ parabolü daha aşağıdadır. Bu yüzden, zarf üzerindeki parabollerin bir listesini, başladıkları yerlerle birlikte tutarız.

::: algorithm alg:phj-hopf-lax (Bir ızgara üzerinde Hopf-Lax formülü)
1. girdi: $g_0, \dots, g_{N-1}$ değerleri, $h$ adımı ve $t$ zamanı
2. $j = 0, 1, \dots, N - 1$ için: $j$ parabolünün, listenin sonuncu parabolü $i$ ile @eq:phj-crossing kesişimini hesaplayın. Kesişim, $i$'nin başladığı yerin sağında olmadığı sürece $i$'yi silin ve ondan önceki parabolü deneyin. Sonra $j$'yi, başladığı yer bu kesişim olmak üzere, listeye ekleyin
3. ızgara noktalarını soldan sağa, listeyle birlikte dolaşın ve her noktada orada en aşağıda olan parabolün değerini hesaplayın
4. $U_0, \dots, U_{N-1}$ değerlerini döndürün
:::

```go file=examples/N9/hopflax/hopflax.go region=envelope
a := h * h / (2 * t)
var hull []int     // the parabolas on the envelope, from left to right
var from []float64 // parabola hull[k] is the lowest one from from[k] on
for j := range g {
    s := math.Inf(-1)
    for len(hull) > 0 {
        i := hull[len(hull)-1]
        s = float64(i+j)/2 + (g[j]-g[i])/(2*a*float64(j-i))
        if s > from[len(from)-1] {
            break
        }
        hull, from = hull[:len(hull)-1], from[:len(from)-1]
    }
    hull, from = append(hull, j), append(from, s)
}
u, k := make([]float64, len(g)), 0
for i := range u {
    for k+1 < len(hull) && from[k+1] <= float64(i) {
        k++
    }
    d := float64(i - hull[k])
    u[i] = a*d*d + g[hull[k]]
}
return u
```

Silinen bir $i$ parabolüne hiçbir yerde ihtiyaç yoktur: başlangıcından önce daha eski bir parabol, ondan sonra ise $j$ parabolü daha aşağıdadır. Her parabol bir kez eklenir ve en çok bir kez silinir, dolayısıyla adım sayısı $N$ ile orantılıdır. Yöntem Felzenszwalb ve Huttenlocher'e aittir [@felzenszwalbhuttenlocher2012]. $h = \frac{1}{100}$ ve $t = \frac12, 1, \frac32$ ile @ex:phj-corners örneğinin çözümleri için program yuvarlama dışında kesindir, çünkü minimum noktaları ızgara noktalarıdır.

## Hızlı tarama

Adımı $h$ olan bir kare ızgara üzerinde $|\nabla u| = 1$ için, türevlerin yerine cephenin geldiği yana bakan farkları koyarız. Bir ızgara noktasının iki yatay komşusunun değerlerinden küçük olanı $a$, iki düşey komşusunun değerlerinden küçük olanı $b$ olsun. Noktadaki $U$ değeri şöyle tanımlanır:
$$ \max(U - a, 0)^2 + \max(U - b, 0)^2 = h^2 . $$ {#eq:phj-upwind}
Sol taraf $U > \min(a, b)$ için $U$ ile birlikte büyür, dolayısıyla tek bir çözüm vardır:
$$ U = \begin{cases} \min(a, b) + h , & |a - b| \ge h , \\ \frac12 \big( a + b + \sqrt{2h^2 - (a - b)^2} \big) , & |a - b| < h . \end{cases} $$ {#eq:phj-update}

::: algorithm alg:phj-sweeping (Uzaklık için hızlı tarama)
1. girdi: adımı $h$ olan, kaynaklarda değeri $0$, öteki bütün noktalarda $\infty$ olan bir kare ızgara
2. ızgaranın bütün noktalarını dolaşın ve @eq:phj-update sayısı daha küçükse her değerin yerine bu sayıyı koyun
3. 2\. adımı noktaların öteki üç sırasıyla yineleyin: iki indisin her biri yukarı ya da aşağı doğru ilerler
4. hiçbir değer değişmeyene kadar 2 ve 3. adımları yineleyin ve değerleri döndürün
:::

```go file=examples/N9/hopflax/hopflax.go region=update
func update(a, b, h float64) float64 {
    if a > b {
        a, b = b, a
    }
    if !(b-a < h) { // also true if a and b are infinite
        return a + h
    }
    return (a + b + math.Sqrt(2*h*h-(b-a)*(b-a))) / 2
}
```

Her değer yalnızca daha küçük değerleri olan komşulara bağlıdır, dolayısıyla bilgi karakteristikler boyunca ilerler. İndislerin arttığı bir tarama onu, yukarı ve sağa giden bütün karakteristikler boyunca bir geçişte taşır. Dört sıra, yönlerin dört çeyreğine hizmet eder. Zhao yakınsaklığı ve hata sınırlarını ispatladı [@zhao2005].

Birim karenin merkezindeki bir kaynak için, dört taramalık bir tur son değerleri verir. $h = \frac{1}{40}, \frac{1}{80}, \frac{1}{160}, \frac{1}{320}$ için en büyük hatalar $0.0256$, $0.0155$, $0.0092$ ve $0.0053$'tür. Hatanın $h|\log h|$'ye oranı $0.27$ ile $0.30$ arasındadır. Logaritma, uzaklığın ikinci türevlerinin $\frac1r$ mertebesinde olduğu kaynaktan gelir.

::: check chk:phj-computing
1. $h = 1$ ve $a = b = 0$ için @eq:phj-update formülünden $U$'yu bulun. Bu, hangi doğruya uzaklıktır?
2. @alg:phj-hopf-lax algoritmasında $j = 0$ olan parabol neden hiçbir zaman silinmez?
:::
