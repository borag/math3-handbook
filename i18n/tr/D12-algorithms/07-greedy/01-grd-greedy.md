---
title: Açgözlü seçimler
source: content/D12-algorithms/07-greedy/01-grd-greedy.md
source_hash: "89d14690"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Aralık çizelgeleme

Elimizde $n$ istek var. $i$ isteği, zamanda yarı açık bir $[s_i, f_i)$ aralığıdır; $s_i$ başlangıcı $f_i$ bitişinden küçüktür. İki isteğin aralıkları ayrıksa, yani biri öbürü başlarken ya da başlamadan önce bitiyorsa, bu iki istek uyumludur. İkişer ikişer uyumlu isteklerden oluşan en büyük bir kümeyi isteyen probleme **aralık çizelgeleme** (interval scheduling) problemi denir. @fig:grd-opening içindeki resimde cevap altı istektir.

Açgözlü bir kural bir isteği seçer, onunla çakışan istekleri çıkarır ve bunu yineler. Akla birkaç kural gelir. İlk başlayan istek uzun olabilir ve diğerlerinin hepsini engelleyebilir. En kısa istek, birbiriyle uyumlu iki istekle çakışabilir. @exr:grd-earliest-start ve @exr:grd-shortest alıştırmaları, bu iki kuralın başarısız olduğu küçük girdiler verir. İşe yarayan kural, ilk biten isteği seçer. Salonu geri kalanlar için olabildiğince erken boş bırakır.

::: algorithm alg:grd-interval-scheduling (En erken bitiş zamanı)
Girdi: $[s_1, f_1), \dots, [s_n, f_n)$ aralıkları.

1. aralıkları $f_1 \le f_2 \le \dots \le f_n$ olacak biçimde sıralayın
2. $A = \emptyset$ ve $\ell = -\infty$ olsun; $\ell$, $A$ içindeki son aralığın bitiş zamanıdır
3. $i = 1, \dots, n$ için:
4. $\quad$ eğer $s_i \ge \ell$ ise: $i$'yi $A$'ya ekleyin ve $\ell = f_i$ olsun
5. $A$'yı döndürün
:::

Sıralama $O(n \log n)$ adım, döngü $O(n)$ adım sürer. $A$ içindeki her aralık, kendinden öncekinin bitişinde ya da sonrasında başlar, bu yüzden $A$ ikişer ikişer uyumludur. Go dilindeki `Schedule` fonksiyonu döngüyü, sıralı düzendeki indisler üzerinde çalıştırır.

```go file=examples/D12/greedy/intervals.go region=schedule
var chosen []int
last := -1 << 62        // the finish time of the last chosen interval
for _, i := range idx { // the intervals by increasing finish time
    if iv[i].S >= last { // compatible with all chosen intervals
        chosen = append(chosen, i)
        last = iv[i].F
    }
}
```

## Açgözlü çözüm önde kalır

$A$ neden olabildiğince büyüktür? $A$'yı uyumlu herhangi bir $O$ kümesiyle karşılaştırın. İki kümeyi de bitiş zamanına göre sıralayın. Açgözlü kural, her $r$ için $A$'nın $r$'inci aralığının $O$'nun $r$'inci aralığından geç bitmemesini sağlar. Böylece $A$, her adımda $O$'nun önünde kalır ve $O$, $A$'dan bir aralık fazla içeremez. @fig:grd-stays-ahead içindeki resim, dörder aralıklı iki optimal kümeyi gösterir. Açgözlü küme her adımda bir birim daha erken biter.

::: figure fig:grd-stays-ahead {fig=d12-grd-stays-ahead width=0.95}
$a = [0, 2)$, $b = [1, 3)$, $c = [2, 5)$, $d = [3, 6)$, $e = [5, 8)$, $f = [6, 9)$, $g = [8, 10)$ ve $h = [9, 11)$ aralıkları. En erken bitiş zamanı $a, c, e, g$'yi seçer. $b, d, f, h$ kümesi de optimaldir. Kesik çizgiler $r$'inci bitiş zamanlarını birleştirir ve açgözlü olan hiçbir zaman daha geç değildir.
:::

::: theorem thm:grd-interval-scheduling (En erken bitiş zamanı optimaldir)
$A = \{i_1, \dots, i_k\}$, @alg:grd-interval-scheduling algoritmasının çıktısı olsun ve $f_{i_1} \le \dots \le f_{i_k}$ olsun. $O = \{j_1, \dots, j_m\}$ de ikişer ikişer uyumlu aralıklardan oluşan herhangi bir küme olsun ve $f_{j_1} \le \dots \le f_{j_m}$ olsun. O zaman $r = 1, \dots, \min(k, m)$ için $f_{i_r} \le f_{j_r}$ ve $m \le k$ olur. Yani $A$, en büyük uyumlu kümelerden biridir.
:::

::: proof
$O$'nun aralıkları ayrıktır, bu yüzden bitiş zamanına göre sıralamada her biri, kendinden öncekinin bitişinde ya da sonrasında başlar: $s_{j_r} \ge f_{j_{r-1}}$.

$f_{i_r} \le f_{j_r}$ eşitsizliğini $r$ üzerinden tümevarımla ispatlayalım. $r = 1$ için algoritma sıralı listenin ilk aralığını ekler. Bu aralık, hepsi arasında en küçük bitiş zamanına sahiptir, dolayısıyla $f_{i_1} \le f_{j_1}$. $r \ge 2$ olsun ve $f_{i_{r-1}} \le f_{j_{r-1}}$ olduğunu varsayalım. O zaman $s_{j_r} \ge f_{j_{r-1}} \ge f_{i_{r-1}}$ olur, dolayısıyla $f_{j_r} > s_{j_r} \ge f_{i_{r-1}}$. Yani sıralı düzende $j_r$, $i_{r-1}$'den sonra gelir. Döngü $j_r$'ye ulaştığında iki durum vardır. Döngü, $i_{r-1}$'den sonra ve $j_r$'den önce bir aralık eklemişse bu aralık $i_r$'dir ve sıralı düzen nedeniyle $f_{i_r} \le f_{j_r}$ olur. Eklememişse $\ell = f_{i_{r-1}} \le s_{j_r}$ olur, bu yüzden $j_r$, 4. satırdaki testi geçer ve $i_r = j_r$ olur. İki durumda da $i_r$ vardır ve $f_{i_r} \le f_{j_r}$ olur.

Tümevarım $r = 1, \dots, m$ için işler ve bu $r$'lerin her biri için $i_r$'nin var olduğunu gösterir. Dolayısıyla $m \le k$.
:::

::: lean thm:grd-interval-scheduling
:::

İspat, büyüklükten fazlasını gösterir. Açgözlü küme $r$'inci isteğini, uyumlu herhangi bir kümenin bitirebileceği kadar erken bitirir. Bu biçimdeki bir ispata önde kalma argümanı denir. Bir ilerleme ölçüsü buluruz, burada $r$'inci seçimin bitiş zamanı. Sonra her adımdan sonra açgözlü çözümün bu ölçüde önde olduğunu tümevarımla ispatlarız.

## Açgözlü algoritma nedir

Bir çözümü adım adım kuran, her adımda sabit bir yerel kurala göre en iyi olan seçimi yapan ve hiçbir seçimini geri almayan algoritmaya **açgözlü algoritma** (greedy algorithm) denir. D1, böyle bir algoritmayla açgözlü boyamada (@alg:greedy-coloring) karşılaşmıştı. Bu algoritma her köşeye, komşularının henüz kullanmadığı en küçük rengi verir. En çok $\Delta + 1$ renk kullanır (@thm:greedy-bound) ama en az rengi kullanmak zorunda değildir. Kruskal ve Prim algoritmaları (@alg:kruskal, @alg:prim) da açgözlüdür ve optimaldir.

Bir açgözlü algoritmanın optimal olduğunu gösteren ispat, şu ya da bu biçimde iki parçadan oluşur.

1. Açgözlü seçim güvenlidir: algoritmanın ilk seçimini içeren bir optimal çözüm vardır.
2. Geri kalan, aynı türden daha küçük bir problemdir: ilk seçimden sonra kalan problemin optimal bir çözümü, bu seçimle birlikte tüm problem için optimaldir.

Aralık çizelgeleme için birinci parça şunu söyler: ilk biten $i_1$ aralığını içeren bir optimal küme vardır. Gerçekten de herhangi bir optimal $O$ kümesinde $j_1$ yerine $i_1$ koyabiliriz: $i_1$ aralığı $j_1$'den geç bitmez, bu yüzden $j_2, \dots, j_m$ ile uyumludur. İkinci parça şunu söyler: kalan problem, $s_i \ge f_{i_1}$ olan aralıklar üzerinde aralık çizelgelemedir. O zaman $n$ üzerinden tümevarım, @thm:grd-interval-scheduling teoremini ikinci kez ispatlar. Önde kalma argümanı iki parçayı tek bir tümevarımda toplar. @sec:grd-exchange kısmındaki değiştirme argümanları ise birinci parçayı bir takasla ispatlar.

::: check chk:grd-greedy
1. @alg:grd-interval-scheduling algoritmasını $[0, 3)$, $[1, 2)$, $[2, 6)$, $[3, 5)$, $[4, 7)$, $[5, 8)$ üzerinde çalıştırın. Hangi aralıkları seçer?
2. “En son başlayan aralığı seçin ve yineleyin” kuralının optimal olduğu üç aralık verin ve bu kuralın neden her zaman optimal olduğunu açıklayın.
3. @thm:grd-interval-scheduling ispatında, $O$'nun aralıklarının ikişer ikişer uyumlu olduğunu nerede kullanıyoruz?
:::
