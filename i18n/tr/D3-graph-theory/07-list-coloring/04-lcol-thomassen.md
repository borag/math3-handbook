---
title: Thomassen teoremi
source: content/D3-graph-theory/07-list-coloring/04-lcol-thomassen.md
source_hash: "bd887f06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 her düzlemsel çizgenin 5-boyanabilir olduğunu ispatladı (@thm:five-color). İspat bir Kempe zincirini yeniden boyadı ve bu tür bir yeniden boyama her yerde aynı renkleri ister. Listelerle bu yöntem çöker. Thomassen 1994'te yeniden boyama gerektirmeyen, tümevarıma dayanan bir ispat buldu [@thomassen1994]. Hilesi daha güçlü bir önermeyi ispatlamaktır. Bu önermenin ek koşulları tümevarımı işler hâle getirir.

## Yakın üçgenlemeler

D1'deki gibi düzlem çizgelerini kullanırız (@def:plane-graph, @def:face). Ayrıca Bölüm 12'nin tam olarak açıkladığı bazı olgulardan yararlanırız. En az üç köşeli her basit düzlem çizgesi, bir düzlem üçgenlemesinin kapsayan alt çizgesidir. Düzlem üçgenlemesi, her yüzü bir üçgenle sınırlanan basit bir düzlem çizgesidir. Bir düzlem çizgesinin döngüsü kapalı bir çokgen ya da eğridir ve Jordan eğri teoremine (@thm:col-jordan) göre bir içi ve bir dışı vardır.

::: definition def:lcol-near-triangulation (Yakın üçgenleme) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
En az üç köşeli ve dış yüz dışındaki her yüzü bir üçgenle sınırlanan bir düzlem çizgesine **yakın üçgenleme** (near-triangulation) denir. Dış yüzü bir $C$ döngüsüyle sınırlanmalıdır. Bu döngüye [dış döngü]{.idx} denir. $C$ üzerinde olmayan köşeler iç köşelerdir. $C$'nin [kiriş]{.idx}i, $C$'nin iki köşesini birleştiren ve $C$'nin ayrıtı olmayan bir ayrıttır.
:::

Düzlem üçgenlemesi, dış döngüsü bir üçgen olan bir yakın üçgenlemedir. @fig:lcol-near-triangulation, dış döngüsünde yedi köşe ve üç iç köşe bulunan bir yakın üçgenlemeyi gösteriyor. Bir kirişi vardır.

::: figure fig:lcol-near-triangulation {fig=d3-lcol-near-triangulation width=0.42}
Bir yakın üçgenleme. $v_1 v_2 \dots v_7$ dış döngüsü kalındır, iç köşeler $a$, $b$ ve $c$'dir ve her iç yüz bir üçgendir. $v_1$ ve $v_2$ köşelerinin renkleri belirlenmiştir. Kesikli $v_3 v_6$ ayrıtı bir kiriştir.
:::

Tümevarım, Jordan eğri teoreminden çıkan iki olguyu kullanır. Bunları tam ispat vermeden kullanırız.

1. Bir $xy$ kirişi $C$'nin içinde yer alır. $C$'yi $x$'ten $y$'ye giden iki yola ayırır ve her yol $xy$ ile bir döngü oluşturur. $G$'nin bu iki döngünün üzerindeki ve içindeki kısmı bir yakın üçgenlemedir. İki kısım yalnızca $x$, $y$ ve $xy$ ayrıtını paylaşır ve bir kısmın geri kalanını öbür kısmın geri kalanına bağlayan hiçbir ayrıt yoktur.
2. $C$'nin kirişi olmasın ve $w$, $C$ üzerinde komşuları $p$ ve $q$ olan bir köşe olsun. O zaman $w$'nin komşuları, $w$ çevresindeki sıralarıyla $p, u_1, \dots, u_m, q$ biçimindedir. Burada $u_i$ iç köşelerdir ve ardışık olanlar komşudur, çünkü $w$'deki ve $C$'nin içindeki yüzler üçgendir. $G$'nin üçten çok köşesi varsa $G - w$ çizgesi bir yakın üçgenlemedir ve dış döngüsü, $C$'de $w$'nin yerine $p u_1 \dots u_m q$ yolunun konmasıyla elde edilir.

## Daha güçlü önerme

::: theorem thm:lcol-thomassen (Thomassen teoremi) {lean="none: needs the faces of plane graphs, which Mathlib does not have"}
$G$, dış döngüsü $C = v_1 v_2 \dots v_k$ olan bir yakın üçgenleme olsun. $L$ şu özelliklere sahip bir liste ataması olsun:

- $v_1$ ve $v_2$ köşelerinin $\alpha$ ve $\beta$ gibi farklı renkleri belirlenmiştir;
- $C$'nin diğer her $v$ köşesi için $|L(v)| \ge 3$;
- her iç $v$ köşesi için $|L(v)| \ge 5$.

O zaman $v_1$ ve $v_2$'nin renkleri $G$'nin bir $L$-boyamasına genişletilebilir.
:::

::: proof
$G$'nin köşe sayısı $n$ üzerinde tümevarım kullanırız. $n = 3$ ise $G$, $v_1 v_2 v_3$ üçgenidir. $v_3$'ün listesinde en az üç renk vardır, bu yüzden $\alpha$ ve $\beta$ dışında bir rengi vardır.

$n \ge 4$ olsun. İki durum vardır.

**Durum 1: $C$'nin bir $xy$ kirişi var.** Kiriş, 1. olguya göre $G$'yi iki yakın üçgenlemeye ayırır. Dış döngüsü $v_1 v_2$ ayrıtını içeren kısım $G_1$, öbürü $G_2$ olsun (@fig:lcol-thomassen-chord). Her kısım $C$'nin bir köşesini içermez, bu yüzden her birinin köşe sayısı $G$'nin köşe sayısından azdır. $G_1$ kısmı teoremin koşullarını sağlar: dış döngüsü $C$'nin köşelerinden oluşur ve $v_1 v_2$'yi içerir, iç köşeleri de $G$'nin iç köşeleridir. Tümevarımla, $v_1$ ve $v_2$'nin renkleri $G_1$'in bir $L$-boyaması olan $c_1$'e genişletilebilir. Şimdi $x$ ve $y$ köşelerinin $c_1(x) \ne c_1(y)$ renkleri vardır ve bunlar $G_2$'nin dış döngüsünde komşudur. Dolayısıyla $x$ ve $y$ köşeleri $v_1$ ve $v_2$'nin yerine konunca $G_2$ de koşulları sağlar. Tümevarımla $G_2$'nin, $x$ ve $y$'de $c_1$ ile uyuşan bir $L$-boyaması $c_2$ vardır. İki kısım yalnızca $x$ ve $y$'yi paylaşır ve $G_1$'in geri kalanını $G_2$'nin geri kalanına bağlayan hiçbir ayrıt yoktur. Böylece $c_1$ ve $c_2$ birlikte $G$'nin bir $L$-boyamasını oluşturur.

**Durum 2: $C$'nin kirişi yok.** $v_1$'in $C$ üzerindeki $v_2$ dışındaki komşusu olan $v_k$'ye bakın. 2. olguya göre komşuları sırayla $v_1, u_1, \dots, u_m, v_{k-1}$'dir ve $u_i$ iç köşelerdir. $G' = G - v_k$ çizgesi, dış döngüsü şu olan bir yakın üçgenlemedir:
$$ C' = v_1 v_2 \dots v_{k-1} u_m \dots u_1 . $$
$v_k$'nin listesinde en az üç renk vardır, bu yüzden $\alpha$ dışında iki rengi, $\gamma$ ve $\delta$ vardır. Bunları $v_k$ için saklarız. $G'$ üzerinde yeni listeler tanımlayın: $i = 1, \dots, m$ için $L'(u_i) = L(u_i) \setminus \{\gamma, \delta\}$ ve diğer bütün köşeler için $L'(v) = L(v)$. $u_i$ köşeleri $G$'nin iç köşeleridir, bu yüzden $|L'(u_i)| \ge 5 - 2 = 3$. Şimdi $L'$ ile $G'$ teoremin koşullarını sağlar. $v_1$ ve $v_2$ renklerini korur ve $C'$ köşelerinin listelerinin boyutu en az 3'tür. $G'$'nün iç köşeleri, eski listeleriyle $G$'nin iç köşeleridir. Tümevarımla $G'$'nün bir $L'$-boyaması $c'$ vardır.

Geriye $v_k$'yi boyamak kalır. Komşuları şunlardır: rengi $\alpha \notin \{\gamma, \delta\}$ olan $v_1$, renkleri $\gamma$ ya da $\delta$ olmayan $u_i$ köşeleri ve tek bir rengi olan $v_{k-1}$. Böylece $v_{k-1}$, $\gamma$ ve $\delta$'dan en çok birini engeller ve $v_k$ ötekini alır. @fig:lcol-thomassen-no-chord bu durumu gösteriyor.
:::

::: figure fig:lcol-thomassen-chord {fig=d3-lcol-thomassen-chord width=0.8}
İspatın 1. durumu, @fig:lcol-near-triangulation içindeki yakın üçgenleme için. Solda: $v_3 v_6$ kirişinin altındaki $G_1$ kısmı $v_1 v_2$'yi içerir ve tümevarım önce onu boyar. Sağda: kirişin üstündeki $G_2$ kısmı, $v_3$ ve $v_6$ artık boyalı olarak, $v_3$ ve $v_6$ köşeleri $v_1$ ve $v_2$'nin yerinde olmak üzere bütün çizgenin rolünü oynar.
:::

::: figure fig:lcol-thomassen-no-chord {fig=d3-lcol-thomassen-no-chord width=0.8}
İspatın 2. durumu. Solda: dış döngünün kirişi yoktur ve $v_k$'nin komşuları $v_1, u_1, u_2, u_3, v_{k-1}$'dir. İç köşelere giden ayrıtlar kesiklidir. Sağda: dış döngüsü $u_1, u_2, u_3$ üzerinden geçen $G - v_k$. Bu köşeler, $v_k$'nin sakladığı $\gamma, \delta$ renklerini yitirir, bu yüzden listelerinin boyutu en az 3'tür.
:::

Tümevarım işler, çünkü önerme istediğimiz sonuçtan daha güçlüdür. 2. durumda $u_i$ köşeleri boyutu 3 olan listelerle dış döngüye geçer. 1. durumda ikinci kısım iki boyalı köşeyle başlar. Her yerde boyutu 5 olan listeleri öngören bir önerme bu adımların hiçbirine dayanamazdı.

::: theorem thm:lcol-five-choosable (Düzlemsel çizgeler 5-seçilebilirdir) {lean="none: rests on Thomassen's theorem on near-triangulations"}
Her düzlemsel çizge 5-seçilebilirdir.
:::

::: proof
$G$ düzlemsel olsun ve listelerin boyutu 5 olsun. En çok iki köşeli bir çizge bu listelerden boyanabilir, bu yüzden $G$'nin en az üç köşesi olsun. $G$'yi düzlemde çizin ve bir $T$ düzlem üçgenlemesi olana kadar ayrıt ekleyin. Dış yüzü $v_1 v_2 v_3$ üçgenidir, yani $T$ bir yakın üçgenlemedir. $v_1$'e listesinden bir $\alpha$ rengi, $v_2$'ye listesinden $\beta \ne \alpha$ rengi verin. Diğer bütün listelerin boyutu 5'tir, bu yüzden @thm:lcol-thomassen, $T$'nin bir $L$-boyamasını verir. Bu, daha az ayrıtı olan $G$'nin de bir $L$-boyamasıdır.
:::

Bütün listeler $\{1, \dots, 5\}$ olduğunda bu, D1'deki beş renk teoreminin yeni bir ispatıdır.

## Algoritma

İspat özyinelemeli bir algoritmadır. Program düzlem çizgesini bir [döndürme sistemi]{.idx} olarak ister: her köşe için komşularının o köşe çevresindeki döngüsel sırayla listesi. Bölüm 12 döndürme sistemlerini inceler. Burada bunlar, 2. durumdaki $v_1, u_1, \dots, u_m, v_{k-1}$ sırasını verir.

::: algorithm alg:lcol-thomassen (Thomassen tümevarımı)
Girdi: döndürme sistemiyle bir yakın üçgenleme, $v_1 \dots v_k$ dış döngüsü, @thm:lcol-thomassen içindeki gibi listeler ve $v_1$ ile $v_2$'nin renkleri.

1. $G$ bir üçgense $v_3$'e listesinden $v_1$ ve $v_2$'nin renklerinden farklı bir renk verin ve durun
2. $C$'nin bir $xy$ kirişi varsa $G$'yi onun boyunca ayırın; önce $v_1 v_2$'li kısmı, sonra öteki kısmı, $x$ ve $y$ boyalı iki köşesi olacak biçimde çözün
3. aksi hâlde $v_k$'nin $v_1, u_1, \dots, u_m, v_{k-1}$ komşularını döndürmeden okuyun, $L(v_k) \setminus \{c(v_1)\}$ kümesinden $\gamma, \delta$ gibi iki rengi saklayın, bunları $u_i$ köşelerinin listelerinden çıkarın ve $G - v_k$ çizgesini $v_1 \dots v_{k-1} u_m \dots u_1$ dış döngüsüyle çözün
4. $v_k$'ye $\gamma, \delta$ renklerinden $v_{k-1}$'de olmayanı verin
:::

`examples/D3/listcolor` içinde `Thomassen` fonksiyonu bu algoritmayı çalıştırır. Geçerli kısmın köşelerini canlı diye işaretler ve bir kirişin kısmını, $x$ ya da $y$ üzerinden geçmeyen bir aramayla bulur. 2. durumu $v_k$ köşesindeki döndürmeden okur:

```go file=examples/D3/listcolor/listcolor.go region=nochord
v1, vk, vk1 := outer[0], outer[k-1], outer[k-2]
var ring []int // the alive neighbours of vk in their cyclic order, starting at v1
r := rot[vk]
at := 0
for i, x := range r {
    if x == v1 {
        at = i
    }
}
for i := range r {
    if x := r[(at+i)%len(r)]; alive[x] {
        ring = append(ring, x)
    }
}
if ring[1] == vk1 { // the inner neighbours lie on the other side
    ring = append([]int{v1}, reverse(ring[1:])...)
}
inner := ring[1 : len(ring)-1]  // u_1, ..., u_m from v1 to v_{k-1}
ab := without(L[vk], c[v1])[:2] // two colors of vk kept in reserve
L2 := append([][]int(nil), L...)
for _, u := range inner {
    L2[u] = without(L[u], ab...)
}
alive[vk] = false
thomassen(g, rot, alive, append(append([]int{}, outer[:k-1]...), reverse(inner)...), L2, c)
alive[vk] = true
c[vk] = ab[0]
for _, w := range g.Neighbors(vk) {
    if alive[w] && c[w] == ab[0] {
        c[vk] = ab[1] // at most one neighbour, v_{k-1}, can have a color in ab
    }
}
```

Testler, döndürmeleriyle birlikte rastgele düzlem üçgenlemeleri kurar, dış döngüyü uzatmak için bazı dış köşeleri çıkarır ve sonucu boyutları 3 ve 5 olan rastgele listeler için kontrol eder. Her adım bir köşeyi çıkarır ya da kısım üzerinde bir aramadan sonra çizgeyi ayırır, bu yüzden çalışma süresi $O(n^2)$'dir.

::: check chk:lcol-thomassen
1. İspatın 2. durumunda $\gamma$ ve $\delta$ neden $v_1$'in renginden farklı olmalı ama $v_{k-1}$'in renginden farklı olmak zorunda değil?
2. Teorem neden $v_1$ ve $v_2$'nin komşu olmasını ister?
3. İspatı $W_4$ tekerleği üzerinde elle yürütün: $v_1 v_2 v_3 v_4$ 4-döngüsü ve bir $z$ merkezi olsun. $v_1, v_2$ köşelerinin renkleri 1 ve 2 olsun, $v_3, v_4$ köşelerinin listesi $\{1, 2, 3\}$ olsun ve $z$'nin listesi $\{1, 2, 3, 4, 5\}$ olsun.
:::
