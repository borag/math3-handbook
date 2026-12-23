---
title: "Tasarımlar"
source: content/D5-coding-theory/11-assmus-mattson/02-asm-designs.md
source_hash: "5a25b62c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:asm-design (Tasarım)
$0 \le t \le k \le v$ ve $\lambda \ge 1$ tam sayılar, $X$ de elemanlarına nokta denen $v$ elemanlı bir küme olsun. $X$'in $k$ elemanlı alt kümelerinden oluşan ve elemanlarına blok denen bir küme, $X$'in $t$ elemanlı her alt kümesi tam olarak $\lambda$ blokta bulunduğunda bir $t$-$(v, k, \lambda)$ tasarımıdır. Ona **t-tasarımı** (t-design) da deriz.
:::

::: lean def:asm-design
:::

Bloklar bir küme oluşturur, dolayısıyla hiçbir blok yinelenmez. $b$ harfi blokların sayısını gösterir. Bir kod için $X$, $n$ konumun kümesidir.

::: definition def:asm-steiner (Steiner sistemi)
Bir $t$-$(v, k, 1)$ tasarımına $S(t, k, v)$ **Steiner sistemi** (Steiner system) denir.
:::

::: lean def:asm-steiner
:::

::: example ex:asm-first (İlk tasarımlar)
1. @prop:asm-fano gereğince yedi doğru bir $2$-$(7, 3, 1)$ tasarımı, yani bir $S(2, 3, 7)$ Steiner sistemi oluşturur.
2. $X$'in $k$ elemanlı bütün alt kümeleri, her $t \le k$ için, $\lambda = \binom{v-t}{k-t}$ ile bir $t$-$(v, k, \lambda)$ tasarımı oluşturur.
3. Doğrular bir 3-tasarımı değildir: 123 kümesi tek bir doğrudadır, 124 kümesi ise hiçbir doğruda değildir.
:::

## Daha küçük kümeler

::: theorem thm:asm-lambda-s (Daha küçük bir kümeden geçen bloklar)
Bir $t$-$(v, k, \lambda)$ tasarımı verilsin ve $0 \le s \le t$ olsun. Noktaların $s$ elemanlı her alt kümesi tam olarak
$$ \lambda_s = \lambda \binom{v - s}{t - s} \Big/ \binom{k - s}{t - s} $$ {#eq:asm-lambda-s}
blokta bulunur. Demek ki tasarım aynı zamanda bir $s$-$(v, k, \lambda_s)$ tasarımıdır.
:::

::: proof
$S$, $m$ blokta bulunan $s$ noktalı bir küme olsun. $S \subseteq T \subseteq B$ olan, $t$ elemanlı bir $T$ alt kümesi ile bir $B$ bloğundan oluşan $(T, B)$ ikililerini iki yoldan sayarız (@thm:double-counting). $S$'yi içeren $\binom{v-s}{t-s}$ tane $T$ kümesi vardır ve her biri $\lambda$ blokta bulunur. $S$'den geçen $m$ bloğun her biri, $S \subseteq T$ olan $\binom{k-s}{t-s}$ tane $T$ kümesi içerir. Demek ki
$$ m \binom{k - s}{t - s} = \lambda \binom{v - s}{t - s} . $$ {#eq:asm-double}
$s \le t \le k$ olduğu için soldaki binom katsayısı 0 değildir. Demek ki her $S$ için $m = \lambda_s$'dir.
:::

::: lean thm:asm-lambda-s
:::

Özel olarak $b = \lambda_0$'dır ve her nokta $\lambda_1 = bk/v$ blokta bulunur. İspat, blokların farklı olduğunu kullanmaz. Demek ki teorem, $k$ elemanlı alt kümelerin yinelenen üyeleri olan bir listesi için ve $\lambda = 0$ için de geçerlidir. Buna Kısım 11.4'te ihtiyacımız var.

::: example ex:asm-octad-numbers (S(5, 8, 24)'ün sayıları)
Bir $S(5, 8, 24)$ Steiner sisteminin var olduğunu varsayın. O zaman $\lambda_s = \binom{24-s}{5-s} / \binom{8-s}{5-s}$'dir. $s = 0$ için bu $42\,504/56 = 759$'dur. @fig:asm-lambda altı sayının hepsini gösterir.
:::

::: figure fig:asm-lambda {fig=d5-asm-lambda width=1}
Bir $S(5, 8, 24)$'ün, verilen $s$ noktayı, yani dolu daireleri içeren bloklarının $\lambda_s$ sayısı. Bir sayıdan sonrakine çarpan $(8 - s)/(24 - s)$'dir.
:::

::: proposition prop:asm-divisibility (Bölünebilme koşulları)
Bir $t$-$(v, k, \lambda)$ tasarımı varsa, $0 \le s \le t$ için $\binom{k-s}{t-s}$, $\lambda \binom{v-s}{t-s}$'yi böler.
:::

::: proof
@thm:asm-lambda-s gereğince bölme işleminin sonucu $\lambda_s$'dir; bu blokları sayar, dolayısıyla bir tam sayıdır.
:::

::: lean prop:asm-divisibility
:::

$v \ge 3$ olan bir $S(2, 3, v)$ için $\lambda_1 = (v - 1)/2$ ve $b = v(v - 1)/6$ sayıları tam sayı olmalıdır. Demek ki $v$ tek sayıdır. $v$'nin 6 ile bölümünden kalan 5 olsaydı 3, $v(v - 1)$'i bölmezdi. Demek ki $v$'nin kalanı 1 ya da 3'tür. T. P. Kirkman bu koşulların aynı zamanda yeterli olduğunu 1847'de ispatladı [@havlicek2001]. Genel olarak, Kısım 11.7'nin gösterdiği gibi, yeterli değildirler.

## Noktaları içermeyen bloklar

::: proposition prop:asm-avoid (Belirlenmiş noktaları olan bloklar)
Bir $t$-$(v, k, \lambda)$ tasarımı verilsin. $I$ ve $J$, $i + j \le t$ olmak üzere, $i$ ve $j$ noktalı ayrık kümeler olsun. $I$'yı içeren ve $J$'nin hiçbir noktasını içermeyen blokların sayısı şudur:
$$ \sum_{m=0}^{j} (-1)^m \binom{j}{m} \lambda_{i+m} . $$ {#eq:asm-avoid}
$v - k \ge t$ ise blokların tümleyenleri, blok büyüklüğü $v - k$ olan bir $t$-tasarımı oluşturur.
:::

::: proof
$m$ elemanlı bir $A \subseteq J$ alt kümesi için $\lambda_{i+m}$ blok $I \cup A$'yı içerir. Demek ki $J$'nin noktaları üzerinden içerme ve dışlama (@thm:inclusion-exclusion) yukarıdaki formülü verir.

Şimdi $i = 0$ ve $j = t$ alın. Bir $B$ bloğunun tümleyeni, ancak ve ancak $B$'de $J$'nin hiçbir noktası yoksa $J$'yi içerir. Demek ki $t$ elemanlı her alt küme aynı $\lambda'$ sayısında tümleyende bulunur. Bir tümleyenin en az $t$ noktası vardır, dolayısıyla $t$ elemanlı en az bir alt küme içerir ve $\lambda' \ge 1$'dir.
:::

::: lean prop:asm-avoid
:::

Yedi doğru için $\lambda' = 7 - 2 \cdot 3 + 1 = 2$'dir. Bu, ağırlığı 4 olan kelimeleri açıklar: bir $2$-$(7, 4, 2)$ tasarımı oluştururlar. @thm:asm-lambda-s, $k$ elemanlı alt kümelerin yinelenen üyeleri olan listeleri için geçerli olduğundan, formül de böyle listeler için geçerlidir.

## En az nokta sayısı kadar blok

Noktaları $x_1, \dots, x_v$, blokları $B_1, \dots, B_b$ diye numaralayın. Tasarımın geliş matrisi, $x_i \in B_j$ ise $M_{ij} = 1$, değilse $M_{ij} = 0$ olan $v \times b$'lik $M$ matrisidir. $M M^{\mathsf T}$'nin iki noktaya karşılık gelen elemanı, ikisini de içeren blokları sayar (@fig:asm-incidence).

::: figure fig:asm-incidence {fig=d5-asm-incidence width=0.95}
Yedi doğrunun, 1 olan elemanları siyah hücrelerle gösterilen $M$ geliş matrisi ve $M M^{\mathsf T}$ çarpımı. Her nokta 3 doğrudadır ve herhangi iki nokta bir tek doğrudadır.
:::

::: theorem thm:asm-fisher (Fisher eşitsizliği)
$2 \le k < v$ olan bir $2$-$(v, k, \lambda)$ tasarımının en az $v$ bloğu vardır.
:::

::: proof
@thm:asm-lambda-s gereğince her nokta $\lambda_1 = \lambda (v - 1)/(k - 1)$ blokta bulunur ve $k < v$ olduğu için $\lambda_1 > \lambda$'dır. $M M^{\mathsf T}$'nin köşegen elemanları $\lambda_1$, ötekiler $\lambda$'dır. $x \in \mathbb{R}^v$, $M^{\mathsf T} x = 0$ olan bir vektör olsun. O zaman
$$ 0 = x^{\mathsf T} M M^{\mathsf T} x = (\lambda_1 - \lambda) \sum_i x_i^2 + \lambda \Bigl( \sum_i x_i \Bigr)^2 . $$ {#eq:asm-fisher}
İki terim de en az 0'dır ve $\lambda_1 - \lambda > 0$'dır, dolayısıyla $x = 0$. Demek ki $\mathbb{R}^v$'den $\mathbb{R}^b$'ye giden $x \mapsto M^{\mathsf T} x$ doğrusal dönüşümünün sıfır uzayı $\{0\}$'dır. @thm:rank-nullity-maps gereğince rankı $v$'dir ve rank en çok $b$'dir.
:::

::: lean thm:asm-fisher
:::

Buna **Fisher eşitsizliği** (Fisher's inequality) denir [@fisher1940]. $k = v$ için bozulur, çünkü bütün noktaları içeren bir tek blok bir tasarımdır. Yedi doğru için $b = v$'dir, dolayısıyla sınır keskindir.

::: algorithm alg:asm-check-design (Tasarım testi)
1. girdi: $\{1, \dots, v\}$'nin $k$ elemanlı alt kümelerinden oluşan bir küme ve $t \le k$
2. $t$ elemanlı her $T$ alt kümesi için: $T$'yi içeren blokları sayın
3. bütün sayımlar aynı $\lambda \ge 1$ sayısıysa $\lambda$'yı verin; değilse blokların bir $t$-tasarımı oluşturmadığını bildirin
:::

::: lean alg:asm-check-design
:::

```go file=examples/D5/designs/designs.go region=lambda
lambda = -1
for s := range linear.WordsOfWeight(v, t) { // all t-subsets s
    count := 0
    for _, b := range blocks {
        if s&^b == 0 { // s lies in b
            count++
        }
    }
    if lambda >= 0 && count != lambda {
        return 0, false
    }
    lambda = count
}
return lambda, lambda > 0
```

Test $b \binom{v}{t}$ karşılaştırma yapar. $S(5, 8, 24)$ için bu $759 \cdot 42\,504$, yani yaklaşık 32 milyondur.

::: check chk:asm-designs
1. Bir $S(2, 3, 9)$'un kaç bloğu vardır ve bunların kaçı verilen bir noktayı içerir?
2. Bir $2$-$(16, 6, 1)$ tasarımı için $\lambda_1 = 3$ ve $b = 8$ olurdu. Böyle bir tasarım var mıdır? Kullandığınız teoremin varsayımını kontrol edin.
3. Bir $S(5, 8, 24)$'te kaç blok verilen bir noktayı içerir ve verilen başka bir noktayı içermez?
:::
