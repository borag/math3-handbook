---
title: Çarpanlara ayırma
source: content/T1-elementary-number-theory/11-primality-factoring/06-prt-factoring.md
source_hash: "a7ecbf10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Başarısız bir Miller-Rabin testi $n$'nin bileşik olduğunu ispatlar ama nadiren bir çarpan verir. Çarpanları bulmak farklı ve çok daha zor bir problemdir. Deneme bölmesi, bir $p$ asal çarpanını yaklaşık $p$ bölmeden sonra bulur, bu yüzden küçük çarpanlar için doğru ilk adımdır. Bu kısım, özel ya da orta büyüklükteki çarpanlar için daha iyi çalışan üç yöntemi ve rekorları elinde tutan yöntemlerin arkasındaki fikri veriyor.

## Fermat yöntemi

::: proposition prop:prt-fermat-factor (Çarpanlar ve kareler farkı)
$n$ bir tek sayı olsun.

1. $a \geq b \geq 1$ olan $n = ab$ çarpanlarına ayırmaları, $x > y \geq 0$ olan $n = x^2 - y^2$ yazılışlarıyla $x = (a + b)/2$ ve $y = (a - b)/2$ üzerinden birebir karşılık gelir.
2. $b$, $n$'nin $b \leq \sqrt n$ olan en büyük böleni ve $a = n/b$ olsun. $x^2 - n$ bir kare olacak biçimdeki en küçük $x \geq \sqrt n$ değeri $x = (a + b)/2$'dir ve $x - \sqrt n = (\sqrt a - \sqrt b)^2/2$'dir.
:::

::: proof
1. $a$ ve $b$ tek sayı olduğu için $x$ ve $y$ tam sayıdır ve $x^2 - y^2 = ab$ olur. Tersine, $n = x^2 - y^2 = (x + y)(x - y)$ eşitliği $a = x + y$ ve $b = x - y$ verir.
2. 1\. madde gereğince söz konusu $x$ değerleri, $b' \leq \sqrt n$ olan bölenler için $(b' + n/b')/2$ sayılarıdır ve $b' + n/b'$, $b'$ değeri $\sqrt n$'ye kadar büyürken azalır. En küçüğü $(a + b)/2$'dir ve $(a + b)/2 - \sqrt n = (a + b)/2 - \sqrt{ab} = (\sqrt a - \sqrt b)^2/2$ olur.
:::

::: algorithm alg:prt-fermat-factor (Fermat yöntemi)
1. girdi: bir $n \geq 3$ tek sayısı; $x = \lceil \sqrt n \rceil$ olsun
2. $x^2 - n$ bir kare olmadığı sürece $x$ yerine $x + 1$ yazın
3. $y = \sqrt{x^2 - n}$ olsun ve $x - y$ ile $x + y$ değerlerini döndürün
:::

$n = 8051$ için $\lceil \sqrt n \rceil = 90$ ve $90^2 - 8051 = 49 = 7^2$ olur, yani $8051 = 83 \cdot 97$ ilk adımda bulunur. Buna **Fermat yöntemi** (Fermat's method) denir. $(\sqrt a - \sqrt b)^2 = (a - b)^2/(\sqrt a + \sqrt b)^2 \leq (a - b)^2/(4\sqrt n)$ olduğundan, $a - b < 2 n^{1/4}$ iken yöntem hemen sonuç verir. Bu yüzden bir RSA anahtarının iki asalı birbirine yakın olmamalıdır.

## Pollard p - 1 yöntemi

Bütün asal çarpanları en çok $B$ olan bir sayıya **pürüzsüz** (smooth) ya da $B$-pürüzsüz denir. Birçok sayı makul bir $B$ için pürüzsüzdür ve 1974 tarihli **Pollard p - 1 yöntemi** (Pollard's p - 1 method), $n$'nin $p - 1$ sayısı pürüzsüz olan bir $p$ asal çarpanından yararlanır [@pollard1974].

::: proposition prop:prt-pollard-p-1 (Pollard p - 1 yöntemi)
$B \geq 2$ ve $L = \operatorname{lcm}(1, 2, \dots, B)$ olsun. $p$, $n$'nin bir asal çarpanı olsun ve $p - 1$'i bölen her asal kuvveti en çok $B$ olsun, ayrıca $p \nmid a$ olsun. O zaman $p \mid \gcd(a^L - 1, n)$ olur.
:::

::: proof
$p - 1$ sayısını bölen en büyük $q$ kuvveti olan her $q^e$ en çok $B$'dir, bu yüzden $L$'yi böler. Dolayısıyla $p - 1 \mid L$ olur ve @thm:fermat-little gereğince $a^L \equiv 1 \pmod p$ olur.
:::

::: lean prop:prt-pollard-p-1
:::

::: algorithm alg:prt-pollard-p-1 (Pollard p - 1 yöntemi)
1. girdi: $n$ ve bir $B$ sınırı; $x = 3$ olsun
2. $B$'yi aşmayan her $q$ asalı için: $q^e$, $q^e \leq B$ olan en büyük $q$ kuvveti olsun ve $x$ yerine $x^{q^e} \bmod n$ yazın
3. $g = \gcd(x - 1, n)$ olsun; $1 < g < n$ ise $g$ değerini, değilse “başarısız” döndürün
:::

Döngü $x = 3^L \bmod n$ değerini hesaplar. $F_5 = 4\,294\,967\,297 = 641 \cdot 6\,700\,417$ için $641$ asalında $640 = 2^7 \cdot 5$ olur, oysa $6\,700\,416 = 2^7 \cdot 3 \cdot 17\,449$ olur. $B = 128$ ile yöntem 641 değerini döndürür, $B = 100$ ile başarısız olur, çünkü $2^7 > 100$'dür. Her $p - 1$ büyük bir asal çarpan içeriyorsa yöntem başarısız olur; $q$ asal olmak üzere $p = 2q + 1$ biçimindeki güvenli asallarda olduğu gibi.

## Pollard rho yöntemi

1975 tarihli **Pollard rho yöntemi** (Pollard's rho method), $x_0 = 2$ ile başlayarak $x \mapsto x^2 + c$ dönüşümünü $n$ modülünde yineler [@pollard1975]. $n$'nin bilinmeyen bir $p$ asal çarpanı modülünde dizi en çok $p$ değer alır, bu yüzden kendini tekrar etmelidir ve o noktadan sonra periyodiktir. Resmi, bir kuyruk ve bir çevrimden oluşan Yunan rho harfine benzer. $x_i \equiv x_j \pmod p$ ama $x_i \neq x_j$ ise $\gcd(x_i - x_j, n)$ sayısı $n$'nin bir has çarpanıdır.

::: proposition prop:prt-rho-birthday (Doğum günü sınırı ve Floyd çevrimi)
1. $p$ elemanlı bir kümeden $k$ değer bağımsız ve düzgün biçimde seçilsin. Hepsinin farklı olma olasılığı en çok $e^{-k(k-1)/(2p)}$'dir.
2. Sonlu bir kümede $x_{i+1} = f(x_i)$ olsun ve $x_t$ tekrar eden ilk terim olsun, $x_{t+c} = x_t$ eşitliği en küçük $c \geq 1$ için sağlansın. O zaman $1 \leq i \leq t + c$ olan bir $i$ için $x_i = x_{2i}$ olur.
:::

::: proof
1. $j$. değer, kendinden önceki $j - 1$ değerden $1 - (j - 1)/p \leq e^{-(j-1)/p}$ olasılığıyla farklı olur. $j = 2, \dots, k$ üzerinden çarpın ve $1 + 2 + \dots + (k - 1) = k(k - 1)/2$ toplamını kullanın.
2. $x_t$'den sonra dizinin periyodu $c$'dir, bu yüzden $i \geq t$ ve $c \mid i$ iken $x_i = x_{2i}$ olur. $i \geq \max(t, 1)$ olan en küçük $c$ katı $i$ için $i \leq t + c$ olur.
:::

Yani dönüşüm rastgele bir dönüşüm gibi davranıyorsa, $p$ modülünde bir tekrar yaklaşık $\sqrt{2p}$ adım sonra $1 - e^{-1}$ olasılıkla ortaya çıkar. $p \leq \sqrt n$ olan en küçük asal çarpan için yöntem yaklaşık $n^{1/4}$ adım alır, deneme bölmesi ise $\sqrt n$ adım alır. 2. maddedeki Floyd fikri $x_i$ ile $x_{2i}$ değerlerini karşılaştırır ve yalnızca iki sayı saklar.

::: algorithm alg:prt-pollard-rho (Pollard rho yöntemi)
1. girdi: bileşik bir $n$ ve bir $c$; $x = y = 2$ ve $g = 1$ olsun
2. $g = 1$ olduğu sürece: $f(z) = (z^2 + c) \bmod n$ olmak üzere $x$ yerine $f(x)$, $y$ yerine $f(f(y))$ yazın ve $g = \gcd(|x - y|, n)$ olsun
3. $g < n$ ise $g$ değerini, değilse “başarısız” döndürün; sonra başka bir $c$ deneyin
:::

```go file=examples/T1/factor/factor.go region=pollard-rho
// Rho runs Pollard's rho method on a composite n with 4 <= n < 2^63, with
// the map x -> x^2 + c (mod n). Floyd's method moves x one step and y two
// steps at a time, until gcd(x - y, n) > 1. It returns that gcd and whether
// it is a proper factor; if not, try another c.
func Rho(n, c uint64) (uint64, bool) {
    f := func(x uint64) uint64 { return (modarith.MulMod(x, x, n) + c) % n }
    x, y, d := uint64(2), uint64(2), uint64(1)
    for d == 1 {
        x = f(x)
        y = f(f(y))
        d = gcd(max(x, y)-min(x, y), n)
    }
    return d, d != n
}
```

$n = 8051$ ve $c = 1$ için $(x_i, x_{2i})$ ikilileri $(5, 26)$, $(26, 7474)$ ve $(677, 871)$'dir. İlk iki en büyük ortak bölen 1'dir ve $\gcd(677 - 871, 8051) = \gcd(194, 8051) = 97$ olur. @fig:prt-rho içindeki resim diziyi iki asal çarpanın her biri modülünde gösteriyor.

::: figure fig:prt-rho {fig=t1-prt-rho width=0.9}
$x_0 = 2$ ile başlayan $x_{i+1} = x_i^2 + 1$ dizisi, $8051 = 83 \cdot 97$ sayısının iki asal çarpanı modülünde. 83 modülünde kuyruk $2, 5, 26, 13$ ve çevrim $4, 17, 41, 22, 70$'tir. 97 modülünde kuyruk $2$ ve çevrim $5, 26, 95$'tir, yani $x_3 \equiv x_6 \pmod{97}$ olur ve Floyd yöntemi 97 değerini $i = 3$ adımında bulur.
:::

## Kalburlar

En hızlı yöntemler, $x \not\equiv \pm y$ olan $x^2 \equiv y^2 \pmod n$ denkliğini arar. O zaman $n$, $(x - y)(x + y)$ çarpımını böler ama çarpanların hiçbirini bölmez ve $\gcd(x - y, n)$ bir has çarpandır. $n = 1649$ için $41^2 \equiv 32$ ve $43^2 \equiv 200$ olur, ikisi de kare değildir ama $32 \cdot 200 = 80^2$'dir. Yani $(41 \cdot 43)^2 \equiv 80^2$ olur ve $41 \cdot 43 \equiv 114$ ile $\gcd(114 - 80, 1649) = 17$ bulunur [@pomerance1996]. Karesel kalbur, $x^2 \bmod n$ değeri pürüzsüz olan, $\sqrt{kn}$ yakınındaki çok sayıda $x$ toplar ve üsler üzerinde 2 modülünde doğrusal cebirle bunların kare olan bir çarpımını bulur. Sayı cismi kalburu aynı işi cebirsel tam sayılar halkasında yapar.

@fig:prt-factoring-records içindeki resim, RSA Laboratories meydan okuma sayılarını çarpanlarına ayrıldıkları sırayla gösteriyor. 250 basamaklı RSA-250, Şubat 2020'de Boudot, Gaudry, Guillevic, Heninger, Thomé ve Zimmermann tarafından sayı cismi kalburuyla çarpanlarına ayrıldı [@boudot2020].

::: figure fig:prt-factoring-records {fig=t1-prt-factoring-records width=0.85}
RSA meydan okuma sayıları, çarpanlarına ayrıldıkları yıla göre, 1991'deki RSA-100'den 2020'deki RSA-250'ye kadar. Her basamak sayısı rekoru, sonrakine merdiven biçiminde bir çizgiyle bağlanır. Öbürleri daha soluk çizilmiştir.
:::

::: check chk:prt-factoring
1. 5959 sayısını Fermat yöntemiyle çarpanlarına ayırın. Yöntem kaç $x$ değeri dener?
2. @alg:prt-pollard-p-1 algoritmasının $B = 10$ ile $n = 4087 = 61 \cdot 67$ için neden 61 döndürdüğünü açıklayın.
3. @fig:prt-rho içindeki resimdeki diziyi 83 modülünde sürdürün ve $x_i \equiv x_{2i} \pmod{83}$ olan en küçük $i \geq 1$ değerini bulun.
:::
