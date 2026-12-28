---
title: Tersler, Fermat ve Euler
source: content/F1-proofs/09-primes-congruences/05-fermat-euler.md
source_hash: "808b1f4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

10 modülünde 3 sayısının bir eşi vardır: $3 \cdot 7 = 21 \equiv 1$. 7 ile çarpmak, 3 ile çarpmayı geri alır, yani 7 sayısı $1/3$ gibi davranır. 2 sayısının eşi yoktur, çünkü $2x$ çifttir, $2x - 1$ ise tektir ve 10 hiçbir zaman $2x - 1$'i bölmez. Bu kısımda hangi sayıların eşi olduğunu buluruz, sonra bu eşleri kullanarak kuvvetler hakkında iki eski teoremi ispatlarız.

## n modülünde tersler

::: definition def:pc-inverse (n modülünde ters)
$n \geq 2$ olsun. $ax \equiv 1 \pmod{n}$ ise $x$ tam sayısına $a$'nın $n$ modülünde tersi denir. Böyle bir $x$'e $a$'nın **modüler ters**i (modular inverse) denir.
:::

::: lean def:pc-inverse
:::

::: proposition prop:inverse-mod-n (n modülünde tersler)
$n \geq 2$ olsun. Bir $a$ tam sayısının ancak ve ancak $\gcd(a, n) = 1$ ise $n$ modülünde tersi vardır. Ters $n$ modülünde tektir: $ax \equiv 1$ ve $ay \equiv 1$ ise $x \equiv y \pmod{n}$.
:::

::: proof
$\gcd(a, n) = 1$ olsun. Bézout özdeşliğine (@thm:bezout) göre $ax + ny = 1$ olacak biçimde $x$ ve $y$ tam sayıları vardır. O zaman $ax - 1 = -ny$ olur, yani $ax \equiv 1 \pmod{n}$.

Tersine, $ax \equiv 1 \pmod{n}$ olsun. Yani bir $k$ için $ax - 1 = nk$ olur. $d = \gcd(a, n)$ olsun. $d$, $a$'yı ve $n$'yi böler, dolayısıyla $ax - nk = 1$'i de böler. Demek ki $d = 1$.

Teklik için $ay \equiv 1$ denkliğini $x$ ile çarpın. O zaman @prop:pc-congruence-arithmetic ile $x \equiv x(ay) = (ax)y \equiv y \pmod{n}$ olur.
:::

::: lean prop:inverse-mod-n
:::

İspat bir tariftir: Öklid algoritmasını geriye doğru işletmek tersi verir. Örneğin 17'nin 60 modülünde tersini bulalım. Öklid algoritması $60 = 3 \cdot 17 + 9$, $17 = 1 \cdot 9 + 8$ ve $9 = 1 \cdot 8 + 1$ verir. Geriye doğru, $1 = 9 - 8 = 9 - (17 - 9) = 2 \cdot 9 - 17 = 2(60 - 3 \cdot 17) - 17 = 2 \cdot 60 - 7 \cdot 17$ olur. Yani $17 \cdot (-7) \equiv 1$ ve ters $-7 \equiv 53 \pmod{60}$ olur. Kontrol edin: $17 \cdot 53 = 901 = 15 \cdot 60 + 1$.

@fig:units-mod-10, 10 modülünde tersi olan sınıfları gösteriyor. Bunlar 1, 3, 7 ve 9'dur, yani 10 ile aralarında asal olan sınıflar. Burada 3 ve 7 birbirinin tersidir, 1 ve 9 ise kendi tersidir, çünkü $9 \cdot 9 = 81 \equiv 1$.

::: figure fig:units-mod-10 {fig=f1-units-mod-10 width=0.4}
10 modülündeki on sınıf. Yalnızca renkli olan 1, 3, 7 ve 9'un tersi vardır. Kiriş, ters çifti 3 ile 7'yi birleştirir; halkalar 1 ve 9'un kendi tersleri olduğunu gösterir. İçi boş sınıflar 10 ile 2 veya 5 çarpanını paylaşır.
:::

Bir tersle sadeleştirme yapabilirsiniz. Bu, çarpanın $n$ ile aralarında asal olduğu durumda @pit:pc-no-division sorununu giderir.

::: corollary cor:pc-cancel (Aralarında asal çarpanı sadeleştirme)
$\gcd(a, n) = 1$ ve $ab \equiv ac \pmod{n}$ ise $b \equiv c \pmod{n}$ olur.
:::

::: proof
$x$, $a$'nın tersi olsun (@prop:inverse-mod-n). İki tarafı $x$ ile çarpın: $b \equiv (xa)b = x(ab) \equiv x(ac) = (xa)c \equiv c \pmod{n}$.
:::

::: lean cor:pc-cancel
:::

## Fermat'nın küçük teoremi

7 modülünde 3'ün kuvvetlerine yeniden bakın: $3^6 \equiv 1$. 2'yi deneyin: $2^6 = 64 = 9 \cdot 7 + 1$, yani $2^6 \equiv 1$ de olur. 5'i deneyin: $5^2 = 25 \equiv 4$, $5^3 \equiv 20 \equiv 6$ ve $5^6 \equiv 6^2 = 36 \equiv 1$. 1640'ta Pierre de Fermat bunun bir yasa olduğunu gördü.

::: theorem thm:fermat-little (Fermat'nın küçük teoremi)
$p$ bir asal olsun ve $a$, $p \nmid a$ olan bir tam sayı olsun. O zaman $a^{p-1} \equiv 1 \pmod{p}$ olur.
:::

::: lean thm:fermat-little
:::

İspat tek bir gözleme dayanır. @fig:multiplication-mod-7 bunu $p = 7$ için gösteriyor. 7 modülündeki çarpım tablosunun her satırı $1, 2, \dots, 6$ sayılarını birer kez, yeni bir sırayla içerir.

::: figure fig:multiplication-mod-7 {fig=f1-multiplication-mod-7 width=0.42}
1'den 6'ya kadar olan sınıflar üzerinde 7 modülünde çarpım tablosu. Renk tonu değeri gösterir. Her satır, $1, \dots, 6$ sayılarının bir permütasyonudur. 3'ün çerçeveli satırı 3, 6, 2, 5, 1, 4 olarak okunur.
:::

::: proof
$p$ asal olduğu ve $p \nmid a$ olduğu için $\gcd(a, p) = 1$ olur. Şu $p - 1$ sayıya bakın:
$$ a \cdot 1, \; a \cdot 2, \; \dots, \; a \cdot (p - 1) . $$
Bunların hiçbiri $\equiv 0$ değildir, çünkü $p \nmid a$ ve $1 \leq k \leq p - 1$ için $p \nmid k$ olur (@thm:euclid-lemma). Bunlardan hiçbir ikisi denk değildir: $ak \equiv al$ ise @cor:pc-cancel ile $k \equiv l$ olur, dolayısıyla $k = l$ olur. Böylece kalanları $1, \dots, p - 1$ arasından $p - 1$ farklı sayıdır, yani bir sırayla bu sayıların hepsidir. İki listeyi çarpın:
$$ a^{p-1} \cdot (p - 1)! \equiv (p - 1)! \pmod{p} . $$
$(p - 1)!$ çarpanı, $p$'nin bölmediği sayıların çarpımıdır, dolayısıyla Öklid lemmasıyla $p \nmid (p-1)!$ olur. Onu @cor:pc-cancel ile sadeleştirin, geriye $a^{p-1} \equiv 1$ kalır.
:::

Bu, **Fermat'nın küçük teoremi**dir (Fermat's little theorem). Her iki tarafı $a$ ile çarparak, $p \mid a$ olduğunda da her $a$ tam sayısı için geçerli bir biçim elde edersiniz:
$$ a^p \equiv a \pmod{p} . $$
Bu biçimin saymaya dayanan ikinci bir ispatı vardır. Her boncuğu $a$ renkten birinde olan, $p$ boncuklu dizgiler yapın. $a^p$ dizgi vardır. Bunlardan tam $a$ tanesi yalnızca bir renk kullanır. Diğer her dizginin iki ucunu birleştirip bir halka yapın ve halkayı döndürün. $p$ asal olduğunda, iki veya daha fazla renk kullanan bir halka $p$ konumunun her birinde farklı görünür, dolayısıyla diğer dizgiler $p$'şerli gruplara ayrılır. Böylece $p \mid a^p - a$ olur. @fig:necklaces, $a = 2$ ve $p = 3$ veya $p = 5$ için grupları gösteriyor. @exr:pc-necklace-proof alıştırması ispatı eksiksiz yazmanızı ister.

::: figure fig:necklaces {fig=f1-necklaces width=0.95}
İki renkli boncuk dizgileri, $a = 2$. (a) Üç boncuklu $2^3 = 8$ dizgi. Birinin bütün boncukları içi boş, birininki renklidir. Diğer altısı, üçer dönmeden oluşan iki gruba ayrılır. (b) Beş boncuk için $2^5 - 2 = 30$ dizgi, beşer elemanlı altı gruba ayrılır. Her halka kendi grubunu temsil eder.
:::

## Euler teoremi

Fermat'nın teoremi asal bir modül ister. Leonhard Euler, herhangi bir $n$ için geçerli biçimi buldu. Bu biçimde $p - 1$, tersi olan sınıfların sayısı olur.

::: definition def:euler-phi (Euler phi fonksiyonu)
$n \geq 1$ için $\varphi(n)$, $1 \leq k \leq n$ ve $\gcd(k, n) = 1$ olan $k$ tam sayılarının sayısı olsun. Bu, **Euler phi fonksiyonu**dur (Euler's phi function).
:::

::: lean def:euler-phi
:::

Örneğin 1, 3, 7 ve 9 sayıldığı için $\varphi(10) = 4$, 1, 5, 7 ve 11 sayıldığı için $\varphi(12) = 4$ olur. Bir $p$ asalı için $1, \dots, p - 1$ sayılarının her biri $p$ ile aralarında asaldır, yani $\varphi(p) = p - 1$. @prop:inverse-mod-n gereğince $\varphi(n)$, $n$ modülünde tersi olan sınıfların sayısıdır.

::: proposition prop:euler-theorem (Euler teoremi)
$n \geq 2$ ve $\gcd(a, n) = 1$ olsun. O zaman $a^{\varphi(n)} \equiv 1 \pmod{n}$ olur.
:::

::: proof
Fermat teoreminin ispatını daha az sayıyla yineleyin. $m = \varphi(n)$ olmak üzere $r_1, \dots, r_m$, 1'den $n$'ye kadar olan ve $n$ ile aralarında asal olan sayılar olsun. $ar_1, \dots, ar_m$ sayıları da $n$ ile aralarında asaldır (@thm:euclid-lemma). @cor:pc-cancel gereğince bunlardan hiçbir ikisi denk değildir. Böylece kalanları bir sırayla $r_1, \dots, r_m$ olur ve
$$ a^m \cdot r_1 \cdots r_m \equiv r_1 \cdots r_m \pmod{n} . $$
$r_1 \cdots r_m$ çarpımı $n$ ile aralarında asaldır, bu yüzden onu sadeleştirebiliriz ve geriye $a^m \equiv 1$ kalır.
:::

::: lean prop:euler-theorem
:::

Bu, **Euler teoremi**dir (Euler's theorem). $n = p$ asal olduğunda Fermat teoremidir. $n = 10$ için, $a$ tek sayı olduğunda ve 5'in katı olmadığında $a^4 \equiv 1 \pmod{10}$ olduğunu söyler. @ex:pc-last-digit içindeki $7^{100}$ sayısının son basamağının 1 olmasının nedeni budur. Şimdi @pit:pc-no-division anlam kazanır: $\gcd(a, n) = 1$ olduğunda $a$'nın üsleri $n$ modülünde değil, $\varphi(n)$ modülünde indirgenebilir.

## Büyük kuvvetleri hesaplamak

Üs $\varphi(n)$'den küçük olduğunda veya $\gcd(a, n) > 1$ olduğunda Euler teoremi işe yaramaz. O zaman bir bilgisayar ardışık kare alma kullanır. $3^{100} \bmod 7$ değerini bulmak için tekrar tekrar kare alın: $3^2 \equiv 2$, $3^4 \equiv 4$, $3^8 \equiv 2$, $3^{16} \equiv 4$, $3^{32} \equiv 2$, $3^{64} \equiv 4$. $100 = 64 + 32 + 4$ olduğu için $3^{100} = 3^{64} \cdot 3^{32} \cdot 3^4 \equiv 4 \cdot 2 \cdot 4 = 32 \equiv 4 \pmod{7}$ buluruz; @ex:pc-powers-of-three içindeki gibi. Üssün ikilik tabandaki basamakları hangi karelerin çarpılacağını söyler.

::: algorithm alg:modpow (Kare al ve çarp)
1. girdi: $a \geq 0$, $k \geq 0$ ve $n \geq 2$ tam sayıları
2. $r = 1$ ve $s = a \bmod n$ olsun
3. $k > 0$ iken:
4. | $k$ tek sayıysa $r$ yerine $rs \bmod n$ yazın
5. | $s$ yerine $s^2 \bmod n$, $k$ yerine $\lfloor k/2 \rfloor$ yazın
6. $a^k \bmod n$ olan $r$ değerini döndürün
:::

::: lean alg:modpow
:::

Her adımda $r \cdot s^k \bmod n$ değişmeden kalır ve sonda $k = 0$ olur, dolayısıyla $r$ cevaptır. Döngü, $k$'nin her ikilik basamağı için bir kez çalışır; bu yüzden 600 basamaklı bir üs yaklaşık 2000 adım ister, $10^{600}$ adım değil. Go'da çarpımlar 64 bitten büyük olabilir, bu yüzden program her adım için 128 bitlik bir çarpım kullanır.

```go file=examples/F1/modpow/modpow.go region=modpow
// Pow returns a^k mod n for n >= 1. It reads the bits of k from the right:
// each step squares the power a^(2^i), and multiplies it into the result
// when bit i of k is 1. So it makes about 2 log2(k) multiplications.
func Pow(a, k, n uint64) uint64 {
    result := 1 % n
    a %= n
    for k > 0 {
        if k&1 == 1 {
            result = mulMod(result, a, n)
        }
        a = mulMod(a, a, n)
        k >>= 1
    }
    return result
}
```

::: pitfall pit:pc-fermat-converse
Fermat teoreminin karşıtı yanlıştır. $a^{n-1} \equiv 1 \pmod{n}$ ise $n$'nin asal olması gerekmez. $a = 2$ için en küçük durum $n = 341 = 11 \cdot 31$'dir ve burada $2^{340} \equiv 1 \pmod{341}$ olur. Daha kötüsü, $561 = 3 \cdot 11 \cdot 17$ sayısı, 561 ile aralarında asal olan her $a$ için $a^{560} \equiv 1 \pmod{561}$ sağlar. Bu tür sayılara Carmichael sayısı denir. Fermat teoremine dayanan bir test bir sayının bileşik olduğunu ispatlayabilir ama bir sayının asal olduğunu ispatlayamaz.
:::

::: check chk:pc-fermat
1. 4'ün 9 modülünde tersini bulun.
2. 12 modülünde hangi sınıfların tersi vardır? Her birinin tersi nedir?
3. $5^{100} \bmod 13$ değerini bulun.
4. $\varphi(15)$ değerini hesaplayın.
:::
