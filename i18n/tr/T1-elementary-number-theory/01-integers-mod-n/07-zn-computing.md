---
title: n modülünde hesap
source: content/T1-elementary-number-theory/01-integers-mod-n/07-zn-computing.md
source_hash: "fe915707"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 11'deki asallık testleri ve RSA yüzlerce basamaklı sayılarla hesap yapar. Bu işin tamamını üç işlem taşır: kuvvetler, tersler ve Çin kalan teoremi. Bu kısım her biri için bir algoritma verir, adımlarını sayar ve `modarith` paketinin Go kodunu gösterir. $n < 2^{64}$ modülündeki iki kalanın her çarpımı `MulMod` ile 128 bitte oluşturulur, bu yüzden hiçbir taşma olmaz.

## Kuvvetler

$a^e \bmod n$ değerini hesaplamaya **modüler üs alma** (modular exponentiation) denir. F1 bunu $e$'nin ikilik basamaklarını sağdan okuyarak yaptı (@alg:modpow). Burada basamakları, çoğu programın kullandığı biçimde, soldan okuyoruz. $d_{L-1} = 1$ olmak üzere $e = (d_{L-1} \dots d_1 d_0)_2$ yazın. Basamakları soldan okumak $1, (d_{L-1} d_{L-2})_2, \dots$ sayılarını verir ve her biri bir öncekinin iki katı artı yeni basamaktır. Bu yüzden her yeni basamak bir kare almaya, basamak 1 ise bir de $a$ ile çarpmaya mal olur.

::: algorithm alg:zn-power-mod (Soldan ardışık kare alma)
1. girdi: $a$, $n \geq 2$ ve $d_{L-1} = 1$ olmak üzere $e = (d_{L-1} \dots d_0)_2 \geq 1$
2. $r = a \bmod n$ olsun
3. $i = L - 2$'den 0'a kadar azalarak:
4. | $r$'yi $r^2 \bmod n$ ile değiştirin
5. | $d_i = 1$ ise $r$'yi $ra \bmod n$ ile değiştirin
6. $a^e \bmod n$'ye eşit olan $r$'yi döndürün
:::

```go file=examples/T1/modarith/modarith.go region=powmod
    r := a // the power of a whose exponent is the first digit of e
    for i := bits.Len64(e) - 2; i >= 0; i-- {
        r = MulMod(r, r, n) // the exponent doubles
        if e>>uint(i)&1 == 1 {
            r = MulMod(r, a, n) // the exponent grows by 1
        }
    }
    return r
```

@fig:zn-square-multiply içindeki resim algoritmayı $3^{45} \bmod 101$ için izler. İkilik tabanda $45 = (101101)_2$'dir ve $r$'nin üssü sırasıyla $1, 2, 5, 11, 22, 45$ değerlerini alır.

::: figure fig:zn-square-multiply {fig=t1-zn-square-multiply width=0.95}
$3^{45} \bmod 101$ için ardışık kare alma. $45 = (101101)_2$'nin ilkinden sonraki her ikilik basamağı bir kare almaya (K) mal olur; 1 basamağı ayrıca 3 ile bir çarpmaya (Ç) mal olur. $1, 2, 5, 11, 22, 45$ üsleri 101 modülünde $3, 9, 41, 94, 49, 32$ kuvvetlerini verir: beş kare alma ve üç çarpma.
:::

::: proposition prop:zn-power-cost (Ardışık kare almanın maliyeti)
$e \geq 1$ sayısının $L$ ikilik basamağı olsun ve bunların $s$ tanesi 1 olsun. O zaman @alg:zn-power-mod, $a^e \bmod n$ değerini $L - 1$ kare alma ve $s - 1$ çarpmayla, dolayısıyla $n$ modülünde en çok $2 \log_2 e$ çarpımla hesaplar.
:::

::: proof
$e_i = (d_{L-1} \dots d_i)_2$, $e$'nin ilk $L - i$ basamağının oluşturduğu sayı olsun; böylece $e_{L-1} = 1$ ve $e_{i} = 2 e_{i+1} + d_i$ olur. $i$ adımından önce $r = a^{e_{i+1}}$'dir. Adım $r$'yi önce $a^{2 e_{i+1}}$, sonra $a^{2 e_{i+1} + d_i} = a^{e_i}$ yapar. Bu yüzden sonunda $r = a^{e_0} = a^e$ olur. Her birinde bir kare alma yapılan $L - 1$ adım vardır; ayrıca ilkinden sonraki $s - 1$ tane 1 basamağının her biri için bir çarpma yapılır. Son olarak $2^{L-1} \leq e$ olduğundan $L - 1 \leq \log_2 e$'dir ve $s \leq L$'dir.
:::

600 onluk basamaklı bir tam sayının yaklaşık 2000 ikilik basamağı vardır; bu yüzden böyle bir üsle bir kuvvet en çok yaklaşık 4000 çarpıma mal olur. Ardışık kare alma her zaman en kısa yol değildir. $x^{15}$'i altı çarpımla hesaplar, ama beş çarpım yeter: $x^2$, $x^3 = x^2 x$, $x^6$, $x^{12}$ ve $x^{15} = x^{12} x^3$. Üslerin böyle en kısa bir zincirini bulmak zor bir problemdir, ama kazanç küçüktür ve programlar ardışık kare almayı kullanır.

## Tersler

@prop:inverse-mod-n gereğince genişletilmiş Öklid algoritması (@alg:extended-euclid) $a$'nın $n$ modülündeki tersini bulur. Yalnızca $a$'nın katsayısına ihtiyacımız vardır, bu yüzden algoritma bir katsayıyı daha az tutar.

::: algorithm alg:zn-inverse ($n$ modülünde ters)
1. girdi: $n \geq 2$ ve $a$
2. $(r_0, s_0) = (n, 0)$ ve $(r_1, s_1) = (a \bmod n, 1)$ olsun
3. $r_1 \neq 0$ olduğu sürece:
4. | $q = \lfloor r_0 / r_1 \rfloor$ olsun
5. | $(r_0, s_0, r_1, s_1)$'i $(r_1, s_1, r_0 - q r_1, s_0 - q s_1)$ ile değiştirin
6. $r_0 > 1$ ise “ters yok” döndürün, çünkü $\gcd(a, n) = r_0$'dır
7. $s_0 \bmod n$'yi döndürün
:::

```go file=examples/T1/modarith/modarith.go region=inverse
    // At each step r0 ≡ s0·a and r1 ≡ s1·a (mod n).
    r0, r1 := int64(n), int64(a%n)
    s0, s1 := int64(0), int64(1)
    for r1 != 0 {
        q := r0 / r1
        r0, r1 = r1, r0-q*r1
        s0, s1 = s1, s0-q*s1
    }
    if r0 != 1 {
        return 0, false // r0 = gcd(a, n) > 1
    }
    if s0 < 0 {
        s0 += int64(n)
    }
    return uint64(s0), true
```

İkililer $r_0 \equiv s_0 a$ ve $r_1 \equiv s_1 a \pmod n$ bağıntılarını korur, bu yüzden sonunda $1 \equiv s_0 a$ olur. $a = 7$ ve $n = 20$ için kalanlar $20, 7, 6, 1, 0$, katsayılar $0, 1, -2, 3, -20$'dir; yani $7^{-1} \equiv 3$. @prop:div-euclid-halving gereğince döngü en çok yaklaşık $2 \log_2 n$ kez çalışır.

## Denklik sistemleri

Aralarında asal $m_0, \dots, m_{k-1}$ modülleri için Garner yöntemi, $x \equiv a_i \pmod{m_i}$ sisteminin çözümünü denklikleri birer birer ele alarak kurar. $x$, ilk $i$ denkliği $M = m_0 \cdots m_{i-1}$ modülünde çözsün. Bu denkliklerin her çözümü $x + vM$ biçimindedir ve sıradaki denklik $vM \equiv a_i - x \pmod{m_i}$ koşulunu ister. Dolayısıyla $v \equiv (a_i - x) M^{-1} \pmod{m_i}$ olur; bu, küçük $m_i$ sayısı modülünde bir ters ve bir çarpımdır.

::: algorithm alg:zn-crt (Garner yöntemi)
1. girdi: aralarında asal $m_0, \dots, m_{k-1} \geq 2$ ve $a_0, \dots, a_{k-1}$ kalanları
2. $x = a_0 \bmod m_0$ ve $M = m_0$ olsun
3. $i = 1$'den $k - 1$'e kadar:
4. | @alg:zn-inverse algoritmasıyla $v = (a_i - x) \cdot M^{-1} \bmod m_i$ olsun
5. | $x$'i $x + vM$ ile, $M$'yi $M m_i$ ile değiştirin
6. $x$'i döndürün: $0 \leq x < M$ koşulunu sağlayan çözüm
:::

```go file=examples/T1/modarith/modarith.go region=garner
    x, M := a[0]%m[0], m[0] // x solves the first i congruences, modulo M
    for i := 1; i < len(m); i++ {
        u, ok := Inverse(M%m[i], m[i])
        if !ok {
            return 0, false
        }
        d := (a[i]%m[i] + m[i] - x%m[i]) % m[i] // a[i] - x modulo m[i]
        v := MulMod(d, u, m[i])                 // the next mixed-radix digit
        x += v * M                              // now x ≡ a[i] (mod m[i]) too
        M *= m[i]
    }
    return x, true
```

Sunzi'nin problemi (@ex:pc-sunzi) için $x$, 3, 5 ve 7 modülünde sırasıyla $2$, $3$ ve $2$'ye denktir. $x = 2$, $M = 3$ ile başlayın. O zaman $v \equiv (3 - 2) \cdot 3^{-1} \equiv 2 \pmod 5$ olur, yani $x = 8$ ve $M = 15$. Sonra $v \equiv (2 - 8) \cdot 15^{-1} \equiv 1 \pmod 7$ olur, yani $x = 8 + 15 = 23$. $v$ sayıları, $x$'in $1, m_0, m_0 m_1, \dots$ karma tabanındaki basamaklarıdır: burada $23 = 2 + 2 \cdot 3 + 1 \cdot 15$. Her ters küçük bir $m_i$ modülünde alınır; bu da modüller bilgisayarın bir sözcüğüne sığdığında yöntemi hızlı kılar.

::: check chk:zn-computing
1. @alg:zn-power-mod, $e = 1000$ için kaç kare alma ve kaç çarpma yapar?
2. @alg:zn-inverse algoritmasını $a = 11$ ve $n = 26$ için çalıştırın.
3. $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 5$, $x \equiv 3 \pmod 9$ sistemini Garner yöntemiyle çözün.
:::
