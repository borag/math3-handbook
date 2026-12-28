---
title: Bu devre sıfır mı?
source: content/D14-computational-complexity/05-randomized-classes/04-bppr-identity.md
source_hash: "e21fdd42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(x + y)(x - y) - (x^2 - y^2)$ sıfır polinomu mudur? Onu açıp görebiliriz. Şimdi $(x_1 + x_2)(x_3 + x_4) \cdots$ gibi $100$ toplamın bir çarpımını alın. Açıldığında $2^{100}$ terimi vardır. Bir polinom için kısa bir kural, kimsenin yazamayacağı bir toplamın yerini tutabilir.

::: definition def:bppr-pit (Aritmetik devreler ve özdeşlik testi) {lean="none: Mathlib has no arithmetic circuits"}
Büyüklüğü $s$ olan bir *aritmetik devre*, $s$ kapılık bir listedir. Her kapı ya bir $x_j$ değişkenidir ya $1$ sabitidir ya da $g + h$, $g - h$ veya $g \times h$ biçimindedir; burada $g$ ve $h$ daha önceki kapılardır ve aynı olabilirler. Her kapı tam sayı katsayılı bir polinom hesaplar ve son kapınınki devrenin polinomudur. Verilen bir devrenin polinomunun sıfır olup olmadığı sorusuna **polinom özdeşliği testi** (polynomial identity testing) denir. $\mathrm{PIT}$ kümesi, cevabın evet olduğu devrelerden oluşur.
:::

İki devreyi karşılaştırmak için farklarını test edin. Büyüklüğü $s$ olan bir devrenin kelimesinin uzunluğu en az $s$'dir.

Burada sıfır, bütün katsayıların $0$ olması demektir. Tam sayılar üzerinde bu, her tam sayı noktasında $0$ değerini almakla aynıdır (büyük kümelerle @thm:gmx-schwartz-zippel).

Doğal test, paralarla bir nokta seçmek ve oradaki değeri hesaplamaktır. Polinom sıfır değilse, @thm:gmx-schwartz-zippel gereğince değer, büyük bir kutunun yalnızca az sayıda noktasında $0$'dır. Ama sayılar ne kadar büyüktür?

::: example ex:bppr-tower (Yüz kare alma)
$1$ ve $1 + 1$ kapılarını, sonra bir önceki kapının karesini alan $100$ kapıyı alın. Devrenin $102$ kapısı vardır ve hiç değişkeni yoktur. Birinci kapıdan sonra değerleri $2, 2^2, 2^4, 2^8, \dots$ olur ve sonuncusu $2^{2^{100}}$'dür. Bu sayının yaklaşık $3.8 \cdot 10^{29}$ ondalık basamağı vardır. Hiçbir bilgisayar onu yazamaz.

$101$ modülüne göre değeri, $101$'den küçük sayıların $100$ kez karesini almayı gerektirir. Fermat'nın küçük teoremi sonucu elle verir: $2^{100} \equiv 1 \pmod{101}$. $2^{100}$ üssü, $100$ modülüne göre $76$'dır. Böylece $2^{2^{100}} \equiv 2^{76} \equiv 81 \pmod{101}$ olur.
:::

Bu yüzden makine paralarla bir $k$ tam sayısı da seçer ve $k$ modülüne göre hesap yapar. Modül, değeri bölmemelidir. Üstel sayıda basamağı olan bir sayının birçok böleni olabilir, ama bunlar $O(s)$ basamaklı bütün asalların sayısına göre azdır.

::: lemma lem:bppr-circuit-size (Derece ve değerler) {lean="none: Mathlib has no arithmetic circuits"}
$B \geq 2$ olsun ve bir devrenin kapıları $g_1, \dots, g_s$ olsun. $g_i$'nin polinomunun derecesi en çok $2^{i - 1}$'dir. Her değişkenin değeri, mutlak değeri en çok $B$ olan bir tam sayıysa $g_i$'nin değerinin mutlak değeri en çok $B^{2^{i - 1}}$ olur.
:::

::: proof
$i$ üzerinden tümevarım kullanırız. Birinci kapı bir değişken ya da $1$'dir. $i > 1$ olsun ve $g_i$ daha önceki iki kapıdan elde edilsin. Bunların dereceleri en çok $2^{i - 2}$'dir, dolayısıyla $g_i$'nin derecesi en çok $2 \cdot 2^{i - 2} = 2^{i - 1}$ olur. Değerleri mutlak değerce en çok $V = B^{2^{i - 2}}$'dir. $V \geq 2$ olduğundan $g_i$'nin değeri en çok $\max(2V, V^2) = V^2 = B^{2^{i - 1}}$ olur.
:::

::: theorem thm:bppr-pit (Paralarla özdeşlik testi) {lean="none: Mathlib has the lemma of Schwartz and Zippel, but no circuits and no such classes"}
$\mathrm{PIT} \in \mathrm{coRP}$.

Testin bir turu, büyüklüğü $s$ olan bir $C$ devresi üzerinde şöyle işler. Her değişkeni $\{ 0, \dots, 2^{s + 1} - 1 \}$ içinden ve bir $k$ tam sayısını $\{ 1, \dots, 2^{2s + 4} \}$ içinden düzgün dağılımla seçin. $C$'nin değerini $k$ modülüne göre hesaplayın ve bu $0$ değilse “sıfır değil” deyin. $C$'nin polinomu sıfır değilse, bir tur bunu en az $\frac{3}{32 (s + 2)}$ olasılıkla bulur ve $8(s + 2)$ turdan en az biri bunu $\frac12$'den büyük olasılıkla bulur.
:::

Fikir: iyi bir olasılıkla noktadaki değer $0$ değildir. O zaman en çok $s \, 2^s$ asal böleni vardır ve $k$ sık sık bunlardan hiçbiri olmayan bir asaldır.

::: proof
*Zaman.* Bir turda en çok $s$ değişken vardır ve bütün sayıların $O(s)$ basamağı vardır, çünkü her kapıdan sonra $k$ modülüne göre indirgeriz. Böylece $8(s + 2)$ tur polinom zaman alır. Her iki aralığın büyüklüğü de ikinin bir kuvvetidir, dolayısıyla paralar seçimleri kesin olarak verir.

*Bir sıfır polinomu.* O zaman değer her $k$ modülüne göre $0$'dır ve test hiçbir zaman “sıfır değil” demez. Test yalnızca bir yönde yanılır.

*Nokta.* $C$'nin $f$ polinomu sıfırdan farklı olsun. Lemma gereğince derecesi en çok $2^{s - 1}$'dir. $\mathbb{Q}$ cismi ve $\{ 0, \dots, 2^{s + 1} - 1 \}$ kümesi için @thm:gmx-schwartz-zippel gereğince, rastgele $a$ noktasındaki $v = f(a)$ değeri şunu sağlar:
$$ \Pr[v = 0] \leq \frac{2^{s - 1}}{2^{s + 1}} = \frac14 . $$

*Bölenler.* $v \neq 0$ olsun. $B = 2^{s + 1}$ ile lemma gereğince $|v| \leq 2^{(s + 1) 2^{s - 1}}$ olur. $j$ farklı asalın çarpımı en az $2^j$'dir. Demek ki $v$'nin en çok $(s + 1) \, 2^{s - 1}$ farklı asal böleni vardır.

*Asallar.* $m = 2^{2s + 3}$ koyun. @lem:spcx-primes gereğince $2m = 2^{2s + 4}$'e kadar en az $\frac{m}{\log(2m)} = \frac{2^{2s + 3}}{2s + 4}$ asal vardır. Aşağıdaki sağlanırsa bunların en çok yarısı $v$'yi böler:
$$ (s + 1) \, 2^{s - 1} \leq \frac12 \cdot \frac{2^{2s + 3}}{2s + 4} , \quad \text{yani} \quad (s + 1)(2s + 4) \leq 2^{s + 3} . $$ {#eq:bppr-half}
$s = 1$ için bu, $12 \leq 16$ der. $s$'den $s + 1$'e geçerken sol taraf $\frac{s + 3}{s + 1} \leq 2$ çarpanıyla, sağ taraf $2$ çarpanıyla büyür. Demek ki @eq:bppr-half bütün $s \geq 1$ için geçerlidir.

*Bir tur.* $k$ tam sayısının $v$'yi bölmeyen bir asal olma olasılığı en az şudur:
$$ \frac12 \cdot \frac{2^{2s + 3}}{2s + 4} \cdot \frac{1}{2^{2s + 4}} = \frac{1}{8 (s + 2)} . $$
O zaman $k$ modülüne göre değer $0$ değildir. Nokta ile $k$ bağımsız olduğundan, bir tur sıfırdan farklı bir değeri en az $\frac34 \cdot \frac{1}{8(s + 2)} = \frac{3}{32(s + 2)}$ olasılıkla bulur.

*Bütün turlar.* $1 - u \leq e^{-u}$ olduğundan $8(s + 2)$ turun hepsi en çok $e^{-3/4} < 0.48$ olasılıkla başarısız olur.
:::

Program bu sayıları değiştirmeden kullanır. `Value` fonksiyonu bütün kapıları $k$ modülüne göre hesaplar.

```go file=examples/D14/random/random.go region=identity
// Value is the value of the circuit at the point a modulo k.
func (c Circuit) Value(a []*big.Int, k *big.Int) *big.Int {
    v := make([]*big.Int, len(c))
    for i, g := range c {
        v[i] = new(big.Int)
        switch g.Op {
        case 'x':
            v[i].Set(a[g.I])
        case '1':
            v[i].SetInt64(1)
        case '+':
            v[i].Add(v[g.I], v[g.J])
        case '-':
            v[i].Sub(v[g.I], v[g.J])
        case '*':
            v[i].Mul(v[g.I], v[g.J])
        }
        v[i].Mod(v[i], k)
    }
    return v[len(c)-1]
}

// IsZero makes 8(s+2) rounds. It is true for each circuit of the zero polynomial,
// and false with probability at least 1/2 for each other circuit.
func (c Circuit) IsZero(vars int, rng *rand.Rand) bool {
    s := len(c)
    a := make([]*big.Int, vars)
    for range 8 * (s + 2) {
        for j := range a {
            a[j] = randomBits(s+1, rng)
        }
        k := randomBits(2*s+4, rng)
        if c.Value(a, k.Add(k, big.NewInt(1))).Sign() != 0 {
            return false
        }
    }
    return true
}
```

Bir matrisin determinantının polinom büyüklükte bir devresi vardır ve @exr:bppr-matching bunu mükemmel eşlemeler için kullanır.

$\mathrm{PIT}$, $\mathrm{P}$ içinde midir? Bu, 25 Aralık 2026'da açıktı. Bir ispatın bu problemden çok uzakta sonuçları olurdu (@sec:bppr-coins).

::: check chk:bppr-identity
1. Polinomunun derecesi $8$ olan $5$ kapılı bir devre verin.
2. Büyüklüğü $s$ olan bir devreye rastgele bir nokta yerine $(0, \dots, 0)$ noktası veriliyor. Test şimdi sıfırdan farklı hangi polinom için başarısız olur?
3. $k = 1$ ise testte ne olur? Bu, teoremi bozar mı?
:::
