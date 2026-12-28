---
title: 0 ve 1 elemanları
source: content/D14-computational-complexity/07-counting-complexity/04-shrp-zero-one.md
source_hash: "1c1dfd9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elemanları $0$ ve $1$ olan bir matris için permanentta hiçbir şey birbirini götürmez. Zorluk yine de kalır.

::: theorem thm:shrp-zero-one (Valiant) {lean="none: Mathlib has the permanent, but no reductions in polynomial time"}
Elemanları $0$ ve $1$ olan matrislerin permanentı #P-tamdır. Demek ki iki parçalı bir çizgenin mükemmel eşlemelerinin sayısı #P-tamdır.
:::

Buna **permanent üzerine Valiant teoremi** (Valiant's theorem on the permanent) denir [@valiant1979]. İspat, $M_\varphi$ matrisini iki adımda değiştirir. $2$'nin büyük bir kuvveti modülüne göre $-1$ elemanı büyük bir pozitif sayı olur. Sonra büyük ağırlıklar, ağırlığı $1$ olan yaylardan kurulur.

## Tek tek yaylardan ağırlıklar

$w \geq 2$, ikili basamakları $w = \sum_{i=0}^{k} w_i 2^i$ ve $w_k = 1$ ile verilen bir sayı olsun. $u$'dan $v$'ye giden bir yayın ağırlığı $w$ olsun; burada $u = v$ olabilir. Onun yerine şunu koyun (@fig:shrp-weights). Yeni köşelerden oluşan bir $a_k, \dots, a_0$ zinciri alın. $a_i$'den $a_{i-1}$'e iki yol vardır: doğrudan bir yay ve yeni bir $b_i$ köşesinden daha geçen bir yol. Bir $a_0 \to v$ yayı ve her $w_i = 1$ basamağı için bir $u \to a_i$ yayı ekleyin. Bütün yayların ağırlığı $1$'dir ve $2k + 1$ yeni köşenin her birinin, ağırlığı $1$ olan bir ilmeği vardır.

::: figure fig:shrp-weights {fig=d14-shrp-weights width=0.85}
$u$'dan $v$'ye altı yol. Bir $a_i$ köşesindeki sayı, oradan $v$'ye giden yolların sayısıdır. $u$ ve $v$ dışındaki bütün köşelerin ilmekleri vardır; bunlar küçük çizilmiştir.
:::

::: lemma lem:shrp-weights (İkili yazılışta bir ağırlık) {lean="none: a statement about cycle covers of graphs with weights"}
Bu değiştirme, döngü örtülerinin toplam ağırlığını değiştirmez.
:::

::: proof
Yeni çizgenin örtülerine bakın. İlmekler dışında hiçbir döngü tümüyle yeni köşelerde yer almaz, çünkü yeni köşeler arasındaki öbür bütün yaylar $a_0$'a doğru gider. Demek ki bir örtü $u$'dan yeni bir köşeye giden bir yay kullanmıyorsa bütün yeni köşeler ilmeklerini kullanır. Bu örtüler, $u$'dan $v$'ye giden $w$ ağırlıklı yayı içermeyen eski örtülere karşılık gelir. Aksi hâlde örtü, $u$'dan başlayıp yeni köşelerin bazılarından geçerek $v$'ye giden bir yol içerir. Yolun üzerinde olmayan yeni köşeler ilmeklerini kullanır. $a_i$'den $a_0$'a $2^i$ yol vardır, dolayısıyla $\sum_i w_i 2^i = w$ yol vardır. Bu örtülerin birlikte ağırlığı, yayı içeren eski örtülerin ağırlığına eşittir.
:::

Program zinciri $a_0$ ucundan yukarıya doğru kurar. `graph` türünden bir değer, büyüyebilen bir ağırlık kare matrisidir. `add` yöntemi ona yeni köşeler verir ve bunların ilkini döndürür, `arc` ise bir elemana bir ağırlık ekler.

```go file=examples/D14/counting/valiant.go region=weight
// weight joins u to v with the weight w by arcs of the weight 1. The vertices a_k, ..., a_0 form a
// chain with two ways from a_i to a_(i-1), so there are 2^i ways from a_i to a_0.
func (g *graph) weight(u, v int, w uint64) {
    if w <= 1 {
        g.arc(u, v, int64(w))
        return
    }
    a := g.add(1) // a_0
    g.arc(a, a, 1)
    g.arc(a, v, 1)
    for ; w > 0; w >>= 1 {
        if w&1 == 1 {
            g.arc(u, a, 1)
        }
        if w > 1 {
            b := g.add(2) // the next vertex of the chain, and one for the second way
            g.arc(b, b, 1)
            g.arc(b+1, b+1, 1)
            g.arc(b, a, 1)
            g.arc(b, b+1, 1)
            g.arc(b+1, a, 1)
            a = b
        }
    }
}
```

::: proof {of=thm:shrp-zero-one}
@ex:shrp-members gereğince fonksiyon $\mathrm{\#P}$ içindedir. @thm:shrp-sharp-sat gereğince, üç literalli $m \geq 1$ tümcesi olan bir $\varphi$ formülünü sağlayan atamaların $s$ sayısını bulmak yeter. $d$ değişken hiçbir tümcede geçmiyorsa onları çıkarın ve sonucu en sonda $2^d$ ile çarpın. Demek ki $n$ değişkenin her birinin bir tümcede geçtiğini, yani $n \leq 3m$ olduğunu kabul edebiliriz.

*Modül.* $s \leq 2^n \leq 2^{3m}$ olduğundan $0 \leq 4^{3m} s \leq 2^{9m}$ olur. $N = 9m + 1$ koyun. O zaman $4^{3m} s$, $2^N$'den küçüktür. $M'$, $M_\varphi$ matrisinde her $-1$ yerine $2^N - 1$ konarak elde edilen matris olsun. Bir permanent, elemanların çarpımlarının bir toplamıdır, dolayısıyla $2^N$ modülüne göre $\operatorname{perm} M' \equiv \operatorname{perm} M_\varphi = 4^{3m} s$ olur.

*Ağırlıklar.* $M'$'nün bütün elemanları en az $0$'dır. Her $w \geq 2$ elemanının yerine @lem:shrp-weights içindeki zinciri koyun. Sonuç, elemanları $0$ ve $1$ olan ve $\operatorname{perm} M'' = \operatorname{perm} M'$ eşitliğini sağlayan bir $M''$ matrisidir. Bir $2^N - 1$ elemanı $2N - 1 = 18m + 1$ yeni köşe, bir $2$ ya da $3$ elemanı ise üç yeni köşe gerektirir. $3m$ kavşağın her birinin üç tane $-1$ elemanı, bir tane $2$ elemanı ve bir tane $3$ elemanı vardır. Her değişken geçtiği için başka hiçbir eleman $1$'den büyük değildir. Demek ki $M''$'nün en çok $19m + n + 3m \, (3(18m + 1) + 6)$ satırı vardır ve bu, $m$'nin bir polinomudur.

*Cevap.* $\operatorname{perm} M''$ değerini sorun, $2^N$ modülüne göre kalanını alın ve $4^{3m}$ ile bölün. Sonuç $s$'dir.
:::

::: example ex:shrp-zero-one (Bir tümce için sayılar)
$x_1 \vee x_2 \vee x_3$ için $m = 1$ ve $N = 10$'dur. Bir $1023$ elemanı $19$ yeni köşe gerektirir, dolayısıyla $M''$'nün $19 + 3 \cdot (3 \cdot 19 + 6) = 208$ satırı vardır. Permanentının $58$ ikili basamağı vardır. Son on basamağı $0111000000$'dır ve bu $448 = 64 \cdot 7$'dir.
:::

Bu indirgeme sayıyı korumaz, çünkü $s$ sayısının önünde başka basamaklar bulunur. $\mathrm{\#3SAT}$ fonksiyonundan, elemanları $0$ ve $1$ olan matrislerin permanentına sayıyı koruyan bir indirgeme bulunduğunu varsayalım. O zaman bir formül ancak ve ancak iki parçalı bir çizgenin bir mükemmel eşlemesi varsa sağlanabilirdir. Buna polinom zamanda karar verilir, dolayısıyla $\mathrm{P} = \mathrm{NP}$ çıkardı.

## Rastgele bir doğru

Bir asal modülüne göre permanent için, matrislerin çoğunda işe yarayan bir algoritma hepsi için bir algoritma verir. Bu, R. J. Lipton'a aittir [@lipton1991]. Bir $p$ asalı için $\mathbb{F}_p$, $p$ elemanlı cisim olsun.

::: theorem thm:shrp-lipton (Lipton) {lean="none: a statement about random matrices; the last step is Lagrange.interpolate in Mathlib"}
$n \geq 1$ olsun, $p > n + 1$ bir asal olsun ve $\beta$, $\mathbb{F}_p$ üzerindeki bütün $n \times n$ matrislerde, bunların $\delta$ oranındaki bir kısmı dışında, permanentla aynı değeri alan bir fonksiyon olsun. $A$, $\mathbb{F}_p$ üzerinde herhangi bir $n \times n$ matris olsun. $R$'yi bütün bu matrisler arasından düzgün dağılımla seçin ve $t = 1, \dots, n + 1$ için $v_t = \beta(A + tR)$ koyun. O zaman
$$ \operatorname{perm} A = \sum_{t=1}^{n+1} (-1)^{t-1} \binom{n+1}{t} \, v_t \qquad \text{şurada: } \mathbb{F}_p $$ {#eq:shrp-lipton}
eşitliği en az $1 - (n+1)\delta$ olasılıkla geçerlidir. $\delta \leq \frac{1}{3(n+1)}$ için bu olasılık en az $\frac23$'tür.
:::

$A + tR$ matrisleri $A$'dan geçen bir doğru üzerindedir (@fig:shrp-line).

::: figure fig:shrp-line {fig=d14-shrp-line width=0.95}
$\mathbb{F}_5$ üzerindeki matrislerin bir doğrusu ve beş noktasının permanentları. $t = 0$ noktası verilen matristir, öbür dördü rastgeledir.
:::

::: proof
$\mathbb{F}_p$ içinde $t \neq 0$ için $R \mapsto A + tR$ dönüşümü, bütün $n \times n$ matrislerin kümesinin birebir örten bir dönüşümüdür. Demek ki $A + tR$ düzgün dağılımlıdır. $p > n + 1$ olduğundan $1, \dots, n + 1$ sayıları $\mathbb{F}_p$ içinde $0$ değildir. Böylece her $t$ için $v_t$ değeri $\delta$ olasılıkla yanlıştır. Birleşim sınırı gereğince $n + 1$ değerin hepsi en az $1 - (n+1)\delta$ olasılıkla doğrudur.

Bütün değerler doğru olsun. $h(t) = \operatorname{perm}(A + tR)$ fonksiyonu, $a + tr$ biçiminde $n$ çarpanın çarpımlarının bir toplamıdır, dolayısıyla derecesi en çok $n$ olan bir polinomdur. Derecesi $d \geq 1$ olan bir polinomun $h(t+1) - h(t)$ farkının derecesi en çok $d - 1$'dir ve bir sabitin farkı $0$'dır. Demek ki $n + 1$ farktan sonra $0$ elde ederiz:
$$ \sum_{t=0}^{n+1} (-1)^{n+1-t} \binom{n+1}{t} \, h(t) = 0 . $$
$(-1)^{n+1}$ ile çarpın ve $h(0) = \operatorname{perm} A$ için çözün. Bu, @eq:shrp-lipton eşitliğidir.
:::

::: example ex:shrp-lipton (5 modülüne göre bir doğru)
$n = 3$ ve $p = 5$ olsun; böylece $p > n + 1$ olur. Şunları alın:
$$ A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 0 \end{pmatrix} , \qquad R = \begin{pmatrix} 2 & 0 & 3 \\ 3 & 2 & 4 \\ 2 & 2 & 1 \end{pmatrix} . $$
$t = 1, 2, 3, 4$ için permanentlar $2, 1, 3, 3$'tür. Formül $4 \cdot 2 - 6 \cdot 1 + 4 \cdot 3 - 3 = 11 \equiv 1$ verir. Bu, $\operatorname{perm} A = 1$ değeridir.
:::

::: corollary cor:shrp-average (Matrislerin çoğunda zor) {lean="none: a statement about machines with coins"}
$M$, bir $p$ asalı ve $\mathbb{F}_p$ üzerinde bir $n \times n$ matris alan, polinom zamanlı olasılıksal bir makine olsun. Bütün $n \geq 1$ ve $n + 1 < p \leq 32n^2$ olan bütün $p$ asalları için, düzgün dağılımlı rastgele bir matrisin permanentını en az $1 - \frac{1}{4(n+1)}$ olasılıkla bulduğunu varsayalım. O zaman polinom zamanlı olasılıksal bir makine, elemanları $0$ ve $1$ olan her matrisin permanentını en az $\frac23$ olasılıkla hesaplar.
:::

::: proof
@eq:shrp-lipton eşitliğini, çarpımları $n! \geq \operatorname{perm} A$ sayısından büyük olan birkaç asal modülüne göre kullanın ve kalanları birleştirin. Bu yalnızca fikirdir. Tam ispat @exr:shrp-average alıştırmasıdır. Orada üç nokta daha vardır: hilesiz paralar yalnızca neredeyse düzgün dağılımlı matrisler verir, $n + 1$ ile $32 n^2$ arasında yeterince asal bulunmalıdır ve bütün kalanlar aynı anda doğru olmalıdır.
:::

@thm:shrp-zero-one ile birlikte bu şunu söyler: permanent matrislerin çoğu için kolaysa, $\mathrm{\#P}$ içindeki her fonksiyon, rastgele seçimlerle, bütün girdiler için kolaydır. @exr:shrp-lipton-half, çoğundan çok daha azının yeterli olduğunu gösterir.

Permanentın bu türden ikinci bir özelliği vardır. Bir makine bir fonksiyonu, onun daha kısa kelimelerdeki kendi değerlerinden polinom zamanda hesaplıyorsa, bu fonksiyona **aşağı doğru öz indirgenebilir** (downward self-reducible) denir. Permanent için birinci satıra göre açarız:
$$ \operatorname{perm} M = \sum_{j=1}^{n} m_{1j} \operatorname{perm} M_{1j} , $$ {#eq:shrp-expand}
burada $M_{1j}$, $1$ satırı ve $j$ sütunu çıkarılmış $M$'dir. Permütasyonları $j = \sigma(1)$ değerine göre sınıflandırırsak bu, @eq:shrp-permanent eşitliğinden çıkar. Demek ki $n - 1$ satırlı matrisler hakkında $n$ soru yeterlidir. Bölüm 10, bir doğru üzerindeki polinomları benzer bir biçimde kullanır.

## Determinant olarak permanentlar

İki satır için, bir işareti değiştirirsek permanent determinant olur ve @ex:shrp-no-signs, üç satır için işaretlerin yetmediğini gösterir. Elemanları $x_{ij}$'lerin, derecesi en çok $1$ olan rasyonel katsayılı polinomları olan daha büyük bir matris alabilir ve determinantının $\operatorname{perm}(x_{ij})$ olması için gereken en küçük satır sayısını sorabiliriz. Bu sayı en çok $n$'nin bir polinomu kadar olsaydı ve matrisler polinom zamanda hesaplanabilseydi, $\mathrm{P} = \mathrm{NP}$ çıkardı.

2026 tarihli üç ön baskı böyle sınırlar iddia ediyor. Hiçbiri hakem denetiminden geçmemiştir ve bu kitaptaki hiçbir şey onlara dayanmaz. 24 Eylül tarihli birincisi, bir $n \times n$ matrisin permanentına eşit olan ya da ona yalnızca yaklaşan, karmaşık sayılar üzerindeki determinantlar hakkındadır. Bunların en az bir sabit çarpı $n^3$ satır gerektirdiğini iddia eder [@openai2026aq]. Öbür ikisi 24 Kasım tarihlidir ve kapıları $+$ ve $\times$ olan devrelerden söz eder. Biri, Valiant'ın, polinomlar için $\mathrm{P}$ ve $\mathrm{\#P}$ modelleri olan $\mathrm{VP}$ ve $\mathrm{VNP}$ sınıflarının [@valiant1979b] her cisim üzerinde farklı olduğunu iddia eder [@openai2026as]. Öbürü, karakteristiği $2$'den farklı olan cisimler üzerinde, permanentın devreleri için her polinomdan büyük olan bir alt sınır iddia eder [@openai2026ap].

::: check chk:shrp-zero-one
1. $w = 5$ ağırlığı için zinciri çizin. Kaç yeni köşesi vardır? $u$'dan $v$'ye giden yolları sayın.
2. @thm:shrp-zero-one ispatındaki modül neden $4^{3m} s$'den büyük olmalıdır? Modül $2^{6m}$ ise ne biliriz?
3. $p = n + 1$ ise @thm:shrp-lipton teoreminde ne ters gider?
:::
