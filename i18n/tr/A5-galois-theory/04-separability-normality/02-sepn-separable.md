---
title: Ayrılabilir polinomlar
source: content/A5-galois-theory/04-separability-normality/02-sepn-separable.md
source_hash: "88b1561c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kökleri birbirinden farklı olan bir polinomun, derecesi kadar kökü vardır. Bölüm 2'deki sayımların tam çıktığı polinomlar bunlardır. Bu polinomlara bir ad veriyoruz.

## Ayrılabilir polinomlar ve elemanlar

::: definition def:sepn-separable (Ayrılabilir)
$K$ bir cisim olsun.

1. Derecesi en az 1 olan bir $f \in K[x]$ polinomunun bir parçalanma cisminde katlı kökü yoksa $f$'ye **ayrılabilir polinom** (separable polynomial) denir. Aksi hâlde $f$'ye **ayrılamaz polinom** (inseparable polynomial) denir.
2. $L/K$ bir genişleme olsun. $K$ üzerinde cebirsel olan bir $\alpha \in L$ elemanının $K$ üzerindeki minimal polinomu $m_\alpha$ ayrılabilir ise $\alpha$'ya $K$ üzerinde **ayrılabilir eleman** (separable element) denir.
3. Bir $L/K$ cebirsel genişlemesinde $L$'nin her elemanı $K$ üzerinde ayrılabilir ise bu genişlemeye **ayrılabilir genişleme** (separable extension) denir.
:::

::: lean def:sepn-separable
:::

@thm:sepn-multiple-root gereğince $f$ ancak ve ancak $\gcd(f, f') = 1$ ise ayrılabilirdir ve bu, parçalanma cismine bağlı değildir. $x^2 - 2$ polinomu $\mathbb{Q}$ üzerinde ayrılabilirdir. $(x - 1)^2$ polinomu ise hiçbir cisim üzerinde ayrılabilir değildir. Bazı eski kitaplar, indirgenemez çarpanlarının her birinin kökleri farklı ise polinoma ayrılabilir der. O zaman $(x - 1)^2$ de bu tanımdan geçerdi. Biz Mathlib'i izliyoruz: orada `Polynomial.Separable f`, $f$ ile $f'$'nin aralarında asal olduğunu söyler.

İndirgenemez bir polinom için en büyük ortak bölen testi, yalnızca $f'$ üzerine bir teste dönüşür.

::: theorem thm:sepn-char-zero (İndirgenemez polinomlar ve türev)
$f \in K[x]$ indirgenemez olsun.

1. $f$ ancak ve ancak $f' \neq 0$ ise ayrılabilirdir.
2. $K$'nin karakteristiği 0 ise $f$ ayrılabilirdir. Dolayısıyla karakteristiği 0 olan bir cismin her cebirsel genişlemesi ayrılabilirdir.
:::

::: proof
1. $f$ ile $f'$'nin en büyük ortak böleni olan $d$, $f$'yi böler. $f$ indirgenemez olduğu için $d$, 1'dir ya da $f$'nin baş katsayısına bölünmüş hâlidir. $f' \neq 0$ ise $\deg f' < \deg f$ olur, yani $f$, $f'$'yi bölmez ve $d = 1$ olur. $f' = 0$ ise $d = \gcd(f, 0)$'ın derecesi $f$'nin derecesine eşittir ve bu en az 1'dir. @thm:sepn-multiple-root gereğince $f$, birinci durumda ayrılabilir, ikinci durumda ayrılabilir değildir.

2. $f = a_nx^n + \dots + a_0$ olsun; $n \geq 1$ ve $a_n \neq 0$ olsun. $f'$ içinde $x^{n-1}$'in katsayısı $na_n$'dir ve karakteristik 0'da bu sayı 0 değildir. Yani $f' \neq 0$ olur ve madde 1 uygulanır. Bir cebirsel genişlemede her minimal polinom indirgenemezdir, dolayısıyla ayrılabilirdir.
:::

::: lean thm:sepn-char-zero
:::

Yani $\mathbb{Q}$, $\mathbb{R}$ ve $\mathbb{C}$ üzerinde her indirgenemez polinomun kökleri farklıdır ve her cebirsel genişleme ayrılabilirdir. “İndirgenemez” varsayımı önemlidir: $x^2$ polinomu $\mathbb{Q}$ üzerinde ayrılabilir değildir.

## Karakteristik $p$

Karakteristik $p$'de @thm:sepn-char-zero teoreminin 1. maddesi yine geçerlidir ama $f' = 0$ olabilir. Sıradaki önerme bunun tam olarak ne zaman olduğunu söyler.

::: proposition prop:sepn-inseparable-form (Ayrılamaz bir polinomun biçimi)
$K$'nin karakteristiği $p > 0$ olsun ve $f \in K[x]$ olsun.

1. Ancak ve ancak bir $g \in K[x]$ için $f = g(x^p)$ ise, yani $f$ içinde yalnızca $x^{kp}$ kuvvetleri varsa $f' = 0$ olur.
2. İndirgenemez ve ayrılamaz bir $f$, $g(x^p)$ biçimindedir.
:::

::: proof
1. $f'$ içinde $x^{i-1}$'in katsayısı $ia_i$'dir. Karakteristiği $p$ olan bir cisimde ancak ve ancak $p \mid i$ ise $i \cdot 1 = 0$ olur. Yani ancak ve ancak $a_i = 0$ ya da $p \mid i$ ise $ia_i = 0$ olur. Bu katsayıların hepsi ancak ve ancak $p$ ile aralarında asal olan her $i$ için $a_i = 0$ ise sıfır olur.

2. @thm:sepn-char-zero gereğince indirgenemez ve ayrılamaz bir $f$ için $f' = 0$ olur ve madde 1 uygulanır.
:::

::: lean prop:sepn-inseparable-form
:::

Böyle bir $f$, bir sonraki kısmın göstereceği gibi $\mathbb{F}_p$ üzerinde hiçbir zaman indirgenemez olmaz. Daha büyük bir cisme ihtiyacımız var. $K = \mathbb{F}_p(t)$ olsun; bu, $\mathbb{F}_p[t]$'nin kesirler cismidir, yani $t$ değişkenindeki rasyonel fonksiyonların cismidir (A4, @thm:idom-fraction-field).

::: example ex:sepn-xp-t (İndirgenemez ve ayrılamaz bir polinom)
$K = \mathbb{F}_p(t)$ ve $f = x^p - t \in K[x]$ olsun. O zaman $f' = px^{p-1} = 0$ olur.

$\beta$, $f$'nin bir parçalanma cismi $L$ içindeki bir kökü olsun; yani $\beta^p = t$ olsun. @prop:idom-frobenius-hom gereğince $p$. kuvvet alma, $L[x]$ üzerinde bir halka homomorfizmasıdır, bu yüzden şu eşitlik vardır:
$$ x^p - t = x^p - \beta^p = (x - \beta)^p . $$
Böylece $f$'nin tek kökü $\beta$'dır ve katlılığı $p$'dir.

$f$ indirgenemezdir. $f$'nin $K[x]$ içindeki bir monik çarpanı, $(x - \beta)^p$'nin $L[x]$ içindeki bir monik çarpanıdır. $L[x]$ içindeki tek türlü çarpanlama ile bu çarpan, bir $k$ için $(x - \beta)^k$ olur. $1 \leq k \leq p - 1$ olduğunu varsayalım. $(x - \beta)^k$ içinde $x^{k-1}$'in katsayısı $-k\beta$'dır ve bu katsayı $K$ içindedir. $K$ içinde $k \cdot 1 \neq 0$ olduğundan $\beta \in K$ bulunur. $\beta = a/b$ yazalım; $a, b \in \mathbb{F}_p[t]$ ve $b \neq 0$ olsun. O zaman $tb^p = a^p$ olur. $t$ cinsinden dereceler $1 + p\deg b = p\deg a$ verir ve bu eşitlik $p$ modülünde yanlıştır. Demek ki böyle bir $k$ yoktur ve $f$ indirgenemezdir.
:::

@fig:sepn-inseparable içindeki resim bunu karakteristik 0 ile yan yana koyar. $\mathbb{C}$ üzerinde $x^5 - 2$ polinomunun bir çember üzerinde duran beş farklı kökü vardır. $\mathbb{F}_5(t)$ üzerinde ise $x^5 - t$ polinomunun beş kökü tek bir kökte birleşir.

::: figure fig:sepn-inseparable {fig=a5-sepn-inseparable width=0.9}
Solda: $\mathbb{C}$ içinde $x^5 - 2$ polinomunun beş kökü; karakteristik 0'daki her indirgenemez polinomda olduğu gibi farklıdırlar ve bir çember üzerine yayılmışlardır. Sağda: $K = \mathbb{F}_5(t)$ üzerinde $x^5 - t$ polinomu indirgenemezdir ve $(x - \beta)^5$'e eşittir; tek kökü $\beta$'dır ve katlılığı 5'tir.
:::

Örnekteki $\beta$ elemanı $K$ üzerinde $p$. dereceden cebirseldir ve ayrılabilir değildir. Dolayısıyla $K(\beta)/K$, ayrılabilir olmayan, derecesi $p$ olan bir genişlemedir. @thm:sepn-char-zero gereğince bu, $\mathbb{Q}$ üzerinde olamaz.

## Karesiz çarpanlara ayırma

Türevle alınan en büyük ortak bölen, katlı kökleri bulmaktan fazlasını yapar. Tekrarlandığında $f$'nin çarpanlarını katlılıklarına göre ayırır. $\mathbb{Q}$ üzerinde şunu yazın:
$$ f = c\,a_1a_2^2a_3^3\cdots a_k^k , $$
Burada $a_i$ polinomları monik, kökleri farklı ve birbirleriyle ortak kökü olmayan polinomlardır. Bu, $f$'nin karesiz çarpanlara ayrılmasıdır. Her $a_i$, $f$'nin katlılığı $i$ olan indirgenemez çarpanlarının çarpımıdır, ama onu çarpanlara ayırmadan buluruz.

@thm:sepn-multiple-root teoreminin 4. maddesi gereğince $g = \gcd(f, f') = a_2a_3^2\cdots a_k^{k-1}$ olur. Bu yüzden $b = f/g$ polinomunda $f$'nin her kökü bir kez bulunur. Yun algoritması sonra $a_1$, $a_2$, ... polinomlarını birer birer ayırır.

::: algorithm alg:sepn-squarefree (Karesiz çarpanlara ayırma)
1. $g \gets \gcd(f, f')$, $b \gets f/g$, $c \gets f'/g$, $d \gets c - b'$
2. $\deg b > 0$ olduğu sürece:
3. | $a \gets \gcd(b, d)$ olsun ve $a$'yı listeye ekleyin
4. | $b \gets b/a$, $c \gets d/a$, $d \gets c - b'$
5. $a_1, a_2, \dots$ listesini döndürün
:::

```go file=examples/A5/separable/separable.go region=yun
g := poly.GCD(f, Derivative(f)) // the multiple part of f
b, _ := poly.DivMod(f, g)       // each root once
c, _ := poly.DivMod(Derivative(f), g)
d := poly.Sub(c, Derivative(b))
for b.Degree() > 0 {
    a := poly.GCD(b, d) // the roots of multiplicity len(out) + 1
    out = append(out, a)
    b, _ = poly.DivMod(b, a)
    c, _ = poly.DivMod(d, a)
    d = poly.Sub(c, Derivative(b))
}
```

```go file=examples/A5/separable/separable.go region=yunfp
c := fpoly.GCD(f, DerivativeFp(f))
w, _ := f.DivMod(c) // the factors of multiplicity prime to p, once each
for i := 1; w.Deg() > 0; i++ {
    y := fpoly.GCD(w, c)
    if z, _ := w.DivMod(y); z.Deg() > 0 {
        out[i] = z // the factors of multiplicity exactly i
    }
    w = y
    c, _ = c.DivMod(y)
}
if c.Deg() > 0 { // now c' = 0, so c = h(x^p) = h(x)^p
    for k, g := range SquareFreeFp(PthRoot(c)) {
        out[k*p] = g
    }
}
```

Örneğin $\mathbb{F}_5$ üzerinde $x^5 - 2$ polinomunun türevi 0'dır. Döngü hiçbir şey bulmaz, $p$. kök $x - 2$'dir ve sonuç $x^5 - 2 = (x - 2)^5$ olur.

::: check chk:sepn-separable
1. $x^4 + 1$ polinomu $\mathbb{Q}$ üzerinde ayrılabilir mi? $x^4 + x^2 + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemez mi ve ayrılabilir mi?
2. $\mathbb{F}_3(t)$ üzerinde $x^3 - t$, $x^6 - t$ ve $x^3 - x - t$ polinomlarından hangilerinin türevi 0'dır?
3. @ex:sepn-xp-t örneğindeki argüman $x^p - t^p$ için neden işlemez?
:::
