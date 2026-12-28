---
title: Abel teoremi
source: content/N1-calculus/15-power-series/06-ps-abel.md
source_hash: "b46c2930"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:ps-log-series içindeki $L(x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots$ serisinin yakınsaklık yarıçapı 1'dir ve $x = 1$ noktasında alterne harmonik seri $1 - \frac12 + \frac13 - \cdots$ olur. Bu seri @thm:alternating-series-test ile yakınsar. $(-1, 1)$ aralığında toplam $\ln(1 + x)$'tir (Bölüm 16) ve $x \to 1$ iken bu değer $\ln 2$'ye yakınsar. $x = 1$ noktasındaki toplam $\ln 2$'ye eşit midir? @thm:ps-uniform buna karar veremez ama Abel teoremi karar verebilir: seri bir uç noktada yakınsarsa, oradaki toplam içeriden alınan limittir.

::: theorem thm:abel (Abel teoremi)
$\sum_{n=0}^\infty c_n$ serisi $s$ toplamına yakınsasın. O zaman $\sum c_n x^n$ serisi $|x| < 1$ için yakınsar ve toplamı $f$ şunu sağlar:
$$ \lim_{x \to 1^-} f(x) = s . $$
:::

::: proof
Seri $x = 1$ noktasında yakınsar, bu yüzden @lem:ps-domination ile $|x| < 1$ için mutlak yakınsar. $s_n = c_0 + \dots + c_n$ olsun ve $s_{-1} = 0$ alalım. Böylece her $n \ge 0$ için $c_n = s_n - s_{n-1}$ olur.

Önce kısmi toplama yaparız. $|x| < 1$ ve $N \ge 1$ için
$$ \sum_{n=0}^N c_n x^n = \sum_{n=0}^N s_n x^n - x \sum_{n=0}^{N-1} s_n x^n = (1 - x) \sum_{n=0}^{N-1} s_n x^n + s_N x^N . $$
$(s_n)$ dizisi yakınsaktır, bu yüzden sınırlıdır: $|s_n| \le B$. O hâlde $\sum s_n x^n$ serisi, $\sum B |x|^n$ ile karşılaştırılarak mutlak yakınsar ve $s_N x^N \to 0$ olur. $N \to \infty$ yapalım:
$$ f(x) = (1 - x) \sum_{n=0}^\infty s_n x^n . $$
$(1 - x) \sum_{n=0}^\infty x^n = 1$ olduğundan $s = (1 - x) \sum s x^n$ yazıp çıkarabiliriz:
$$ f(x) - s = (1 - x) \sum_{n=0}^\infty (s_n - s) x^n . $$ {#eq:ps-abel-identity}
$\varepsilon > 0$ olsun. $n > N$ için $|s_n - s| < \varepsilon/2$ olacak biçimde $N$ seçin ve $C = \sum_{n=0}^N |s_n - s|$ alın. $0 < x < 1$ için seriyi $N$'de ikiye ayırın:
$$ |f(x) - s| \le (1 - x) C + (1 - x) \sum_{n > N} \frac{\varepsilon}{2} x^n \le (1 - x) C + \frac{\varepsilon}{2} , $$
çünkü $(1 - x) \sum_{n > N} x^n \le (1 - x) \sum_{n \ge 0} x^n = 1$. $\delta = \varepsilon/(2C + 1)$ alın. $1 - \delta < x < 1$ için $(1 - x) C < \varepsilon/2$ olur, dolayısıyla $|f(x) - s| < \varepsilon$ elde ederiz. Bu, @def:one-sided-limit içindeki tek yönlü limittir.
:::

::: lean thm:abel
:::

$x$ yerine $x/R$ ya da $-x/R$ yazarsak teorem, herhangi bir $R$ yarıçapının her iki ucunda da geçerlidir: toplam, uç noktalar dâhil, yakınsaklık aralığında süreklidir.

::: example ex:ps-log2-leibniz (İki klasik toplam)
1. $L(1) = \sum (-1)^{n+1}/n$ serisi yakınsar. @thm:abel ve $\ln$ fonksiyonunun sürekliliği (Bölüm 16) ile
$$ 1 - \frac12 + \frac13 - \frac14 + \cdots = \lim_{x \to 1^-} \ln(1 + x) = \ln 2 . $$
2. @eq:ps-arctan-series içindeki $A(1) = \sum (-1)^n/(2n + 1)$ serisi @thm:alternating-series-test ile yakınsar. @thm:abel ve $\arctan 1 = \pi/4$ (Bölüm 16) ile
$$ 1 - \frac13 + \frac15 - \frac17 + \cdots = \frac{\pi}{4} . $$
:::

::: example ex:ps-abel-converse (Karşıt geçerli değildir)
$\sum (-1)^n x^n$ serisinin toplamı $1/(1 + x)$'tir ve $x \to 1^-$ iken $\frac12$'ye yakınsar. $x = 1$ noktasında seri $1 - 1 + 1 - \cdots$ olur ve ıraksar. @fig:ps-abel bunu yakınsak durumla karşılaştırır.
:::

::: figure fig:ps-abel {fig=n1-abel-limit width=1}
$x \to 1^-$ iken iki toplam. (a) $L(x) = \ln(1 + x)$, $\ln 2$'ye yakınsar ve $1 - \frac12 + \frac13 - \cdots$ serisinin $x = 1$'in sağındaki $s_1, \dots, s_8$ kısmi toplamları aynı değere yaklaşır. (b) $1/(1 + x)$, $\frac12$'ye yakınsar ama $1 - 1 + 1 - \cdots$ serisinin kısmi toplamları 1 ile 0 arasında sıçrar ve limitleri yoktur.
:::

Alfred Tauber 1897'de, $n c_n \to 0$ ise karşıtın geçerli olduğunu ispatlamıştır [@tauber1897]; @exr:ps-tauber alıştırmasına bakın.

### $\pi$ için hızlı seriler

@ex:ps-log2-leibniz içindeki $\pi/4$ serisi yavaştır: altı doğru basamak için yaklaşık yarım milyon terim gerekir. Küçük $x$ için $A(x)$ serisinin terimleri, @fig:ps-arctan içinde görüldüğü gibi, $x^2$ çarpanıyla küçülür. Bu yüzden $\pi/4$ sayısını, Bölüm 16'da ispatlanan Machin formülüyle, $A$ fonksiyonunun küçük noktalardaki değerleriyle yazarız:
$$ \frac{\pi}{4} = 4 \arctan \frac15 - \arctan \frac{1}{239} . $$ {#eq:ps-machin}

::: figure fig:ps-arctan {fig=n1-arctan-series width=1}
$x - x^3/3 + x^5/5 - \cdots$ serisinin 1, 3, 9 ve 21. dereceden kısmi toplamları ve $A(x) = \arctan x$ toplamı. $x = \frac15$ noktasında hepsi gözle $A$ ile uyuşur. $x = 1$ noktasında $\pi/4$'e yavaş yaklaşırlar, $|x| > 1$ için ise fonksiyondan uzaklaşıp salınırlar.
:::

$\arctan(1/m) = \sum_{k \ge 0} (-1)^k / \bigl((2k + 1) m^{2k+1}\bigr)$ olduğundan, $m = 5$ için her terim bir öncekinin yaklaşık $25$'te biri, $m = 239$ için yaklaşık $57\,000$'de biridir. Bilgisayar tam sayılarla çalışır: her şeyi $S = 10^{n + g}$ ile çarpar. Burada $n$ basamak sayısı, $g$ koruyucu basamak sayısıdır. Her terimi aşağı yuvarlar.

::: algorithm alg:machin (Machin formülüyle $\pi$ basamakları)
1. girdi: basamak sayısı $n$; $g = 10$ ve $S = 10^{n + g}$ olsun
2. $m = 5$ ve $m = 239$ için:
3. | $t = \lfloor S/m \rfloor$, $a_m = 0$ ve $k = 0$ olsun
4. | $t > 0$ olduğu sürece
5. | | $a_m$'ye $(-1)^k \lfloor t/(2k + 1) \rfloor$ ekleyin
6. | | $t = \lfloor t/m^2 \rfloor$ ve $k = k + 1$ olsun
7. | $K_m = k$ olsun
8. $P = 16 a_5 - 4 a_{239}$ ve $E = 16(K_5 + 1) + 4(K_{239} + 1)$ olsun
9. $\lfloor (P - E)/10^g \rfloor = \lfloor (P + E)/10^g \rfloor$ ise bu tam sayıyı döndürün; değilse daha büyük bir $g$ ile yeniden çalıştırın
:::

::: lean alg:machin
:::

::: proposition prop:ps-machin-correct (Basamaklar doğrudur)
@alg:machin bir $D$ tam sayısı döndürürse $D = \lfloor 10^n \pi \rfloor$ olur, yani $D$, 3 basamağı ile onu izleyen, $\pi$'nin ilk $n$ ondalık basamağından oluşur.
:::

::: proof
$u \ge 0$ ve $b, c \ge 1$ tam sayıları için $\lfloor \lfloor u/b \rfloor / c \rfloor = \lfloor u/(bc) \rfloor$ olur. Bu yüzden döngüde $t = \lfloor S/m^{2k+1} \rfloor$ olur ve 5. adımda eklenen sayı $\lfloor S/((2k + 1) m^{2k+1}) \rfloor$ olur. Bu sayı, $S \arctan(1/m)$ toplamının kesin terimi olan $S/((2k + 1) m^{2k+1})$ sayısının aşağı yuvarlanmış hâlidir ve hatası $[0, 1)$ aralığındadır. Döngü $t = 0$ olduğunda durur, yani $k = K_m$ için $S/m^{2k+1} < 1$ olduğunda. Serinin terimlerinin işareti sırayla değişir ve terimler azalır, bu yüzden @eq:ser-alternating-bound ile $K_m$ indisli terimden başlayan kuyruk, $K_m$ indisli terimin kendisinden küçüktür, o da 1'den küçüktür. Bunlar birlikte $|a_m - S \arctan(1/m)| < K_m + 1$ olur. @eq:ps-machin ile $S\pi = 16 S \arctan \frac15 - 4 S \arctan \frac{1}{239}$ olur, dolayısıyla $|P - S\pi| < E$ çıkar. $10^g$'ye bölün: $10^n \pi$ sayısı, $(P - E)/10^g$ ile $(P + E)/10^g$ arasında, ikisine de eşit olmadan yer alır. Böylece $\lfloor 10^n \pi \rfloor$, 9. adımdaki birbirine eşit iki tam kısım arasında kalır.
:::

::: lean prop:ps-machin-correct
:::

Go dilindeki `ArctanInv` fonksiyonu, `math/big` tam sayılarıyla 3. adımdan 6. adıma kadar olan adımların döngüsüdür.

```go file=examples/N1/machin/machin.go region=arctan
m2 := big.NewInt(m * m)
t := new(big.Int).Quo(scale, big.NewInt(m)) // t = floor(S/m)
a = new(big.Int)
term := new(big.Int)
for k = 0; t.Sign() > 0; k++ {
    term.Quo(t, big.NewInt(2*k+1)) // floor(S/((2k+1) m^(2k+1)))
    if k%2 == 0 {
        a.Add(a, term)
    } else {
        a.Sub(a, term)
    }
    t.Quo(t, m2) // t = floor(S/m^(2k+3))
}
```

$n = 1000$ için program $K_5 = 722$ ve $K_{239} = 212$ terim kullanır. Böylece $E = 12\,420$ olur ve $|P/S - \pi| < 1.25 \times 10^{-1006}$ çıkar. 9. adım $g = 10$ ile başarılı olur. `ExamplePi` örneği terim sayılarını, sınırı, ilk 50 ve son 50 basamağı yazdırır:

```text
terms: 722 212 bound: 12420
first: 3.14159265358979323846264338327950288419716939937510
last:  18577805321712268066130019278766111959092164201989
```

Test ilk 50 basamağı, 762. ondalık basamaktan başlayan altı dokuzu ve 1100 basamaklı sonucun 1000 basamaklı sonucu sürdürdüğünü kontrol eder.

::: pitfall pit:ps-abel-converse
Abel teoremi, $\sum c_n$ serisinin yakınsaklığını varsayım olarak ister. @ex:ps-abel-converse örneğinin gösterdiği gibi, $x \to 1^-$ iken $f(x)$'in bir limitinin olması yakınsaklığı ispatlamaz.
:::

::: check chk:ps-abel
1. $\sum_{n=0}^\infty x^n$ serisi için @thm:abel teoreminin hangi varsayımı $x = 1$ noktasında sağlanmaz? $x \to 1^-$ iken toplama ne olur?
2. $\lim_{x \to 1^-} \sum_{n=0}^\infty (-1)^n x^{2n}$ değerini bulun. $\sum (-1)^n$ serisi yakınsar mı?
3. @alg:machin, $n = 100$ basamak için $\arctan \frac15$ serisinin kaç terimini kullanır? $S = 10^{110}$ ile $S/5^{2k+1} < 1$ koşulunu kullanın.
:::
