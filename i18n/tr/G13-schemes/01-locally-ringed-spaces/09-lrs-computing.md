---
title: "Sonlu bir uzay üzerindeki demetler, programla"
source: content/G13-schemes/01-locally-ringed-spaces/09-lrs-computing.md
source_hash: "61d8407a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir matrisler listesi olarak demet

$X$ sonlu bir topolojik uzay olsun. Her $x$ noktasının bir en küçük $U_x$ açık komşuluğu vardır; bu, $x$'i içeren açık kümelerin kesişimidir. $y \in U_x$ ise $U_y \subseteq U_x$'tir. $y \in U_x$ olduğunda, @fig:lrs-finite içindeki gibi, $x$'ten $y$'ye bir ok çizeriz. Bir küme, ondan hiçbir ok çıkmadığında açıktır.

$X$ üzerindeki bir demet, $U_x$ kümeleri üzerindeki değerleriyle verilir (@prop:shv-finite). Bir $p$ asal sayısını sabit tutalım. $\mathbb{F}_p$ üzerindeki vektör uzaylarının, değerleri sonlu boyutlu olan bir $\mathcal{F}$ demeti için veriler şunlardır:

- her $x$ noktası için bir $d_x$ boyutu; burada $V_x = \mathbb{F}_p^{d_x}$, $\mathcal{F}(U_x)$ uzayıdır,
- $y \ne x$ olan her $y \in U_x$ için, $d_y$ satırlı ve $d_x$ sütunlu bir $r_{xy} : V_x \to V_y$ matrisi.

Bunlar, $r_{xx}$ birim dönüşüm olmak üzere, bütün $y \in U_x$ ve $z \in U_y$ için $r_{xz} = r_{yz} \, r_{xy}$ eşitliğini sağlamalıdır. $x$ çevresindeki her açık küme $U_x$'i içerir, dolayısıyla $V_x$ aynı zamanda $x$'teki saptır.

::: figure fig:lrs-finite {fig=g13-lrs-finite width=0.95}
İki sonlu uzay. Her $x$ noktasının yanında, demetin $U_x$ üzerindeki değeri durur. Solda: $R_1$, $R_2$ ve $K$ halkalarıyla @ex:lrs-two-gluings örneğinin yapıştırılmış uzayı. Sağda: dört noktalı bir çember ve burulmuş demet. Her matrisin yalnız bir elemanı vardır ve yalnızca $b$'den $d$'ye giden matrisinki $-1$'dir. İçi boş bir daire bir açık noktadır.
:::

@prop:shv-finite gereğince bir $W$ açık kümesi üzerindeki bir kesit, $s_x \in V_x$ ve bütün $x \in W$ ve $y \in U_x$ için $r_{xy} s_x = s_y$ olan bir $(s_x)_{x \in W}$ ailesidir. Demek ki
$$ \mathcal{F}(W) = \ker \Bigl( \prod_{x \in W} V_x \longrightarrow \prod_{x \in W} \ \prod_{y \in U_x, \, y \ne x} V_y \Bigr) , \qquad (s_x) \longmapsto (r_{xy} s_x - s_y) . $$ {#eq:lrs-kernel}

## Algoritma

::: algorithm alg:lrs-sections (Bir açık küme üzerindeki kesitler)
1. her $x \in W$ noktasına, $s_x$'in her bileşeni için bir sütun olmak üzere, $d_x$ sütunluk bir blok verin
2. her $x \in W$ ve $y \ne x$ olan her $y \in U_x$ için:
3. | $i = 1, \dots, d_y$ için: $x$'in bloğunda $r_{xy}$'nin $i$ numaralı satırı, $y$'nin bloğunun $i$ numaralı sütununda $-1$ olan bir satır ekleyin
4. matrisin $\mathbb{F}_p$ üzerindeki çekirdeğinin bir tabanını satır indirgemeyle döndürün
:::

```go file=examples/G13/sheaves/sheaves.go region=sections
at, n := s.offsets(w)
var rows [][]int
for _, x := range w {
    for _, y := range s.Opens[x] {
        if y == x {
            continue
        }
        for i, r := range s.Res[[2]int{x, y}] {
            row := make([]int, n) // the entry i of r s_x - s_y
            copy(row[at[x]:], r)
            row[at[y]+i] = s.P - 1
            rows = append(rows, row)
        }
    }
}
return kernel(rows, n, s.P)
```

`kernel` fonksiyonu $p$ modülünde [[row-reduction|satır indirgemedir]]. Algoritma doğrudur, çünkü satırlar @eq:lrs-kernel içindeki denklemlerdir. $X$'in $n$ noktası varsa ve bütün $d_x \le d$ ise matrisin en çok $nd$ sütunu ve $n^2 d$ satırı vardır. O zaman satır indirgeme, bir sabit çarpan farkıyla, en çok $n^2 d \cdot (nd)^2 = n^4 d^3$ çarpma gerektirir.

::: algorithm alg:lrs-support (Bir kesitin desteği)
1. boş listeyle başlayın
2. her $x \in W$ için: $s$'nin vektöründe $x$'in bloğunun, $\mathbb{F}_p$'de $0$ olmayan bir bileşeni varsa $x$'i listeye ekleyin
3. listeyi döndürün
:::

```go file=examples/G13/sheaves/sheaves.go region=support
at, _ := s.offsets(w)
var out []int
for _, x := range w {
    germ := v[at[x] : at[x]+s.Dim[x]]
    if slices.ContainsFunc(germ, func(a int) bool { return a%s.P != 0 }) {
        out = append(out, x)
    }
}
return out
```

$x$'in bloğu $s_x$ filizidir, dolayısıyla liste destektir (@def:lrs-support).

## Bileşenleri sayma

::: example ex:lrs-finite-constant (Sonlu bir uzay üzerinde sabit demet)
$\mathcal{F} = \underline{\mathbb{F}_p}$ olsun. Bütün $V_x$'ler $\mathbb{F}_p$, bütün matrisler $(1)$'dir. Demek ki $W$ üzerindeki bir kesitte, $x$'ten $y$'ye bir ok olduğunda $s_x = s_y$'dir. $C_1, \dots, C_c$, $W$'nin, herhangi bir yöndeki okların zincirleriyle birbirine bağlanan noktalarının sınıfları olsun. Bir kesit her sınıf için bir sayıdır, dolayısıyla $\mathcal{F}(W)$'nin boyutu $c$'dir.

Sınıflar $W$'nin bağlantılı bileşenleridir. Gerçekten, bir sınıftan hiçbir ok çıkmaz, dolayısıyla her sınıf açıktır ve öteki sınıfların tümleyeni olarak kapalıdır. Bir sınıf, ayrık $A$ ve $B$ açık kümelerinin birleşimi ise hiçbir ok $A$ ile $B$'yi birleştirmez ve bu yüzden bunlardan biri boştur.

Program bunun yerine çekirdeğin boyutunu bulur. Testleri bunu $60$ rastgele uzayın bütün açık kümeleri için $c$ ile karşılaştırır ve iki sayım uyuşur.
:::

## Dört noktalı bir çember

$X = \{a, b, c, d\}$, @fig:lrs-finite içinde sağdaki gibi, $U_a = \{a, c, d\}$, $U_b = \{b, c, d\}$, $U_c = \{c\}$ ve $U_d = \{d\}$ ile verilsin. Bu uzay @fig:lrs-twisted içindeki çemberi taklit eder. Çemberin iki noktasını $a$ ve $b$'ye, aralarındaki iki açık yayı $c$ ve $d$'ye gönderin. Bu dönüşüm süreklidir: $U_a$ ve $U_b$'nin ters görüntüleri bir noktası çıkarılmış çember, $\{c, d\}$'ninki ise, @ex:lrs-twisted örneğindeki $P$ ve $Q$ gibi, iki yayın birleşimidir.

::: example ex:lrs-finite-circle (İki demet, elle ve programla)
Bütün saplar $\mathbb{F}_p$'dir. $b$'den $d$'ye giden matris $(q)$, öteki üçü $(1)$'dir. Art arda gelen iki ok yoktur, dolayısıyla matrisler üzerinde bir koşul yoktur. $q = 1$ için sabit demet, $q = -1$ için burulmuş demet vardır.

*Elle.* Bir global kesit, $s_c = s_a$, $s_d = s_a$, $s_c = s_b$ ve $s_d = q s_b$ olan bir ailedir. Demek ki $s_a = s_b$ ve $(q - 1) s_b = 0$'dır. $\mathbb{F}_p$'de $q \ne 1$ ise biricik kesit $0$'dır.

*Programla.* $a, b, c, d$ sırasıyla, $W = X$ için matrisin satırları şunlardır:
$$ \begin{pmatrix} 1 & 0 & -1 & 0 \\ 1 & 0 & 0 & -1 \\ 0 & 1 & -1 & 0 \\ 0 & q & 0 & -1 \end{pmatrix} . $$
Determinantı, bir işaret farkıyla, $1 - q$'dur. Program yedi açık küme için şu boyutları bulur:

| $W$ | $\varnothing$ | $\{c\}$ | $\{d\}$ | $\{c, d\}$ | $U_a$ | $U_b$ | $X$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $q = 1$, her $p$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $1$ |
| $q = -1$, $p = 3$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $0$ |
| $q = -1$, $p = 2$ | $0$ | $1$ | $1$ | $2$ | $1$ | $1$ | $1$ |

$\mathbb{F}_2$'de $-1 = 1$'dir, dolayısıyla $p = 2$ için burulmuş demet sabit demettir. 2'den farklı $p$ asalları için boyutlar yalnızca $X$ üzerinde farklıdır.
:::

::: check chk:lrs-computing
1. @ex:lrs-finite-circle örneğinde $W = U_a$ ve $W = \{c, d\}$ için matrislerin boyutları nelerdir?
2. Algoritma $r_{xz} = r_{yz} \, r_{xy}$ koşulunu hiç kullanmaz. Üç noktalı bir uzay üzerinde onu bozan matrisler verin ve neyin yanlış gittiğini söyleyin.
3. $X = \{s, \eta\}$, @ex:lrs-two-point uzayı olsun. $\mathbb{F}_3$ üzerindeki vektör uzaylarının bir demetini ve desteği $\{s\}$ olan bir global kesitini verin. Bir demetin, desteği $\{\eta\}$ olan bir global kesiti var mıdır?
:::
