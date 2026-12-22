---
title: Turán teoremi
source: content/D3-graph-theory/08-turan/02-tur-turan.md
source_hash: "3d0d17a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mantel'in ekstremal çizgesi iki parçalıdır. $K_{r+1}$'den kaçınmak için $r$ parça alırız.

## Turán çizgesi

::: definition def:tur-complete-multipartite (Tam çok parçalı çizge)
Köşe kümesi, farklı parçalardaki herhangi iki köşe komşu olacak biçimde parça adı verilen bağımsız kümelere bölünebilen bir çizgeye **tam çok parçalı çizge** (complete multipartite graph) denir. $r$ parçası varsa buna [tam $r$ parçalı çizge]{.idx} denir. Parça büyüklükleri $n_1, \dots, n_r$ ise çizgeyi $K_{n_1, \dots, n_r}$ ile yazarız.
:::

::: lean def:tur-complete-multipartite
:::

::: definition def:tur-turan-graph (Turán çizgesi)
$n \ge 0$ ve $r \ge 1$ olsun. Parça büyüklükleri en çok 1 farklı olan, $n$ köşeli tam $r$ parçalı çizgeye **Turán çizgesi** (Turán graph) denir ve $T_r(n)$ ile gösterilir. Ayrıt sayısı $t_r(n)$'dir.
:::

::: lean def:tur-turan-graph
:::

$n = qr + s$ yazın, burada $0 \le s < r$. O zaman $T_r(n)$'nin büyüklüğü $q + 1$ olan $s$ parçası ve büyüklüğü $q$ olan $r - s$ parçası vardır. $n < r$ ise bazı parçalar boştur ve $T_r(n) = K_n$ olur. @fig:tur-turan-graph on köşeli üç Turán çizgesini gösteriyor. $T_2(n)$ çizgesi, Mantel'in $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$ çizgesidir.

::: figure fig:tur-turan-graph {fig=d3-tur-turan-graph width=1.0}
İki, üç ve dört parçalı, on köşeli Turán çizgeleri. Parça sayısı arttıkça ayrıt sayısı artar: $t_2(10) = 25$, $t_3(10) = 33$ ve $t_4(10) = 37$.
:::

::: proposition prop:tur-edge-count (Turán çizgesi)
1. $T_r(n)$ çizgesinde $K_{r+1}$ yoktur.
2. $t_r(n) = \binom{n}{2} - s \binom{q+1}{2} - (r - s) \binom{q}{2}$ ve $t_r(n) \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$ olur. $r$, $n$'yi bölüyorsa eşitlik sağlanır.
3. Boş parçalara izin verildiğinde, $n$ köşeli tam $r$ parçalı çizgeler arasında en çok ayrıta sahip olan $T_r(n)$'dir. Diğer her çizgenin ayrıt sayısı daha azdır.
:::

::: proof
1. Bir parça bağımsız olduğu için bir kliğin her parçada en çok bir köşesi vardır. Dolayısıyla kliğin en çok $r$ köşesi vardır.

2. Ayrıtlar, aynı parçada bulunmayan köşe çiftleridir. Bu, formülü verir. Parça büyüklükleri $n_1, \dots, n_r$ ise ayrıt sayısı $\frac{1}{2}\big(n^2 - \sum_i n_i^2\big)$'dir. Cauchy-Schwarz eşitsizliğine göre $\sum_i n_i^2 \ge n^2/r$ olur. Tüm $n_i = n/r$ olduğunda eşitlik sağlanır.

3. İki parçanın büyüklükleri $a \ge b + 2$ olsun. Büyüklüğü $a$ olan parçadan bir köşeyi büyüklüğü $b$ olan parçaya taşıyın. Köşe $b$ komşu kaybeder ve $a - 1$ komşu kazanır. Böylece ayrıt sayısı $a - 1 - b \ge 1$ kadar artar. Demek ki en çok ayrıta sahip tam $r$ parçalı bir çizgenin parça büyüklükleri en çok 1 farklıdır. Bu büyüklükleri $n$ ve $r$ belirler, dolayısıyla çizge $T_r(n)$'dir.
:::

::: lean prop:tur-edge-count
:::

## Turán teoremi

::: theorem thm:tur-turan (Turán teoremi)
$r \ge 1$ olsun. $K_{r+1}$ içermeyen $n$ köşeli bir çizgenin en çok $t_r(n)$ ayrıtı vardır. Yani $\operatorname{ex}(n, K_{r+1}) = t_r(n) \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$ olur.
:::

::: lean thm:tur-turan
:::

$r = 2$ için bu, Mantel teoremidir, çünkü $t_2(n) = \lfloor n^2/4 \rfloor$.

::: proof
$n$ üzerinde tümevarım uygulayın. $n \le r$ ise $t_r(n) = \binom{n}{2}$ olur ve ispatlanacak bir şey kalmaz. $n > r$ olsun ve $G$, $K_{r+1}$ içermeyen ve bu tür $n$ köşeli çizgeler arasında en çok ayrıta sahip çizgelerden biri olsun. O zaman $G$ bir $K_r$ içerir. Gerçekten, $G$ tam değildir. Eksik bir ayrıt eklersek bir $K_{r+1}$ elde ederiz ve bu klik yeni ayrıtı içermelidir. Onun diğer $r - 1$ köşesi, yeni ayrıtın bir ucuyla birlikte $G$'de bir $K_r$ oluşturur.

$A$, $G$'deki bir $K_r$'nin köşe kümesi olsun. $A$ dışındaki bir köşenin $A$'da en çok $r - 1$ komşusu vardır, yoksa $A$ ile birlikte bir $K_{r+1}$ oluşturur. $G - A$ çizgesinin $n - r$ köşesi vardır ve $K_{r+1}$ içermez. Bu yüzden
$$ e(G) \le \binom{r}{2} + (n - r)(r - 1) + t_r(n - r) . $$
Şimdi $T_r(n)$'in her parçasından bir köşe çıkarın. Çıkarılan köşeler bir $K_r$ oluşturur, geri kalan her köşe bunların $r - 1$ tanesine komşudur ve geriye kalan çizge $T_r(n - r)$'dir. Dolayısıyla sağ taraf $t_r(n)$'e eşittir.
:::

İspat, ekstremal bir çizgenin, köşeleri geri kalanına $T_r(n)$'deki gibi bağlı olan bir $K_r$ içerdiğini gösterir. Daha dikkatli bir inceleme, $T_r(n)$'in tek ekstremal çizge olduğunu gösterir (@exr:tur-turan-unique). İkinci bir ispat tekliği hemen verir.

## Zykov simetrileştirmesi

::: definition def:tur-symmetrization (Zykov simetrileştirmesi)
$u$ ve $v$, bir $G$ çizgesinin komşu olmayan iki köşesi olsun. $u$'nun $v$'ye **Zykov simetrileştirmesi** (Zykov symmetrization), $u$'daki bütün ayrıtları kaldırır ve $u$'yu $v$'nin her komşusuna bağlar. Böylece $u$ ve $v$'nin komşuları aynı olur.
:::

::: lean def:tur-symmetrization
:::

@fig:tur-symmetrization bir adımı gösteriyor. İki olgu bu adımı yararlı kılar. Birincisi, $u$ $v$'nin komşusu olmadığı için adım ayrıt sayısını $\deg v - \deg u$ kadar değiştirir. İkincisi, yeni bir klik oluşturmaz. Yeni çizgenin $u$'yu içeren bir kliği $v$'yi içermez, çünkü $u$ ve $v$ komşu değildir. $u$ yerine $v$ koyarsak $G$'de aynı büyüklükte bir klik elde ederiz.

::: figure fig:tur-symmetrization {fig=d3-tur-symmetrization width=0.75}
Zykov simetrileştirmesinin bir adımı. (a) $u$ ve $v$ köşeleri komşu değildir ve $\deg u = 1 < 3 = \deg v$. (b) $u$ köşesi $d$'ye giden ayrıtını bırakır ve $v$'nin bir kopyası olur. Çizgede hâlâ üçgen yoktur ve iki ayrıt daha fazladır.
:::

::: theorem thm:tur-turan-unique (Ekstremal çizge tektir)
$r \ge 1$ olsun. $K_{r+1}$ içermeyen ve $t_r(n)$ ayrıtlı $n$ köşeli her çizge $T_r(n)$'e izomorftur.
:::

::: proof
$G$, $K_{r+1}$ içermeyen ve bu tür $n$ köşeli çizgeler arasında en çok ayrıta sahip çizgelerden biri olsun. @thm:tur-turan gereğince önermedeki her çizge böyle bir çizgedir. “Eşit ya da komşu değil” bağıntısının köşeleri üzerinde bir denklik bağıntısı olduğunu gösteririz. Bağıntı yansıyan ve simetriktir. Geçişken olmadığını varsayalım. O zaman $y$'nin ne $x$'e ne $z$'ye komşu olduğu, ama $x$'in $z$'ye komşu olduğu $x$, $y$, $z$ köşeleri vardır.

$\deg y < \deg x$ ise $y$'nin $x$'e simetrileştirmesi $K_{r+1}$ içermeyen ve daha çok ayrıtlı bir çizge verir. Bu imkânsızdır. Aynı biçimde $\deg y \ge \deg z$ olur. Şimdi önce $x$'i $y$'ye, sonra $z$'yi $y$'ye simetrileştirin. İlk adım $xz$ ayrıtını kaldırır, dolayısıyla ikinci adım $\deg z - 1$ ayrıt kaldırır. Ayrıt sayısındaki değişim şudur:
$$ (\deg y - \deg x) + (\deg y - \deg z + 1) \ge 1 , $$
bu da yine bir çelişkidir.

Demek ki bağıntının sınıfları bağımsız kümelerdir ve farklı sınıflardaki herhangi iki köşe komşudur: $G$ tam çok parçalıdır. $K_{r+1}$ içermediği için en çok $r$ parçası vardır. @prop:tur-edge-count gereğince bu çizge $T_r(n)$'dir. Bu, Turán teoremini yeniden ispatlar ve $K_{r+1}$ içermeyen, $t_r(n)$ ayrıtlı her çizgenin $T_r(n)$ olduğunu gösterir.
:::

::: lean thm:tur-turan-unique
:::

Adımları $K_{r+1}$ içermeyen herhangi bir çizge üzerinde uygularsak ispat bir algoritma olur. Her adım en az bir ayrıt eklediği için döngü en çok $\binom{n}{2}$ adımdan sonra durur.

::: algorithm alg:tur-symmetrization (Zykov simetrileştirmesi)
Girdi: $K_{r+1}$ içermeyen, $n$ köşeli bir $G$ çizgesi.

1. $xz \in E$ ve $xy, yz \notin E$ olan $x, y, z$ varken: $\deg y < \deg x$ ise $y$'yi $x$'e simetrileştirin; değilse $\deg y < \deg z$ ise $y$'yi $z$'ye simetrileştirin; değilse $x$'i $y$'ye ve $z$'yi $y$'ye simetrileştirin
2. şimdi $G$ en çok $r$ parçalı tam çok parçalıdır; $r$'den az parçası ve iki köşeli bir parçası varken bir köşeyi yeni bir parçaya taşıyın
3. iki parçanın büyüklükleri $a \ge b + 2$ iken büyük parçadan bir köşeyi küçük parçaya taşıyın
4. $T_r(n)$ olan $G$'yi döndürün
:::

`examples/D3/extremal` içinde `Symmetrize` fonksiyonu bu algoritmayı çalıştırır. Ana döngüsü 1. adımdır:

```go file=examples/D3/extremal/extremal.go region=symmetrize
for {
    x, y, z := triple(adj) // y is adjacent to neither x nor z, and x is adjacent to z
    if y < 0 {
        break
    }
    switch {
    case deg[y] < deg[x]:
        clone(y, x)
    case deg[y] < deg[z]:
        clone(y, z)
    default:
        clone(x, y)
        clone(z, y)
    }
    steps = append(steps, m)
}
```

Test, $n \le 11$ ve $r \le 4$ için $K_{r+1}$ içermeyen rastgele çizgelerden başlar. Her adımın bir ayrıt eklediğini ve sonucun $T_r(n)$ olduğunu kontrol eder. Böylece Turán teoremini her çizge üzerinde kontrol eder.

::: check chk:tur-turan
1. $t_3(7)$ ve $t_4(7)$ değerlerini formülden hesaplayın.
2. $t_r(n) - t_r(n-1) = n - \lceil n/r \rceil$ olduğunu gösterin.
3. $u$ ve $v$ komşuyken $u$'nun $v$'ye simetrileştirmesi neden kullanılamaz?
:::
