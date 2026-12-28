---
title: Tipik kelimeler
source: content/P5-information-theory/04-equipartition/03-aepr-typical.md
source_hash: "fce218e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teorem rastgele bir kelimeyi betimler. Şimdi teoremin söylediği gibi davranan bütün kelimelerin kümesine bakıyoruz. Bu kümeye bir ad veriyor ve onu sayıyoruz.

::: definition def:aepr-typical (Tipik küme) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde bir dağılım, $n \ge 1$ ve $\varepsilon > 0$ olsun. $p(x^n) > 0$ olan ve
$$ \Bigl\lvert \frac1n \log \frac1{p(x^n)} - H(p) \Bigr\rvert \le \varepsilon . $$ {#eq:aepr-typical}
koşulunu sağlayan bütün $x^n \in \mathcal{X}^n$ kelimelerinin $T_\varepsilon^n$ kümesine **tipik küme** (typical set) denir. Başka bir deyişle koşul $2^{-n(H(p) + \varepsilon)} \le p(x^n) \le 2^{-n(H(p) - \varepsilon)}$ demektir.
:::

Olasılığı $0.1$ olan para ve $n = 1000$ için $T_{0.05}^{1000}$ kümesi, @sec:aepr-opening kısmındaki banttır: $85$ ile $115$ arasında bir içeren bütün kelimeler. $n = 100$ ve aynı $\varepsilon$ için yalnızca $9$, $10$ ya da $11$ bir içeren kelimeleri kapsar ve olasılığı $0.382$'dir. $n = 5000$ için $422$ ile $578$ arasında bir içeren kelimeleri kapsar ve olasılığı $0.9998$'dir.

::: theorem thm:aepr-typical-set (Tipik kümenin büyüklüğü ve olasılığı) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde $H = H(p)$ ve $V = V(p)$ olan bir dağılım ve $\varepsilon > 0$ olsun.

1. Bütün $n \ge 1$ için $p^n(T_\varepsilon^n) \ge 1 - \frac V{n \varepsilon^2}$ olur. Demek ki olasılık $1$'e yakınsar.
2. Bütün $n \ge 1$ için $T_\varepsilon^n$'de en çok $2^{n(H + \varepsilon)}$ kelime vardır.
3. $0 < \delta < 1$ olsun. $n \ge \frac V{\delta \varepsilon^2}$ ise $T_\varepsilon^n$'de en az $(1 - \delta) \, 2^{n(H - \varepsilon)}$ kelime vardır.
:::

::: proof
Madde 1, @eq:aepr-chebyshev eşitsizliğidir, çünkü $T_\varepsilon^n$'nin dışındaki bir kelimenin ya olasılığı $0$'dır ya da $H$'den farkı $\varepsilon$'dan büyüktür.

Madde 2 için, tipik kümenin her kelimesinin olasılığı en az $2^{-n(H + \varepsilon)}$'dur ve hepsinin toplam olasılığı en çok $1$'dir. Demek ki sayıları ile $2^{-n(H + \varepsilon)}$'un çarpımı en çok $1$'dir.

Madde 3 için, $n$ üzerindeki koşul $\frac V{n \varepsilon^2} \le \delta$ olduğunu söyler. O zaman madde 1 gereğince kümenin kelimelerinin toplam olasılığı en az $1 - \delta$'dır. Her birinin olasılığı en çok $2^{-n(H - \varepsilon)}$'dur. Demek ki sayıları ile $2^{-n(H - \varepsilon)}$'un çarpımı en az $1 - \delta$'dır.
:::

$n = 1000$ ve $\varepsilon = 0.05$ ile para için madde 2 en çok $2^{519.0}$ kelime verir. Gerçek sayı $2^{510.4}$'tür. Sınırdaki $H + \varepsilon$ üssünün yerine $H$ konamaz, çünkü kümenin kelimelerinin çoğu $115$ bir içerenlerdir.

@fig:aepr-typical kelimelere bakmanın iki yolunu karşılaştırıyor. Her kelime eşit sayılırsa neredeyse bütün kelimelerde yaklaşık $500$ bir vardır. Her kelime olasılığıyla sayılırsa ağırlık $100$ bir yakınındadır. Tipik küme birinci resimde hiçbir şey, ikincisinde neredeyse her şeydir.

::: figure fig:aepr-typical {fig=p5-aepr-typical width=1.0 panels=2}
$1000$ bitlik kelimeler, birlerinin sayısına göre sıralanmış. Solda: her kelime eşit sayılır ve dağılım hilesiz bir paranınkidir. Sağda: her kelime, $1$ olasılığı $0.1$ olan para için olasılığıyla sayılır. $85$'ten $115$'e kadar olan bant $T_{0.05}^{1000}$ tipik kümesidir. Bu bant, bütün kelimelerin $2^{-489.6}$ kadarlık kısmını ve olasılığın $0.898$'ini tutar.
:::

## En küçük kelime sayısı

Tipik küme iyi bir kümedir, çünkü küçüktür ve olasılığı büyüktür. Çok daha küçük bir küme var mıdır? $0 < \delta < 1$ için
$$ N_n(\delta) = \min \{ \lvert A \rvert : A \subseteq \mathcal{X}^n, \ p^n(A) \ge 1 - \delta \} $$ {#eq:aepr-least}
toplam olasılığı en az $1 - \delta$ olan kelimelerin en küçük sayısı olsun.

Bu sayının depolama için doğrudan bir anlamı vardır. $n$ harfli her kelimeyi $M$ sayıdan biri olarak sakladığımızı ve bu sayıdan bir kelimeyi geri okuduğumuzu varsayalım. Yöntem ne olursa olsun, en çok $M$ kelime, her sayı için bir tane olmak üzere, hatasız geri gelir. Demek ki hata olasılığı en çok $\delta$ olan bir yöntem $M \ge N_n(\delta)$ olmasını gerektirir. $M = N_n(\delta)$ de yeter: en iyi bir kümenin her kelimesine kendi sayısını verin. Bu sayı $\lceil \log N_n(\delta) \rceil$ bit tutar.

::: theorem thm:aepr-source-coding (Bloklar için kaynak kodlama teoremi) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde $H = H(p)$ ve $V = V(p)$ olan bir dağılım olsun. Bütün $n \ge 1$ ve $0 < \delta < 1$ için
$$ nH - \sqrt{\frac{2nV}{1 - \delta}} - \log \frac2{1 - \delta} \ \le \ \log N_n(\delta) \ \le \ nH + \sqrt{\frac{nV}\delta} . $$ {#eq:aepr-source-coding}
Dolayısıyla $(0, 1)$ içindeki her sabit $\delta$ için $\frac1n \log N_n(\delta) \to H(p)$ olur.
:::

::: proof
*İyi bir küme.* $s = \sqrt{nV/\delta}$ diyelim. $A$, $p(x^n) > 0$ ve $\log \frac1{p(x^n)} \le nH + s$ olan kelimelerin kümesi olsun. $V > 0$ ise $\varepsilon = s/n$ ile @eq:aepr-chebyshev bize $p^n(A) \ge 1 - \frac{nV}{s^2} = 1 - \delta$ verir. $V = 0$ ise $1$ olasılıkla $\log \frac1{p(X^n)} = nH$ ve $p^n(A) = 1$ olur. $A$'nın her kelimesinin olasılığı en az $2^{-(nH + s)}$'dir, bu yüzden $A$'da en çok $2^{nH + s}$ kelime vardır.

*Hiçbir küme çok daha küçük değildir.* $t = \sqrt{2nV/(1 - \delta)}$ diyelim. $B$, $p(x^n) > 0$ ve $\log \frac1{p(x^n)} \ge nH - t$ olan kelimelerin kümesi olsun. Aynı biçimde $V > 0$ ise $p^n(B) \ge 1 - \frac{nV}{t^2} = 1 - \frac{1 - \delta}2$, $V = 0$ ise $p^n(B) = 1$ olur. Şimdi $A$, $p^n(A) \ge 1 - \delta$ olan herhangi bir küme olsun. O zaman
$$ p^n(A \cap B) \ge (1 - \delta) - \frac{1 - \delta}2 = \frac{1 - \delta}2 . $$
$B$'nin her kelimesinin olasılığı en çok $2^{-(nH - t)}$'dir. Demek ki $A \cap B$'de en az $\frac{1 - \delta}2 \, 2^{nH - t}$ kelime vardır ve $A$'da da en az bu kadar kelime vardır. Bu, en küçük bir $A$ için de geçerlidir.

$n$'ye bölün. İki sınır da $H$'ye yakınsar.
:::

Limit $\delta$'ya bağlı değildir. Demek ki $n$ büyükse, harf başına $H + 0.01$ bitlik bir oran istenen her küçük hata için yeter. $H - 0.01$ bitle hata yalnızca pozitif olmakla kalmaz. $1$'e yakınsar, çünkü her sabit $\delta < 1$ ve bütün büyük $n$'ler için $2^{n(H - 0.01)}$, $N_n(\delta)$'nın altındadır.

Teorem, bilinen bir teoremin yeni bir biçimidir. $q$, $\mathcal{X}$ üzerindeki düzgün dağılım olsun. O zaman $q^n(A) = \lvert A \rvert/\lvert \mathcal{X} \rvert^n$ olur, bu yüzden en küçük kelime kümesi, $p$'nin $q$'ya karşı en iyi testidir. Stein lemması (@thm:mutu-stein) $D(p \,\Vert\, q) = \log \lvert \mathcal{X} \rvert - H(p)$ üssünü verir ve bu aynı önermedir.

$n = 1000$ ve $\delta = 0.01$ ile para için sınırlar $425.2$ ve $769.7$'dir. $\log N$'nin kesin değeri $531.5$'tir. Program onu şöyle bulur. En iyi küme kelimeleri olasılıklarının sırasına göre alır; $a < \frac12$ için önce hiç bir içermeyen kelimeyi, sonra bir tane $1$ içeren bütün kelimeleri alır ve böyle devam eder.

```go file=examples/P5/typical/typical.go region=least
// LogLeast returns log N, where N is the least number of words of n bits that
// have the probability 1 - da/db together. A bit is 1 with the chance
// a/b < 1/2. It also returns the number of ones in the last words of the set.
func LogLeast(n, a, b, da, db int64) (float64, int64) {
    // The set needs the weight ceil((db - da) b^n / db) in units of 1/b^n.
    need := ceilDiv(new(big.Int).Mul(big.NewInt(db-da), power(b, n)), big.NewInt(db))
    size := new(big.Int)
    for k := int64(0); ; k++ {
        c := new(big.Int).Binomial(n, k)
        one := wordWeight(n, k, a, b)
        all := new(big.Int).Mul(c, one)
        if all.Cmp(need) >= 0 {
            return Log2(size.Add(size, ceilDiv(need, one))), k
        }
        need.Sub(need, all)
        size.Add(size, c)
    }
}
```

Demek ki $\delta = 0.01$ için en iyi küme, en çok $122$ tane bir içeren bütün kelimeleri ve $123$ tane bir içeren kelimelerin bir kısmını kapsar.

::: pitfall pit:aepr-most-likely (Tipik küme, en olası kelimelerin kümesi değildir)
$00 \ldots 0$ kelimesi en olası kelimedir ve her en iyi kümeye aittir. $T_{0.05}^{1000}$'e ait değildir, çünkü harf başına üssü $0.152$'dir ve $0.469$'a yakın değildir. Genel olarak tipik küme, olasılığı fazla küçük olan kelimeler gibi olasılığı fazla büyük olan kelimeleri de dışarıda bırakır. Bunun bedeli küçüktür: $85$'ten az bir içeren kelimelerin olasılığı $0.049$'dur. Kazancı da küçüktür: bunlar $2^{510}$ kelimenin $2^{412}$'sinden azdır. Tipik kümenin üstünlüğü, bütün kelimelerinin üslerinin neredeyse aynı olmasıdır.
:::

İspatlar kaynağın bir özelliğini kullandı: $\frac1n \log \frac1{p(X^n)}$ olasılıkta bir sabite yakınsar.

::: remark rem:aepr-transfer (Başka kaynaklar)
$X_1, X_2, \ldots$ herhangi rastgele harfler, $p(x^n)$, $x^n$ kelimesinin olasılığı olsun ve bir $H$ sayısı için olasılıkta $\frac1n \log \frac1{p(X^n)} \to H$ olduğunu varsayalım. $T_\varepsilon^n$ ve $N_n(\delta)$'yı önceki gibi, bu $p$ ve bu $H$ ile tanımlayın. O zaman $T_\varepsilon^n$'nin olasılığı $1$'e yakınsar. Her $\delta$ ve bütün büyük $n$'ler için bu kümede en çok $2^{n(H + \varepsilon)}$ ve en az $(1 - \delta) 2^{n(H - \varepsilon)}$ kelime vardır ve $\frac1n \log N_n(\delta) \to H$ olur. Bunu görmek için ispatları, Chebyshev eşitsizliğinin yerine “büyük $n$ için olasılık en az $1 - \delta$'dır” koyarak tekrarlayın. Kısım 4.7 ve 4.8 bunu belleği olan kaynaklar için kullanır.
:::

::: check chk:aepr-typical
1. $\mathcal{X}$ üzerindeki düzgün dağılım için, her $\varepsilon > 0$ ile, $T_\varepsilon^n$ tipik kümesinin $\mathcal{X}^n$ olduğunu gösterin.
2. Bağımsız harflerden oluşan bir kaynağın entropisi $2.1$ bittir. $n$ harfli bloklar $2n$ bitle saklanıyor. $n \to \infty$ iken hataya ne olur?
3. $p^n(A) \ge 1 - \delta$ olan bir $A$ kümesi ile $T_\varepsilon^n$ kümesinin kesişiminin olasılığının en az $1 - \delta - \frac V{n \varepsilon^2}$ olduğunu gösterin.
:::
