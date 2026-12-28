---
title: Tersinir elemanlar
source: content/T1-elementary-number-theory/01-integers-mod-n/02-zn-units.md
source_hash: "8ebc926d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tersi olan sınıflar, bölme yapabildiğimiz sınıflardır. Bunlar bu cildin merkezindedir: Bölüm 2'deki ilkel kökler, Bölüm 3 ve 4'teki karesel kalanlar ve Bölüm 11'deki RSA hep bu sınıfların arasında yaşar.

::: definition def:zn-unit ($n$ modülünde tersinir eleman)
$n \geq 2$ olsun. $\mathbb{Z}/n\mathbb{Z}$'nin bir $a$ sınıfı için $ab = 1$ koşulunu sağlayan bir $b$ sınıfı varsa, $a$'ya $n$ modülünde bir **tersinir eleman** (unit) denir. Tersinir elemanların kümesi $(\mathbb{Z}/n\mathbb{Z})^{\times}$ ile gösterilir.
:::

::: lean def:zn-unit
:::

@prop:inverse-mod-n gereğince bir tersinir elemanın tek bir tersi vardır; bu tersi $a^{-1}$ ile gösteririz. F1 hangi sınıfların tersinir eleman olduğunu bulmuştu. Sonucu yeni dille yeniden ifade edelim.

::: proposition prop:zn-unit-iff-coprime (Tersinir elemanlar ve en büyük ortak bölen)
$n \geq 2$ olsun. Bir $a$ sınıfı, ancak ve ancak $\gcd(a, n) = 1$ ise $n$ modülünde bir tersinir elemandır. $\mathbb{Z}/n\mathbb{Z}$'nin sıfırdan farklı her sınıfı ya bir tersinir eleman ya da bir sıfır bölendir; ikisi birden olamaz. Dolayısıyla $(\mathbb{Z}/n\mathbb{Z})^{\times}$ kümesinin $\varphi(n)$ elemanı vardır.
:::

::: proof
İlk iddia @prop:inverse-mod-n önermesidir. İkinci iddia, $\gcd(a, n)$ ya 1'e eşit ya da 1'den büyük olduğundan, bundan ve @prop:zn-zero-divisor-gcd önermesinden çıkar. $n$ ile aralarında asal olan sınıflar, @def:euler-phi tanımında sayılan $\varphi(n)$ sayının sınıflarıdır.
:::

::: lean prop:zn-unit-iff-coprime
:::

Buna göre bir $p$ asalı için $\mathbb{Z}/p\mathbb{Z}$'nin $1, \dots, p - 1$ olmak üzere $p - 1$ tersinir elemanı vardır ve sıfırdan farklı her sınıfa bölme yapılabilir. 20 modülünde $\varphi(20) = 8$ tersinir eleman vardır. @fig:zn-units-clock içindeki resim her birini tersine bağlar.

::: figure fig:zn-units-clock {fig=t1-zn-units-clock width=0.45}
20 modülündeki sınıflar bir saat üzerinde. Sekiz tersinir eleman (mavi), 20 ile aralarında asal olan sınıflardır. Bir kiriş her tersinir elemanı tersine bağlar: $3 \cdot 7 = 21$ ve $13 \cdot 17 = 221$ sayıları 20 modülünde $1$'dir. 1, 9, 11 ve 19 tersinir elemanları (halkalar) kendi kendilerinin tersidir.
:::

::: proposition prop:zn-units-closed (Tersinir elemanların çarpımları)
$n \geq 2$ olsun. $a$ ve $b$, $n$ modülünde tersinir elemanlarsa $ab$ ve $a^{-1}$ de tersinir elemandır; ayrıca $(ab)^{-1} = a^{-1} b^{-1}$ ve $(a^{-1})^{-1} = a$ olur.
:::

::: proof
Çarpma değişmeli ve birleşmeli olduğundan $(ab)(a^{-1} b^{-1}) = (a a^{-1})(b b^{-1}) = 1$ olur. $a^{-1} a = 1$ eşitliği de $a$'nın $a^{-1}$'in bir tersi olduğunu söyler.
:::

::: lean prop:zn-units-closed
:::

## İndirgenmiş kalan sistemleri

F1, Euler teoreminin ispatında (@prop:euler-theorem) $n$ ile aralarında asal olan sayıları $a$ ile çarpmıştı. Bu kümenin bir adı vardır.

::: definition def:zn-reduced-system (İndirgenmiş kalan sistemi)
$n \geq 2$ olsun. $\varphi(n)$ tam sayıdan oluşan bir küme, $n$ modülünde tersinir eleman olan her sınıftan tek bir tam sayı içeriyorsa, bu kümeye $n$ modülünde bir **indirgenmiş kalan sistemi** (reduced residue system) denir.
:::

::: lean def:zn-reduced-system
:::

12 modülünde $\{1, 5, 7, 11\}$ bir indirgenmiş kalan sistemidir, $\{1, 5, -5, -1\}$ de öyledir. Bir $p$ asalı modülünde $1, 2, \dots, p - 1$ sayıları bir indirgenmiş kalan sistemi oluşturur. $\{r_1, \dots, r_n\}$ bir tam kalan sistemi ise, bu kümenin $n$ ile aralarında asal olan elemanları bir indirgenmiş kalan sistemi oluşturur.

::: proposition prop:zn-reduced-scale (İndirgenmiş kalan sistemini çarpmak)
$m = \varphi(n)$ olmak üzere $\{r_1, \dots, r_m\}$ kümesi $n$ modülünde bir indirgenmiş kalan sistemi ve $a$, $n$ modülünde bir tersinir eleman olsun. O zaman $\{a r_1, \dots, a r_m\}$ kümesi $n$ modülünde bir indirgenmiş kalan sistemidir.
:::

::: proof
@prop:zn-units-closed gereğince her $a r_i$ bir tersinir elemandır. $a r_i \equiv a r_j$ ise $a^{-1}$ ile çarparak $r_i \equiv r_j$ elde ederiz, dolayısıyla $i = j$ olur. Demek ki bu $m$ sayı $m$ farklı tersinir eleman sınıfında yer alır ve yalnızca $m$ tane tersinir eleman sınıfı vardır.
:::

Euler teoreminin ispatının özü budur: $a r_i \equiv r_{\sigma(i)}$ biçimindeki $m$ denkliği taraf tarafa çarpın ve tersinir eleman olan $r_1 \cdots r_m$ çarpımını sadeleştirerek $a^{\varphi(n)} \equiv 1 \pmod n$ elde edin. Başka bir deyişle $x \mapsto ax$ dönüşümü tersinir elemanları permüte eder. @fig:zn-opening içindeki resimde tersinir elemanların satırları bunu $n = 12$ için gösterir.

::: example ex:zn-reduce-exponent (Üssü küçültmek)
$7^{2026} \bmod 30$ değerini bulun. $\gcd(7, 30) = 1$ ve $\varphi(30) = 8$ olduğundan Euler teoremi $7^8 \equiv 1$ verir. $2026 = 8 \cdot 253 + 2$ olduğundan $7^{2026} = (7^8)^{253} \cdot 7^2 \equiv 49 \equiv 19 \pmod{30}$ bulunur.
:::

Euler teoremi $a^{\varphi(n)} \equiv 1$ verir, ama çoğu zaman daha küçük bir üs de yeterlidir. 12 modülünde $\varphi(12) = 4$ olmasına rağmen her tersinir eleman $a^2 = 1$ eşitliğini sağlar. Her $a$ için böyle en küçük üs $a$'nın mertebesidir; Bölüm 2'nin konusu budur.

::: check chk:zn-units
1. 18 modülündeki tersinir elemanları listeleyin ve her birini tersiyle eşleyin.
2. @fig:zn-units-clock içindeki resim yardımıyla 13'ün 20 modülündeki tersini bulun ve kontrol edin.
3. $11^{1001} \bmod 24$ değerini bulun.
:::
