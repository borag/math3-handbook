---
title: Polinom denklikleri ve Lagrange teoremi
source: content/T1-elementary-number-theory/01-integers-mod-n/05-zn-lagrange.md
source_hash: "5e738d89"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek sayılar üzerinde $d$ dereceli bir polinomun en çok $d$ kökü vardır. Bir asal modülünde de aynı sınır geçerlidir ve bu basit olgunun güçlü sonuçları vardır. Bileşik bir sayı modülünde ise sınır geçersizdir.

::: definition def:zn-polynomial-congruence (Polinom denkliği)
$n \geq 2$ olsun ve $f(x) = c_d x^d + \dots + c_1 x + c_0$ tam sayı katsayılı olsun. $f(x) \equiv 0 \pmod n$ biçimindeki bir denkliğe **polinom denkliği** (polynomial congruence) denir. Bu denkliğin $n$ modülündeki kökleri, $\mathbb{Z}/n\mathbb{Z}$'nin $f(x) = 0$ koşulunu sağlayan $x$ sınıflarıdır. $f$'nin $n$ modülündeki derecesi, $n \nmid c_k$ koşulunu sağlayan en büyük $k$ sayısıdır.
:::

::: lean def:zn-polynomial-congruence
:::

$n$ modülündeki derece, polinomun derecesinden küçük olabilir: $6x^2 + x + 1$ polinomunun 3 modülünde de 2 modülünde de derecesi 1'dir. $f(a) \equiv 0$ ve $a \equiv a'$ ise @prop:pc-congruence-arithmetic gereğince $f(a') \equiv 0$ olur; demek ki kökler sınıflardır ve onları $\mathbb{Z}/n\mathbb{Z}$ içinde sayarız.

## Bir asal modülünde en çok d kök

::: theorem thm:zn-lagrange (Polinom denklikleri için Lagrange teoremi)
$p$ bir asal olsun ve $f$ tam sayı katsayılı ve $p$ modülündeki derecesi $d \geq 0$ olan bir polinom olsun. O zaman $f(x) \equiv 0 \pmod p$ denkliğinin $p$ modülünde en çok $d$ kökü vardır.
:::

::: proof
Katsayıları $p$'nin katı olan terimleri atın. Bu, $f$'nin $p$ modülündeki hiçbir değerini değiştirmez, dolayısıyla $p \nmid c_d$ varsayabiliriz. $d$ üzerinden tümevarım kullanırız. $d = 0$ için $p \nmid c_0$ olmak üzere $f = c_0$ polinomunun kökü yoktur. $d \geq 1$ olsun ve $a$ bir kök olsun; hiç kök yoksa işimiz biter. $x - a$ ile uzun bölme şunu verir:
$$ f(x) = (x - a) g(x) + f(a) , $$
burada $g$ tam sayı katsayılıdır ve baş katsayısı $c_d$'dir, bu yüzden $g$'nin $p$ modülündeki derecesi $d - 1$'dir. $b$ herhangi bir kök olsun. O zaman $(b - a) g(b) \equiv f(b) - f(a) \equiv 0 \pmod p$ olur. $p$ modülünde sıfır bölen yoktur, dolayısıyla $b \equiv a$ ya da $g(b) \equiv 0$ olur. Tümevarım varsayımı gereğince $g$'nin en çok $d - 1$ kökü vardır, bu yüzden $f$'nin en çok $d$ kökü vardır.
:::

::: lean thm:zn-lagrange
:::

Bu sonuca **polinom denklikleri için Lagrange teoremi** (Lagrange's theorem on polynomial congruences) denir. İspat $p$ hakkında tek bir olgu kullandı: sıfırdan farklı iki sınıfın çarpımı 0 değildir. Bu olgu bileşik $n$ için geçersizdir, teorem de öyle. 8 modülünde $x^2 \equiv 1$ denkliğinin dört kökü vardır, 1, 3, 5 ve 7; çünkü $(x - 1)(x + 1)$ iki çift sayının çarpımıdır ve bunlardan biri 4'ün katıdır. @fig:zn-squares-mod-8 içindeki resim bunu $p = 7$ ile karşılaştırır.

::: figure fig:zn-squares-mod-8 {fig=t1-zn-squares-mod-8 width=0.9}
Bütün $x$ sınıfları için $x^2$ kareleri. (a) 7 modülünde, @thm:zn-lagrange teoreminin 2. derece için izin verdiği gibi, yalnızca 1 ile 6'nın karesi 1'dir (mavi). (b) 8 modülünde 1, 3, 5 ve 7 sınıflarının dördünün de karesi 1'dir.
:::

Fermat teoremi, $1, \dots, p - 1$ olmak üzere $p - 1$ sınıfın her birinin $x^{p-1} - 1$ polinomunun bir kökü olduğunu söyler. Lagrange teoremi de bu polinomun $p$ modülünde çarpanlara ayrılışını verir.

::: proposition prop:zn-fermat-factor ($x^{p-1} - 1$ polinomunu çarpanlara ayırmak)
$p$ bir asal olsun. Şu polinomun her katsayısı $p$'nin bir katıdır:
$$ h(x) = x^{p-1} - 1 - (x - 1)(x - 2) \cdots (x - (p - 1)) $$
:::

::: proof
$x^{p-1}$ terimleri birbirini götürür, dolayısıyla $h$'nin derecesi en çok $p - 2$'dir. $1 \leq k \leq p - 1$ koşulunu sağlayan her $k$, $h$'nin $p$ modülünde bir köküdür, çünkü $k^{p-1} \equiv 1$ (@thm:fermat-little) ve çarpımda $k - k = 0$ çarpanı vardır. $h$'nin bir katsayısı $p$'nin katı olmasaydı, $h$'nin $p$ modülünde derecesi en çok $p - 2$ olur ve $p - 1$ kökü bulunurdu; bu, @thm:zn-lagrange ile çelişir.
:::

## Wilson teoremi

@prop:zn-fermat-factor önermesindeki sabit terimleri karşılaştırın: $-1 \equiv (-1)^{p-1} (p - 1)! \pmod p$. Tek sayı olan $p$ için $(-1)^{p-1} = 1$ olur, $p = 2$ için de iki taraf da tek sayıdır. Böylece, karşıtıyla birlikte, **Wilson teoremi** (Wilson's theorem) elde edilir.

::: theorem thm:zn-wilson (Wilson teoremi)
Bir $n \geq 2$ tam sayısı ancak ve ancak $(n - 1)! \equiv -1 \pmod n$ ise asaldır.
:::

::: proof
Asal $n$ için teorem, yukarıdaki gibi @prop:zn-fermat-factor önermesinden çıkar. İkinci bir ispat şudur; @fig:zn-wilson-pairs içindeki resim onu $p = 13$ için gösterir. $p$ modülündeki her tersinir elemanı tersiyle eşleyin. Bir tersinir eleman $a^2 \equiv 1$ olduğunda, yani $p \mid (a - 1)(a + 1)$ olduğunda kendi kendisinin tersidir; bu yalnızca $a \equiv 1$ ve $a \equiv -1$ için olur. Diğer tersinir elemanlar, çarpımı 1 olan çiftlere ayrılır. Dolayısıyla $1, \dots, p - 1$ tersinir elemanlarının hepsinin çarpımı $1 \cdot (-1) = -1$'dir.

Karşıtı için $n$ bileşik olsun: $1 < a < n$ olmak üzere $n = ab$. O zaman $a \leq n - 1$ olur, bu yüzden $a$, $(n - 1)!$ sayısını böler. $(n - 1)! \equiv -1 \pmod n$ olsaydı $a$, $(n - 1)! + 1$ sayısını da bölerdi ve böylece $a \mid 1$ olurdu. Bu yanlıştır, dolayısıyla $(n - 1)! \not\equiv -1$ olur.
:::

::: lean thm:zn-wilson
:::

::: figure fig:zn-wilson-pairs {fig=t1-zn-wilson-pairs width=0.45}
13 modülündeki tersinir elemanlar bir saat üzerinde; birbirinin tersi olan her ikili bir kirişle birleştirilmiştir: $2 \cdot 7$, $3 \cdot 9$, $4 \cdot 10$, $5 \cdot 8$ ve $6 \cdot 11$ çarpımları 13 modülünde $1$'dir. Yalnızca 1 ve 12 (turuncu halkalar) kendi kendilerinin tersidir. Böylece $12! \equiv 1 \cdot 12 \equiv -1 \pmod{13}$ olur.
:::

Wilson teoremi bir asallık testidir, ama yavaş bir testtir. $(n - 1)!$ sayısını $n$ modülünde hesaplamak $n - 2$ çarpma gerektirir; bu, deneme bölmesinin gerektirdiğinden çok daha fazladır. Bölüm 11, yüz basamaklı bir tam sayı üzerinde her deneme için yaklaşık bin çarpma gerektiren testler verir.

::: example ex:zn-wilson-composite ($n = 9$ için karşıt)
$8! = 40\,320 = 4480 \cdot 9$, dolayısıyla $8! \equiv 0 \pmod 9$ olur, $-1$ olmaz. Aslında 4 dışındaki her bileşik $n$ için $(n - 1)! \equiv 0 \pmod n$ olur; $n = 4$ için ise $3! = 6 \equiv 2 \pmod 4$'tür.
:::

::: check chk:zn-lagrange
1. $x^2 + x \equiv 0$ denkliğinin 7 modülünde ve 6 modülünde kaç kökü vardır?
2. $16! \bmod 17$ ve $15! \bmod 17$ değerlerini bulun.
3. Derecesi 3 olduğu hâlde $x^3 \equiv x \pmod 6$ denkliği neden altı sınıfın hepsi için sağlanır?
:::
