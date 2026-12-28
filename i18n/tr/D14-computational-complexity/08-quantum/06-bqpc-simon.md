---
title: Simon problemi
source: content/D14-computational-complexity/08-quantum/06-bqpc-simon.md
source_hash: "5507c5d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi işaretlerin kazandığı bir problem veriyoruz. Girdi, yalnızca soru sorabildiğimiz bir fonksiyondur. Soruları sayarız.

## Sorular

::: definition def:bqpc-query (Kuantum sorgusu) {lean="none: Mathlib has no quantum circuits"}
$f : \{0, 1\}^n \to \{0, 1\}^l$ olsun. $f$'ye bir **kuantum sorgusu** (quantum query) ya da *soru*, $n + l$ kübit üzerindeki $\lvert x \rangle \lvert y \rangle \mapsto \lvert x \rangle \lvert y \oplus f(x) \rangle$ kapısıdır. Bir $A \subseteq \{0, 1\}^*$ kümesi ve $k \geq 0$ için $A$'ya bir soru, $u \in \{0, 1\}^k$ olmak üzere, $k + 1$ kübit üzerindeki $\lvert u \rangle \lvert b \rangle \mapsto \lvert u \rangle \lvert b \oplus A(u) \rangle$ kapısıdır; burada $u \in A$ ise $A(u) = 1$, değilse $A(u) = 0$'dır.

$\mathrm{BQP}^A$ sınıfı @def:bqpc-bqp içindeki gibi tanımlanır, ama devreler $A$'ya sorular da içerebilir. Devreleri yazan makinenin kâhini yoktur.
:::

Kapı kelimeleri permüte eder, dolayısıyla ortogonal bir matristir ve kendi tersidir. Rastgele bir algoritma için bir soru, cevabı $f(x)$ olan bir $x$ kelimesidir. Algoritma bir sonraki soruyu cevapları gördükten sonra seçebilir.

Uzunluğu $n$ olan $x, y$ kelimeleri için $x \cdot y$, $2$ modülüne göre $x_1 y_1 + \dots + x_n y_n$ toplamı olsun. $n$ kübitin her birine $H$ uygularsak, bir $x$ kelimesi $n$ durumun bir çarpımına gider ve çarpımı açarız:
$$ \lvert x \rangle \mapsto 2^{-n/2} \sum_{y \in \{0, 1\}^n} (-1)^{x \cdot y} \lvert y \rangle . $$ {#eq:bqpc-hadamard-all}

## Bir tur

**Simon problemi**nde (Simon's problem) bir $s \in \{0, 1\}^n$ kelimesi ve bütün $x, x'$ için şu *vaadi* sağlayan bir $f : \{0, 1\}^n \to \{0, 1\}^n$ fonksiyonu vardır:
$$ f(x) = f(x') \quad \text{ancak ve ancak şu durumda:} \quad x' = x \ \text{ ya da } \ x' = x \oplus s . $$ {#eq:bqpc-promise}
$f$'ye soru sorabiliriz ve $s$'yi isteriz. $s = 0^n$ için fonksiyon kelimelerin bir permütasyonudur. $s \neq 0^n$ için değerlerinin her birini tam olarak iki kez alır.

Algoritmanın bir turu, $0$ olarak başlayan $2n$ kübit kullanır. İlk $n$ kübitin her birine $H$ uygular, $f$'ye bir kez sorar, ilk $n$ kübitin her birine yeniden $H$ uygular ve onları ölçer (@fig:bqpc-simon).

::: figure fig:bqpc-simon {fig=d14-bqpc-simon width=0.85}
Simon algoritmasının bir turu. Her çizgi $n$ kübiti, $H$ yazılı bir kutu da bunların her birine uygulanan bir Hadamard kapısını gösterir. Alttaki çizgi sorudan sonra kullanılmaz, ama değerleri yolların ikişer ikişer buluşmasını sağlar.
:::

::: theorem thm:bqpc-simon (Simon) {lean="none: Mathlib has no quantum circuits and no randomized algorithms with questions"}
$n \geq 1$ olsun ve $f$ ile $s$, @eq:bqpc-promise içindeki gibi olsun.

1. Bir turun $y$ sonucu $V_s = \{ y \in \{0, 1\}^n : s \cdot y = 0 \}$ uzayında düzgün dağılımlıdır.
2. $n + 2$ turdan sonra bir algoritma $s$'yi $\frac34$'ten büyük olasılıkla bulur. $n + 2$ soru kullanır.
3. Rastgele bir algoritmanın en çok $q$ soru sorduğunu ve böyle her $f$ için $s = 0^n$ olup olmadığına en az $\frac23$ olasılıkla karar verdiğini varsayalım. O zaman $q (q - 1) \geq \frac23 (2^n - 1)$ olur.
:::

::: proof (@thm:bqpc-simon, Madde 1'in ispatı)
Son Hadamard kapılarından önce durum $2^{-n/2} \sum_x \lvert x \rangle \lvert f(x) \rangle$'tir. @eq:bqpc-hadamard-all gereğince bu kapılardan sonra şudur:
$$ 2^{-n} \sum_{y} \sum_{x} (-1)^{x \cdot y} \lvert y \rangle \lvert f(x) \rangle . $$
*$s \neq 0^n$ olsun.* $f$'nin her $v$ değeri iki kelimeden, $x$ ve $x \oplus s$'den gelir. Demek ki $\lvert y \rangle \lvert v \rangle$'nin genliği şudur:
$$ 2^{-n} \bigl( (-1)^{x \cdot y} + (-1)^{(x \oplus s) \cdot y} \bigr) = 2^{-n} (-1)^{x \cdot y} \bigl( 1 + (-1)^{s \cdot y} \bigr) . $$
Bu, $s \cdot y = 1$ ise $0$, $s \cdot y = 0$ ise $\pm 2^{1-n}$'dir. $2^{n-1}$ tane $v$ değeri vardır, dolayısıyla $s \cdot y = 0$ olan her $y$'nin olasılığı $2^{n-1} \cdot 4^{1-n} = 2^{1-n}$'dir. Bu, $1 / |V_s|$'dir.

*$s = 0^n$ olsun.* O zaman her genlik $\pm 2^{-n}$'dir ve $2^n$ değer vardır. Her $y$'nin olasılığı $2^{-n}$'dir ve $V_s$ bütün kelimeleri içerir.
:::

::: example ex:bqpc-simon-three (Üç bit)
$n = 3$ ve $s = 110$ olsun. O zaman $2$ modülüne göre $s \cdot y = y_1 + y_2$'dir ve sonuçlar, her biri $\frac14$ olasılıkla, $000$, $001$, $110$ ve $111$'dir. Bütün kelimelerin küpünde bir düzlem oluştururlar (@fig:bqpc-simon-lines). $001$ ve $111$ sonuçları birlikte $s_3 = 0$ ve $s_1 + s_2 + s_3 = 0$ denklemlerini verir. Demek ki $s$, $000$ ya da $110$'dur.
:::

::: figure fig:bqpc-simon-lines {fig=d14-bqpc-simon-lines width=0.6}
$s = 110$ için, bir küpün köşeleri olarak uzunluğu $3$ olan kelimeler. Gri düzlem olası dört $y$ sonucunu içerir. Kesikli çizgiler, $f$'nin aynı değeri aldığı $x$ ve $x \oplus s$ ikililerini birleştirir.
:::

## Yeterince denklem

Her $y$ sonucu, iki elemanlı cisim üzerinde bir $s \cdot y = 0$ denklemidir. Yeterince bağımsız denkleme ihtiyacımız vardır.

::: lemma lem:bqpc-span (Rastgele vektörler gerer) {lean="none: Mathlib has the size of such spaces, but no statement on the span of random vectors"}
$V$, iki elemanlı cisim üzerinde $d$ boyutlu bir vektör uzayı olsun. $V$'nin bağımsız ve düzgün dağılımlı $k$ vektörünün $V$'yi germemesi olasılığı $2^{d-k}$'den küçüktür.
:::

::: proof
$V$'yi germiyorlarsa hepsi $d - 1$ boyutlu ortak bir altuzayda bulunur. Böyle bir altuzay, $V$'den cisme sıfırdan farklı bir doğrusal dönüşümün çekirdeğidir ve bu dönüşümlerden $2^d - 1$ tane vardır. Her çekirdek $V$'nin vektörlerinin yarısını içerir, dolayısıyla $k$ vektörün hepsini $2^{-k}$ olasılıkla içerir. Bu olasılıkların toplamı $2^d \cdot 2^{-k}$'den küçüktür.
:::

::: proof (@thm:bqpc-simon, Madde 2'nin ispatı)
Algoritma, $n + 2$ tane $t \cdot y = 0$ denkleminin $t$ çözümlerini yok etmeyle bulur. $t = 0^n$ tek çözümse $0^n$ cevabını verir. Tam olarak bir başka çözüm varsa cevap olarak onu verir. Öbür bütün durumlarda $0^n$ cevabını verir.

$V_s$ uzayının boyutu $s = 0^n$ ise $n$, değilse $n - 1$'dir. Sonuçlar $V_s$'yi geriyorsa çözümler $V_s$'ye ortogonal olan kelimelerdir. $d$ boyutlu bir uzaya ortogonal olan kelimelerin sayısı $2^{n-d}$'dir ve $0^n$ ile $s$ bunların arasındadır. Demek ki başkası yoktur ve cevap doğrudur. @lem:bqpc-span gereğince sonuçlar $2^{n - (n+2)} = \frac14$'ten küçük bir olasılıkla $V_s$'yi germez.
:::

Simülatörde bir tur aşağıdadır. `Query` fonksiyonu `f`'ye bir soru uygular ve `Measure` bütün kübitleri ölçer. `rng` argümanı ölçüm için rastgele sayıları verir.

```go file=examples/D14/quantum/simon.go region=simon
// Round is one round of Simon's algorithm: a random word y with y.s = 0 for the hidden word s of f.
func Round(n int, f func(uint64) uint64, rng *rand.Rand) uint64 {
    psi := Basis(2*n, 0)
    for q := range n {
        psi.Hadamard(q)
    }
    psi.Query(n, f)
    for q := range n {
        psi.Hadamard(q)
    }
    return psi.Measure(rng) & (1<<n - 1)
}
```

`Simon` fonksiyonu turları çalıştırır ve denklemleri çözer. Her yeni kelime, $0$ olana ya da yeni bir satır hâline gelene kadar, en yüksek biti aynı olan saklanmış satırlara eklenir.

```go file=examples/D14/quantum/simon.go region=solve
// Simon runs k rounds. It returns the only nonzero word that fulfils all equations y.s = 0 if the
// rank is n-1, and 0 otherwise. The second value is the rank.
func Simon(n, k int, f func(uint64) uint64, rng *rand.Rand) (s uint64, rank int) {
    row := make([]uint64, n) // row[i] is 0 or has its highest bit at the place i
    for range k {
        y := Round(n, f, rng)
        for i := n - 1; i >= 0 && y != 0; i-- {
            if y>>i&1 == 1 {
                if row[i] == 0 {
                    row[i] = y
                    rank++
                }
                y ^= row[i]
            }
        }
    }
    if rank != n-1 {
        return 0, rank
    }
    for i := range n { // the place without a row is the free bit of s
        if row[i] == 0 || bits.OnesCount64(row[i]&s)%2 == 1 {
            s |= 1 << i
        }
    }
    return s, rank
}
```

## Rastgele seçimler yapan makineler

::: proof (@thm:bqpc-simon, Madde 3'ün ispatı)
Fikir şudur: iki soru $s$ kadar farklı olana dek $f$'nin cevapları, $s = 0^n$ için ve rastgele bir $s$ için aynı görünür.

$q \geq 2^n$ ise iddia doğrudur. Demek ki $q < 2^n$ olsun. Algoritmanın tam olarak $q$ farklı kelime sorduğunu kabul edebiliriz. Cevapları bir tabloda tutar ve bir soruyu tekrarlaması gerekmez; fazladan sorular da zarar vermez.

*İki rastgele fonksiyon.* Uzunluğu $n$ olan farklı $z_1, z_2, \dots, z_q$ kelimelerini rastgele seçin ve algoritmanın rastgele seçimlerini sabitleyin. Birinci durumda $s = 0^n$ olsun ve $f$ rastgele bir permütasyon olsun. O zaman $i$ numaralı soruya cevap olarak $z_i$ kelimesini verebiliriz. $x_1, \dots, x_q$ bu çalışmadaki sorular olsun. İkinci durumda $s$, sıfırdan farklı $2^n - 1$ kelime arasında düzgün dağılımlı, bütün $z_i$'lerden ve rastgele seçimlerden bağımsız olsun ve $f$, $s$ için vaadi sağlayan rastgele bir fonksiyon olsun. Her yeni $\{x, x \oplus s\}$ çifti rastgele yeni bir değer alır. Demek ki hiçbir iki soru $s$ kadar farklı olmadığı sürece $i$ numaralı soruya cevap olarak yine $z_i$ verebiliriz.

*Fark.* $s$, $i < j$ olan $x_i \oplus x_j$ kelimelerinden hiçbiri değilse iki çalışma aynıdır. $x_i$'ler $s$'ye bağlı değildir. Böyle en çok $\frac{q (q-1)}{2}$ kelime vardır, dolayısıyla çalışmalar en çok $\delta = \frac{q (q-1)}{2 (2^n - 1)}$ olasılıkla farklıdır. Algoritma “$s = 0^n$” cevabını birinci durumda en az $\frac23$ olasılıkla, ikinci durumda en çok $\frac13$ olasılıkla verir. Bu her $f$ için, dolayısıyla rastgele bir $f$ için de geçerlidir. Buradan $\frac13 \leq \delta$ çıkar.
:::

D. R. Simon'ın makalesinin dergi sürümü 1997 tarihlidir [@simon1997]. $n = 20$ için kuantum algoritması $22$ soru gerektirir ve $\frac14$'ten küçük olasılıkla başarısız olur. $s = 0^n$ olup olmadığına en az $\frac23$ olasılıkla karar veren, rastgele seçimler yapan bir algoritma en az $837$ soru gerektirir. Bu, doğum günü problemidir: $s \neq 0^n$ için $1024$ farklı rastgele soru, aynı değeri alan iki kelimeyi $0.393$ olasılıkla, $1206$ soru ise $\frac12$'nin üstünde bir olasılıkla bulur.

## Bir kâhin

::: corollary cor:bqpc-simon-oracle (Bir kâhinle BPP ve BQP) {lean="none: Mathlib has no classes defined by time and no quantum circuits"}
$\mathrm{BQP}^A \not\subseteq \mathrm{BPP}^A$ olan karar verilebilir bir $A$ kümesi vardır.
:::

Burada $\mathrm{BPP}^A$, @def:phie-relativized içindeki gibi bir soru şeridinde $A$ kâhini olan olasılıksal makineler için $\mathrm{BPP}$ sınıfıdır.

::: proof
*Kod.* Her $n \geq 1$ için $f_n$, @eq:bqpc-promise içindeki gibi bir fonksiyon olsun. $f_n(x)$'in $j$ numaralı harfi $1$ ise $A$ kümesi, $|x| = n$ ve $1 \leq j \leq n$ olmak üzere, uzunluğu $2n$ olan $x \, 1^j \, 0^{n-j}$ kelimesini içerir. Başka hiçbir kelime içermez. $L$, $n \geq 1$ olan ve $f_n$'nin gizli kelimesinin $0^n$ olmadığı bütün $1^n$'lerin kümesi olsun.

*$L \in \mathrm{BQP}^A$.* Bir devre, $A$'ya $n$ soruyla $f_n$'yi sorar: $j = 1, \dots, n$ için ikinci yarının $j$ numaralı harfini $0$'dan $1$'e değiştirir ve hedef olarak $y_j$ kübitiyle sorar. Sonra bu harfleri geri değiştirir. Devre $n + 2$ turu, ölçümler olmadan, ayrı kübitler üzerinde yapar. @thm:bqpc-classical gereğince ardından bir Toffoli kapıları devresi, girdinin $1^n$ olması ve $n + 2$ sonucun $\{0, 1\}^n$ uzayını germemesi koşulunun sağlanıp sağlanmadığına karar verir. Çıktı budur. $1^n \in L$ ise cevap her zaman $1$'dir, çünkü bütün sonuçlar $V_s$ içindedir. $1^n \notin L$ ise $\frac14$'ten küçük olasılıkla $1$'dir (@lem:bqpc-span). $\{1\}^*$ içinde olmayan bütün girdiler için ve $n = 0$ için cevap $0$'dır.

*$L \notin \mathrm{BPP}^A$.* @sec:phie-two-oracles kısmındaki gibi, saatli olasılıksal kâhinli makinelerin bir $M_1, M_2, \dots$ listesi vardır. Her kâhinle $M_i$, bir $p_i$ polinomu için $p_i$ zamanda çalışır. $\mathrm{BPP}^A$'nın her kümesine, $A$ kâhinli bir $M_i$ en çok $\frac13$ hatayla karar verir. Bütün $n$ için $f_n(x) = x$ ile başlayın. Aşama $i \geq 1$'de şu koşulları sağlayan en küçük $n_i$'yi seçin:
$$ n_i > n_{i-1} , \qquad 2 n_i > p_j(n_j) \ \text{ şu değerler için: } j < i , \qquad p_i(n_i)^2 < \tfrac23 (2^{n_i} - 1) , $$ {#eq:bqpc-stage}
burada $n_0 = 0$'dır ve ikinci koşul bütün $j$ değerleri içindir. Şimdi $f_{n_i}$, vaadi sağlayan bütün fonksiyonları dolaşsın ve öbür $f_n$'leri oldukları gibi bırakın. $1^{n_i}$ üzerinde $M_i$ makinesi en çok $p_i(n_i)$ kelime sorar ve her cevap $f_{n_i}$'nin en çok bir değerini gerektirir. @thm:bqpc-simon, Madde 3 gereğince, bu fonksiyonların her biri için en az $\frac23$ olasılıkla doğru olamaz. $f_{n_i}$'yi, bunun sağlanmadığı ilk fonksiyon olarak sabitleriz.

Sonraki aşamalar $A$'yı yalnızca, $k > i$ olmak üzere, uzunluğu $2 n_k > p_i(n_i)$ olan kelimelerde değiştirir ve $M_i$, $1^{n_i}$ üzerinde böyle bir kelimeyi hiçbir zaman sormaz. Demek ki son $A$ ile de $M_i$ makinesi $L$'ye en çok $\frac13$ hatayla karar vermez. Her aşama sonlu bir aramadır, dolayısıyla $A$ karar verilebilirdir.
:::

@thm:bqpc-pp teoreminden sonraki açıklama gereğince her $A$ için $\mathrm{BQP}^A \subseteq \mathrm{PP}^A$ olur; burada $M$, bir yol bir sorudan geçtiğinde kâhine sorar. Burada $\mathrm{PP}^A$, $A$ kâhinli makineler için $\mathrm{PP}$ sınıfıdır.

::: check chk:bqpc-simon
1. $n = 3$ ve $s = 111$ olsun. Hangi $y$ sonuçları ortaya çıkabilir?
2. Rastgele bir algoritma aynı kelimeyi iki kez sorarsa neden hiçbir şey kazanmaz?
3. @cor:bqpc-simon-oracle ispatında $f_n$ fonksiyonları neden hiçbir aşamanın kullanmadığı uzunluklar için de vaadi sağlamalıdır?
:::
