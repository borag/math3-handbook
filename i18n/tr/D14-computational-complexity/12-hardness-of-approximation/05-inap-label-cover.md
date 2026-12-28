---
title: Etiket örtüsü
source: content/D14-computational-complexity/12-hardness-of-approximation/05-inap-label-cover.md
source_hash: "06f41ff1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küme örtüsünün geniş aralıkları için MAX-3SAT'tan daha iyi bir ilk probleme ihtiyacımız var. Bu problemin istediğimiz kadar büyük bir aralığı olmalı. Bu problemde, @sec:ipsp-many-provers kısmındaki gibi, iki ispatlayıcı birbiriyle konuşamaz ve her birine bir soru sorulur.

## İki parçalı bir oyun

::: definition def:inap-label-cover (Etiket örtüsü) {lean="none: only used for reductions that are not in this library"}
Bir **etiket örtüsü problemi** (label cover problem) örneği $\Gamma$ şunlardan oluşur:

- sol yanı $U$, sağ yanı $V$ olan ve en az bir ayrıtı olan sonlu bir çizge. Her ayrıt $U$'nun bir köşesini $V$'nin bir köşesiyle birleştirir ve paralel ayrıtlara izin vardır,
- boş olmayan iki sonlu $\Sigma_U$ ve $\Sigma_V$ alfabesi,
- her $e = (u, v)$ ayrıtı için bir $\pi_e : \Sigma_U \to \Sigma_V$ fonksiyonu.

Bir $\ell$ *etiketlemesi*, her $u \in U$'ya $\Sigma_U$'nun bir harfini ve her $v \in V$'ye $\Sigma_V$'nin bir harfini verir. $\pi_e(\ell(u)) = \ell(v)$ ise $e = (u, v)$ ayrıtını sağlar. $\mathrm{val}(\Gamma)$ değeri, bir etiketlemenin sağladığı ayrıtların en büyük oranıdır.
:::

$\Gamma$'yı bir oyun olarak okuyun. Bir hakem rastgele bir $(u, v)$ ayrıtı seçer, bir oyuncuya $u$'nun etiketini, öbürüne $v$'nin etiketini sorar ve karşılaştırır. İki oyuncunun en iyi kazanma olasılığı $\mathrm{val}(\Gamma)$'dır. $u$'nun etiketi, $v$'nin tek iyi etiketini belirler.

::: example ex:inap-label-cover (İki ayrıt ve dört ayrıt)
$U = \{u_1, u_2\}$, $V = \{v\}$, $\Sigma_U = \{0\}$ ve $\Sigma_V = \{0, 1\}$ olsun. $u_1 v$ ayrıtı $v$'de $0$ etiketini, $u_2 v$ ayrıtı ise $1$ etiketini ister. Demek ki değer $\frac12$'dir.

İkinci bir oyunda $U = \{u_1, u_2\}$, $V = \{v_1, v_2\}$'dir ve alfabeler iki bitten oluşur. Üç ayrıt eşit bitler, $u_2 v_2$ ayrıtı ise farklı bitler ister (@fig:inap-label-cover). Dört ayrıtın çevresini dolaşın. Bitin bir kez değişmesi gerekirdi, dolayısıyla en çok üç ayrıt sağlanır. Üçü olanaklıdır ve değer $\frac34$'tür.
:::

::: figure fig:inap-label-cover {fig=d14-inap-label-cover width=0.95}
@ex:inap-label-cover içindeki iki oyun. Bir oyunun çizgesindeki çizgiler ayrıtlardır. Küçük oklar, soldaki etiketlerden sağdaki etiketlere giden $\pi_e$ fonksiyonlarını gösterir.
:::

`Best` fonksiyonu küçük bir oyunun değerini bulur. `Game` türünde köşelerin `Left` ve `Right` sayıları, alfabelerin `A` ve `B` büyüklükleri ve `Edges` listesi vardır. Bir ayrıtın `U` ve `V` uçları ve $\pi_e$'nin değerlerinin `Map` listesi vardır. Fonksiyon, sağ yanın $|\Sigma_V|^{|V|}$ etiketlemesinin hepsini dener. Bunların her biri için, soldaki bir köşedeki en iyi etiket soldaki öbür köşelere bağlı değildir.

```go file=examples/D14/approx/labelcover.go region=labels
// Best returns the largest number of satisfied edges and labels that reach it. It tries all labels
// of the right side. For fixed labels there, each left vertex takes its own best label.
func (g Game) Best() (most int, left, right []int) {
    most = -1
    r := make([]int, g.Right)
    for {
        votes := make([]int, g.Left*g.A) // the satisfied edges at u for the label a
        for _, e := range g.Edges {
            for a, b := range e.Map {
                if r[e.V] == b {
                    votes[e.U*g.A+a]++
                }
            }
        }
        sum, l := 0, make([]int, g.Left)
        for u := range l {
            for a := range g.A {
                if votes[u*g.A+a] > votes[u*g.A+l[u]] {
                    l[u] = a
                }
            }
            sum += votes[u*g.A+l[u]]
        }
        if sum > most {
            most, left, right = sum, l, append([]int(nil), r...)
        }
        v := 0 // the next word of labels, counted like a number in base B
        for ; v < g.Right && r[v] == g.B-1; v++ {
            r[v] = 0
        }
        if v == g.Right {
            return most, left, right
        }
        r[v]++
    }
}
```

::: proposition prop:inap-label-gap (Değişkenlere karşı tümceler) {lean="none: rests on the PCP theorem, which is not in Mathlib"}
Her $A \in \mathrm{NP}$ için, $x$'i $|\Sigma_U| = 7$ ve $|\Sigma_V| = 2$ olan bir $\Gamma_x$ etiket örtüsü örneğine gönderen, polinom zamanda hesaplanan bir fonksiyon vardır. $x \in A$ ise $\mathrm{val}(\Gamma_x) = 1$ olur. $x \notin A$ ise, $\varepsilon_0$ @thm:inap-max-three-sat içindeki sabit olmak üzere, $\mathrm{val}(\Gamma_x) \leq 1 - \varepsilon_0/3$ olur.
:::

::: proof
@cor:pcpg-max-three-sat içindeki $m$ tümceli $\varphi_x$'i alın. Sol köşeler tümceler, sağ köşeler değişkenlerdir. Her tümcenin, değişkenlerinin her birine bir tane olmak üzere üç ayrıtı vardır. Bir tümcenin etiketleri, onu sağlayan yedi atamadır, sabit bir sırada. Bir değişkenin etiketleri iki değeridir. $\pi_e$ fonksiyonu, değişkenin değerini tümcenin atamasından okur.

$y$, $\varphi_x$'i sağlıyorsa her değişkeni $y$'deki değeriyle, her tümceyi $y$'nin kısıtlanışıyla etiketleyin. Bütün ayrıtlar sağlanır. Şimdi $x \notin A$ ve $\ell$ bir etiketleme olsun. Değişkenlerin etiketleri bir atamadır ve bu atama en az $\varepsilon_0 m$ tümceyi ihlal eder. Böyle bir tümcenin etiketi tümceyi sağlar, dolayısıyla üç değişkenden en az birinde atamadan farklıdır. Buna göre $3m$ ayrıtın en az $\varepsilon_0 m$ tanesi ihlal edilir.
:::

## Aynı anda birçok soru

Aralığı büyütmek için aynı anda $k$ soru sorun. $\Gamma^k$ oyununun sol köşeleri $U^k$, sağ köşeleri $V^k$, alfabeleri $\Sigma_U^k$ ve $\Sigma_V^k$'dir. $\Gamma$'nın ayrıtlarının her $(e_1, \dots, e_k)$ listesi için, sol uçların listesinden sağ uçların listesine bir ayrıtı vardır. Bunun fonksiyonu $(a_1, \dots, a_k) \mapsto (\pi_{e_1}(a_1), \dots, \pi_{e_k}(a_k))$'dir. Demek ki oyuncular bir turu yalnızca $k$ sorunun hepsini kazanırlarsa kazanır.

$\mathrm{val}(\Gamma) = 1$ ise $\mathrm{val}(\Gamma^k) = 1$ olur. Bir oyuncu her yerde en iyi etiketlemeyi kullanabilir, dolayısıyla $\mathrm{val}(\Gamma^k) \geq \mathrm{val}(\Gamma)^k$ olur. Ama değer daha büyük olabilir.

::: pitfall pit:inap-repetition (Değer çarpılmaz)
Bir oyuncu $k$ sorunun hepsini ilk cevaptan önce görür. Bu yüzden bir soruya verilen cevap öbürlerine bağlı olabilir. @ex:inap-label-cover içindeki dört ayrıtlı oyun için `Game` türünün `Best` yöntemi $\mathrm{val}(\Gamma^2) = \frac{10}{16}$ bulur, oysa $\mathrm{val}(\Gamma)^2 = \frac{9}{16}$'dır.
:::

::: theorem thm:inap-raz (Raz, paralel tekrar) {lean="none: a theorem of Raz that is stated without proof"}
Her $\varepsilon > 0$ ve alfabelerin bütün $p$ ve $q$ büyüklükleri için şu özelliği olan bir $c < 1$ sabiti vardır. $|\Sigma_U| = p$, $|\Sigma_V| = q$ ve $\mathrm{val}(\Gamma) \leq 1 - \varepsilon$ olan her $\Gamma$ etiket örtüsü örneği için ve her $k \geq 1$ için $\mathrm{val}(\Gamma^k) \leq c^k$ olur.
:::

Buna **paralel tekrar teoremi** (parallel repetition theorem) denir [@raz1998]. Özgün teorem, tek turlu ve iki oyunculu bütün oyunlar içindir. Onu ispatsız ifade ediyoruz. $c$ sabiti yalnızca $\varepsilon$, $p$ ve $q$'ya bağlıdır, çizgenin büyüklüğüne bağlı değildir.

::: corollary cor:inap-label-cover (Keyfî aralıklı etiket örtüsü) {lean="none: rests on a theorem of Raz that is stated without proof"}
Raz teoremi gereğince, $0 < \eta < 1$ olan her $\eta$ için şu geçerlidir. Öyle sonlu $\Sigma_U$, $\Sigma_V$ alfabeleri vardır ki bunlar için, $\mathrm{val}(\Gamma) = 1$ olan etiket örtüsü örneklerini $\mathrm{val}(\Gamma) \leq \eta$ olan örneklerden ayırt etmek $\mathrm{NP}$-zordur.
:::

::: proof
$c < 1$, $\varepsilon = \varepsilon_0/3$, $p = 7$ ve $q = 2$ için sabit olsun ve $k$'yi $c^k \leq \eta$ olacak şekilde seçin. $\Gamma_x$, @prop:inap-label-gap içindeki örnek olmak üzere, $x$'i $\Gamma_x^k$'ye gönderin. Alfabelerin $7^k$ ve $2^k$ harfi vardır. Ayrıtların sayısı $(3m)^k$'dir. $k$ bir sabit olduğundan bu, $m$'nin bir polinomudur.
:::

Seçimlerin sırası önemlidir: önce $\eta$, sonra $k$, sonra girdiler. $k$ girdiyle büyürse $(3m)^k$ büyüklüğü polinom değildir. Dinur ve Steurer, yinelemenin farklı bir çözümlemesiyle, sonucun doğrudan PCP teoreminden çıkan kısa bir ispatını verdi [@dinursteurer2014].

::: check chk:inap-label-cover
1. @prop:inap-label-gap içinde, değişkenlerin etiketleri sabitse tümce köşelerinin hangi etiketlemesi en iyisidir? İhlal edilen bir tümcedeki üç ayrıttan kaçını sağlar?
2. Bir etiket örtüsü örneğinde her $\pi_e$ sabit bir fonksiyondur. Aynı sağ köşede, sabitleri farklı iki ayrıt için değer ne kadardır?
3. Her $k \geq 1$ için neden $\mathrm{val}(\Gamma^k) \leq \mathrm{val}(\Gamma)$ olur?
:::
