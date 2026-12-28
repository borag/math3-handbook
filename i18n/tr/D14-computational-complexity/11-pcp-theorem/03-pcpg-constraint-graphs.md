---
title: Kısıt çizgeleri
source: content/D14-computational-complexity/11-pcp-theorem/03-pcpg-constraint-graphs.md
source_hash: "ad54c6f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki değişken üzerindeki kısıtlar ayrıt olarak çizilebilir. O zaman yürüyüşler ve özdeğerler hizmetimizdedir. Bedeli daha büyük bir alfabedir.

## Köşelerdeki harfler

Bu bölümde bir çizge sonlu ve yönsüzdür; @sec:bppr-expanders kısmındaki gibi ilmekleri ve paralel ayrıtları olabilir. $v$'deki bir ilmek, $v$'nin derecesinde bir kez sayılır. Bu kısımda ve @sec:pcpg-powering kısmında $n$ harfi köşe sayısını gösterir.

::: definition def:pcpg-constraint-graph (Kısıt çizgesi, sağlanmama değeri) {lean="none: used only with polynomial-time reductions"}
$n \geq 1$ köşeli bir $(V, E)$ çizgesi, en az iki harfli bir $\Sigma$ *alfabesi* ve her ayrıt için bir *kısıt* ile birlikte bir $G = (V, E, \Sigma, C)$ **kısıt çizgesi** (constraint graph) oluşturur. $u$ ile $v$ arasındaki bir $e$ ayrıtının $C_e$ kısıtı, $a$ harfi $u$'ya ve $b$ harfi $v$'ye ait olmak üzere, $(a, b) \in \Sigma \times \Sigma$ ikililerinin bir kümesidir.

Bir *atama*, bir $\sigma \colon V \to \Sigma$ fonksiyonudur. $(\sigma(u), \sigma(v)) \notin C_e$ ise $e$'yi *ihlal eder*. $\mathrm{UNSAT}(G)$ **sağlanmama değeri** (unsat value), bir atamanın ihlal ettiği ayrıtların en küçük oranıdır:
$$ \mathrm{UNSAT}(G) = \min_{\sigma} \frac{ | \{ e \in E : \sigma \text{ şunu ihlal eder: } e \} | }{|E|} , $$ {#eq:pcpg-unsat}
$E$ boşsa $\mathrm{UNSAT}(G) = 0$'dır.
:::

Bir ilmekte iki harf de aynı $\sigma(v)$ harfidir. $|\Sigma| = 2^w$ için bir kısıt çizgesi, her kısıtında $2w$ bit olan bir kısıt sağlama problemidir ve $\mathrm{UNSAT} = 1 - \mathrm{val}$ olur. İhlal edilen ayrıtların sayısı bir tam sayıdır, dolayısıyla ya $\mathrm{UNSAT}(G) = 0$ ya da $\mathrm{UNSAT}(G) \geq \frac{1}{|E|}$ olur.

::: example ex:pcpg-colouring (Renkler)
$H$ ilmeksiz bir çizge olsun. Onun köşelerini ve ayrıtlarını, $\{1, 2, 3\}$ alfabesini ve her ayrıt için “iki harf farklıdır” kısıtını alın. Sağlanmama değeri ancak ve ancak $H$'nin üç renkle bir boyaması varsa $0$'dır. @thm:ckl-colouring gereğince $\mathrm{UNSAT}(G) = 0$ durumunu $\mathrm{UNSAT}(G) \geq \frac{1}{|E|}$ durumundan ayırt etmek $\mathrm{NP}$-zordur. PCP teoreminin ispatı buradan başlar.

İki renk ve $n = 5$ köşeli bir döngü alın. Uzunluğu tek sayı olan bir döngü boyunca renkler sırayla değişemez, dolayısıyla bir ayrıt ihlal edilir ve bir ayrıt yeter. Demek ki sağlanmama değeri $\frac15$'tir.
:::

::: example ex:pcpg-formula-graph (Bir formül)
$\varphi$, tümcelerinin her biri üç farklı değişken üzerinde üç literalden oluşan bir formül olsun. $G_\varphi$ kısıt çizgesinin her değişken için bir ve her tümce için bir köşesi vardır. Alfabesi $\{0, 1\}^3$'tür. Bir değişkenin harfinin ilk biti onun değeridir, öbür iki bit göz ardı edilir. Bir tümcenin harfi, onun üç değişkeni için değerler önerir. Bir ayrıt her tümceyi değişkenlerinin her biriyle birleştirir. Ayrıtın kısıtı, önerilen değerlerin tümceyi sağladığını ve bu değişken için önerilen değerin onun değeri olduğunu söyler. @fig:pcpg-graph böyle bir çizgeyi gösterir.

$G_\varphi$'nin bir $\sigma$ ataması $k$ ayrıtı ihlal ediyorsa, değişkenlerdeki değerler en çok $k$ tümceyi ihlal eder: ihlal edilen ayrıtı olmayan bir tümce sağlanır. Tersine, değerlerin ihlal ettiği bir tümce yalnızca bir ayrıta mal olur, çünkü tümce, değerleri bir biti değiştirilmiş olarak önerebilir. Demek ki ihlal edilen ayrıtların en küçük sayısı, ihlal edilen tümcelerin en küçük sayısıdır. $\varphi$'nin $m$ tümcesi varsa ve her atama bunların en az $\varepsilon m$ tanesini ihlal ediyorsa $\mathrm{UNSAT}(G_\varphi) \geq \frac{\varepsilon}{3}$ olur.
:::

::: figure fig:pcpg-graph {fig=d14-pcpg-graph width=0.95}
$(x_1 \vee x_2 \vee x_3) \wedge (\neg x_1 \vee \neg x_2 \vee x_4) \wedge (x_1 \vee \neg x_3 \vee \neg x_4)$ formülünün kısıt çizgesi ve hiçbir ayrıtı ihlal etmeyen bir atama.
:::

Program sağlanmama değerini tam bir aramayla bulur. $0, \dots, K - 1$ harflerini köşelere birbiri ardına verir ve bir dalı, o dalda ihlal edilen ayrıtların sayısı şimdiye kadarki en iyi atamanınkine ulaştığında bırakır. `costs` yöntemi bir tablo döndürür: $u \leq v$ için `[v][u][a*K+b]` elemanı, $u$ ile $v$ arasındaki ayrıtlardan, $v$'de $a$ ve $u$'da $b$ varken ihlal edilenlerin sayısıdır.

```go file=examples/D14/pcp/pcp.go region=graph
// Graph is a constraint graph. The vertices are 0, ..., N-1, and the letters are 0, ..., K-1.
type Graph struct {
    N, K  int
    Edges []Edge
}

// Edge joins U and V. OK says if the letter a at U and the letter b at V satisfy the constraint.
type Edge struct {
    U, V int
    OK   func(a, b int) bool
}

// Unsat returns the least number of violated edges over all assignments, and the first assignment
// that reaches it.
func (g Graph) Unsat() (least int, best []int) {
    cost := g.costs()
    least = len(g.Edges) + 1
    sigma := make([]int, g.N)
    var place func(v, bad int)
    place = func(v, bad int) {
        if bad >= least {
            return // no assignment that begins like this is better
        }
        if v == g.N {
            least, best = bad, slices.Clone(sigma)
            return
        }
        for a := range g.K {
            sigma[v] = a
            sum := bad
            for u := range v + 1 {
                sum += cost[v][u][a*g.K+sigma[u]]
            }
            place(v+1, sum)
        }
    }
    place(0, 0)
    return least, best
}
```

Arama en çok $K^n$ atamaya bakar. Bir algoritma aynı işi polinom zamanda yapsaydı @ex:pcpg-colouring gereğince $\mathrm{P} = \mathrm{NP}$ olurdu.

## Sabit bir derece

Sonraki iki lemma çizgeyi, üzerindeki yürüyüşler iyi davranacak biçimde değiştirir. Birçok ayrıtı olan bir köşenin yerine, aynı harfi taşıması gereken birçok köşe konur. Grubun içindeki bir genişletici, anlaşmazlığı pahalı kılar. @fig:pcpg-degree bunu bir köşe için gösterir.

@sec:bppr-walks kısmındaki gibi $\lambda(G)$, düzenli $G$ çizgesinin, derece olan birinci özdeğeri dışındaki özdeğerlerinin en büyük mutlak değeridir. @thm:bppr-gabber-galil teoremindeki çizgelerden kurulan, @cor:bppr-expander-every-size içindeki $H_k$ çizgelerini kullanıyoruz. Bunlar her $k \geq 1$ için vardır, $k$ köşeleri ve $32$ dereceleri vardır ve $\lambda(H_k) \leq 24 + 5 \sqrt 2 < 31.08$ olur. Özel olarak $H_1$, $32$ ilmekli bir köşedir.

::: lemma lem:pcpg-degree (Sabit derece) {lean="none: rests on the expander graphs, which are not in Mathlib"}
En az bir ayrıtı olan ve ilmeği olmayan her $G$ kısıt çizgesini, aynı alfabe üzerinde şu özellikleri olan bir $G'$ kısıt çizgesine dönüştüren polinom zamanlı bir algoritma vardır.

1. $G'$, $33$-düzenlidir, $2|E|$ köşesi vardır ve $|E'| \leq 65 |E|$ olur. Her harf her ilmeğin kısıtını sağlar.
2. $\mathrm{UNSAT}(G) = 0$ ise $\mathrm{UNSAT}(G') = 0$ olur.
3. $\mathrm{UNSAT}(G') \geq \frac{1}{600} \mathrm{UNSAT}(G)$.
:::

::: figure fig:pcpg-degree {fig=d14-pcpg-degree width=0.95}
Derecesi $5$ olan bir köşe, $5$ noktalı bir bulut olur. Kalın çizgiler eski ayrıtlardır. Bulutun içindeki ince çizgiler eşit harfler ister.
:::

::: proof
*Kuruluş* (@fig:pcpg-degree). Ayrıtı olmayan köşeleri atın. Derecesi $k \geq 1$ olan bir $v$ köşesi, $v$'deki her ayrıt için bir tane olmak üzere $k$ noktalı bir *bulut* olur. $v$ ile $e$'nin noktası $(v, e)$'dir. $u$ ile $v$ arasındaki eski bir $e$ ayrıtı, eski kısıtıyla, $(u, e)$ ile $(v, e)$ arasında bir ayrıt olur. $k$ noktalı her bulutun üzerine, “iki harf eşittir” kısıtıyla, $H_k$'nin bir kopyasını koyarız. Her noktanın derecesi $1 + 32$'dir. $G$'nin ilmeği olmadığından $\sum_v \deg v = 2|E|$ nokta vardır, dolayısıyla en çok $32 \cdot 2 |E|$ yeni ayrıt vardır. Bu, Madde 1'i verir. $H_k$ çizgeleri polinom zamanda hesaplanır ve her ilmekte bir eşitlik geçerlidir.

*Madde 2.* $\sigma$, $G$'nin hiçbir ayrıtını ihlal etmiyorsa $v$'nin bulutunun bütün noktalarına $\sigma(v)$ harfini verin.

*Madde 3.* $\sigma'$, $G'$'nün *herhangi* bir ataması olsun. Onun en az $\frac{1}{600} \mathrm{UNSAT}(G) |E'|$ ayrıtı ihlal ettiğini gösteriyoruz. $\sigma(v)$, $v$'nin bulutunda en sık geçen harf olsun. Birden çok böyle harf varsa sabit bir sıradaki ilkini alın. $F$, $G$'nin $\sigma$'nın ihlal ettiği ayrıtlarının kümesi olsun; o hâlde $|F| \geq \mathrm{UNSAT}(G) |E|$ olur. $S$, $\sigma'(v, e) \neq \sigma(v)$ olan $(v, e)$ noktalarının kümesi olsun.

$e \in F$ olsun. $\sigma'$, $e$'nin $G'$ içindeki kopyasını ihlal etmiyorsa kopyanın iki ucundan biri $S$ içindedir. Farklı ayrıtların $G'$ içinde farklı uçları vardır. Demek ki $\sigma'$ en az $|F| - |S|$ eski ayrıtı ihlal eder. $|S| \leq \frac{|F|}{2}$ ise bunlar en az $\frac{|F|}{2}$ ayrıttır.

Şimdi $|S| > \frac{|F|}{2}$ olsun. $v$'nin $k$ noktalı bulutuna bakın. Bir $a \neq \sigma(v)$ harfi için $S_a$, bulutun $a$ harfini taşıyan noktalarının kümesi olsun. $\sigma(v)$ harfi en az o kadar sık geçer, dolayısıyla $|S_a| \leq \frac k2$ olur. @cor:bppr-edge-expansion gereğince bulutun en az
$$ \frac{32 - \lambda(H_k)}{2} |S_a| \geq \frac{8 - 5 \sqrt 2}{2} |S_a| > 0.464 \, |S_a| $$
ayrıtı $S_a$'dan tümleyenine gider ve $\sigma'$ bunların hepsini ihlal eder. Bir ayrıt en çok iki $a$ harfi için sayılır. Demek ki $\sigma'$ bulutlarda $0.232 \, |S|$'den fazla ayrıtı ihlal eder ve bu $0.116 \, |F|$'den fazladır.

Her iki durumda da $\sigma'$ en az $0.116 \, |F| \geq 0.116 \, \mathrm{UNSAT}(G) \, |E| \geq \frac{0.116}{65} \mathrm{UNSAT}(G) \, |E'|$ ayrıtı ihlal eder ve $\frac{0.116}{65} > \frac{1}{600}$'dür. $F$ boşsa ispatlanacak bir şey yoktur.
:::

Bir ya da iki noktalı bulutlar ek özen gerektirmez. $k = 1$ için $\sigma(v)$'den başka harf yoktur, $k = 2$ için ise $|S_a| \leq \frac k2$ sınırı $|S_a| \leq 1$ ile geçerlidir.

## Bir genişletici

::: lemma lem:pcpg-expanderize (Özdeğerler için bir aralık) {lean="none: rests on the expander graphs, which are not in Mathlib"}
@lem:pcpg-degree içindeki $G'$ çizgesini, aynı köşeler ve aynı alfabe üzerinde şu özellikleri olan bir $G''$ kısıt çizgesine dönüştüren polinom zamanlı bir algoritma vardır.

1. $G''$, $130$-düzenlidir, $\lambda(G'') \leq 122 + 5 \sqrt 2 < 129.08$ ve $|E''| \leq 7 |E'|$ olur. Her köşede en az $65$ ilmek vardır ve her harf her ilmeğin kısıtını sağlar.
2. $\mathrm{UNSAT}(G') = 0$ ise $\mathrm{UNSAT}(G'') = 0$ olur.
3. $\mathrm{UNSAT}(G'') \geq \frac17 \mathrm{UNSAT}(G')$.
:::

::: proof
$G'$'nün $n$ köşesi olsun. $H_n$'nin ayrıtlarını ve her köşeye $65$ ilmek ekleyin. Bütün yeni ayrıtlar, her zaman doğru olan $\Sigma \times \Sigma$ kısıtını alır. Derece $33 + 32 + 65 = 130$'dur.

*Özdeğerler.* Komşuluk matrisi $A' + A_H + 65 I$'dır; burada $A'$ matrisi $G'$'ye, $A_H$ ise $H_n$'ye aittir. Üç matrisin de $\mathbf{1}$ özvektörü vardır, dolayısıyla $\mathbf{1}$'e ortogonal vektörleri yine böyle vektörlere götürürler. Bu vektörler üzerinde uzunlukları $A'$ en çok $33$, $A_H$ en çok $\lambda(H_n) \leq 24 + 5 \sqrt 2$, ilmekler ise $65$ ile çarpar. Demek ki $G''$'nün birinci dışındaki her özdeğeri mutlak değerce en çok $33 + 24 + 5 \sqrt 2 + 65 = 122 + 5 \sqrt 2$'dir.

*Ayrıtlar.* Bir ayrıt derecelerin toplamına en çok $2$ katar, dolayısıyla $33 n \leq 2 |E'|$ olur. En çok $32 n + 65 n = 97 n \leq \frac{194}{33} |E'| < 6 |E'|$ ayrıt yenidir. Bu, Madde 1'i verir.

Her atama $G'$ içinde ve $G''$ içinde aynı ayrıtları ihlal eder. Demek ki Madde 2 geçerlidir ve Madde 3 için yalnızca bütün ayrıtların sayısı, en çok $7$ olan bir çarpanla değişmiştir.
:::

İki lemma birlikte $7 \cdot 600 = 4200$'lük bir çarpan kaybettirir. Bu çoktur, ama bir sabittir. Sonraki kısım onu geri kazanır.

::: check chk:pcpg-constraint-graphs
1. İki renkle ve “farklı” kısıtıyla bir üçgenin sağlanmama değeri nedir?
2. @lem:pcpg-degree içindeki sabit neden alfabenin büyüklüğüne bağlı değildir?
3. @lem:pcpg-expanderize içindeki ilmeklerin neden her zaman doğru olan bir kısıtı olmalıdır?
:::
