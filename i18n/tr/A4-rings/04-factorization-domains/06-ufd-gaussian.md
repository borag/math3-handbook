---
title: Gauss tam sayıları
source: content/A4-rings/04-factorization-domains/06-ufd-gaussian.md
source_hash: "c76b764b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss tam sayılarının $\mathbb{Z}[i]$ halkası bir Öklid bölgesidir (@prop:ufd-gaussian-euclidean). Bu yüzden bir PID'dir (@thm:ufd-euclidean-pid) ve bir UFD'dir (@thm:ufd-pid-ufd). İndirgenemez elemanları asaldır ve bunlar T1'deki Gauss asallarıdır. Bu kısım hepsini bulur. Cevap, $\mathbb{Z}$ içindeki asalların 4 modülündeki davranışına bağlıdır ve iki kare toplamı üzerine Fermat teoremini verir.

## Bir Gauss asalının altındaki asal

$\pi$ bir Gauss asalı olsun. $(\pi) \cap \mathbb{Z}$ kümesi $\mathbb{Z}$'nin bir asal idealidir: $(\pi)$ asal idealinin, $\mathbb{Z}$'nin $\mathbb{Z}[i]$ içine içerme dönüşümü altındaki ters görüntüsüdür (@prop:rquo-image-preimage). Bu küme $N(\pi) = \pi \bar\pi \neq 0$ elemanını içerir, bu yüzden bir $p$ asalı için $p\mathbb{Z}$'dir. O zaman $\pi \mid p$ olur, dolayısıyla $N(\pi) \mid N(p) = p^2$ ve $N(\pi)$, $p$ ya da $p^2$'dir. Yani her Gauss asalı, $\mathbb{Z}$'nin tek bir $p$ asalını böler. Gauss asallarını bulmak için her $p$'yi $\mathbb{Z}[i]$ içinde çarpanlarına ayırırız.

::: proposition prop:ufd-gaussian-mod-p (p modülünde Gauss tam sayıları)
$\mathbb{Z}$'nin bir $p$ asalı için
$$ \mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1) . $$
:::

::: proof
Bu, @ex:rquo-two-steps içindeki argümandır; $3$ yerine $p$ vardır. $\mathbb{Z}[x]$ içinde $J = (p, x^2 + 1)$ olsun. $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ olduğundan (@ex:rquo-integer-adjoin), üçüncü izomorfizma teoremi $\mathbb{Z}[x]/J \cong \mathbb{Z}[i]/(p)$ verir. Katsayıları $p$ modülünde indirgemek, aynı biçimde $\mathbb{Z}[x]/J \cong \mathbb{F}_p[x]/(x^2 + 1)$ verir.
:::

::: lean prop:ufd-gaussian-mod-p
:::

Demek ki $p$, ancak ve ancak $\mathbb{F}_p[x]/(x^2 + 1)$ bir tamlık bölgesi ise bir Gauss asalıdır (@prop:ufd-prime-ideal). Bir cisim üzerinde ikinci dereceden bir polinom, ancak ve ancak kökü yoksa indirgenemezdir. $x^2 + 1$ polinomunun $\mathbb{F}_p$ içinde kökü yoksa bölüm halkası bir cisimdir (@prop:rquo-irreducible-maximal). Bir $c$ kökü varsa bölüm halkasında $(x - c)(x + c) = 0$ olur ve iki çarpan da sıfırdan farklıdır. Yani $p$, ancak ve ancak $-1$ sayısı $p$ modülünde bir kare değilse $\mathbb{Z}[i]$ içinde asal kalır.

::: lemma lem:ufd-minus-one-square (Eksi bir ne zaman karedir)
$p$, tek sayı olan bir asal olsun. O zaman ancak ve ancak $p \equiv 1 \pmod 4$ ise $-1$ sayısı $p$ modülünde bir karedir.
:::

::: proof
$a^2 \equiv -1$ ise $a^4 \equiv 1$ ve $a^2 \not\equiv 1$ olur. Bu yüzden $a$'nın, mertebesi $p - 1$ olan $\mathbb{F}_p^\times$ grubundaki mertebesi 4'tür. Lagrange teoremine göre $4 \mid p - 1$.

Tersine, $p = 4m + 1$ olsun. $1, \dots, 2m$ içindeki her $k$'yi $p - k \equiv -k$ ile eşleştirin. Wilson teoremi (@exr:pc-wilson) şunu verir:
$$ -1 \equiv (p - 1)! = \prod_{k=1}^{2m} k (p - k) \equiv \prod_{k=1}^{2m} (-k^2) = (-1)^{2m} \bigl( (2m)! \bigr)^2 . $$
Yani $a = (2m)!$ için $a^2 \equiv -1 \pmod p$ olur.
:::

::: lean lem:ufd-minus-one-square
:::

$p = 13$ için $m = 3$ ve $6! = 720 \equiv 5 \pmod{13}$'tür. Gerçekten de $5^2 = 25 \equiv -1$.

## Teorem

::: theorem thm:ufd-gaussian-primes (Gauss asalları)
$p$, $\mathbb{Z}$'nin bir asalı olsun.

1. $p = 2$ ise $2 = -i(1 + i)^2$ olur ve $1 + i$ bir Gauss asalıdır.
2. $p \equiv 3 \pmod 4$ ise $p$ bir Gauss asalıdır.
3. $p \equiv 1 \pmod 4$ ise $N(\pi) = p$ olan bir $\pi$ Gauss asalı için $p = \pi \bar\pi$ olur ve $\pi$ ile $\bar\pi$ ilişkili elemanlar değildir.

Her Gauss asalı, bu listedeki asallardan tek birinin ilişkili elemanıdır.
:::

::: proof
Normu asal olan bir eleman indirgenemezdir: $\pi = \alpha \beta$ ise $N(\alpha) N(\beta)$ asaldır, bu yüzden $N(\alpha) = 1$ ya da $N(\beta) = 1$ olur ve çarpanlardan biri tersinir elemandır (@prop:idom-units-norm). Bu, 1. maddeyi ispatlar, çünkü $N(1 + i) = 2$ ve $(1 + i)^2 = 2i$.

Teoremin 2. maddesi, @lem:ufd-minus-one-square ve ondan önceki açıklamadan çıkar.

Teoremin 3. maddesi için, lemma gereğince $p \mid c^2 + 1 = (c + i)(c - i)$ olacak biçimde bir $c$ seçin. $p$ asalı iki çarpandan hiçbirini bölmez, çünkü $(c \pm i)/p$ sayısının sanal kısmı $\pm 1/p$'dir. Yani $p$ asal değildir ve $\mathbb{Z}[i]$ bir PID olduğundan indirgenemez de değildir. $p = \alpha \beta$ yazın; çarpanlar tersinir değildir. O zaman $N(\alpha) N(\beta) = p^2$ olur ve iki norm da 1'den büyüktür, bu yüzden $N(\alpha) = p$. $\pi = \alpha$ olsun. O zaman $\pi$ indirgenemezdir, $\pi \bar\pi = N(\pi) = p$ olur ve dolayısıyla $\beta = \bar\pi$. $\pi = a + bi$ iken $\bar\pi = u \pi$ ise dört tersinir elemanı kontrol etmek $a = 0$, $b = 0$ ya da $a = \pm b$ verir. O zaman $p = a^2 + b^2$ bir kare ya da çift sayı olur ve bu yanlıştır.

Son olarak $\pi$ herhangi bir Gauss asalı ve $p$ onun altındaki asal olsun. O zaman $\pi$, $p$'nin listedeki çarpanlara ayrılışını böler. Bu çarpanlar asal olduğu için $\pi$, çarpanlardan birinin ilişkili elemanıdır. Listede aynı $p$ ile ve $N(\pi) = p$ olan iki asal $\pi$ ve $\bar\pi$'dir ve bunlar ilişkili elemanlar değildir.
:::

::: lean thm:ufd-gaussian-primes
:::

Cebirsel sayı teorisinin dilinde, $2$ asalı $\mathbb{Z}[i]$ içinde *dallanır*, $p \equiv 3 \pmod 4$ olan bir asal *eylemsizdir*, $p \equiv 1 \pmod 4$ olan bir asal ise *ayrışır*. @fig:ufd-split-inert, $p < 50$ için üç türü gösterir. @fig:ufd-gaussian-primes ise normu en çok 400 olan bütün Gauss asallarını gösterir.

::: figure fig:ufd-split-inert {fig=a4-ufd-split-inert width=0.95}
$p < 50$ asalları üç satırda. Üst satır: $-i(1 + i)^2$ olarak dallanan $p = 2$. Orta satır: $p \equiv 1 \pmod 4$ asalları; her biri, $a > b > 0$ olmak üzere $a + bi$ ve $a - bi$ çarpanlarının üzerindedir. Alt satır: asal kalan $p \equiv 3 \pmod 4$ asalları.
:::

::: figure fig:ufd-gaussian-primes {fig=a4-ufd-gaussian-primes width=0.8}
Normu en çok 400 olan 316 Gauss asalı; $a + bi$ için $(a, b)$ noktalarında birer nokta olarak. Eksenler üzerindeki noktalar, $\mathbb{Z}$'nin $3, 7, 11, 19$ asallarının ilişkili elemanlarıdır. Resim, çeyrek dönme ($i$ ile çarpma) ve gerçek eksene göre yansıma (eşlenik alma) altında simetriktir. Çemberin yarıçapı $20$'dir.
:::

## İki kare toplamı

::: theorem thm:ufd-two-squares (İki kare toplamı üzerine Fermat teoremi)
Tek sayı olan bir $p$ asalı, ancak ve ancak $p \equiv 1 \pmod 4$ ise $a^2 + b^2$ biçiminde iki kare toplamıdır. Bu durumda $\{a^2, b^2\}$ ikilisi tektir.
:::

::: proof
Bir kare 4 modülünde $0$ ya da $1$'dir, bu yüzden $a^2 + b^2 \not\equiv 3 \pmod 4$. $p \equiv 1 \pmod 4$ ise @thm:ufd-gaussian-primes içindeki gibi $p = \pi \bar\pi$ yazın ve $\pi = a + bi$ olsun. O zaman $p = N(\pi) = a^2 + b^2$.

Ayrıca $p = c^2 + d^2$ ise $p = (c + di)(c - di)$, normu $p$ olan ve dolayısıyla asal olan elemanlara ikinci bir çarpanlara ayrılıştır. Tek türlü çarpanlamaya göre $c + di$, $\pi$'nin ya da $\bar\pi$'nin ilişkili elemanıdır. $\pm a \pm bi$ ve $\pm b \pm ai$ biçimindeki sekiz ilişkili elemanın hepsi $\{c^2, d^2\} = \{a^2, b^2\}$ verir.
:::

::: lean thm:ufd-two-squares
:::

İspat bir algoritma verir. $c^2 \equiv -1 \pmod p$ olan bir $c$ bulun. O zaman $\gcd(p, c + i)$, $p$'nin normu $p$ olan bir çarpanıdır, çünkü $p$'nin bir $\pi$ çarpanı $c + i$ ya da $c - i$ sayısını böler ve ikinci durumda $\bar\pi$, $c + i$ sayısını böler. $p = 13$ ve $c = 5$ için Öklid algoritması $13 = 3(5 + i) + (-2 - 3i)$ ve $5 + i = (-1 + i)(-2 - 3i)$ verir. Böylece bir tersinir eleman farkıyla $\gcd(13, 5 + i) = 2 + 3i$ ve $13 = 2^2 + 3^2$ olur. @fig:ufd-two-squares, 100'ün altındaki her asal için sonucu gösterir.

```go file=examples/A4/gaussint/primes.go region=split
x := SqrtMinusOne(p)                     // p divides x^2 + 1 = (x + i)(x - i)
pi := GCD(Int{p, 0}, Int{x, 1}).Normal() // a proper factor of p, of norm p
```

Kodda `x`, $c$ rolünü oynar. `SqrtMinusOne` onu, $p$ modülünde kare olmayan bir $g$ sayısının $g^{(p-1)/4}$ kuvveti olarak bulur.

::: figure fig:ufd-two-squares {fig=a4-ufd-two-squares width=0.95}
$p = 2$ ya da $p \equiv 1 \pmod 4$ olan $p < 100$ asalları. Her biri, $p = a^2 + b^2$ olmak üzere dik kenarları $a$ ve $b$ olan bir dik üçgenin hipotenüsü üzerinde, alanı $p$ olan bir kare olarak çizilmiştir; Pisagor'daki gibi.
:::

## Bir Gauss tam sayısını çarpanlarına ayırmak

$z \neq 0$ sayısını çarpanlarına ayırmak için normunu $\mathbb{Z}$ içinde çarpanlarına ayırın. $z$'yi bölen her $\pi$ Gauss asalı $N(z)$'yi böler, bu yüzden $N(z)$'yi bölen bir $p$ asalının üzerindedir. Böyle her $p$ için teorem, $p$'nin üzerindeki Gauss asallarını listeler ve $z$'yi bunların her birine, bölebildiğimiz kadar böleriz. Geriye kalan, tersinir bir elemandır.

::: algorithm alg:ufd-gaussian-factor (Z[i] içinde çarpanlara ayırma)
1. $N(z)$ sayısını $\mathbb{Z}$ içinde çarpanlarına ayırın
2. $N(z)$'yi bölen her $p$ asalı için
3. | @thm:ufd-gaussian-primes gereğince $p$'nin üzerindeki Gauss asallarını listeleyin
4. | listedeki her $\pi$ için, $\pi \mid z$ olduğu sürece $z$'yi $\pi$'ye bölün ve üssü kaydedin
5. tersinir eleman olan $z$'yi ve kaydedilen asalları üsleriyle birlikte döndürün
:::

```go file=examples/A4/gaussint/primes.go region=above
switch {
case p == 2:
    return []Int{{1, 1}} // 2 = -i (1 + i)^2: 2 ramifies
case p%4 == 3:
    return []Int{{p, 0}} // p stays prime, and N(p) = p^2
}
pi := SplitPrime(p) // p = 1 mod 4 splits: p = pi times its conjugate
return []Int{pi, pi.Conj().Normal()}
```

Örneğin $N(11 + 3i) = 130 = 2 \cdot 5 \cdot 13$ ve
$$ 11 + 3i = -i \, (1 + i)(2 + i)(3 + 2i) . $$
$5$'in üzerindeki çarpan $2 - i$ değil $2 + i$'dir. $13$'ün üzerindeki çarpan da $2 + 3i$ değil $3 + 2i$'dir: hangisi olduğunu bölme söyler. Paketin testleri, $|a|, |b| \leq 60$ olan her $z = a + bi$ için çarpanların çarpımının $z$'yi geri verdiğini ve küçük normlar için her çarpanın tanımdan asal olduğunu kontrol eder.

::: check chk:ufd-gaussian
1. $5$, $7$ ve $13$ sayılarını $\mathbb{Z}[i]$ içinde çarpanlarına ayırın.
2. $4 + i$ bir Gauss asalı mıdır? $6$ öyle midir?
3. $3 + 4i$ sayısını $\mathbb{Z}[i]$ içinde çarpanlarına ayırın.
4. $29$'u iki kare toplamı olarak yazın ve üzerindeki iki Gauss asalını bulun.
:::
