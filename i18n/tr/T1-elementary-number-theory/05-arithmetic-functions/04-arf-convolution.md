---
title: Dirichlet evrişimi
source: content/T1-elementary-number-theory/05-arithmetic-functions/04-arf-convolution.md
source_hash: "6445058a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:arf-multiplicative kısmındaki bölenler üzerinden toplamların ortak bir biçimi vardır. Her biri, $n$'nin bir $d$ bölenini tamamlayıcı $n/d$ böleniyle eşler. Bu kısım o biçimi fonksiyonların bir çarpımına dönüştürür.

::: definition def:arf-convolution (Dirichlet evrişimi)
$f$ ve $g$ aritmetik fonksiyonlarının Dirichlet evrişimi şu aritmetik fonksiyondur:
$$
(f * g)(n) = \sum_{d \mid n} f(d) \, g(n/d) = \sum_{de = n} f(d) \, g(e) ,
$$
burada ikinci toplam, $de = n$ olan $(d, e)$ pozitif tam sayı ikilileri üzerinden alınır.
:::

::: lean def:arf-convolution
:::

Bu $f * g$ çarpımına $f$ ve $g$'nin **Dirichlet evrişimi** (Dirichlet convolution) ya da Dirichlet çarpımı denir. $de = n$ olan $(d, e)$ ikilileri, @fig:arf-convolution içindeki gibi, birinci bölgede $xy = n$ hiperbolü üzerindeki kafes noktalarıdır. Bunların sayısı $\tau(n)$'dir.

::: figure fig:arf-convolution {fig=t1-arf-convolution width=0.5}
$xy = 12$ hiperbolü üzerindeki $de = 12$ olan altı $(d, e)$ ikilisi. $(f * g)(12)$ değeri, bu noktalar üzerinden $f(d) g(e)$ terimlerini toplar.
:::

::: example ex:arf-convolution-examples (Eski fonksiyonlar çarpım olarak)
$f * \mathbf{1}(n) = \sum_{d \mid n} f(d)$ olduğundan, @sec:arf-functions içindeki fonksiyonlar birer çarpım olur:
$$
\tau = \mathbf{1} * \mathbf{1}, \qquad \sigma = \mathrm{id} * \mathbf{1}, \qquad \sigma_k = \mathrm{id}_k * \mathbf{1}, \qquad \mathrm{id} = \varphi * \mathbf{1} .
$$
Burada $\mathrm{id}_k(n) = n^k$ olup son özdeşlik @thm:ord-sum-phi teoremidir. Ayrıca her $f$ için $f * \varepsilon = f$ olur, çünkü yalnızca $(n, 1)$ ikilisinde $\varepsilon(e) \neq 0$'dır.
:::

::: proposition prop:arf-convolution-rules (Çarpımın kuralları)
$f$, $g$ ve $h$ aritmetik fonksiyonları için:

1. $f * g = g * f$;
2. $(f * g) * h = f * (g * h)$;
3. $f * \varepsilon = f$;
4. $f * (g + h) = f * g + f * h$.
:::

::: proof
@def:arf-convolution içindeki ilk toplam, $(d, e)$ ikilisinin iki çarpanına göre simetriktir; bu 1. maddeyi verir. 2. madde için iki tarafın $n$'deki değeri de şu toplama eşittir:
$$
\sum_{abc = n} f(a) \, g(b) \, h(c) ,
$$
yani çarpımı $n$ olan pozitif tam sayı üçlüleri üzerinden alınan toplama. Solda üçlüleri $d = ab$'ye göre, sağda $e = bc$'ye göre gruplayın. 3. madde @ex:arf-convolution-examples örneğinde vardır, 4. madde ise her terimdeki dağılma özelliğinden çıkar.
:::

::: lean prop:arf-convolution-rules
:::

Demek ki aritmetik fonksiyonlar $+$ ve $*$ ile, birimi $\varepsilon$ olan bir değişmeli halka oluşturur. Sıradaki soru, hangi fonksiyonların bu halkada tersinin olduğudur.

::: theorem thm:arf-convolution-group (Dirichlet tersleri)
Bir $f$ aritmetik fonksiyonunun Dirichlet tersi, yani $f * g = \varepsilon$ olan bir $g$ fonksiyonu, ancak ve ancak $f(1) \neq 0$ ise vardır. Ters tektir; $g(1) = 1/f(1)$ olur ve $n > 1$ için şöyle verilir:
$$
g(n) = -\frac{1}{f(1)} \sum_{d \mid n, \, d > 1} f(d) \, g(n/d) .
$$
:::

::: proof
$f * g = \varepsilon$ ise $f(1) g(1) = \varepsilon(1) = 1$ olur, dolayısıyla $f(1) \neq 0$'dır. Tersine, $f(1) \neq 0$ olsun. $(f * g)(n) = \varepsilon(n)$ denklemi şöyle yazılır:
$$
f(1) \, g(n) + \sum_{d \mid n, \, d > 1} f(d) \, g(n/d) = \varepsilon(n) .
$$
$n = 1$ için $g(1) = 1/f(1)$ bulunur. $n > 1$ için toplam, $g$'yi yalnızca $n/d < n$ sayılarında kullanır. Bu yüzden teoremdeki formül $g(n)$'yi $n = 2, 3, \dots$ için sırayla tanımlar ve tek seçenek odur. Demek ki $g$ vardır ve tektir.
:::

::: lean thm:arf-convolution-group
:::

Tersi $f^{-1}$ ile göstereceğiz. @prop:arf-convolution-rules ile birlikte teorem, $f(1) \neq 0$ olan fonksiyonların $*$ işlemine göre bir değişmeli grup oluşturduğunu söyler. $f(1) = 1$ olan fonksiyonlar bir alt grup oluşturur, çarpımsal fonksiyonlar da öyle.

::: proposition prop:arf-convolution-multiplicative (Çarpımsal fonksiyonların çarpımları)
$f$ ve $g$ çarpımsal ise $f * g$ ve $f^{-1}$ de çarpımsaldır.
:::

::: proof
$h = f * g$ olsun. O zaman $h(1) = 1$'dir. $\gcd(m, n) = 1$ olsun. @lem:arf-divisor-split gereğince $mn$'nin $d$ bölenleri, $d_1 \mid m$ ve $d_2 \mid n$ olmak üzere $d_1 d_2$ çarpımlarıdır ve her biri bir kez görünür. O zaman $mn/d = (m/d_1)(n/d_2)$ de aralarında asal çarpanların çarpımıdır. Bu yüzden
$$
h(mn) = \sum_{d_1 \mid m} \sum_{d_2 \mid n} f(d_1) f(d_2) \, g(m/d_1) \, g(n/d_2) = h(m) \, h(n) .
$$
Ters için, her asal kuvvetinde $k(p^a) = f^{-1}(p^a)$ olan çarpımsal fonksiyona $k$ deyin. O zaman ilk kısım gereğince $f * k$ çarpımsaldır. Bir asal kuvvetindeki değeri yalnızca aynı asalın kuvvetlerinde $f$ ve $k$'yi kullanır ve orada $k$, $f^{-1}$ ile aynıdır. Bu yüzden $f * k$, bütün asal kuvvetlerinde $\varepsilon$ ile aynıdır. İkisi de çarpımsal olduğundan $f * k = \varepsilon$ olur ve teklikten dolayı $k = f^{-1}$'dir.
:::

::: lean prop:arf-convolution-multiplicative
:::

Bu önerme, $g = \mathbf{1}$ durumu olan @thm:arf-multiplicative-sum teoremini içerir. Ayrıca özdeşlikleri hızlı kontrol etmeyi sağlar: iki çarpımsal fonksiyon, asal kuvvetlerinde aynı olur olmaz eşittir.

## Çarpımları ve tersleri hesaplamak

$f * g$ fonksiyonunu $1, \dots, N$ üzerinde tablolamak için $de \leq N$ olan $(d, e)$ ikililerinin hepsini dolaşın ve $f(d) g(e)$ değerini tablonun $de$ yerindeki elemanına ekleyin. Ters, @thm:arf-convolution-group teoreminin ispatını izler: $g(1), g(2), \dots$ değerlerini sırayla hesaplayın ve her yeni değeri ona ihtiyaç duyan toplamlara ekleyin.

::: algorithm alg:arf-convolution (Dirichlet çarpımı ve tersi)
1. girdi: $1, \dots, N$ üzerinde $f$ ve $g$; her $m$ için $h(m) = 0$ olsun
2. $d = 1, \dots, N$ ve $e = 1, \dots, \lfloor N/d \rfloor$ için
3. | $f(d) \, g(e)$ değerini $h(de)$'ye ekleyin
4. $h = f * g$ sonucunu döndürün
5. ters için: her $m$ için $s(m) = 0$ ve $g(1) = 1/f(1)$ olsun
6. $e = 1, \dots, N$ için
7. | $e > 1$ ise $g(e) = -s(e)/f(1)$ olsun
8. | $d = 2, \dots, \lfloor N/e \rfloor$ için $f(d) \, g(e)$ değerini $s(de)$'ye ekleyin
:::

Adım 7 çalıştığında $s(e)$, $e$'nin $d > 1$ olan bölenleri üzerinden $\sum f(d) g(e/d)$ toplamını zaten tutar, çünkü $e/d < e$ olan her $g(e/d)$ daha önce hesaplanmıştı. $de \leq N$ olan $(d, e)$ ikililerinin sayısı $\sum_{d \leq N} \lfloor N/d \rfloor$ olup @sec:arf-averages gereğince yaklaşık $N \log N$'dir. `arith` paketi iki kısmı da gerçekler ve testleri $10^5$'e kadar $\mu * \mathbf{1} = \varepsilon$, $\varphi * \mathbf{1} = \mathrm{id}$ ve $\mathrm{id} * \mathbf{1} = \sigma$ eşitliklerini kontrol eder.

```go file=examples/T1/arith/conv.go region=conv
    for d := 1; d <= n; d++ {
        for e := 1; d*e <= n; e++ {
            h[d*e] += f[d] * g[e]
        }
    }
```

::: check chk:arf-convolution
1. $(\mathrm{id} * \mathrm{id})(12)$ değerini hesaplayın ve $\mathrm{id} * \mathrm{id} = \mathrm{id} \cdot \tau$ olduğunu, yani noktasal çarpıma eşit olduğunu gösterin.
2. @thm:arf-convolution-group teoremindeki formülle $\mathbf{1}$ fonksiyonunun Dirichlet tersini $n = 1, \dots, 6$ için bulun.
3. $f$ çarpımsal ama $g$ çarpımsal değilse $f * g$'nin çarpımsal olmak zorunda olmadığını gösterin.
:::
