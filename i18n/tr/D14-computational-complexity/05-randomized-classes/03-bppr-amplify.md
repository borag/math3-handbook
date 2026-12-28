---
title: Daha küçük hatalar
source: content/D14-computational-complexity/05-randomized-classes/03-bppr-amplify.md
source_hash: "5e3e3a29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{BPP}$'nin tanımında neden $\frac23$ sayısı var? Hiçbir şey ona bağlı değildir. Makineyi birçok kez çalıştırır ve çoğunluğun cevabını alırız. Bu **hata azaltma** (error reduction), bir paraya göre küçük bir avantajı neredeyse kesinliğe çevirir.

::: theorem thm:bppr-amplification (Çoğunluk oyu) {lean="none: Mathlib has no classes defined by coins; @exr:bppr-lean states the bound for the vote"}
$c, d \geq 1$ tam sayılar ve $M$, polinom zamanda çalışan olasılıksal bir makine olsun. Uzunluğu $n \geq 2$ olan her $x$ girdisi için $M$'nin “$x \in A$” hakkındaki cevabının en çok $\frac12 - n^{-c}$ olasılıkla yanlış olduğunu varsayalım. O zaman polinom zamanda çalışan ve böyle her $x$ üzerinde $2^{-n^d}$'den küçük olasılıkla yanılan olasılıksal bir makine vardır. Bu makine $M$'yi tam olarak $n^{2c + d}$ kez çalıştırır.
:::

::: proof
*Makine.* $n = |x| \geq 2$ olan bir $x$ üzerinde makine $M$'yi, her seferinde yeni paralarla, $x$ üzerinde $k = n^{2c + d}$ kez çalıştırır ve kabulleri sayar. $\frac{k}{2}$'den fazla çalıştırma kabul ederse kabul eder, aksi hâlde reddeder. Bir sayaç çalıştırmaların sayısını, bir sayaç da kabullerin sayısını tutar. Zaman $n$'ye göre polinomdur.

*Hata.* $i$ numaralı çalıştırma yanlış cevap verirse $X_i = 1$, aksi hâlde $X_i = 0$ olsun. $S = X_1 + \dots + X_k$ olsun. Makine yanılırsa $S \geq \frac{k}{2}$ olur, beraberlik hâlinde de. $X_i$'ler bağımsızdır ve $\mathbb{E}[S] \leq k \bigl( \frac12 - n^{-c} \bigr)$ olur. Böylece $S - \mathbb{E}[S] \geq k n^{-c}$ olur. Bütün $X_i$'ler $0$ ile $1$ arasında olduğundan Hoeffding eşitsizliği (@thm:hoeffding) gereğince
$$ \Pr[\text{hata}] \leq \exp \Bigl( - \frac{2 (k n^{-c})^2}{k} \Bigr) = \exp \bigl( -2 k n^{-2c} \bigr) = e^{-2 n^d} < 2^{-n^d} . $$
:::

Uzunluğu $2$'den küçük yalnızca üç kelime vardır ve makine onların cevaplarını bir tabloda tutabilir.

Demek ki $\mathrm{BPP}$'nin tanımında $\frac13$ yerine $\frac12 - n^{-c}$ ya da $2^{-n^d}$ koyabiliriz ve sınıf değişmez. $2^{-100}$'lük bir hata, bir bilgisayarın çalışma sırasında bozulma olasılığından küçüktür.

::: example ex:bppr-vote (Yüz bir çalıştırma)
Bir çalıştırmanın hatası tam olarak $\frac13$ olsun. $101$ çalıştırmanın çoğunluğu, bunlardan en az $51$'i yanlışsa yanlıştır:
$$ \sum_{i = 51}^{101} \binom{101}{i} \Bigl( \frac13 \Bigr)^i \Bigl( \frac23 \Bigr)^{101 - i} = 0.000272\ldots $$
Hoeffding eşitsizliği $\exp(-2 \cdot 101 \cdot \frac{1}{36}) = 0.00366$ verir. Bu, yukarıdaki değerin on katından büyüktür, ama o da üstel hızla azalır (@fig:bppr-majority).
:::

::: figure fig:bppr-majority {fig=d14-bppr-majority width=0.9}
Her çalıştırma $\frac13$ olasılıkla yanlışsa, $k$ tek sayı olmak üzere $k$ çalıştırmalı bir çoğunluk oyunun hatası. Düşey ölçek logaritmiktir. Noktalar kesin değerlerdir ve çizgi, Hoeffding'in $e^{-k/18}$ sınırıdır.
:::

Kesin değerler, büyük tam sayıların kesirleriyle çalışan şu fonksiyondan gelir.

```go file=examples/D14/random/random.go region=vote
// VoteError is the exact probability that at least half of k independent runs are
// wrong, if each run is wrong with probability p.
func VoteError(k int, p *big.Rat) *big.Rat {
    q := new(big.Rat).Sub(big.NewRat(1, 1), p)
    sum := new(big.Rat)
    for i := (k + 1) / 2; i <= k; i++ {
        term := new(big.Rat).SetInt(new(big.Int).Binomial(int64(k), int64(i)))
        term.Mul(term, power(p, i))
        sum.Add(sum, term.Mul(term, power(q, k-i)))
    }
    return sum
}
```

$\mathrm{RP}$ için oylama gerekmez. $M$'yi $k$ kez çalıştırın ve en az bir çalıştırma kabul ederse kabul edin. Kümenin bir elemanı en çok $2^{-k}$ olasılıkla kaçırılır ve eleman olmayan bir kelime hiçbir zaman kabul edilmez. Aynı kural, $\mathrm{RP}$'nin tanımında $\frac12$ yerine $n^{-c}$ koyabileceğimizi gösterir (@exr:bppr-weak-rp).

$\mathrm{PP}$ için yöntem başarısız olur. Orada avantaj, bir $p$ polinomu için $2^{-p(n)}$ olabilir ve oylama yaklaşık $2^{2 p(n)}$ çalıştırma isterdi.

## Bir vaat

$\mathrm{NP}$ için bir makinenin özel bir özelliği olması gerekmez: saati olan *her* nondeterministik makine, $\mathrm{NP}$ içindeki bir kümeye karar verir. Bu yüzden $N$'nin $x$'i $t$ adım içinde kabul ettiği $\langle N, x, 1^t \rangle$ kelimeleri $\mathrm{NP}$-tam bir küme oluşturur. $\mathrm{BPP}$ için bu çöker. Bir makine bir girdiyi $\frac12$ olasılıkla kabul ediyorsa, $\mathrm{BPP}$'nin hiçbir kümesi için bir makine değildir. $\frac13$ ile $\frac23$ arasındaki aralık, makine hakkında bütün girdiler üzerinde verilmiş bir vaattir ve vaadin tutulup tutulmadığını makinenin tablosundan göremeyiz. Bu tür sorular için ayrı bir kavram vardır.

::: definition def:bppr-promise (Vaat problemi) {lean="none: Mathlib has no such classes"}
Ayrık kelime kümelerinden oluşan bir $(Y, N)$ ikilisine **vaat problemi** (promise problem) denir. Bir makine, $Y$ içindeki kelimeleri kabul ediyor ve $N$ içindeki kelimeleri reddediyorsa problemi *çözer*. Bütün öbür kelimelerde istediğini yapabilir. Polinom zamanda çalışan olasılıksal bir makine her $x \in Y$ kelimesini en az $\frac23$ olasılıkla ve her $x \in N$ kelimesini en çok $\frac13$ olasılıkla kabul ediyorsa $(Y, N)$ problemi $\mathrm{prBPP}$ içindedir. $(Y, N)$'den $(Y', N')$'ye bir *indirgeme*, polinom zamanda hesaplanabilen ve $f(Y) \subseteq Y'$ ile $f(N) \subseteq N'$ koşullarını sağlayan bir $f$ fonksiyonudur.
:::

Bir $A$ kümesi, vaadin boş olduğu $(A, \overline{A})$ vaat problemidir. Şimdi alışılmış kuruluş işler.

::: proposition prop:bppr-promise-complete (Tam bir vaat problemi) {lean="none: Mathlib has no such classes"}
$Y$, olasılıksal $M$ makinesinin $x$'i $t$ adım içinde en az $\frac23$ olasılıkla kabul ettiği $\langle M, x, 1^t \rangle$ kelimelerinin kümesi olsun; $N$ de aynısının “en çok $\frac13$” ile olanı olsun. O zaman $(Y, N)$, $\mathrm{prBPP}$ içindedir ve $\mathrm{prBPP}$ içindeki her problemin ona bir indirgemesi vardır.
:::

İspat @exr:bppr-promise alıştırmasıdır. $\mathrm{BPP}$ için $\leq_p$ altında tam olan bir *küme* de var mıdır? $\mathrm{BPP} = \mathrm{P}$ ise evet: $\mathrm{P}$ içinde $\emptyset$ ve $\{0, 1\}^*$ dışındaki her küme tamdır. Bu varsayım olmadan, 25 Aralık 2026 itibarıyla böyle bir küme bilinmiyor. Aynı nedenle, sınırlı hatalı makinelerin zamanı için bilinen bir hiyerarşi teoremi yoktur.

::: check chk:bppr-amplify
1. Bir çalıştırma en çok $\frac14$ olasılıkla yanlıştır. Oylamanın hatasını $e^{-10}$'dan küçük yapmak için kaç çalıştırma gerektiğini Hoeffding eşitsizliğiyle bulun.
2. Teoremin ispatı neden her çalıştırma için yeni paralar ister?
3. $A$, $\mathrm{BPP}$ içinde bir küme olsun. $A$'yı bir vaat problemi olarak görürsek $Y$ ve $N$ kümeleri nedir?
:::
