---
title: Turnuvalar ve Hamilton yolları
source: content/D3-graph-theory/09-directed-graphs/03-dig-tournaments.md
source_hash: "c0a6d29e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lig usulü bir turnuva, herhangi iki köşe arasında tek bir yay bulunan bir yönlü çizge verir. Bu çizgelerin kendine özgü zengin bir teorisi vardır ve bu bölümün ilk yarısının geri kalanı onlarla ilgilidir.

::: definition def:dig-tournament (Turnuva)
$K_n$ tam çizgesinin bir yönlendirmesine **turnuva** (tournament) denir. Bir $v$ köşesinin [puan]{.idx}ı $s(v)$, onun çıkış derecesidir, yani $v$'nin yendiği köşelerin sayısıdır.
:::

::: lean def:dig-tournament
:::

$n$ köşeli bir turnuvada $\binom{n}{2}$ yay vardır, bu yüzden @prop:dig-degree-sum gereğince puanların toplamı $\binom{n}{2}$ eder. $n$ elemanlı sabit bir köşe kümesi üzerinde, her galip seçimi için bir tane olmak üzere $2^{\binom{n}{2}}$ turnuva vardır.

## Geçişli turnuvalar

::: definition def:dig-transitive-tournament (Geçişli turnuva)
$u \to v$ ve $v \to w$ olduğunda $u \to w$ olan bir turnuvaya **geçişli turnuva** (transitive tournament) denir. Burada $u \to v$, $uv$'nin bir yay olduğu anlamına gelir.
:::

::: lean def:dig-transitive-tournament
:::

Bir $v_1, \dots, v_n$ doğrusal sıralaması bir geçişli turnuva verir: $i < j$ iken $v_i \to v_j$. Aşağıdaki önerme, her geçişli turnuvanın bu yolla ortaya çıktığını söyler.

::: proposition prop:dig-transitive (Geçişli turnuvalar) {lean="none: Mathlib has no tournaments, and its Digraph library has no walks or cycles"}
$n$ köşeli bir $T$ turnuvası için aşağıdakiler denktir:

1. $T$ geçişlidir;
2. $T$ döngüsüzdür;
3. $T$'nin puanları bir sırayla $0, 1, \dots, n - 1$'dir.
:::

::: proof
$T$ geçişli olsun ve $v_1, v_2, \dots, v_k, v_1$ yönlü bir döngü olsun. $v_1 \to v_2 \to \dots \to v_k$ boyunca geçişlilik $v_1 \to v_k$ verir, ama $v_k \to v_1$ de vardır ve iki yaydan yalnızca biri bulunur. Demek ki 1, 2'yi gerektirir.

$T$ döngüsüz olsun. @thm:dig-topological-order gereğince bir $v_1, \dots, v_n$ topolojik sırası vardır. Her çift bir yayla bağlıdır ve her yay ileri gider, bu yüzden $v_i$ tam olarak kendinden sonraki $n - i$ köşeyi yener. Demek ki 2, 3'ü gerektirir.

Puanlar $0, \dots, n - 1$ olsun. Puanı $n - 1$ olan $u$ köşesi diğerlerinin hepsini yener. $T - u$ içinde her köşe puanını korur, bu yüzden $T - u$'nun puanları $0, \dots, n - 2$'dir. $n$ üzerinden tümevarımla $T - u$ geçişlidir ve $u$ herkesi yendiği için $T$ geçişlidir. Demek ki 3, 1'i gerektirir.
:::

Yani izomorfizma farkıyla $n$ köşeli tek bir geçişli turnuva vardır ve $n$ elemanlı sabit bir köşe kümesi üzerinde, her sıralama için bir tane olmak üzere $n!$ tane vardır. Bir turnuva ancak ve ancak uzunluğu 3 olan bir yönlü döngüsü yoksa geçişlidir (@exr:dig-transitive-triangle).

## Hamilton yolları

Yönlü bir çizgenin [Hamilton yolu]{.idx}, bütün köşelerinden geçen yönlü bir yoldur. Hamilton döngüsü ise bütün köşelerinden geçen yönlü bir döngüdür. Bölüm 4, bunları çizgelerde bulmanın ne kadar zor olduğunu gösterdi. Turnuvalarda yol her zaman vardır. L. Rédei bunu 1934'te ispatladı [@redei1934].

::: theorem thm:dig-redei (Rédei teoremi) {lean="none: Mathlib has no tournaments, and its Digraph library has no paths"}
Her turnuvanın bir Hamilton yolu vardır.
:::

::: proof
$n$ köşe sayısı üzerinden tümevarım kullanırız. $n = 1$ için yol tek bir köşedir. $n \ge 2$ olsun, bir $v$ köşesi alalım ve $v_1 \to v_2 \to \dots \to v_{n-1}$, $T - v$ çizgesinin bir Hamilton yolu olsun. $v \to v_1$ ise $v$'yi öne koyarız. $v_{n-1} \to v$ ise $v$'yi sona koyarız. Aksi hâlde $v_1 \to v$ ve $v \to v_{n-1}$ olur. $i$, $v \to v_i$ olan en küçük indeks olsun. O zaman $i \ge 2$ ve $v_{i-1} \to v$ olur, dolayısıyla $T$'nin bir Hamilton yolu şudur:
$$ v_1 \to \dots \to v_{i-1} \to v \to v_i \to \dots \to v_{n-1} $$
:::

@fig:dig-redei bu adımı gösteriyor. Rédei daha fazlasını ispatladı: bir turnuvanın Hamilton yollarının sayısı her zaman tek sayıdır. @prop:dig-transitive ve @exr:dig-unique-path gereğince geçişli bir turnuvanın tek bir Hamilton yolu vardır.

::: figure fig:dig-redei {fig=d3-dig-redei width=0.8}
Ekleme adımı. $v_1 \to \dots \to v_5$ yolu altta uzanır. Yeni $v$ köşesi $v_1$ ve $v_2$'ye yenilir, $v_3$'ü yener, bu yüzden $v_2$ ile $v_3$ arasına girer. Yeni yolun kullandığı, $v$'deki iki yay kalın çizilmiştir.
:::

İspat yalnızca $v_{i-1} \to v \to v_i$ olan bir $i$ yerine ihtiyaç duyar ve ikili arama böyle bir yeri çabuk bulur. $lo \le hi$ olan iki konum tutun. $lo$'dan hemen önceki köşeye $v$ yenilir ya da $lo$ başlangıçtır; $hi$ konumundaki köşeyi $v$ yener ya da $hi$ sondur. Ortadaki köşeyi test edin ve iki konumdan birini oraya taşıyın.

::: algorithm alg:dig-tournament-path (İkili eklemeyle Hamilton yolu)
Girdi: $v_1, \dots, v_n$ köşeli bir turnuva.

1. boş yolla başlayın
2. $j = 1, \dots, n$ için: yolda, $v_j$'nin kendinden önceki köşeye yenildiği ve kendinden sonraki köşeyi yendiği bir yeri ikili aramayla bulun ve $v_j$'yi oraya ekleyin
:::

$v_j$ köşesinin yerini bulması için en çok $\lceil \log_2 j \rceil$ oyun gerekir. Yani algoritma kimin kazandığını en çok $n \lceil \log_2 n \rceil$ kez sorar. Geçişli bir turnuvada bu, ikili eklemeli sıralamadır ve yol sıralı dizilimdir. Dolayısıyla genel olarak hiçbir yöntem $\log_2 n!$ defadan az soramaz (@exr:dig-insertion-count). `examples/D3/digraph` içinde `TournamentPath` fonksiyonu bir `beats` fonksiyonuna sorar:

```go file=examples/D3/digraph/digraph.go region=insertion
for v := range n {
    // Keep: lo = 0 or path[lo-1] -> v, and hi = len(path) or v -> path[hi].
    lo, hi := 0, len(path)
    for lo < hi {
        mid := (lo + hi) / 2
        if beats(v, path[mid]) {
            hi = mid
        } else {
            lo = mid + 1
        }
    }
    path = slices.Insert(path, lo, v) // now path[lo-1] -> v -> path[lo+1]
}
```

## Hamilton döngüleri

Bir Hamilton döngüsü her köşeden geçer, bu yüzden böyle bir döngüsü olan turnuva güçlü bağlantılıdır. P. Camion bunun tersini 1959'da ispatladı [@camion1959].

::: theorem thm:dig-camion (Camion teoremi) {lean="none: Mathlib has no tournaments, and its Digraph library has no cycles and no strong connectivity"}
En az üç köşeli bir turnuvanın ancak ve ancak güçlü bağlantılı ise bir Hamilton döngüsü vardır.
:::

J. W. Moon 1966'da daha güçlü bir sonuç ispatladı [@moon1966]. $n$ köşeli yönlü bir çizgenin her köşesi $3, 4, \dots, n$ uzunluklarının her birinde bir yönlü döngü üzerinde yer alıyorsa bu çizgeye [köşe-pansiklik]{.idx} denir.

::: theorem thm:dig-moon (Moon teoremi) {lean="none: Mathlib has no tournaments, and its Digraph library has no cycles and no strong connectivity"}
En az üç köşeli her güçlü bağlantılı turnuva köşe-pansikliktir.
:::

::: proof
$T$, $n \ge 3$ köşeli güçlü bağlantılı bir turnuva ve $v$ bir köşe olsun. Önce $v$'nin uzunluğu 3 olan bir yönlü döngü üzerinde olduğunu gösterelim. $O$, $v$'nin yendiği köşelerin kümesi, $I$ ise $v$'yi yenenlerin kümesi olsun. $v$ her köşeye ulaştığı ve her köşe $v$'ye ulaştığı için ikisi de boş değildir. $v$'den $I$'ya giden hiçbir yay yoktur. $O$'dan $I$'ya da hiçbir yay gitmeseydi, $\{v\} \cup O$ kümesi $I$'ya ulaşamazdı. Demek ki bir $o \in O$, bir $i \in I$'yı yener ve $v \to o \to i \to v$ yönlü bir döngüdür.

Şimdi $C = v_0 \to v_1 \to \dots \to v_{k-1} \to v_0$, $v_0 = v$ ve $3 \le k < n$ olan yönlü bir döngü olsun. $v$'den geçen, uzunluğu $k + 1$ olan yönlü bir döngü buluruz. İki durum ortaya çıkar.

Durum 1: $C$ dışındaki bir $x$ köşesi $C$'nin bir köşesini yener ve bir başkasına yenilir. $C$ boyunca dolaşın. Bir yerde $x$ ile $v_i$ arasındaki yay $x$'e girer, $x$ ile $v_{i+1}$ arasındaki yay $x$'ten çıkar; burada $v_k = v_0$'dır. O zaman $v_i \to x \to v_{i+1}$ olur ve $x$'i $C$'ye $v_i$ ile $v_{i+1}$ arasında ekleriz. Yeni döngü hâlâ $v$'yi içerir.

Durum 2: $C$ dışındaki her köşe ya $C$'nin tamamını yener ya da tamamına yenilir. $A$, $C$'nin tamamını yenenlerin, $B$ ise tamamına yenilenlerin kümesi olsun. $C$ ile $B$ arasındaki bütün yaylar $B$'ye girer ve $C$, $C$ dışındaki köşelere ulaşır, bu yüzden $B$ boş değildir. Aynı biçimde $A$ da boş değildir. $B$'den $C$'ye giden bir yol, $B$'den $C$'ye yay olmadığı için $B$'den $A$'ya giden bir yayı kullanmalıdır. Demek ki bir $b \in B$, bir $a \in A$'yı yener. O zaman $v$'den geçen, uzunluğu $k + 1$ olan bir yönlü döngü şudur:
$$ v_0 \to b \to a \to v_2 \to v_3 \to \dots \to v_{k-1} \to v_0 $$
Bu döngü $v_1$'i atar, $a$ ve $b$'yi ekler.

Uzunluğu 3 olan döngüden başlayın ve adımı $n - 3$ kez uygulayın.
:::

Teoremin $k = n$ durumu @thm:dig-camion teoreminin zor yarısını verir ve @exr:dig-camion-direct alıştırması doğrudan bir ispat ister. @fig:dig-camion güçlü bağlantılı bir turnuvanın Hamilton döngüsünü gösteriyor. Her turnuva güçlü bileşenlere ayrılır ve yoğunlaştırma @thm:dig-condensation gereğince döngüsüzdür. Bir turnuvanın yoğunlaştırması yine bir turnuvadır, bu yüzden @prop:dig-transitive gereğince geçişlidir. Yani güçlü bileşenler bir sıra hâlinde $T_1, T_2, \dots, T_k$ diye dizilir ve $i < j$ için $T_i$'nin her köşesi $T_j$'nin her köşesini yener. Bileşenlerin, her biri bir yayından açılmış Hamilton döngüleri, $T$'nin bir Hamilton yolunda birleşir. Bu, @thm:dig-redei için ikinci bir ispattır.

::: figure fig:dig-camion {fig=d3-dig-camion width=0.42}
Altı köşeli güçlü bağlantılı bir turnuva. Kalın yaylar $0 \to 1 \to 2 \to 3 \to 4 \to 5 \to 0$ Hamilton döngüsünü oluşturur, ince yaylar diğer dokuz yaydır.
:::

::: check chk:dig-tournaments
1. $\{1, 2, 3\}$ köşe kümesi üzerinde kaç turnuva vardır ve bunlardan kaç tanesi geçişlidir?
2. $v$ köşesi yalnızca 1 ve 4 köşelerini yeniyorsa, $v$'yi $1 \to 2 \to 3 \to 4$ yoluna ekleyin. İkili ekleme hangi yeri bulur, @thm:dig-redei ispatı hangi yeri bulur?
3. İki köşeli bir turnuva güçlü bağlantılı mıdır?
:::
