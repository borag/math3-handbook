---
title: "Başka cisimler ve hesaplama"
source: content/G7-algebraic-varieties/01-affine-varieties/08-avar-computing.md
source_hash: "1413048f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:avar-dictionary kısmındaki sözlük, cebirsel kapalı bir cisim gerektirir. Bu kısım $\mathbb{R}$ üzerinde ve sonlu bir cisim üzerinde neyin bozulduğunu ve orada neyin hesaplanabileceğini gösterir.

## Gerçek noktalar

$V_{\mathbb{R}}(f)$, bir $f \in \mathbb{R}[x, y]$ polinomunun gerçek sıfırlarının kümesi olsun. @fig:avar-real onu $f = x^2 + y^2 - c$ ve $c$'nin üç değeri için gösterir.

::: figure fig:avar-real {fig=g7-avar-real width=0.95}
$c = 1$, $c = 0$ ve $c = -1$ için $x^2 + y^2 = c$'nin gerçek noktaları: bir çember, tek bir nokta, hiç nokta yok. $\mathbb{C}$ üzerinde bu üç sıfır kümesi sonsuzdur ve $a^2 = c$ olmadıkça $x = a$ doğruları her birini iki noktada keser.
:::

$c = -1$ için $(x^2 + y^2 + 1)$ ideali $\mathbb{R}[x, y]$'de asaldır ve birim ideal değildir, ama sıfır kümesi boştur. $c = 0$ için sıfır kümesi orijindir ve orijinin ideali $(x^2 + y^2)$ değil, $(x, y)$'dir. Demek ki asal idealler artık indirgenemez kapalı kümelere karşılık gelmez. Bir maksimal ideal de bir noktadan gelmek zorunda değildir: $\mathbb{R}[x]$'in $(x^2 + 1)$ idealinin kalan sınıfı cismi $\mathbb{C}$'dir.

Gerçek noktaların bir resmi yanıltabilir de. $f = y^2 - x^2(x - 1)$'in gerçek sıfırları, orijin ve $x \geq 1$ olan bir koldur. Yine de $f$, @exr:avar-square-irreducible gereğince, $\mathbb{C}$ üzerinde bile indirgenemezdir. $\mathbb{C}$ üzerinde düzlemin $(x, y) \mapsto (-x, iy)$ izomorfizması bu eğriyi düğümlü kübiğe taşır ve orijin onun kesişme noktasıdır.

$\mathbb{R}$ üzerinde sonlu sayıda polinomun her sıfır kümesi, tek bir polinomun, yani bunların karelerinin toplamının sıfır kümesidir. Demek ki $V_{\mathbb{R}}(x, y) = V_{\mathbb{R}}(x^2 + y^2)$'dir. @exr:avar-real-one-equation, bu türden bir hünerin hangi cisimler için var olduğunu gösterir.

## Sonlu bir cisim üzerindeki noktalar

$\mathbb{F}_q$ üzerinde $x^q - x$ polinomu cismin her elemanında sıfır olur ve $0$ değildir. Demek ki bir polinom, $\mathbb{F}_q$-noktaları üzerindeki fonksiyonundan fazlasıdır ve $\mathbb{F}_q$ kümesinin ideali $(x^q - x)$'tir. $\mathbb{F}_q^n$'deki bütün noktalar kümeleri sonludur, dolayısıyla hepsi kapalıdır. Topoloji hiçbir bilgi taşımaz.

Geriye saymak kalır. $f_1, \dots, f_r$'nin katsayıları $\mathbb{F}_q$'da olsun ve $\mathbb{F}_q$'nun cebirsel kapanışı üzerinde $X = V(f_1, \dots, f_r)$ olsun. $X$'in, koordinatları $\mathbb{F}_q$'da olan noktaları sonlu $X(\mathbb{F}_q)$ kümesini oluşturur.

::: algorithm alg:avar-points ($\mathbb{F}_p$ üzerinde bir varyetenin noktaları)
Girdi: bir $p$ asal sayısı ve $\mathbb{F}_p$ üzerinde $n$ değişkenli $f_1, \dots, f_r$ polinomları. Çıktı: $X(\mathbb{F}_p)$'nin noktalarının listesi.

1. $a = (0, \dots, 0)$ noktasıyla başlayın.
2. $f_1(a) = \dots = f_r(a) = 0$ ise $a$'yı listeye ekleyin.
3. Basamakların sırasına göre sonraki noktaya geçin: son koordinatı $1$ artırın; değer $p$ olunca onu $0$ yapın ve ondan önceki koordinatı artırın. Birinci koordinat $p$'ye ulaşırsa durun. Aksi hâlde 2. adımı yineleyin.
:::

```go file=examples/G7/affine/affine.go region=points
a := make([]int, n) // the point (0, ..., 0)
for {
    if allZero(fs, a, p) {
        out = append(out, slices.Clone(a))
    }
    i := n - 1
    for i >= 0 && a[i] == p-1 {
        a[i] = 0
        i--
    }
    if i < 0 {
        return out
    }
    a[i]++
}
```

Algoritma $p^n$ noktayı test eder, dolayısıyla yalnızca küçük $p$ ve $n$ içindir. Program şu tabloyu verir.

| Varyete | $p = 3$ | $p = 5$ | $p = 7$ | $p = 11$ | $2$'den farklı bütün $p$ asalları |
|---|---|---|---|---|---|
| $\mathbb{A}^1$ doğrusu | 3 | 5 | 7 | 11 | $p$ |
| $y^2 = x^3$ sivri noktalı eğrisi | 3 | 5 | 7 | 11 | $p$ |
| $y^2 = x^3 + x^2$ düğümlü eğrisi | 2 | 4 | 6 | 10 | $p - 1$ |
| $xy = 1$ hiperbolü | 2 | 4 | 6 | 10 | $p - 1$ |
| $\mathrm{SL}_2$ | 24 | 120 | 336 | 1320 | $p^3 - p$ |

Formüllerin kısa ispatları vardır. Hiperbolün her $x \neq 0$ için yalnız bir noktası vardır. @ex:avar-cusp örneğindeki $t \mapsto (t^2, t^3)$ dönüşümü ve onun, sivri noktada $0$, başka yerlerde $y/x$ olan tersi, $\mathbb{F}_p$ üzerindeki noktaları $\mathbb{F}_p$ üzerindeki noktalara gönderir. Demek ki sivri noktalı eğrinin $p$ noktası vardır. Aynı biçimde @prop:avar-node-points, düğümlü eğrinin noktalarını sayar: $t$'nin $p$ değeri vardır ve bunların ikisi orijini verir. $\mathrm{SL}_2$ için $ad - bc = 1$'in çözümlerini sayarız. $a \neq 0$ ise $b$ ve $c$ serbesttir ve $d = (1 + bc)/a$'dır; bu, $(p - 1)p^2$ matris verir. $a = 0$ ise $bc = -1$'dir ve $d$ serbesttir; bu, $(p - 1)p$ matris verir. Toplam $p^3 - p$'dir.

İzomorfizmanın ve tersinin katsayıları $\mathbb{F}_p$'deyse izomorf varyetelerin nokta sayıları aynıdır. Sivri noktalı eğri, karşıtının yanlış olduğunu gösterir.

## Bir polinom eğrisinin denklemi

$u, v \in k[t]$, en az biri sabit olmayan polinomlar olsun. $t \mapsto (u(t), v(t))$ dönüşümü doğruyu düzleme gönderir. Görüntüsünün denklemi nedir? $u(t) - a$ ve $v(t) - b$ polinomlarının ortak bir kökü olması için $(a, b)$ üzerindeki koşula ihtiyacımız var. A5, @def:splf-resultant tanımındaki resültant bunu test eder.

::: proposition prop:avar-implicit (Kapalı denklem) {lean="none: Mathlib has the resultant of two polynomials, but not that its zero set is the image of a parametrized curve"}
$u, v \in k[t]$ sabit olmasın ve şu alınsın:
$$ R(x, y) = \operatorname{Res}_t(u(t) - x, \, v(t) - y) \in k[x, y] . $$ {#eq:avar-implicit}
O zaman $V(R)$, $\varphi(t) = (u(t), v(t))$ dönüşümünün görüntüsüdür. Demek ki görüntü kapalıdır. $R = cF^e$ olan indirgenemez bir $F$ polinomu, bir $c \neq 0$ sabiti ve bir $e \geq 1$ vardır ve $I(\varphi(\mathbb{A}^1)) = (F)$'dir.
:::

::: proof
$u$ ve $v$ sabit olmadığından, $t$'nin polinomları olarak $u(t) - x$ ve $v(t) - y$'nin baş katsayıları sabittir. Resültant katsayıların bir polinomudur; bu, Sylvester determinantıdır (A5, @sec:splf-symmetric). Demek ki $R(a, b)$ değeri, $u(t) - a$ ile $v(t) - b$'nin resültantıdır. Bu değer ancak ve ancak bu iki polinomun $k$'de ortak bir $t$ kökü varsa, yani bir $t$ için $(a, b) = \varphi(t)$ ise $0$'dır. Demek ki $V(R) = \varphi(\mathbb{A}^1)$'dir.

Bu küme, indirgenemez bir uzayın sürekli bir dönüşüm altındaki görüntüsü olarak indirgenemezdir. $u$ her değeri aldığından sonsuzdur ve yalnızca sonlu sayıda $t$, $u(t) = 0$ eşitliğini sağladığından düzlem değildir. Demek ki $R$ ne $0$'dır ne sabittir. @prop:avar-hypersurface gereğince $V(R)$'nin, $R$'nin farklı indirgenemez çarpanlarının sayısı kadar bileşeni vardır. Demek ki $R = cF^e$'dir ve $V(R)$'nin ideali $(F)$'dir.
:::

$e$ üssü $1$'den büyük olabilir. $\varphi(t) = (t^2, t^4)$ için görüntünün orijin dışındaki her noktası $t$'nin iki değerinden gelir ($2$'den farklı karakteristikte) ve $R = (y - x^2)^2$'dir.

Sylvester determinantı yoluyla bir program $R$'yi kökler olmadan hesaplayabilir.

::: algorithm alg:avar-implicit (Bir polinom eğrisinin denklemi)
Girdi: dereceleri $m$ ve $n$ olan, sabit olmayan $u, v \in \mathbb{Z}[t]$ polinomları. Çıktı: $\mathbb{Z}[x, y]$'deki $R(x, y) = \operatorname{Res}_t(u(t) - x, v(t) - y)$ polinomu.

1. Boyutu $m + n$ olan Sylvester matrisini kurun. $u(t) - x$'in katsayılarından oluşan $n$ satırı ve $v(t) - y$'ninkilerden oluşan $m$ satırı vardır; her satır, kendisinden önceki satıra göre bir yer sağa kaydırılmıştır.
2. Sütunların $S$ kümelerini, $S$'nin her alt kümesi $S$'den önce gelecek biçimde, dolaşın. $s$ sütundan oluşan bir $S$ kümesi için, ilk $s$ satırın ve $S$'deki sütunların $d(S)$ minörünü hesaplayın. $d(\emptyset) = 1$ ile başlayın ve son satıra göre açın.
3. Bütün sütunların $S$ kümesi için $d(S)$'yi döndürün.
:::

```go file=examples/G7/affine/affine.go region=implicit
mat := sylvester(u, v) // the entries are polynomials in x and y
size := len(mat)
minor := make([]Poly, 1<<size) // S is a set of columns, as a bit mask
minor[0] = Poly{{0, 0}: 1}
for S := 1; S < 1<<size; S++ {
    row := mat[bits.OnesCount(uint(S))-1] // the last row of the minor
    d, sign := Poly{}, int64(1)
    for j := size - 1; j >= 0; j-- {
        if S>>j&1 == 1 {
            d.addMul(sign, row[j], minor[S&^(1<<j)])
            sign = -sign
        }
    }
    minor[S] = d
}
return minor[1<<size-1]
```

Hiç bölme yapılmaz, dolayısıyla sonuç, $u$ ile $v$'nin baş katsayılarını bölmeyen her asal sayı modülünde indirgenebilir. Program düğümlü eğri için $y^2 - x^3 - x^2$'yi, sivri noktalı eğri için $y^2 - x^3$'ü döndürür.

::: check chk:avar-computing
1. $\operatorname{Res}_t(t^2 - x, t^3 - y)$'yi A5'in çarpım formülüyle hesaplayın.
2. $\mathbb{F}_3[x]$'te, $\mathbb{F}_3$'ün her noktasında sıfır olan bütün polinomların idealini bulun.
3. $x^2 + y^2$'nin $\mathbb{R}$ üzerindeki ve $\mathbb{C}$ üzerindeki sıfır kümelerini karşılaştırın. Bileşenler nelerdir?
:::
