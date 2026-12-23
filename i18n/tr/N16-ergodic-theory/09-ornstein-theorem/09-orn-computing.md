---
title: "Kodları ve uzaklıkları hesaplamak"
source: content/N16-ergodic-theory/09-ornstein-theorem/09-orn-computing.md
source_hash: "68e691ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program bir metnin sonlu bir parçasını görür ve bazı eşler bu parçanın dışındadır.

::: algorithm alg:orn-meshalkin (Sonlu bir metin üzerinde Meshalkin'in kodu)
*Girdi:* $j = 1, \dots, N$ için $(t_j, b_j)$ sembolleri. *Çıktı:* ilk bitin bilinmeyebildiği $y_1, \dots, y_N$ ve eşi olmayan açma parantezlerinin sayısı.

1. Boş bir yığınla başlayın. $j = 1, \dots, N$ için 2. ve 3. adımları yapın.
2. $t_j = 1$ ise $b_j$'yi yığına koyun ve $y_j = o$ olsun.
3. $t_j = -1$ ise ve yığın boş değilse en üstteki $b$ bitini alın ve $y_j = (b, b_j)$ olsun. Yığın boşsa $y_j$'nin ilk biti bilinmez.
4. $y$'yi ve yığının yüksekliğini döndürün.
:::

```go file=examples/N16/codes/codes.go region=encode
// Encode applies Meshalkin's code to a finite text. If the partner of a close
// bracket is before the text, its first bit is Unknown. The number open counts
// the open brackets without a partner in the text.
func Encode(x []Bracket) (y []Pair, open int) {
    y = make([]Pair, len(x))
    var stack []int
    for j, s := range x {
        if s.Open {
            stack = append(stack, s.Bit)
            y[j] = Pair{Open: true}
            continue
        }
        y[j] = Pair{First: Unknown, Second: s.Bit}
        if n := len(stack); n > 0 {
            y[j].First = stack[n-1]
            stack = stack[:n-1]
        }
    }
    return y, len(stack)
}
```

Süre $N$ gibi büyür. @lem:orn-open gereğince sonda kalan açma parantezlerinin ortalama sayısı $\frac12 (1 + u_1 + \dots + u_{N-1})$, yani yaklaşık $\sqrt{2N/\pi}$'dir. $N = 10^6$ için bu ortalama $797$'dir. Paketin, $1$ sabit tohumlu test metni $24$ ile biter.

## Blokların uzaklıkları

$\bar d$ için blokları karşılaştırırız. $d_n(\mu, \nu)$, $x_0 \dots x_{n-1}$ ve $y_0 \dots y_{n-1}$ bloklarının dağılımlarının bütün bağlaşımları üzerinden, $0, \dots, n - 1$ yerleri arasında $x_i \ne y_i$ olanların ortalama oranının en küçüğü olsun. Bu bir taşıma problemidir ve program onu küçük $n$ için kesin olarak çözer.

::: proposition prop:orn-blocks (Bloklar uzaklığı verir)
Her $n$ için $d_n(\mu, \nu) \le \bar d(\mu, \nu)$ ve $d_n(\mu, \nu) \to \bar d(\mu, \nu)$ olur.
:::

::: proof
$\bar d$ için en iyi bir $\lambda$ alın. $x$ ve $y$'nin blokları $\lambda$ altında bağlaşımlıdır ve değişmezlik gereğince ortalama oran $\lambda \{ x_0 \ne y_0 \}$'dır. Bu, birinci iddiadır.

Şimdi $\omega_n$, metin ikilileri üzerinde, $0, \dots, n - 1$ yerlerindeki bloklarının bağlaşımı en iyi olan ve öbür sembolleri sabit tutulan bir ölçü olsun. $\lambda_n = \frac1n \sum_{k<n} (\sigma \times \sigma)^k_* \omega_n$ olsun. O zaman $\lambda_n \{ x_0 \ne y_0 \} = d_n(\mu, \nu)$'dür. $x$'in bir silindiri, kaydırmaların $n$'ye bağlı olmayan belirli bir sayısı dışında hepsinde bloğun içindedir. Demek ki $\lambda_n$ altındaki ölçüsü, $\mu$ için aldığı değere yakınsar. Aynısı $y$ ve $\nu$ için de geçerlidir. Kompaktlık gereğince her alt dizinin, bir $\lambda$ ölçüsüne zayıf yakınsayan bir parçası vardır. $\lambda$ değişmezdir ve görüntüleri $\mu$ ve $\nu$'dür. Demek ki bu parça boyunca $\lim d_n = \lambda \{ x_0 \ne y_0 \} \ge \bar d(\mu, \nu)$'dür. Birinci iddiayla birlikte eşitlik vardır.
:::

@fig:orn-dbar resmindeki paralar için program $d_1 = d_2 = d_3 = 0.1$ verir.

::: example ex:orn-sticky (Yapışkan bir para)
Bir para, son yüzünü $\frac34$ olasılıkla korusun. İki yüz eşit sıklıktadır, dolayısıyla hilesiz paraya $d_1$ uzaklığı $0$'dır. $n = 2, \dots, 6$ için program $\frac18$, $\frac5{48}$, $\frac18$, $\frac{153}{1280}$, $\frac{389}{3072}$ verir. Demek ki $d_n$ artmayabilir ve $\bar d \ge \frac{389}{3072} > 0.126$'dır. Yapışkan paranın $0.811$ biti vardır, dolayısıyla @prop:orn-dbar-entropy yalnızca $\bar d \ge 0.0288$ verir.
:::

::: check chk:orn-computing
1. Program $y_j$'yi, $x_j$'yi okur okumaz yazdırabilir. Geri dönüş yolunda bu neden olanaklı değildir?
2. $d_1(\mu, \nu)$'nün, tek bir sembolün dağılımlarının toplam varyasyon uzaklığı olduğunu gösterin.
3. Her $n$ için $d_n(\mu, \nu) = 0$ ise ne çıkar?
:::
