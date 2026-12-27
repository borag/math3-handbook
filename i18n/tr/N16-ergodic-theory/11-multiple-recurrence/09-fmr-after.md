---
title: "Sonrası ve hesaplama"
source: content/N16-ergodic-theory/11-multiple-recurrence/09-fmr-after.md
source_hash: "7d873de5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:fmr-finite gereğince $r_3(N)/N$ sayıları $0$'a yakınsar. Bu kısımda hıza bakıyoruz. Önce üç terimli aritmetik dizi içermeyen büyük kümeler kuruyoruz.

::: example ex:fmr-base-three (3 tabanında iki basamak)
$S$, 3 tabanında yalnızca $0$ ve $1$ basamakları olan $x \ge 0$ tam sayılarının kümesi olsun. $3^n$'nin altında bunlardan $2^n$ tane vardır. Bunların hiçbir üçü aritmetik dizi oluşturmaz (@exr:fmr-base-three). $1 + S$ ile bu, $r_3(3^n) \ge 2^n$ verir, yani $N = 3^n$ için $r_3(N) \ge N^{\log 2 / \log 3} = N^{0.6309\ldots}$'dur.

$S$ kümesi, $0, 1, 2, \dots$ sayılarından sırayla geçip daha önce alınan sayılarla bir aritmetik diziyi tamamlamayan her sayıyı aldığımızda elde ettiğimiz kümedir de. Çünkü $x$'in bir $2$ basamağı olsun. $a$'yı bulmak için $x$'in her $2$ basamağının yerine $0$, $b$'yi bulmak için de yerine $1$ koyun. O zaman $a, b \in S$, $a < b < x$ ve $a + x = 2b$'dir.
:::

## Behrend'in kümeleri

$0.63$ üssü en iyisinden uzaktır. Bir küre, bir doğru üzerinde üç farklı nokta içermez. Behrend 1946'da bunu, çok daha büyük kümeler bulmak için kullandı [@behrend1946]. Doğal logaritma için $\log$ yazarız.

::: proposition prop:fmr-behrend (Behrend)
Bütün $N \ge 1$ için
$$ r_3(N) \ge N e^{-4 \sqrt{\log N}} . $$ {#eq:fmr-behrend}
:::

::: proof
*Bir küreden bir küme.* $d, n \ge 1$ ve $b = 2d - 1$ olsun. $v \in \{0, \dots, d-1\}^n$ için $\varphi(v) = v_1 + v_2 b + \dots + v_n b^{n-1}$ olsun. $v_i$'ler, $\varphi(v)$'nin $b$ tabanındaki basamaklarıdır ($d = 1$ için yalnızca $v = 0$ vardır). Demek ki $\varphi$ birebirdir ve değerleri $[0, b^n)$'dedir. $\varphi(u) + \varphi(w) = 2\varphi(v)$ olduğunu varsayalım. $u_i + w_i$ toplamları ve $2v_i$'ler en çok $2d - 2 < b$'dir, dolayısıyla elde oluşmaz ve $u + w = 2v$'dir.

$u$, $v$ ve $w$ ayrıca $0$ çevresindeki aynı küre üzerinde olsun; yarıçapın karesi $R$ olsun. O zaman
$$ \lvert u - w \rvert^2 = 2\lvert u \rvert^2 + 2\lvert w \rvert^2 - \lvert u + w \rvert^2 = 4R - 4R = 0 , $$ {#eq:fmr-parallelogram}
dolayısıyla $u = w = v$'dir. Böylece tek bir kürenin $v$ noktaları için $\varphi(v)$ tam sayıları üç terimli bir aritmetik dizi içermez.

*En iyi küre.* $\lvert v \rvert^2$ sayısı, $0$'dan $n(d-1)^2$'ye kadar bir tam sayıdır. Bunlar en çok $n d^2$ değerdir ve $d^n$ tane $v$ noktası vardır. Demek ki bir kürede en az $\frac{d^{n-2}}{n}$ nokta vardır. $\varphi(v)$ tam sayılarına $1$ ekler ve şunu elde ederiz:
$$ r_3(N) \ge \frac{d^{n-2}}{n} \qquad \text{eğer } (2d-1)^n \le N . $$ {#eq:fmr-sphere-bound}

*Seçim.* $N \le 2$ için $r_3(N) = N$'dir. $N \ge 3$ ve $s = \sqrt{\log N}$ olsun, dolayısıyla $s > 1$'dir. $n = \lceil s \rceil \ge 2$, $x = N^{1/n}$ ve $d = \lfloor \frac{x+1}{2} \rfloor$ olsun. O zaman $2d - 1 \le x$'tir, dolayısıyla $(2d-1)^n \le N$'dir. $d \ge \frac x3$'tür: $x < 3$ için bu, $d \ge 1$ olduğundan, $x \ge 3$ için de $d > \frac{x-1}{2} \ge \frac x3$ olduğundan doğrudur. Demek ki
$$ \frac{d^{n-2}}{n} \ge \frac{x^{n-2}}{3^{n-2} \, n} = \frac{N \cdot N^{-2/n}}{3^{n-2} \, n} . $$
Burada $n \ge s$ olduğundan $N^{2/n} = e^{2s^2/n} \le e^{2s}$'dir. $n < s + 1$ ve $3 < e^{1.1}$ olduğundan $3^{n-2} \le 3^{s-1} \le \frac13 e^{1.1 s}$'dir. Ayrıca $n \le s + 1 \le 3(1 + 0.9s) \le 3 e^{0.9s}$'dir. Demek ki $3^{n-2} \, n \le e^{2s}$'dir. Bunlar birlikte $r_3(N) \ge N e^{-4s}$ verir.
:::

Her $\varepsilon > 0$ için @eq:fmr-behrend eşitsizliğinin sağ tarafı, bütün büyük $N$'ler için $N^{1-\varepsilon}$'dan büyüktür. Demek ki $r_3(N) \le N^{1 - \varepsilon}$ biçiminde hiçbir sınır doğru olamaz. @fig:fmr-behrend küçük bir durumu gösterir.

::: figure fig:fmr-behrend {fig=n16-fmr-behrend width=0.95 panels=2}
$d = 6$ ve $n = 2$ için, $11$ tabanında Behrend'in kümesi. Solda: basamak ikilileri ve en iyi çember, $\lvert v \rvert^2 = 25$. Sağda: $1$'den $121$'e kadar, on bir sayılık satırlarda, dört $1 + v_1 + 11 v_2$ tam sayısı. Bunlar $6$, $38$, $48$ ve $56$'dır.
:::

::: algorithm alg:fmr-behrend (Behrend'in kümesi)
*Girdi:* $d, n \ge 1$. *Çıktı:* $\{1, \dots, (2d-1)^n\}$ içinde üç terimli aritmetik dizi içermeyen bir küme.

1. $j = 1, \dots, n$ için, $\{0, \dots, d-1\}^j$'nin noktalarını $\lvert v \rvert^2$'nin her değeri için, $j - 1$ için bulunan sayılardan yararlanarak sayın.
2. $j = n$ için nokta sayısı en büyük olan $R$ değerini seçin.
3. $\lvert v \rvert^2 = R$ olan bütün $v$'leri basamak basamak listeleyin. Karelerinin toplamı $R$'den büyük olur olmaz bir başlangıcı bırakın. $1 + v_1 + v_2(2d-1) + \dots + v_n(2d-1)^{n-1}$ sayılarını döndürün.
:::

Bunun için bir program `examples/N16/progressions` klasöründedir.

$(2d-1)^n \le N$ olan bütün $d \ge 2$ ve $n$'ler üzerinden en iyi küreyi alalım ve onu @ex:fmr-base-three içindeki $1 + S$ kümesiyle karşılaştıralım.

| $N$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- |
| En iyi küre | $6$ | $20$ | $70$ | $252$ | $924$ |
| 3 tabanında iki basamak | $24$ | $105$ | $512$ | $2048$ | $8192$ |

Beş durumun hepsinde en iyi kürede $d = 2$'dir. $2n$ basamakla sayı $\binom{2n}{n}$'dir. Demek ki burada küreler kaybeder. Önerme büyük $N$ hakkındadır. $N = 10^{17}$ için $d = 18$ ve $n = 11$ olan en iyi kürede $86\,795\,786\,209$ nokta vardır; $1 + S$'nin ise $N$'ye kadar yalnızca $2^{36} = 68\,719\,476\,736$ elemanı vardır.

## Kesin değerler

Küçük $N$ için $r_3(N)$'yi bir aramayla buluruz. $\{1, \dots, N\}$ içindeki bir kümeden $N$'yi çıkarırsak $\{1, \dots, N-1\}$ içinde bir küme elde ederiz. Demek ki $r_3(N)$ ya $r_3(N-1)$ ya da $r_3(N-1) + 1$'dir ve ikinci durumda her en büyük küme $N$'yi içerir.

::: algorithm alg:fmr-r3 (Aritmetik dizi içermeyen en büyük kümeler)
*Girdi:* $M$. *Çıktı:* her $N \le M$ için $r_3(N)$ ve en büyük kümelerden biri.

1. $r_3(0) = 0$ alın. $N = 1, \dots, M$ için Adım 2'yi yapın.
2. $\{1, \dots, N\}$ içinde $r_3(N-1) + 1$ elemanlı ve $N$'yi içeren bir kümeyi Adım 3 ile arayın. Böyle bir küme varsa $r_3(N) = r_3(N-1) + 1$'dir. Yoksa $r_3(N) = r_3(N-1)$'dir ve $N - 1$ için bulunan küme en büyük kümelerden biridir.
3. Elemanları büyükten küçüğe doğru ekleyin. $x$ eklenince her $y > x$ elemanı için $2x - y$'yi yasaklayın. $q$ eleman eksikse ve yalnızca $m$'ye kadar olan sayılar kaldıysa, $r_3(m) < q$ olduğunda bu dalı durdurun.
:::

```go file=examples/N16/progressions/progressions.go region=r3
// R3 returns, for each N from 0 to max, the largest size r[N] of a subset
// of {1, ..., N} with no progression of three terms, and one such set as a
// mask with the bit x for the number x. It needs max <= 62.
func R3(max int) (r []int, set []uint64) {
    r, set = make([]int, max+1), make([]uint64, max+1)
    for n := 1; n <= max; n++ {
        r[n], set[n] = r[n-1], set[n-1]
        if s, ok := extend(r, 1<<n, 0, n, n-1, r[n-1]); ok {
            r[n], set[n] = r[n-1]+1, s
        }
    }
    return r, set
}

// extend looks for need more numbers from {1, ..., m} for the set s. The
// numbers of the mask bad would complete a progression, and low is the
// least number of s, for which bad is not yet updated.
func extend(r []int, s, bad uint64, low, m, need int) (uint64, bool) {
    for t := s; t != 0; t &= t - 1 {
        if x := 2*low - bits.TrailingZeros64(t); x > 0 {
            bad |= 1 << x
        }
    }
    if need == 0 {
        return s, true
    }
    for ; m > 0 && r[m] >= need; m-- {
        if bad>>m&1 == 1 {
            continue
        }
        if t, ok := extend(r, s|1<<m, bad, m, m-1, need-1); ok {
            return t, true
        }
    }
    return 0, false
}
```

Adım 3'teki sınır doğrudur, çünkü eksik elemanlar $\{1, \dots, m\}$ içinde aritmetik dizi içermeyen bir küme oluşturur. Demek ki arama, değerin maksimum olduğunu ispatlar. @fig:fmr-opening içindeki değerleri verir. Örneğin $r_3(9) = 5$, $r_3(14) = 8$, $r_3(20) = 9$ ve $r_3(27) = 11$'dir.

## Daha sonraki dört teorem

Bu teoremleri ispatsız ifade ediyoruz. Bu ciltteki hiçbir ispat onları kullanmaz.

Szemerédi'nin kendi ispatı kombinatorik kullanır. Gowers, Fourier analiziyle, açık bir sınır veren bir ispat buldu.

::: theorem thm:fmr-gowers (Gowers, ispatsız)
$0 < \delta \le \frac12$ ve $k \ge 1$ olsun, $c = 2^{2^{k+9}}$ olsun ve $\log_2 \log_2 N \ge \delta^{-c}$ olsun. O zaman $\{1, \dots, N\}$'nin en az $\delta N$ elemanlı her alt kümesi $k$ terimli bir aritmetik dizi içerir [@gowers2001, Teorem 18.2].
:::

Üç terim için Kelley ve Meka'nın sınırı, Behrend'inkiyle aynı biçimdedir.

::: theorem thm:fmr-kelley-meka (Kelley ve Meka, ispatsız)
Öyle $\beta > 0$ ve $c > 0$ sayıları vardır ki bütün büyük $N$'ler için $r_3(N) \le N \cdot 2^{-c (\log N)^{\beta}}$'dır [@kelleymeka2023, Teorem 1.1].
:::

@prop:fmr-behrend gereğince hiçbir $\beta > \frac12$ mümkün değildir. Host ve Kra, her uzunluk için, Kronecker çarpanının yerini tutan doğru çarpanı buldu. Bu çarpan, nilpotent bir $G$ grubuyla $G/\Gamma$ uzayları üzerindeki dönmelerden kurulur. Ortalamaların bir limiti olduğunu ispatladılar; Furstenberg teoremi ise yalnızca bir alt limitten söz eder.

::: theorem thm:fmr-host-kra (Host ve Kra, ispatsız)
$T$, $\mu$ olasılık ölçüsünü koruyan tersinir bir dönüşüm olsun ve $f_1, \dots, f_k$ sınırlı ölçülebilir fonksiyonlar olsun. O zaman $\frac1N \sum_{n<N} \prod_{j \le k} f_j \circ T^{jn}$ ortalamaları $L^2(\mu)$'de yakınsar [@hostkra2005].
:::

Asalların yoğunluğu $0$'dır, dolayısıyla @thm:fmr-szemeredi onlar hakkında bir şey söylemez. Green ve Tao, bazı seyrek kümeler için pozitif bir göreli yoğunluğun yeterli olduğunu gösterdi. Sonra, asalları pozitif bir göreli yoğunlukla içeren böyle bir küme buldular.

::: theorem thm:fmr-green-tao (Green ve Tao, ispatsız)
Asalların kümesi her uzunlukta aritmetik dizi içerir [@greentao2008].
:::

::: check chk:fmr-after
1. $1 + S$'nin $30$'a kadar olan elemanlarını listeleyin. $27$'ye kadar olanların sayısını $r_3(27) = 11$ ile karşılaştırın.
2. $d = 3$ ve $n = 2$ için Behrend'in kümesini elle bulun. En iyi küreler hangileridir?
3. Bir $c > 1$ ve bütün büyük $N$'ler için $r_3(N) \le N (\log N)^{-c}$ olduğunu varsayın. Büyük $N$ için $N$'ye kadar en az $\frac{N}{2 \log N}$ asal vardır. Üç asaldan oluşan bir aritmetik dizi bulun.
:::
