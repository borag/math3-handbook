---
title: Uzun bir ispat
source: content/D14-computational-complexity/11-pcp-theorem/06-pcpg-exponential.md
source_hash: "07ad95a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi, sabit sayıda bit okunarak kontrol edilen, üstel uzunlukta bir ispat kuruyoruz. Üstel uzunluğun ileride bir zararı olmaz, çünkü bu ispatı yalnızca sabit büyüklükte nesneler için kullanacağız.

## İkinci dereceden denklemler

$\mathbb{F}_2$ üzerinde $z_1, \dots, z_s$ değişkenlerine göre *ikinci dereceden bir denklem*, $a_{ij}, b \in \mathbb{F}_2$ olmak üzere şu biçimde bir denklemdir:
$$ \sum_{i, j = 1}^{s} a_{ij} z_i z_j = b $$ {#eq:pcpg-quadratic}
$z_i^2 = z_i$ olduğundan doğrusal terimleri $a_{ii}$ elemanları verir. Bir sistem, böyle $m \geq 1$ denklemden oluşan bir listedir.

::: proposition prop:pcpg-quadratic (Denklem olarak devreler) {lean="none: an encoding of circuits, routine and long"}
$k$ girdili ve $s_0 \geq 1$ kapılı bir $C$ devresinden, $s = k + s_0$ değişkenli $s_0 + 1$ tane ikinci dereceden denklemden oluşan öyle bir sistem polinom zamanda hesaplanabilir ki her $x$ girdisi için:

1. $C(x) = 1$ ise sistemin, $i \leq k$ için $z_i = x_i$ olan tam olarak bir $z$ çözümü vardır;
2. $C(x) = 0$ ise böyle bir çözümü yoktur.

İkinci dereceden denklemlerden oluşan bir sistemin çözümü olup olmadığına karar vermek $\mathrm{NP}$-tamdır.
:::

::: proof
Her girdi ve her kapı için bir değişken alın. Bir kapının, değerleri $a, b$ olan iki girişi vardır ve kapı bir $h(a, b)$ fonksiyonunu hesaplar. İki bitin her fonksiyonu $\mathbb{F}_2$ üzerinde bir polinomdur:
$$ h(a, b) = h(0,0) + \bigl( h(0,0) + h(1,0) \bigr) a + \bigl( h(0,0) + h(0,1) \bigr) b + \bigl( h(0,0) + h(0,1) + h(1,0) + h(1,1) \bigr) a b , $$
dört $(a, b)$ ikilisi bunu gösterir. $a$ ya da $b$ bir sabitse onu yerine koyun. Demek ki “kapının değişkeni $h(a, b)$'dir” önermesi ikinci dereceden bir denklemdir. Bir denklem daha, çıktının $1$ olduğunu söyler. İlk $s_0$ denklem kapıların değerlerini birbiri ardına belirler ve bunlar $C(x)$'in hesabındaki değerlerdir. Bu, Madde 1 ve 2'yi ispatlar.

Çözümü olan sistemler $\mathrm{NP}$ içindedir, çünkü çözüm bir sertifikadır. @thm:ckl-three-sat gereğince $3$-SAT'ı indirgemek yeter. Bir $3$-CNF formülü, polinom büyüklükte bir devredir. Bir girdiyi ancak ve ancak sisteminin bir çözümü varsa kabul eder.
:::

::: example ex:pcpg-and-gate (Bir VE ve bir VEYA)
$(x_1 \wedge x_2) \vee x_3$ devresinin $k = 3$ girdisi ve iki kapısı vardır. Birinci kapı için $z_4$ ve ikincisi için $z_5$ ile sistem $z_4 = z_1 z_2$, $z_5 = z_4 + z_3 + z_4 z_3$ ve $z_5 = 1$'dir. $x = (0, 0, 1)$ için tek çözüm $z = (0, 0, 1, 0, 1)$'dir.
:::

## İki tablo

$s$ değişkenli ve $m$ denklemli bir sistemi sabitleyin. $i$ numaralı denklemin matrisi $A_i \in \mathbb{F}_2^{s \times s}$, sağ tarafı $b_i$'dir. İki matris için $\mathbb{F}_2$'de $A \cdot B = \sum_{i,j} a_{ij} b_{ij}$ yazın. $u, v$ kelimeleri için $u v^T$, elemanları $u_i v_j$ olan matris olsun. O zaman $i$ numaralı denklem $A_i \cdot z z^T = b_i$ olduğunu söyler ve
$$ (u u^T) \cdot (y {y'}^T) = (u \cdot y) (u \cdot y') . $$ {#eq:pcpg-tensor}

Bir $z$ çözümünü bilen bir kişi iki tablo yazar:

- bütün $y \in \mathbb{F}_2^s$ için $f(y) = z \cdot y$; bunlar $2^s$ bittir;
- bütün $B \in \mathbb{F}_2^{s \times s}$ için $g(B) = z z^T \cdot B$; bunlar $2^{s^2}$ bittir.

Doğrulayıcı herhangi $f$ ve $g$ tablolarını alır ve onlara güvenmez. Bir çalıştırmada $y, y' \in \mathbb{F}_2^s$, $B, B' \in \mathbb{F}_2^{s \times s}$ ve $c \in \mathbb{F}_2^m$'yi bağımsız ve düzgün dağılımla seçer. $A_c = \sum_i c_i A_i$ ve $b_c = \sum_i c_i b_i$ koyar ve şu sekiz biti okur:
$$ f(y), \; f(y'), \; f(y + y'), \; g(B), \; g(B'), \; g(B + B'), \; g(B + y {y'}^T), \; g(B + A_c) . $$
Aşağıdakilerin hepsi geçerliyse kabul eder.

1. *Doğrusal:* $f(y) + f(y') = f(y + y')$ ve $g(B) + g(B') = g(B + B')$.
2. *Tensör:* $g(B + y {y'}^T) + g(B) = f(y) f(y')$.
3. *Denklemler:* $g(B + A_c) + g(B) = b_c$.

Program bir çalıştırma yapar. Bir matrisin $(i, j)$ elemanını, $i$ ve $j$ $0$'dan sayılmak üzere, bir sayının $i s + j$ numaralı biti olarak yazar. Önceki kısımdaki gibi tabloların indisleri noktalardır. `Outer(s, y, z)`, $y z^T$ matrisidir. Denklemlerin $c$ kümesi de bir sayının bitleriyle verilir.

```go file=examples/D14/pcp/quadratic.go region=quadratic
// Equation is a quadratic equation over F_2: the sum of z_i z_j over the pairs (i, j) in A is B. The pair
// (i, j) is the bit i*s+j of A, for i and j from 0 to s-1. A pair (i, i) stands for z_i.
type Equation struct {
    A uint32
    B uint8
}

// System is a list of equations in s variables, with s at most 4.
type System struct {
    S  int
    Eq []Equation
}

// Proof has the two tables. F has 2^s bits, and G has 2^(s*s) bits.
type Proof struct{ F, G []uint8 }

// Coins are the random choices of one run: two points, two matrices and a set of equations.
type Coins struct{ Y, Z, B, D, C uint32 }

// Accept is one run of the verifier. It reads eight bits of the proof.
func (sys System) Accept(p Proof, c Coins) bool {
    y, z, b := p.F[c.Y], p.F[c.Z], p.G[c.B]
    if y^z != p.F[c.Y^c.Z] || b^p.G[c.D] != p.G[c.B^c.D] {
        return false // a table is not linear
    }
    if y&z != p.G[c.B^Outer(sys.S, c.Y, c.Z)]^b {
        return false // the tables do not belong together
    }
    var sum Equation // the sum of the equations in the set C
    for i, e := range sys.Eq {
        if c.C>>i&1 == 1 {
            sum.A ^= e.A
            sum.B ^= e.B
        }
    }
    return p.G[c.B^sum.A]^b == sum.B
}
```

::: lemma lem:pcpg-long-proof (Bir çalıştırma) {lean="none: uses the linearity test, which is not in Mathlib"}
Sistemin bir çözümü varsa, bir tablo çifti bütün paralar için kabul edilir. Sistemin çözümü yoksa her tablo çifti en az $\frac{1}{20}$ olasılıkla reddedilir.
:::

::: proof
Birinci önerme @eq:pcpg-tensor eşitliğinden çıkar. İkincisi için $\theta = \frac{1}{20}$ olsun. $\mathrm{dist}(f) \geq \theta$ ya da $\mathrm{dist}(g) \geq \theta$ ise @thm:pcpg-blr gereğince Test 1 en az $\theta$ olasılıkla reddeder. Öyleyse $u \in \mathbb{F}_2^s$ ve $w \in \mathbb{F}_2^{s \times s}$ olmak üzere, $f$'nin $y \mapsto u \cdot y$ fonksiyonuna, $g$'nin de $B \mapsto w \cdot B$ fonksiyonuna uzaklığı $\theta$'dan küçük olsun.

*Matris $u$'ya ait değildir.* $w \neq u u^T$ olsun. O zaman $M = w - u u^T$ matrisinin sıfır olmayan bir satırı vardır. $w \cdot y {y'}^T - (u \cdot y)(u \cdot y') = \sum_{i, j} M_{ij} y_i y'_j$ bilineer formu, $r = y^T M$ satır vektörüyle bir $\sum_j r_j y'_j$ toplamıdır. $M$'nin $i$ satırı sıfırdan farklı olsun. $y_i$ biti değiştirilirse $r$ bu satır kadar değişir. Demek ki öbür bitlerin her seçimi için $y_i$'nin iki değerinden en az biri $r \neq 0$ verir. Buna göre $y$ üzerinden en az $\frac12$ olasılıkla $r \neq 0$ olur ve o zaman toplam bütün $y'$'lerin yarısı için $1$'dir. Demek ki
$$ w \cdot y {y'}^T \neq (u \cdot y)(u \cdot y') $$
en az $\frac14$ olasılıkla geçerlidir. $f$, $y$'de ya da $y'$'de yanlış değilse Test 2'nin sağ tarafı $(u \cdot y)(u \cdot y')$'dür; yanlış olmasının olasılığı en çok $2 \theta$'dır. @lem:pcpg-correct gereğince her sabit $y, y'$ için sol taraf, $B$ üzerinden en az $1 - 2\theta$ olasılıkla $w \cdot y {y'}^T$'dir. Demek ki Test 2 en az $\frac14 - 4 \theta = \frac{1}{20}$ olasılıkla reddeder.

*Matris $u$'ya aittir.* $w = u u^T$ olsun. $u$ bir çözüm olmadığından $w \cdot A_i - b_i$ sayılarından en az biri $1$'dir. Demek ki $w \cdot A_c - b_c = \sum_i c_i (w \cdot A_i - b_i)$, bütün $c$'lerin yarısı için $1$'dir. Her sabit $c$ için Test 3'ün sol tarafı en az $1 - 2 \theta$ olasılıkla $w \cdot A_c$'dir. Demek ki Test 3 en az $\frac12 - 2 \theta > \frac{1}{20}$ olasılıkla reddeder.
:::

::: example ex:pcpg-two-equations (İki denklem)
$s = 2$ olsun. $z_1 + z_2 = 1$, $z_1 z_2 = 0$ sisteminin çözümü $z = (1, 0)$'dır. Tabloları $4$ ve $16$ bitliktir ve bir çalıştırmanın $2^{14} = 16\,384$ rastgele seçim kelimesinin hepsi kabul eder.

$z_1 + z_2 = 1$, $z_1 z_2 = 1$ sisteminin çözümü yoktur. $z = (1, 1)$'in dürüst tablolarını alın. Bunlar birinci denklemi ihlal eder ve Test 3, rastgele seçim kelimelerinin tam yarısı için reddeder. Daha iyi bir sahte ispat, $u = (1, 0)$'ı ve elemanları $w_{11} = w_{12} = 1$ ile $w_{21} = w_{22} = 0$ olan bir $w$ matrisini alır. Bu, iki denklemi de sağlar, ama $u u^T$ değildir. Şimdi yalnızca Test 2 reddedebilir ve bunu $4096$ rastgele seçim kelimesi, yani dörtte biri için yapar. $4 \cdot 16$ doğrusal tablo çiftinin hiçbiri bundan daha iyisini yapamaz.
:::

::: theorem thm:pcpg-exponential (Sabit sayıda soruyla üstel ispatlar) {lean="none: Mathlib has no probabilistic machines"}
$\mathrm{NP} \subseteq \mathrm{PCP}(\mathrm{poly}(n), O(1))$. Burada $\mathrm{NP}$ içindeki her küme için $112$ soru yeterlidir.
:::

::: proof
$A \in \mathrm{NP}$ olsun. @prop:pcpg-quadratic gereğince $A$'dan ikinci dereceden denklem sistemlerine bir indirgeme vardır. Uzunluğu $n$ olan bir girdi için sistemin $s$ değişkeni ve $m$ denklemi olsun. İspat, bu sistem için bir tablo çiftidir. $(y, \text{tablo } f)$ ya da $(B, \text{tablo } g)$ yeri, en çok $s^2 + 1$ ikili basamaklı bir sayıdır, dolayısıyla doğrulayıcı onu polinom zamanda yazabilir.

Doğrulayıcı $14$ çalıştırma yapar. @lem:pcpg-long-proof gereğince her çalıştırma yanlış bir iddiayı en az $\frac{1}{20}$ olasılıkla reddeder ve $\bigl( \frac{19}{20} \bigr)^{14} < 0.49 < \frac12$'dir. $14 \cdot 8 = 112$ bit okur. Bir çalıştırmaya $2s + 2s^2 + m$ para, bütün çalıştırmalara birlikte bunun $14$ katı gerekir. Bu sayı bir $c$ sabiti için en çok $n^c + c$'dir ve doğrulayıcı gerek duymadığı paraları göz ardı eder.
:::

Bu teorem PCP teoreminden daha azını söyler, çünkü $\mathrm{poly}(n)$ para, üstel uzunlukta bir ispata izin verir. Ama soru sayısı sisteme bağlı değildir. Sabit büyüklükte bir sistem için uzunluk da bir sabittir.

::: check chk:pcpg-exponential
1. $s = 5$ için iki tablonun kaç biti vardır?
2. $z_3 = \neg (z_1 \wedge z_2)$ kapısını ikinci dereceden bir denklem olarak yazın.
3. Doğrulayıcı neden $g(A_c)$'yi değil de $g(B + A_c) + g(B)$'yi okur?
:::
