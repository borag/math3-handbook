---
title: Topolojik sıralama
source: content/D12-algorithms/06-graph-algorithms/03-gra-topological.md
source_hash: "aca6f3b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir projenin görevleri, bir programın dersleri ve bir hesap tablosunun hücreleri birbirine bağlıdır. $(u, v)$ yayı, $u$'nun $v$'den önce gelmesi gerektiğini söyler. Bir plan, her yay ileri gidecek biçimde köşeleri sıralamalıdır. Bu, ancak ve ancak çizgenin döngüsü yoksa mümkündür.

::: definition def:gra-topological (Döngüsüz çizgeler ve topolojik sıralar)
Yönlü bir çizgenin yönlü döngüsü yoksa çizgeye döngüsüz denir. Yönlü bir çizgenin bir topolojik sırası, bütün köşelerinin her biri bir kez geçen ve her $(v_i, v_j)$ yayı için $i < j$ olan bir $v_1, v_2, \dots, v_n$ listesidir.
:::

::: lean def:gra-topological
:::

D3, döngüsüz çizgeleri ve onların sıralarını inceler. Burada bir sırayı hızlıca buluyoruz. Çizgenin bir $w_0, w_1, \dots, w_k = w_0$ döngüsü varsa hiçbir sıra yoktur: $w_0, w_1, \dots, w_k$ köşelerinin listedeki konumları kesin olarak artardı, ama son köşe birinci köşedir. Karşıtı da doğrudur ve derinlik öncelikli arama bunu ispatlar.

::: theorem thm:gra-topological-sort (Bitiş zamanlarıyla topolojik sıralama) {lean="none: this library has only that a topological order exists exactly for acyclic graphs, not the order by finish times"}
Yönlü bir çizgenin ancak ve ancak döngüsüzse bir topolojik sırası vardır. Döngüsüz bir çizgede yapılan derinlik öncelikli aramada her $(u, v)$ yayı için $f(v) < f(u)$ olur. Bu yüzden köşeleri bitiş zamanlarının azalan sırasıyla dizmek bir topolojik sıra verir ve bu sıra $O(n + m)$ adımda bulunur.
:::

::: proof
Döngüsü olan bir çizgenin topolojik sırasının olmadığını yukarıda gösterdik. Çizge döngüsüz olsun ve $(u, v)$ bir yay olsun. @prop:gra-back-arc gereğince arama hiçbir geri yay bulmaz, bu yüzden yay bir ağaç yayı, bir ileri yay ya da bir çapraz yaydır. Ağaç yayı ya da ileri yay için $v$, $u$'nun bir torunudur ve @lem:gra-parenthesis gereğince $f(v) < f(u)$ olur. Çapraz yay için, @sec:gra-dfs kısmında gösterdiğimiz gibi, $f(v) < d(u) < f(u)$ olur. Bu yüzden bitiş zamanlarının azalan sırasında $u$, $v$'den önce gelir.
:::

Bu yönteme **topolojik sıralama** (topological sort) denir: bitiş zamanlarını tek bir aramayla hesaplar ve köşeleri bittikleri sırayla, tersten listeler. Go paketinin `TopoSort` yöntemi @alg:gra-dfs-times içindeki `Order` listesini döndürür ya da bir döngü bildirir.

## Kahn algoritması

İkinci bir yöntem köşeleri teker teker kaldırır. Kaynak, giriş derecesi 0 olan bir köşedir. Kaynağa hiçbir yay girmediği için kaynak, bir topolojik sırada ilk gelebilir. Kaynak kaldırıldıktan sonra çizgenin geri kalanı yine döngüsüzdür ve yöntem aynı adımı tekrarlar.

::: algorithm alg:gra-kahn (Kahn algoritması)
Girdi: çıkış komşularının listeleriyle verilmiş yönlü bir çizge.

1. her köşenin $\mathrm{in}(v)$ giriş derecesini hesaplayın ve $\mathrm{in}(v) = 0$ olan her $v$'yi bir $Q$ kuyruğuna koyun
2. $Q$ boş değilken:
3. $\quad$ $Q$'nun önünden $u$'yu alın ve çıktı listesinin sonuna ekleyin
4. $\quad$ $u$'nun her $v$ çıkış komşusu için: $\mathrm{in}(v) = \mathrm{in}(v) - 1$ yapın ve $\mathrm{in}(v) = 0$ ise $v$'yi $Q$'nun arkasına koyun
5. çıktı $n$ köşe içeriyorsa çıktıyı döndürün; değilse bir döngü bildirin
:::

```go file=examples/D12/graphs/dfs.go region=kahn
func (g *Digraph) Kahn() ([]int, bool) {
    in := g.InDegrees()
    var queue, order []int
    for v, d := range in {
        if d == 0 {
            queue = append(queue, v)
        }
    }
    for len(queue) > 0 {
        u := queue[0]
        queue = queue[1:]
        order = append(order, u) // remove the source u
        for _, a := range g.Out[u] {
            in[a.To]--
            if in[a.To] == 0 {
                queue = append(queue, a.To)
            }
        }
    }
    return order, len(order) == g.N()
}
```

::: proposition prop:gra-kahn (Kahn algoritması doğrudur) {lean="none: this library has topological orders, but not Kahn's algorithm"}
@alg:gra-kahn, $O(n + m)$ adımda çalışır. Çizge döngüsüzse $n$ köşenin hepsini bir topolojik sırada çıktı olarak verir. Çizgenin bir döngüsü varsa döngünün hiçbir köşesi çıktıya girmez ve algoritma bir döngü bildirir.
:::

::: proof
Henüz çıktıya girmemiş köşelere kalan deyin. Döngü bir değişmezi korur: $\mathrm{in}(v)$, kalanın köşelerinden $v$'ye giren yayların sayısıdır ve $Q$, kalanın $\mathrm{in}(v) = 0$ olan köşelerini tutar. Satır 4, $u$ kalandan çıkarken bu değişmezi korur.

En az bir köşesi olan döngüsüz bir çizgenin bir kaynağı vardır. Bunu görmek için herhangi bir köşeden başlayın ve o köşeye giren bir yay olduğu sürece bu yay boyunca geriye doğru ilerleyin. Bu geriye doğru yürüyüşün köşeleri birbirinden farklıdır, çünkü tekrar eden bir köşe bir döngü kapatırdı. Bu yüzden yürüyüş en çok $n - 1$ adım sonra bir kaynakta durur. Kalan boş olmadığı sürece döngüsüz bir çizgedir, bu yüzden bir kaynağı vardır ve $Q$ boş değildir. Böylece döngü $n$ köşenin hepsini çıktıya verir. $v$ çıktıya girdiğinde $\mathrm{in}(v) = 0$ olur, bu yüzden $v$'nin her giriş komşusu $v$'den önce çıktıya girmiştir ve her yay çıktıda ileri gider.

$C$ bir döngü olsun. $C$'nin her köşesinin $C$ üzerinde bir giriş komşusu vardır ve bu komşu çıktıya girene kadar $\mathrm{in}(v) \ge 1$ kalır. Bu yüzden $C$'nin çıktıya giren ilk köşesi var olamaz ve $C$'nin hiçbir köşesi çıktıya girmez. Her köşe $Q$'ya en çok bir kez girer ve her liste bir kez okunur. Bu da $O(n + m)$ adım verir.
:::

@fig:gra-kahn altı köşeli bir çalışmayı gösteriyor. Başlangıçta tek kaynak $a$'dır. $a$ kaldırılınca $b$ ve $d$ kaynak olur ve kuyruk $a, b, d, c, e, f$ sırasını verir.

::: figure fig:gra-kahn {fig=d12-gra-kahn width=0.95}
$ab, ad, bc, dc, de, cf, ef$ yayları üzerinde Kahn algoritması. Her panel, geriye kalan çizgeyi gösterir: kaynaklar gölgelidir ve giriş dereceleri köşelerin yanındadır. Kaldırılan köşeler gridir ve şimdiye kadarki çıktı altta yazılıdır. Son çıktı $a, b, d, c, e, f$'dir.
:::

Kuyruğun yerine bir yığıt ya da bir yığın kullanılabilir. Her seçim bir topolojik sıra verir. Kaynakları adlarına göre anahtarlanmış olarak tutan bir yığın, listelerin sözlük sırasında en küçük sırayı verir ve köşe başına $O(\log n)$ ek adım ister. @fig:gra-opening içinde kuyruk $1, 2, 3, 4, 10, 5, \dots$ sırasını verir, yığın ise $1, 2, \dots, 12$ sırasını verir.

## Döngüsüz çizgelerde yollar

Yollarla ilgili birçok soru döngüsüz bir çizgede kolaydır, çünkü bir topolojik sıra, bir programın her köşeyi bütün giriş komşularından sonra işlemesini sağlar. Bu bir dinamik programdır ve Bölüm 8 bu yöntemi genel olarak geliştirir.

::: algorithm alg:gra-dag-paths (Döngüsüz bir çizgede s'den başlayan yollar)
Girdi: $w(u, v)$ ağırlıklı döngüsüz bir çizge, bir topolojik sıra ve bir $s$ köşesi.

1. $N(s) = 1$, $S(s) = L(s) = 0$ yapın; $v \ne s$ için $N(v) = 0$, $S(v) = \infty$, $L(v) = -\infty$ yapın
2. topolojik sırada $N(u) > 0$ olan her $u$ köşesi için:
3. $\quad$ her $(u, v)$ yayı için: $N(u)$'yu $N(v)$'ye ekleyin, $S(v) = \min(S(v), S(u) + w(u, v))$ ve $L(v) = \max(L(v), L(u) + w(u, v))$ yapın
4. $N$, $S$ ve $L$'yi döndürün
:::

Döngü $v$'ye ulaştığında $v$'nin bütün giriş komşuları işlenmiştir, çünkü sırada daha önce gelirler. Sıra boyunca tümevarımla, o zaman $N(v)$, $s$'den $v$'ye giden yolların sayısıdır; $S(v)$ ve $L(v)$ ise böyle bir yolun en küçük ve en büyük ağırlığıdır. $v$'ye giden her yol, $u$'ya giden bir yoldan sonra tek bir $(u, v)$ yayıyla biter ve bunların her biri bir kez sayılır. Algoritma $O(n + m)$ adım sürer ve ağırlıklar negatif olabilir.

@fig:gra-opening içinde, her yayın ağırlığı 1 iken $s = 1$ için $L(12) = 6$ olur: en uzun zincirin altı yayı vardır. Döngüleri olan bir çizgede problem farklıdır, çünkü bir yol bir köşeyi tekrar edemez. $n - 1$ yaylı bir yol, bütün köşelerden geçen bir yoldur ve böyle bir yolun var olup olmadığı sorusunu Bölüm 11 ele alır.

::: check chk:gra-topological
1. $ab, ac, bd, cd$ yaylı çizgenin iki topolojik sırasını verin. Kaç tane vardır?
2. @alg:gra-kahn algoritmasını $ab, bc, ca, cd$ yayları üzerinde çalıştırın. Hangi köşeler çıktıya girer?
3. @fig:gra-kahn içindeki çizgede $a$'dan $f$'ye giden yolları sayın.
:::
