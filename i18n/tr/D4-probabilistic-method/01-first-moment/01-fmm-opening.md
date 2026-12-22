---
title: "Küçük baskın kümesi olmayan turnuvalar"
source: content/D4-probabilistic-method/01-first-moment/01-fmm-opening.md
source_hash: "6a6dafee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ oyunculu bir [[tournament|turnuva]], lig usulü oynanan oyunların sonucunu kaydeder: herhangi iki $u \ne v$ oyuncusundan tam olarak biri ötekini yener (@def:dig-tournament). [[transitive-tournament|Geçişli turnuvada]] oyuncular bir sıra hâlinde durur ve her oyuncu altındakilerin hepsini yener (@def:dig-transitive-tournament). Orada en üstteki $k$ oyuncu birlikte geri kalan herkesi yener. Biz tersini istiyoruz: hiçbir $k$ oyuncunun en iyi $k$ oyuncu olduğunu ileri süremediği bir turnuva.

::: definition def:fmm-property-sk ($S_k$ özelliği)
$1 \le k < n$ olsun. $n$ oyunculu bir $T$ turnuvasında, $k$ oyunculu her $K$ kümesi için $K$'nin dışında olup $K$'nin her oyuncusunu yenen bir oyuncu varsa turnuvanın $S_k$ özelliği vardır denir. $S_k$ özelliğine sahip bir turnuvaya **k-paradoksal turnuva** (k-paradoxical tournament) denir.
:::

::: lean def:fmm-property-sk
:::

$0$'ın $1$'i, $1$'in $2$'yi, $2$'nin de $0$'ı yendiği üç oyunculu döngüsel turnuvanın $S_1$ özelliği vardır: her oyuncu bir oyun kaybeder. $S_k$ özelliği her $j < k$ için $S_j$ özelliğini verir, çünkü $j$ oyunculu bir kümeye, $k$ oyuncusu olana kadar oyuncu ekleyebiliriz.

Bir $D$ oyuncu kümesinin dışındaki her oyuncu $D$'nin bir oyuncusuna yeniliyorsa $D$'ye baskın deyin. Demek ki bir turnuvanın ancak ve ancak $k$ ya da daha az oyunculu bir baskın kümesi yoksa $S_k$ özelliği vardır.

## Bilgisayarla küçük durumlar

$k = 2$ için arama yapabiliriz. $n$ oyunculu bir turnuva, $\binom{n}{2}$ oyunun her birinde bir galip seçimidir; bu yüzden sabit oyuncular üzerinde $2^{\binom{n}{2}}$ turnuva vardır. $S_k$ testi, $k$-kümeleri sırayla dolaşır ve o ana kadar seçilen her oyuncuyu yenen oyuncuları bir bit maskesi olarak tutar.

::: algorithm alg:fmm-property-sk ($S_k$ özelliğinin testi)
```go file=examples/D4/tournament/tournament.go region=propertysk
// HasSk reports whether every set of k players of t is beaten by one other
// player. If not, it also returns a set of k players with no common winner.
// The mask w holds the players that beat every player chosen so far.
func HasSk(t Tournament, k int) (bool, []int) {
    beatenBy := make([]uint64, t.N)
    for i := 0; i < t.N; i++ {
        for j := 0; j < t.N; j++ {
            if t.Wins(i, j) {
                beatenBy[j] |= 1 << uint(i)
            }
        }
    }
    set := make([]int, 0, k)
    var grow func(from int, w uint64) bool
    grow = func(from int, w uint64) bool {
        if len(set) == k {
            return w != 0
        }
        for v := from; v < t.N; v++ {
            set = append(set, v)
            if !grow(v+1, w&beatenBy[v]) {
                return false
            }
            set = set[:len(set)-1]
        }
        return true
    }
    if grow(0, ^uint64(0)>>uint(64-t.N)) {
        return true, nil
    }
    return false, set
}
```
:::

::: algorithm alg:fmm-tournament-search ($n$ oyunculu bütün turnuvalar)
```go file=examples/D4/tournament/tournament.go region=search
// Search goes through all 2^(n(n-1)/2) tournaments on the players
// 0, ..., n-1, for n <= 7. Bit g of the number code decides the g-th game
// {i, j}, i < j, in the order (0,1), (0,2), ..., (n-2,n-1): i beats j when the
// bit is 1. It returns how many tournaments have S_k, and the first of them.
func Search(n, k int) (int, *Tournament) {
    games := n * (n - 1) / 2
    count := 0
    var first *Tournament
    for code := uint64(0); code < 1<<uint(games); code++ {
        t := Tournament{N: n, Beats: make([]uint64, n)}
        g := 0
        for i := 0; i < n; i++ {
            for j := i + 1; j < n; j++ {
                if code>>uint(g)&1 == 1 {
                    t.set(i, j)
                } else {
                    t.set(j, i)
                }
                g++
            }
        }
        if ok, _ := HasSk(t, k); ok {
            if first == nil {
                first = &t
            }
            count++
        }
    }
    return count, first
}
```
:::

6 oyunculu $2^{15}$ turnuva üzerindeki arama, $S_2$ özelliğine sahip hiçbir turnuva bulmaz. 7 oyuncu için $2^{21} = 2\,097\,152$ turnuvadan 240 tanesini bulur. @fig:fmm-opening ile gösterilen turnuvanın $S_2$ özelliği vardır ve otomorfizmaları $a \in \{1, 2, 4\}$ olan $x \mapsto ax + b$ dönüşümleridir, yani 21 tanedir. Bu turnuvanın $7!/21 = 240$ etiketli kopyası vardır ve aramanın bulduğu turnuvaların hepsi bunlardır. Demek ki $S_2$ için 7 oyuncu gerekir ve tek bir turnuva bu işi görür (@fig:fmm-tournament-search). @exr:fmm-size-sk alıştırmasındaki kısa bir sayım, $S_k$'nin en az $2^{k+1} - 1$ oyuncu gerektirdiğini gösterir.

::: figure fig:fmm-tournament-search {fig=d4-fmm-tournament-search width=0.95}
$S_2$ özelliğine sahip turnuvalar. (a) @alg:fmm-tournament-search algoritmasının bulduğu 7 oyunculu ilk turnuva; bu, @fig:fmm-opening ile gösterilen turnuvanın yeniden etiketlenmiş hâlidir. (b) $n$ oyunculu rastgele turnuvaların $S_2$ özelliğine sahip olanlarının oranı, her $n = 7, \dots, 25$ için 4000 örnekten (numpy tohumu 1), ve birleşim sınırının verdiği $1 - \binom{n}{2} (3/4)^{n-2}$ alt sınırı; bu alt sınır $n = 21$'den itibaren pozitiftir.
:::

$k = 3$ için arama uzayı erişilemeyecek kadar büyüktür: 15 oyunculu $2^{105}$ turnuva vardır.

## Erdős teoremi

Erdős her oyunun sonucunu hilesiz bir parayla belirledi ve ortak galibi olmayan bir $k$-küme bulunması olasılığını sınırladı.

::: theorem thm:fmm-erdos-tournament (Erdős)
$1 \le k < n$ olsun. Eğer
$$
\binom{n}{k} \left(1 - 2^{-k}\right)^{n-k} < 1,
$$ {#eq:fmm-tournament-bound}
ise $S_k$ özelliğine sahip, $n$ oyunculu bir turnuva vardır. $k \ge 2$ için bu koşul, $n \ge 2k^2 2^k$ olduğunda sağlanır.
:::

::: proof
$1, \dots, n$ oyuncuları üzerinde rastgele bir turnuva seçin: her oyunu iki oyuncunun her biri $1/2$ olasılıkla, öteki oyunlardan bağımsız olarak kazanır. $k$ oyunculu bir $K$ kümesi için $A_K$, $K$'nin dışında $K$'nin her oyuncusunu yenen bir oyuncu bulunmaması olayı olsun.

$K$'yi ve bir $v \notin K$ oyuncusunu sabitleyin. $v$ oyuncusu $K$'nin hepsini $2^{-k}$ olasılıkla yener, çünkü bu olay $v$ ile $K$ arasındaki $k$ oyuna bağlıdır. Farklı $v, w \notin K$ oyuncuları için bu oyun kümeleri ayrıktır, dolayısıyla olaylar bağımsızdır. Demek ki
$$
\mathbb{P}(A_K) = \prod_{v \notin K} \left(1 - 2^{-k}\right) = \left(1 - 2^{-k}\right)^{n-k}.
$$
$\binom{n}{k}$ tane $K$ kümesi vardır. Birleşim sınırı (@thm:union-bound) gereğince
$$
\mathbb{P}\Big(\bigcup_K A_K\Big) \le \sum_K \mathbb{P}(A_K) = \binom{n}{k} \left(1 - 2^{-k}\right)^{n-k} < 1.
$$
Bu yüzden pozitif olasılıkla hiçbir $A_K$ olayı gerçekleşmez ve paraların, $S_k$ özelliğine sahip bir turnuva veren bir sonucu vardır.

İkinci iddia için $\binom{n}{k} \le n^k/k!$ ve $\ln(1 - x) \le -x$ eşitsizliklerini kullanın. @eq:fmm-tournament-bound eşitsizliğinin sol tarafının doğal logaritması en çok şudur:
$$
g(n) = k \ln n - \ln k! - (n - k) 2^{-k}.
$$
$k/n - 2^{-k}$ türevi $n > k 2^k$ için negatiftir, bu yüzden $g$, $n \ge n_0 = 2k^2 2^k$ için azalır. $n_0$'da $k \ln n_0 = k^2 \ln 2 + 2k \ln k + k \ln 2$ ve $n_0 2^{-k} = 2k^2$ olur, dolayısıyla
$$
g(n_0) = -(2 - \ln 2) k^2 + 2k \ln k + k \ln 2 + k 2^{-k} - \ln k!.
$$
Şimdi $\ln k \le k/e$, $\ln 2 < 0.694$, $2 - \ln 2 > 1.306$ ve $k 2^{-k} \le 1/2$'dir. Demek ki $g(n_0) \le -0.570 k^2 + 0.694 k + 0.5 - \ln k!$. Kuadratik kısım $k \ge 1$ için azalır ve $k = 2$'de değeri $-0.392$'dir, bu yüzden her $k \ge 2$ için $g(n_0) < 0$ olur. O zaman her $n \ge n_0$ için $g(n) < 0$'dır ve bu @eq:fmm-tournament-bound eşitsizliğini verir.
:::

::: lean thm:fmm-erdos-tournament
:::

Demek ki $S_k$ özelliği için $n = O(k^2 2^k)$ oyuncu yeter. @fig:fmm-union sınırı $k = 2, 3, 4$ için gösteriyor.

::: figure fig:fmm-union {fig=d4-fmm-union width=0.95}
@eq:fmm-tournament-bound eşitsizliğindeki $\binom{n}{k} (1 - 2^{-k})^{n-k}$ sınırı, $k = 2, 3, 4$ için $n$'ye göre, 10 tabanında logaritmik ölçekte. Kesikli çizgi 1 düzeyidir. Sınır önce yükselir, çünkü başlangıçta $\binom{n}{k}$ daha hızlı büyür; sonra sırasıyla $n = 21$, $91$ ve $311$ olduğunda 1'in altına iner.
:::

$k = 2$ için sınır 21 oyuncu ister, oysa 7 oyuncu yeter: birleşim sınırı, iki başarısız ikilisi olan bir turnuvayı iki kez sayar.

## Açık turnuvalar

$p \equiv 3 \pmod 4$ olan bir $p$ asalı için $-1$ sayısı $p$ modülünde kare değildir (@exr:srg-minus-one). Bu yüzden $i \ne j$ için $j - i$ ile $i - j$'den tam olarak biri sıfırdan farklı bir karedir. $p$ modülündeki kalan sınıfları üzerindeki $Q_p$ karesel kalan turnuvasında $i$, $j - i$ sıfırdan farklı bir kare olduğunda $j$'yi yener. @fig:fmm-opening ile gösterilen turnuva $Q_7$'dir. @alg:fmm-property-sk testi, $Q_{11}$'in $S_3$ özelliğine sahip olmadığını, $Q_{19}$'un ise sahip olduğunu gösterir.

::: remark rem:fmm-paley
Graham ve Spencer, $p > k^2 4^{k-1}$ olan her $p \equiv 3 \pmod 4$ asalı için $Q_p$'nin $S_k$ özelliğine sahip olduğunu ispatladı [@grahamspencer1971]. İspatları, karakter toplamları için Weil sınırını kullanır; bu cilt onu ispatlamaz. Bu açık $k^2 4^{k-1}$ sınırı, @thm:fmm-erdos-tournament teoremindeki $2k^2 2^k$ sınırının $2^{k-3}$ katıdır. İkisi $k = 3$ için eşittir ve her $k \ge 4$ için rastgele sınır daha küçüktür.
:::

::: check chk:fmm-opening
1. $n \ge 2$ oyunculu geçişli turnuvanın $S_1$ özelliği var mıdır?
2. 7 oyunculu rastgele bir turnuvada, sabit bir ikilinin ortak galibi olmaması olasılığı kaçtır?
3. Farklı $v \notin K$ oyuncuları için “$v$, $K$'nin hepsini yener” olayları neden bağımsızdır?
:::
