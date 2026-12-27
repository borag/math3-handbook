---
title: Çarpımsal grup
source: content/A5-galois-theory/05-finite-fields/03-ffld-cyclic.md
source_hash: "34c026f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ffld-order kısmındaki her örnekte bir eleman, sıfırdan farklı bütün elemanları kendi kuvvetleri olarak veriyordu. A3 bunun nedenini ispatladı: bir cismin çarpımsal grubunun her sonlu alt grubu devirlidir (@prop:fab-field-cyclic). Bu kısım, o olguyu bir hesaplama yöntemine dönüştürür.

## Grup devirlidir

::: definition def:ffld-generator (Üreteç ve ayrık logaritma)
$\mathbb{F}_q$ bir sonlu cisim olsun. $g^0, g^1, \dots, g^{q-2}$ kuvvetleri $\mathbb{F}_q^\times$ grubunun bütün elemanları olan bir $g$ elemanına **çarpımsal grubun üreteci** (generator of the multiplicative group) denir. Böyle bir $g$ ve $a \in \mathbb{F}_q^\times$ için, $0 \leq k < q - 1$ ve $g^k = a$ koşullarını sağlayan tek $k$ sayısına $a$'nın $g$ tabanına göre **sonlu cisimde ayrık logaritma**sı (discrete logarithm in a finite field) denir. Bunu, T1'in bir asal modülünde yaptığı gibi, $\operatorname{ind}_g(a)$ diye yazarız.
:::

::: lean def:ffld-generator
:::

::: proposition prop:ffld-generators (Çarpımsal grubun üreteçleri)
$q$ bir asal kuvveti olsun.

1. $\mathbb{F}_q^\times$ grubu, mertebesi $q - 1$ olan devirli bir gruptur.
2. $g$ bir üreteçse, $g^k$ elemanı ancak ve ancak $\gcd(k, q - 1) = 1$ ise bir üreteçtir. Yani $\varphi(q - 1)$ tane üreteç vardır; burada $\varphi$ Euler fonksiyonudur.
3. $a \neq 0$ elemanı ancak ve ancak $q - 1$'i bölen her $\ell$ asalı için $a^{(q-1)/\ell} \neq 1$ ise bir üreteçtir.
:::

::: proof
1. $\mathbb{F}_q^\times$, kendisinin sonlu bir alt grubudur, bu yüzden @prop:fab-field-cyclic gereğince devirlidir. $q - 1$ elemanı vardır.
2. Mertebesi $m$ olan ve $g$ ile üretilen devirli bir grupta $g^k$ elemanının mertebesi $m/\gcd(k, m)$'dir. Yani $g^k$'nin mertebesi ancak ve ancak $\gcd(k, m) = 1$ olduğunda $m$'dir ve $0 \leq k < m$ olan böyle $\varphi(m)$ tane $k$ vardır.
3. $m = q - 1$ olsun ve $d$, $a$'nın mertebesi olsun; $d$, $m$'yi böler. $d < m$ ise $m/d > 1$ sayısının bir $\ell$ asal çarpanı vardır ve $d$, $m/\ell$'yi böler. O zaman $a^{m/\ell} = 1$ olur. Tersine, bir $\ell$ için $a^{m/\ell} = 1$ ise $d \leq m/\ell < m$ olur.
:::

::: lean prop:ffld-generators
:::

Madde 3'teki test yalnızca $q - 1$'i bölen asallara ihtiyaç duyar ve her asal için tek bir kuvvet hesaplar. Rastgele bir eleman $\varphi(q - 1)/(q - 1)$ olasılıkla üreteçtir ve bu olasılık bu bölümdeki her cisim için en az $1/3$'tür. Bu yüzden elemanlar üzerindeki bir arama birkaç denemeden sonra biter.

::: algorithm alg:ffld-generator (Çarpımsal grubun bir üreteci)
1. $m = q - 1$ sayısını çarpanlarına ayırın ve farklı asallarını $\ell_1, \dots, \ell_r$ diye listeleyin
2. sıfırdan farklı her $a$ elemanı için sırayla:
3. | $i = 1, \dots, r$ için $a^{m/\ell_i} \neq 1$ ise: $a$'yı döndürün
:::

```go file=examples/A5/gf/gf.go region=generator
for _, l := range PrimeFactors(m) {
    if q.Pow(a, m/l).Equal(one) {
        return false // the order of a divides m/l
    }
}
return true
```

$\mathbb{F}_{11}$ için $m = 10 = 2 \cdot 5$'tir. 2 elemanı için $2^5 = 32 = -1$ ve $2^2 = 4$'tür, ikisi de 1'e eşit değildir, bu yüzden 2 bir üreteçtir. $\mathbb{F}_{16}$ için $m = 15 = 3 \cdot 5$'tir ve sonraki örnek $\alpha$'yı test eder.

## On altı elemanlı cisim

::: example ex:ffld-f16 (On altı elemanlı cismin bir üretecinin kuvvetleri)
$x^4 + x + 1$ dördüncü dereceden polinomu $\mathbb{F}_2$ üzerinde indirgenemezdir: kökü yoktur ve tek indirgenemez ikinci dereceden polinomun karesi olan $(x^2 + x + 1)^2 = x^4 + x^2 + 1$ de değildir. $\mathbb{F}_{16} = \mathbb{F}_2[x]/(x^4 + x + 1)$ içinde $x$'in sınıfı olan $\alpha$ için $\alpha^4 = \alpha + 1$'dir. O zaman $\alpha^3 \neq 1$ ve $\alpha^5 = \alpha^2 + \alpha \neq 1$ olduğundan, @prop:ffld-generators gereğince $\alpha$ bir üreteçtir. Kuvvetleri şunlardır:
$$ \begin{array}{c|l|c|l|c|l} k & \alpha^k & k & \alpha^k & k & \alpha^k \\ \hline 0 & 1 & 5 & \alpha^2 + \alpha & 10 & \alpha^2 + \alpha + 1 \\ 1 & \alpha & 6 & \alpha^3 + \alpha^2 & 11 & \alpha^3 + \alpha^2 + \alpha \\ 2 & \alpha^2 & 7 & \alpha^3 + \alpha + 1 & 12 & \alpha^3 + \alpha^2 + \alpha + 1 \\ 3 & \alpha^3 & 8 & \alpha^2 + 1 & 13 & \alpha^3 + \alpha^2 + 1 \\ 4 & \alpha + 1 & 9 & \alpha^3 + \alpha & 14 & \alpha^3 + 1 \end{array} $$
Her satır, bir öncekinin $\alpha$ ile çarpılıp $\alpha^4$ yerine $\alpha + 1$ yazılmasıyla bulunur. Üreteçler $\gcd(k, 15) = 1$ olan $\alpha^k$ elemanlarıdır, yani $k = 1, 2, 4, 7, 8, 11, 13, 14$ ve bunlardan $\varphi(15) = 8$ tane vardır.
:::

Tablo bir ayrık logaritma tablosudur. $\alpha^2 + 1$ ile $\alpha^3 + \alpha$'yı çarpmak için logaritmalarını, 8 ve 9'u, okuyun, toplayarak $17 \equiv 2 \pmod{15}$ bulun ve $\alpha^2$ cevabını okuyun. Çarpımı açmak bunu doğrular: $(\alpha^2 + 1)(\alpha^3 + \alpha) = \alpha^5 + \alpha = \alpha^2$. @fig:ffld-cyclic içindeki resim on beş kuvveti bir çemberin çevresine dizer.

::: figure fig:ffld-cyclic {fig=a5-ffld-cyclic width=0.75}
$\mathbb{F}_{16}^\times$ grubunun on beş elemanı $\alpha^k$ bir çemberin çevresinde; her birinin katsayıları, sabit terim önce olmak üzere 4 bitlik bir vektör olarak yazılmış ve numaralar üstten başlayarak saat yönünde verilmiş. $\alpha$ ile çarpmak çemberi bir adım döndürür. Üçgen, mertebesi 3 olan alt grubu oluşturan $1$, $\alpha^5$ ve $\alpha^{10}$ elemanlarını birleştirir; bu alt grup 0 ile birlikte $\mathbb{F}_4$ alt cismidir.
:::

Verilen bir $a$ için $\operatorname{ind}_g(a)$ değerini bulmak, ayrık logaritma problemidir. $\mathbb{F}_{16}$ için tablo bunu hemen yanıtlar. $p$'nin yaklaşık 600 basamaklı olduğu bir asal cisim için hiçbir tablo hiçbir bilgisayara sığmaz ve hızlı bir yöntem bilinmez. Karakteristiği küçük olan $\mathbb{F}_{2^n}$ cisimleri çok daha zayıftır, bu yüzden T1'in Diffie-Hellman anahtar değişimi büyük asal cisimleri kullanır.

::: pitfall pit:ffld-generator-words (Cismin bir üreteci, grubun üreteci olmak zorunda değildir)
$\mathbb{F}_2[x]/(x^4 + x^3 + x^2 + x + 1)$ içinde $x$'in sınıfı olan $\beta$, polinom 4. dereceden indirgenemez olduğu için $\mathbb{F}_{16}$ cismini $\mathbb{F}_2$ üzerinde bir cisim olarak üretir. Ama $x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$ olduğundan $\beta^5 = 1$'dir. Yani $\beta$'nın mertebesi 5'tir ve $\mathbb{F}_{16}^\times$ grubunu üretmez. Kodlar üzerine kitaplar $\mathbb{F}_q^\times$ grubunun bir üretecine ilkel eleman der. Böyle bir eleman, Bölüm 4 anlamında da bir ilkel elemandır, ama karşıtı doğru değildir; $\beta$ bunu gösterir.
:::

::: check chk:ffld-cyclic
1. $\mathbb{F}_{9}^\times$ grubunun kaç üreteci vardır? @ex:ffld-f9 örneğini kullanarak bunları listeleyin.
2. @ex:ffld-f16 örneğindeki $\mathbb{F}_{16}$ içinde $\operatorname{ind}_\alpha(\alpha^3 + \alpha^2 + 1)$ değerini bulun ve $(\alpha^3 + 1)^{-1}$ elemanını hesaplayın.
3. $\alpha^6$, $\mathbb{F}_{16}^\times$ grubunun bir üreteci midir? Mertebesi kaçtır?
:::
