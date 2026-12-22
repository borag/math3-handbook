---
title: Blueprint'ler
source: content/F4-formal-mathematics/10-large-projects/02-blue-blueprint.md
source_hash: "f7f6a89c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 9.1, bir bölümün önermelerini bir çizge olarak çizdi ve tek bir dosya için bir sıra seçti. Çok kişinin çalıştığı bir proje de aynı çizgeye ihtiyaç duyar. Ancak bu çizge, hepsinin okuyup değiştirebileceği bir biçimde olmalı ve her an nelerin bittiğini göstermelidir. Bu biçim blueprint'tir.

## Blueprint'ler ve bağımlılık çizgeleri

::: definition def:blue-blueprint (Blueprint) {lean="none: a document about a Lean project, not a Lean object"}
Bir biçimselleştirmenin işini düğümlere bölen, matematik dilinde yazılmış bir metne o biçimselleştirmenin **blueprint**'i denir. Her düğüm, etiketi olan bir tanım ya da önermedir. Bir düğüm, onu biçimselleştiren Lean adlarını, önermesinin kullandığı düğümlerin etiketlerini ve ispatının kullandığı düğümlerin etiketlerini verir. Bir düğüm iki işaret taşıyabilir: biri önermesi Lean'de olduğunda, öbürü ispatı Lean'de olduğunda.
:::

Blueprint, ispatları bir derginin basacağından daha fazla sayıda kısa lemmaya bölünmüş bir makaledir. Her lemma, bir kişinin birkaç günde yapabileceği kadar küçük olmalıdır. Blueprint, Lean kodundan önce yazılır ve iş sürerken değişir.

::: definition def:blue-dependency-graph (Bağımlılık çizgesi) {lean="none: a graph built from a document, not a Lean object"}
Bir blueprint'in **bağımlılık çizgesi** (dependency graph), köşeleri düğümler olan ve $v$'nin önermesi ya da ispatı $u$'yu kullandığında $u$'dan $v$'ye bir yay bulunan yönlü çizgedir. Bir blueprint yalnızca bağımlılık çizgesinde yönlü döngü yoksa sağlamdır.
:::

Bir döngü, bir düğümün başka düğümlerden oluşan bir zincir yoluyla kendi ispatında kullanıldığı anlamına gelirdi. D3'ten (@def:dig-topological-order) hatırlayın: döngüsü olmayan bir yönlü çizgenin topolojik sırası vardır. Bu sıra, köşelerinin her yayın ileri gittiği bir sıralamasıdır. Burada böyle bir sıra, her düğümü kullandığı bütün düğümlerden sonra listeler. Bir kişi bütün projeyi bu sırayla yapabilirdi ve projenin dosyaları da bu sırayı izleyebilir.

## Bir düğümün durumları

Bu bölümde bir düğüm dört durumdan birindedir. İspatı Lean'deyse düğüm *ispatlıdır*. İspatlı değilse ve kullandığı bütün düğümler ispatlıysa, önermesi Lean'de olsun olmasın, düğüm *hazırdır*. Hazır değilse ama önermesi Lean'deyse düğüm *yazılıdır*. Bunların dışında düğüm *bekler*. @fig:blue-colours içindeki resim dört durumu bu kitabın renkleriyle gösterir.

::: figure fig:blue-colours {fig=f4-blue-colours width=1.0}
Bir düğümün dört durumu. Gri: düğüm, kullandığı düğümleri bekliyor. Mavi: kullandığı bütün düğümler ispatlı, bu yüzden düğüm üzerindeki çalışma başlayabilir. Turkuaz çerçeve: önermesi Lean'de ama hazır değil. Turkuaz dolgu: ispatı Lean'de.
:::

Patrick Massot'un `leanblueprint` aracı, bir LaTeX dosyasından blueprint üretir [@massot2021]. `leanblueprint web` komutu çizgeli bir web sayfası, `leanblueprint pdf` komutu bir PDF üretir. `leanblueprint checkdecls` komutu ise blueprint'teki her Lean adının var olduğunu kontrol eder. LaTeX dosyasında bir düğüm, birkaç ek komutu olan bir teoremdir. İşte F1'in bir blueprint'indeki Öklid lemması düğümü (@thm:euclid-lemma).

```latex
\begin{lemma}[Euclid's lemma]\label{thm:euclid-lemma}
  \lean{Nat.Prime.dvd_mul} \leanok \uses{def:prime}
  If a prime $p$ divides $ab$, then $p \mid a$ or $p \mid b$.
\end{lemma}
\begin{proof}
  \leanok \uses{lem:div-coprime-divides}
  If $p \nmid a$, then $p$ and $a$ are coprime. Cancel $a$.
\end{proof}
```

`\lean` komutu Lean bildiriminin adını verir. Önermedeki `\leanok`, önermenin Lean'de olduğunu, ispattaki `\leanok` ise ispatın Lean'de olduğunu söyler. `\uses` komutu düğüme gelen yayları listeler. `leanblueprint` çizgesinin bizimkinden daha çok rengi vardır. Asıl farkı şudur: ispatın kullandığı düğümler ispatlı değil, *yazılı* olduğunda ispatı hazır sayar. Lean'de ispatı hâlâ `sorry` olan bir lemmayı kullanabilirsiniz, bu yüzden bir ispat üzerindeki çalışma, altındaki lemmalar bitmeden başlayabilir.

## Sınır

Hazır düğümler işin sınırını oluşturur. İki hazır düğüm birbirini asla kullanmaz, bu yüzden iki kişi onlar üzerinde aynı anda çalışabilir. Yapılacak iş kaldığı sürece sınır asla boş olmaz.

::: proposition prop:blue-ready-nodes (Hazır düğümler) {lean="none: a fact about finite graphs; Exercise exr:blue-ready-lean formalizes it"}
$G$ döngüsü olmayan sonlu bir yönlü çizge olsun ve $D$, bitmiş düğümlerden oluşan bir köşe kümesi olsun. Bir köşe, $D$ içinde değilse ve bütün öncülleri $D$ içindeyse hazırdır. O zaman hiçbir yay iki hazır köşeyi birleştirmez. $D$ bütün köşe kümesi değilse hazır bir köşe vardır.
:::

::: proof
$u \to v$ bir yay ve $v$ hazırsa $u \in D$ olur, bu yüzden $u$ hazır değildir. İkinci iddia için $D$ içinde olmayan herhangi bir $v_0$ köşesinden başlayın. $v_0$ hazır değilse, $D$ içinde olmayan bir $v_1$ öncülü vardır. $v_1$ hazır değilse, $D$ içinde olmayan bir $v_2$ öncülü vardır ve böyle sürer. $v_0, v_1, v_2, \dots$ köşeleri birbirinden farklıdır, çünkü tekrar eden bir köşe bir döngü kapatırdı. Çizge sonlu olduğu için yürüyüş hazır bir köşede durur.
:::

Bu yüzden sağlam bir blueprint'i olan bir proje asla tıkanmaz. Her gün her çalışan hazır bir düğüm alabilir ve bu, bütün düğümler bitene kadar sürer. Aşağıdaki algoritma, her düğüm bir gün sürdüğünde $k$ çalışan için bu işi planlar.

::: algorithm alg:blue-frontier (Bir blueprint üzerindeki işi planlamak)
1. bir $G$ bağımlılık çizgesi ve $k$ çalışan sayısı verilsin
2. $G$ için bir topolojik sıra bulun; yoksa bir döngü bildirin ve durun
3. her $v$ düğümü için $h(v)$, $v$'den başlayan en uzun yoldaki düğüm sayısı olsun
4. $D$ boş olsun
5. $D$ bütün $G$ olmadığı sürece
6. | $F$, $h$ değerine göre büyükten küçüğe sıralanmış hazır düğümler kümesi olsun
7. | çalışanlar $F$'nin ilk $k$ düğümünü alır ve bunlar günün sonunda $D$'ye katılır
:::

`examples/F4/blueprint` programı bunu Go ile yapar. Sınır ve planın bir günü şu satırlardır.

```go file=examples/F4/blueprint/blueprint.go region=frontier
// Ready returns the frontier: the nodes that are not done and whose uses are all done, in the order of the file.
func Ready(g *Graph, done map[string]bool) []string {
    var front []string
    for _, v := range g.Nodes {
        if done[v] {
            continue
        }
        ok := true
        for _, u := range g.Uses[v] {
            ok = ok && done[u]
        }
        if ok {
            front = append(front, v)
        }
    }
    return front
}

// Simulate gives the work to k workers. Each day each worker takes one node of the frontier and proves it by the
// end of the day. The nodes with the longest chain of nodes above them go first. Simulate returns the nodes of each
// day; it assumes that the graph has no cycle.
func Simulate(g *Graph, k int) [][]string {
    height := Heights(g)
    done := map[string]bool{}
    var days [][]string
    for len(done) < len(g.Nodes) {
        front := Ready(g, done)
        sort.SliceStable(front, func(i, j int) bool { return height[front[i]] > height[front[j]] })
        if len(front) > k {
            front = front[:k]
        }
        for _, v := range front {
            done[v] = true
        }
        days = append(days, front)
    }
    return days
}
```

$h$ değeri büyük olan bir düğüm uzun bir iş zincirini başlatır, bu yüzden önce o yapılır. $G$'nin en uzun yolu, çalışan sayısı ne olursa olsun gün sayısı için bir alt sınırdır. @fig:blue-frontier içindeki resim, aritmetiğin temel teoreminin (@thm:fundamental-theorem-arithmetic) bir blueprint'i üzerinde sınırı gösterir. Bu blueprint, F1'in düğümlerinden teoremin ispatının gerek duyduğu 13 düğümü içerir. En uzun yolu 7 düğümlüdür. Bir çalışan 13 güne, iki çalışan 8 güne, üç çalışan 7 güne ihtiyaç duyar.

::: figure fig:blue-frontier {fig=f4-blue-frontier width=1.0}
Aritmetiğin temel teoreminin F1, Bölüm 7-9'dan alınmış bir blueprint'i. Yaylar her düğümden onu kullanan düğümlere gider. Üstte: iki çalışanın iki gününden sonra. Altta: dört günden sonra. Kesikli çizgi sınırdır: solundaki düğümler ispatlanmıştır ve üzerindeki mavi düğümler hazırdır. İş sürdükçe sağa doğru ilerler.
:::

::: check chk:blue-blueprint
1. @fig:blue-frontier içindeki resmin üst kısmında hangi düğümler hazırdır?
2. Sağlam bir blueprint'te neden döngü olamaz?
3. Blueprint'in bir düğümü `leanblueprint` renklerinde hazır, bu bölümün durumlarında ise bekliyor olabilir mi? Bir örnek verin.
:::
