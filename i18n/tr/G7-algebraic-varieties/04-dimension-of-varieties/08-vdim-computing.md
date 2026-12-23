---
title: "Tam kesişimler ve sayma"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/08-vdim-computing.md
source_hash: "63f5aeb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Denklemlerin sayısı

$\mathbb{P}^n$ içinde boyutu $r$ olan bir varyete en az $n - r$ denklem gerektirir (@cor:vdim-many-equations). Bu sayı ne zaman yeter? İki yanıt vardır, çünkü bir varyete ile ideali farklı şeylerdir.

::: definition def:vdim-complete-intersection (Tam kesişim)
$X \subseteq \mathbb{P}^n$, boyutu $r$ olan, boş olmayan bir projektif varyete olsun.

1. $I(X)$ ideali $n - r$ formla üretiliyorsa $X$'e **tam kesişim** (complete intersection) denir.
2. Bazı $F_1, \dots, F_{n - r}$ formları için $X = V(F_1, \dots, F_{n - r})$ ise $X$ bir *küme olarak tam kesişimdir*.
:::

::: lean def:vdim-complete-intersection
:::

Birinci özellik ikincisini gerektirir. Küme olarak tam kesişimin saf boyutu, @cor:vdim-many-equations gereğince, $r$'dir. Burulmuş kübik ikisinin farklı olduğunu gösterir (@fig:vdim-twisted).

::: figure fig:vdim-twisted {fig=g7-vdim-twisted width=0.62}
$x = 1$ haritasında $xz = y^2$ kuadrik konisi ve $xw^2 - 2yzw + z^3 = 0$ kübik yüzeyi. Kübik yüzey koniye burulmuş kübik boyunca değer ve başka ortak noktaları yoktur. Her yüzeyin eğri boyunca bir şeridini görürsünüz.
:::

::: proposition prop:vdim-twisted-cubic (Burulmuş kübik için iki denklem) {lean="none: the zero set of the two equations is a computation with points of P^3, and that the twisted cubic is not a complete intersection needs the minimal number of generators of its ideal, which Mathlib does not give"}
$C = \{ [s^3 : s^2t : st^2 : t^3] \} \subseteq \mathbb{P}^3$, karakteristiği ne olursa olsun bir $k$ cismi üzerinde, burulmuş kübik olsun.

1. $C = V(xz - y^2, \ xw^2 - 2yzw + z^3)$. Demek ki $C$ küme olarak tam kesişimdir.
2. $C$ bir tam kesişim değildir.
:::

::: proof
1. $(x, y, z, w) = (s^3, s^2t, st^2, t^3)$ ile iki polinom da $0$'dır: ikincisi $s^3t^6(1 - 2 + 1)$'dir. Şimdi $p = [x : y : z : w]$ ikisinin de sıfır olduğu bir nokta olsun. $x = 0$ ise $y^2 = 0$, dolayısıyla $y = 0$, sonra da $z^3 = 0$ olur. Demek ki $p = [0 : 0 : 0 : 1]$'dir ve bu nokta $s = 0$ ile $C$ üzerindedir. $x \ne 0$ ise $x = 1$ alabiliriz. O zaman $z = y^2$'dir ve ikinci polinom $w^2 - 2y^3w + y^6 = (w - y^3)^2$ olur. Demek ki $w = y^3$ ve $p = [1 : y : y^2 : y^3] \in C$ olur.
2. $I(C)$ ideali, @eq:vdim-three-quadrics içindeki üç kuadrikle, $xz - y^2$, $xw - yz$ ve $yw - z^2$ ile üretilir (@prop:pvar-twisted-cubic). İki elemanla üretilemez (A7, @prop:kpit-twisted-cubic).
:::

Farkın nedeni ispattaki karedir. Kübik yüzey $xz = y^2$ konisine, $C$'nin $[1 : 0 : 0 : 0]$ ve $[0 : 0 : 0 : 1]$ dışındaki her noktasında teğettir. Bunların birincisinde kübik tekildir, ikincisi ise koninin tepe noktasıdır. Demek ki kübik $C$'yi iki kez keser. Hiçbir kuadrik ikilisi yetmez (@exr:vdim-two-quadrics). 2021'de $\mathbb{P}^3$ içindeki indirgenemez her eğrinin küme olarak tam kesişim olup olmadığı bilinmiyordu [@hartshornepolini2021]. Karakteristik $0$'da yanıt, $[s^4 : s^3t : st^3 : t^4]$ noktalarının eğrisi için bile açıktı [@hartshornepolini2021].

## Tek terimli kümeleri

Bütün denklemler tek terimli ise boyut, sonlu sayıda durum üzerinde bir aramadır. Bir tek terimli kümesi, $S$'deki değişkenlerin serbest ve ötekilerin $0$ olduğu koordinat alt uzayı üzerinde, ancak ve ancak hiçbir tek terimlinin bütün değişkenleri $S$ içinde değilse sıfır olur. @sec:vdim-opening kısmındaki ilk örneklerin gösterdiği gibi, sıfır kümesi bu alt uzayların birleşimidir.

::: algorithm alg:vdim-monomial (Tek terimlilerin sıfır kümesinin boyutu)
*Girdi:* $x_1, \dots, x_n$ değişkenli $f_1, \dots, f_m$ tek terimlileri. *Çıktı:* $\dim V(f_1, \dots, f_m) \subseteq \mathbb{A}^n$; boş küme için $-1$.

1. Değişkenler kümesinin bütün $S$ alt kümelerini dolaşın.
2. Her $f_i$, $S$ içinde olmayan bir değişken içeriyorsa $S$'ye iyi deyin.
3. İyi bir $S$'nin en büyük eleman sayısını, iyi bir $S$ yoksa $-1$'i döndürün.
:::

Bir değişken kümesi, bir tam sayının bitleri olarak saklanır. `mons` sayıları tek terimlilerin değişkenlerini tutar.

```go file=examples/G7/dimension/dimension.go region=monomial
best := -1
for s := uint(0); s < 1<<n; s++ { // s is the set of the variables that are free
    ok := true
    for _, m := range mons {
        if m&^s == 0 { // all variables of m are free, so m is not 0 on the subspace
            ok = false
        }
    }
    if ok {
        best = max(best, bits.OnesCount(s))
    }
}
return best
```

## Noktaları saymak

$q$ elemanlı sonlu bir $\mathbb{F}_q$ cismi üzerinde sayabiliriz. $\mathbb{A}^r$ uzayının, koordinatları $\mathbb{F}_q$ içinde olan $q^r$ noktası vardır. Demek ki boyutu $r$ olan bir varyetenin yaklaşık $q^r$ noktası olmalıdır. Bunu determinant varyeteleriyle test edelim.

::: example ex:vdim-rank-count (Rankı küçük matrisleri saymak)
$\mathbb{F}_q$ üzerinde bir $m \times s$ matris ile bir $s \times n$ matristen oluşan ve ikisinin de rankı $s$ olan $(B, C)$ ikililerini sayın. $B$'nin sütunları birbiri ardına, her biri kendinden öncekilerin gerdiği uzayın dışında seçilir. Demek ki $\prod_{i < s} (q^m - q^i)$ tane $B$ matrisi ve aynı biçimde $\prod_{i < s}(q^n - q^i)$ tane $C$ matrisi vardır. $\mathbb{F}_q$ üzerindeki @eq:vdim-rank-fibre birebir eşlemesi gereğince, rankı $s$ olan her matris tam olarak $\lvert \mathrm{GL}_s(\mathbb{F}_q) \rvert$ ikiliden gelir. Demek ki rankı en çok $r$ olan $m \times n$ matrislerin sayısı şudur:
$$ \sum_{s = 0}^{r} \ \prod_{i = 0}^{s - 1} \frac{(q^m - q^i)(q^n - q^i)}{q^s - q^i} . $$ {#eq:vdim-rank-count}
Rankı en çok $1$ olan $2 \times 3$ matrisler için şunu elde ederiz:
$$ 1 + \frac{(q^2 - 1)(q^3 - 1)}{q - 1} = q^4 + q^3 - q . $$
Bu, $q = 2$ için $22$, $q = 3$ için $105$'tir. Baştaki $q^4$ terimi, @prop:vdim-determinantal önermesindeki $\dim M_1 = 4$ ile uyuşur.
:::

::: algorithm alg:vdim-rank-count (Rankı en çok r olan matrislerin sayısı)
*Girdi:* $0 \le r \le \min(m, n)$ olmak üzere $m$, $n$, $r$ ve $q$. *Çıktı:* $\mathbb{F}_q$ üzerinde rankı en çok $r$ olan $m \times n$ matrislerin sayısı.

1. $s = 0, \dots, r$ için $i < s$ olan $(q^m - q^i)(q^n - q^i)$ çarpanlarını ve $q^s - q^i$ çarpanlarını çarpın.
2. Birinci çarpımı ikinciye bölün ve oranları toplayın.
:::

```go file=examples/G7/dimension/dimension.go region=rank
total := 0
for s := 0; s <= r; s++ {
    pairs, group := 1, 1 // the pairs (B, C) of rank s, and the group GL_s
    for i := range s {
        pairs *= (pow(q, m) - pow(q, i)) * (pow(q, n) - pow(q, i))
        group *= pow(q, s) - pow(q, i)
    }
    total += pairs / group
}
return total
```

Bu programın testi $q = 2, 3, 5$ için bütün $2 \times 3$ matrisleri listeler ve her birinin rankını yok etmeyle bulur. Rankı en çok $1$ olan $22$, $105$ ve $745$ matris bulur; formül de aynısını verir. $xy$, $yz$, $zx$ tek terimlileri için sayılar aynı biçimde bulunur: $\mathbb{A}^3$ içinde $4$, $7$ ve $13$ nokta. Bu $3q - 2$'dir, dolayısıyla aramanın söylediği gibi boyut $1$'dir. @fig:vdim-count büyümeleri karşılaştırır.

::: figure fig:vdim-count {fig=g7-vdim-count width=0.72}
İki eksende de logaritmik ölçekle, $\mathbb{F}_q$ üzerindeki nokta sayıları. Aşağıdan başlayarak: $V(xy, yz, zx)$, $xz = y^2$ konisi ve $2 \times 2$ ile $2 \times 3$ boylarında, rankı en çok $1$ olan matrisler. Her nokta dizisinin eğimi boyuta yaklaşır.
:::

Kural, Lang ve Weil'in bir teoremidir [@langweil1954]. $k$, $\mathbb{F}_q$'nun bir cebirsel kapanışı olsun. $X \subseteq \mathbb{A}^n$ ya da $X \subseteq \mathbb{P}^n$, katsayıları $\mathbb{F}_q$ içinde olan polinomların sıfır kümesi olan, boyutu $r$ olan bir varyete olsun. $X$'in *$k$ üzerinde* indirgenemez olduğunu varsayın. $X$'in, koordinatları $\mathbb{F}_{q^m}$ içinde olan noktalarının kümesi için $X(\mathbb{F}_{q^m})$ yazın. O zaman şunu sağlayan bir $c$ sabiti vardır:
$$ \bigl\lvert \, \lvert X(\mathbb{F}_{q^m}) \rvert - q^{mr} \, \bigr\rvert \le c\, q^{m(r - 1/2)} \qquad \text{şu değerlerin her biri için: } m \ge 1 . $$ {#eq:vdim-lang-weil}
Sabit yalnızca $n$'ye, $r$'ye ve $X$'in derecesine, yani Bölüm 7'nin tanımladığı bir sayıya bağlıdır. Bunu burada ispatlamıyoruz. @exr:vdim-lang-weil elemanter bir sınır verir ve $X$'in neden yalnızca $\mathbb{F}_q$ üzerinde değil, $k$ üzerinde indirgenemez olması gerektiğini gösterir.

::: pitfall pit:vdim-counting (Tek bir cisim yetmez)
Tek bir sonlu cisim üzerindeki noktalar boyut hakkında az şey söyler. $\mathbb{F}_3$ üzerindeki $x^2 + y^2 = 0$ eğrisinin $(0, 0)$ noktası vardır ve koordinatları $\mathbb{F}_3$ içinde olan başka noktası yoktur. $i^2 = -1$ olan $i$'yi içeren $\mathbb{F}_9$ üzerinde ise $17$ noktası vardır.
:::

::: check chk:vdim-computing
1. $\mathbb{P}^n$ içindeki her hiperyüzey bir tam kesişim midir? $\mathbb{P}^3$ içinde bir düzlem ile onun içinde olmayan bir doğrunun birleşimi küme olarak tam kesişim midir?
2. $\mathbb{A}^4$ içinde $xy$, $yz$, $zw$ için @alg:vdim-monomial algoritmasını elle kullanın.
3. Lang ve Weil'in teoreminin varsayımlarını sağlayan bir varyetenin her $m$ için $\mathbb{F}_{q^m}$ üzerinde $q^{3m} + q^{2m}$ noktası vardır. Boyutu nedir?
:::
