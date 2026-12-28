---
title: $p$ modülünde karekök bulmak
source: content/T1-elementary-number-theory/03-quadratic-residues/04-qres-roots.md
source_hash: "b325d94a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler ölçütü, $x^2 \equiv a \pmod p$ denkliğinin bir çözümü olduğunu söyler ama çözümün ne olduğunu söylemez. $x = 1, 2, \dots$ değerlerini denemek $p/2$ adıma kadar sürer; bu, 100 basamaklı bir asal için işe yaramaz. Bu kısım kökü yaklaşık $(\log_2 p)^2$ çarpmayla bulur.

## 4 modülünde 3 olan asallar

Asalların yarısı için tek bir kuvvet yeter.

::: proposition prop:qres-root-3-mod-4 (p = 3 mod 4 asalı modülünde kökler)
$p \equiv 3 \pmod 4$ bir asal ve $a$, $p$ modülünde bir karesel kalan olsun. Bu durumda $x = a^{(p+1)/4}$ sayısı $x^2 \equiv a \pmod p$ koşulunu sağlar.
:::

::: proof
$(p + 1)/4$ üssü bir tam sayıdır. Euler ölçütü gereğince $x^2 = a^{(p+1)/2} = a \cdot a^{(p-1)/2} \equiv a \cdot 1$ olur.
:::

::: lean prop:qres-root-3-mod-4
:::

23 modülünde $2$ bir kalandır, çünkü $23 \equiv 7 \pmod 8$. Bu durumda $x = 2^6 = 64 \equiv 18$ ve $18^2 = 324 = 14 \cdot 23 + 2$ olur. Öbür kök $-18 \equiv 5$'tir.

$p \equiv 1 \pmod 4$ için $(p + 1)/4$ üssü bir tam sayı değildir ve $a$'nın, bu tür bütün $p$'ler için işe yarayan tek bir kuvveti bilinmemektedir. Engel, $p - 1$ içindeki 2 çarpanıdır. Şöyle yazalım:
$$
p - 1 = 2^s q \quad \text{burada } q \text{ tek sayıdır}.
$$
$p \equiv 3 \pmod 4$ durumu $s = 1$ durumudur. $s$ ne kadar büyükse o kadar çok iş gerekir.

## Tonelli-Shanks algoritması

Fikir, karesi $a$ ile bir $t$ hatasının çarpımı olan bir $x$ tahminiyle başlayıp hatayı küçültmektir. $x = a^{(q+1)/2}$ ve $t = a^q$ alın. Bu durumda $x^2 = a^{q+1} = a t$ olur. $t$ hatası bir anlamda 2'nin bir kuvvetidir: $t^{2^{s-1}} = a^{(p-1)/2} \equiv 1$, bu yüzden $t$'nin mertebesi 2'nin bir kuvvetidir. $t \equiv 1$ ise $x$ bir köktür. Değilse $x$'i bir $b$ tersinir elemanıyla, $t$'yi de $b^2$ ile çarparız. Bu $x^2 \equiv a t$ bağıntısını korur ve $b$ iyi seçilirse $t$'nin mertebesi düşer. $b$ tersinir elemanları bir $z$ karesel kalan olmayanından elde edilir. Bu yönteme **Tonelli-Shanks algoritması** (Tonelli-Shanks algorithm) denir.

::: algorithm alg:qres-sqrt (Tonelli-Shanks)
1. girdi: tek sayı olan bir $p$ asalı, bir $a$ kalanı, bir $z$ kalan olmayanı ve $q$ tek sayı olmak üzere $p - 1 = 2^s q$
2. hepsi $p$ modülünde olmak üzere $m = s$, $c = z^q$, $t = a^q$ ve $x = a^{(q+1)/2}$ olsun
3. $t \not\equiv 1$ olduğu sürece
4. | $t$'nin ardışık karelerini alarak $t^{2^i} \equiv 1$ koşulunu sağlayan en küçük $i \geq 1$ değerini bulun
5. | $b = c^{2^{m-i-1}}$ olsun
6. | $x$'in yerine $x b$, $c$'nin yerine $b^2$, $t$'nin yerine $t b^2$, $m$'nin yerine $i$ koyun
7. $x$'i döndürün
:::

::: theorem thm:qres-tonelli-shanks (Tonelli-Shanks algoritması doğrudur)
$p$ tek sayı olan bir asal ve $q$ tek sayı olmak üzere $p - 1 = 2^s q$ olsun; $a$, $p$ modülünde bir kalan ve $z$, $p$ modülünde bir kalan olmayan olsun. Bu durumda @alg:qres-sqrt döngünün en çok $s - 1$ turundan sonra durur ve $x^2 \equiv a \pmod p$ koşulunu sağlayan bir $x$ döndürür. Algoritma $p$ modülünde en çok $s^2 + 6 \log_2 p$ çarpma kullanır.
:::

::: proof
Her turun başında üç olgunun geçerli olduğunu gösteririz: (a) $x^2 \equiv a t$; (b) $c$'nin mertebesi $2^m$'dir; (c) $t$'nin mertebesi $2^{m-1}$'i böler.

Başlangıçta (a) yukarıda gösterildi. (b) için: Euler ölçütü gereğince $c^{2^{s-1}} = z^{(p-1)/2} \equiv -1$ ve $c^{2^s} = z^{p-1} \equiv 1$ olur, bu yüzden $c$'nin mertebesi tam olarak $2^s$'dir. (c) için: $t^{2^{s-1}} = a^{(p-1)/2} \equiv 1$.

Şimdi $t \not\equiv 1$ olan bir turu ele alalım. (c) gereğince $t$'nin mertebesi, $1 \leq i \leq m - 1$ olmak üzere $2^i$'dir; dolayısıyla 4. adım bu $i$'yi bulur ve $m - i - 1 \geq 0$ olur. (b) ve @prop:ord-order-of-power gereğince $b$'nin mertebesi $2^{i+1}$'dir, bu yüzden yeni $c = b^2$'nin mertebesi $2^i$'dir; bu, yeni $m = i$ için (b)'dir. Sonra (a) yine geçerlidir, çünkü $(x b)^2 = x^2 b^2 \equiv a \cdot t b^2$. (c) için: $t^{2^{i-1}}$ ve $(b^2)^{2^{i-1}}$ tersinir elemanlarının ikisinin de mertebesi 2'dir, bu yüzden ikisi de $\equiv -1$'dir, çünkü $x^2 \equiv 1$ denkliğinin 1'den başka tek kökü $-1$'dir. Böylece $(t b^2)^{2^{i-1}} \equiv (-1)(-1) = 1$ olur ve yeni $t$'nin mertebesi $2^{i-1}$'i böler.

$m$'nin değeri başlangıçta $s$'dir ve her turda en az 1 azalır. Bir tur için $m \geq 2$ gerekir, bu yüzden en çok $s - 1$ tur olur; döngü durduğunda $t \equiv 1$'dir ve (a) $x^2 \equiv a$ verir. Bir tur 4. adımda $i$, 5. adımda $m - i - 1$ kare alma ve üç çarpım, toplam $m + 2$ işlem tutar. Turlardaki $m$ değerleri $s$'den 2'ye kadar birbirinden farklı sayılardır, bu yüzden turların toplam maliyeti en çok $\sum_{m=2}^{s} (m + 2) = (s - 1)(s + 6)/2 \leq s^2$'dir. 2. adımdaki üç kuvvetin her biri, ardışık kare almayla en çok $2 \log_2 p$ çarpım tutar.
:::

::: example ex:qres-tonelli-41 (5'in 41 modülünde bir karekökü)
Burada $p - 1 = 40 = 2^3 \cdot 5$, yani $s = 3$ ve $q = 5$'tir. En küçük kalan olmayan $z = 3$'tür, çünkü $3^{20} = (3^4)^5 \equiv (-1)^5$. $c = 3^5 = 243 \equiv 38$, $t = 5^5 \equiv 9$ ve $x = 5^3 = 125 \equiv 2$ ile başlayın. Gerçekten de $x^2 = 4 \equiv 5 \cdot 9 = 45$. Turlar @fig:qres-tonelli içindeki resimde görülür. 1. turda $t = 9$'un mertebesi 4'tür, yani $i = 2$, $b = c = 38$ olur ve $x = 2 \cdot 38 \equiv 35$, $c = 38^2 \equiv 9$, $t = 9 \cdot 9 \equiv 40$ elde edilir. 2. turda $t \equiv -1$'in mertebesi 2'dir, yani $i = 1$, $b = c = 9$, $x = 35 \cdot 9 = 315 \equiv 28$ ve $t = 40 \cdot 81 \equiv 1$ olur. Demek ki $x = 28$'dir ve gerçekten de $28^2 = 784 = 19 \cdot 41 + 5$.
:::

::: figure fig:qres-tonelli {fig=t1-qres-tonelli width=0.95}
$x^2 \equiv 5 \pmod{41}$ için Tonelli-Shanks algoritmasının turları. Her tur $x$'i $b$ ile, $t$'yi $b^2$ ile çarpar; $t$ hatasının mertebesi 4'ten 2'ye, sonra 1'e düşer.
:::

`qres` paketi algoritmayı, $p \equiv 3 \pmod 4$ için @prop:qres-root-3-mod-4 önermesindeki kısa yolla ve $z$ olarak en küçük kalan olmayanı alarak uygular. Testler, 2000'den küçük her asal modülünde her kalan için kökü kontrol eder.

```go file=examples/T1/qres/qres.go region=sqrt
    if p%4 == 3 {
        return modarith.PowMod(a, (p+1)/4, p), true
    }
    q, m := p-1, 0
    for q%2 == 0 {
        q /= 2
        m++ // p - 1 = 2^m q with q odd
    }
    c := modarith.PowMod(LeastNonresidue(p), q, p) // order 2^m
    t := modarith.PowMod(a, q, p)                  // the error
    x := modarith.PowMod(a, (q+1)/2, p)            // x^2 ≡ a t
    for t != 1 {
        i, u := 0, t
        for u != 1 {
            u = modarith.MulMod(u, u, p)
            i++ // t has order 2^i, and i < m
        }
        b := c
        for j := 0; j < m-i-1; j++ {
            b = modarith.MulMod(b, b, p) // b has order 2^(i+1)
        }
        x = modarith.MulMod(x, b, p)
        c = modarith.MulMod(b, b, p) // order 2^i
        t = modarith.MulMod(t, c, p) // order below 2^i
        m = i
    }
    return x, true
```

## Kalan olmayan

Algoritma bir $z$ kalan olmayanına ihtiyaç duyar. Tersinir elemanların yarısı kalan olmayandır, bu yüzden rastgele bir $z$, $1/2$ olasılıkla kalan olmayandır ve Euler ölçütü bunu test eder. Ortalama iki deneme yeter. Ama Aralık 2026 itibarıyla, her asal için kalan olmayan bir sayıyı $\log p$'ye göre polinom zamanda ve rastgelelik kullanmadan bulan bir yöntemin hakem değerlendirmesinden geçmiş bir ispatı yoktur. OpenAI'ın 4 Ekim 2026 tarihli bir ön baskısı, polinomların $p$ modülündeki çarpanları için böyle bir yöntem verdiğini öne sürüyor [@openai2026s]. Bu yöntem kalan olmayan bir sayı da verirdi: $-1$'in bir karekökünü, sonra o kökün bir karekökünü alın ve karekök kalmayana kadar böyle devam edin. Bu bölüm ön baskıyı kullanmaz. @prop:qres-least-nonresidue gereğince $z = 2, 3, \dots$ araması $\sqrt p + 1$'den önce durur; bu da büyük $p$ için fazlasıyla yavaştır. Genelleştirilmiş Riemann hipotezi doğruysa en küçük kalan olmayan $2 (\ln p)^2$'den küçüktür [@bach1990] ve arama hızlıdır. $p \equiv 3$ ya da $5 \pmod 8$ için, @thm:qres-supplements gereğince $z = 2$ işe yarar.

Michele Cipolla 1903'te başka bir yöntem verdi. $t^2 - a$ bir kalan olmayan olacak biçimde bir $t$ seçin ve karmaşık sayılarda olduğu gibi, $\omega^2 = t^2 - a$ olmak üzere $u + v\omega$ ikilileriyle hesap yapın. Bu durumda $(t + \omega)^{(p+1)/2} \equiv x$, $a$'nın bir köküdür. Bu yöntemin maliyeti $s$ ile büyümez, ama o da bir kalan olmayana ihtiyaç duyar.

::: check chk:qres-roots
1. @prop:qres-root-3-mod-4 ile 3'ün 23 modülünde bir karekökünü bulun.
2. $p = 17$ için $s$'yi ve $q$'yu bulun. Tonelli-Shanks algoritması en çok kaç tura ihtiyaç duyabilir?
3. $z$ bir kalan ise algoritma neden işlemez? $c$'nin mertebesine bakın.
:::
