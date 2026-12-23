---
title: "Eğriler ve programla mertebeler"
source: content/G13-schemes/09-line-bundles-and-divisors/10-lbd-computing.md
source_hash: "8e6bd9bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eğriler üzerinde bölenler

$X$, Bölüm 6'daki gibi, bir $k$ cismi üzerinde normal bir eğri olsun: ayrılmış, sonlu tipli, boyutu $1$ olan normal bir tamlık şeması. Asal bölenleri kapalı noktalardır. Bir kapalı noktadaki yerel halka bir ayrık değerleme halkasıdır, dolayısıyla $X$ yerel faktöriyeldir ve $\operatorname{Pic}(X) \cong \operatorname{Cl}(X)$'tir. $k$ cebirsel kapalı ve $X$ projektif ise bu, G7'nin sınıf grubudur (@def:cdiv-class-group).

Genel bir $k$ cismi üzerinde bir $x$ kapalı noktasının, $k$ üzerinde sonlu dereceli bir kalan sınıfı cismi vardır. Bir bölenin *derecesi* şudur:
$$ \deg \sum_x n_x x = \sum_x n_x\,[\kappa(x) : k] . $$ {#eq:lbd-degree}
$X$, $k$ üzerinde has ise esas bölenlerin derecesi $0$'dır. Cebirsel kapalı $k$ için bu @cor:cdiv-degree-zero sonucudur. $\mathbb{P}^1_k$ için $n = 1$ ile @thm:lbd-class-pn teoremidir, çünkü $V_+(F)$ noktasının derecesi $\deg F$'dir. Genel durum [@stacksproject2026, Etiket 02RU] içindedir ve onu ispatlamıyoruz. Demek ki has bir normal eğri için derece, bir $\operatorname{Pic}(X) \to \mathbb{Z}$ homomorfizmasıdır.

::: example ex:lbd-elliptic (Rasyonel sayılar üzerinde bir kübik)
$E$, $k = \mathbb{Q}$ üzerinde, sonsuzdaki $Q$ noktasıyla, @ex:lbd-ample-elliptic örneğinin $y^2 = x^3 - x$ eğrisi ve $P = (0, 0)$ olsun. $P$'de $y$ fonksiyonu maksimal ideali üretir, çünkü $x(x^2 - 1) = y^2$'dir ve $x^2 - 1$ tersinirdir. Demek ki $v_P(x) = 2$'dir ve
$$ \operatorname{div} x = 2P - 2Q . $$
$P - Q = \operatorname{div} g$ olduğunu varsayın. O zaman $g$'nin $Q$'da mertebesi $1$ olan bir kutbu olurdu, başka kutbu olmazdı. @ex:lbd-ample-elliptic örneğinde böyle bir $g$'nin var olmadığını gördük. Demek ki $P - Q$'nun sınıfının $\operatorname{Cl}(E)$'deki mertebesi $2$, derecesi ise $0$'dır. Özel olarak $\deg : \operatorname{Cl}(E) \to \mathbb{Z}$, $\mathbb{P}^1$'dekinin tersine, birebir değildir.

$x - 2$ fonksiyonunun yalnız bir sıfırı vardır. Bu, $x = 2$ ve $y^2 = 6$ olan $R$ kapalı noktasıdır ve $\kappa(R) = \mathbb{Q}(\sqrt{6})$'dır. Demek ki $\operatorname{div}(x - 2) = R - 2Q$'dur ve derece $2 - 2 = 0$'dır.
:::

## Bir doğru boyunca mertebe

$\mathbb{F}_p$ üzerindeki $\mathbb{A}^2$'de bir $f/g$ rasyonel fonksiyonunun $\ell = 0$ doğrusu boyunca mertebesi, $f$'deki $\ell$ çarpanlarının sayısından $g$'dekilerin sayısının çıkarılmasıyla bulunur. Polinomları hiç bölmeden sayabiliriz.

::: algorithm alg:lbd-order (Bir doğru boyunca mertebe)
*Girdi:* bir $p$ asalı, $\mathbb{F}_p$ üzerinde $x$ ve $y$'de bir $f \neq 0$ polinomu ve $(a, b) \neq (0, 0)$ olan bir $\ell = ax + by + c = 0$ doğrusu. *Çıktı:* $f$'nin doğru boyunca mertebesi.

1. $a = 0$ ise $x$ ile $y$'nin yerlerini değiştirin.
2. $h(x, y) = f(x - (by + c)/a, y)$'yi hesaplayın.
3. $h$'nin tek terimlilerindeki en küçük $x$ üssünü döndürün.
:::

*Neden doğrudur.* Yerine koyma, $\mathbb{F}_p[x, y]$'nin bir otomorfizmasıdır ve $\ell$'yi $ax$'e gönderir. Demek ki $f$'nin $\ell = 0$ boyunca mertebesi, $h$'nin $x = 0$ boyunca mertebesidir; bu da $x^n$'nin $h$'yi böldüğü en büyük $n$'dir.

```go file=examples/G13/divisors/divisors.go region=order
// Order returns the order of the polynomial f along the line ax + by + c = 0 over F_p, for f and (a, b) not 0.
func Order(f Poly, a, b, c, p int) int {
    x, y := Poly{{1, 0}: 1}, Poly{{0, 1}: 1}
    if a == 0 {
        f, a, b = f.Compose(y, x, p), b, a // exchange x and y
    }
    r := inverse(a, p)
    x[[2]int{0, 1}] = (p - b) * r % p // x becomes x - (by + c)/a
    x[[2]int{0, 0}] = (p - c) * r % p
    n := -1
    for e := range f.Compose(x, y, p) {
        if n < 0 || e[0] < n {
            n = e[0]
        }
    }
    return n
}
```

$\mathbb{P}^2$'nin sonsuzdaki doğrusu için program gerekmez: @thm:lbd-class-pn teoreminin ispatı gereğince $f/g$'nin oradaki mertebesi $\deg g - \deg f$'dir. Bu bir test verir. $f$ ve $g$ doğrusal polinomların çarpımları ise $\mathbb{F}_p$ üzerindeki $p^2 + p$ doğru boyunca ve sonsuzdaki doğru boyunca mertebelerin toplamı $0$'dır. Başka $f$'ler için, doğrulardan farklı asal bölenler vardır ve doğrular boyunca mertebelerin toplamı $0$ olmak zorunda değildir.

## Bir matristen sınıf grubu

::: proposition prop:lbd-class-open (Üreteçler ve bağıntılar) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
$X$, Noether ve normal bir tamlık şeması ve $U$, $\operatorname{Cl}(U) = 0$ olan boş olmayan bir açık alt küme olsun. $Z_1, \dots, Z_r$, $X \setminus U$'nun koboyutu $1$ olan indirgenemez bileşenleri olsun. O zaman $\operatorname{Cl}(X)$, $\bigoplus_i \mathbb{Z}Z_i$'nin, $f \in \mathcal{O}_X(U)^\times$ olan $\operatorname{div} f$ bölenlerinin alt grubuna göre bölüm grubudur.
:::

::: proof
@prop:lbd-open gereğince $\bigoplus_i \mathbb{Z}Z_i$ grubu $\operatorname{Cl}(X)$ üzerine gönderilir. Onun bir elemanı, fonksiyon cismindeki bir $f$ için $\operatorname{div} f$ ise çekirdektedir. O zaman $f$'nin, $U$ ile kesişen her asal bölen boyunca mertebesi $0$'dır. Demek ki @cor:lbd-codim-one gereğince $f$, $U$ üzerinde tersinirdir. Tersine, $U$ üzerinde tersinir bir $f$ için $\operatorname{div} f$'de yalnızca $Z_i$'ler geçer.
:::

Sonlu sayıda $f_1, \dots, f_m$ tersinir elemanı ve böleni $0$ olan tersinir elemanlar $\mathcal{O}_X(U)^\times$'i üretiyorsa $\operatorname{Cl}(X)$, $\mathbb{Z}^r$'nin $(v_{Z_j}(f_i))$ matrisinin satırlarına göre bölüm grubudur. Tam sayı katsayılı satır ve sütun işlemleriyle yapılan adımlar onu köşegen bir biçime getirir.

::: algorithm alg:lbd-class-group (Esas bölenler modülünde bölenler)
*Girdi:* bir $r$ sayısı ve $\mathbb{Z}^r$'de sonlu sayıda satır. *Çıktı:* $\mathbb{Z}^r$'nin satırlara göre bölüm grubu, $1 < d_1 \mid d_2 \mid \cdots$ olmak üzere $\mathbb{Z}^s \oplus \mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2 \oplus \cdots$ olarak.

1. Mutlak değeri en küçük olan bir $d \neq 0$ elemanını birinci yere taşıyın.
2. Birinci sütunun ve birinci satırın öteki elemanlarını olabildiğince küçük yapmak için birinci satırın ve birinci sütunun katlarını çıkarın. Bunlardan biri $0$ değilse 1. adıma gidin.
3. $d$ daha sonraki bir satırdaki bir elemanı bölmüyorsa bu satırı birinciye ekleyin ve 2. adıma gidin.
4. $|d|$'yi yazın ve birinci satırı ve birinci sütunu çıkarılmış matrisle, matris $0$ ya da boş olana kadar devam edin.
5. $|d| > 1$ sayıları $d_i$'lerdir ve $s$, $r$'den bütün $d$'lerin sayısının çıkarılmasıyla bulunur.
:::

*Neden doğrudur.* Satır işlemleri alt grubu değiştirmez, sütun işlemleri ise $\mathbb{Z}^r$'nin tabanını değiştirir. 1\. ya da 2. adıma her dönüşten sonra en küçük mutlak değer iki tur içinde küçülür. Demek ki algoritma durur. Sonuç Smith normal biçimidir. `pivot` fonksiyonu 1-3. adımları yapar.

```go file=examples/G13/divisors/divisors.go region=classgroup
// ClassGroup returns the quotient of Z^r by the rows as Z^free + Z/d_1 + Z/d_2 + ..., where 1 < d_1 | d_2 | ...
func ClassGroup(r int, rows [][]int) (free int, d []int) {
    free = r
    for t := 0; t < min(r, len(rows)) && pivot(rows, t); t++ {
        free--
        if rows[t][t] > 1 {
            d = append(d, rows[t][t])
        }
    }
    return free, d
}

// pivot looks at the rows and columns from t on. It makes the entry at (t, t) positive, the rest of its row and
// column 0, and all later entries multiples of it. It returns false if there are only zeros.
func pivot(a [][]int, t int) bool {
    for {
        i0, j0 := -1, -1 // the place of the smallest absolute value that is not 0
        for i := t; i < len(a); i++ {
            for j := t; j < len(a[i]); j++ {
                if a[i][j] != 0 && (i0 < 0 || abs(a[i][j]) < abs(a[i0][j0])) {
                    i0, j0 = i, j
                }
            }
        }
        if i0 < 0 {
            return false
        }
        a[t], a[i0] = a[i0], a[t]
        for _, row := range a {
            row[t], row[j0] = row[j0], row[t]
        }
        if clear(a, t) {
            a[t][t] = abs(a[t][t])
            return true
        }
    }
}
```

::: example ex:lbd-cone-n (uv = w^n konileri)
$n \geq 1$ için $X_n = \operatorname{Spec} k[u, v, w]/(uv - w^n)$ olsun. Normal bir tamlık şemasıdır (@exr:lbd-cone-n). $U = D(w)$ üzerinde $v = w^n/u$'dur. Demek ki $U = \operatorname{Spec} k[u, u^{-1}, w, w^{-1}]$, bir tek türlü çarpanlama bölgesinin spektrumudur. Tersinir elemanları, $c \in k^\times$ olan $cu^aw^b$'lerdir. $w = 0$ tümleyeninin $L = V(u, w)$ ve $M = V(v, w)$ olmak üzere iki bileşeni vardır. $L$'nin genel bir noktasının yakınında $v$ fonksiyonu tersinirdir ve $u = w^n/v$'dir. Demek ki
$$ \operatorname{div} u = nL, \qquad \operatorname{div} w = L + M, \qquad \operatorname{div} v = nM . $$ {#eq:lbd-cone-n}
Satırları $(n, 0)$ ve $(1, 1)$ olan matris, $M \sim -L$ ile $L$'nin ürettiği $\operatorname{Cl}(X_n) = \mathbb{Z}/n$'yi verir. $n = 1$ için şema düzlemdir, $n = 2$ için ise yine @prop:lbd-cone önermesini elde ederiz (@fig:lbd-classes, $n = 3$'ü gösterir). Program $n = 1, \dots, 12$ için $\mathbb{Z}/n$'yi, @ex:lbd-projective-cone örneğinin projektif konisi için ise, $L$, $M$, $H$ üreteçleriyle ve $u/z$ ile $w/z$'nin $(2, 0, -1)$ ve $(1, 1, -1)$ satırlarıyla, $\mathbb{Z}$'yi bulur.
:::

::: figure fig:lbd-classes {fig=g13-lbd-classes width=0.8}
$uv = w^3$ konisi üzerindeki $aL + bM$ bölenleri, bir kafesin noktaları olarak. İçi dolu noktalar, $\operatorname{div} u = 3L$ ve $\operatorname{div} w = L + M$ ile üretilen esas bölenlerdir. Gölgeli paralelkenarın alanı $3$'tür. Demek ki üç sınıf vardır ve onları $0$, $L$ ve $2L$ temsil eder.
:::

::: check chk:lbd-computing
1. $\mathbb{P}^1_{\mathbb{F}_2}$'nin $V_+(x_0^2 + x_0x_1 + x_1^2)$ kapalı noktasının derecesini ve biricik sıfırı, $1$ mertebesiyle, bu nokta olan bir fonksiyon bulun.
2. Örnekteki $E$ eğrisi için $y$'nin ve $(x - 1)/x$'in bölenlerini bulun.
3. @prop:lbd-class-open önermesini $X = \mathbb{P}^n_k$ ve $U = D_+(x_0 \cdots x_n)$ için kullanın. Hangi matrisi ve hangi grubu elde edersiniz?
4. @alg:lbd-class-group, $(2, 4)$ ve $(6, 8)$ satırları için ne döndürür?
:::
