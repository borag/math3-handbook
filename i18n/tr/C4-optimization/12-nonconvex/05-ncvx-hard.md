---
title: "Zorluk ve global yöntemler"
source: content/C4-optimization/12-nonconvex/05-ncvx-hard.md
source_hash: "20c23c25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buraya kadarki garantiler yereldir. Bu kısım, daha güçlü hiçbir şeyin neden ucuza gelmediğini gösterir, sonra bir bedel karşılığında global minimumları gerçekten bulan iki yöntem verir.

## Yerel minimum noktası olup olmadığına karar vermek zordur

Her $x \ge 0$ için $x^{\mathsf T} D x \ge 0$ olan simetrik bir $D$ matrisine kopozitif denir. Her pozitif yarı tanımlı matris kopozitiftir, elemanları negatif olmayan her matris de öyledir.

::: theorem thm:ncvx-local-min-hard (Murty ve Kabadi) {lean="none: Mathlib has no theory of NP hardness"}
$D$, elemanları tam sayı olan simetrik bir $n \times n$ matris olsun. Şu problemler NP-zordur:

1. $0$'ın, $x \ge 0$ kısıtıyla $x^{\mathsf T} D x$'in bir yerel minimum noktası olup olmadığına karar vermek;
2. $0$'ın, $\mathbb{R}^n$ üzerinde dördüncü dereceden $p(y) = \sum_{i, j} d_{ij} y_i^2 y_j^2$ polinomunun bir yerel minimum noktası olup olmadığına karar vermek.
:::

K. G. Murty ve S. N. Kabadi bunu 1987'de ispatladı [@murty1987]. İki soru da $D$'nin kopozitif olup olmadığını sorar. $q(x) = x^{\mathsf T} D x$ fonksiyonu $s > 0$ için $q(sx) = s^2 q(x)$ eşitliğini sağlar. Dolayısıyla $x \ge 0$ kümesinde $0$ yakınında $q \ge 0$ olması, ancak ve ancak bütün kümede $q \ge 0$ ise geçerlidir ve $0$ ancak ve ancak $D$ kopozitif ise bir yerel minimum noktasıdır. İkinci soru için $x_i = y_i^2$ alın: her $x \ge 0$ böyle elde edilir, $p(y) = q(x)$'tir ve $p$ dördüncü dereceden homojendir. Zor kısım indirgemedir. Murty ve Kabadi, alt küme toplamı probleminin bir örneğinden polinom büyüklükte bir $D$ matrisi kurar; öyle ki $D$ ancak ve ancak örneğin bir çözümü varsa kopozitif değildir.

Kopozitiflik özdeğerlerle test edilemez. Satırları $(0, 1)$ ve $(1, 0)$ olan matris kopozitiftir, çünkü $x \ge 0$ için $x^{\mathsf T} D x = 2 x_1 x_2 \ge 0$'dır, ama özdeğerleri $\pm 1$'dir.

$y = 0$ noktasında $p$ polinomunun gradyanı da Hesse matrisi de sıfırdır, dolayısıyla $0$ ikinci mertebeden bir durağan noktadır. Demek ki P = NP olmadıkça, verinin büyüklüğüne göre polinom zamanda çalışan hiçbir yöntem, bir polinomun ikinci mertebeden durağan noktalarından hangilerinin yerel minimum noktası olduğunu söyleyemez.

## Tek değişkende global bir yöntem

Global bir minimumu belgelemek için bir yöntem, $f$'nin ne kadar hızlı değişebileceği üzerinde bir sınıra ihtiyaç duyar. $f \colon [a, b] \to \mathbb{R}$, $\lvert f(x) - f(y) \rvert \le L \lvert x - y \rvert$ [[lipschitz-condition|Lipschitz koşulunu]] sağlasın. O zaman her $f(x_i)$ değeri $f(x) \ge f(x_i) - L \lvert x - x_i \rvert$ alt sınırını, yani tepesi $(x_i, f(x_i))$ olan bir koni verir.

::: definition def:ncvx-piyavskii (Piyavskii algoritması)
$f$, $[a, b]$ üzerinde L-Lipschitz olsun ve $x_1, \dots, x_k$, $[a, b]$'nin noktaları olsun. Bu noktaların testere dişi fonksiyonu şudur:
$$ \ell_k(x) = \max_{1 \le i \le k} \big( f(x_i) - L \lvert x - x_i \rvert \big) \le f(x) . $$ {#eq:ncvx-sawtooth}
$f$'yi önce $a$ ve $b$'de, sonra her seferinde o anki testere dişinin en alçak bir noktasında hesaplayan yönteme **Piyavskii algoritması** (Piyavskii's algorithm) denir. Bulunan en iyi değerin testere dişinin en küçük değerine uzaklığı en çok $\varepsilon$ olduğunda yöntem durur.
:::

::: lean def:ncvx-piyavskii
:::

$\ell_k$'nin en küçük değeri $\min f$'nin bir alt sınırıdır, dolayısıyla durma anında en iyi değerin $\min f$'ye uzaklığı en çok $\varepsilon$'dur. Bu, hiçbir yerel yöntemin veremeyeceği bir sertifikadır.

En alçak noktayı bulmak kolaydır. Noktaları sıralayın ve $x_i < x_{i+1}$, değerleri $f_i$ ve $f_{i+1}$ olan komşular olsun. $[x_i, x_{i+1}]$ üzerinde iki komşunun konileri ötekilerin üstündedir. $j < i$ için Lipschitz koşulu $f_j - L(x - x_j) = f_j - L(x_i - x_j) - L(x - x_i) \le f_i - L(x - x_i)$ verir ve sağdaki noktalar için de durum aynıdır. İki koni, aralığın en alçak noktasında kesişir:
$$ x = \frac{x_i + x_{i+1}}{2} + \frac{f_i - f_{i+1}}{2L} , \qquad \ell_k(x) = \frac{f_i + f_{i+1}}{2} - \frac{L (x_{i+1} - x_i)}{2} . $$ {#eq:ncvx-sawtooth-min}
Yöntem aralıkları ikinci formülle karşılaştırır ve değeri en küçük olan aralığı böler.

::: algorithm alg:ncvx-piyavskii (Piyavskii algoritması) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: $[a, b]$ üzerinde $f$, bir $L$ Lipschitz sabiti ve bir $\varepsilon > 0$ toleransı.
1. $f$'yi $a$ ve $b$'de hesaplayın
2. tekrarlayın:
3. | $f_{\mathrm{best}}$ bulunan en küçük değer, $x_{\mathrm{best}}$ de alındığı nokta olsun
4. | sıralı noktaların, @eq:ncvx-sawtooth-min içindeki $\ell$ değeri en küçük olan $[x_i, x_{i+1}]$ aralığını bulun
5. | $f_{\mathrm{best}} - \ell \le \varepsilon$ ise $x_{\mathrm{best}}$ ve $f_{\mathrm{best}}$ döndürün
6. | $f$'yi o aralığın @eq:ncvx-sawtooth-min ile bulunan en alçak $x$ noktasında hesaplayın
:::

`Piyavskii` fonksiyonu noktaları değerleriyle birlikte sıralı tutar:

```go file=examples/C4/nonconvex/nonconvex.go region=piyavskii
xbest, fbest = nodes[0].x, nodes[0].y
for _, q := range nodes {
    if q.y < fbest {
        xbest, fbest = q.x, q.y
    }
}
lower, s := math.Inf(1), 0
for i := 0; i+1 < len(nodes); i++ {
    l := (nodes[i].y+nodes[i+1].y)/2 - L*(nodes[i+1].x-nodes[i].x)/2
    if l < lower {
        lower, s = l, i
    }
}
if fbest-lower <= eps {
    return xbest, fbest, lower, pts
}
x := (nodes[s].x+nodes[s+1].x)/2 + (nodes[s].y-nodes[s+1].y)/(2*L)
nodes = append(nodes, node{x, f(x)})
sort.Slice(nodes, func(i, j int) bool { return nodes[i].x < nodes[j].x })
pts = append(pts, x)
```

@fig:ncvx-piyavskii içindeki resim, üç yerel minimumu olan bir fonksiyonda testere dişini gösterir.

::: figure fig:ncvx-piyavskii {fig=c4-ncvx-piyavskii width=1}
$[2.7, 7.5]$ üzerinde $f(x) = \sin x + \sin(10x/3)$ için $L = \frac{13}{3}$ ile Piyavskii algoritması, $3$, $6$ ve $12$ değerlendirmeden sonra. Fonksiyonun üç yerel minimumu vardır ve $-1.8996$ global minimumu $x = 5.1457$'de alınır. Her panel $f$'yi, altındaki $\ell_k$ testere dişini ve değerlendirilen noktaları gösterir. Yeni nokta her zaman en alçak diştedir. $12$ değerlendirmeden sonra bir nokta, minimum noktasına $0.03$'ten daha yakındır.
:::

::: proposition prop:ncvx-piyavskii-count (Piyavskii algoritmasının değerlendirmeleri) {lean="none: the count of evaluations and the matching lower bound need a long argument on the runs of the method"}
$f$, $[a, b]$ üzerinde L-Lipschitz olsun ve $0 < \varepsilon < L(b - a)$ olsun.

1. Piyavskii algoritması $L(b - a)/\varepsilon + 1$'den az değerlendirmeden sonra, $\min f$'ye uzaklığı en çok $\varepsilon$ olan bir değerle durur.
2. Bir yöntem her değerlendirme noktasını daha önce görülen değerlerden seçsin ve bulunan en küçük değeri döndürsün. Her L-Lipschitz $f$ için $\min f$'ye uzaklığı en çok $\varepsilon$ olan bir değer döndürüyorsa, $f = 0$ üzerinde en az $L(b - a)/(2\varepsilon)$ değerlendirmeye ihtiyaç duyar.
:::

İspatın planı şöyledir; ayrıntılar @exr:ncvx-piyavskii-count-proof alıştırmasında istenir.

1. Yeni bir $x$ noktası $[x_i, x_{i+1}]$ aralığını $\ell$ düzeyinde bölsün. Yöntem durmamıştır, dolayısıyla $\ell < f_{\mathrm{best}} - \varepsilon \le f_i - \varepsilon$'dur. @eq:ncvx-sawtooth-min gereğince $L(x - x_i) = f_i - \ell > \varepsilon$ ve aynı biçimde $L(x_{i+1} - x) > \varepsilon$ olur. Demek ki üçüncü bir nokta eklendikten sonra komşular arasındaki uzaklık $\varepsilon/L$'den büyüktür ve $L(b - a)/\varepsilon + 1$'den az nokta vardır. İki nokta varken sınır, $\varepsilon < L(b - a)$ olduğu için geçerlidir.
2. $f = 0$ üzerinde yöntem $m$ noktada değerlendirme yapsın. İki komşu arasındaki uzaklık $2\varepsilon/L$'den büyükse aralarına derinliği $\varepsilon$'dan büyük bir koni, başka her yere sıfır koyun. Bu fonksiyon L-Lipschitz'dir ve yöntemin kullandığı her noktada sıfırdır. Dolayısıyla yöntem onun üzerinde aynı noktaları kullanır ve onun minimumunu $\varepsilon$'dan daha fazla aşan $0$ değerini döndürür. Aynısı, $\varepsilon/L$'den uzun bir uç aralık için de geçerlidir. Dolayısıyla $b - a \le 2m \varepsilon/L$ olur.

Demek ki Piyavskii algoritması en kötü durumda $2$ çarpanı farkıyla optimaldir. $L = 1$ ve $\varepsilon = 10^{-3}$ ile $f = 0$ üzerinde her aralığı ikiye böler ve $500$ ile $1001$ sınırlarının arasında, $513$ değerlendirmeden sonra durur (`TestPiyavskiiConstant`). Çoğu fonksiyon daha kolaydır. On yerel minimumu olan $f(x) = \cos(20\pi x) + (x - 0.62)^2$ fonksiyonu için $[0, 1]$ üzerinde $L = 65$ ile, $\varepsilon = 10^{-2}$, $10^{-3}$ ve $10^{-4}$ için $139$, $251$ ve $483$ değerlendirmeye ihtiyaç duyar (`TestPiyavskiiTen`). En kötü durumun $L/(2\varepsilon)$ sınırları $3250$, $32\,500$ ve $325\,000$'dir, çünkü yöntem yalnızca alçak minimumların yakınında inceltme yapar.

## Boyutun laneti

$n$ değişkende aynı akıl yürütme bir $n$. kuvvete mal olur.

::: proposition prop:ncvx-lower-bound-dimension (Global minimizasyon üstel sayıda değerlendirme gerektirir) {lean="none: the adversary argument over all methods needs a long construction that Mathlib does not have"}
$L > 0$ ve $\varepsilon > 0$ olsun ve $M$, $M < L/(2\varepsilon)$ olan pozitif bir tam sayı olsun. Bir yöntem $f$'yi $[0, 1]^n$ küpünün $M^n$'den az noktasında hesaplasın ve bulunan en iyi değeri döndürsün. O zaman küp üzerinde, döndürülen değerin $\min f$'yi $\varepsilon$'dan daha fazla aştığı L-Lipschitz bir $f$ fonksiyonu vardır.
:::

::: proof
Yöntemi $f = 0$ üzerinde çalıştırın. Küpü, kenarı $1/M$ olan $M^n$ alt küpe bölün. $M^n$'den az nokta kullanılmıştır, dolayısıyla bir alt küpün iç kısmında bunların hiçbiri yoktur. $c$ onun merkezi olsun ve $f(x) = \min \big( 0, L \lVert x - c \rVert - L/(2M) \big)$ alın. Bu fonksiyon L-Lipschitz'dir ve $c$ merkezli, $1/(2M)$ yarıçaplı açık yuvarın dışında sıfırdır; bu yuvar alt küpün iç kısmındadır. Dolayısıyla $f$, $f = 0$ üzerinde kullanılan her noktada sıfırdır. Her noktayı o ana kadar görülen değerlerden seçen bir yöntem $f$ üzerinde aynı noktaları kullanır ve $0$ değerini döndürür. Ama $\min f = -L/(2M) < -\varepsilon$'dur.
:::

$L = 1$, $\varepsilon = 10^{-2}$ ve $n = 10$ için $M = 49$ alın: böyle hiçbir yöntem, $49^{10} \approx 8.0 \times 10^{16}$'dan az değerlendirmeyle minimumu $10^{-2}$ hatayla bulmayı garanti edemez. Aynı tümsek, yerel bir yöntemi birçok rastgele başlangıçtan çalıştıran çoklu başlangıcı da boşa çıkarır: bir başlangıç verilen bir alt küpe $M^{-n}$ olasılıkla düşer.

## Dal ve sınır yöntemi

Bazı problemlerin, global bir yöntemin kullanabileceği bir yapısı vardır: tanım kümesinin her parçası üzerinde ucuz bir alt sınır. Tanım kümesini parçalara bölen, yani dallanan, ve alt sınırı o ana kadar bulunan en iyi noktadan daha iyi olmayan her parçayı eleyen yönteme **dal ve sınır yöntemi** (branch and bound) denir. Piyavskii'nin testere dişi böyle bir sınırdır ve çok değişkende yaygın sınır, dışbükey bir gevşetmedir. A. H. Land ve A. G. Doig yöntemi 1960'ta tam sayılı programlar için, gevşetme olarak doğrusal programlarla, önerdi [@land1960].

Şu tam sayılı programı alın:
$$ \text{maksimize edin:} \quad 5x_1 + 4x_2 \quad \text{kısıtlar:} \quad x_1 + x_2 \le 5 , \quad 10x_1 + 6x_2 \le 45 , \quad x_1, x_2 \ge 0 \text{ tam sayı} . $$ {#eq:ncvx-integer-program}
Olurlu kümesi sonlu bir nokta kümesidir ve bu küme dışbükey değildir. $x$'in tam sayı olması koşulunu kaldırın; sonuç bir [[linear-program|doğrusal program]]dır (@def:lpsx-linear-program), yani gevşetmedir. Gevşetmenin olurlu kümesi tam sayı noktalarını içerir, dolayısıyla bir maksimizasyonda optimal değeri bir üst sınırdır.

::: algorithm alg:ncvx-branch-bound (Tam sayılı bir program için dal ve sınır yöntemi) {lean="none: the routine solves relaxations in floating point, and Mathlib has no specification for its output"}
Girdi: maksimize edilecek, değişkenleri $\mathrm{lo} \le x \le \mathrm{hi}$ sınırlarını taşıyan tam sayılı bir program.
1. en iyi değer $v^* = -\infty$ olsun ve ek sınırı olmayan kökü bir yığına (stack) koyun
2. yığın boş olmadığı sürece:
3. | yığından bir düğüm alın ve gevşetmesini çözün; değeri $v$, çözümü $x$ olsun
4. | gevşetme olurlu değilse ya da $v \le v^*$ ise düğümü eleyin
5. | değilse, $x$ tam sayıysa $v^* = v$ olsun ve $x$'i saklayın
6. | değilse $x_j$'si tam sayı olmayan bir $j$ seçin ve $x_j \ge \lceil x_j \rceil$ ve $x_j \le \lfloor x_j \rfloor$ çocuklarını yığına koyun
7. saklanan $x$'i ve $v^*$'ı döndürün
:::

`BranchBound` fonksiyonu her gevşetmeyi, Bölüm 5'teki iki aşamalı simpleks yöntemiyle (@alg:lpsx-two-phase), rasyonel sayılarda kesin olarak çözer:

```go file=examples/C4/nonconvex/nonconvex.go region=branch-bound
it := stack[len(stack)-1]
stack = stack[:len(stack)-1]
x, v, ok := relax(A, b, c, it.lo, it.hi)
nd := Node{Parent: it.parent, Lo: it.lo, Hi: it.hi, Feas: ok, X: x, Value: v}
id := len(tree)
j := -1
switch {
case !ok:
    nd.Fate = "infeasible"
case value != nil && v.Cmp(value) <= 0:
    nd.Fate = "bound"
default:
    for k := 0; k < n && j < 0; k++ {
        if !x[k].IsInt() {
            j = k
        }
    }
    if j < 0 {
        nd.Fate = "integer"
        best, value = x, v
    } else {
        nd.Fate = "branch"
    }
}
tree = append(tree, nd)
if j >= 0 {
    fl := new(big.Int).Quo(x[j].Num(), x[j].Denom()).Int64() // ⌊x_j⌋, as x_j > 0
    down, up := append([]int64(nil), it.hi...), append([]int64(nil), it.lo...)
    down[j], up[j] = fl, fl+1
    stack = append(stack, item{id, up, it.hi}, item{id, it.lo, down}) // x_j ≤ ⌊v⌋ is popped first
}
```

@eq:ncvx-integer-program üzerinde ağacın beş düğümü vardır ve @fig:ncvx-branch-bound içindeki resim onu çizer (`TestBranchBound`). Kök gevşetmesinin çözümü $\frac{95}{4}$ değerli $(\frac{15}{4}, \frac54)$'tür, dolayısıyla $x_1$ üzerinde dallanır. $x_1 \le 3$ çocuğu $23$ değerli $(3, 2)$ tam sayı noktasını verir. $x_1 \ge 4$ çocuğu $\frac{70}{3} > 23$ değerli $(4, \frac56)$'yı verir, dolayısıyla $x_2$ üzerinde dallanır. Onun $x_2 \le 0$ çocuğu $\frac{45}{2} \le 23$ ile $(\frac92, 0)$'ı verir ve sınırla elenir, $x_2 \ge 1$ çocuğu ise olurlu değildir. Optimum, $23$ değerli $(3, 2)$'dir. Kökün çözümünü yuvarlamak olurlu olmayan $(4, 1)$'i verir ve onun altındaki en yakın olurlu tam sayı noktası olan $(3, 1)$'in değeri $19$'dur.

::: figure fig:ncvx-branch-bound {fig=c4-ncvx-branch-bound width=1}
@eq:ncvx-integer-program üzerinde dal ve sınır yöntemi. (a) Gevşetmenin çokgeni, tam sayı noktaları, gevşetmenin $(\frac{15}{4}, \frac54)$ optimumu ve ilk dallanmanın $x_1 \le 3$ ve $x_1 \ge 4$ parçaları. (b) Önce $x_j \le \lfloor x_j \rfloor$ çocuğuyla, derinlik öncelikli gezilen ağaç. Her düğüm, gevşetmesinin değerini ve sonucunu gösterir: dallanma, tam sayı, $23$ sınırıyla elenmiş ya da olurlu değil.
:::

Ağacın büyüklüğünü iyi sınırlar ve düğümlerin iyi bir sırası belirler. En kötü durumda ağacın büyüklüğü üsteldir.

::: check chk:ncvx-hard
Satırları $(1, -1)$ ve $(-1, 1)$ olan matris kopozitif midir? Satırları $(1, -3)$ ve $(-3, 1)$ olan matris kopozitif midir? $[0, 1]$ üzerinde $f(x) = \lvert x - 0.5 \rvert$ için Piyavskii algoritmasını $L = 2$ ile çalıştırın: ilk iki değerlendirmeden sonraki testere dişini ve üçüncü noktayı bulun.
:::
