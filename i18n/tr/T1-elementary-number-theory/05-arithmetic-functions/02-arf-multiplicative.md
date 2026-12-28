---
title: Çarpımsal fonksiyonlar
source: content/T1-elementary-number-theory/05-arithmetic-functions/02-arf-multiplicative.md
source_hash: "4995befc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, $\gcd(m, n) = 1$ iken $\varphi(mn) = \varphi(m) \varphi(n)$ olduğunu ispatladı (@prop:pc-phi-multiplicative). Birçok aritmetik fonksiyon bu kuralı paylaşır ve fonksiyonların kolay hesaplanmasının nedeni de budur.

::: definition def:arf-multiplicative (Çarpımsal fonksiyon)
Bir $f$ aritmetik fonksiyonu için $f(1) = 1$ ise ve şu koşul sağlanıyorsa $f$ çarpımsaldır:
$$
f(mn) = f(m) f(n) \quad \text{eğer } \gcd(m, n) = 1 .
$$
$f(1) = 1$ ise ve her $m$ ve $n$ için $f(mn) = f(m) f(n)$ ise $f$ tam çarpımsaldır.
:::

::: lean def:arf-multiplicative
:::

Böyle bir $f$ fonksiyonuna **çarpımsal fonksiyon** (multiplicative function), ikinci durumda ise **tam çarpımsal fonksiyon** (completely multiplicative function) denir. $f(1) = 1$ koşulu yalnızca sıfır fonksiyonunu dışarıda bırakır: aralarında asal $m, n$ için $f(mn) = f(m) f(n)$ ise ve bir $n$ için $f(n) \neq 0$ ise, $f(n) = f(n \cdot 1) = f(n) f(1)$ eşitliği $f(1) = 1$ olmasını gerektirir.

$f$ çarpımsal olsun ve $n = p_1^{a_1} \cdots p_r^{a_r}$ olsun; burada $p_i$ farklı asallardır. $p_i^{a_i}$ asal kuvvetleri ikişer ikişer aralarında asaldır, bu yüzden
$$
f(n) = f(p_1^{a_1}) f(p_2^{a_2}) \cdots f(p_r^{a_r}) .
$$
Demek ki bir çarpımsal fonksiyon, asal kuvvetlerindeki değerleriyle belirlenir ve bu değerlerin her seçimi bir çarpımsal fonksiyon verir. Tam çarpımsal bir fonksiyon asallardaki değerleriyle belirlenir, çünkü o zaman $f(p^a) = f(p)^a$ olur.

Şimdiye kadarki örnekler şöyle sınıflanır.

- Tam çarpımsal: $\mathbf{1}$, $\mathrm{id}$, $n^k$ kuvvetleri, $\varepsilon$ ve $\lambda$. $\lambda$ için bu, her $m$ ve $n$ için $\Omega(mn) = \Omega(m) + \Omega(n)$ olduğu için geçerlidir.
- Çarpımsal ama tam çarpımsal değil: $\varphi$ ve $\mu$, ayrıca $\tau$ ve $\sigma_k$ fonksiyonları (aşağıdaki @prop:arf-tau-sigma-formulas gereğince). $\mu$ için: aralarında asal ve karesiz iki sayının $mn$ çarpımı karesizdir ve $\omega(mn) = \omega(m) + \omega(n)$ olur; $m$ ya da $n$ karesiz değilse $mn$ de karesiz değildir.
- Çarpımsal değil: $\omega$, $\Omega$ ve $\Lambda$; hepsi 1'de sıfır olur.

::: pitfall pit:arf-coprime-needed (Kural aralarında asal çarpanlar ister)
Çarpımsal bir fonksiyon için, $m$ ve $n$ bir asalı paylaşıyorsa $f(mn) = f(m) f(n)$ sağlanmayabilir. Örneğin $\tau(4) = 3$ iken $\tau(2) \tau(2) = 4$ olur; ayrıca $\varphi(4) = 2 \neq \varphi(2)^2$. Çarpmadan önce $n$'yi her zaman asal kuvvetlerine ayırın.
:::

## Bölenler üzerinden toplamlar

Sonraki teorem eski çarpımsal fonksiyonlardan yenilerini üretir. Bölenlerle ilgili bir olguya dayanır.

::: lemma lem:arf-divisor-split (Bir çarpımın bölenleri)
$\gcd(m, n) = 1$ olsun. $mn$'nin her pozitif $d$ böleni, $d_1 \mid m$ ve $d_2 \mid n$ olmak üzere $d = d_1 d_2$ biçiminde tek bir yolla yazılabilir. Ayrıca $\gcd(d_1, d_2) = 1$ olur.
:::

::: proof
$m$'nin asalları ile $n$'nin asalları farklıdır. @prop:pc-divisors gereğince, $mn$'nin bir $d$ böleni bu asalların kuvvetlerinin çarpımıdır ve üsleri $mn$'dekileri aşmaz. $d_1$ bu kuvvetlerden $m$'nin asallarına ait olanların, $d_2$ ise $n$'nin asallarına ait olanların çarpımı olsun. O zaman $d_1 \mid m$, $d_2 \mid n$ ve $d = d_1 d_2$ olur. Bu türden her $d = d_1 d_2$ ayrılışı asalları bu biçimde ayırmak zorundadır, dolayısıyla tektir. İki çarpanın ortak asalı yoktur.
:::

::: theorem thm:arf-multiplicative-sum (Bölenler üzerinden toplamlar çarpımsal kalır)
$f$ çarpımsal ise şu fonksiyon da çarpımsaldır:
$$
F(n) = \sum_{d \mid n} f(d) .
$$
:::

::: proof
Önce $F(1) = f(1) = 1$ olur. $\gcd(m, n) = 1$ olsun. @lem:arf-divisor-split gereğince, $d$ sayısı $mn$'nin bölenleri üzerinde dolaşırken $(d_1, d_2)$ ikilisi, $m$'nin bir böleni ile $n$'nin bir bölenini içeren bütün ikililer üzerinde, her ikiliyi bir kez olmak üzere dolaşır. $d_1$ ve $d_2$ aralarında asal olduğundan $f(d) = f(d_1) f(d_2)$ olur. Böylece
$$
F(mn) = \sum_{d_1 \mid m} \sum_{d_2 \mid n} f(d_1) f(d_2) = \Big( \sum_{d_1 \mid m} f(d_1) \Big) \Big( \sum_{d_2 \mid n} f(d_2) \Big) = F(m) F(n) .
$$
:::

::: lean thm:arf-multiplicative-sum
:::

$f = \mathbf{1}$ alındığında teorem $\tau$'nun çarpımsal olduğunu, $f(n) = n^k$ alındığında $\sigma_k$ için aynısını gösterir. Asal kuvvetlerindeki değerleri bulmak kolaydır: $p^a$'nın bölenleri $1, p, \dots, p^a$ sayılarıdır.

::: proposition prop:arf-tau-sigma-formulas (Tau ve sigma için formüller)
$n = p_1^{a_1} \cdots p_r^{a_r}$ olsun; burada $p_i$ farklı asallardır. O zaman
$$
\tau(n) = \prod_{i=1}^{r} (a_i + 1), \qquad \sigma(n) = \prod_{i=1}^{r} \frac{p_i^{a_i + 1} - 1}{p_i - 1}, \qquad \sigma_k(n) = \prod_{i=1}^{r} \frac{p_i^{k(a_i + 1)} - 1}{p_i^k - 1} \quad (k \geq 1).
$$
:::

::: proof
@thm:arf-multiplicative-sum gereğince her fonksiyon çarpımsaldır, bu yüzden $n = p^a$ almak yeterlidir. Bölenleri $0 \leq j \leq a$ için $p^j$ sayılarıdır. Bunlardan $a + 1$ tane vardır ve $k$. kuvvetlerinin toplamı $1 + p^k + \dots + p^{ka} = (p^{k(a+1)} - 1)/(p^k - 1)$ geometrik toplamıdır.
:::

::: lean prop:arf-tau-sigma-formulas
:::

@fig:arf-divisor-lattice içindeki resim, toplamın neden çarpanlarına ayrıldığını gösterir. $72 = 2^3 \cdot 3^2$ sayısının bölenleri bir ızgara oluşturur; 3'ün her kuvveti için bir satır vardır. Her satır, 3'ün bir kuvveti ile $1, 2, 4, 8$ satırının çarpımıdır, bu yüzden satırların toplamları $15$, $45$ ve $135$ olur ve $\sigma(72) = 15 \cdot (1 + 3 + 9) = 195$ bulunur.

::: figure fig:arf-divisor-lattice {fig=t1-arf-divisor-lattice width=0.7}
$72 = 2^3 \cdot 3^2$ sayısının 12 böleni. $2^i 3^j$ böleni $i$. sütunda ve $j$. satırdadır. Sağa bir adım 2 ile, yukarı bir adım 3 ile çarpar. Satır toplamları $15$, $3 \cdot 15$ ve $9 \cdot 15$'tir, bu yüzden $\sigma(72) = 15 \cdot 13 = 195$ ve $\tau(72) = 4 \cdot 3 = 12$ olur.
:::

Aynı akıl yürütme, F1'deki $\varphi$ formülünü ve daha fazlasını verir. @thm:arf-multiplicative-sum teoremini $\varphi$'nin kendisine uygulayın: $n \mapsto \sum_{d \mid n} \varphi(d)$ fonksiyonu çarpımsaldır ve $p^a$'daki değeri $1 + (p - 1) + (p^2 - p) + \dots + (p^a - p^{a-1}) = p^a$ olur. Bu, @thm:ord-sum-phi için ikinci bir ispattır.

## Bir tablo hesaplamak

Yukarıdaki kurallar, çarpanlara ayırmadan $N$'ye kadar $\varphi$, $\mu$, $\tau$ ve $\sigma$ tablosunu çıkarmanın bir yolunu gösterir. Doğrusal kalbur, $m \leq N$ olan her $m$'nin en küçük asal çarpanı $\ell(m)$'yi bulur. Her bileşik $m$ sayısını tek bir kez, $p = \ell(m)$ olmak üzere $m = ip$ biçiminde yazar. $p$, $i$'yi bölmediğinde $i$ ve $p$ aralarında asaldır ve değerler çarpılır. $p$, $i$'yi böldüğünde yalnızca $p$'nin kuvveti büyür ve kalbur bu kuvveti her $m$ için saklar.

::: algorithm alg:arf-sieve (Aritmetik fonksiyonlar için doğrusal kalbur)
1. girdi: $N$; $2 \leq m \leq N$ için $\ell(m) = 0$ olsun, asal listesi boş olsun ve 1'deki değerler 1 olsun
2. $i = 2, 3, \dots, N$ için
3. | $\ell(i) = 0$ ise $i$ asaldır: $\ell(i) = i$ olsun, $i$'yi listeye ekleyin ve $i$'deki değerleri atayın
4. | listede $p \leq \ell(i)$ ve $ip \leq N$ olan her $p$ asalı için
5. | | $\ell(ip) = p$ olsun
6. | | $p = \ell(i)$ ise $ip$'deki değerleri, $p$'nin üssü bir fazla olmak üzere $i$'deki değerlerden hesaplayın
7. | | değilse $i$'deki her değeri $p$'deki değerle çarpın
:::

Adım 6'da $p \nmid r$ olmak üzere $i = p^a r$ yazın. O zaman $\varphi(ip) = p \varphi(i)$, $\mu(ip) = 0$, $\tau(ip) = \tau(i) (a + 2)/(a + 1)$ ve $\sigma(ip) = p \sigma(i) + \sigma(r)$ olur. Son kural, $\sigma(p^{a+1}) = p \sigma(p^a) + 1$ olduğu için geçerlidir. $m \leq N$ olan her $m$ bir kez ele alınır, bu yüzden kalbur yaklaşık $N$ adım sürer. `arith` paketi bunu gerçekler; testleri tabloyu 2000'e kadar doğrudan sayımlarla karşılaştırır.

```go file=examples/T1/arith/sieve.go region=sieve
    for i := 2; i <= n; i++ {
        if t.LP[i] == 0 { // i is prime
            t.LP[i], primes = i, append(primes, i)
            t.Phi[i], t.Mu[i], t.Tau[i], t.Sigma[i] = int64(i-1), -1, 2, int64(i+1)
            exp[i], pw[i] = 1, int64(i)
        }
        for _, p := range primes {
            m := i * p
            if p > t.LP[i] || m > n {
                break
            }
            t.LP[m] = p
            if p == t.LP[i] { // p already divides i
                exp[m], pw[m] = exp[i]+1, pw[i]*int64(p)
                t.Phi[m] = t.Phi[i] * int64(p)
                t.Mu[m] = 0
                t.Tau[m] = t.Tau[i] / int64(exp[i]+1) * int64(exp[i]+2)
                t.Sigma[m] = t.Sigma[i]*int64(p) + t.Sigma[i/int(pw[i])]
            } else { // gcd(i, p) = 1: multiply the values
                exp[m], pw[m] = 1, int64(p)
                t.Phi[m] = t.Phi[i] * int64(p-1)
                t.Mu[m] = -t.Mu[i]
                t.Tau[m] = t.Tau[i] * 2
                t.Sigma[m] = t.Sigma[i] * int64(p+1)
            }
        }
    }
```

::: check chk:arf-multiplicative
1. @prop:arf-tau-sigma-formulas ile $\tau(1000)$, $\sigma(1000)$ ve $\sigma_2(12)$ değerlerini hesaplayın.
2. $f(n) = 2^{\omega(n)}$ çarpımsal mıdır? Tam çarpımsal mıdır?
3. $\sum_{d \mid n} \mu(d)^2 = 2^{\omega(n)}$ olduğunu gösterin.
:::
