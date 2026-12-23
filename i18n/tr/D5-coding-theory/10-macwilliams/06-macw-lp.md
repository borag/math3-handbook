---
title: "Doğrusal programlama sınırı"
source: content/D5-coding-theory/10-macwilliams/06-macw-lp.md
source_hash: "06a550d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu $n$ ve en küçük uzaklığı $d$ olan bir kod ne kadar büyük olabilir? Kodun doğrusal olması gerekmez, dolayısıyla kod kelimesi ikililerini sayarız.

::: definition def:macw-distance-distribution (Uzaklık dağılımı)
$C$, $q \ge 2$ harfli bir alfabe üzerinde uzunluğu $n$ olan kelimelerin boş olmayan bir kümesi olsun. Uzaklık dağılımı $(A_0, \dots, A_n)$'dir; burada $A_i$, $d(u, u') = i$ olan $(u, u') \in C \times C$ ikililerinin sayısının $1/|C|$ katıdır.
:::

::: lean def:macw-distance-distribution
:::

Yine $A_0 = 1$ ve $\sum_i A_i = |C|$'dir. $A_i$'ler ortalamalardır, dolayısıyla tam sayı olmaları gerekmez. Doğrusal bir kod için $d(u, u') = \operatorname{wt}(u - u')$'dir ve her kod kelimesi $|C|$ yolla bir farktır. Demek ki uzaklık dağılımı ağırlık dağılımıdır. Doğrusal olmayan bir kodun dual kodu yoktur, ama dönüşüm yine anlamlıdır.

::: proposition prop:macw-lp-nonnegative (Dönüşüm negatif değildir)
$(A_i)$, $q$ harf üzerinde uzunluğu $n$ olan ve boş olmayan bir kodun uzaklık dağılımı olsun. O zaman $0 \le k \le n$ için $\sum_{i=0}^{n} A_i K_k(i) \ge 0$'dır.
:::

::: proof
Harflere $0, 1, \dots, q - 1$ adlarını verin ve onlarla $q$ modülünde hesap yapın. Uzaklıklar değişmez ve $q$'nun bir asal kuvveti olması gerekmez. $\omega = e^{2\pi i/q}$ olsun. $a \not\equiv 0$ için $\sum_{b=0}^{q-1} \omega^{ab}$ geometrik toplamı 0'dır. @eq:macw-word-transform eşitliğinin ispatı bundan başka bir şey kullanmadı, dolayısıyla $\sum_{\operatorname{wt}(v) = k} \omega^{u \cdot v} = K_k(\operatorname{wt}(u))$'dur. Demek ki
$$ |C| \sum_{i} A_i K_k(i) = \sum_{u, u' \in C} \; \sum_{\operatorname{wt}(v) = k} \omega^{(u - u') \cdot v} = \sum_{\operatorname{wt}(v) = k} \Bigl| \sum_{u \in C} \omega^{u \cdot v} \Bigr|^2 \ge 0 . $$ {#eq:macw-square}
:::

::: lean prop:macw-lp-nonnegative
:::

Demek ki bilinmeyen $A_d, \dots, A_n$ sayıları doğrusal eşitsizlikler sağlar. Bir doğrusal program, doğrusal eşitsizlikler altında doğrusal bir fonksiyonun, burada bu sayıların toplamının, maksimumunu bulur.

::: theorem thm:macw-lp (Delsarte'ın doğrusal programlama sınırı) {lean="none: rests on prop:macw-orthogonality"}
$q \ge 2$ ve $1 \le d \le n$ olsun.

1. $A_q(n, d)$, şu eşitsizlikleri sağlayan bütün $x_i \ge 0$ gerçek sayıları üzerinden $1 + x_d + \dots + x_n$'nin en büyük değerinden büyük değildir:
$$ K_k(0) + \sum_{i=d}^{n} x_i K_k(i) \ge 0 \qquad (1 \le k \le n) . $$ {#eq:macw-lp}
2. Bütün $\beta_k \ge 0$ olmak üzere $\beta = 1 + \beta_1 K_1 + \dots + \beta_n K_n$ olsun ve $i = d, \dots, n$ için $\beta(i) \le 0$ olduğunu varsayın. O zaman $A_q(n, d) \le \beta(0)$.
3. $q = 2$ ve $d$ çift sayıysa, iki maddede de $i$'nin çift sayı olan değerleri yeter.

Madde 1'deki sayıya **doğrusal programlama sınırı** (linear programming bound) denir.
:::

::: proof
1. $C$, uzaklıkları en az $d$ olan ve $A_q(n, d)$ kelimesi bulunan bir kod olsun. $x_i = A_i$ sayıları @prop:macw-lp-nonnegative gereğince eşitsizlikleri sağlar ve $1 + \sum x_i = |C|$'dir. Bir en büyük değer vardır: $z = 1$'de @eq:macw-generating gereğince bütün $K_k(i)$'lerin $k$ üzerinden toplamı $i \ge 1$ için 0, $i = 0$ için $q^n$'dir. Demek ki eşitsizlikler toplanınca $q^n - (1 + \sum x_i) \ge 0$ verir. Çözümlerin kümesi kapalı ve sınırlıdır ve $x = 0$'ı içerir.

2. Aynı kod için
$$ |C| = \sum_i A_i K_0(i) \le \sum_i A_i \beta(i) = \beta(0) + \sum_{i=d}^{n} A_i \beta(i) \le \beta(0) . $$ {#eq:macw-dual-certificate}

3. @lem:cbd-change-length gereğince $A_2(n, d) = A_2(n - 1, d - 1)$'dir. Uzunluğu $n - 1$ olan en büyük bir kodun her kelimesine bir parite biti ekleyin. Yeni kodun, ağırlığı çift sayı olan $A_2(n, d)$ kelimesi vardır, dolayısıyla bütün uzaklıkları çift sayıdır ve en az $d$'dir. İki ispatta da bu kodu kullanın.
:::

$\beta$ polinomu bir sertifikadır. Bir program onu herhangi bir yolla bulabilir ve ikinci bir program işaretleri kontrol eder.

::: example ex:macw-plotkin (Plotkin sınırı)
$qd > (q - 1)n$ olsun ve $\beta = 1 + K_1/(qd - (q - 1)n)$ alın. $K_1(i) = (q - 1)n - qi$ azalan olduğu için $i \ge d$ iken $\beta(i) \le \beta(d) = 0$'dır. $\theta = 1 - 1/q$ ile sınır $\beta(0) = d/(d - \theta n)$'dir. Bu, yeniden @thm:cbd-plotkin teoremidir.
:::

::: algorithm alg:macw-lp (Doğrusal programlama sınırı)
1. girdi: $n$, $q$ ve izin verilen uzaklıkların listesi
2. @eq:macw-lp eşitsizliklerini, her $k$ için iki tarafın farkını ölçen yeni bir değişkenle yazın ve $x = 0$'dan başlayın
3. değeri 0 olan bir değişkeni artırmak toplamı artırdığı sürece: bunların ilkini alın, başka bir değişken 0 olana kadar onu artırın ve denklemleri, sıfırdan farklı değişkenlerin yeni kümesi için çözün
4. çıktı: değer ve toplamın son biçiminden $\beta_k$ sayıları
:::

Bu, kesin kesirlerle simpleks yöntemidir. Birkaçı 0 olduğunda da, ilk değişkeni almak Bland kuralıdır; bu kural sonsuz bir döngüyü önler. Sıradaki program parçası, $\beta_k$ için `y[k]` ve $\beta(i)$ için `at(i)` ile sertifikayı kontrol eder.

```go file=examples/D5/weights/weights.go region=certify
at := func(i int) *big.Rat {
    s := new(big.Rat)
    for k, c := range y {
        s.Add(s, new(big.Rat).Mul(c, new(big.Rat).SetInt(table[k][i])))
    }
    return s
}
ok = y[0].Cmp(big.NewRat(1, 1)) == 0
for _, c := range y {
    ok = ok && c.Sign() >= 0
}
for _, i := range dist {
    ok = ok && at(i).Sign() <= 0
}
```

Tablo, $q = 2$ için bazı değerleri, A. E. Brouwer'ın tablosundan bilinen en iyi üst sınırlarla birlikte gösterir [@brouwer2026].

| $(n, d)$ | $(8, 4)$ | $(9, 4)$ | $(13, 6)$ | $(17, 8)$ | $(20, 8)$ | $(24, 8)$ |
|:--|:--|:--|:--|:--|:--|:--|
| doğrusal program | $16$ | $25.6$ | $40$ | $50.7$ | $290.6$ | $4096$ |
| en iyi üst sınır | $16$ | $20$ | $32$ | $36$ | $256$ | $4096$ |

$(24, 8)$ için sınır $\mathcal{G}_{24}$'ün büyüklüğüdür, dolayısıyla uzunluğu 24 ve $d = 8$ olan hiçbir kod, doğrusal olsun olmasın, daha büyük değildir. $(9, 4)$ için program 25 verir ve @fig:cbd-opening içindeki 20 değerinin ispatı daha fazlasını gerektirir [@best1978].

## Uzun kodlar

Her $n$ için bir $\beta$ seçimi bir eğri verir. R. J. McEliece ve ortak yazarları $q = 2$ için iki tane buldu. Birincisi @prop:cbd-mrrw önermesindedir, ikincisi en az onun kadar iyidir.

::: proposition prop:macw-mrrw (McEliece, Rodemich, Rumsey ve Welch'in ikinci sınırı, ispatsız) {lean="none: the second linear programming bound of McEliece, Rodemich, Rumsey and Welch is not in Mathlib; the book gives no proof"}
$h$ ikili entropi fonksiyonu olmak üzere, $0 \le s \le 1$ için $g(s) = h\bigl( \frac{1}{2} (1 - \sqrt{1 - s}) \bigr)$ olsun. $0 < \delta < 1/2$ için
$$ \alpha_2(\delta) \le \min_{0 \le u \le 1 - 2\delta} \bigl( 1 + g(u^2) - g(u^2 + 2\delta u + 2\delta) \bigr) . $$ {#eq:macw-mrrw}
:::

$u = 1 - 2\delta$'da parantez @eq:cbd-mrrw eşitsizliğinin sağ tarafıdır, $u = 0$'da ise Elias-Bassalygo sınırıdır. Demek ki yeni eğri ikisinin de altındadır. Hesabımıza göre @eq:cbd-mrrw sınırından yalnızca $\delta < 0.273$ için farklıdır (@fig:macw-lp). $\delta = 0.1$'de $0.693$ verir; Elias-Bassalygo sınırı orada $0.702$'dir. Ağustos 2026'da iki sınır da küçük bir miktar iyileştirildi [@barg2026].

::: figure fig:macw-lp {fig=d5-macw-lp width=1}
Sol: uzun ikili kodlar için Bölüm 4'ten dört sınır, @prop:macw-mrrw önermesinin ikinci sınırıyla birlikte. Sağ: Elias-Bassalygo eğrisiyle fark; negatif bir değer daha iyi bir sınırdır.
:::

::: check chk:macw-lp
1. $\{000, 001, 011\}$ kodunun uzaklık dağılımını hesaplayın.
2. $d$ çift sayı, $q = 2$ ve $n < 2d$ olsun. Hangi $\beta$, $A_2(n, d) \le 2d/(2d - n)$ olduğunu ispatlar?
3. Bir program, içlerinden biri $-10^{-12}$'ye eşit olan $\beta_1, \dots, \beta_n$ döndürüyor. Bu neyi ispatlar?
:::
