---
title: NP-zor ve NP-tam problemler
source: content/D12-algorithms/11-np-reductions/05-npc-complete.md
source_hash: "70823207"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## NP içindeki en zor problemler

NP içindeki her problemin kendisine indirgendiği bir problem, en az onların hepsi kadar zordur.

::: definition def:npc-complete (NP-zor ve NP-tam)
Her $A \in \mathrm{NP}$ için $A \le_p B$ ise $B$ karar problemine **NP-zor** (NP-hard) denir. $B$ NP-zor ise ve $B \in \mathrm{NP}$ ise $B$'ye **NP-tam** (NP-complete) denir.
:::

::: lean def:npc-complete
:::

NP-zor bir problem NP içinde olmayabilir. Durma problemi, yani makineler ile üzerinde durdukları girdilerden oluşan ikililerin kümesi, NP-zordur ve karar verilebilir bile değildir (@exr:npc-halting). Bu terim, karar problemi olmayan problemler için de kullanılır: bir optimizasyon probleminin çözümü, polinom zamanlı ek işle NP-zor bir karar problemine karar verdiriyorsa bu optimizasyon problemi NP-zordur. Bu anlamda Bölüm 8'deki gezgin satıcı problemi NP-zordur.

::: theorem thm:npc-complete-in-p (P içindeki bir NP-tam problem) {lean="none: this library has only part 3, not the claim that P equals NP when one NP-complete problem is in P"}
$B$ NP-tam olsun.

1. $B \in \mathrm{P}$ ise $\mathrm{P} = \mathrm{NP}$ olur.
2. $B \le_p C$ ve $C \in \mathrm{NP}$ ise $C$ NP-tamdır.
3. Herhangi iki NP-tam problem birbirine indirgenir.
:::

::: proof
1. $A \in \mathrm{NP}$ olsun. O zaman $A \le_p B$ ve $B \in \mathrm{P}$ olduğundan @prop:npc-p-closed gereğince $A \in \mathrm{P}$ olur. Buradan $\mathrm{NP} \subseteq \mathrm{P}$ çıkar. Diğer kapsamayı @thm:npc-p-in-np verir.
2. $A \in \mathrm{NP}$ için $A \le_p B$ ve $B \le_p C$ olduğundan, @thm:npc-reduction-transitive gereğince $A \le_p C$ olur. Yani $C$ NP-zordur ve NP içindedir.
3. İkisinin her biri NP içindedir ve diğeri NP-zordur.
:::

Demek ki NP-tam problemler birlikte ayakta kalır ya da birlikte düşer. Bunlardan birinin polinom zamanlı bir algoritması varsa NP içindeki bütün problemlerin vardır. Birinin yoksa hiçbirinin yoktur. On yıllarca çabaya rağmen böyle bir algoritma bilinmiyor. NP-tamlık ispatının pratik anlamı budur: hızlı bir kesin algoritmanın bulunamayacağına dair güçlü bir kanıttır.

## NP-tamlık ispatı nasıl yürür

Yöntemi @thm:npc-complete-in-p içindeki 2. madde verir. Bir $C$ probleminin NP-tam olduğunu göstermek için:

1. Bir sertifika ve bir doğrulayıcıyla $C \in \mathrm{NP}$ olduğunu gösterin.
2. NP-tam olduğu bilinen bir $B$ problemi seçin.
3. $B$'nin örneklerinden $C$'nin örneklerine giden bir $f$ fonksiyonu verin ve bir makinenin onu polinom zamanda hesapladığını gösterin.
4. $B$'nin bir evet örneği olan $x$ için $f(x)$'in $C$'nin bir evet örneği olduğunu gösterin.
5. $C$'nin bir evet örneği olan $f(x)$'in, $B$'nin bir evet örneği olan $x$'ten geldiğini gösterin.

Yön önemlidir. Bilinen $B$ problemi yeni $C$ problemine indirgenir, tersi değil. $C$'den $B$'ye bir indirgeme yalnızca $C$'nin $B$'den daha zor olmadığını kanıtlar. Yöntem, ilk bir NP-tam problem ister; bu problemin NP-tam olduğu doğrudan tanımdan ispatlanmalıdır. Bunu 1971'de S. A. Cook Boole formüllerinin sağlanabilirliği için yaptı [@cook1971]. L. A. Levin de aynı sonucu Sovyetler Birliği'nde bağımsız olarak buldu ve 1973'te yayımladı [@levin1973]. R. M. Karp 1972'de indirgeme zincirleriyle 21 problemin NP-tam olduğunu ispatladı [@karp1972]. Bunların arasında CLIQUE, VERTEX-COVER, HAM-CYCLE ve SUBSET-SUM'ın bir biçimi vardır. Bölüm 12 bu yolu izler.

@prop:npc-independent-clique ve @prop:npc-cover-independent gereğince CLIQUE, INDEPENDENT-SET ve VERTEX-COVER indirgemeler altında denktir ve üçü de NP içindedir. Bunlardan biri NP-tam olunca diğer ikisi de NP-tam olur.

## Arama karar problemine indirgenir

Bir karar problemi yalnızca bir klik olup olmadığını sorar. Evet ya da hayır diye cevap veren bir algoritma, birkaç soru daha sorarak kliği de bulabilir.

::: algorithm alg:npc-search-clique (Bir karar yöntemiyle klik bulmak)
Girdi: köşeleri $1, \dots, n$ olan bir $G$ çizgesi, bir $k \ge 2$ sayısı ve $H$ çizgesinin $k$ köşeli bir klik içerip içermediğine karar veren bir $D(H, k)$ yöntemi.

1. eğer $D(G, k)$ yanlışsa: “yok” döndürün
2. $H = G$ olsun
3. $v = 1, \dots, n$ için:
4. $\quad$ $H'$, $H$'den $v$'deki bütün ayrıtların silinmesiyle elde edilen çizge olsun
5. $\quad$ eğer $D(H', k)$ doğruysa: $H = H'$ olsun
6. $H$'de ayrıtı olan köşeleri döndürün
:::

```go file=examples/D12/np/reduce.go region=search-clique
if !decide(g, k) {
    return nil
}
h := NewGraph(len(g), nil)
for u := range g {
    copy(h[u], g[u])
}
for v := range h { // try to delete v: remove all its edges
    row := append([]bool(nil), h[v]...)
    for u := range h {
        h[v][u], h[u][v] = false, false
    }
    if !decide(h, k) { // v is needed: put its edges back
        for u := range h {
            h[v][u], h[u][v] = row[u], row[u]
        }
    }
}
var c []int // the vertices that still have an edge form a k-clique
for v := range h {
    for u := range h {
        if h[v][u] {
            c = append(c, v)
            break
        }
    }
}
return c
```

::: theorem thm:npc-search-decision (Klik için arama karar problemine indirgenir) {lean="none: the statement counts the calls to a decision procedure, and this library has no model of such calls yet"}
@alg:npc-search-clique en çok $n + 1$ kez $D$'yi çağırır. $G$ çizgesi $k$ köşeli bir klik içeriyorsa algoritma bir tane döndürür. Dolayısıyla CLIQUE P içindeyse $k$ köşeli bir klik polinom zamanda bulunabilir.
:::

::: proof
Çağrılar, 1. satırdaki bir çağrı ve her $v$ için bir çağrıdır. $G$'nin $k$ köşeli bir klik içerdiğini varsayalım. Döngü, $H$'nin $k$ köşeli bir klik içerdiği değişmezini korur, çünkü $H$ yalnızca $D$'nin evet dediği bir $H'$ ile değişir. $H_{\text{son}}$ son çizge, $K$ de onun içindeki $k$ köşeli bir klik olsun.

$v$, $H_{\text{son}}$'de ayrıtı olan bir köşe olsun ve $H_v$, $v$'nin denendiği andaki çizge olsun. $v$'deki ayrıtlar korunduğundan $D(H_v', k)$ yanlıştı: $H_v$'nin $k$ köşeli her kliği $v$'yi içerir. Döngü yalnızca ayrıt sildiğinden $H_{\text{son}} \subseteq H_v$ olur ve $K$, $H_v$'nin bir kliğidir. Dolayısıyla $v \in K$ olur. Tersine, $k \ge 2$ olduğundan $K$'nin her köşesinin $K$ içinde bir ayrıtı vardır. Yani $H_{\text{son}}$'de ayrıtı olan köşeler, $K$'nin köşeleri ve yalnızca onlardır.

$D$ polinom zamanda çalışıyorsa algoritmanın tamamı da polinom zamanda çalışır, çünkü aynı büyüklükteki çizgeler üzerinde $n + 1$ çağrı yapar ve her silme $O(n)$ adım alır.
:::

@fig:npc-search çalışmayı gösteriyor. Aynı fikir bu bölümün diğer problemleri için de işler: sertifikanın parçalarını birer birer sabitleyin ve geri kalanın hâlâ tamamlanıp tamamlanamayacağını sorun. @exr:npc-search-ham bunu Hamilton döngülerine uygular. Böylece NP-tam problemlerde arama ve karar, bir polinom farkıyla aynı derecede zordur.

::: figure fig:npc-search {fig=d12-npc-search width=1.0}
012 ve 345 üçgenlerini içeren bir çizge üzerinde, $k = 3$ için @alg:npc-search-clique. Her panel, vurgu renginde gösterilen köşenin denenmesinden sonraki çizgeyi gösterir; silinen ayrıtlar noktalıdır. 0, 1 ya da 2 silinince yine bir üçgen kalır, bu yüzden bunların ayrıtları silinir. 3, 4 ya da 5 silinseydi hiç üçgen kalmazdı, bu yüzden bunların ayrıtları kalır. Son panel 345 kliğini gösterir.
:::

::: check chk:npc-complete
1. Bir $C$ problemi için $C \le_p \text{CLIQUE}$ olsun. Bu, $C$ hakkında ne gösterir?
2. @fig:npc-search içinde $D$'nin hangi çağrıları hayır cevabı verir? Aynı çizge üzerinde $k = 2$ için algoritma ne döndürür?
3. Büyüklük bilindikten sonra $O(n)$ kez $D$ çağırarak en büyük bir klik bulacak şekilde @alg:npc-search-clique algoritmasını değiştirin.
:::
