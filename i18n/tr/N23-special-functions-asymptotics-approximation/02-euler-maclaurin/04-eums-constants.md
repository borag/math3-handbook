---
title: Sabitler ve zeta fonksiyonu
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/04-eums-constants.md
source_hash: "18404236"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonlu bir toplamdan sonsuza

@eq:eums-even-form içindeki düzeltmeler $f$'nin iki uçtaki türevlerini kullanır. Büyük bir $b$'de bunlar çoğu zaman küçüktür. $a$'da büyük olabilirler ve o zaman $a$'dan $b$'ye formül işe yaramaz. Çare, formülü yalnızca $n$'den sonsuza kadar kullanmak ve $n$'den önceki terimleri teker teker toplamaktır. $n$'ye bağlı olmayan her şey tek bir sabittir.

::: proposition prop:eums-constant (Bir toplamın sabiti) {lean="none: Mathlib has no Euler-Maclaurin formula with a remainder of order m"}
$a$ bir tam sayı olsun.

1. $m \ge 1$ olsun ve $f \colon [a, \infty) \to \mathbb{C}$'nin $\int_a^\infty |f^{(2m)}(x)| \, dx < \infty$ olmak üzere $2m$ sürekli türevi olsun. O zaman öyle bir $C$ sayısı vardır ki bütün $n \ge a$ tam sayıları için
$$ \sum_{k=a}^{n} f(k) = C + \int_a^n f(x) \, dx + \frac{f(n)}{2} + \sum_{j=1}^{m} \frac{B_{2j}}{(2j)!} f^{(2j-1)}(n) + \frac{1}{(2m)!} \int_n^\infty \tilde B_{2m}(x) f^{(2m)}(x) \, dx . $$ {#eq:eums-constant}
2. $m \ge 0$ olsun ve $f \colon [a, \infty) \to \mathbb{R}$'nin $2m + 4$ sürekli türevi olsun. $[a, \infty)$ üzerinde $f^{(2m+2)}$ ve $f^{(2m+4)}$'ün ikisi de $\ge 0$ veya ikisi de $\le 0$ olsun ve $x \to \infty$ iken $f^{(2m+1)}(x) \to 0$ olsun. O zaman öyle bir $C$ sayısı vardır ki her $n \ge a$ tam sayısı için, şunu sağlayan bir $\theta \in [0, 1]$ bulunur:
$$ C = \sum_{k=a}^{n} f(k) - \int_a^n f(x) \, dx - \frac{f(n)}{2} - \sum_{j=1}^{m} \frac{B_{2j}}{(2j)!} f^{(2j-1)}(n) - \theta \, \frac{B_{2m+2}}{(2m + 2)!} f^{(2m+1)}(n) . $$ {#eq:eums-constant-error}
:::

::: proof
*Madde 1.* $n = a$ için eşitlik, aşağıdaki $C$'nin tanımıdır. $n > a$ için @eq:eums-even-form eşitliğini $b = n$ ile alın ve $\tilde B_{2m} f^{(2m)}$'nin $[a, n]$ üzerindeki integralini, $[a, \infty)$ üzerindeki integral eksi $[n, \infty)$ üzerindeki integral olarak yazın. $\tilde B_{2m}$ sınırlı olduğundan ikisi de vardır. Bu, şu $C$ ile @eq:eums-constant eşitliğidir:
$$ C = \frac{f(a)}{2} - \sum_{j=1}^{m} \frac{B_{2j}}{(2j)!} f^{(2j-1)}(a) - \frac{1}{(2m)!} \int_a^\infty \tilde B_{2m}(x) f^{(2m)}(x) \, dx . $$

*Madde 2.* $C(n)$, son terimi olmadan @eq:eums-constant-error eşitliğinin sağ tarafı olsun. $b > n$ tam sayıları için $C(b) - C(n)$ farkı, @eq:eums-error içindeki $E_m$ hatasının $[n, b]$ üzerindeki değeridir. @thm:eums-sign-of-error gereğince bu, 0 ile şunun arasındadır:
$$ \frac{B_{2m+2}}{(2m + 2)!} \Big( f^{(2m+1)}(b) - f^{(2m+1)}(n) \Big) . $$ {#eq:eums-cauchy}
$n$ ve $b$ sonsuza giderken bu 0'a yakınsar, dolayısıyla $C(b)$ sayıları bir Cauchy dizisi oluşturur. $C$ onun limiti olsun. Sabit $n$ ve $b \to \infty$ için $C - C(n)$ sayısı 0 ile $-\frac{B_{2m+2}}{(2m+2)!} f^{(2m+1)}(n)$ arasındadır.
:::

$m$ ve $m + 1$'in ikisi de 1. maddenin hipotezini sağlıyorsa aynı sabiti verirler. Gerçekten de o zaman $f^{(2m-1)}$ ve $f^{(2m+1)}$'in türevleri integrallenebilir olduğundan sonsuzda limitleri vardır, dolayısıyla $f^{(2m+1)}$'in limiti 0'dır. İki @eq:eums-constant eşitliğinin farkı, 0'a yakınsayan terimlerdir.

::: example ex:eums-gamma (On terimden Euler sabiti)
$f(x) = 1/x$ ve $a = 1$ olsun. Tek sayı olan $2j - 1$ mertebesindeki türev $-(2j - 1)! \, x^{-2j}$'dir ve çift mertebeli bütün türevler pozitiftir. $C$ sabiti, $H_n = 1 + \frac12 + \dots + \frac1n$ ile $H_n - \ln n$'nin limitidir, dolayısıyla [[euler-constant|Euler sabiti]] $\gamma$'dır. Her $m \ge 0$ ve $n \ge 1$ için 2. madde şunu verir:
$$ \gamma = H_n - \ln n - \frac{1}{2n} + \sum_{j=1}^{m} \frac{B_{2j}}{2j \, n^{2j}} + \theta \, \frac{B_{2m+2}}{(2m + 2) \, n^{2m+2}} , \qquad 0 \le \theta \le 1 . $$ {#eq:eums-gamma}
$n = 10$ alırız; burada $H_{10} = \frac{7381}{2520} = 2.928968253968$ ve $\ln 10 = 2.302585092994$'tür.

| Düzeltme | Yaklaşık değer | Hata |
| --- | --- | --- |
| $m = 0$ | $0.576383160974$ | $8.3 \cdot 10^{-4}$ |
| $+ 1/(12 \cdot 10^2)$ | $0.577216494308$ | $-8.3 \cdot 10^{-7}$ |
| $- 1/(120 \cdot 10^4)$ | $0.577215660974$ | $3.9 \cdot 10^{-9}$ |
| $+ 1/(252 \cdot 10^6)$ | $0.577215664942$ | $-4.1 \cdot 10^{-11}$ |
| $- 1/(240 \cdot 10^8)$ | $0.577215664901$ | $7.4 \cdot 10^{-13}$ |

Üç düzeltmeden sonra sonraki terim $-4.2 \cdot 10^{-11}$'dir, dolayısıyla $\gamma$ sayısı $0.577215664900$ ile $0.577215664943$ arasındadır. Bu, on ondalık basamak verir. Dört düzeltmeden sonra sonraki terim $7.6 \cdot 10^{-13}$'tür ve hata $10^{-12}$'nin altındadır. On iki ondalık basamağa kadar değer $\gamma = 0.577215664902$'dir.
:::

$\sum f(k)$ yakınsarsa aynı formülü toplamın kendisi için kullanabiliriz. Madde 1'in geçerli olduğunu, $\int_a^\infty f \, dx$'in yakınsadığını ve $f$ ile $2m - 1$ mertebesine kadar, mertebesi tek sayı olan türevlerinin 0'a yakınsadığını varsayın. @eq:eums-constant içinde $n \to \infty$ için $\sum_{k \ge a} f(k) = C + \int_a^\infty f \, dx$ elde ederiz ve bu yüzden
$$ \sum_{k=a}^{\infty} f(k) = \sum_{k=a}^{n} f(k) + \int_n^\infty f(x) \, dx - \frac{f(n)}{2} - \sum_{j=1}^{m} \frac{B_{2j}}{(2j)!} f^{(2j-1)}(n) - \frac{1}{(2m)!} \int_n^\infty \tilde B_{2m} f^{(2m)} \, dx . $$ {#eq:eums-tail}
$f(x) = 1/x^2$ için bu, @ex:eums-basel hesabıdır, şimdi ispatıyla birlikte. Madde 2 gereğince hata 0 ile sonraki düzeltme arasındadır.

## Zeta fonksiyonu

$f(x) = x^{-s}$ için formül bir toplamı hesaplamaktan fazlasını yapar. Sol tarafın yalnızca $\operatorname{Re} s > 1$ için bir anlamı vardır. Sağ tarafın daha büyük bir yarı düzlemde bir anlamı vardır ve bu yarı düzlem düzeltmelerin sayısıyla büyür. $s$ ile başlayan $n$ çarpanın çarpımı için $(s)_n = s (s + 1) \cdots (s + n - 1)$ yazarız ve $(s)_0 = 1$'dir.

::: theorem thm:eums-zeta (Zeta fonksiyonu için Euler-Maclaurin formülü) {lean="none: Mathlib has no Euler-Maclaurin formula with a remainder of order m"}
$N \ge 1$ ve $m \ge 1$ tam sayılar, $s \in \mathbb{C}$, $\operatorname{Re} s > 1 - 2m$ ve $s \ne 1$ olsun. O zaman
$$ \zeta(s) = \sum_{n=1}^{N-1} \frac{1}{n^s} + \frac{N^{-s}}{2} + \frac{N^{1-s}}{s - 1} + \sum_{j=1}^{m} \frac{B_{2j}}{(2j)!} (s)_{2j-1} N^{-s-2j+1} - \frac{(s)_{2m}}{(2m)!} \int_N^\infty \tilde B_{2m}(x) \, x^{-s-2m} \, dx , $$ {#eq:eums-zeta}
ve integral mutlak yakınsar.
:::

::: proof
Önce formülü $\operatorname{Re} s > 1$ için @eq:eums-tail eşitliğinden ispatlarız. Sonra sağ tarafın $\operatorname{Re} s > 1 - 2m$, $s \ne 1$ için holomorf olduğunu gösterir ve özdeşlik teoremini kullanırız.

*$\operatorname{Re} s > 1$ durumu.* $[N, \infty)$ üzerinde $f(x) = x^{-s}$ olsun. O zaman $f^{(j)}(x) = (-1)^j (s)_j x^{-s-j}$'dir. Bütün bu fonksiyonlar sonsuzda 0'a yakınsar ve $f$ ile $f^{(2m)}$ integrallenebilirdir. @eq:eums-tail içinde $a = n = N$ alır ve $1, 2^{-s}, \dots, (N - 1)^{-s}$ terimlerini ekleriz. $\int_N^\infty x^{-s} dx = \frac{N^{1-s}}{s - 1}$ ve $f^{(2j-1)}(N) = -(s)_{2j-1} N^{-s-2j+1}$ olduğundan bu, @eq:eums-zeta eşitliğini verir.

*İntegral holomorftur.* $k \ge N$ için $I_k(s)$, $\tilde B_{2m}(x) x^{-s-2m}$'nin $[k, k + 1]$ üzerindeki integrali olsun. İntegrand $(x, s)$'ye göre sürekli ve $s$'ye göre holomorftur, dolayısıyla $I_k$ bir tam fonksiyondur (@prop:cif-integral-holomorphic). $\varepsilon > 0$ olsun. $\operatorname{Re} s \ge 1 - 2m + \varepsilon$ için
$$ |I_k(s)| \le \int_k^{k+1} |\tilde B_{2m}(x)| \, x^{-\operatorname{Re} s - 2m} \, dx \le |B_{2m}| \, k^{-1-\varepsilon} $$
İkinci eşitsizlik @eq:eums-bernoulli-size bağıntısından çıkar. Bu sınırların toplamı yakınsar. Demek ki $[N, \infty)$ üzerindeki integral mutlak yakınsar ve $\sum_k I_k$ bu yarı düzlem üzerinde ona düzgün yakınsar (@prop:nsp-m-test). $\varepsilon$ keyfî olduğundan, @thm:cif-weierstrass gereğince toplam $\operatorname{Re} s > 1 - 2m$ için holomorftur.

*Bitiş.* $U = \{ s : \operatorname{Re} s > 1 - 2m , \, s \ne 1 \}$ kümesi bir bölgedir. @eq:eums-zeta eşitliğinin iki tarafı da $U$ üzerinde holomorftur: sol taraf @thm:gz-functional-equation gereğince, sağ taraf ise $\frac{N^{1-s}}{s-1}$'in tek kutbu 1'de olduğu için. İki taraf $\operatorname{Re} s > 1$ için eşittir, dolayısıyla @thm:cif-identity gereğince $U$ üzerinde eşittir.
:::

İspat devamın ikinci bir kuruluşunu da verir. $\zeta$'yı yalnızca $\operatorname{Re} s > 1$ için bilirsek @eq:eums-zeta eşitliğinin sağ tarafı $U$ üzerinde holomorf bir fonksiyon tanımlar ve bunu her $m$ için yapar. Demek ki $\zeta$, 1'de basit bir kutupla $\mathbb{C} \setminus \{1\}$'e genişler ve hiçbir teta fonksiyonu gerekmez.

Negatif bir tam sayıda kalan 0'dır, çünkü $(s)_{2m}$ çarpımı 0 çarpanını içerir. O zaman formül kesin bir değer verir. $n \ge 2$, $s = 1 - n$ ve $N = 1$ olsun ve $2m > n$ olan bir $m$ seçin. $2j \le n$ için
$$ (1 - n)_{2j-1} = - (n - 1)(n - 2) \cdots (n - 2j + 1) = - \frac{(n - 1)!}{(n - 2j)!} , $$
ve $2j > n$ için bu çarpım 0'dır. Demek ki
$$ \zeta(1 - n) = \frac12 - \frac1n - \sum_{2 \le 2j \le n} \frac{B_{2j}}{(2j)!} \cdot \frac{(n - 1)!}{(n - 2j)!} = - \frac1n \sum_{k=0}^{n} \binom nk B_k , $$
ve bu yüzden
$$ \zeta(1 - n) = - \frac{B_n(1)}{n} = - \frac{B_n}{n} , \qquad n \ge 2 . $$ {#eq:eums-zeta-values}
Tek sayı olan $k \ge 3$ için $B_k = 0$ olduğunu, sonra @eq:eums-bernoulli-expansion eşitliğini ve @prop:eums-bernoulli-rules önermesinin 5. maddesini kullandık. $n = 1$ için aynı hesap $\zeta(0) = \frac12 - 1 = -\frac12$ verir ve bu, $-B_1(1)$'dir. Bunlar @prop:gz-zeta-bernoulli önermesindeki değerlerdir. N5 onları fonksiyonel denklemden buldu. Örneğin $\zeta(-1) = -\frac1{12}$, $\zeta(-2) = 0$ ve $\zeta(-3) = \frac1{120}$'dir.

::: example ex:eums-zeta-three (3'te zeta)
$s = 3$, $N = 10$ ve $m = 2$ alın. İlk dokuz terimin toplamı $1.196531985674$'tür. Öteki parçalar şunlardır:
$$ \frac{1}{2 \cdot 10^3} + \frac{1}{2 \cdot 10^2} + \frac{B_2}{2!} \cdot \frac{3}{10^4} + \frac{B_4}{4!} \cdot \frac{3 \cdot 4 \cdot 5}{10^6} = 0.0005 + 0.005 + \frac{1}{40000} - \frac{1}{12 \cdot 10^6} . $$
Sonuç $1.202056902341$'dir. Sonraki terim $\frac{B_6}{6!} \cdot \frac{3 \cdot 4 \cdot 5 \cdot 6 \cdot 7}{10^8} = 8.3 \cdot 10^{-10}$'dur. @prop:eums-constant gereğince hata 0 ile bu sayı arasındadır. $\zeta(3) = 1.202056903160$ olduğundan hata $8.2 \cdot 10^{-10}$'dur.
:::

Iraksak bir toplamın sabiti, zeta fonksiyonunun $\operatorname{Re} s > 1$ dışındaki bir değeri olabilir. $\operatorname{Re} s > -1$ ve $s \ne 1$ olsun. @eq:eums-zeta eşitliğini $m = 1$ ve $N = n$ ile kullanır ve iki tarafa $\frac12 n^{-s}$ ekleriz:
$$ \sum_{k=1}^{n} \frac{1}{k^s} = \frac{n^{1-s}}{1 - s} + \zeta(s) + \frac{n^{-s}}{2} + O \big( n^{-\operatorname{Re} s - 1} \big) , \qquad n \to \infty , $$ {#eq:eums-zeta-constant}
burada $O$'nun sabiti $s$'ye bağlıdır. Son parça 0'a yakınsar. $s = -1$ için yakınsamaz. Orada $B_2$'li terim bütün $n$'ler için $\frac{1}{12}$'dir ve $1 + 2 + \dots + n = \frac{n^2}{2} + \frac n2$ içindeki $\zeta(-1) = -\frac1{12}$'yi götürür.

::: check chk:eums-constants
1. $n = 1$ ve $m = 1$'de hata için @eq:eums-gamma eşitliğinin verdiği sınırı yazın. Yaklaşık değer kaçtır?
2. $N = 1$ ve $m = 1$ ile @eq:eums-zeta eşitliğini kullanarak $\zeta(0)$ ve $\zeta(-\frac12)$'yi bir kalan farkıyla bulun. $s = 0$ için kalanın hangi parçası 0'dır?
3. @thm:eums-zeta içinde $s = 1$ neden dışarıda bırakılmalıdır ve $\zeta$'nın oradaki rezidüsü nedir?
:::
