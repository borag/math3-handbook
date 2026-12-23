---
title: "Krawtchouk polinomları"
source: content/D5-coding-theory/10-macwilliams/04-macw-krawtchouk.md
source_hash: "3637c06f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

MacWilliams özdeşliğinin katsayıları, tam sayılardan oluşan sabit bir tabloyla, her ağırlık için bir doğrusal denklem verir.

::: definition def:macw-krawtchouk (Krawtchouk polinomları)
$n \ge 1$, $q \ge 2$ ve $0 \le k \le n$ tam sayılar olsun. Derecesi $k$ olan **Krawtchouk polinomu** (Krawtchouk polynomial) şudur:
$$ K_k(X) = \sum_{j=0}^{k} (-1)^j (q - 1)^{k-j} \binom{X}{j} \binom{n - X}{k - j} , $$ {#eq:macw-krawtchouk}
burada $\binom{X}{j} = X(X - 1) \cdots (X - j + 1)/j!$'dir.
:::

::: lean def:macw-krawtchouk
:::

Sembol $n$'yi ve $q$'yu göstermez. $K_k$'nin baş katsayısı $(-q)^k/k!$'dir. $0 \le i \le n$ olan bir $i$ tam sayısı için binom teoremi şunu verir:
$$ \sum_{k=0}^{n} K_k(i) \, z^k = \bigl( 1 + (q - 1)z \bigr)^{n-i} (1 - z)^i . $$ {#eq:macw-generating}

::: theorem thm:macw-krawtchouk (Dualin ağırlık dağılımı)
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve ağırlık dağılımı $(A_i)$ olan bir doğrusal kod, $(A'_k)$ da $C^{\perp}$'in ağırlık dağılımı olsun. O zaman
$$ A'_k = \frac{1}{|C|} \sum_{i=0}^{n} A_i K_k(i) \qquad (0 \le k \le n) . $$ {#eq:macw-transform}
:::

::: proof
@eq:macw-identity özdeşliğinde $x = 1$ ve $y = z$ koyun. Sağ taraf $|C|^{-1} \sum_i A_i (1 + (q - 1)z)^{n-i} (1 - z)^i$'dir. $z^k$'nin katsayılarını karşılaştırın ve @eq:macw-generating eşitliğini kullanın.
:::

::: lean thm:macw-krawtchouk
:::

@eq:macw-word-transform eşitliğinde aynı karşılaştırma, ağırlığı $i$ olan bir $u$ kelimesi için,
$$ \sum_{\operatorname{wt}(v) = k} \chi(u \cdot v) = K_k(i) $$ {#eq:macw-sphere-sum}
verir; bu, $\mathbb{F}_q$'nun aşikâr olmayan her $\chi$ toplamsal karakteri için geçerlidir. Demek ki $K_k(i)$, ağırlığı $k$ olan bütün kelimeler üzerinden birim köklerin bir toplamıdır (@fig:macw-krawtchouk).

::: figure fig:macw-krawtchouk {fig=d5-macw-krawtchouk width=1}
$n = 12$, $q = 2$ ve $k = 1, 2, 3, 4$ için $K_k(i)$'nin $i = 0, \dots, 12$ tam sayılarındaki değerleri, $K_k(0) = \binom{12}{k}$'ye bölünmüş olarak. İnce eğriler polinomları tam sayıların arasında gösterir.
:::

::: proposition prop:macw-k1 (İlk değerler)
$K_0 = 1$, $K_1(X) = (q - 1)n - qX$ ve $K_k(0) = \binom{n}{k} (q - 1)^k$'dir.
:::

::: proof
$k = 1$ için tanım $(q - 1)(n - X) - X$ verir. $X = 0$ için yalnızca $j = 0$ terimi 0 değildir.
:::

::: lean prop:macw-k1
:::

::: proposition prop:macw-orthogonality (Ortogonallik ve indirgeme bağıntısı) {lean="none: needs the generating function of the Krawtchouk polynomials in two variables; the proof is long"}
1. $0 \le k, l \le n$ için
$$ \sum_{i=0}^{n} \binom{n}{i} (q - 1)^i K_k(i) K_l(i) = \begin{cases} q^n \binom{n}{k} (q - 1)^k & \text{eğer } k = l , \\ 0 & \text{eğer } k \ne l . \end{cases} $$ {#eq:macw-orthogonality}
2. $1 \le k \le n - 1$ ve $0 \le i \le n$ için
$$ (k + 1) K_{k+1}(i) = \bigl( k + (q - 1)(n - k) - qi \bigr) K_k(i) - (q - 1)(n - k + 1) K_{k-1}(i) . $$ {#eq:macw-recurrence}
:::

::: proof
1. Sol tarafı $z^k w^l$ ile çarpın ve $k$ ve $l$ üzerinden toplayın. @eq:macw-generating ve binom teoremi gereğince sonuç şudur:
$$ \bigl[ (1 + (q - 1)z)(1 + (q - 1)w) + (q - 1)(1 - z)(1 - w) \bigr]^n = \bigl[ q + q(q - 1)zw \bigr]^n . $$
Yalnızca $z^k w^k$ çarpımları, $q^n \binom{n}{k} (q - 1)^k$ katsayısıyla ortaya çıkar.

2. $G$, @eq:macw-generating eşitliğinin sağ tarafı olsun. Türevi $(1 + (q - 1)z)(1 - z) \, G' = \bigl( (q - 1)n - qi - (q - 1)nz \bigr) G$ eşitliğini sağlar. Solda $z^k$'nin katsayısı, hepsi $i$'de olmak üzere, $(k + 1)K_{k+1} + (q - 2)kK_k - (q - 1)(k - 1)K_{k-1}$'dir. Sağda $((q - 1)n - qi)K_k - (q - 1)nK_{k-1}$'dir. Buradan $(k + 1)K_{k+1}$'i bulun.
:::

İndirgeme bağıntısındaki bütün sayılar tam sayıdır ve $k + 1$'e her bölme kalansızdır.

::: algorithm alg:macw-krawtchouk (Krawtchouk değerlerinin tablosu)
1. girdi: $n \ge 1$ ve $q \ge 2$
2. $i = 0, \dots, n$ için: $K_0(i) = 1$ ve $K_1(i) = (q - 1)n - qi$ olsun
3. $k = 1, \dots, n - 1$ için: $K_{k+1}(i)$'yi @eq:macw-recurrence bağıntısından hesaplayın
:::

::: algorithm alg:macw-transform (MacWilliams dönüşümü)
1. girdi: $A_0 = 1$ ve $A_i \ge 0$ olan tam sayıların bir $(A_0, \dots, A_n)$ listesi ve $q$
2. $K_k(i)$ tablosunu ve $0 \le k \le n$ için $b_k = \sum_i A_i K_k(i)$'yi hesaplayın
3. her $b_k$'yi $M = \sum_i A_i$'ye bölün; bir sonuç negatifse ya da tam sayı değilse, $\mathbb{F}_q$ üzerindeki hiçbir doğrusal kodun ağırlıklarının bunlar olmadığını bildirin
4. çıktı: $A'_k = b_k / M$ sayıları
:::

```go file=examples/D5/weights/weights.go region=transform
t := Krawtchouk(n, q)
b := make([]*big.Int, n+1)
for k := range b {
    b[k] = new(big.Int)
    for i := range a {
        b[k].Add(b[k], new(big.Int).Mul(a[i], t[k][i]))
    }
}
```

Testten geçen bir listenin bir koda ait olması gerekmez. Bölüm 3, 6 ve 7'nin kodları için sonuçlar, dual kodların kelimelerini tek tek saymakla uyuşur.

## Lloyd'un polinomları

Kısım 3.7, mükemmel kodları dışlamak için S. P. Lloyd'un bir polinomunu kullandı. Bu polinom $L_t = K_0 + K_1 + \dots + K_t$'dir. @eq:macw-generating eşitliğini $1 - z$'ye bölün. $1 \le i \le n$ için $L_t(i)$'nin, $(1 + (q - 1)z)^{n-i} (1 - z)^{i-1}$'de $z^t$'nin katsayısı olduğunu görürüz. Bu, $n - 1$ uzunluğu için derecesi $t$ olan Krawtchouk polinomunun $i - 1$'deki değeridir. $n = 23$, $t = 3$ ve $q = 2$ için sıfırlar, Kısım 3.7'nin söylediği gibi, 8, 12 ve 16'dır. @exr:macw-lloyd Lloyd koşulunu doğrusal kodlar için ispatlar.

## MDS kodları

$n$, $k$ ve $q$ parametreleri bir MDS kodunun bütün ağırlıklarını belirler.

::: theorem thm:macw-mds-weights (Bir MDS kodunun ağırlıkları) {lean="none: needs the number of codewords that vanish on each set of positions and an inversion of the binomial sums; the proof is long"}
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve boyutu $k \ge 1$ olan doğrusal bir MDS kodu ve $d = n - k + 1$ olsun. $d \le w \le n$ için
$$ A_w = \binom{n}{w} \sum_{j=0}^{w-d} (-1)^j \binom{w}{j} \bigl( q^{w-d+1-j} - 1 \bigr) . $$ {#eq:macw-mds}
:::

::: proof
$s$ konumlu bir $S$ kümesi için $N(S)$, $S$'nin dışında 0 olan kod kelimelerinin sayısı olsun. $s < d$ ise $N(S) = 1$'dir. $s \ge d$ ise $S$'nin dışında $n - s \le k - 1$ konum vardır. Bunlar $C$'nin bir bilgi kümesinin içindedir (@prop:cbd-mds-columns); orada bir kod kelimesinin harfleri herhangi $k$ harf olabilir ve kod kelimesi bunlarla belirlenir. Demek ki $N(S) = q^{k-(n-s)} = q^{s-d+1}$.

$|S| = w \ge d$ olsun. $S$'nin 0 harfi bulunan konumları üzerinden içerme ve dışlama gereğince (@thm:inclusion-exclusion), sıfırdan farklı harfleri tam olarak $S$'de bulunan kod kelimelerinin sayısı şudur:
$$ \sum_{T \subseteq S} (-1)^{w - |T|} N(T) = \sum_{T \subseteq S} (-1)^{w - |T|} \bigl( N(T) - 1 \bigr) . $$
İkinci biçim doğrudur, çünkü $w \ge 1$ için $\sum_T (-1)^{w - |T|} = 0$'dır. Şimdi yalnızca $|T| = w - j \ge d$ olan kümeler sayılır. Her $j$ için bunlardan $\binom{w}{j}$ tane vardır ve $N(T) - 1 = q^{w-j-d+1} - 1$'dir. Son olarak $\binom{n}{w}$ tane $S$ kümesi vardır.
:::

$k = n$ için formül, uzayın tamamının ağırlıkları olan $\binom{n}{w} (q - 1)^w$'yi verir. $k = 1$ için $A_n = q - 1$ verir.

::: example ex:macw-rs (Bir Reed-Solomon kodu)
$\operatorname{RS}_{16}[15, 5]$ için $d = 11$ ve $A_{11} = 15 \binom{15}{11} = 20\,475$'tir. Öteki sayılar $A_{12} = 34\,125$, $A_{13} = 204\,750$, $A_{14} = 389\,250$ ve $A_{15} = 399\,975$'tir (@fig:macw-mds). $A_0 = 1$ ile birlikte toplamları $16^5 = 1\,048\,576$'dır.
:::

::: figure fig:macw-mds {fig=d5-macw-mds width=0.9}
$\operatorname{RS}_{16}[15, 5]$'in ağırlık dağılımı. Noktalar, uzunluğu 15 olan $16^5$ rastgele kelime için ortalama sayıları gösterir.
:::

## Kuvvet momentleri

Küçük $r$ için $\sum_i i^r A_i$ toplamı, dual kodun yalnızca birkaç kelimesine bağlıdır.

::: proposition prop:macw-pless (Kuvvet momentleri) {lean="none: needs an exchange of binomial sums of both weight distributions; the proof is long"}
$C$, $(A_i)$ ve $(A'_j)$, @thm:macw-krawtchouk teoremindeki gibi olsun. $0 \le r \le n$ için
$$ \sum_{i=0}^{n} \binom{i}{r} A_i = \frac{|C|}{q^r} \sum_{j=0}^{r} (-1)^j \binom{n - j}{r - j} (q - 1)^{r-j} A'_j . $$ {#eq:macw-binomial-moments}
Özel olarak $n \ge 2$ için
$$ \begin{aligned} \sum_i A_i &= |C| , \qquad \sum_i i A_i = \frac{|C|}{q} \bigl( (q - 1)n - A'_1 \bigr) , \\ \sum_i i^2 A_i &= \frac{|C|}{q^2} \bigl( (q - 1)n((q - 1)n + 1) - (2(q - 1)n - q + 2) A'_1 + 2A'_2 \bigr) . \end{aligned} $$ {#eq:macw-power-moments}
:::

::: proof
Özdeşliği, $|C^{\perp}| = q^n/|C|$ ile $C^{\perp}$'e uygulayın ve $x = 1$ ve $y = 1 + t$ koyun. O zaman $x + (q - 1)y = q + (q - 1)t$ ve $x - y = -t$'dir, dolayısıyla
$$ \sum_i A_i (1 + t)^i = \frac{|C|}{q^n} \sum_j A'_j \bigl( q + (q - 1)t \bigr)^{n-j} (-t)^j . $$
$t^r$'nin katsayısı @eq:macw-binomial-moments eşitliğini verir. Özel durumlar $i^2 = 2\binom{i}{2} + i$ ile çıkar.
:::

Her $i^r$ kuvveti, $\binom{i}{0}, \dots, \binom{i}{r}$'nin, katsayıları $v! \, S(r, v)$ olan bir bileşimidir; burada $S(r, v)$ bir [[stirling-second-kind|ikinci tür Stirling sayısıdır]]. Demek ki her $r \le n$ için $\sum_i i^r A_i$, $A'_0, \dots, A'_r$'nin bir bileşimidir. Bu formüllere **Pless kuvvet momentleri** (Pless power moments) denir.

Bütün kod kelimelerinde 0 olan bir konum yoksa $A'_1 = 0$'dır ve bir kod kelimesinin ortalama ağırlığı $(1 - 1/q)n$'dir. $C^{\perp}$'in en küçük uzaklığı en az 3 ise ağırlığın varyansı $(q - 1)n/q^2$'dir. İkisi de, $\mathbb{F}_q^n$'nin düzgün dağılımlı rastgele bir kelimesi için olan değerlerdir.

::: check chk:macw-krawtchouk
1. Uzunluğu 4 olan, dört kelimeli ve ağırlıkları $0, 3, 3, 3$ olan ikili bir doğrusal kod var mıdır? @eq:macw-transform eşitliğinde $k = 1$'i kullanın.
2. $q = 2$ ise hangi $i$ için $K_1(i) = 0$ olur? Bu, $\operatorname{wt}(u) = n/2$ olan $\{0, u\}$ kodunun ve dualinin ağırlıkları hakkında ne söyler?
3. $C$, $\mathbb{F}_q$ üzerinde $n = 4$ ve $k = 2$ olan doğrusal bir MDS kodu olsun. $A_3$ ve $A_4$'ü hesaplayın.
:::
