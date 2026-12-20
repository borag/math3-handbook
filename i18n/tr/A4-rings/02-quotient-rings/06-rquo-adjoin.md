---
title: Eski cisimlerden yeni cisimler
source: content/A4-rings/02-quotient-rings/06-rquo-adjoin.md
source_hash: "7b6c66d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir cisim üzerindeki bir polinomun o cisimde kökü olmayabilir. $x^2 + 1$ polinomunun gerçek kökü yoktur ve $x^2 + x + 1$ polinomunun $\mathbb{F}_2$ içinde kökü yoktur. Bölüm halkası kurulumu, polinomun bir kökünün bulunduğu daha büyük bir cisim kurar. Kök, $x$'in sınıfıdır. Bu kısım bu tür cisimleri kurar ve onlarda hesap yapar.

Bu kısım boyunca $F$ bir cisimdir. A2, Bölüm 5'ten hatırlayın: derecesi en az 1 olan bir $f \in F[x]$ polinomu, daha küçük dereceli iki polinomun çarpımı değilse [[irreducible-polynomial|indirgenemezdir]].

## F[x] halkasının hangi bölüm halkaları cisimdir

::: proposition prop:rquo-irreducible-maximal (İndirgenemez polinomlar cisim verir)
$f \in F[x]$ polinomunun derecesi $n \geq 1$ olsun. Aşağıdakiler denktir:

1. $f$ indirgenemezdir;
2. $(f)$, $F[x]$'in bir maksimal idealidir;
3. $F[x]/(f)$ bir cisimdir;
4. $F[x]/(f)$ bir tamlık bölgesidir.
:::

::: proof
@thm:rquo-prime-maximal gereğince 2. ve 3. maddeler denktir. Ayrıca her cisim bir tamlık bölgesidir.

$f$ indirgenemez olsun ve $g \notin (f)$ olsun. $f$'nin monik bir böleni ya $1$'dir ya da $f$'nin bir sabit katıdır. Bu yüzden $f$ ile $g$'nin en büyük ortak böleni $d$ (@def:minp-gcd), ya $1$'dir ya da $f$'nin baş katsayısına bölünmüş hâlidir. İkinci durum olamaz, çünkü $f$, $g$'yi bölmez. Yani $d = 1$'dir ve @prop:minp-bezout gereğince $F[x]$ içinde şu eşitliği sağlayan $s$ ve $t$ vardır:
$$ sf + tg = 1 . $$
$F[x]/(f)$ içinde $sf$'nin sınıfı sıfırdır, dolayısıyla $\bar t \bar g = \bar 1$ olur. Böylece sıfırdan farklı her sınıfın tersi vardır ve $F[x]/(f)$ bir cisimdir.

$f$ indirgenemez olmasın; örneğin $f = gh$ olsun ve $g$ ile $h$'nin dereceleri 1 ile $n - 1$ arasında olsun. $\bar g$ ve $\bar h$ sınıfları sıfırdan farklıdır, çünkü $f$, kendisinden küçük dereceli sıfırdan farklı bir polinomu bölmez. Ama $\bar g \bar h = \bar f = \bar 0$ olur. Yani $F[x]/(f)$ bir tamlık bölgesi değildir.
:::

::: lean prop:rquo-irreducible-maximal
:::

İspat aynı zamanda bir yöntemdir. $\bar g$'nin tersini bulmak için $f$ ve $g$ üzerinde [[extended-euclidean-algorithm|genişletilmiş Öklid algoritmasını]] çalıştırın ve $t$'yi okuyun.

## Kronecker kurulumu

::: theorem thm:rquo-adjoin-root (Kökü olan bir cisim)
$f \in F[x]$, derecesi $n$ olan indirgenemez bir polinom olsun. $K = F[x]/(f)$ olsun ve $\alpha = x + (f)$, $x$'in sınıfı olsun. O zaman:

1. $K$ bir cisimdir;
2. $F \to K$, $a \mapsto a + (f)$ dönüşümü birebir bir halka homomorfizmasıdır, yani $K$, $F$'nin bir kopyasını içerir;
3. $K$ içinde $f(\alpha) = 0$ olur;
4. $1, \alpha, \dots, \alpha^{n-1}$ elemanları $K$'nin $F$ üzerinde bir tabanını oluşturur, dolayısıyla $[K : F] = n$ olur.
:::

::: proof
1. Bu, @prop:rquo-irreducible-maximal önermesidir.
2. Dönüşüm, $F \to F[x]$ içerme dönüşümünün ardından bölüm dönüşümünün uygulanmasıdır, dolayısıyla bir halka homomorfizmasıdır. Tanım kümesi bir cisimdir ve $K$ sıfır halkası değildir, bu yüzden @prop:rng-hom-from-field gereğince birebirdir.
3. $\pi$ bölüm dönüşümü bir halka homomorfizmasıdır, dolayısıyla $f(\pi(x)) = \pi(f(x))$ olur. Yani $f(\alpha) = \overline{f} = \bar 0$.
4. Bu, @prop:quo-polys-mod-p önermesidir: $1, x, \dots, x^{n-1}$ sınıfları $F[x]/(f)$'nin bir tabanını oluşturur.
:::

::: lean thm:rquo-adjoin-root
:::

$F$'yi $K$ içindeki kopyasıyla özdeşleştirir ve $K = F(\alpha)$ yazarız. $\alpha$ sınıfına $f$'nin bir **eklenen kök**ü (adjoined root) denir. $K$'nin her elemanı, $F$ içindeki $a_i$ katsayılarının tek bir seçimiyle $a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1}$ biçiminde yazılır. İki elemanı çarpmak için onları $\alpha$'nın polinomları olarak çarpın, sonra $f(\alpha) = 0$ kuralıyla indirgeyin. $n$ sayısı, $K$'nin $F$ üzerindeki [[extension-degree|derecesidir]].

::: corollary cor:rquo-root-exists (Her polinomun bir yerde kökü vardır)
$g \in F[x]$ polinomunun derecesi en az 1 olsun. O zaman $F$'yi içeren ve içinde $g$'nin bir kökü bulunan bir $K$ cismi vardır.
:::

::: proof
$g$'nin indirgenemez bir $f$ çarpanı vardır: $g$'nin, derecesi $\geq 1$ olan çarpanları arasından derecesi en küçük olan birini alın. O zaman @thm:rquo-adjoin-root gereğince $f$'nin $K = F[x]/(f)$ içinde bir $\alpha$ kökü vardır ve $f$, $g$'yi böldüğü için $g(\alpha) = 0$ olur.
:::

::: lean cor:rquo-root-exists
:::

Bu sonucu her seferinde bir kök ekleyerek yineleyin: yeterince büyük bir cisim üzerinde $g$ doğrusal çarpanlara ayrılır. A5 bu noktadan başlar.

::: example ex:rquo-q-sqrt2 ($\mathbb{Q}(\sqrt 2)$ cismi)
$x^2 - 2$ polinomunun rasyonel kökü yoktur ve kökü olmayan ikinci dereceden bir polinom indirgenemezdir. Yani $K = \mathbb{Q}[x]/(x^2 - 2)$, tabanı $1, \alpha$ ve kuralı $\alpha^2 = 2$ olan bir cisimdir. $\sqrt 2$ noktasında değerlendirme $\mathbb{Q}[x]$'i $\mathbb{R}$'ye gönderir. Bunun çekirdeği maksimal $(x^2 - 2)$ idealini içerir ve $\mathbb{Q}[x]$'in tamamı değildir, dolayısıyla çekirdek $(x^2 - 2)$'dir. Yani
$$ \mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt 2) = \{a + b\sqrt 2 : a, b \in \mathbb{Q}\} . $$
$1 + \alpha$'nın tersini bulmak için bölün: $x^2 - 2 = (x + 1)(x - 1) - 1$. Yani $1 = (x + 1)(x - 1) - (x^2 - 2)$ ve $(1 + \alpha)^{-1} = \alpha - 1$ olur.
:::

## Sonlu cisimler

$F = \mathbb{F}_p$ ve $f$ derecesi $n$ olan indirgenemez bir polinom ise $\mathbb{F}_p[x]/(f)$ cisminin $p^n$ elemanı vardır: $a_0, \dots, a_{n-1}$ katsayılarının her seçimi için bir eleman. Bir cisim üzerinde 2. ya da 3. dereceden bir polinom, ancak ve ancak kökü yoksa indirgenemezdir, çünkü bir çarpanlara ayrılışta 1. dereceden bir çarpan bulunurdu. $\mathbb{F}_p$ üzerinde $p$ elemanı tek tek deneriz.

::: example ex:rquo-f4 (Dört elemanlı bir cisim)
$\mathbb{F}_2$ üzerinde $x^2 + x + 1$ polinomu hem 0'da hem 1'de 1 değerini alır, dolayısıyla indirgenemezdir. $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$ cisminin $0$, $1$, $\alpha$ ve $\alpha + 1$ olmak üzere dört elemanı vardır ve $\mathbb{F}_2$ içinde $-1 = 1$ olduğundan kural $\alpha^2 = \alpha + 1$'dir. Örneğin:
$$ \alpha(\alpha + 1) = \alpha^2 + \alpha = 2\alpha + 1 = 1, \qquad (\alpha + 1)^2 = \alpha^2 + 2\alpha + 1 = \alpha . $$
@fig:rquo-f4-table iki tabloyu da verir. $\mathbb{Z}/4$ halkasının da dört elemanı vardır ama bu halka bir cisim değildir, çünkü $\bar 2 \cdot \bar 2 = \bar 0$. $\mathbb{F}_4$ içinde $1 + 1 = 0$ olur, dolayısıyla toplamsal grubu $\mathbb{Z}/4$ değil, $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir.
:::

::: figure fig:rquo-f4-table {fig=a4-rquo-f4-table width=0.9}
$\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$ cisminin tabloları; $\alpha$, $x$'in sınıfıdır. Solda: toplama. Her eleman kendi negatifidir, bu yüzden köşegen $0$'dır. Sağda: çarpma. Sıfırdan farklı her satır, sıfırdan farklı her elemanı bir kez içerir, dolayısıyla sıfırdan farklı her elemanın tersi vardır.
:::

::: example ex:rquo-f8 (Sekiz elemanlı bir cisim)
$\mathbb{F}_2$ üzerinde $x^3 + x + 1$ polinomu 0'da ve 1'de 1 değerini alır ve derecesi 3'tür, dolayısıyla indirgenemezdir. $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ içinde kural $\alpha^3 = \alpha + 1$'dir. $\alpha$'nın kuvvetleri şunlardır:
$$ 1, \ \alpha, \ \alpha^2, \ \alpha^3 = \alpha + 1, \ \alpha^4 = \alpha^2 + \alpha, \ \alpha^5 = \alpha^2 + \alpha + 1, \ \alpha^6 = \alpha^2 + 1, $$
ayrıca $\alpha^7 = \alpha^3 + \alpha = 1$. Bu yedi kuvvet, sıfırdan farklı yedi elemandır. Yani $\mathbb{F}_8$'in tersinir elemanlar grubu, $\alpha$ tarafından üretilen 7 mertebeli devirli bir gruptur ve çarpımlar kolaydır: $i + j$ toplamı 7 modülünde alınarak $\alpha^i \alpha^j = \alpha^{i + j}$. Örneğin $(\alpha^2 + 1)^{-1} = \alpha^{-6} = \alpha$ olur ve gerçekten $\alpha(\alpha^2 + 1) = \alpha^3 + \alpha = 1$.
:::

::: example ex:rquo-f9 (Dokuz elemanlı bir cisim)
$\mathbb{F}_3$ üzerinde $x^2 + 1$ polinomu $0$, $1$, $2$ noktalarında sırasıyla $1$, $2$, $2$ değerlerini alır. Yani indirgenemezdir ve $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$, kuralı $\alpha^2 = -1 = 2$ olan bir cisimdir. Burada $\alpha$'nın mertebesi 4'tür, dolayısıyla kuvvetleri sıfırdan farklı sekiz elemandan dördünü atlar. $\beta = 1 + \alpha$ elemanı daha iyisini yapar:
$$ \beta^2 = 1 + 2\alpha + \alpha^2 = 2\alpha, \qquad \beta^4 = (2\alpha)^2 = 4\alpha^2 = -4 = 2, \qquad \beta^8 = 4 = 1 . $$
Yani $\beta$'nın mertebesi 8'dir ve kuvvetleri sıfırdan farklı bütün elemanlardır (@fig:rquo-f9-cycle). @ex:rquo-two-steps örneğine göre $\mathbb{Z}[i]/(3) \cong \mathbb{F}_9$. Yani $(3)$, $\mathbb{Z}[i]$'nin bir maksimal idealidir.
:::

::: figure fig:rquo-f9-cycle {fig=a4-rquo-f9-cycle width=0.75}
$\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ cisminin sıfırdan farklı sekiz elemanı, $\beta = 1 + \alpha$ elemanının $\beta^k$ kuvvetleri olarak bir çember üzerinde. Her ok, $\beta$ ile çarpmadır. Çift kuvvetler, yani $1$, $2\alpha$, $2$ ve $\alpha$, karelerdir.
:::

$\mathbb{F}_5$ üzerinde $x^2 + 1 = (x - 2)(x + 2)$ olur, dolayısıyla $\mathbb{Z}[i]/(5)$ bir cisim değildir: orada $(2 + i)(2 - i) = 0$. 25 elemanlı bir cisim, $\mathbb{F}_5$ içinde kökü olmayan $x^2 + 2$ polinomundan elde edilir.

::: example ex:rquo-f2-not-field (Sıfır böleni olan bir bölüm halkası)
$\mathbb{F}_2$ üzerinde $2x = 0$ olduğundan $x^2 + 1 = (x + 1)^2$ olur. $\mathbb{F}_2[x]/(x^2 + 1)$ içinde $\alpha + 1$ sınıfı sıfırdan farklıdır ama $(\alpha + 1)^2 = 0$. Yani bu sınıf bir [[nilpotent-element|nilpotent elemandır]] ve bölüm halkası bir tamlık bölgesi değildir.
:::

## Bölüm halkasında hesap

`examples/A4/fpoly` Go paketi, $\mathbb{F}_p[x]$ içinde ve onun bölüm halkalarında hesap yapar. Bir polinom, $p$ modülünde katsayılardan oluşan bir dilimdir ve sabit terim başta gelir. $\mathbb{F}_p[x]/(f)$ içindeki her işlem, sonucunu kalanlı bölmeyle indirger.

::: algorithm alg:rquo-divmod (Asal cisim üzerinde kalanlı bölme)
1. $m = \deg g$ olsun ve $u$, $g$'nin baş katsayısının $p$ modülünde tersi olsun
2. $q = 0$ ve $r = f$ olsun
3. $\deg r \geq m$ olduğu sürece
4. | $k = \deg r - m$ ve $a = u \cdot (r \text{'nin baş katsayısı})$ olsun
5. | $q$'ya $a x^k$ ekleyin ve $r$'yi $r - a x^k g$ ile değiştirin
6. $q$ ve $r$'yi döndürün
:::

```go file=examples/A4/fpoly/fpoly.go region=divmod
for r.Deg() >= m {
    k := r.Deg() - m      // the degree of the next term of q
    a := r.Lead() * u % p // its coefficient
    qc[k] = a
    for j, b := range g.C { // r = r - a x^k g
        r.C[j+k] = mod(r.C[j+k]-a*b, p)
    }
    r.C = trim(r.C) // the term of degree k + m is now 0
}
```

Döngünün her turu $r$'nin baş terimini siler, dolayısıyla $\deg r$ azalır ve döngü biter. Sonunda $\deg r < m$ olmak üzere $f = qg + r$ olur. Örneğin $\mathbb{F}_3$ üzerinde algoritma şunu verir:
$$ x^4 + 1 = (x^2 + 2)(x^2 + 1) + 2 . $$
Yani $\mathbb{F}_9$ içinde $\alpha^4 + 1 = 2$ olur ve bu, $\alpha^4 = 1$ ile uyuşur.

::: algorithm alg:rquo-quotient-field ($\mathbb{F}_p[x]/(f)$ içinde ters)
1. $a$ ve $f$ üzerinde genişletilmiş Öklid algoritmasını çalıştırın; $sa + tf = d$ ve $d$ monik olacak biçimde $d$, $s$ ve $t$ elde edin
2. $\deg d \geq 1$ ise
3. | “ters yok” döndürün: $d$, $a$ ile $f$'nin ortak bir çarpanıdır
4. $s$'nin $f$'ye bölümünden kalanı döndürün
:::

```go file=examples/A4/fpoly/quotient.go region=inverse
d, s, _ := ExtGCD(a, q.F) // s a + t f = d
if d.Deg() != 0 {
    return Poly{}, false // d is a factor of f of degree at least 1
}
return q.Reduce(s), true // d = 1, so s a = 1 modulo f
```

$d$'nin derecesi en az 1 ise $a$ ile $f / d$ polinomlarının dereceleri $\deg f$'den küçüktür ve $a \cdot (f/d)$, $f$'nin bir katıdır. Yani $\bar a$ bir sıfır bölendir. `Quotient` tipi ayrıca tabloları kurar, bir elemanın mertebesini bulur ve bölüm halkasının cisim olup olmadığını test eder.

Paketin testleri, $\mathbb{F}_4$, $\mathbb{F}_8$, $\mathbb{F}_9$ ve $\mathbb{F}_{25}$ için kurulan bölüm halkalarının cisim olduğunu ve $\mathbb{F}_2[x]/(x^2 + 1)$ halkasının bir sıfır böleni olduğunu kontrol eder. Ayrıca $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerinde derecesi en çok 3 olan her monik $f$ için @prop:rquo-irreducible-maximal önermesini kontrol eder.

::: check chk:rquo-adjoin
1. $x^2 + 1$, $\mathbb{F}_7$ üzerinde indirgenemez midir? $\mathbb{Z}[i]/(7)$ bir cisim midir?
2. @ex:rquo-f8 örneğindeki $\mathbb{F}_8$ içinde, kuvvetler tablosunu kullanarak $(\alpha + 1)(\alpha^2 + \alpha)$ çarpımını hesaplayın.
3. $\mathbb{Q}(\sqrt 2)$ içinde $3 + \sqrt 2$ sayısının tersini bulun.
4. $\mathbb{F}_3[x]/(x^3 + 2x + 1)$ bir cisimse kaç elemanı vardır?
:::
