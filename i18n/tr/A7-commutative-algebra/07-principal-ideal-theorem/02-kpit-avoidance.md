---
title: "Asaldan kaçınma ve yükseklik"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/02-kpit-avoidance.md
source_hash: "bab0c632"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Halkalar $1$ elemanı olan değişmeli halkalardır. Bu bölümün ispatları çoğu kez bir idealin, sonlu sayıda asalın dışında bulunan bir elemanına ihtiyaç duyar. Böyle bir elemanın ne zaman var olduğunu söyleyen lemmaya **asaldan kaçınma lemması** (prime avoidance lemma) denir.

::: proposition prop:kpit-avoidance (Asaldan kaçınma)
$\mathfrak{p}_1, \dots, \mathfrak{p}_n$, bir $A$ halkasının asal idealleri ve $I$, $I \subseteq \mathfrak{p}_1 \cup \dots \cup \mathfrak{p}_n$ olan bir ideal olsun. O zaman bir $i$ için $I \subseteq \mathfrak{p}_i$ olur. Denk olarak, her $i$ için $I \not\subseteq \mathfrak{p}_i$ ise bir $a \in I$, $\mathfrak{p}_i$'lerin hiçbirinin içinde değildir.
:::

::: proof
İkinci biçimi $n$ üzerinden tümevarımla ispatlarız. $n = 1$ için ispatlanacak bir şey yoktur. $n \ge 2$ olsun ve her $i$ için $I \not\subseteq \mathfrak{p}_i$ olduğunu varsayalım. $\mathfrak{p}_i$'den farklı $n - 1$ asala uygulanan tümevarım gereğince, $j \neq i$ olan hiçbir $\mathfrak{p}_j$'nin içinde olmayan bir $a_i \in I$ vardır. Bir $a_i$, $\mathfrak{p}_i$'nin de dışındaysa ispat biter. Aksi hâlde her $i$ için $a_i \in \mathfrak{p}_i$ olur. Şunu yazalım:
$$ a = a_1 + a_2 a_3 \cdots a_n \in I . $$
$a_2 \cdots a_n$ çarpımı $\mathfrak{p}_1$ asalının dışındadır, çünkü hiçbir çarpan onun içinde değildir, oysa $a_1 \in \mathfrak{p}_1$'dir. Demek ki $a \notin \mathfrak{p}_1$ olur. $j \ge 2$ için çarpım $\mathfrak{p}_j$ içindedir, $a_1$ ise değildir, dolayısıyla $a \notin \mathfrak{p}_j$ olur.
:::

::: lean prop:kpit-avoidance
:::

İspat, $\mathfrak{p}_i$'lerin asal olduğunu kullanır. Asal olmayan idealler için önerme geçerli değildir (@exr:kpit-avoidance-fails). @fig:kpit-avoidance iki durumu gösterir.

::: figure fig:kpit-avoidance {fig=a7-kpit-avoidance width=0.75}
Asaldan kaçınma. Üç asalın birleşiminin içinde olan bir $I$ ideali bunlardan birinin içindedir. (a)'da $I$ üçünün hiçbirinin içinde değildir, dolayısıyla birleşimlerinin içinde de değildir: $I$'nın bir $a$ elemanı hepsinden kaçınır. (b)'de $I$, $\mathfrak{p}_2$'nin içindedir.
:::

## Bir idealin yüksekliği

Bölüm 1, bir asalın yüksekliğini, onda biten asal zincirlerinin uzunluklarının supremumu olarak tanımladı (@def:prsp-height, @fig:kpit-height). Bunu bütün ideallere genişletiyoruz.

::: figure fig:kpit-height {fig=a7-kpit-height width=0.6}
Bir $\mathfrak{p}$ asalının yüksekliği. $\mathfrak{p}$'de biten bir $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \mathfrak{p}_2 = \mathfrak{p}$ zincirinin uzunluğu, adım sayısı olan $2$'dir. Soldaki $\mathfrak{p}_0' \subsetneq \mathfrak{p}$ zincirinin uzunluğu $1$'dir. Yükseklik, böyle uzunlukların en büyüğüdür.
:::

::: definition def:kpit-ideal-height (Bir idealin yüksekliği)
$I$, bir $A$ halkasının bir ideali olsun. $I$ için **idealin yüksekliği** (height of an ideal) şudur:
$$ \operatorname{ht}(I) = \inf \{ \operatorname{ht}(\mathfrak{p}) : \mathfrak{p} \text{ asal}, \ I \subseteq \mathfrak{p} \} , $$
bu, bir $0, 1, 2, \dots$ sayısı ya da $\infty$'dur. $I = A$ için küme boştur ve $\operatorname{ht}(A) = \infty$ olur.
:::

::: lean def:kpit-ideal-height
:::

$\mathfrak{p} \subseteq \mathfrak{q}$ asallar ise, $\mathfrak{p} \neq \mathfrak{q}$ iken $\mathfrak{p}$'de biten bir zincir $\mathfrak{q}$ ile uzatılabilir, dolayısıyla $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{q})$ olur. O hâlde bir $I$ asalı için tanım, @def:prsp-height tanımındaki yüksekliği verir. @prop:prsp-minimal-exist gereğince $I$'yı içeren her asal, $I$ üzerinde minimal olan bir asal içerir. Demek ki infimum, $I$'nın minimal asalları üzerinden alınabilir. Bir has ideal için infimum bir minimumdur, çünkü $0, 1, \dots, \infty$ değerlerinden oluşan boş olmayan bir kümenin en küçük elemanı vardır. Bir Noether halkasında $I$ üzerinde sonlu sayıda minimal asal vardır (@thm:prsp-components ve ondan sonraki açıklamalar).

::: example ex:kpit-two-components (İki bileşen)
Bir $k$ cismi üzerinde $P = k[x, y, z]$ içinde $I = (xy, xz)$ ideali $(x) \cap (y, z)$'ye eşittir. @cor:nlst-polynomial-dimension ve @prop:nlst-catenary gereğince minimal asalları, yüksekliği $1$ olan $(x)$ ve yüksekliği $2$ olan $(y, z)$'dir. Demek ki $\operatorname{ht}(I) = 1$ olur. Sıfır kümesi bir düzlem ile bir doğrudur ve yükseklik büyük olan bileşeni görür.
:::

$k[x_1, \dots, x_n]$'nin tek terimli idealleri için minimal asallar doğrudan okunabilir. Bir tek terimliyi içeren bir asal, onun değişkenlerinden birini içerir. Demek ki bir $\mathfrak{p} \supseteq I$ asalı, $T$, $\mathfrak{p}$ içindeki değişkenlerin kümesi olmak üzere $(T)$ asalını içerir ve $T$ her üreteçle kesişir. O hâlde $I$'nın minimal asalları, böyle en küçük $T$ kümeleri için $(T)$ idealleridir. $(T)$ ideali asaldır ve bölüm halkası $n - |T|$ değişkenli bir polinom halkasıdır. Demek ki @eq:nlst-height-dim gereğince $\operatorname{ht}((T)) = n - (n - |T|) = |T|$ olur.

::: algorithm alg:kpit-monomial-height (Tek terimli bir idealin minimal asalları)
Girdi: $k[x_1, \dots, x_n]$'nin $m_1, \dots, m_r$ tek terimlileri. Çıktı: $I = (m_1, \dots, m_r)$'nin minimal asalları ve $\operatorname{ht}(I)$.

1. Değişkenlerin $T$ kümelerini büyüklük sırasıyla dolaşın. $T$, her $m_j$'nin bir değişkenini içeriyorsa ve tutulan hiçbir küme $T$'nin içinde değilse $T$'yi tutun.
2. Tutulan kümeler için $(T)$ asallarını, $\operatorname{ht}(I)$ olarak da tutulan kümelerin büyüklüklerinin en küçüğünü çıktı olarak verin.

Bir $m_j = 1$ ise $I$ halkanın tamamıdır, hiçbir küme tutulmaz ve yükseklik $\infty$'dur. Algoritma $2^n$ kümenin hepsini dener, dolayısıyla yalnızca değişkenlerin küçük bir $n$ sayısı için uygundur.
:::

```go file=examples/A7/height/height.go region=monomial-height
supp := make([]uint, len(gens)) // the variables of each generator, as a bit mask
for g, e := range gens {
    for i, a := range e {
        if a > 0 {
            supp[g] |= 1 << i
        }
    }
}
masks := make([]uint, 0, 1<<n)
for s := uint(0); s < 1<<n; s++ {
    masks = append(masks, s)
}
sort.SliceStable(masks, func(i, j int) bool { return bits.OnesCount(masks[i]) < bits.OnesCount(masks[j]) })
var found []uint
for _, s := range masks { // the sets of variables by size
    covers := true
    for _, g := range supp {
        if g&s == 0 { // the prime of s does not contain this generator
            covers = false
            break
        }
    }
    minimal := true
    for _, t := range found {
        if t&s == t { // a smaller prime lies inside
            minimal = false
            break
        }
    }
    if covers && minimal {
        found = append(found, s)
    }
}
```

`examples/A7/height/height_test.go` içindeki testler, @ex:kpit-two-components örneğinin $(x)$ ve $(y, z)$ minimal asallarını ve $(xy, yz, xz)$ için $2$ yüksekliğini bulur.

## Yükseklik ve boyut

@prop:prsp-height-dim eşitsizliği her ideal için geçerlidir.

::: proposition prop:kpit-height-dim (Yükseklik ve boyut)
Bir $A$ halkasının her $I$ has ideali için
$$ \operatorname{ht}(I) + \dim A/I \le \dim A . $$ {#eq:kpit-height-dim}
:::

::: proof
$A/I$'nın bir $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_s$ asallar zinciri, $A$'nın $I$'yı içeren asallarının bir $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_s$ zincirinden gelir. O zaman $\dim A/\mathfrak{p}_0 \ge s$ ve $\operatorname{ht}(I) \le \operatorname{ht}(\mathfrak{p}_0)$ olur. @prop:prsp-height-dim gereğince $\operatorname{ht}(I) + s \le \operatorname{ht}(\mathfrak{p}_0) + \dim A/\mathfrak{p}_0 \le \dim A$ olur. Bütün zincirler üzerinden supremum alın.
:::

::: lean prop:kpit-height-dim
:::

Bir cisim üzerindeki bir $A$ afin bölgesinde eşitlik geçerlidir. Gerçekten de @eq:nlst-height-dim, her asal için $\operatorname{ht}(\mathfrak{p}) = \dim A - \dim A/\mathfrak{p}$ verir. $A/I$'nın her asallar zinciri, $I$'nın bir $\mathfrak{p}$ minimal asalını içeren bir asalla başlar. Demek ki bu $\mathfrak{p}$'ler üzerinden $\dim A/I$, en büyük $\dim A/\mathfrak{p}$, $\operatorname{ht}(I)$ ise en küçük $\operatorname{ht}(\mathfrak{p})$'dir. Başka halkalarda eşitsizlik kesin olabilir. $A = k[x, y, z]/(xy, xz)$ içinde $\mathfrak{m} = (x - 1, y, z)$ maksimal ideali, @ex:kpit-two-components örneğindeki doğrunun üzerindedir, düzlemin üzerinde değildir. Demek ki $\operatorname{ht}(\mathfrak{m}) = 1$ ve $\dim A/\mathfrak{m} = 0$'dır, oysa $\dim A = 2$'dir.

::: check chk:kpit-avoidance
1. $k[x, y]$ içinde $(x, y)$'nin, $(x)$, $(y)$ ve $(x + y)$ asallarının hiçbirinin içinde olmayan bir elemanını bulun.
2. $k[x, y]$'nin $(x^2, xy)$ idealinin yüksekliğini bulun.
:::
