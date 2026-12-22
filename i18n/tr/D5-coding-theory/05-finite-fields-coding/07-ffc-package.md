---
title: "gf paketi"
source: content/D5-coding-theory/05-finite-fields-coding/07-ffc-package.md
source_hash: "716aaeb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6-13'ün programları, `examples/D5/gf` içindeki `gf` Go paketini kullanır. Paketin cisimlerinin en çok $2^{16}$ elemanı vardır.

## Elemanlar ve polinomlar

$\mathbb{F}_{p^m}$'nin bir elemanı, $0$'dan $p^m - 1$'e kadar bir tam sayıdır. Bu sayının $p$ tabanındaki basamakları, derecesi $m$'den küçük olan bir polinomun katsayılarıdır; sabit terim son basamaktır.

- `New(p, mod)`, $\mathbb{F}_p$ üzerindeki indirgenemez bir polinomun cismini kurar ve `Of(q)` ilkel bir polinom seçer.
- `Add`, `Sub`, `Mul`, `Inv`, `Div`, `Pow`, `Trace`, `Exp`, `Log` ve `Zech` elemanlarla hesap yapar ve `Root(n)`'nin mertebesi $n$'dir.
- Bir `Poly`, katsayılarını sabit terim başta olmak üzere sıralar. `PolyMul`, `PolyDivMod`, `PolyGCD`, `Euclid`, `Eval`, `Interpolate`, `Chien` ve `Roots` onun üzerinde çalışır.
- `Primitive`, `MinPoly`, `Cosets` ve `Fourier` bu bölümün öteki algoritmalarıdır.

## Testlerin kontrol ettikleri

Testler paketi, $\mathbb{F}_{16}$ ve $\mathbb{F}_9$ için A5'in tablolarıyla karşılaştırır. Bu bölümün sayılarını da, rastgele girdiler üzerinde dönüşümü ve @prop:ffc-euclid-degrees önermesini de kontrol ederler. $q = 2, 3, 4, 5$ için ve $q$ ile aralarında asal olan, parçalanma cisminin en çok $2^{16}$ elemanı olan her $n \le 63$ için minimal polinomların çarpımı $x^n - 1$'dir.

## Bu bölümün ele almadıkları

Bir normal taban, tek bir elemanın eşleniklerinden oluşur, dolayısıyla $a \mapsto a^q$ dönüşümü koordinatları döndürür. Lidl ve Niederreiter [@lidl1997] normal tabanları ele alır. Tablolar için fazla büyük olan cisimlerin başka hızlı çarpımlara ihtiyacı vardır.

::: check chk:ffc-package
1. $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + x + 2)$'de $2x + 1$'in yerine hangi tam sayı durur?
2. `Of(256)` neden AES'in cismini döndürmez?
:::
