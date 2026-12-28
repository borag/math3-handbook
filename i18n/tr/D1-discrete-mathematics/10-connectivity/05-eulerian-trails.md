---
title: Euler patikaları ve devreleri
source: content/D1-discrete-mathematics/10-connectivity/05-eulerian-trails.md
source_hash: "8ffb821d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 9, Königsberg'in köprülerinin her birinden tam bir kez geçen bir yürüyüşün neden olmadığını gösterdi: böyle bir yürüyüş, iki köşe dışındaki bütün köşelerin derecesinin çift olmasını gerektirir. Bu kısım, Euler'in ifade ettiği ve Hierholzer'in ispatladığı karşıtını ispatlar ve ispatı bir algoritmaya dönüştürür. Kısım, Königsberg'in gerektirdiği gibi çoklu çizgelerle çalışır ve bir ilmek, köşesinin derecesine 2 ekler.

## Euler teoremi

::: definition def:eulerian-trail (Euler patikası)
Bir $G$ çoklu çizgesinde, $G$'nin her ayrıtını tam bir kez kullanan patikaya **Euler patikası** (Eulerian trail) denir. Kapalı bir Euler patikasına **Euler devresi** (Eulerian circuit) denir.
:::

::: lean def:eulerian-trail
:::

@sec:graphs-as-models kısmındaki tek-çift argümanı iki olguyu gösterir. $G$'nin bir Euler devresi varsa her köşenin derecesi çift sayıdır. $G$'nin $x$ köşesinden $y \ne x$ köşesine bir Euler patikası varsa $x$ ve $y$'nin dereceleri tek sayıdır ve diğer bütün köşelerin dereceleri çift sayıdır. Teorem, bağlantılı çoklu çizgeler için bu koşulların yeterli olduğunu da söyler.

::: theorem thm:euler-trail (Euler teoremi) {lean="none: this library has the theorem only for simple graphs, not for the multigraphs of this section"}
$G$, en az bir ayrıtı olan bağlantılı bir çoklu çizge olsun.

1. $G$'nin ancak ve ancak her köşesinin derecesi çiftse bir Euler devresi vardır.
2. $G$'nin ancak ve ancak tam iki köşesinin derecesi tek sayıysa kapalı olmayan bir Euler patikası vardır. Böyle her patika bu ikisinden birinde başlar, ötekinde biter.
:::

::: proof
Tek-çift argümanı iki maddede de “gerek” yönünü verir. Madde 1'in “yeter” yönü için ayrıt sayısı $m$ üzerinde [[strong-induction|güçlü tümevarım]] kullanırız. Bütün dereceler çift olsun ve bir ayrıtı olan bir $v$ köşesinde bir yürüyüşe başlayalım. Her adımda, kullanılmamış bir ayrıt olduğu sürece yürüyüşün henüz kullanmadığı bir ayrıt boyunca gidelim. Yürüyüş en çok $m$ adım sonra durur. $w \ne v$ olan bir $w$ köşesinde duramaz. $w$'ye daha önceki her uğrayış $w$'deki iki ayrıtı kullanmıştır ve son varış bir ayrıt daha kullanmıştır. Böylece $w$'deki ayrıtlardan tek sayıda ayrıt kullanılmıştır ve $\deg(w)$ çift olduğundan $w$'de kullanılmamış bir ayrıt vardır. Demek ki yürüyüş $v$'de durur ve kapalı bir patika olan $C$'yi verir.

$C$ bütün ayrıtları kullanıyorsa bir Euler devresidir. Kullanmıyorsa $H$, $G$'den $C$'nin ayrıtları çıkarılarak elde edilen çizge olsun. Her köşe çift sayıda ayrıt kaybeder, dolayısıyla $H$'deki bütün dereceler çifttir. $H$'nin ayrıtı olan her bileşeninin $m$'den az ayrıtı vardır, bu yüzden tümevarım gereğince bu bileşenin bir Euler devresi vardır. Böyle her $K$ bileşeni $C$ ile bir köşeyi paylaşır. Bunu görmek için $G$'de $v$'den $K$'nin bir köşesine giden bir yol alın ve $w$ bu yolun $C$ üzerindeki son köşesi olsun. $w$'den sonra yol yalnızca $H$'nin ayrıtlarını kullanır, dolayısıyla $w$, $K$'dedir. Paylaşılan bir $u$ köşesinde bileşenin devresini $C$'ye yerleştirin: $C$ boyunca $u$'ya gidin, sonra devre boyunca dönüp $u$'ya geri gelin, sonra $C$'nin kalanı boyunca gidin. Bunu her bileşen için yapın; sonuç $G$'nin bir Euler devresidir.

Madde 2'nin “yeter” yönü için $x$ ve $y$ derecesi tek sayı olan iki köşe olsun. Yeni bir $xy$ ayrıtı ekleyin; $xy$ zaten bir ayrıtsa ikincisini ekleyin. Yeni çoklu çizge bağlantılıdır ve bütün dereceleri çifttir, dolayısıyla madde 1 gereğince bir Euler devresi vardır. Devreye yeni ayrıtla, $y$'den $x$'e giderek başlayın ve bu ilk adımı atın. Kalan, $G$'nin $x$'ten $y$'ye bir Euler patikasıdır.
:::

Madde 2, kısmın çoklu çizgelerle çalışmasının nedenidir: eklenen ayrıt $x$ ile $y$ arasındaki ikinci bir ayrıt olabilir. Königsberg'de dört köşenin hepsinin derecesi tek sayıdır, bu yüzden Königsberg'in ne Euler devresi ne de Euler patikası vardır.

::: example ex:conn-nikolaus (Tek çizgiyle ev)
Köşeleri sırayla $1, 2, 3, 4$ olan bir kare çizin; 1 ve 2 altta olsun. İki köşegen $13$ ve $24$ ile, tepe köşesi 5 olan ve 3 ile 4'e bağlanan bir çatı ekleyin. Evi kalemi kaldırmadan ve hiçbir çizgiyi iki kez çizmeden çizebilir misiniz? Dereceler $3, 3, 4, 4, 2$'dir. Bunların tam ikisi tek sayıdır, bu yüzden bir Euler patikası vardır ve 1 ya da 2'de başlayıp ötekinde biter. Bir patika $(1, 2, 4, 3, 1, 4, 5, 3, 2)$'dir. 3, 4 ya da 5'ten başlamak hiçbir zaman işe yaramaz.
:::

## Hierholzer algoritması

İspat bir algoritmadır. Takılıp kalana kadar yürüyün, sonra kapalı patika üzerinde kullanılmamış bir ayrıtı olan bir köşe bulun, oradan yeniden yürüyün ve yeni kapalı patikayı eskisinin içine yerleştirin. @fig:euler-circuit içindeki resim bunu her derecesi 4 olan $K_5$ üzerinde gösterir.

::: algorithm alg:hierholzer (Euler devresi)
1. bir ayrıtı olan bir $v$ köşesinden, takılıp kalana kadar kullanılmamış ayrıtlar boyunca yürüyün; kapalı patikaya $C$ deyin
2. $C$'nin kullanılmamış bir ayrıtı olan bir $u$ köşesi olduğu sürece:
3. $\quad$ $u$'dan, takılıp kalana kadar kullanılmamış ayrıtlar boyunca yürüyün; bu $u$'da olur
4. $\quad$ bu kapalı patikayı $C$'nin içine $u$'da yerleştirin
:::

::: lean alg:hierholzer
:::

::: figure fig:euler-circuit {fig=d1-euler-circuit width=0.95}
Hierholzer algoritması $K_5$ üzerinde. Solda: 0'dan başlayan $(0, 1, 2, 0, 3, 4, 0)$ yürüyüşü 0'da takılır. Ortada: kullanılmamış dört ayrıt, ilk patikanın 1 köşesinden $(1, 3, 2, 4, 1)$ kapalı patikasını oluşturur. Sağda: ikinci patika ilkinin içine 1'de yerleştirilince $(0, 1, 3, 2, 4, 1, 2, 0, 3, 4, 0)$ Euler devresi elde edilir.
:::

Bir program yerleştirmeyi bir yığıtla yapar. Yığıt o anki yürüyüşü tutar. En üstteki köşenin kullanılmamış bir ayrıtı varsa yürüyüş o ayrıt boyunca gider ve yeni uç yığıta konur. En üstteki köşe takılmışsa çıktı listesine geçer. Çıktı devreyi tersinden alır ve yığıttan erken çıkan bir köşe, sonraki bir kapalı patikanın yerleştirildiği yerdir.

```go file=examples/D1/euler/euler.go region=hierholzer
stack := []int{start}
var trail []int
for len(stack) > 0 {
    u := stack[len(stack)-1]
    for next[u] < len(inc[u]) && used[inc[u][next[u]]] {
        next[u]++ // skip the edges at u that are used
    }
    if next[u] == len(inc[u]) { // no edge is left at u
        trail = append(trail, u)
        stack = stack[:len(stack)-1]
        continue
    }
    e := inc[u][next[u]]
    used[e] = true
    stack = append(stack, other(e, u)) // walk on along e
}
```

Burada `inc[u]`, $u$'daki ayrıtların numaralarını listeler ve `next[u]` kullanılmış olanları atlar, bu yüzden her ayrıta sabit sayıda bakılır. Süre $n + m$ ile orantılıdır. `Trail` fonksiyonu önce derecesi tek sayı olan köşeleri sayar. İki tane varsa onlardan birinde başlar ve aynı döngü bir Euler patikası verir. Sonunda çıktının $m + 1$ köşesi olup olmadığını kontrol eder. Daha kısa bir çıktı, bazı ayrıtların başka bir bileşende olduğu anlamına gelir.

::: pitfall pit:conn-euler-connected (Ayrıtlar bağlantılı olmalıdır)
Ayrıtı olan iki bileşeni bulunan bir çizge için derece koşulu yeterli değildir: iki ayrık üçgenin bütün dereceleri çifttir ve Euler devresi yoktur. Yalıtılmış köşeler zarar vermez, çünkü bir patikanın onları ziyaret etmesi gerekmez. Dolayısıyla kesin koşul, bütün ayrıtların tek bir bileşende olmasıdır.
:::

::: check chk:conn-euler
1. $K_n$'nin hangi $n$ için Euler devresi vardır? $K_{p,q}$ çizgesinin hangi $p$ ve $q$ için vardır?
2. Petersen çizgesinin bir Euler patikası var mıdır? $Q_4$'ün bir Euler devresi var mıdır?
3. Bağlantılı bir çizgenin tam dört köşesinin derecesi tek sayıdır. Her ayrıtı birlikte tam bir kez kullanan patikaların en küçük sayısı kaçtır?
:::
