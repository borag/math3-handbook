---
title: İndeksler
source: content/T1-elementary-number-theory/02-primitive-roots/05-ord-indices.md
source_hash: "7c50b7fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$g$, $n$ modülünde bir ilkel kök olduğunda her tersinir eleman $g$'nin bir kuvvetidir. Üs bu durumda logaritmanın görevini görür ve çarpımları toplamlara çevirir.

::: definition def:ord-index (İndeks)
$g$, $n$ modülünde bir ilkel kök ve $a$ bir tersinir eleman olsun. $0 \leq k < \varphi(n)$ ve $g^k \equiv a \pmod n$ koşullarını yalnızca bir $k$ sayısı sağlar; bu sayıya $a$'nın $g$ tabanına göre **indeks**i (index) denir. Bunu $\operatorname{ind}_g(a)$ ile yazarız. Buna $a$'nın ayrık logaritması da denir.
:::

::: lean def:ord-index
:::

::: proposition prop:ord-index-rules (İndeks kuralları)
$g$, $n$ modülünde bir ilkel kök, $a$ ve $b$ tersinir elemanlar olsun. O zaman ancak ve ancak $i \equiv j \pmod{\varphi(n)}$ ise $g^i \equiv g^j$ olur; ayrıca şunlar sağlanır:
$$
\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g(a) + \operatorname{ind}_g(b), \qquad \operatorname{ind}_g(a^m) \equiv m \operatorname{ind}_g(a) \pmod{\varphi(n)}.
$$
:::

::: proof
İlk iddia, $d = \varphi(n)$ alınarak @prop:ord-divides ile elde edilir. Sonra $g^{\operatorname{ind}(a) + \operatorname{ind}(b)} = g^{\operatorname{ind}(a)} g^{\operatorname{ind}(b)} \equiv ab \equiv g^{\operatorname{ind}(ab)}$ eşitliği ilk kuralı verir, ikinci kural da aynı biçimde çıkar.
:::

Bunlar, üslerin $\varphi(n)$ modülünde alındığı logaritma kurallarıdır. Hesap makinelerinden önce bir logaritma tablosu çarpımı toplama çeviriyordu; bir indeks tablosu da $p$ modülünde aynı işi yapar. @fig:ord-index-table içindeki resim, $p = 13$ ve $g = 2$ için iki tabloyu da verir.

::: figure fig:ord-index-table {fig=t1-ord-index-table width=0.95}
13 modülünde kuvvetler ve indeksler. Üstteki tablo $k = 0, \dots, 11$ için $2^k \bmod 13$ değerlerini verir. Alttaki tablo $a = 1, \dots, 12$ için $\operatorname{ind}_2(a)$ değerlerini verir. Her tablo ötekini geri alır, tıpkı bir kuvvet tablosu ile bir logaritma tablosunun yaptığı gibi.
:::

::: example ex:ord-solve-with-indices (İndekslerle denklik çözmek)
13 modülünde ve $g = 2$ ile üç denklik çözün. İndeksler @fig:ord-index-table içindeki resimden okunur ve bütün üsler 12 modülündedir.

1. $x^5 \equiv 7$. $y = \operatorname{ind}_2(x)$ olsun. O zaman $5y \equiv \operatorname{ind}_2(7) = 11$ olur. 5'in 12 modülünde tersi 5'tir, bu yüzden $y \equiv 55 \equiv 7$ ve $x \equiv 2^7 \equiv 11$ bulunur. Kontrol: $11 \equiv -2$ ve $(-2)^5 = -32 \equiv 7$.
2. $x^3 \equiv 5$. Şimdi $3y \equiv 9 \pmod{12}$, yani $y \equiv 3 \pmod 4$ ve $y = 3, 7, 11$ olur. Böylece $x \equiv 8, 11, 7$ bulunur, yani üç çözüm vardır.
3. $6^x \equiv 5$. $\operatorname{ind}_2(6) = 5$ olduğundan $5x \equiv \operatorname{ind}_2(5) = 9$ olur. Böylece $x \equiv 45 \equiv 9 \pmod{12}$ bulunur.
:::

## Kuvvet kalanları

Örnek genel bir örüntü gösterir. $x^k \equiv a$ denkliği, $\varphi(n)$ modülünde $ky \equiv \operatorname{ind}_g(a)$ doğrusal denkliğine dönüşür ve @thm:zn-linear-congruence bunu karara bağlar.

::: definition def:ord-power-residue (Kuvvet kalanı)
$n \geq 2$ ve $k \geq 1$ olsun. $x^k \equiv a \pmod n$ denkliğinin bir çözümü varsa $a$ tersinir elemanına $n$ modülünde bir **k. kuvvet kalanı** (k-th power residue), yoksa bir $k$. kuvvet kalanı olmayan denir.
:::

::: lean def:ord-power-residue
:::

::: theorem thm:ord-power-residue (Kuvvet kalanları ve test)
$n$'nin bir ilkel kökü olsun; $a$, $n$ modülünde bir tersinir eleman, $k \geq 1$ ve $d = \gcd(k, \varphi(n))$ olsun. O zaman ancak ve ancak
$$
a^{\varphi(n)/d} \equiv 1 \pmod n,
$$
ise $a$ bir $k$. kuvvet kalanıdır; bu durumda $x^k \equiv a$ denkliğinin $n$ modülünde tam $d$ çözümü vardır. $k$. kuvvet kalanlarının tam $\varphi(n)/d$ tane sınıfı vardır.
:::

::: proof
$g$ bir ilkel kök ve $b = \operatorname{ind}_g(a)$ olsun. Her $x$ çözümü tersinir eleman olduğundan $x = g^y$ yazılır ve @prop:ord-index-rules gereğince $x^k \equiv a$ denkliği $ky \equiv b \pmod{\varphi(n)}$ demektir. @thm:zn-linear-congruence gereğince bu denkliğin ancak ve ancak $d \mid b$ ise çözümü vardır ve o zaman $\varphi(n)$ modülünde $d$ tane $y$ çözümü, dolayısıyla $d$ tane $x$ çözümü vardır. Şimdi $a^{\varphi(n)/d} = g^{b\varphi(n)/d}$ olur ve bu, ancak ve ancak $\varphi(n)$, $b\varphi(n)/d$ sayısını bölüyorsa, yani $d \mid b$ ise $\equiv 1$ olur. $d \mid b$ olan $b$ indeksleri $0, d, 2d, \dots$ sayılarıdır ve bunlardan $\varphi(n)/d$ tane vardır.
:::

$k = 2$ ve tek sayı olan bir $p$ asalı için $d = 2$ olur ve teorem, $a$'nın $p$ modülünde ancak ve ancak $a^{(p-1)/2} \equiv 1$ ise bir kare olduğunu söyler. Bu, Bölüm 3'ün başlangıç noktası olan Euler ölçütüdür. Tersinir elemanların tam yarısı karedir.

## İndeksleri hesaplamak: bebek adımlar ve dev adımlar

$\operatorname{ind}_g(h)$ değerini, $h$ ile karşılaşana kadar $g, g^2, g^3, \dots$ hesaplayarak bulmak $N - 1$ çarpma gerektirebilir. Burada $N$, $g$'nin mertebesidir. Yalnızca yaklaşık $2\sqrt{N}$ çarpma gerektiren yönteme **bebek adım-dev adım yöntemi** (baby-step giant-step method) denir. $m^2 \geq N$ olan bir $m$ seçin ve bilinmeyen üssü $0 \leq i, j < m$ olmak üzere $x = im + j$ biçiminde yazın. O zaman ancak ve ancak şu denklik sağlanıyorsa $g^x \equiv h$ olur:
$$
g^j \equiv h \cdot (g^{-m})^i \pmod n.
$$
$m$ tane $g^j$ bebek adımını bir tabloda saklayın. Sonra dev adımları $h, hg^{-m}, hg^{-2m}, \dots$ hesaplayın ve biri tabloda bulunduğunda durun.

::: algorithm alg:ord-bsgs (Bebek adım-dev adım)
1. girdi: $n$ modülünde mertebesi $N$ olan bir $g$ tersinir elemanı ve bir $h$ tersinir elemanı
2. $m$, $m^2 \geq N$ olan bir tam sayı olsun
3. $j = 0, \dots, m - 1$ için $g^j \bmod n$ değerini $j$ ile birlikte bir tabloda saklayın
4. $y = h$ ve $s = g^{-m} \bmod n$ olsun
5. $i = 0, \dots, m - 1$ için
6. | $y = g^j$ tabloda varsa $im + j$'yi döndürün
7. | $y$ yerine $ys \bmod n$ koyun
8. “çözüm yok” döndürün: $h$, $g$'nin bir kuvveti değildir
:::

$0 \leq x < N \leq m^2$ olmak üzere $h \equiv g^x$ ise $i, j < m$ olmak üzere $x = im + j$ olur ve $i$ adımında $y = hg^{-im} \equiv g^j$ değeri tablodadır. Böylece yöntem $x$'i en çok $2m$ çarpma ve $m$ arama sonunda bulur. `DLog` Go fonksiyonu tablo olarak bir özet tablosu (hash map) kullanır. Testleri 1000003 asalı modülünde logaritmalar hesaplar ve bunları `PowMod` ile kontrol eder.

```go file=examples/T1/modarith/order.go region=bsgs
    m := uint64(math.Sqrt(float64(N))) + 1
    baby := make(map[uint64]uint64, m) // g^j -> the least such j
    x := uint64(1)
    for j := uint64(0); j < m; j++ {
        if _, seen := baby[x]; !seen {
            baby[x] = j
        }
        x = MulMod(x, g, n)
    }
    step, _ := Inverse(PowMod(g, m, n), n) // a giant step multiplies by g^(-m)
    y := h % n
    for i := uint64(0); i < m; i++ {
        if j, ok := baby[y]; ok {
            return i*m + j, true // h ≡ g^(im + j)
        }
        y = MulMod(y, step, n)
    }
    return 0, false
```

@fig:ord-bsgs içindeki resim, yöntemi $m = 10$ ile $2^x \equiv 3 \pmod{101}$ için izler. Burada $2^{10} = 1024 \equiv 14$ ve tersi 65'tir, çünkü $14 \cdot 65 = 910 = 9 \cdot 101 + 1$.

::: figure fig:ord-bsgs {fig=t1-ord-bsgs width=0.95}
$2^x \equiv 3 \pmod{101}$ için bebek adımlar ve dev adımlar. Bebek adımlar (mavi) $j = 0, \dots, 9$ için $2^j$ değerleridir. Dev adımlar (turuncu) 3'ten başlar ve $2^{-10} \equiv 65$ ile çarpar. Yedinci dev adım olan 7, $2^9$ bebek adımına eşittir, bu yüzden $x = 6 \cdot 10 + 9 = 69$.
:::

## Diffie-Hellman anahtar değişimi

Alice ve Bob adlı iki kişi gizli bir anahtar üzerinde anlaşmak istiyor, ama gönderdikleri her mesajı başkaları da okuyabilir. Bu sorunu bir asal modülünde kuvvetlerle çözen yönteme **Diffie-Hellman anahtar değişimi** (Diffie-Hellman key exchange) denir.

1. Alice ve Bob herkese açık biçimde büyük bir $p$ asalı ve bir $g$ ilkel kökü üzerinde anlaşır.
2. Alice gizli bir $a$ seçer ve $A = g^a \bmod p$ değerini gönderir. Bob gizli bir $b$ seçer ve $B = g^b \bmod p$ değerini gönderir.
3. Alice $B^a$ değerini, Bob $A^b$ değerini hesaplar. İkisi de ortak anahtar olan $g^{ab}$ değerine eşittir.

Dinleyen biri $p$, $g$, $A$ ve $B$ değerlerini görür. Bunlardan anahtarı bulmanın bilinen en iyi yolu bir indeks hesaplamaktır: $a = \operatorname{ind}_g(A)$. Yaklaşık 600 basamaklı bir $p$ asalı için bebek adım-dev adım yöntemi yaklaşık $10^{300}$ adım ister. Asallar için var olan daha hızlı yöntemler de hâlâ fazlasıyla yavaştır. Buna karşılık $a$'dan $A$'yı hesaplamak, @alg:zn-power-mod ile birkaç bin çarpma sürer. @fig:ord-diffie-hellman içindeki resim küçük bir örnek değişimi gösterir.

::: figure fig:ord-diffie-hellman {fig=t1-ord-diffie-hellman width=0.95}
$p = 23$ ve $g = 5$ ile bir Diffie-Hellman değişimi. Alice $a = 6$ değerini saklar ve $A = 5^6 \bmod 23 = 8$ gönderir. Bob $b = 15$ değerini saklar ve $B = 5^{15} \bmod 23 = 19$ gönderir. İkisi de $19^6 \equiv 8^{15} \equiv 2$ anahtarını hesaplar. Ortadaki kutudaki sayılar herkese açıktır.
:::

::: check chk:ord-indices
1. @fig:ord-index-table içindeki tabloları kullanarak $\operatorname{ind}_2(10)$ ve $\operatorname{ind}_2(12)$ değerlerini bulun ve toplamlarının 12 modülünde $\operatorname{ind}_2(10 \cdot 12 \bmod 13)$ değerini verdiğini kontrol edin.
2. 2, 5 ve 8 sayılarından hangileri 13 modülünde küptür?
3. @fig:ord-diffie-hellman içindeki değişimde Alice bunun yerine $a = 3$ kullanıyor ve Bob yine $B = 19$ gönderiyor. Anahtar nedir?
:::
