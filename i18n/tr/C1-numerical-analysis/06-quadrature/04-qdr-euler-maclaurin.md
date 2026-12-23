---
title: Bileşik kurallar ve Euler-Maclaurin formülü
source: content/C1-numerical-analysis/06-quadrature/04-qdr-euler-maclaurin.md
source_hash: "c6a48cf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'deki bileşik yamuk kuralı $T_n$'nin hatası $c_1 h^{2} + O(h^{4})$'tür (@prop:num-trapezoid-expansion). Romberg yöntemi ise hatanın $c_1 h^{2} + c_2 h^{4} + c_3 h^{6} + \cdots$ biçiminde sürdüğünü varsaydı. Bölüm 5 bunun karşıt ucunu buldu: tam bir periyot üzerinde periyodik analitik bir fonksiyon için aynı kuralın hatası geometrik olarak azalır (@prop:tgi-trapezoid-periodic). Her iki olgu da L. Euler ile C. Maclaurin'in 1730'larda ve 1740'larda bulduğu tek bir formülden gelir. Bu formül bir polinom ailesine ihtiyaç duyar.

## Bernoulli polinomları

::: definition def:qdr-bernoulli (Bernoulli polinomları ve sayıları)
$B_0(x) = 1$ ve $k \ge 1$ için şu koşullarla tanımlanan $B_0, B_1, B_2, \dots$ polinomlarına **Bernoulli polinomları** (Bernoulli polynomials) denir:
$$ B_k'(x) = k \, B_{k - 1}(x) , \qquad \int_0^1 B_k(x) \, dx = 0 . $$
$B_k = B_k(0)$ sayılarına **Bernoulli sayıları** (Bernoulli numbers) denir.
:::

::: lean def:qdr-bernoulli
:::

Birinci koşul $B_k$'yi bir sabit farkıyla belirler, ikinci koşul da sabiti belirler. $B_0 = 1$'den başlayarak:
$$ B_1(x) = x - \tfrac{1}{2} , \quad B_2(x) = x^{2} - x + \tfrac{1}{6} , \quad B_3(x) = x^{3} - \tfrac{3}{2} x^{2} + \tfrac{1}{2} x , \quad B_4(x) = x^{4} - 2x^{3} + x^{2} - \tfrac{1}{30} . $$
@fig:qdr-bernoulli bunları çizer. Aşağıda üç özellik kullanılır.

1. $k \ge 2$ için $B_k(1) = B_k(0)$, çünkü $B_k(1) - B_k(0) = \int_0^1 B_k' = k \int_0^1 B_{k - 1} = 0$.
2. $B_k(1 - x) = (-1)^{k} B_k(x)$. $(-1)^{k} B_k(1 - x)$ polinomları tanımdaki iki koşulu sağlar, dolayısıyla bunlar $B_k$'dir.
3. $k \ge 1$ için $B_{2k + 1} = 0$. 2. özellikte $x = 0$ alınırsa $B_{2k + 1}(1) = -B_{2k + 1}(0)$ olur, 1. özelliğe göre de iki değer eşittir.

Tanımdan tümevarımla $B_k(x) = \sum_{j = 0}^{k} \binom{k}{j} B_j \, x^{k - j}$ bulunur. 1. özellikle birlikte $x = 1$ için bu, şu indirgeme bağıntısını verir:
$$ \sum_{j = 0}^{k} \binom{k + 1}{j} B_j = 0 , \qquad k \ge 1 , $$ {#eq:qdr-bernoulli-recurrence}
Bu bağıntı $B_1 = -\frac{1}{2}, B_2 = \frac{1}{6}, B_4 = -\frac{1}{30}, B_6 = \frac{1}{42}, B_8 = -\frac{1}{30}, B_{10} = \frac{5}{66}, B_{12} = -\frac{691}{2730}$ değerlerini hesaplar. Go fonksiyonu bunu kesirlerle, kesin olarak hesaplar:

```go file=examples/C1/quad/quad.go region=euler-maclaurin
B := make([]*big.Rat, m+1)
B[0] = big.NewRat(1, 1)
for k := 1; k <= m; k++ {
    s := new(big.Rat)
    for j := 0; j < k; j++ {
        c := new(big.Rat).SetInt(new(big.Int).Binomial(int64(k+1), int64(j)))
        s.Add(s, c.Mul(c, B[j]))
    }
    B[k] = s.Quo(s.Neg(s), big.NewRat(int64(k+1), 1)) // C(k+1, k) = k + 1
}
return B
```

::: figure fig:qdr-bernoulli {fig=c1-qdr-bernoulli width=0.85}
$[0, 1]$ üzerinde $B_1$'den $B_4$'e Bernoulli polinomları. $B_1$ ve $B_3$ (kesikli) $x = \frac{1}{2}$ etrafında tektir, $B_2$ ve $B_4$ (vurgulu) ise çifttir; 2. özellik de bunu söyler. Her birinin $[0, 1]$ üzerindeki integrali 0'dır. Çift olanlar iki uçta aynı $B_{2k}$ değerini alır, $B_3$ ise iki uçta 0'dır.
:::

## Formül

::: theorem thm:qdr-euler-maclaurin (Euler-Maclaurin formülü) {lean="none: Mathlib has the Bernoulli polynomials, but not the Euler-Maclaurin formula"}
$m \ge 1$ olmak üzere $f \in C^{2m}[a, b]$ olsun, $h = (b - a)/n$ alınsın ve $\tilde{B}_{2m}$, $[0, 1)$ üzerinde $B_{2m}$'ye eşit olan, periyodu 1 olan fonksiyon olsun. O zaman şu eşitlik geçerlidir:
$$ T_n(f) - \int_a^b f = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \, h^{2k} \bigl( f^{(2k - 1)}(b) - f^{(2k - 1)}(a) \bigr) + R_m , $$ {#eq:qdr-euler-maclaurin}
Burada kalan terim ve onun sınırı şöyledir:
$$ R_m = -\frac{h^{2m}}{(2m)!} \int_a^b \tilde{B}_{2m}\Bigl( \frac{x - a}{h} \Bigr) f^{(2m)}(x) \, dx , \qquad \lvert R_m \rvert \le C_m \, (b - a) \, h^{2m} \max_{[a, b]} \lvert f^{(2m)} \rvert , $$
Burada $C_m = \max_{[0, 1]} \lvert B_{2m} \rvert/(2m)!$ olur.
:::

::: proof
Önce $g \in C^{2m}[0, 1]$, $n = 1$ ve $h = 1$ olsun. $B_1' = 1$ ve $B_1(1) = -B_1(0) = \frac{1}{2}$ olduğundan kısmi integrasyon şunu verir:
$$ \int_0^1 g = \int_0^1 B_1' g = \frac{g(0) + g(1)}{2} - \int_0^1 B_1 g' . $$
Yani yamuk hatası $\int_0^1 B_1 g'$ olur. Şimdi $B_1 = B_2'/2$ ile, sonra $B_2/2 = B_3'/3!$ ile ve böyle devam ederek yeniden kısmi integrasyon uygulayın. Her adım şu biçimdedir:
$$ \int_0^1 \frac{B_{j}}{j!} g^{(j)} = \Bigl[ \frac{B_{j + 1}}{(j + 1)!} g^{(j)} \Bigr]_0^1 - \int_0^1 \frac{B_{j + 1}}{(j + 1)!} g^{(j + 1)} . $$
1\. özelliğe göre köşeli parantez $\frac{B_{j + 1}}{(j + 1)!} (g^{(j)}(1) - g^{(j)}(0))$ olur ve 3. özelliğe göre $j + 1$ tek sayı olduğunda sıfırdır. Adımların işaretleri dönüşümlü olduğundan geriye kalan, yani $j + 1$ çift olan köşeli parantezlerin hepsi $+$ işaretiyle girer. $2m - 1$ adımdan sonra
$$ \frac{g(0) + g(1)}{2} - \int_0^1 g = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \bigl( g^{(2k - 1)}(1) - g^{(2k - 1)}(0) \bigr) - \int_0^1 \frac{B_{2m}}{(2m)!} g^{(2m)} . $$
Şimdi $[x_i, x_i + h]$ panelini ve $g(s) = f(x_i + sh)$ fonksiyonunu alın; böylece $g^{(j)}(s) = h^{j} f^{(j)}(x_i + sh)$ olur. Özdeşliği $h$ ile çarpın. Sol taraf paneldeki yamuk hatası olur, köşeli parantez terimleri $\frac{B_{2k}}{(2k)!} h^{2k} (f^{(2k - 1)}(x_{i + 1}) - f^{(2k - 1)}(x_i))$ olur, son integral de $\frac{h^{2m}}{(2m)!} \int_{x_i}^{x_{i + 1}} \tilde{B}_{2m}((x - a)/h) f^{(2m)}(x) \, dx$ olur. $n$ panel üzerinden toplayın. Köşeli parantez terimleri teleskop gibi sadeleşerek $b$ ve $a$ noktalarındaki değerlere iner, integraller de birleşerek $R_m$'yi verir. $R_m$ için sınır, $\lvert \tilde{B}_{2m} \rvert \le (2m)! \, C_m$ eşitsizliğinden çıkar.
:::

@eq:qdr-euler-maclaurin özdeşliği **Euler-Maclaurin formülü**dür (Euler-Maclaurin formula). $m = 1$ için ilk terim $\frac{B_2}{2} h^{2} (f'(b) - f'(a)) = \frac{h^{2}}{12} (f'(b) - f'(a))$ olur; bu, @prop:num-trapezoid-expansion içindeki terimdir. Sonraki terimler $-\frac{h^{4}}{720} (f'''(b) - f'''(a))$ ve $\frac{h^{6}}{30\,240} (f^{(5)}(b) - f^{(5)}(a))$'dır.

## Üç sonuç

*Romberg yöntemi.* @eq:qdr-euler-maclaurin, $h$'ye bağlı olmayan $c_k$ sabitleriyle $T_n(f) = I + c_1 h^{2} + c_2 h^{4} + \dots + c_{m - 1} h^{2m - 2} + O(h^{2m})$ olduğunu gösterir. @alg:romberg algoritmasının dayandığı varsayım budur: tablonun $j$ sütunu $c_j h^{2j}$ terimini yok eder. @fig:qdr-romberg, $\int_0^1 e^{x} \, dx$ için sonucu gösterir. Her sütun bir öncekinden daha hızlı azalır ve tablonun köşesi $f$'nin 33 değeriyle $2.2 \cdot 10^{-16}$'ya ulaşır.

::: figure fig:qdr-romberg {fig=c1-qdr-romberg width=0.95}
$\int_0^1 e^{x} \, dx$ için Romberg tablosu $R(k, j)$'nin hataları, $f$'nin $2^{k} + 1$ değerini kullanan $k$ satırına karşı çizilmiştir. $j = 0$ sütunu yamuk kuralıdır ve hatası her satırda 4'e bölünür; $j = 1$ sütunu (vurgulu) Simpson kuralıdır ve hatası her satırda 16'ya bölünür. $j$ sütununun hatası, yuvarlama düzeyine ulaşana kadar her satırda $4^{j + 1}$ sayısına bölünür. Alttaki kısa çizgi 5. sütundur.
:::

*Uç düzeltmeleri.* Uçlardaki tek mertebeli türevler biliniyorsa terimler çıkarılabilir. $n = 8$ ile $\int_0^1 e^{x}$ için, $T_8$'den ilk $m$ terim çıkarıldığında hatalar $m = 0, 1, 2, 3$ için $2.2 \cdot 10^{-3}$, $5.8 \cdot 10^{-7}$, $2.2 \cdot 10^{-10}$ ve $8.5 \cdot 10^{-14}$ olur. Go fonksiyonu `TrapezoidCorrected` bunu yapar. Türevleri uçlara yakın değerlerin farklarıyla değiştirirseniz klasik Gregory kurallarını elde edersiniz.

*Periyodik fonksiyonlar.* $f$ pürüzsüz ve periyodu $b - a$ olan periyodik bir fonksiyonsa bütün uç terimleri sıfır olur ve her $m$ için $\lvert T_n(f) - I \rvert \le C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$ geçerlidir. Hata, $h$'nin her kuvvetinden daha hızlı azalır. Analitik $f$ için Bölüm 5 bunu geometrik bir hıza keskinleştirdi. @fig:qdr-trapezoid-periodic, $f(x) = e^{\cos x}$ fonksiyonunu tam periyot $[0, 2\pi]$ üzerinde ve $[0, \frac{\pi}{2}]$ üzerinde karşılaştırır. Tam periyotta $n = 16$ için hata $4.4 \cdot 10^{-15}$'tir. Çeyrek periyotta $f'(\frac{\pi}{2}) = -1 \ne f'(0) = 0$ olduğundan @eq:qdr-euler-maclaurin eşitliğinin ilk terimi vardır ve hatanın $n^{2}$ ile çarpımı $\frac{1}{12} (\frac{\pi}{2})^{2} = 0.2056$ değerine yaklaşır.

::: figure fig:qdr-trapezoid-periodic {fig=c1-qdr-trapezoid-periodic width=0.95}
$\int e^{\cos x} \, dx$ için yamuk kuralı $T_n$'nin hatası, $n$'ye karşı çizilmiştir. Tam periyot $[0, 2\pi]$ üzerinde (vurgulu) hata geometrik olarak azalır ve $n = 14$'te yuvarlama düzeyine ulaşır. $[0, \frac{\pi}{2}]$ üzerinde (siyah) uç terimleri birbirini götürmez ve hata yalnızca $n^{-2}$ gibi azalır: $n = 4$'te $1.3 \cdot 10^{-2}$'den $n = 64$'te $5.0 \cdot 10^{-5}$'e iner.
:::

$m \to \infty$ için seri genel olarak yakınsamaz, çünkü $B_{2k}/(2k)!$ terimi $\pm 2/(2\pi)^{2k}$ gibi davranır ve $B_{2k}$ her kuvvetten daha hızlı büyür. Formül, sabit ve küçük bir $m$ ile kullanılır.

Bir karşı örnek: $[0, 1]$ üzerinde $f(x) = \sqrt{x}$ için türev 0'da sınırsızdır, teorem $m = 1$ ile bile uygulanamaz ve $h^{2}$'nin kuvvetleriyle bir açılım yoktur. $T_n$'nin hataları $h^{3/2}$ gibi azalır: $n = 4$'te $-2.3 \cdot 10^{-2}$'den $n = 256$'da $-5.0 \cdot 10^{-5}$'e iner. Romberg yöntemi burada yanlış yasayı varsayar ve az kazanç sağlar.

::: pitfall pit:qdr-periodic-full-period
Periyodik fonksiyonlar için hızlı yakınsama, aralığın periyodun tam katı olmasını ister. Aynı pürüzsüz periyodik $f$ fonksiyonunu bir periyodun yalnızca bir kısmı üzerinde integre ederseniz, @fig:qdr-trapezoid-periodic içindeki siyah noktaların gösterdiği gibi, genel bir fonksiyonun $h^{2}$ hızını elde edersiniz.
:::

::: check chk:qdr-euler-maclaurin
1. @def:qdr-bernoulli içindeki iki koşulla $B_2$'den $B_3$'ü bulun.
2. $[0, 1]$ üzerinde $f(x) = x^{2}$ ve $n = 1$ için @eq:qdr-euler-maclaurin eşitliğini $m = 1$ ile kontrol edin; burada $R_1 = 0$'dır.
3. $n$ noktalı yamuk kuralının, $k$ sayısı $n$'nin katı olmadığında $\cos kx$ fonksiyonunu $[0, 2\pi]$ üzerinde neden kesin olarak integre ettiğini açıklayın.
:::
