---
title: Kapı devreleri
source: content/D14-computational-complexity/08-quantum/03-bqpc-circuits.md
source_hash: "a7f08ec5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kapılar

$k$ kübit üzerinde bir **kuantum kapısı** (quantum gate), $2^k$ satırlı bir ortogonal matristir. Onu, $m$ kübitin bir durumunun seçilmiş $k$ kübitine uygulayabiliriz. Öbür $m - k$ harfin her değeri için $2^k$ genlikten oluşan bir vektör vardır ve bu vektörlerin her birini matrisle çarparız. Bu, karelerin toplamını korur. Demek ki durumlar durumlara gider.

Şu kapıları kullanırız; burada $a, b, c \in \{0, 1\}$'dir ve $\oplus$, $2$ modülüne göre toplamdır.

1. *Hadamard kapısı* $H$, @sec:bqpc-opening kısmındaki kuantum parasıdır:
$$ H \lvert a \rangle = \tfrac{1}{\sqrt2} \bigl( \lvert 0 \rangle + (-1)^a \lvert 1 \rangle \bigr) , \qquad H = \tfrac{1}{\sqrt2} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} . $$
2. *Toffoli kapısı* $T$, ilk iki kübit $1$ ise üçüncüsünü tersine çevirir: $T \lvert abc \rangle = \lvert a \, b \, (c \oplus ab) \rangle$.
3. *Kontrollü NOT*, birinci kübit $1$ ise ikincisini tersine çevirir: $\lvert ab \rangle \mapsto \lvert a \, (b \oplus a) \rangle$.
4. *Pauli kapıları* $X \lvert a \rangle = \lvert 1 \oplus a \rangle$ ve $Z \lvert a \rangle = (-1)^a \lvert a \rangle$.

2 ve 3 numaralı kapılar ile $X$ kapısı kelimeleri permüte eder. Listenin her kapısı kendi tersidir. Bir kübitin durumlarının çemberi üzerinde $H$ bir yansımadır (@fig:bqpc-circle).

::: figure fig:bqpc-circle {fig=d14-bqpc-circle width=0.55}
Bir kübitin $\cos \alpha \lvert 0 \rangle + \sin \alpha \lvert 1 \rangle$ durumları. $H$ kapısı, açısı $\frac{\pi}{8}$ olan kesikli doğruya göre yansımadır. $\lvert 0 \rangle$ ile $\frac{1}{\sqrt2} (\lvert 0 \rangle + \lvert 1 \rangle)$'in, $\lvert 1 \rangle$ ile de $\frac{1}{\sqrt2} (\lvert 0 \rangle - \lvert 1 \rangle)$'in yerlerini değiştirir.
:::

::: example ex:bqpc-toffoli (Matris olarak Toffoli kapısı)
Kelimelerin $000, 001, \dots, 111$ sırasında $T$'nin matrisi, son iki satırının yerleri değiştirilmiş birim matristir:
$$ T = \begin{pmatrix} I_6 & 0 \\ 0 & X \end{pmatrix} , \qquad X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
Burada $I_6$'nın, $ab = 0$ olan kelimeler için altı satırı vardır.
:::

Birinci kübiti $1$ olan bir Toffoli kapısı kontrollü bir NOT'tur, ilk iki kübiti $1$ olan ise $X$'tir. Ama $T \lvert 000 \rangle = \lvert 000 \rangle$'dır: Toffoli kapıları sıfırlardan hiçbir zaman bir $1$ yapmaz. Bu yüzden devrelerimiz $1$ olarak başlayan iki kübit alır. Bir Toffoli kapısı bunlardan, $0$ olarak başlayan kübitler üzerinde başka birler yapar.

::: definition def:bqpc-circuit (Kuantum devresi) {lean="none: Mathlib has no quantum circuits"}
$m$ kübit üzerinde bir **kuantum devresi** (quantum circuit), her biri uygulandığı farklı kübitlerin bir listesiyle verilen kapıların sonlu bir dizisidir. Başka bir şey söylenmedikçe her kapı bir Hadamard kapısı ya da bir Toffoli kapısıdır. *Büyüklük* kapıların sayısıdır.
:::

Bir $Q$ devresinin doğrusal dönüşümü için de $Q$ yazarız. Ters kapıları ters sırada uygularsak $Q^{-1}$ ters dönüşümünü elde ederiz. Hadamard ve Toffoli kapıları için bu, sondan okunan aynı kapı listesidir.

Programda $q$ kübiti, `x` indisinin $q$ bitidir ve `x | 1<<q`, bu yerde $1$ olan kelimedir.

```go file=examples/D14/quantum/quantum.go region=gates
// State has the amplitudes of the basis states of some qubits. Qubit q is bit q of the index.
type State []float64

// Basis returns the basis state x of m qubits.
func Basis(m int, x uint64) State {
    s := make(State, 1<<m)
    s[x] = 1
    return s
}

// Hadamard applies a Hadamard gate to the qubit q.
func (s State) Hadamard(q int) {
    for x := range s {
        if y := x | 1<<q; y != x { // x has the letter 0 at the place q, and y has the letter 1
            s[x], s[y] = (s[x]+s[y])/math.Sqrt2, (s[x]-s[y])/math.Sqrt2
        }
    }
}

// Toffoli flips the qubit c in the basis states in which the qubits a and b are 1.
func (s State) Toffoli(a, b, c int) {
    for x := range s {
        if y := x | 1<<c; y != x && x>>a&1 == 1 && x>>b&1 == 1 {
            s[x], s[y] = s[y], s[x]
        }
    }
}
```

Vektörün $2^m$ elemanı vardır, dolayısıyla bu simülasyon üstel alan kullanır. Yaklaşık $25$ kübit için iyidir.

## Çöp bırakmayan klasik devreler

Bir Boole devresi bilgi kaybeder: $a \wedge b = 0$'dan $a$ ve $b$'yi bulamayız. Toffoli kapıları bilgi kaybedemez. Girdileri korurlar ve sonucu bir başka bite eklerler. Ara sonuçlar *çöptür*. Çöp zararlıdır, çünkü yollar yalnızca aynı kelimede bitiyorsa birbirini götürür ve çöp kelimeleri farklılaştırır. Çözüm; hesaplamak, sonucu kopyalamak ve geriye doğru hesaplamaktır (@fig:bqpc-uncompute).

::: figure fig:bqpc-uncompute {fig=d14-bqpc-uncompute width=1}
@lem:bqpc-reversible içindeki devre. Her çizgi birkaç kübiti gösterir ve zaman soldan sağa akar. Birinci kutu çalışma kübitlerini doldurur, ortadaki kapılar sonucu $y$'ye ekler, son kutu da çalışma kübitlerini temizler.
:::

$n$ girdili bir Boole devresinin bir kapı listesi olduğunu hatırlayın. Her kapı, $16$ tane $\{0, 1\}^2 \to \{0, 1\}$ fonksiyonundan birini iki düğüme uygular; burada bir düğüm bir sabit, bir girdi ya da daha önceki bir kapıdır. Düğümlerin bazıları çıktılardır. Aynı uzunluktaki $y$ ve $z$ kelimeleri için $y \oplus z$, $2$ modülüne göre toplamların kelimesi olsun.

::: lemma lem:bqpc-reversible (Tersinir hesaplama) {lean="none: Mathlib has no Boolean circuits and no quantum circuits"}
$C$, $n$ girdili, $s$ kapılı ve $l$ çıktılı bir Boole devresi olsun ve $C(x) \in \{0, 1\}^l$ çıktıların kelimesi olsun. $n + l + s + 2$ kübit üzerinde, en çok $8s + l$ Toffoli kapısından oluşan öyle bir $Q$ devresi vardır ki
$$ Q \, \lvert x \rangle \lvert y \rangle \lvert 0^s \rangle \lvert 11 \rangle = \lvert x \rangle \lvert y \oplus C(x) \rangle \lvert 0^s \rangle \lvert 11 \rangle $$ {#eq:bqpc-reversible}
eşitliği bütün $x \in \{0, 1\}^n$ ve $y \in \{0, 1\}^l$ için geçerlidir.
:::

::: proof
*Bir kapı.* İki bitin her fonksiyonu, $c_i \in \{0, 1\}$ sabitleriyle $o(a, b) = c_0 \oplus c_1 a \oplus c_2 b \oplus c_3 ab$ biçimindedir. Bunun için $c_0 = o(0, 0)$, $c_1 = o(1, 0) \oplus c_0$, $c_2 = o(0, 1) \oplus c_0$ ve $c_3 = o(1,1) \oplus c_0 \oplus c_1 \oplus c_2$ alın. $a$ ve $b$ iki farklı kübitin değerleri olsun ve $e, e'$, değerleri $1$ olan son iki kübit olsun. Dört Toffoli kapısı dört terimi bir çalışma kübitine ekler; ilk iki kübit $1$ terimi için $(e, e')$, $a$ için $(a, e)$, $b$ için $(b, e)$ ve $ab$ için $(a, b)$'dir. $c_i = 0$ olan terimleri atlarız. İki düğüm eşitse $ab = a$ olur ve bir düğüm sabitse ifade kısalır. Bu durumlarda iki kapı yeterlidir.

*Birinci kısım.* $Q_1$ bunu $C$'nin kapıları için, sıralarıyla, $i$ numaralı kapı için $i$ numaralı çalışma kübitini kullanarak yapsın. En çok $4s$ kapısı vardır. $\lvert 0^s \rangle$'ı $\lvert w \rangle$'ye değiştirir; burada $w$, bütün kapıların değerlerinin kelimesidir. Başka hiçbir kübiti değiştirmez.

*Kopya.* Her çıktı için, ilk kübitleri $(g, e)$ olan bir Toffoli kapısı, çıktının değerini $y$'nin kübitine ekler; burada $g$, çıktı düğümünün kübitidir. $1$ sabiti için $(e, e')$ alın, $0$ sabiti için hiçbir kapı almayın.

*Son kısım.* Şimdi $Q_1^{-1}$ uygulayın. $Q_1$'in okuduğu ya da değiştirdiği kübitlerin değerleri $Q_1$'den sonraki değerlerle aynıdır, çünkü kopya yalnızca $y$'nin kübitlerini değiştirdi. Demek ki $\lvert w \rangle$ geriye, $\lvert 0^s \rangle$'a gider.
:::

Doğrusallıktan dolayı @eq:bqpc-reversible toplamlar için de geçerlidir: $Q$, değişmeyen çalışma kübitleriyle birlikte, $\sum_x a_x \lvert x \rangle \lvert 0^l \rangle$'i $\sum_x a_x \lvert x \rangle \lvert C(x) \rangle$'e gönderir. Ama bir ölçüm $x$ kelimelerinden yalnızca birini ve onun değerini gösterir.

## Makinelerden devreler

Bir makine böyle devreleri bütün girdi uzunlukları için yazmalıdır. Bölüm 6'dan bir önerme kullanırız. $D \in \mathrm{P}$ için, $1^m$'den polinom zamanda, $m$ girdili ve bütün $u \in \{0, 1\}^m$ için, ancak ve ancak $u \in D$ ise $C_m(u) = 1$ olan bir $C_m$ Boole devresi yazan bir makine vardır. Bu, @lem:ckts-table lemmasından çıkar, çünkü tek şeritli bir makine $D$'ye polinom zamanda karar verir.

::: theorem thm:bqpc-classical (Kuantum devrelerinde klasik hesaplama) {lean="none: Mathlib has no classes defined by time and no quantum circuits"}
$D \in \mathrm{P}$ olsun ve $p$, değerleri $\{0, 1, 2, \dots\}$ içinde olan bir polinom olsun. Bir makine $1^n$'den polinom zamanda bir $w$ sayısı ve Toffoli kapılarından oluşan bir $Q$ devresi yazar; öyle ki bütün $x \in \{0, 1\}^n$, $r \in \{0, 1\}^{p(n)}$ ve $b \in \{0, 1\}$ için şu geçerlidir:
$$ Q \, \lvert x \rangle \lvert r \rangle \lvert b \rangle \lvert 0^w \rangle \lvert 11 \rangle = \lvert x \rangle \lvert r \rangle \lvert b \oplus d \rangle \lvert 0^w \rangle \lvert 11 \rangle , $$
burada $\langle x, r \rangle \in D$ ise $d = 1$, aksi hâlde $d = 0$'dır.
:::

::: proof
$\langle x, r \rangle$ kelimesinin uzunluğu $m = 2n + 2 + p(n)$'dir ve harflerinin her biri $0$, $1$, $x$'in bir harfi ya da $r$'nin bir harfidir. Makine $C_m$'yi yazar ve $C_m$'nin girdilerinin yerine bu düğümleri koyar. Bu, $n + p(n)$ girdili ve aynı kapılı bir devre verir. Sonra $l = 1$ ile @lem:bqpc-reversible içindeki kuruluşu uygular. Burada $w$, $C_m$'nin kapılarının sayısıdır.
:::

::: check chk:bqpc-circuits
1. $\lvert 00 \rangle$'ın iki kübitine $H$ uygulayın, sonra bir kontrollü NOT uygulayın. Durum nedir? Dolanık mıdır?
2. @lem:bqpc-reversible ispatı bir $a \vee b$ kapısı için hangi Toffoli kapılarını alır?
3. @lem:bqpc-reversible ispatındaki son kısmı atlayın. $C$'nin aynı zamanda çıktı da olan bir $x_1 \wedge x_2$ kapısı varsa, $x$ girdisi olarak $\frac{1}{\sqrt2} (\lvert 00 \rangle + \lvert 11 \rangle)$'den hangi durumu elde ederiz?
:::
