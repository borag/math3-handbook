---
title: İki kâhin
source: content/D14-computational-complexity/04-polynomial-hierarchy/08-phie-two-oracles.md
source_hash: "c83f6984"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümdeki ispatların çoğu görelileşir: bütün makineler aynı kâhini aldığında doğru kalırlar. F5, böyle bir ispatın $\mathrm{P} = \mathrm{NP}$ olup olmadığını karara bağlayamayacağını ifade eder (@thm:pnp-baker-gill-solovay).

::: theorem thm:phie-baker-gill-solovay (Baker, Gill ve Solovay) {lean="none: Mathlib has no classes defined by time"}
1. $\mathrm{P}^{\mathrm{TQBF}} = \mathrm{NP}^{\mathrm{TQBF}} = \mathrm{PSPACE}$.
2. $\mathrm{P}^B \neq \mathrm{NP}^B$ olan karar verilebilir bir $B$ kümesi vardır.
:::

Görelileşen ve $\mathrm{P} = \mathrm{NP}$ sorusunu karara bağlayan bir ispat, bütün kâhinler için aynı cevabı verirdi. Bu da Madde 1 ya da Madde 2 ile çelişirdi (@baker1975).

## Güçlü bir kâhin

::: proof (Madde 1'in ispatı)
*$\mathrm{PSPACE} \subseteq \mathrm{P}^{\mathrm{TQBF}}$.* $L \in \mathrm{PSPACE}$ olsun. @thm:spcx-tqbf gereğince $L \leq_p \mathrm{TQBF}$ veren bir $f$ indirgemesi vardır. Bir makine soru şeridinde $f(x)$ değerini hesaplar, sorar ve $q_{\mathrm{yes}}$ durumundan sonra kabul eder.

*$\mathrm{NP}^{\mathrm{TQBF}} \subseteq \mathrm{PSPACE}$.* Bu yeterlidir, çünkü $\mathrm{P}^{\mathrm{TQBF}} \subseteq \mathrm{NP}^{\mathrm{TQBF}}$. $N$, $\mathrm{TQBF}$ kâhiniyle $L$ diline $p(n)$ zamanda karar versin. Deterministik bir makine bütün $b \in \{0, 1\}^{p(n)}$ seçim kelimelerinden ikili bir sayacın sırasıyla geçer ve $N$ makinesini $b$ seçimleriyle çalıştırır. $N$ makinesinin her $u$ sorusunu, $|u| \leq p(n)$ olmak üzere, kendine ait bir şeride yazar ve @thm:spcx-tqbf gereğince, bir $r$ polinomu için $r(|u|)$ alanda $u \in \mathrm{TQBF}$ olup olmadığına karar verir. Bir çalışma kabul ederse kabul eder. Bütün çalışmalar aynı hücreleri yeniden kullanır, bu yüzden alan $O(p(n) + r(p(n)))$ olur ve $L \in \mathrm{PSPACE}$ elde edilir.
:::

## Bir kelimeyi gizleyen bir kâhin

Bir $B$ kümesi için $L_B = \{ 1^n : B \text{ içinde bir kelime vardır, uzunluğu: } n \}$ olsun. $B$ kâhinli nondeterministik bir makine $n$ uzunluğunda bir kelime tahmin eder, onu sorar ve $q_{\mathrm{yes}}$ durumundan sonra kabul eder. Demek ki her $B$ için $L_B \in \mathrm{NP}^B$ olur. $B$ kümesini, polinom zamanlı her makine $L_B$ hakkında bir girdide yanılacak şekilde kurarız.

Saatli kâhinli makinelerin bir listesine ihtiyacımız var. Bütün deterministik kâhinli makineleri, @sec:tihi-machines kısmındaki gibi, kodlarıyla numaralayın; bir kod artık soru şeridini ve üç yeni durumu da listeler. @lem:tihi-clock içindeki saat kendine ait şeritlerde çalışır ve sorular dahil her adımı sayar. Bu yüzden @prop:tihi-clocked-list için verilen ispat buraya da taşınır. Öyle $P_1, P_2, \dots$ kâhinli makineleri ve $p_1, p_2, \dots$ polinomları vardır ki $P_j$, herhangi bir $X$ kâhiniyle $p_j(n)$ adım içinde durur. $\mathrm{P}^X$ sınıfının her kümesine, $X$ kâhiniyle çalışan bir $P_j$ karar verir.

::: proof (Madde 2'nin ispatı)
*Aşamalar.* $B_0 = \emptyset$ ve $n_0 = 0$ olsun. $i \geq 1$ aşamasında, şunları sağlayan en küçük $n_i$ sayısını seçin:
$$ n_i > n_{i-1} , \qquad n_i > p_j(n_j) \ \text{ şu değerlerin hepsi için: } j < i , \qquad p_i(n_i) < 2^{n_i} . $$ {#eq:phie-stage}
Böyle bir $n_i$ vardır, çünkü $2^n$ her polinomdan daha hızlı büyür. $P_i$ makinesini $1^{n_i}$ girdisinde $B_{i-1}$ kâhiniyle çalıştırın. Kabul ederse $B_i = B_{i-1}$ olsun. Reddederse $2^{n_i}$ sayısından daha az soru sormuştur. $w_i$, sayıların sırasına göre, $n_i$ uzunluğundaki kelimelerden makinenin sormadığı en küçük kelime olsun ve $B_i = B_{i-1} \cup \{w_i\}$ olsun. $B$, bütün $B_i$ kümelerinin birleşimi olsun.

*Sonraki aşamalar önceki cevapları değiştirmez.* $P_i$ makinesinin $1^{n_i}$ girdisindeki çalışması yalnızca uzunluğu en çok $p_i(n_i)$ olan kelimeleri sorar ve $w_i$ kelimesini sormamıştır. Sonraki her $j > i$ aşaması en çok bir kelime ekler ve @eq:phie-stage gereğince bu kelimenin uzunluğu $n_j > p_i(n_i)$ olur. Demek ki bu çalışmanın bütün soruları $B$ kümesinden, $B_{i-1}$ kümesinden aldıkları cevapların aynısını alır ve $B$ kâhinli $P_i$, $1^{n_i}$ girdisinde $i$ aşamasındaki cevabın aynısını verir.

*Her makine yanılır.* Yalnızca $i$ aşaması $n_i$ uzunluğunda bir kelime ekler. $P_i$, $1^{n_i}$ girdisini kabul ederse $B$ kümesinde $n_i$ uzunluğunda hiçbir kelime yoktur, bu yüzden $1^{n_i} \notin L_B$ olur. $P_i$, $1^{n_i}$ girdisini reddederse $w_i \in B$ olur, bu yüzden $1^{n_i} \in L_B$ olur. Her iki durumda da $B$ kâhinli $P_i$, $L_B$ diline karar vermez. Demek ki $L_B \notin \mathrm{P}^B$ olur, çünkü $\mathrm{P}^B$ sınıfının her kümesine bir $P_i$ karar verir.

*$B$ karar verilebilirdir.* $w \in B$ olup olmadığına karar vermek için aşamaları $n_i \geq |w|$ olana kadar çalıştırın; her aşama sonlu bir hesaplamadır, çünkü $p_j$ polinomları ve $P_j$ makinelerinin kodları $j$ sayısından hesaplanır.
:::

::: example ex:phie-stages (İlk aşamalar)
$P_1, P_2, P_3$ yerine, her biri kendi zaman sınırıyla birlikte, üç küçük kâhinli makine alın:

1. $P_1$, $0^n$ kelimesini sorar ve cevap evet ise kabul eder; $p_1(n) = 2n$.
2. $P_2$, $n$ uzunluğundaki ilk $n$ kelimeyi sorar ve en az bir cevap evet ise kabul eder; $p_2(n) = 2n^2$.
3. $P_3$, $n$ uzunluğundaki ilk $2n$ kelimeyi sorar ve evet cevaplarının sayısı çift ise kabul eder; $p_3(n) = 4n^2$.

Aşama 1 için $2n < 2^n$ gerekir ve bu ilk kez $n_1 = 3$ için sağlanır. $P_1$, $000$ kelimesini sorar, hayır cevabını alır ve reddeder. $3$ uzunluğundaki kelimelerden sormadığı en küçük kelime $001$ olduğundan $B_1 = \{001\}$ olur. Aşama 2 için $n > p_1(3) = 6$ ve $2n^2 < 2^n$ gerekir, bu yüzden $n_2 = 7$ olur ve burada $98 < 128$ sağlanır. $P_2$, $0000000$ kelimesinden $0000110$ kelimesine kadar bütün kelimeleri sorar, her seferinde hayır cevabını alır ve reddeder. Demek ki $w_2 = 0000111$ ve $B_2 = \{001, 0000111\}$ olur. Aşama 3 için $n > p_2(7) = 98$ gerekir, bu yüzden $n_3 = 99$ olur. $P_3$, $0$ evet cevabı alır ve kabul eder, bu yüzden $B_3 = B_2$ olur. Her makine kendi girdisinde yanılır (@fig:phie-separation).
:::

::: figure fig:phie-separation {fig=d14-phie-separation width=0.95}
@ex:phie-stages içindeki makineler için ilk üç aşama, uzunlukların logaritmik ekseni üzerinde. $i$ aşamasındaki soruların uzunluğu en çok $p_i(n_i)$ olur; bu değerler $6$, $98$ ve $39\,204$ sayılarıdır. İçi dolu gösterilen $001$ ve $0000111$ kelimeleri $B$ kümesindedir.
:::

Aşağıdaki program, aşamaları bir sınırla birlikte fonksiyon olarak verilen makinelerin bir listesine karşı çalıştırır. `below(b, n)` fonksiyonu $b < 2^n$ olup olmadığını söyler.

```go file=examples/D14/hierarchy/stages.go region=stages
// Stages runs the construction of B against the machines ms. It returns the lengths n_i and
// the set B, with words written as strings of 0 and 1.
func Stages(ms []Machine) ([]int, map[string]bool) {
    b := map[string]bool{}
    var lengths []int
    low := 0 // n_i must be larger than low
    for _, m := range ms {
        n := low + 1
        for !below(m.Bound(n), n) {
            n++
        }
        asked := map[string]bool{}
        oracle := func(w string) bool { asked[w] = true; return b[w] }
        if !m.Run(n, oracle) {
            b[leastNotAsked(n, asked)] = true
        }
        lengths = append(lengths, n)
        low = max(n, m.Bound(n))
    }
    return lengths, b
}
```

Görelileşen bir ispat, $\Sigma_2^p$ ile $\Sigma_1^p$ sınıflarını da birbirinden ayıramaz (@exr:phie-simulation).

::: check chk:phie-two-oracles
1. @ex:phie-stages içinde $p_2(n) = 4n^2$ olursa $n_2$ kaçtır?
2. @eq:phie-stage içinde $n_i > p_j(n_j)$ koşulunu yalnızca $j = i - 1$ için istemek yeterli olurdu. Koşul o zaman neden bütün $j < i$ için sağlanır ve ispat buna nerede ihtiyaç duyar?
3. @ex:phie-stages içindeki aşama 1'de $P_1$ hem $000$ hem de $001$ kelimesini sorar ve reddederse $B$ kümesine hangi kelime girer?
:::
