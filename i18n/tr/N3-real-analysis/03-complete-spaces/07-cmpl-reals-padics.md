---
title: Gerçek sayılar ve p-adik sayılar
source: content/N3-real-analysis/03-complete-spaces/07-cmpl-reals-padics.md
source_hash: "ba00e565"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rasyonel sayılar iki türlü metrik taşır: olağan uzaklık $|x - y|$ ve her $p$ asalı için Bölüm 1'deki $p$-adik uzaklık $|x - y|_p$. Bunların her biri $\mathbb{Q}$'nun bir tamlamasını verir. Olağan uzaklık $\mathbb{R}$'yi verir, $p$-adik uzaklık ise yeni türden bir cisim verir.

## Tamlama olarak gerçek sayılar

$\mathbb{Q}$, tam uzay $\mathbb{R}$ içinde yoğun olduğu için (@thm:reals-rationals-dense), $\mathbb{R}$ doğrusu $\mathbb{Q}$'nun bir tamlamasıdır. @thm:cmpl-completion-exists gereğince bu tamlama, rasyonel sayıları sabit bırakan bir izometri farkıyla tektir. Burada N1'in bir aksiyomdan aldığı ve Dedekind kesimleriyle kurduğu (@def:reals-dedekind-cut) gerçek sayılar kullanılır.

Tamlamanın kuruluşu, $\mathbb{R}$'yi $\mathbb{Q}$'dan kurmanın ikinci bir yolunu sunar ve Cantor ile Méray bu yolu kullanmıştır. Bir güçlük vardır. Bir metrik gerçek değerler alır, bu yüzden gerçek sayılara sahip olmadan @eq:cmpl-completion-metric içindeki $\widehat{d}$ metriğini kullanamayız. Kuruluş bu güçlüğü yalnızca rasyonel sayılarla çalışarak aşar. Rasyonel sayılardan oluşan bir dizi, her rasyonel $\varepsilon > 0$ için $m, n \ge N$ iken $|x_m - x_n| < \varepsilon$ olacak bir $N$ varsa Cauchy dizisidir. Böyle iki dizi, $|x_n - y_n|$ aynı anlamda $0$'a yakınsıyorsa denktir. Bir gerçek sayı, rasyonellerden oluşan birbirine denk Cauchy dizilerinin bir sınıfıdır. İki sınıfın toplamı ve çarpımı, $x_n + y_n$ toplamlarının ve $x_n y_n$ çarpımlarının sınıflarıdır. Bir sınıf, dizileri bir $c > 0$ rasyoneli ve yeterince büyük her $n$ için $x_n > c$ koşulunu sağlıyorsa pozitiftir.

Bu işlemlerin iyi tanımlı olduğu, sınıfları sıralı bir cisim yaptığı ve sınıflardan oluşan her Cauchy dizisinin yakınsadığı kontrol edilir. Tam ve sıralı bir cisim izomorfizma farkıyla tektir (@prop:reals-unique-field), bu yüzden sınıflar ve Dedekind kesimleri aynı gerçek sayıları verir. Kesimler supremumun bulunmasını kolaylaştırır, Cauchy dizileri ise aritmetiği kolaylaştırır. Diziler ayrıca, olağan uzaklığın yerine başka bir uzaklık koyarak aynı yöntemin $\mathbb{Q}$'dan başka cisimler kurduğunu da gösterir.

## p-adik sayılar

Bir $p$ asalı seçin. Bölüm 1'e göre $p$-adik uzaklık $|x - y|_p$, $\mathbb{Q}$ üzerinde bir metriktir, hatta bir ultrametriktir.

::: definition def:cmpl-p-adic-numbers (p-adik sayılar)
$\mathbb{Q}$'nun $p$-adik uzaklığa göre tamlaması, **p-adik sayı**ların (p-adic numbers) $\mathbb{Q}_p$ uzayıdır. $\mathbb{Z}_p = \{ \xi \in \mathbb{Q}_p : |\xi|_p \le 1 \}$ kapalı birim yuvarı, **p-adik tam sayı**ların kümesidir. Burada $|\xi|_p$, $\mathbb{Q}_p$ içinde $\xi$'nin $0$'a uzaklığıdır.
:::

::: lean def:cmpl-p-adic-numbers
:::

Rasyonel sayıların toplamı ve çarpımı, gerçek sayılarda olduğu gibi $\mathbb{Q}_p$'ye genişler. $(x_n)$ ve $(y_n)$ dizilerinin sınıflarının toplamı $(x_n + y_n)$ sınıfıdır, çarpımı ise $(x_n y_n)$ sınıfıdır. Bu işlemlerle $\mathbb{Q}_p$ bir cisimdir ve orada $|\xi \eta|_p = |\xi|_p |\eta|_p$ ile $|\xi + \eta|_p \le \max(|\xi|_p, |\eta|_p)$ kuralları geçerlidir (@exr:cmpl-qp-field). Özellikle $\mathbb{Q}_p$ bir ultrametrik uzaydır. $\mathbb{Q}_p$ cismi $\mathbb{R}$'den birçok bakımdan farklıdır. Bu kısmın sonu bunlardan birini gösterir: $\mathbb{Q}_5$ içinde $-1$'in bir karekökü vardır, bu yüzden $\mathbb{Q}_5$ sıralı bir cisim değildir.

Bir $p$-adik tam sayının, gerçek sayının ondalık basamakları gibi, $p$ tabanında basamakları vardır; tek fark basamakların sola doğru ilerlemesidir. $c_k \in \{0, 1, \dots, p - 1\}$ basamakları için $s_n = c_0 + c_1 p + \dots + c_{n-1} p^{n-1}$ kısmi toplamları, $|s_{n+1} - s_n|_p = |c_n p^n|_p \le p^{-n}$ olan tam sayılardır. @prop:cmpl-geometric-steps gereğince bunlar bir Cauchy dizisi oluşturur, bu yüzden
$$ c_0 + c_1 p + c_2 p^2 + \cdots $$
serisi $\mathbb{Q}_p$ içinde yakınsar ve limiti $\mathbb{Z}_p$ içindedir. Örneğin $p - 1, p - 1, \dots$ basamakları $s_n = p^n - 1$ verir ve limit $-1$'dir; $p = 2$ için @ex:ms-2-adic-series içindeki gibi. $\mathbb{Z}_p$'nin her elemanı, tek türlü belirli basamaklara sahip böyle bir serinin toplamıdır ($p = 2$ için @exr:cmpl-completion-examples). İki $p$-adik tam sayı, sağdan başlayarak birçok basamakta uyuşuyorsa yakındır: ancak ve ancak ilk $k$ basamakları uyuşuyorsa $|\xi - \eta|_p \le p^{-k}$ olur.

## 5-adik sayılarda $-1$'in bir karekökü

Hiçbir gerçek sayının karesi $-1$ değildir. $\mathbb{Q}_5$ içinde böyle bir sayı vardır ve onu basamak basamak buluruz. İlk basamak $x^2 + 1 \equiv 0 \pmod 5$ denkliğini çözmelidir ve $2^2 + 1 = 5$ olduğundan $x = 2$ çözer. Sonraki adım, $25$ modülünde bir çözüm bulur; bu çözüm $5$ modülünde $2$ ile uyuşur ve böyle sürer. Bir çözümü $p^k$ modülünden $p^{k+1}$ modülüne yükselten bu yönteme Hensel lemması denir.

::: proposition prop:cmpl-hensel-five ($\mathbb{Q}_5$ içinde $-1$'in bir karekökü)
Her $k$ için
$$ x_k^2 + 1 \equiv 0 \pmod{5^k} \quad \text{ve} \quad x_{k+1} \equiv x_k \pmod{5^k} $$
koşullarını sağlayan $x_1 = 2$, $x_2 = 7$, $x_3 = 57$, $x_4 = 182$, $\dots$ tam sayıları vardır. Bunlar 5-adik uzaklığa göre bir Cauchy dizisi oluşturur ve limiti olan $\xi \in \mathbb{Z}_5$ için $\xi^2 = -1$ olur.
:::

::: proof
$x_k$ değerlerini tümevarımla kurarız. Bir $c$ tam sayısı için $x_k^2 + 1 = 5^k c$ olsun ve $x_k \equiv 2 \pmod 5$ olsun. $t \in \{0, 1, 2, 3, 4\}$ olmak üzere $x_{k+1} = x_k + t\, 5^k$ biçiminde bir değer arayın. Bu durumda
$$ x_{k+1}^2 + 1 = 5^k (c + 2 x_k t) + t^2 5^{2k} . $$
Son terim $5^{k+1}$ ile bölünür, bu yüzden $c + 2 x_k t \equiv 0 \pmod 5$ olmalıdır. $2 x_k \equiv 4 \equiv -1 \pmod 5$ olduğundan koşul $c - t \equiv 0$ olur ve $t$, $c$'nin $5$ modülündeki kalanıdır. Bu $x_{k+1}$ değerini verir ve $x_{k+1} \equiv x_k \equiv 2 \pmod 5$ olur. $x_1 = 2$ için $c = 1$ olduğundan $t = 1$ ve $x_2 = 7$ çıkar. Sonra $50 = 25 \cdot 2$ olduğundan $t = 2$ ve $x_3 = 57$ olur, $3250 = 125 \cdot 26$ olduğundan $t = 1$ ve $x_4 = 182$ olur.

Kuruluşa göre $|x_{k+1} - x_k|_5 \le 5^{-k}$ olur, bu yüzden @prop:cmpl-geometric-steps gereğince $(x_k)$ bir Cauchy dizisidir ve $\mathbb{Q}_5$ içinde bir $\xi$ limiti vardır. Her $x_k$ bir tam sayıdır, dolayısıyla $|x_k|_5 \le 1$ ve $|\xi|_5 \le 1$ olur. $\mathbb{Q}_5$ içindeki çarpım çarpımların sınıfıdır, bu yüzden $\xi^2 + 1$, $x_k^2 + 1$ değerlerinin limitidir. $|x_k^2 + 1|_5 \le 5^{-k} \to 0$ olduğundan bu limit $0$'dır ve $\xi^2 = -1$ olur.
:::

::: lean prop:cmpl-hensel-five
:::

$\xi$'nin 5 tabanındaki basamakları ispattaki $t$ sayılarıdır, @fig:cmpl-five-adic-digits içindeki gibi:
$$ \xi = 2 + 1 \cdot 5 + 2 \cdot 5^2 + 1 \cdot 5^3 + 3 \cdot 5^4 + 4 \cdot 5^5 + 2 \cdot 5^6 + 3 \cdot 5^7 + \cdots . $$
Öbür karekök $-\xi$'dir ve ilk basamağı $3$'tür. $\mathbb{Q}_3$ içinde $-1$'in karekökü yoktur, çünkü $x^2 + 1 \equiv 0 \pmod 3$ denkliğinin bile çözümü yoktur (@exr:cmpl-squares-qp). Böylece $\mathbb{Q}_3$, $\mathbb{Q}_5$ ve $\mathbb{R}$ cisimlerinin hepsi aynı $\mathbb{Q}$ cisminin birbirinden farklı tamlamalarıdır.

::: figure fig:cmpl-five-adic-digits {fig=n3-cmpl-five-adic-digits width=0.75}
$2$ basamağıyla başlayan, $-1$'in 5-adik karekökü. $k$. satır, $x^2 + 1$ ifadesinin $5^k$ modülündeki kökü olan $x_k$ değerini, en düşük basamak sağda olacak biçimde 5 tabanında gösterir. Her satır üstündeki satırın basamaklarını korur ve solda, gölgeli bir yeni basamak ekler.
:::

## Basamakları hesaplamak

İspat bir algoritmadır. Tek sayı olan bir $p$ asalı ve bir $a$ tam sayısı için, $p$ ilk kökü bölmüyorsa, $x^2 \equiv a$ denkliğinin $p$ modülündeki bir kökünü $p$'nin her kuvveti modülündeki köklere yükseltir.

::: algorithm alg:cmpl-hensel (Bir karekökün Hensel yükseltmesi)
1. girdi: tek sayı olan bir $p$ asalı, bir $a$ tam sayısı, $x^2 \equiv a \pmod p$ ve $p \nmid x$ olan bir $x$ tam sayısı ve bir $k \ge 1$ sayısı
2. $j = 1, 2, \dots, k - 1$ için
3. | $c = (x^2 - a)/p^j$ olsun, bu bir tam sayıdır
4. | $t$, $p$ modülünde $-c\,(2x)^{-1}$ olsun, burada $2x$'in $p$ modülündeki tersi kullanılır
5. | $x = x + t\, p^j$ olsun
6. $x$ değerini döndürün, bu $x^2 \equiv a \pmod{p^k}$ denkliğinin bir köküdür
:::

Adım 4 için $2x$'in $p$ modülünde tersi olmalıdır ve $p$ tek sayı olduğundan ve $x$'i bölmediğinden bu sağlanır. Her adım, $p$ tabanında yaklaşık $k$ basamaklı sayılar üzerinde birkaç işleme mal olur. Go paketi, köklerin kesin olması için `math/big` kütüphanesinin her boyuttaki tam sayılarını kullanır. Döngünün gövdesi şudur:

```go file=examples/N3/padic/hensel.go region=lift
// x^2 - a = p^j c; find t with x + t p^j a root modulo p^(j+1).
c.Mul(x, x).Sub(c, a).Quo(c, pj)
inv.ModInverse(t.Lsh(x, 1), P) // the inverse of 2x modulo p
t.Mul(c, inv).Neg(t).Mod(t, P) // t = -c / (2x) modulo p
x.Add(x, t.Mul(t, pj))
pj.Mul(pj, P)
```

Testler, $-1$'in her iki 5-adik karekökünün ilk yirmi basamağını hesaplar. $2$ ile başlayan kökün basamakları, en düşük basamak önce olmak üzere, $2, 1, 2, 1, 3, 4, 2, 3, 0, 3, 2, 2, 0, 4, 1, 3, 2, 4, 0, 4$'tür. Testler ayrıca $x_k$ ile, $3$ ile başlayan kökün ilk $k$ basamağından oluşan sayının toplamının $5^k$ ettiğini kontrol eder. Ayrıca $2$'nin karekökünü $7$'nin kuvvetleri modülünde, $-1$'in karekökünü $13$'ün kuvvetleri modülünde yükseltir.

::: check chk:cmpl-reals-padics
1. $x_3 = 57$ ile $x_4 = 182$ arasındaki 5-adik uzaklığı ve $57$ ile $\xi$ kökü arasındaki 5-adik uzaklığı bulun.
2. 3-adik basamakları $2, 2, 2, \dots$ olan rasyonel sayı hangisidir? Basamakları $1, 0, 1, 0, \dots$ olan hangisidir?
3. $p = 5$ ve $a = -1$ için yükseltmeye $x_1 = 3$ ile başlayın ve $x_2$ ile $x_3$ değerlerini hesaplayın.
:::
