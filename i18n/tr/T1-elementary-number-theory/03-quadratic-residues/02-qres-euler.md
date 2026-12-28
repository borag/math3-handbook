---
title: Legendre sembolü ve Euler ölçütü
source: content/T1-elementary-number-theory/03-quadratic-residues/02-qres-euler.md
source_hash: "9a20bae4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Legendre, “$a$, $p$ modülünde bir kare midir?” sorusunun cevabını bir sayı olarak yazdı.

::: definition def:qres-legendre (Legendre sembolü)
$p$ tek sayı olan bir asal ve $a$ bir tam sayı olsun. $a$'nın $p$ modülündeki **Legendre sembolü** (Legendre symbol) şudur:
$$
\left(\frac{a}{p}\right) = \begin{cases} 1 & \text{eğer } a \text{ şu modülde karesel kalan ise: } p, \\ -1 & \text{eğer } a \text{ şu modülde karesel kalan olmayan ise: } p, \\ 0 & \text{eğer } p \mid a. \end{cases}
$$
:::

::: lean def:qres-legendre
:::

Sembol bir kesir değildir ve “$a$'nın $p$'ye göre Legendre sembolü” diye okunur. Yalnızca $a \bmod p$ değerine bağlıdır. @prop:qres-half gereğince, bu sembolle $x^2 \equiv a \pmod p$ denkliğinin $p$ modülünde tam olarak $1 + \left(\frac{a}{p}\right)$ çözümü vardır: kalan için iki, kalan olmayan için hiç, $p \mid a$ olduğunda ise bir çözüm, $x \equiv 0$.

Bir sembolü tanımdan hesaplamak için bir karekök aramamız gerekir. Euler tek bir kuvvetle yapılan bir test buldu; bu teste bugün **Euler ölçütü** (Euler's criterion) denir.

::: theorem thm:qres-euler-criterion (Euler ölçütü)
$p$ tek sayı olan bir asal ve $a$ bir tam sayı olsun. Bu durumda
$$
\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod p.
$$
:::

::: proof
$p \mid a$ ise iki taraf da $\equiv 0$ olur. $p \nmid a$ ve $b = a^{(p-1)/2}$ olsun. Fermat'nın küçük teoremi gereğince $b^2 = a^{p-1} \equiv 1$ olur, dolayısıyla @prop:qres-half gereğince $b \equiv 1$ ya da $b \equiv -1$ olur. $a \equiv x^2$ bir kalan ise $b \equiv x^{p-1} \equiv 1$ olur. Yani $(p - 1)/2$ kalanın her biri $x^{(p-1)/2} - 1$ polinomunun bir köküdür. @thm:zn-lagrange gereğince bu polinomun $p$ modülünde en çok $(p - 1)/2$ kökü vardır, bu yüzden hiçbir kalan olmayan bir kök değildir. Demek ki kalan olmayan bir $a$ için $b \not\equiv 1$, yani $b \equiv -1$ olur.
:::

::: lean thm:qres-euler-criterion
:::

İspatta ilkel kök kullanılmadı. Bir $g$ ilkel kökü ile de ölçüt açıktır: $g^{(p-1)/2}$'nin karesi 1'dir ve kendisi 1 değildir, bu yüzden $g^{(p-1)/2} \equiv -1$ olur; dolayısıyla $(g^k)^{(p-1)/2} \equiv (-1)^k$ olur. Bu değer, @prop:qres-even-index önermesinin söylediği gibi, $k$ çift sayıysa $1$, tek sayıysa $-1$'dir. @fig:qres-euler içindeki resim ölçütü 11 modülünde gösterir.

::: figure fig:qres-euler {fig=t1-qres-euler width=0.7}
11 modülünde Euler ölçütü. Her $a$ için çubuk $a^5 \bmod 11$ değerini gösterir; bu değer $1$ ya da $10 \equiv -1$'dir. Çubuklar 1, 3, 4, 5 ve 9'da, yani 11 modülündeki karelerde yukarı çıkar.
:::

::: example ex:qres-euler-19 (5, 19 modülünde bir kare midir?)
$5^9 \bmod 19$ değerini ardışık kare almayla hesaplarız: $5^2 = 25 \equiv 6$, $5^4 \equiv 36 \equiv 17$ ve $5^8 \equiv 289 \equiv 4$. Böylece $5^9 = 5^8 \cdot 5 \equiv 20 \equiv 1$ ve $\left(\frac{5}{19}\right) = 1$ olur. Gerçekten de $9^2 = 81 = 4 \cdot 19 + 5$. Euler ölçütü bir kökün var olduğunu söyler ama kökü vermez; kök @sec:qres-roots kısmında bulunur.
:::

@prop:qres-even-index önermesindeki kurallar tek bir formül olur.

::: proposition prop:qres-multiplicative (Legendre sembolü çarpımsaldır)
$p$ tek sayı olan bir asal, $a$ ve $b$ tam sayılar olsun. Bu durumda
$$
\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right) \left(\frac{b}{p}\right),
$$
ve $a \equiv b \pmod p$ ise $\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$ olur. Ayrıca $\sum_{a=0}^{p-1} \left(\frac{a}{p}\right) = 0$.
:::

::: proof
Euler ölçütü gereğince formülün iki tarafı da $p$ modülünde $\equiv (ab)^{(p-1)/2} = a^{(p-1)/2} b^{(p-1)/2}$ olur. İkisi de $0, 1, -1$ değerlerinden biridir ve bunlardan $p \geq 3$ modülünde denk olan iki değer eşittir. İkinci iddia, sembolün $a$'nın sınıfına bağlı olmasından çıkar. @prop:qres-half gereğince toplamda $(p - 1)/2$ terim 1'e, $(p - 1)/2$ terim de $-1$'e eşittir.
:::

::: lean prop:qres-multiplicative
:::

Yani bir çarpımın sembolü sembollerin çarpımıdır ve $\left(\frac{q}{p}\right)$ değerini $q = -1$ ve $q$ asalları için bilmek yeter. Örneğin $p \nmid b$ için $\left(\frac{b^2}{p}\right) = 1$ olduğundan $\left(\frac{12}{13}\right) = \left(\frac{4}{13}\right) \left(\frac{3}{13}\right) = \left(\frac{3}{13}\right)$ olur. $3^6 = 729 = 56 \cdot 13 + 1$ olduğundan da $\left(\frac{3}{13}\right) = 1$ olur. Bölüm 4, $q$ asalları için $\left(\frac{q}{p}\right)$ değerini karesel karşılıklılık yasasıyla hesaplar. [[unit-mod-n|Tersinir elemanlar]] diliyle önerme şunu söyler: $a \mapsto \left(\frac{a}{p}\right)$ dönüşümü $p$ modülündeki tersinir elemanları $\{1, -1\}$ kümesinin üzerine gönderir ve çarpımları korur.

## Bir algoritma

Euler ölçütü, tablo ve arama gerektirmeyen bir algoritma verir.

::: algorithm alg:qres-legendre (Euler ölçütüyle Legendre sembolü)
1. girdi: tek sayı olan bir $p$ asalı ve bir $a$ tam sayısı
2. $r = a^{(p-1)/2} \bmod p$ değerini ardışık kare almayla hesaplayın
3. $r = 0$ ise 0 döndürün; $r = 1$ ise 1 döndürün; aksi hâlde $r = p - 1$'dir, $-1$ döndürün
:::

Maliyeti bir kuvvettir: $p$ modülünde yaklaşık $2 \log_2 p$ çarpma (@prop:zn-power-cost). `qres` paketi bunu `modarith` paketinin `PowMod` fonksiyonuyla uygular.

```go file=examples/T1/qres/qres.go region=legendre
    r := modarith.PowMod(a%p, (p-1)/2, p) // Euler's criterion
    switch r {
    case 0:
        return 0
    case 1:
        return 1
    }
    return -1 // r = p - 1
```

Testler `Legendre` fonksiyonunu, her $a$ ve $p < 2000$ koşulunu sağlayan her asal için Go kütüphanesinin `big.Jacobi` fonksiyonuyla karşılaştırır ve tersinir elemanların yarısının kalan olduğunu kontrol eder. Bölüm 4, kuvvet gerektirmeyen ve Öklid algoritması gibi işleyen daha hızlı bir yöntem verir.

::: check chk:qres-euler
1. Euler ölçütüyle $\left(\frac{2}{7}\right)$, $\left(\frac{3}{7}\right)$ ve $\left(\frac{6}{7}\right)$ değerlerini hesaplayın ve çarpım kuralını kontrol edin.
2. $\left(\frac{2}{13}\right) = -1$ ve $\left(\frac{5}{13}\right) = -1$ değerlerinden $\left(\frac{10}{13}\right)$ değerini hesaplayın.
3. $\left(\frac{50}{13}\right)$ ve $\left(\frac{-36}{17}\right)$ değerlerini olabildiğince az işlemle hesaplayın.
:::
