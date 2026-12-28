---
title: Yönlü ağaçlar
source: content/C7-combinatorial-optimization/03-paths-trees/07-spst-arborescences.md
source_hash: "9aab250b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $r$ kaynağı, bir yönlü çizgenin öbür bütün köşelerine bir mesaj gönderiyor. Her köşe mesajı bir kez, bir yay üzerinden almalıdır ve onu ileri aktarır. Toplam maliyeti en küçük olan yaylar hangileridir? Kruskal algoritması yardım etmez, çünkü yön önemlidir. @fig:spst-contraction içinde solda bulunan yönlü çizgeyi deneyelim. $r$ kökü, 1, 2, 3, 4 köşeleri ve şu yayları vardır.

| yay | $r \to 1$ | $r \to 2$ | $r \to 4$ | $1 \to 2$ | $2 \to 3$ | $3 \to 1$ | $3 \to 4$ | $4 \to 2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| maliyet | 8 | 6 | 6 | 2 | 1 | 3 | 4 | 8 |

1'den 4'e kadar olan köşelerin her birine giren bir yay gerekir. En ucuzları, maliyetleri 3, 2, 1 ve 4 olan $3 \to 1$, $1 \to 2$, $2 \to 3$ ve $3 \to 4$ yaylarıdır. Demek ki her çözümün maliyeti en az 10'dur. Ama $1 \to 2$, $2 \to 3$, $3 \to 1$ yayları bir döngü oluşturur ve mesaj bu döngüye hiç girmez.

Şimdi $\{1, 2, 3\}$ grubuna dışarıdan bir yay girmelidir. Yay 1'e girerse $3 \to 1$ yayına gerek kalmaz, dolayısıyla ek maliyet $r \to 1$ için $8 - 3 = 5$'tir. $r \to 2$ için $6 - 2 = 4$, $4 \to 2$ için $8 - 2 = 6$'dır. En iyi giriş 4 fazlaya mal olur. Maliyeti $6 + 1 + 3 + 4 = 14$ olan $r \to 2$, $2 \to 3$, $3 \to 1$, $3 \to 4$ yaylarını elde ederiz.

::: figure fig:spst-contraction {fig=c7-spst-contraction width=0.95}
Bir daraltma. Solda: her köşeye giren en ucuz yay kalındır ve bu yayların üçü bir döngü oluşturur. Ortada: döngü $w$ köşesine daraltılmıştır ve her yayda, yayın maliyetinden bitişine giren en ucuz yayın maliyeti çıkarılarak bulunan sayı yazılıdır. Sağda: $w$'ye giren en iyi yay döngüye 2'de girer, bu yüzden 1'den 2'ye giden yay atılır. Kalın yayların maliyeti 14'tür.
:::

## Daraltma

$r$, bir $D$ yönlü çizgesinin bir köşesi olsun. Bu bölümde $r$ köklü bir *köklü yönlü ağaç*, yaylardan oluşan ve üç özelliği olan bir $F$ kümesidir. $F$'nin hiçbir yayı $r$'ye girmez, öbür her köşeye $F$'nin tam olarak bir yayı girer ve her köşeye $r$'den $F$'nin yaylarıyla ulaşılabilir. Demek ki yaylar $r$'den uzaklaşır. @def:gmx-arborescence içinde ise köke doğru giderler. Bütün yayları ters çevirmek iki kavramı birbirine dönüştürür. Bunlardan toplam maliyeti en küçük olan birine **en küçük maliyetli köklü yönlü ağaç** (minimum-cost arborescence) denir.

Üçüncü koşulun yerine başka bir koşul konabilir. $F$, her $v \ne r$ köşesine tam olarak bir yayı giren ve $r$'ye hiçbir yayı girmeyen bir küme olsun. *O zaman $F$ ancak ve ancak döngü içermiyorsa bir köklü yönlü ağaçtır.* Bunu görmek için $v$'den $F$'nin yayları boyunca geri gidin. Döngü yoksa hiçbir köşe iki kez görünmez, dolayısıyla yürüyüş biter ve yalnızca $r$'de bitebilir. Bir döngü varsa, üzerindeki bir köşeden geri gitmek döngüden hiç çıkmaz ve $r$ döngünün üzerinde değildir.

::: algorithm alg:spst-edmonds-arborescence (Daraltma ile en ucuz köklü yönlü ağaç) {lean="none: checked by the Go tests"}
Girdi: $c$ gerçek maliyetleri olan bir $D$ yönlü çizgesi ve kendisinden her köşeye ulaşılabilen bir $r$ kökü.
1. Bütün ilmekleri ve $r$'ye giren bütün yayları silin. Her $v \ne r$ köşesi için $v$'ye giren bir en ucuz $a_v$ yayı seçin ve maliyeti $m(v)$ olsun.
2. Seçilen yaylar döngü içermiyorsa onları döndürün.
3. Aksi hâlde $W$, seçilen yayların oluşturduğu bir döngünün köşelerinin kümesi olsun. Her $a = (u, v)$ yayına $c'(a) = c(a) - m(v)$ maliyetini verin. İki ucu da $W$'de olan yayları silin ve $W$'yi bir $w$ köşesine daraltın.
4. Bu algoritmayla küçük yönlü çizgenin bir en ucuz $F'$ köklü yönlü ağacını bulun.
5. $w$'ye $F'$'nün tam olarak bir yayı girer. Bu yay $D$'de bir $v \in W$ köşesine girer. $F'$'nün yaylarını ve $u \in W \setminus \{v\}$ için $a_u$ yaylarını döndürün.
:::

5\. adım, programın aşağıdaki parçasıdır. `pos` listesi, küçük yönlü çizgenin yaylarından büyük olanınkilere geri götürür.

```go file=examples/C7/paths/arborescence.go region=expand
var out []int
entry := -1 // the vertex of the cycle that the arborescence of the contracted digraph enters
for _, j := range sub {
    out = append(out, pos[j])
    if v := arcs[pos[j]].To; cycle[v] {
        entry = v
    }
}
for v := range n {
    if cycle[v] && v != entry {
        out = append(out, in[v])
    }
}
```

::: theorem thm:spst-arborescence (En ucuz köklü yönlü ağaçlar) {lean="none: Mathlib has no weighted arborescences; checked by the Go tests"}
$D$; $n$ köşeli, $m$ yaylı ve $c$ gerçek maliyetleri olan bir yönlü çizge olsun ve her köşeye $r$'den ulaşılabilsin.

1. @alg:spst-edmonds-arborescence, $O(nm)$ adımda $r$ köklü bir en ucuz köklü yönlü ağaç döndürür.
2. Maliyetler negatif olmayan tam sayılarsa, bir köklü yönlü ağacın en küçük maliyeti, her $a$ yayının en çok $c(a)$ tanesine girdiği, boş olmayan $U \subseteq V \setminus \{r\}$ kümelerinin, tekrarlara izin verilerek alınan en büyük sayısıdır.
:::

::: proof
$F$ döndürülen küme olsun. $n$ üzerinden tümevarımla, $F$'nin bir köklü yönlü ağaç olduğunu ve boş olmayan $U \subseteq V \setminus \{r\}$ kümeleri için şu özellikleri taşıyan $y_U$ sayılarının var olduğunu gösteriyoruz.

- (a) $\lvert U \rvert \ge 2$ ise $y_U \ge 0$'dır. $c \ge 0$ ise bütün $y_U \ge 0$'dır. Maliyetler tam sayıysa $y_U$'lar da tam sayıdır.
- (b) İlmek olmayan ve $r$'ye girmeyen her $a$ yayı için, $a$'nın girdiği kümelerin $y_U$ sayılarının toplamı en çok $c(a)$'dır. $a \in F$ için toplam $c(a)$'ya eşittir.
- (c) $y_U \ne 0$ ise $U$'ya $F$'nin tam olarak bir yayı girer.

*Bu neden yeter?* $F''$ herhangi bir köklü yönlü ağaç olsun. $U$'ya $r$'den ulaşılabildiği için yaylarından en az biri $U$'ya girer; $U$ tek köşeliyse tam olarak biri girer. (b) ve (a) gereğince
$$ c(F'') \ge \sum_{a \in F''} \ \sum_{U : \, a \in \delta^-(U)} y_U = \sum_U y_U \lvert F'' \cap \delta^-(U) \rvert \ge \sum_U y_U . $$ {#eq:spst-arborescence-bound}
$F$ için, (b) ve (c) gereğince iki eşitsizlik de eşitliktir. Demek ki $F$ bir en ucuz köklü yönlü ağaçtır.

*Döngü yok.* Seçilen yaylar döngü içermiyorsa, gördüğümüz gibi $F$ bir köklü yönlü ağaçtır. $y_{\{v\}} = m(v)$ ve daha büyük kümeler için $y_U = 0$ alın. $v$'ye giren bir yay, tek köşeli kümeler arasında yalnızca $\{v\}$'ye girer ve maliyeti en az $m(v)$'dir. Demek ki (a), (b) ve (c) sağlanır.

*Bir döngü.* Küçük $D'$ yönlü çizgesinin her köşesine $r$'den ulaşılabilir. Tümevarım gereğince $F'$, $D'$'nün bir köklü yönlü ağacıdır ve $c' \ge 0$ maliyetleri için $y'$ sayıları vardır. (a) gereğince bütün $y'$ sayıları negatif değildir. Her $u \in W$ köşesine $F$'de tam olarak bir yay girer: $v$'de bu $F'$'den gelen yaydır, öbürlerinde $a_u$'dur. $r$'den başlayarak $F'$'nün bir yolunu izleyin. Yol $w$'ye girdiğinde aynı yay $D$'de $W$'ye $v$'de girer ve seçilen yaylar $v$'den döngü boyunca $W$'nin geri kalanına götürür. Demek ki her köşeye $F$'nin yaylarıyla ulaşılabilir ve $F$ bir köklü yönlü ağaçtır. $D'$'nün köşelerinden oluşan bir $U'$ kümesi, $D$'nin köşelerinden oluşan ve $w$'nin yerine $W$ konarak elde edilen bir $U$ kümesine karşılık gelir. Bu kümeler için $y_U = y'_{U'}$, öbürleri için 0 alın. Sonra her $v \ne r$ için $y_{\{v\}}$'ye $m(v)$ ekleyin.

Yalnızca tek köşeli kümelerin sayıları, o da yalnızca bir $m(v) < 0$ ise, negatif olabilir. Demek ki (a) sağlanır. (b) için $a = (u, v)$ olsun. İki uç da $W$'deyse $a$, $\{v\}$'ye girer ve sayısı olan başka hiçbir kümeye girmez; toplam $m(v) \le c(a)$'dır. $a$ seçilmişse toplam $c(a)$'ya eşittir. Uçların ikisi birden $W$'de değilse $a$, $D'$'nün bir yayıdır ve oradaki toplamı en çok $c'(a)$'dır. $D$'de $m(v)$ ekleriz, dolayısıyla toplam en çok $c'(a) + m(v) = c(a)$ olur; $a \in F'$ için eşitlik vardır. (c) için, tek köşeli kümelerde iddia açıktır. $F$'nin $F'$'de olmayan yaylarının iki ucu da $W$'dedir, dolayısıyla bir $U'$'ye karşılık gelen hiçbir $U$ kümesine girmezler. Demek ki $F$'nin $U$'ya giren yayları, $F'$'nün $U'$'ye giren yaylarıdır ve $y'_{U'} \ne 0$ ise tam olarak bir tanedir.

*Zaman.* $n - 1 \le m$ olduğundan, özyinelemeli çağrı dışında her tur $O(m)$ adım sürer. Her daraltma en az bir köşeyi kaldırır, dolayısıyla en çok $n$ tur vardır.

*Madde 2.* @thm:spst-cut-packing teoreminin ispatındaki gibi sayarız. $k$ küme verilmişse ve her yay bunların en çok $c(a)$ tanesine giriyorsa, her köklü yönlü ağacın her kümeye giren bir yayı vardır ve saymak, maliyetin en az $k$ olduğunu verir. Tersine, her $U$ kümesinden $y_U$ kopya alın. (b) gereğince her yay bunların en çok $c(a)$ tanesine girer. Bir ilmek ve $r$'ye giren bir yay hiçbirine girmez. Bunların sayısı $\sum_U y_U = c(F)$'dir.
:::

Örnekte sayılar $y_{\{1\}} = 3$, $y_{\{2\}} = 2$, $y_{\{3\}} = 1$, $y_{\{4\}} = 4$ ve $y_{\{1, 2, 3\}} = 4$'tür. $r \to 2$ yayı $\{2\}$ ve $\{1, 2, 3\}$ kümelerine girer ve $2 + 4 = 6$ onun maliyetidir. $r \to 1$ yayının toplamı $3 + 4 = 7 < 8$'dir. $4 \to 2$ yayının toplamı $2 + 4 = 6 < 8$, $r \to 4$ yayının toplamı $4 < 6$'dır. Hepsinin toplamı 14'tür.

Madde 2, Fulkerson'ın bir teoremidir [@fulkerson1974]. $c \ge 0$ için
$$ \min cx \quad \text{kısıtlar:} \quad x \ge 0, \quad x(\delta^-(U)) \ge 1 \ \ (\emptyset \ne U \subseteq V \setminus \{r\}) $$ {#eq:spst-directed-cuts}
programının optimal çözümlerinden birinin bir köklü yönlü ağaç olduğunu ve $y_U$ sayılarının bir dual çözüm olduğunu (@prop:pldy-duality) söyler. Bunu @sec:spst-cut-relaxation ile karşılaştırın; orada bir kesim bir ayrıttan bir birim ister ve değer, gerçeğin yarısından ancak biraz fazla olabilir. Bir çizgenin her ayrıtının yerine, maliyeti onunkine eşit iki yay koyun ve herhangi bir $r$ kökü seçin. O zaman en ucuz köklü yönlü ağacın maliyeti, en ucuz kapsayan ağacınkine eşittir ve @eq:spst-directed-cuts gevşetmesi kesindir. *Yayların yönü aralığı kapatır.*

::: pitfall pit:spst-prim (En ucuz sonraki yay yanlıştır)
Çizgelerde $r$'den başlayıp her seferinde o andaki ağaçtan çıkan en ucuz ayrıtı eklemek mümkündür. Yönlü çizgelerde bu başarısız olur. Maliyeti 2 olan $r \to a$, maliyeti 3 olan $r \to b$ ve maliyeti 0 olan $b \to a$ yaylarını alın. Kural önce $r \to a$ yayını alır ve 5 öder. $r \to b$ ve $b \to a$ yaylarının maliyeti ise 3'tür.
:::

$r$'den çıkan en kısa yollardan oluşan bir köklü yönlü ağaç yine başka bir şeydir. O, her bir yolu kısa yapar; bir en ucuz köklü yönlü ağaç ise yaylarının toplamını küçük yapar. Örnekte $r$'den 4'e giden yolun maliyeti, en ucuz köklü yönlü ağaçta $6 + 1 + 4 = 11$'dir ve $r \to 4$ yayının maliyeti 6'dır.

::: check chk:spst-arborescences
1. Örnekteki $4 \to 2$ yayının maliyeti 8 yerine 5 olsun. Bir en ucuz köklü yönlü ağaç ve $y_U$ sayılarını bulun.
2. Bir $v \ne r$ köşesine giren bütün yaylar 1 pahalanıyor. En küçük maliyet nasıl değişir? En ucuz köklü yönlü ağaçlar değişir mi?
3. İspat, iki ya da daha çok köşesi olan kümelerin sayılarının negatif olmadığını nerede kullanır?
:::
