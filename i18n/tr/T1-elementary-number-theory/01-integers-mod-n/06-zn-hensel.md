---
title: Asal kuvvetlerine yükseltme
source: content/T1-elementary-number-theory/01-integers-mod-n/06-zn-hensel.md
source_hash: "7cd9a454"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:zn-root-count gereğince $f$'nin $n$ modülündeki kökleri, $n$'deki $p^k$ asal kuvvetleri modülündeki köklerden gelir. Bu kısım bu kökleri, $p$ modülündeki köklerden başlayıp $p$'nin kuvvetlerini birer birer artırarak bulur.

## Bir adım yukarı

$x^2 \equiv 2 \pmod 7$ denkliğini alın. Kökleri 3 ve 4'tür, çünkü $9 = 7 + 2$ ve $16 = 14 + 2$. 49 modülündeki bir kök 7 modülünde de bir kök olmalıdır, bu yüzden $3 + 7t$ ya da $4 + 7t$ biçimindedir. $3 + 7t$'yi deneyin:
$$ (3 + 7t)^2 - 2 = 7 + 42t + 49t^2 \equiv 7(1 + 6t) \pmod{49} . $$
Bu ifade ancak ve ancak $1 + 6t \equiv 0 \pmod 7$, yani $t \equiv 1$ ise 49 modülünde 0'dır. Demek ki 10, 49 modülünde bir köktür; gerçekten de $100 - 2 = 98 = 2 \cdot 49$. $t$ üzerindeki koşul doğrusaldı ve katsayısı olan 6, $2x$ türevinin $x = 3$ noktasındaki değeriydi. Bu genel olarak da böyledir.

Tam sayı katsayılı bir $f(x) = \sum c_k x^k$ polinomunun türevi $f'(x) = \sum k c_k x^{k-1}$'dir; bunun katsayıları da tam sayıdır. $a$ ve $h$ tam sayıları için binom teoremi şunu verir:
$$ f(a + h) = f(a) + h f'(a) + h^2 g(a, h) , $$
burada $g$, $a$ ve $h$ değişkenlerine göre tam sayı katsayılı bir polinomdur. Hiç bölme gerekmez, bu yüzden formül her $n$ modülünde geçerlidir.

::: theorem thm:zn-hensel (Hensel yükseltmesi)
$p$ bir asal, $f$ tam sayı katsayılı bir polinom ve $j \geq 1$ olsun; $f(a) \equiv 0 \pmod{p^j}$ ve $p \nmid f'(a)$ olsun. O zaman $0 \leq t < p$ olmak üzere $a + t p^j$ biçimindeki $p$ sınıftan tek bir tanesi $f$'nin $p^{j+1}$ modülünde bir köküdür. Bu sınıf için şu sağlanır:
$$ t \equiv -\frac{f(a)}{p^j} \cdot f'(a)^{-1} \pmod p . $$
Dolayısıyla $p$ modülünde $p \nmid f'(a)$ koşulunu sağlayan her $a$ kökü, her $k \geq 1$ için $p^k$ modülündeki tek bir köke denktir.
:::

::: proof
$f(a) = c p^j$ yazın ve $h = t p^j$ alın. $2j \geq j + 1$ olduğundan $p^{j+1}$, $h^2$'yi böler ve yukarıdaki formül şunu verir:
$$ f(a + t p^j) \equiv p^j (c + t f'(a)) \pmod{p^{j+1}} . $$
Bu ifade ancak ve ancak $c + t f'(a) \equiv 0 \pmod p$ ise 0'dır. $f'(a)$, $p$ modülünde bir tersinir eleman olduğundan @thm:zn-linear-congruence gereğince $p$ modülünde tek bir $t$ vardır; bu, teoremin ifadesindeki $t$'dir. Yeni $a + t p^j$ kökü için $f'(a + t p^j) \equiv f'(a) \not\equiv 0 \pmod p$ olur, bu yüzden adım $j = 1$'den $j = k - 1$'e kadar tekrarlanabilir. $p$ modülünde $a$'ya denk olan, $p^k$ modülündeki bir kök, $j < k$ olan her $p^j$ modülünde bir köke indirgenir; bu yüzden bu kök, adımların ürettiği köktür.
:::

Bu adıma **Hensel yükseltmesi** (Hensel lifting) denir. $p \nmid f'(a)$ koşulunu sağlayan bir $a$ kökü, $p$ modülünde basit bir köktür. Teorem, basit bir kökün $p$'nin her kuvveti modülünde tek bir köke yükseldiğini söyler. Teoremin $p$-adik sayılar için olan biçimine Hensel lemması denir.

::: algorithm alg:zn-hensel (Basit bir kökü yükseltmek)
1. girdi: $f$, bir $p$ asalı, $f$'nin $p$ modülünde $p \nmid f'(a)$ koşulunu sağlayan bir $a$ kökü ve $k \geq 1$
2. $u$, $f'(a)$'nın $p$ modülündeki tersi olsun ve $q = p$ olsun
3. $k - 1$ kez tekrarlayın:
4. | $c = f(a)/q$ olsun, $p$ modülünde hesaplanmış olarak
5. | $a$'yı $a + q \cdot (-c u \bmod p)$ ile, $q$'yu $qp$ ile değiştirin
6. $a$'yı döndürün: $f$'nin $p^k$ modülündeki, $p$ modülünde verilen $a$'ya denk olan kökü
:::

Algoritma $u$'yu sabit tutar, çünkü $f'$'nün yeni kökteki değeri $p$ modülünde $f'(a)$'dır. Go paketinde ters, @sec:zn-computing kısmındaki `Inverse` ile bulunur ve `Eval`, $f(a)$'yı $pq$ modülünde hesaplar.

```go file=examples/T1/modarith/modarith.go region=hensel
    q := p // a is a root of f modulo q = p^j
    for j := 1; j < k; j++ {
        c := Eval(f, a, q*p) / q // f(a) ≡ c·q (mod pq)
        t := MulMod(p-c, u, p)   // t ≡ -c / f'(a) (mod p)
        a += t * q               // a root modulo pq
        q *= p
    }
    return a, true
```

::: example ex:zn-hensel-two (2'nin $7^4$ modülündeki karekökleri)
$f(x) = x^2 - 2$ ve $a = 3$ için $f'(3) = 6 \equiv -1$ olur, bu yüzden $u = -1$ ve $t \equiv c$'dir. Birinci adım: $c = 7/7 = 1$, yani $a = 3 + 7 = 10$. İkinci adım: $f(10) = 98 = 2 \cdot 49$, yani $a = 10 + 2 \cdot 49 = 108$. Üçüncü adım: $f(108) = 11\,662 = 34 \cdot 343$ ve $34 \equiv 6$, yani $a = 108 + 6 \cdot 343 = 2166$. Gerçekten de $2166^2 - 2 = 1954 \cdot 2401$. 7 tabanında kökler $(3)_7$, $(13)_7$, $(213)_7$ ve $(6213)_7$ biçimindedir: @fig:zn-hensel-tree içindeki resmin gösterdiği gibi her adım sola bir basamak ekler.
:::

::: figure fig:zn-hensel-tree {fig=t1-zn-hensel-tree width=0.9}
$x^2 \equiv 2$ denkliğinin $7$, $7^2$, $7^3$ ve $7^4$ modülündeki kökleri, 7 tabanında. $7^j$ modülündeki her kökün $7^{j+1}$ modülünde, yeni bir basamakla bulunan tek bir çocuğu vardır. 3 kökü 10, 108 ve 2166'ya, 4 kökü ise 39, 235 ve 235'e büyür; sonuncusunun yeni basamağı 0'dır. $7^k$ modülündeki iki kökün toplamı $7^k$'dir.
:::

## Türev sıfır olduğunda

$p \mid f'(a)$ ise ispat, her $t$ için $f(a + t p^j) \equiv f(a) \pmod{p^{j+1}}$ olduğunu gösterir. Dolayısıyla ya $p^{j+1} \mid f(a)$ ise $a + t p^j$ biçimindeki $p$ sınıfın hepsi $p^{j+1}$ modülünde köktür ya da hiçbiri kök değildir. Kökler çoğalabilir ya da yok olabilir.

::: example ex:zn-hensel-singular (1'in 16 modülündeki karekökleri)
$f(x) = x^2 - 1$ ve $p = 2$ için $f'(x) = 2x$ her zaman çifttir. 8 modülünde kökler 1, 3, 5 ve 7'dir. $f(1) = 0$ ve $f(7) = 48$ sayıları 16'nın katı olduğundan 1 ve 7 kökleri 16 modülünde $1, 9$ ve $7, 15$ köklerini verir. $f(3) = 8$ ve $f(5) = 24$ ise 16'nın katı olmadığından 3 ve 5 kökleri hiçbir kök vermez. Böylece $x^2 \equiv 1 \pmod{16}$ denkliğinin yine dört kökü vardır: 1, 7, 9 ve 15.
:::

Artık $x^2 \equiv 1$ denkliğinin köklerini sayabiliriz. Tek sayı olan bir $p$ asalı için $f'(\pm 1) = \pm 2$ olduğundan $\pm 1$ kökleri basittir, bu yüzden her $p^k$ modülünde iki kök vardır. $2^k$ modülünde $k = 1$, $k = 2$ ve $k \geq 3$ için sırasıyla 1, 2 ve 4 kök vardır (@exr:zn-square-roots-of-one). @prop:zn-root-count gereğince $N(n)$, 2'nin bir kuvvetidir; @fig:zn-root-counts içindeki resim $n \leq 100$ için değerleri gösterir.

::: figure fig:zn-root-counts {fig=t1-zn-root-counts width=0.95}
$2 \leq n \leq 100$ için $x^2 \equiv 1 \pmod n$ denkliğinin kök sayısı $N(n)$. $n$'deki tek sayı olan her asal kuvveti sayıyı iki katına çıkarır, 2'nin $n$'deki kuvveti ise sayıyı 1, 2 ya da 4 ile çarpar. En büyük değer olan 8, şu $n$ değerlerinde görülür: 24, 40, 48, 56, 60, 72, 80, 84, 88 ve 96.
:::

::: check chk:zn-hensel
1. $x^2 + 1 \equiv 0 \pmod 5$ denkliğinin 2 kökünü 25 modülünde bir köke yükseltin.
2. $x^2 \equiv 1 \pmod{36}$ denkliğinin köklerini bulun.
3. Hensel yükseltmesi neden $x^2 \equiv 0 \pmod p$ denkliğinin 0 kökünden başlayamaz?
:::
