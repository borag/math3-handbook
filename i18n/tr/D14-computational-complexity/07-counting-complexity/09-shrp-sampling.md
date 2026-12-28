---
title: Örneklemeyle sayma
source: content/D14-computational-complexity/07-counting-complexity/09-shrp-sampling.md
source_hash: "87796f59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazı sayma problemlerinde, önceki kısımdaki kâhinin yerini rastgele örnekler alır. Bir örnek, büyüklüğünü bildiğimiz bir kümeden alınan rastgele bir nesnedir ve onun, ölçmek istediğimiz kısımda ne sıklıkla bulunduğunu sayarız.

## Yaklaşım şemaları

::: definition def:shrp-fpras (Bir sayım için yaklaşım şeması) {lean="none: Mathlib has no class of counting functions and no probabilistic machines in polynomial time"}
$f \colon \{0, 1\}^* \to \{0, 1, 2, \dots\}$ olsun. $f$ için bir **tam polinom zamanlı rastgele yaklaşım şeması** (fully polynomial randomized approximation scheme), bir $x$ kelimesi ve $e \geq 1$ olmak üzere bir $1^e$ kelimesi alan olasılıksal bir makinedir. $|x| + e$'ye göre polinom zamanda çalışır ve en az $\frac34$ olasılıkla $|F - f(x)| \leq \frac1e \, f(x)$ olan bir $F$ rasyonel sayısı hesaplar.
:::

$e$ sayısı birli yazılışla verilir. $O(k)$ bağımsız sonucun ortancasını alırsak $\frac34$ olasılığı $1 - 2^{-k}$ olur. $f(x) = 0$ için şema en az $\frac34$ olasılıkla $0$ cevabını vermelidir. Bunun bir bedeli vardır.

::: proposition prop:shrp-no-scheme (#SAT için bir şema) {lean="none: a statement about probabilistic machines"}
$\mathrm{\#SAT}$ fonksiyonunun tam polinom zamanlı rastgele bir yaklaşım şeması varsa $\mathrm{NP} = \mathrm{RP}$ olur.
:::

::: proof
Şemayı $e = 2$ ile çalıştırın. $\varphi$ sağlanabilir ise en az $\frac34$ olasılıkla $F \geq \frac12 \mathrm{\#SAT}(\varphi) > 0$, aksi hâlde en az $\frac34$ olasılıkla $F = 0$ olur. Demek ki $\mathrm{SAT} \in \mathrm{BPP}$ ve $\mathrm{NP} \subseteq \mathrm{BPP}$ olur. O zaman @exr:bppr-np-in-bpp gereğince $\mathrm{NP} = \mathrm{RP}$ olur.
:::

## Disjonktif normal biçimdeki formüller

Bir *terim*, literallerin bir tümel evetlemesidir; *disjonktif normal biçimdeki* bir formül ise terimlerin $t_1 \vee \dots \vee t_m$ tikel evetlemesidir. Çelişkisiz bir terim onu sağlanabilir yapar, ama kesin sayım zordur. $\varphi$, $n$ değişkenli bir CNF ise $\neg \varphi$'nin her tümce için bir terimi olan bir disjonktif normal biçimi vardır ve onu sağlayan $2^n - \mathrm{\#SAT}(\varphi)$ atama vardır. Demek ki bu sayım $\mathrm{\#P}$-tamdır.

Basit yöntem rastgele atamalar seçer ve iyi olanları sayar. Bütün atamaların yalnızca $2^{-n/2}$ oranındaki bir kısmı iyiyse, büyük $n$ için bu yöntem polinom zamanda, yüksek olasılıkla, bunların hiçbirini görmez (@exr:shrp-naive). R. M. Karp, M. Luby ve N. Madras daha küçük bir kümeden seçer [@karplubymadras1989].

Bütün terimlerin kümelerini yan yana koyarız. O zaman beş terimi sağlayan bir atama beş kez ortaya çıkar ve onu yalnızca bir kez, sağladığı ilk terimde sayarız.

::: theorem thm:shrp-karp-luby (Karp ve Luby) {lean="none: a statement about probabilistic machines in polynomial time"}
Disjonktif normal biçimdeki bir formülü sağlayan atamaların sayısının, tam polinom zamanlı rastgele bir yaklaşım şeması vardır. Çelişkisiz $m$ terim ve $\frac1e$ hatası için $8 m e^2$ örnek yeterlidir.
:::

::: proof
*Boş durumlar.* Bir değişkeni ve onun değillemesini içeren bütün terimleri çıkarın, çünkü hiçbir atama onları sağlamaz. Hiç terim kalmadıysa $0$ cevabını verin; bu kesindir. $m \geq 1$ olmak üzere $t_1, \dots, t_m$ öbür terimler olsun ve $n$, formülün değişkenlerinin sayısı olsun.

*İki küme.* $S_i \subseteq \{0, 1\}^n$, $t_i$'yi sağlayan atamaların kümesi olsun. $t_i$, $l_i$ değişken içeriyorsa $|S_i| = 2^{n - l_i}$ olur. Şunlar verilsin:
$$ U = \{ (i, a) : 1 \leq i \leq m , \ a \in S_i \} , \qquad V = \{ (i, a) \in U : a \notin S_1 \cup \dots \cup S_{i-1} \} . $$
Sağlayan her $a$ ataması $V$'nin tam olarak bir ikilisinde, sağladığı ilk terimle olan ikilide bulunur. Demek ki $|V| = |S_1 \cup \dots \cup S_m| = s$, istediğimiz sayıdır. Ayrıca $|U| = \sum_i |S_i| \leq m s$ olur, çünkü her $S_i$'nin en çok $s$ elemanı vardır.

*Bir örnek.* $2^L$, $2$'nin $2^L \geq |U|$ olan en küçük kuvveti olsun. $L$ hilesiz para atan bir makine, düzgün dağılımlı bir $z \in \{0, \dots, 2^L - 1\}$ sayısı elde eder. $z \geq |U|$ ise örnek isabet değildir. $z < |U|$ ise makine, terimlerin sırasında $U$'nun $z$ numaralı ikilisini alır. Mümkün olduğu sürece $z$'den $|S_1|, |S_2|, \dots$ sayılarını çıkarır ve kalanın ikili basamakları serbest değişkenlerin değerleridir. İkili $V$ içindeyse örnek bir *isabettir*. Demek ki bir isabetin olasılığı $\rho = s \, 2^{-L}$'dir. $2^L < 2 |U|$ olduğundan şu geçerlidir:
$$ \rho \geq \frac{s}{2 |U|} \geq \frac{1}{2m} . $$ {#eq:shrp-hits}

*Hata.* $H$ isabetli $t = 8 m e^2$ bağımsız örnek alın ve $F = 2^L H / t$ olsun. $F$'nin ortalaması $2^L \rho = s$'dir ve şu geçerlidir:
$$ \frac{\operatorname{Var}(F)}{s^2} = \frac{\rho (1 - \rho)}{t \rho^2} \leq \frac{1}{t \rho} \leq \frac{2m}{8 m e^2} = \frac{1}{4 e^2} . $$
@thm:chebyshev-inequality gereğince $|F - s| > \frac1e s$ olması olasılığı en çok $e^2 \cdot \frac{1}{4 e^2} = \frac14$'tür. Her örnek polinom zamana mal olur.
:::

$U$ kümesi $V$'nin en çok $m$ katı büyüklüktedir, $\{0, 1\}^n$ ise üstel bir çarpanla daha büyük olabilir.

::: example ex:shrp-karp-luby (Üç terim)
$n = 6$ olsun ve şu formülü alın:
$$ (x_1 \wedge x_2 \wedge x_3 \wedge x_4) \vee (x_3 \wedge x_4 \wedge x_5 \wedge x_6) \vee (\neg x_1 \wedge x_2 \wedge x_5 \wedge x_6) . $$
Her terim iki değişkeni serbest bırakır, dolayısıyla $|S_1| = |S_2| = |S_3| = 4$ ve $|U| = 12$ olur. $111111$ kelimesi $S_1$ ve $S_2$ içindedir, $011111$ kelimesi $S_2$ ve $S_3$ içindedir ve $S_1 \cap S_3$ boştur. Demek ki $s = 12 - 2 = 10$ olur. Burada $2^L = 16$'dır ve bir örnek $\frac{10}{16}$ olasılıkla isabettir. Rastgele bir atama $\frac{10}{64}$ olasılıkla iyidir. $\%5$ hata için teorem $8 \cdot 3 \cdot 400 = 9600$ örnek ister.
:::

Yöntemin programı aşağıdadır. $n$ bitlik bir kelime bir sayıdır. `Term` türünden bir değerin böyle iki sayısı vardır: $1$ olması gereken değişkenler için `Pos` ve $0$ olması gerekenler için `Neg`. `assignment` yöntemi, $z$'nin ikili basamaklarını serbest değişkenlere yerleştirir. `first` fonksiyonu, bir atamanın sağladığı ilk terimi bulur.

```go file=examples/D14/counting/karpluby.go region=karp-luby
// KarpLuby estimates the number of assignments of n <= 50 bits that fulfil at least one term. It
// takes 8 m e^2 samples for m terms, and the error is at most 1/e with probability at least 3/4.
func KarpLuby(n int, terms []Term, e int, rng *rand.Rand) float64 {
    var good []Term // the terms without a contradiction
    var size []uint64
    var all uint64 // the number of pairs (term, assignment that fulfils it)
    for _, t := range terms {
        if t.Pos&t.Neg == 0 {
            free := n - bits.OnesCount64(t.Pos|t.Neg)
            good, size = append(good, t), append(size, 1<<free)
            all += 1 << free
        }
    }
    if len(good) == 0 {
        return 0
    }
    box := uint64(1) << bits.Len64(all-1) // the least power of 2 that is at least all
    samples, hits := 8*len(good)*e*e, 0
    for range samples {
        z := rng.Uint64() & (box - 1)
        i := 0
        for i < len(good) && z >= size[i] {
            z -= size[i]
            i++
        }
        if i < len(good) && first(good, good[i].assignment(z)) == i {
            hits++
        }
    }
    return float64(box) * float64(hits) / float64(samples)
}
```

$20$ değişkenli, $12$ terimli on rastgele formül için, $e = 20$ ile, hatası her seferinde yüzde birin altındaydı.

## Örnekler ve sayımlar

Sayımlar örnek verir. Her formülü sağlayan atamaları sayabilirsek, bunlardan birini bit bit, düzgün dağılımla seçebiliriz (@exr:shrp-sampling). Öbür yönde, $x_1 = 1$ olan örneklerin oranı, sayımın iki parçaya nasıl bölündüğünü gösterir ve daha büyük parçayla devam ederiz. M. R. Jerrum, L. G. Valiant ve V. V. Vazirani bunu, sertifikaları bit bit seçilebilen ve geri kalanı aynı türden bir problem olan bütün problemler için kesinleştirdi [@jerrumvaliantvazirani1986]. Bu problemler için ancak ve ancak sertifikaları neredeyse düzgün dağılımla seçen bir makine varsa tam polinom zamanlı rastgele bir yaklaşım şeması vardır. Bu makinenin dağılımı düzgün dağılımdan en çok $\varepsilon$ kadar farklı olabilir ve zamanı $|x|$ ve $\log \frac{1}{\varepsilon}$ cinsinden polinomdur. Bunu ispatsız ifade ediyoruz.

::: theorem thm:shrp-permanent-scheme (Jerrum, Sinclair ve Vigoda) {lean="none: stated only; a statement about probabilistic machines"}
Elemanları $0$ ve $1$ olan bir kare matrisin permanentının tam polinom zamanlı rastgele bir yaklaşım şeması vardır. Aynısı, elemanları ikili yazılışla verilen negatif olmayan tam sayılar olan matrisler için de geçerlidir.
:::

Bunu ispatlamıyoruz [@jerrumsinclairvigoda2004]. Örnekler, iki parçalı bir çizgenin eşlemeleri üzerindeki bir Markov zincirinden gelir.

::: pitfall pit:shrp-scheme-hardness (Tam, ama yaklaşması kolay)
Elemanları $0$ ve $1$ olan bir matrisin permanentı $\mathrm{\#P}$-tamdır ve bir yaklaşım şeması vardır. $\mathrm{\#SAT}$ da $\mathrm{\#P}$-tamdır ve $\mathrm{NP} = \mathrm{RP}$ olmadıkça şeması yoktur. Bu bir çelişki değildir. Permanenta indirgeme, cevabın büyük bir sayı modülüne göre kalanını alır ve küçük bir bağıl hata bu kalanı bozar.
:::

İki parçalı olsun olmasın bütün sonlu basit çizgelerin mükemmel eşlemeleri için, 23 Eylül 2026 tarihli bir ön baskı böyle bir şema iddia ediyor [@openai2026ar]. Hakem denetiminden geçmemiştir ve bu kitaptaki hiçbir şey ona dayanmaz.

::: check chk:shrp-sampling
1. Disjonktif normal biçimdeki bir formülün iki terimi $x_1$ ve $x_2$'dir ve $n = 2$'dir. $|U|$, $s$, $2^L$ ve bir isabetin olasılığı nedir?
2. @thm:shrp-karp-luby ispatında $U$'nun bütün ikililerini isabet sayarsak ne ters gider?
3. @thm:shrp-karp-luby içindeki şema, $2^n$ eksi $\neg \varphi$'nin sayımı olarak, bir $\varphi$ CNF'sinin $\mathrm{\#SAT}$ değeri için bir şema verir mi?
:::
