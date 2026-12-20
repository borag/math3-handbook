---
title: Kalanlarla hesap yapmak
source: content/A4-rings/07-chinese-remainder-rings/05-rcrt-computing.md
source_hash: "8f384f14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar, bir makine sözcüğü büyüklüğündeki sayıları tek adımda toplar ve çarpar. Daha büyük tam sayılar için çok adım gerekir. Teorem, bu sayılarla hesap yapmanın başka bir yolunu verir. Her biri bir sözcük büyüklüğünde $p_1, \dots, p_k$ asal sayılarını seçin ve $M = p_1 \cdots p_k$ olsun. @cor:rcrt-f1 gereğince
$$ \mathbb{Z}/M \cong \mathbb{Z}/p_1 \times \dots \times \mathbb{Z}/p_k . $$
$\mathbb{Z}/M$ içindeki bir toplam ya da çarpım, her asal için bir tane olmak üzere tek sözcüklük $k$ toplama ya da çarpıma dönüşür. Bunlar birbirine bağlı değildir, bu yüzden paralel çalışabilir. Sonunda @alg:rcrt-integers sonucu $M$ modülünde geri kurar.

## Dört asal üzerinden bir çarpım

Yöntem sonucu $M$ modülünde verir. Gerçek sonuç $c$ için $0 \leq c < M$ olduğunu biliyorsak, $M$ modülündeki kalan $c$'nin kendisidir. Negatif olmayan iki tam sayının $ab$ çarpımı için, $M > ab$ olduğunda bu doğrudur.

::: example ex:rcrt-four-primes (Dört asal üzerinden bir çarpım)
$a = 1234$ ve $b = 5678$ alın, asallar da $97$, $101$, $103$ ve $107$ olsun. Çarpımları $M = 107\,972\,737$ olur ve bu sayı $ab$'den büyüktür. Kalanlar şunlardır:
$$ \begin{aligned} a \bmod 97 &= 70, & b \bmod 97 &= 52, & 70 \cdot 52 &\equiv 51 \pmod{97}, \\ a \bmod 101 &= 22, & b \bmod 101 &= 22, & 22 \cdot 22 &\equiv 80 \pmod{101}, \\ a \bmod 103 &= 101, & b \bmod 103 &= 13, & 101 \cdot 13 &\equiv 77 \pmod{103}, \\ a \bmod 107 &= 57, & b \bmod 107 &= 7, & 57 \cdot 7 &\equiv 78 \pmod{107}. \end{aligned} $$
@alg:rcrt-integers sayıyı $51$, $80$, $77$, $78$ kalanlarından geri kurar ve $7\,006\,652$ bulur. Bu, $1234 \cdot 5678$ sayısıdır.
:::

@fig:rcrt-multimodular içindeki resim, örneğin üç aşamasını gösteriyor.

::: figure fig:rcrt-multimodular {fig=a4-rcrt-multimodular width=0.9}
$1234 \cdot 5678$ çarpımı, $97$, $101$, $103$ ve $107$ asalları üzerinden. Sayılar her asal modülünde indirgenir ve her kutu, iki kalanı kendi asalı modülünde çarpar. Dört sonuç, $7\,006\,652$ çarpımını geri kurar.
:::

`crt` paketi çarpmayı bu yolla yapar. Her asal $2^{31}$'den küçüktür, bu yüzden iki kalan ve çarpımları 64 bitlik bir tam sayıya sığar:

```go file=examples/A4/crt/crt.go region=multimodular
rs := make([]*big.Int, len(ps))
ms := make([]*big.Int, len(ps))
t := new(big.Int)
for i, p := range ps {
    ms[i] = big.NewInt(p)
    x := t.Mod(a, ms[i]).Int64()
    y := t.Mod(b, ms[i]).Int64()
    rs[i] = big.NewInt(x * y % p) // the product in Z/p
}
c, err := Solve(rs, ms)
if err != nil {
    panic(err) // the primes are distinct, so they are coprime
}
return c
```

Asallar az olursa ve $M \leq ab$ çıkarsa yöntem yine çalışır ve $ab \bmod M$ değerini verir. Paketin testleri, $1000$ basamaklı rastgele sayılar için sonucu `math/big` çarpımıyla karşılaştırır. Böyle iki sayının çarpımı en çok $2000$ basamaklıdır. $2^{31}$'e yakın bir asal yaklaşık $9.3$ basamaklıdır, bu yüzden yaklaşık $215$ asal yeter.

## Polinomlar ve negatif sayılar

Tam sayı katsayılı polinomların çarpımı da aynı biçimde yapılır. Katsayıları her asal modülünde indirgeyin, $\mathbb{F}_p[x]$ içinde çarpın ve çarpımın her katsayısını geri kurun. Katsayılar negatif olabilir. Bu yüzden $M$ modülündeki kalanı, $-M/2$ ile $M/2$ arasındaki simetrik aralıkta alırız. Mutlak değeri $M/2$'den küçük olan bir katsayı için bu, gerçek katsayıyı verir.

::: example ex:rcrt-poly-product (Polinomların çarpımı)
$f = 2x - 3$ ve $g = x + 5$ polinomlarını $5$ ve $7$ asalları üzerinden, $M = 35$ ile çarpın. $5$ modülünde $f = 2x + 2$ ve $g = x$, dolayısıyla $fg = 2x^2 + 2x$ olur. $7$ modülünde $f = 2x + 4$ ve $g = x + 5$, dolayısıyla $fg = 2x^2 + 14x + 20 = 2x^2 + 6$ olur. Her katsayıyı $35$ modülünde geri kurun:

- $x^2$: $5$ modülünde $2$, $7$ modülünde $2$, yani $2$.
- $x$: $5$ modülünde $2$, $7$ modülünde $0$, yani $7$.
- $1$: $5$ modülünde $0$, $7$ modülünde $6$, yani $20$. Bu sayı, $-17.5$ ile $17.5$ arasındaki aralıkta $-15$'tir.

Böylece $fg = 2x^2 + 7x - 15$ olur. Burada iki asal yetti ama bunu önceden bilmiyorduk. $f$ ve $g$ katsayılarının mutlak değeri en çok $5$'tir ve $fg$'nin her katsayısı en çok iki çarpımın toplamıdır. Bu yüzden mutlak değeri en çok $50$'dir ve $M > 100$ güvenlidir. Üçüncü bir asal olan $11$, $M = 385$ verir.
:::

## Maliyet

$a$ ve $b$ sayılarının her biri $n$ sözcük olsun ve $k$ yaklaşık $2n$ olsun, böylece $M > ab$ olur. Yöntemin üç aşaması vardır.

- İndirgeme: $n$ sözcüklük bir sayının tek sözcüklük bir asal modülündeki her kalanı yaklaşık $n$ sözcük işlemine mal olur. Dolayısıyla $2k$ kalan yaklaşık $2kn$ işlem tutar, bu da $n^2$'nin bir katıdır.
- Çarpma: tek sözcüklük $k$ çarpım, yani yaklaşık $k$ adım.
- Geri kurma: @alg:rcrt-integers yaklaşık $k$ sözcüklük $e_i$ sayılarını oluşturur. Doğrudan yapılırsa $k^2$'nin bir katı kadar sözcük işlemine mal olur.

Böylece bütün çarpım, okul ciltlerindeki çarpım gibi, $n^2$'nin bir katı kadar tutar. Yöntem başka iki yönden kazanç sağlar. Birincisi, $k$ çarpım paralel çalışır. İkincisi, uzun bir hesap baştan sona kalanlar üzerinde yürüyebilir ve yalnızca sonda bir kez geri kurulabilir. Bir tam sayı matrisinin determinantı ya da çok sayıda polinomun çarpımı, arada yapılan bütün iş tek sözcükler üzerinde olmak üzere, bir indirgeme ve bir geri kurma ister.

Garner yöntemi, sayıyı aynı teoremin başka bir biçimiyle geri kurar [@garner1959; @knuth1997, Kısım 4.3.2]. Sonucu şöyle yazar:
$$ x = v_1 + v_2 p_1 + v_3 p_1 p_2 + \dots + v_k p_1 \cdots p_{k-1}, \qquad 0 \leq v_i < p_i , $$
ve $v_1, v_2, \dots$ basamaklarını, son toplama kadar yalnızca tek sözcüklerle, birer birer bulur. @exr:rcrt-garner alıştırması bunu ayrıntılı olarak işler.

::: check chk:rcrt-computing
1. $123$ ile $45$'i $7$, $11$ ve $13$ asalları üzerinden çarpın. $M = 1001$ yeterince büyük mü?
2. $100$ basamaklı iki sayının çarpımı, $10^4$'e yakın asallardan geri kurulmalı. Kaç asal gerekir?
3. $-17$ ile $17$ arasında, $5$ modülünde $3$, $7$ modülünde $4$ olan tam sayıyı bulun.
:::
