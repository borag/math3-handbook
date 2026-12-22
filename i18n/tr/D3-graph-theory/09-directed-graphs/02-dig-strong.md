---
title: Güçlü bağlantılılık
source: content/D3-graph-theory/09-directed-graphs/02-dig-strong.md
source_hash: "c54b1938"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizgede $u$ köşesi ancak ve ancak $v$ köşesi $u$'ya ulaşıyorsa $v$'ye ulaşır. Yönlü bir çizgede bu geçerli değildir ve bağlantılılık, yalnızca tek yönde birbirine ulaşan parçalara ayrılır.

## Güçlü bileşenler

::: definition def:dig-strongly-connected (Güçlü bağlantılı yönlü çizge)
Her köşesi diğer her köşesine ulaşan yönlü çizgeye **güçlü bağlantılı** (strongly connected) ya da [güçlü]{.idx} denir.
:::

::: lean def:dig-strongly-connected
:::

$u$ köşesi $v$ köşesine ulaşıyorsa ve $v$ köşesi $u$ köşesine ulaşıyorsa $u \sim v$ yazın. Bu bağıntı yansıyan ve simetriktir. Geçişkendir de, çünkü $u$ köşesinden $v$ köşesine ve $v$ köşesinden $w$ köşesine giden yollar, $u$ köşesinden $w$ köşesine bir yol içeren bir yürüyüş oluşturur. Yani $\sim$ bir denklik bağıntısıdır.

::: definition def:dig-strong-component (Güçlü bileşen)
$D$ yönlü çizgesinin **güçlü bileşen**leri (strong component), $D$'nin $\sim$ bağıntısının sınıflarıyla üretilmiş alt çizgeleridir.
:::

::: lean def:dig-strong-component
:::

Her güçlü bileşen güçlüdür. Bir sınıfın iki köşesi arasındaki bir yol sınıfın içinde kalır, çünkü yol üzerindeki her köşe iki uca da ulaşır ve iki uçtan da ulaşılır. Hiçbir yönlü döngü üzerinde olmayan bir köşe, tek başına bir güçlü bileşendir.

::: definition def:dig-condensation (Yoğunlaştırma)
$D$ yönlü çizgesinin **yoğunlaştırma**sı (condensation), $D$'nin her güçlü bileşeni için bir köşe içerir. $C \ne C'$ ise ve $D$'de $C$'nin bir köşesinden $C'$'nin bir köşesine bir yay varsa, $C$ bileşeninden $C'$ bileşenine bir yay vardır.
:::

::: lean def:dig-condensation
:::

::: theorem thm:dig-condensation (Yoğunlaştırma döngüsüzdür)
Her yönlü çizgenin yoğunlaştırması bir yönlü döngüsüz çizgedir.
:::

::: proof
Yoğunlaştırmada, $k \ge 2$ olmak üzere bir $C_1, C_2, \dots, C_k, C_1$ yönlü döngüsü olduğunu varsayalım. $u \in C_1$ ve $v \in C_2$ alın. $C_1$'den $C_2$'ye giden yay ve bileşenlerin içindeki yollar, $u$'dan $v$'ye bir yürüyüş verir. Döngü boyunca devam etmek, $v$'den $u$'ya geri dönen bir yürüyüş verir. Yani $u \sim v$ olur ve $C_1 = C_2$ çıkar, bu bir çelişkidir.
:::

::: lean thm:dig-condensation
:::

Yani her yönlü çizge, @fig:dig-condensation içindeki gibi, güçlü bileşenlerden oluşan bir yönlü döngüsüz çizgedir. @thm:dig-topological-order gereğince yoğunlaştırmanın, hiçbir yayın girmediği bir kaynak bileşeni ve hiçbir yayın çıkmadığı bir kuyu bileşeni vardır. Bir yönlü çizge ancak ve ancak yoğunlaştırmasının tek bir köşesi varsa güçlüdür.

::: figure fig:dig-condensation {fig=d3-dig-condensation width=0.9}
Solda: dokuz köşeli bir yönlü çizge ve gölgelenmiş üç güçlü bileşeni. Sağda: her bileşen için bir köşe içeren yoğunlaştırması. $A$ bileşeni bir kaynak, $C$ bir kuyudur.
:::

## Tarjan algoritması

R. Tarjan 1972'de güçlü bileşenleri tek bir derinlik öncelikli aramayla buldu [@tarjan1972]. Yönlü bir çizgede derinlik öncelikli arama D1'deki gibi çalışır (@alg:dfs), ama yayları yalnızca ileriye doğru, kuyruktan başa doğru izler. Köşeleri, aramanın onlara ilk ulaştığı sırayla $1, 2, \dots$ diye numaralayın ve bu numaraya $\operatorname{index}(v)$ deyin. Arama ayrıca, ulaştığı ama henüz bir bileşene koymadığı köşelerden oluşan bir yığın tutar.

::: algorithm alg:dig-tarjan (Derinlik öncelikli aramayla güçlü bileşenler)
Girdi: bir $D$ yönlü çizgesi. Henüz ulaşılmamış her $v$ köşesi için $\operatorname{visit}(v)$ çağırın:

1. $v$'ye sıradaki indeksi verin, $\operatorname{low}(v) = \operatorname{index}(v)$ yapın ve $v$'yi yığına itin
2. her $vw$ yayı için: $w$ henüz ulaşılmamışsa $\operatorname{visit}(w)$ çağırın ve $\operatorname{low}(v) = \min(\operatorname{low}(v), \operatorname{low}(w))$ yapın; aksi hâlde $w$ yığındaysa $\operatorname{low}(v) = \min(\operatorname{low}(v), \operatorname{index}(w))$ yapın
3. $\operatorname{low}(v) = \operatorname{index}(v)$ ise: yığını $v$'ye kadar ($v$ dâhil) boşaltın ve çıkarılan köşeleri bir güçlü bileşen olarak çıktı verin
:::

$\operatorname{low}(v)$ sayısı, aramanın $v$'nin altındaki köşelerden, yığındaki bir köşeye giden tek bir yayla görebildiği en küçük indekstir. Arama, bir $C$ güçlü bileşeninin köşelerine ilk kez onlardan birinde ulaşır. Bu köşeye $C$'nin [kök]{.idx}ü diyoruz. Kök $r$ için $\operatorname{visit}(r)$ çalışırken, $C$'nin her diğer köşesine $r$'den, henüz ulaşılmamış köşeler üzerinden ulaşılabilir. Yani $C$'nin her köşesine $\operatorname{visit}(r)$ içinde, arama ağacında $r$'nin soyundan gelen bir köşe olarak ulaşılır.

::: proposition prop:dig-tarjan (Tarjan algoritması doğrudur) {lean="none: a statement about Tarjan's algorithm, and Mathlib has no model of it"}
3\. adım, $D$'nin güçlü bileşenlerini ve yalnızca onları çıktı olarak verir. Bir $v$ köşesi ancak ve ancak kendi bileşeninin kökü ise bir bileşenin son köşesi olarak yığından çıkarılır ve onunla birlikte çıkarılan köşeler bileşenin diğer köşeleridir.
:::

::: proof
Çağrıların 3. adıma ulaşma sırası üzerinden tümevarım kullanırız ve önceki çağrılar için önermenin geçerli olduğunu varsayarız. O zaman yığındaki her $u$ köşesi, kökü henüz bitmemiş bir çağrıda olan bir bileşendedir. Gerçekten de kökün çağrısı bitmiş olsaydı, bütün bileşeni $u$ ile birlikte çıkarmış olurdu.

$\operatorname{visit}(v)$ 3. adıma ulaşsın. Önce $v$ kök olmasın ve $r$ onun bileşeninin kökü olsun. $r$, $v$'den önce ulaşıldığı için $v$'den $r$'ye giden bir yol, $v$'nin alt ağacından çıkar. $xw$, bu yolun alt ağaçtan çıkan ilk yayı olsun. O zaman $w$'ye $v$'den önce ulaşılmıştır, çünkü $x$'ten ilk kez ulaşılan bir köşe $x$'in altında yer alır. Ayrıca $w$, $r$'ye ulaştığı için $v$'nin bileşenindedir. Bu bileşen henüz çıktı olarak verilmemiştir, yani $w$ yığındadır. Böylece $\operatorname{low}(v) \le \operatorname{index}(w) < \operatorname{index}(v)$ olur ve 3. adım bir şey yapmaz.

Şimdi $v$, kendi $C$ bileşeninin kökü olsun. $x$, $v$'nin altında olmak üzere bir $xw$ yayının, $\operatorname{index}(w) < \operatorname{index}(v)$ olan ve yığında bulunan bir $w$ köşesinde bittiğini varsayalım. $w$'nin bileşeninin kökü $r'$, henüz bitmemiş bir çağrıdadır. Dolayısıyla $r'$ ağaçta $v$'nin üstündedir ve $r'$, $v$'ye ulaşır. Ayrıca $v$, $w$'ye ve $w$, $r'$'ye ulaşır. Yani $r'$, $C$'nin içindedir. Bu, $v$'nin kök seçilmesiyle çelişir. Demek ki $\operatorname{low}(v) = \operatorname{index}(v)$ olur ve 3. adım yığını boşaltır. Yığında $v$'nin üstünde olan köşelere $\operatorname{visit}(v)$ içinde ulaşılmıştır. Böyle bir $u$ köşesinin bileşeninin kökü, henüz bitmemiş bir çağrıdadır, dolayısıyla ya $v$'dir ya da $v$'nin üstündedir. $v$'nin üstündeyse $v$'ye ulaşır ve $v$ de $u$'ya ulaşır, bu yüzden $C$'nin içindedir, bu da yine imkânsızdır. Yani çıkarılan köşeler $C$'dedir. Tersine, $C$'nin her köşesine $\operatorname{visit}(v)$ içinde ulaşılmıştır ve henüz çıktı olarak verilmemiştir, bu yüzden $v$ ile birlikte çıkarılır.
:::

Arama her yaya bir kez bakar, bu yüzden Tarjan algoritması $n + m$ ile orantılı sürede çalışır. Kuyu bileşenlerini önce verir: $C$ çıkarıldığında, $C$'den çıkan bir yayın girdiği her bileşen zaten çıktı olarak verilmiştir. Bu yüzden çıktı sırasının tersi, yoğunlaştırmanın bir topolojik sırasıdır. `examples/D3/digraph` içinde `Strong` fonksiyonu bileşenleri çıktı sırasına göre numaralar.

```go file=examples/D3/digraph/digraph.go region=tarjan
var visit func(v int)
visit = func(v int) {
    t++
    index[v], low[v] = t, t
    stack = append(stack, v)
    onStack[v] = true
    for _, w := range out[v] {
        if index[w] == 0 {
            visit(w)
            low[v] = min(low[v], low[w])
        } else if onStack[w] { // w is in a component that is not finished
            low[v] = min(low[v], index[w])
        }
    }
    if low[v] == index[v] { // v is the first vertex of its component: pop the component
        for {
            w := stack[len(stack)-1]
            stack = stack[:len(stack)-1]
            onStack[w] = false
            comp[w] = k
            if w == v {
                break
            }
        }
        k++
    }
}
```

Test, sonucu ulaşılabilirlikle karşılaştırır: $u$ ve $v$ ancak ve ancak $u$'dan başlayan bir arama $v$'ye, $v$'den başlayan bir arama da $u$'ya ulaşıyorsa aynı numarayı alır.

## Güçlü yönlendirmeler

Bir kentin yolları iki yönlüdür. Hepsini tek yönlü yapıp yine de her yerden her yere gidebilir miyiz? H. E. Robbins bunu 1939'da yanıtladı [@robbins1939].

::: definition def:dig-strong-orientation (Güçlü yönlendirme)
$G$ çizgesinin **güçlü yönlendirme**si (strong orientation), $G$'nin güçlü bağlantılı olan bir yönlendirmesidir (@def:lcol-orientation).
:::

::: lean def:dig-strong-orientation
:::

::: theorem thm:dig-robbins (Robbins teoremi) {lean="none: the Digraph library of Mathlib has no walks and no strong connectivity"}
En az iki köşeli bir çizgenin ancak ve ancak 2-ayrıt-bağlantılı ise bir güçlü yönlendirmesi vardır.
:::

::: proof
$G$'nin bir $D$ güçlü yönlendirmesi olsun. O zaman $G$ bağlantılıdır. $uv$ bir ayrıt olsun ve $D$'de $u$'dan $v$'ye yönlendirilmiş olsun. O zaman $D$'de $v$'den $u$'ya giden ve $uv$ yayını kullanmayan bir yönlü yol vardır. Yani $G - uv$ hâlâ bağlantılıdır ve $G$'nin köprüsü yoktur.

Tersine, $G$ 2-ayrıt-bağlantılı olsun. @thm:kcon-closed-ears gereğince $G$'nin, $P_0$ bir döngü olmak üzere, $P_0, P_1, \dots, P_k$ kapalı kulak ayrışımı vardır. $P_0$'ı döngü boyunca yönlendirin. Sonraki her kulağı bir uçtan diğerine giden yönlü bir yol olarak, her kapalı kulağı da kendi döngüsü boyunca yönlendirin. $H$, şimdiye kadar yönlendirilmiş parçaların birleşimi olsun ve $H$'nin güçlü olduğunu varsayalım. $a$'dan $b$'ye giden bir $P$ kulağı yeni iç köşeler ekler. Bunların her birine $a$'dan $P$ boyunca ulaşılır ve her biri $b$'ye $P$ boyunca ulaşır, bu yüzden $H \cup P$ güçlüdür. $a$ köşesindeki kapalı bir kulak, $b = a$ alınarak aynı biçimde çalışır. Sonunda $G$'nin tamamı yönlendirilmiş olur ve yönlendirme güçlüdür.
:::

@fig:dig-robbins ispatın iş başında olduğunu gösteriyor. Derinlik öncelikli arama ikinci bir ispat ve hızlı bir algoritma verir: her ağaç ayrıtını kökten uzağa, her diğer ayrıtı köke doğru yönlendirin. `examples/D3/digraph` içindeki `Orient` fonksiyonu bunu yapar ve @exr:dig-robbins-dfs alıştırması ispatı ister.

::: figure fig:dig-robbins {fig=d3-dig-robbins width=0.8}
Kulak kulak kurulan bir güçlü yönlendirme. $P_0$ döngüsü boyunca yönlendirilir, $a$'dan $b$'ye giden $P_1$ kulağı yönlü bir yol olarak, $c$'deki $P_2$ kapalı kulağı kendi döngüsü boyunca yönlendirilir. Renkler üç parçayı gösterir.
:::

::: check chk:dig-strong
1. Yaylar $12$, $23$, $31$, $34$, $45$, $54$ ve $56$'dır. Güçlü bileşenleri ve yoğunlaştırmayı bulun.
2. Bir yönlü çizgenin ancak ve ancak $\varnothing \ne X \ne V$ olan her $X$ kümesinden çıkan bir yay varsa güçlü olduğunu gösterin.
3. $K_4$ ve $K_{2,3}$ çizgeleriyle $P_4$ yolundan hangilerinin güçlü yönlendirmesi vardır?
:::
