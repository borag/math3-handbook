---
title: "Coxeter çizgeleri ve Dynkin diyagramları"
source: content/A9-lie-algebras/09-dynkin-classification/03-dynk-diagrams.md
source_hash: "0620b988"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rankı $8$ olan bir Cartan matrisinin $64$ elemanı vardır ve bunların çoğu $0$ ya da $2$'dir. Bir çizge, geriye kalan birkaç elemanı bir bakışta gösterir.

## İki çizge

::: definition def:dynk-coxeter-graph (Coxeter çizgesi)
$C$, $n$ elemanlı bir $\Delta$ tabanının Cartan matrisi olsun. $\Delta$'nın **Coxeter çizgesi**nin (Coxeter graph) köşeleri $1, \dots, n$'dir ve $i \neq j$ için $i$ ve $j$ köşeleri $c_{ij}c_{ji}$ ayrıtla birleştirilmiştir.
:::

::: lean def:dynk-coxeter-graph
:::

@eq:rsys-four-cos gereğince ayrıtların sayısı $4\cos^2\theta$'dır; burada $\theta$, $\alpha_i$ ile $\alpha_j$ arasındaki açıdır. Demek ki Coxeter çizgesi açıları kaydeder.

| $i$ ile $j$ arasındaki ayrıtlar | $\alpha_i$ ile $\alpha_j$'nin açısı | Uzunlukların oranı | $c_{ij}$ ve $c_{ji}$ elemanları |
| --- | --- | --- | --- |
| $0$ | $90^\circ$ | herhangi bir oran | $0$ ve $0$ |
| $1$ | $120^\circ$ | $1$ | $-1$ ve $-1$ |
| $2$ | $135^\circ$ | $\sqrt2$ | $-1$ ve $-2$, iki sıradan birinde |
| $3$ | $150^\circ$ | $\sqrt3$ | $-1$ ve $-3$, iki sıradan birinde |

Çizge, iki kökten hangisinin daha uzun olduğunu söylemez. İki ya da üç ayrıt varsa bunu eklememiz gerekir.

::: definition def:dynk-diagram (Dynkin diyagramı)
Her çift katlı ve her üç katlı ayrıtına bir ok konmuş Coxeter çizgesine $\Delta$'nın **Dynkin diyagramı** (Dynkin diagram) denir. Ok, uzun olan kökten kısa olana doğru gösterir.
:::

::: lean def:dynk-diagram
:::

İki diyagramın bir izomorfizması, köşeler arasında, ayrıt sayılarını ve okları koruyan birebir örten bir dönüşümdür. İki diyagram izomorfsa onlara aynı deriz.

Ok, iki uzunluk arasındaki $>$ işaretine benzer: geniş uç uzun köktedir. Ok $i$'den $j$'ye gidiyorsa $m = c_{ij}c_{ji}$ olmak üzere $(\alpha_i, \alpha_i) = m(\alpha_j, \alpha_j)$'dir. Demek ki @eq:dynk-entry gereğince $c_{ij} = -m$ ve $c_{ji} = -1$'dir. Bu, Kısım 9.1'deki kuraldır. Demek ki diyagram ile Cartan matrisi aynı bilgiyi içerir ve @thm:dynk-cartan-determines şunu verir: Dynkin diyagramları aynı olan kök sistemleri izomorftur.

@ex:dynk-classical-matrices gereğince @prop:rsys-classical önermesindeki tabanların diyagramları @fig:dynk-opening içindeki birinci sütunun diyagramlarıdır. $B_n$'de ok son köşeye doğru gösterir, çünkü $\varepsilon_n$ kısadır. $C_n$'de ise son köşeden uzağa doğru gösterir, çünkü $2\varepsilon_n$ uzundur.

Programda matristen ayrıtların listesine geçen adım budur. Köşeler $1$'den, indisler $0$'dan başlayarak sayılır.

```go file=examples/A9/dynkin/dynkin.go region=diagram
for i := range c {
    for j := range i {
        switch lines := c[i][j] * c[j][i]; {
        case lines == 0:
        case c[i][j] < -1: // the root j+1 is shorter
            edges = append(edges, Edge{i + 1, j + 1, lines})
        default:
            edges = append(edges, Edge{j + 1, i + 1, lines})
        }
    }
}
```

::: pitfall pit:dynk-arrow
Ok $i$'den $j$'ye gittiğinde $-2$ elemanı $(i, j)$ yerindedir. Matris için devrik uzlaşımla $(j, i)$ yerindedir, ama ok aynıdır. Okun, hiçbir uzlaşımın değiştirmediği bir anlamı vardır: kısa köke doğru gösterir.
:::

## Bağlantılı diyagramlar

::: proposition prop:dynk-connected (Bağlantılı diyagramlar ve indirgenemez kök sistemleri) {lean="none: this library has only that the diagram of an irreducible root system is connected, not the converse and not the components"}
Bir kök sistemi, ancak ve ancak bir tabanının Dynkin diyagramı bağlantılı ise indirgenemezdir. Genel olarak diyagramın bağlantılı bileşenleri, $\Phi$'nin indirgenemez parçalarının Dynkin diyagramlarıdır.
:::

::: proof
Diyagram, ancak ve ancak $\Delta$, aralarında ayrıt olmayan, boş olmayan iki alt kümenin birleşimi ise bağlantılı değildir. Ayrıt olmaması ortogonal olmak demektir. Demek ki birinci iddia @prop:rsys-irreducible-base önermesidir.

İkinci iddia için $\Phi$, indirgenemez parçaları $\Phi_1, \dots, \Phi_m$'nin ortogonal birleşimi olsun ve $\Delta_k = \Delta \cap \Phi_k$ koyalım. Bir $\beta \in \Phi_k$ kökü $\Delta$'nın bir bileşimidir. Parçaların gerdiği uzaylar birbirine ortogonaldir, dolayısıyla bileşimde yalnızca $\Delta_k$'nin elemanları bulunur. Demek ki $\Delta_k$, $\Phi_k$'nin bir tabanıdır. Birinci iddia gereğince diyagramı bağlantılıdır ve $k \neq l$ için $\Delta_k$ ile $\Delta_l$ arasında ayrıt yoktur.
:::

Demek ki bağlantılı diyagramları bulmak yeter. @thm:rsys-simple-irreducible ve @thm:kill-simple-ideals gereğince, yarı basit bir Lie cebirinde diyagramın bileşenleri basit ideallere aittir.

::: example ex:dynk-components (İki bileşenli bir diyagram)
$1$ ile $2$ arasında tekli bir ayrıtı ve bir de $3$ köşesi olan diyagramı alın. Bu, $A_2$ ile $A_1$'in ortogonal birleşimine aittir. Kök sisteminin $6 + 2 = 8$ kökü vardır ve rankı $3$'tür. $\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$ cebirinin kök sistemi budur ve boyutu $3 + 8 = 11$'dir.
:::

Diyagram tabana bağlı mıdır? Tanım, $\Phi$'nin bir tabanını kullanır. Kısım 9.6, indirgenemez bir kök sisteminin bütün tabanlarının aynı diyagramı olduğunu sayarak gösterir. O zamana kadar bir tabanın diyagramından söz ederiz.

::: check chk:dynk-diagrams
1. $B_2$'nin $\varepsilon_1 - \varepsilon_2, \varepsilon_2$ tabanının ve $C_2$'nin $\varepsilon_1 - \varepsilon_2, 2\varepsilon_2$ tabanının Dynkin diyagramlarını çizin. Bunlar aynı mıdır?
2. Dual kök sisteminin Dynkin diyagramı $\Phi$'ninkinden nasıl elde edilir?
3. Rankı $n$ olan indirgenemez bir kök sisteminin bir tabanında en az $n - 1$ birleştirilmiş kök çifti olduğunu gösterin.
:::
