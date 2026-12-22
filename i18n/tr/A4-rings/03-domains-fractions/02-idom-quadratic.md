---
title: Kuadratik tam sayılar halkaları
source: content/A4-rings/03-domains-fractions/02-idom-quadratic.md
source_hash: "7354d028"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki Gauss tam sayıları $\mathbb{Z}[i]$, tam sayılara $-1$'in bir karekökünü ekler. Aynı biçimde, kare olmayan herhangi bir tam sayının karekökünü de ekleyebiliriz. Bu halkalar çarpanlara ayırma için ilk deneme örnekleridir ve Bölüm 4 onları sık sık kullanır.

## Z[√d] halkaları

::: definition def:idom-quadratic-ring (Kuadratik tam sayılar halkası)
$d$, kare olmayan bir tam sayı olsun; dolayısıyla $d \neq 0, 1$ olur. $d < 0$ olduğunda $\sqrt d = i\sqrt{\lvert d \rvert}$ alın. $a$ ve $b$ tam sayıları için $a + b\sqrt d$ biçimindeki karmaşık sayıların $\mathbb{Z}[\sqrt d]$ kümesine **kuadratik tam sayılar halkası** (quadratic integer ring) denir.
:::

::: lean def:idom-quadratic-ring
:::

$\mathbb{Z}[\sqrt d]$ kümesi $1$'i içerir ve farklar altında kapalıdır. Çarpımlar altında da kapalıdır, çünkü $(\sqrt d)^2 = d$ olduğundan
$$ (a + b\sqrt d)(c + e\sqrt d) = (ac + dbe) + (ae + bc)\sqrt d . $$ {#eq:idom-product}
Böylece @prop:rng-subring-test gereğince $\mathbb{C}$'nin bir alt halkasıdır ve bir cismin alt halkası olduğu için bir tamlık bölgesidir. $d = -1$ için bu $\mathbb{Z}[i]$'dir. $d > 0$ için $\mathbb{R}$ içinde yer alır.

Her elemanın $a + b\sqrt d$ biçiminde tek bir yazılışı vardır. Gerçekten, $b \neq b'$ olmak üzere $a + b\sqrt d = a' + b'\sqrt d$ olsun. O zaman $\sqrt d = (a - a')/(b' - b)$ bir rasyonel sayı olur. Bu yanlıştır: $d < 0$ için $\sqrt d$ gerçek sayı değildir, $d > 0$ için ise @exr:pc-sqrt-irrational gereğince $\sqrt d$ irrasyoneldir. Demek ki $b = b'$ ve sonra $a = a'$ olur.

::: definition def:idom-norm (Norm)
$\mathbb{Z}[\sqrt d]$ içinde $x = a + b\sqrt d$ elemanının eşleniği $\bar x = a - b\sqrt d$'dir. $x$'in **norm**u şu tam sayıdır:
$$ N(x) = x \bar x = a^2 - db^2 . $$
:::

::: lean def:idom-norm
:::

$d < 0$ için eşlenik, karmaşık eşleniktir ve $N(x) = \lvert x \rvert^2 = a^2 + \lvert d \rvert b^2$, $x$'in $0$'a uzaklığının karesidir. Bu, @fig:idom-opening içindeki yarıçapın karesidir. $d > 0$ için eşlenik karmaşık eşlenik değildir ve norm negatif olabilir: $N(1 + \sqrt 2) = 1 - 2 = -1$. Her iki durumda da $N(x) = 0$ yalnızca $x = 0$ için olur, çünkü $b \neq 0$ iken $a^2 = db^2$ olsaydı $d = (a/b)^2$ bir kare olurdu.

::: proposition prop:idom-norm-multiplicative (Norm çarpımsaldır)
$\mathbb{Z}[\sqrt d]$ içindeki her $x$ ve $y$ için $\overline{xy} = \bar x \bar y$ ve $N(xy) = N(x)N(y)$.
:::

::: proof
$x = a + b\sqrt d$ ve $y = c + e\sqrt d$ olsun. @eq:idom-product içinde $b$ ve $e$ yerine $-b$ ve $-e$ alınırsa $\bar x \bar y = (ac + dbe) - (ae + bc)\sqrt d$ olur ve bu $\overline{xy}$'dir. Halka değişmeli olduğundan $N(xy) = xy \, \overline{xy} = x \bar x \, y \bar y = N(x)N(y)$ bulunur.
:::

::: lean prop:idom-norm-multiplicative
:::

Açık yazılırsa önerme şu özdeşliktir:
$$ (a^2 - db^2)(c^2 - de^2) = (ac + dbe)^2 - d(ae + bc)^2 , $$
Brahmagupta bunu yedinci yüzyılda biliyordu. @exr:idom-norm-mult onu sayıları iki karenin toplamı olarak yazmak için kullanır.

## Tersinir elemanlar

Norm, $\mathbb{Z}[\sqrt d]$ hakkındaki soruları tam sayılar hakkındaki sorulara dönüştürür. İlk soru, hangi elemanların tersinir olduğudur.

::: proposition prop:idom-units-norm (Tersinir elemanların normu ±1'dir)
$\mathbb{Z}[\sqrt d]$ içindeki bir $x$ elemanı, ancak ve ancak $N(x) = \pm 1$ ise tersinirdir. Bu durumda $x^{-1} = N(x)\bar x$ olur.
:::

::: proof
$xy = 1$ olsun. O zaman @prop:idom-norm-multiplicative gereğince $N(x)N(y) = N(1) = 1$ olur. İki çarpan da tam sayıdır, dolayısıyla $N(x) = \pm 1$. Tersine, $N(x) = \pm 1$ olsun. O zaman $x \cdot N(x)\bar x = N(x)^2 = 1$ olur ve $N(x)\bar x$ elemanı $\mathbb{Z}[\sqrt d]$ içindedir.
:::

::: lean prop:idom-units-norm
:::

::: example ex:idom-units-imaginary (d < 0 için tersinir elemanlar)
$d < 0$ olsun. Tersinir bir $a + b\sqrt d$ elemanı için $a^2 + \lvert d \rvert b^2 = 1$ olur. $d = -1$ için bu, @exr:rng-gaussian-units içindeki gibi $\pm 1$ ve $\pm i$ olmak üzere dört tersinir eleman verir. $d \leq -2$ için $b = 0$ ve $a = \pm 1$ olmak zorundadır. Demek ki $\mathbb{Z}[\sqrt{-5}]^{\times} = \{1, -1\}$.
:::

$d < 0$ için belirli bir normdaki elemanlar bir çember üzerinde yer alır, dolayısıyla yalnızca sonlu sayıda vardır. @fig:idom-norms içindeki resim, bir kutudaki Gauss tam sayılarının normlarını gösterir. $1 + i$'nin normu $2$ ile $2 + i$'nin normu $5$'in çarpımı, bu iki sayının $(1 + i)(2 + i) = 1 + 3i$ çarpımının normu olan $10$'dur. $3$, $7$, $11$ ve $12$ sayıları hiçbir zaman norm olarak ortaya çıkmaz. Bunlar iki karenin toplamı değildir.

::: figure fig:idom-norms {fig=a4-idom-norms width=0.6}
$\lvert a \rvert, \lvert b \rvert \leq 4$ olan her $a + bi$ Gauss tam sayısının $a^2 + b^2$ normu; norm büyüdükçe renk koyulaşır. Daire içine alınmış hücreler $1 + i$, $2 + i$ ve çarpımları $1 + 3i$'dir; normları $2$, $5$ ve $10 = 2 \cdot 5$'tir.
:::

$d > 0$ için resim değişir. Normu $\pm 1$ olan elemanlar $a^2 - db^2 = \pm 1$ olan iki hiperbol üzerinde yer alır ve sonsuz sayıda tersinir eleman olabilir.

::: example ex:idom-sqrt2-powers (1 + √2'nin kuvvetleri)
$\mathbb{Z}[\sqrt 2]$ içinde $\varepsilon = 1 + \sqrt 2$ olsun. O zaman $N(\varepsilon) = -1$ olduğundan $\varepsilon$ tersinirdir ve $\varepsilon^{-1} = -\bar\varepsilon = -1 + \sqrt 2$. Kuvvetleri şunlardır:
$$ \varepsilon^2 = 3 + 2\sqrt 2, \qquad \varepsilon^3 = 7 + 5\sqrt 2, \qquad \varepsilon^4 = 17 + 12\sqrt 2 , $$
ve normları $1, -1, 1$'dir. $\varepsilon > 1$ olduğundan $\varepsilon^n$ kuvvetlerinin hepsi farklıdır, dolayısıyla $\mathbb{Z}[\sqrt 2]$ içinde sonsuz sayıda tersinir eleman vardır.
:::

$\varepsilon$ ile çarpma, $a + b\sqrt 2$ elemanını $(a + 2b) + (a + b)\sqrt 2$ elemanına gönderir. Böylece tersinir elemanları @fig:idom-units-sqrt2 içindeki iki hiperbol boyunca, her adımda bir hiperbolden ötekine taşır.

::: figure fig:idom-units-sqrt2 {fig=a4-idom-units-sqrt2 width=0.85}
$\mathbb{Z}[\sqrt 2]$ halkasının $a + b\sqrt 2$ tersinir elemanları, $(a, b)$ noktaları olarak. Düz çizgili hiperbol $a^2 - 2b^2 = 1$, kesikli olan $a^2 - 2b^2 = -1$'dir. Oklar $\varepsilon = 1 + \sqrt 2$ için $1$, $\varepsilon$, $\varepsilon^2$ ve $\varepsilon^3$'ü izler. Her adımda hiperbol değiştirir ve $b = \pm a/\sqrt 2$ asimptotları boyunca dışa doğru ilerler.
:::

::: proposition prop:idom-sqrt2-units (Z[√2] halkasının tersinir elemanları)
$\mathbb{Z}[\sqrt 2]$ halkasının tersinir elemanları, $n \in \mathbb{Z}$ için $\pm(1 + \sqrt 2)^n$ sayılarıdır.
:::

::: proof
$\varepsilon = 1 + \sqrt 2$ alın. Önce $v = a + b\sqrt 2$, $v > 1$ olan tersinir bir eleman olsun. $v \geq \varepsilon$ olduğunu gösterelim. $v\bar v = \pm 1$ olduğundan $\lvert \bar v \rvert = 1/v < 1$ olur. O zaman $2a = v + \bar v > 1 - 1 = 0$ ve $2b\sqrt 2 = v - \bar v > 1 - 1 = 0$. Demek ki $a$ ve $b$ pozitif tam sayılardır ve $v = a + b\sqrt 2 \geq 1 + \sqrt 2 = \varepsilon$.

Şimdi $u$ herhangi bir tersinir eleman olsun. Gerekirse $u$ yerine $-u$ alarak $u > 0$ yapın. $\varepsilon > 1$ olduğundan $\varepsilon^n \leq u < \varepsilon^{n+1}$ olacak şekilde bir $n$ tam sayısı vardır. $v = u\varepsilon^{-n}$ tersinir elemanı $1 \leq v < \varepsilon$ koşulunu sağlar. İspatın ilk paragrafına göre $v$, $1$'den büyük olamaz, dolayısıyla $v = 1$ ve $u = \varepsilon^n$ olur.
:::

::: lean prop:idom-sqrt2-units
:::

Aynı argüman, $\pm 1$'den başka bir tersinir eleman bilindiğinde her $d > 1$ için işler. O zaman $\varepsilon > 1$ olan en küçük tersinir elemanı verir ve bütün tersinir elemanlar $\pm \varepsilon^n$ olur. @exr:idom-sqrt3-units bunu $d = 3$ için, @exr:idom-pell ise her $d$ için yapar.

## Norm ile çarpanlara ayırma

Bir tamlık bölgesinde $0$ olmayan ve tersinir olmayan bir eleman, bazen tersinir olmayan iki elemanın çarpımı olarak yazılabilir. $d < 0$ olan $\mathbb{Z}[\sqrt d]$ içinde norm, bütün bu çarpımları bulur. $y$ ve $z$ tersinir olmayan elemanlar olmak üzere $x = yz$ ise $N(y)N(z) = N(x)$ olur ve $N(y) > 1$, $N(z) > 1$'dir. Dolayısıyla $N(y)$, $N(x)$'in $1 < m < N(x)$ koşulunu sağlayan bir $m$ bölenidir. Normu $m$ olan sonlu sayıda eleman vardır ve her birini deneriz.

$y$'nin $x$'i bölüp bölmediğini test etmek için $\mathbb{C}$ içinde hesap yapın: $x/y = x\bar y/N(y)$. Demek ki $y$, $\mathbb{Z}[\sqrt d]$ içinde ancak ve ancak $N(y)$ tam sayısı $x\bar y$'nin her iki katsayısını da böldüğünde $x$'i böler. Her çarpanlara ayırma iki kez, $yz$ ve $zy$ olarak, ayrıca her tersinir $u$ için bir kez daha, $(uy)(u^{-1}z)$ olarak ortaya çıkar. Her birini bir kez listeleriz.

::: algorithm alg:idom-factor-norm (d < 0 için x'in norm ile çarpanlara ayrılışları)
1. $n \gets N(x)$
2. $m^2 \leq n$ ve $m \mid n$ olan her $m = 2, 3, \dots$ için
3. | $a^2 + \lvert d \rvert b^2 = m$ olan her $y = a + b\sqrt d$ için
4. | | $m$, $x\bar y$'nin her iki katsayısını da bölüyorsa
5. | | | $z \gets x\bar y/m$
6. | | | $\{y, z\}$ ikilisini, sıra ve tersinir elemanlar farkıyla daha önce kaydedilmemişse kaydedin
7. kaydedilen ikilileri döndürün
:::

Adım 2'deki $m^2 \leq n$ sınırı yeterlidir, çünkü iki çarpandan birinin normu daha küçüktür. $m$ normu en az $2$'dir ve $n/m \geq m \geq 2$ olduğundan iki çarpan da tersinir değildir. Adım 3'te $\lvert b \rvert \leq \sqrt{m/\lvert d \rvert}$ ve $a = \pm\sqrt{m - \lvert d \rvert b^2}$ olduğundan döngü kısadır.

`quadint` paketi $a + b\sqrt d$ elemanını bir `int64` çifti olarak yazar. Norm ve tersinirlik testi birer satırdır:

```go file=examples/A4/quadint/quadint.go region=norm
// Conj returns the conjugate a - b√d of x = a + b√d.
func (r Ring) Conj(x Elem) Elem { return Elem{x.A, -x.B} }

// Norm returns N(x) = x * Conj(x) = a² - db².
func (r Ring) Norm(x Elem) int64 { return x.A*x.A - r.D*x.B*x.B }

// IsUnit reports whether x is a unit: N(x) = ±1, with inverse ±Conj(x).
func (r Ring) IsUnit(x Elem) bool {
    n := r.Norm(x)
    return n == 1 || n == -1
}
```

Döngü algoritmanın adımlarını izler. `OfNorm` yöntemi normu $m$ olan elemanları listeler, `Div` adım 4'teki testi yapar ve `Canon`, her $\{uy : u \text{ tersinir}\}$ kümesinden bir eleman seçer:

```go file=examples/A4/quadint/quadint.go region=factor
for m := int64(2); m*m <= n; m++ { // N(y) <= N(z), so N(y)^2 <= N(x)
    if n%m != 0 {
        continue
    }
    for _, y := range r.OfNorm(m) {
        z, ok := r.Div(x, y)
        if !ok {
            continue // N(y) | N(x), but y does not divide x
        }
        cy, cz := r.Canon(y), r.Canon(z)
        key := [2]Elem{cy, cz}
        if less(cz, cy) {
            key = [2]Elem{cz, cy}
        }
        if seen[key] {
            continue
        }
        seen[key] = true
        q, _ := r.Div(x, cy)
        out = append(out, [2]Elem{cy, q})
    }
}
```

::: example ex:idom-six (6'nın iki çarpanlara ayrılışı)
$d = -5$ ve $x = 6$ olsun, yani $n = 36$. $m^2 \leq 36$ olan bölenler $2, 3, 4, 6$'dır. Hiçbir elemanın normu $2$ ya da $3$ değildir, çünkü $a^2 + 5b^2$ bu değerlerden hiçbirini almaz. Normu $4$ olan elemanlar $\pm 2$'dir ve $6 = 2 \cdot 3$. Normu $6$ olan elemanlar $\pm 1 \pm \sqrt{-5}$'tir. $y = 1 + \sqrt{-5}$ için $x\bar y = 6 - 6\sqrt{-5}$ olur ve $6$ her iki katsayıyı da böler, dolayısıyla $z = 1 - \sqrt{-5}$. Diğer üçü, sıra ve işaretler farkıyla aynı ikiliyi verir. Böylece algoritma iki ikili döndürür:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
Program aynı iki ikiliyi bulur. $x = 9$ için $9 = 3 \cdot 3 = (2 + \sqrt{-5})(2 - \sqrt{-5})$ bulur. $x = 2$, $3$ ve $1 \pm \sqrt{-5}$ için hiç ikili bulmaz, çünkü normları $4$, $9$ ve $6$ olan bu elemanlar için normu $2$ ya da $3$ olan bir çarpan gerekirdi.
:::

Demek ki $2$, $3$ ve $1 \pm \sqrt{-5}$ daha fazla ayrılamaz ve $6$, bu tür elemanların çarpımıdır, hem de iki biçimde. Bu iki çarpanlara ayrılışın farkı yalnızca tersinir elemanlardan ibaret değildir, çünkü $2$ ve $3$'ün $4$ ve $9$ normları, $1 \pm \sqrt{-5}$'in $6$ normundan farklıdır. Bölüm 4 bunu kesinleştirir: $\mathbb{Z}[\sqrt{-5}]$, tek türlü çarpanlamanın olmadığı bir tamlık bölgesidir.

::: remark rem:idom-other-rings (Diğer kuadratik halkalar)
$\mathbb{Z}[\sqrt d]$ halkası, türünün her zaman en iyi halkası değildir. $d = -3$ için $\omega = (-1 + \sqrt{-3})/2$ sayısı, $i$'nin $x^2 + 1$'in kökü olması gibi $x^2 + x + 1$'in köküdür, ama $\omega$, $\mathbb{Z}[\sqrt{-3}]$ içinde yer almaz. $a + b\omega$ sayılarının halkası daha büyüktür ve daha iyi davranır. Aynısı $d \equiv 1 \pmod 4$ olan her $d$ için olur.
:::

::: check chk:idom-quadratic
1. $(2 + \sqrt 3)(5 - 2\sqrt 3)$ çarpımını ve iki çarpanın ve çarpımın normlarını hesaplayın.
2. $\mathbb{Z}[\sqrt{-5}]$ içinde normu $9$ olan bütün elemanları bulun.
3. $\mathbb{Z}[\sqrt 2]$ içinde $3 + 2\sqrt 2$'nin tersini bulun ve onu $1 + \sqrt 2$'nin bir kuvveti olarak yazın.
4. $\mathbb{Z}[\sqrt{-5}]$ içinde $1 + \sqrt{-5}$, $3$'ü böler mi? Normu kullanın.
:::

## Pell denklemi {#sec:idom-pell-link link=T1}

Sayı teorisi cildi, $d > 1$ için $\mathbb{Z}[\sqrt d]$ halkasının tersinir elemanlarını başka bir adla inceler. [[pell-equation|Pell denklemi]] $x^2 - dy^2 = 1$ (@def:pell-equation), normu $1$ olan $x + y\sqrt d$ elemanlarını sorar ve bunlar @prop:idom-units-norm gereğince tersinirdir. O cilt, $1$'den büyük en küçük çözümü sürekli kesirlerle bulur ve bütün çözümlerin $\pm \varepsilon^n$ olduğunu (@thm:pell-all-solutions) @prop:idom-sqrt2-units içindeki argümanla ispatlar. Esas çözümünün (@def:pell-fundamental) normu $1$'dir. Dolayısıyla $d = 2$ için bu çözüm, normu $-1$ olan en küçük tersinir eleman $1 + \sqrt 2$'nin karesi olan $\varepsilon^2 = 3 + 2\sqrt 2$'dir.
