---
title: Varlık ve teklik
source: content/A5-galois-theory/05-finite-fields/02-ffld-exist.md
source_hash: "d299889f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ffld-order kısmındaki cisimler, bir indirgenemez polinom seçimine dayanır. Bu kısım, seçimin önemli olmadığını gösterir. $q$ elemanlı her cisim, $\mathbb{F}_p$ üzerinde tek bir polinomun, yani $x^q - x$ polinomunun parçalanma cismidir.

## Her eleman x^q − x polinomunun köküdür

::: proposition prop:ffld-roots-xq (Sonlu bir cismin elemanları x^q − x polinomunun kökleridir)
$F$, $q$ elemanlı sonlu bir cisim olsun. O zaman her $a \in F$ için $a^q = a$ olur ve
$$ x^q - x = \prod_{a \in F} (x - a) \quad \text{şu halkada: } F[x] . $$
:::

::: proof
$F^\times$ grubunun mertebesi $q - 1$'dir. Lagrange teoremine göre her $a \in F^\times$ elemanının mertebesi $q - 1$'i böler, bu yüzden $a^{q-1} = 1$ ve $a^q = a$ olur. Ayrıca $0^q = 0$ olur. Böylece $F$'nin $q$ elemanının her biri $x^q - x$ polinomunun köküdür ve her $a$ için $x - a$ bu polinomu böler. Bu çarpanlar farklıdır ve moniktir, bu yüzden çarpımları $x^q - x$ polinomunu böler. İki taraf da $q$ dereceli monik polinomdur, bu yüzden eşittirler.
:::

::: lean prop:ffld-roots-xq
:::

$F = \mathbb{F}_p$ için bu önerme, $a^p = a$ biçimindeki Fermat'nın küçük teoremidir (@cor:idom-fermat). @ex:ffld-f4 örneğindeki $\mathbb{F}_4$ için $x^4 - x = x(x + 1)(x + \alpha)(x + \alpha + 1)$ olduğunu söyler. Bunu çarpımı açarak kontrol edebilirsiniz.

## Varlık

::: theorem thm:ffld-existence ($p^n$ elemanlı bir cisim vardır)
$p$ bir asal sayı, $n \geq 1$ ve $q = p^n$ olsun. $L$, $\mathbb{F}_p$ üzerinde $x^q - x$ polinomunun bir parçalanma cismi olsun. O zaman $x^q - x$ polinomunun $L$ içindeki kökleri farklıdır ve bir alt cisim oluşturur, bu alt cisim de $L$'dir. Böylece $L$, tam olarak $q$ elemanlı bir cisimdir.
:::

::: proof
$f = x^q - x$ olsun. Formal türevi $f' = qx^{q-1} - 1 = -1$'dir, çünkü $\mathbb{F}_p$ içinde $q = 0$'dır. Böylece $\gcd(f, f') = 1$ olur ve @thm:sepn-multiple-root gereğince $f$ polinomunun $L$ içinde $q$ farklı kökü vardır. Bu köklerin kümesine $R$ deyin.

$R$, $L$'nin bir alt cismidir. $\psi(a) = a^q$ dönüşümü, A4'teki $a \mapsto a^p$ Frobenius dönüşümünün $n$ kez uygulanmasıdır, bu yüzden @prop:idom-frobenius-hom gereğince bir halka homomorfizmasıdır. $R$ kümesi, $\psi(a) = a$ olan $a$ elemanlarının kümesidir. $a, b \in R$ ise $\psi(a \pm b) = a \pm b$ ve $\psi(ab) = ab$ olur. $a \neq 0$ ise $\psi(a^{-1}) = \psi(a)^{-1} = a^{-1}$ olur. Ayrıca $0, 1 \in R$ olur.

Böylece $R$, $\mathbb{F}_p$'yi içeren bir cisimdir ve $f$ polinomu $R$ üzerinde parçalanır. Bir parçalanma cismi köklerle üretilir, bu yüzden $L = R$ olur ve $L$'nin $q$ elemanı vardır.
:::

::: lean thm:ffld-existence
:::

İspat, $n$ dereceli bir indirgenemez polinom seçmeden cismi buldu. Bunun bedeli, elemanların koordinatlarla verilmemesidir. Hesap yapmak için yine $n$ dereceli bir indirgenemez $f$ seçer ve $\mathbb{F}_p[x]/(f)$ içinde çalışırsınız.

## Teklik

::: theorem thm:ffld-uniqueness (Aynı sayıda elemanı olan cisimler izomorftur)
$F$ ve $F'$, aynı $q$ sayıda elemanı olan sonlu cisimler olsun. O zaman $F \cong F'$ olur.
:::

::: proof
Her iki cismin karakteristiği $p$'dir, burada $q = p^n$'dir ve her ikisi de $\mathbb{F}_p$ asal cismini içerir. @prop:ffld-roots-xq gereğince $x^q - x$ polinomu $F$ üzerinde parçalanır ve kökleri $F$'nin tamamıdır. Bu yüzden $F$, $\mathbb{F}_p$ üzerinde bu köklerle üretilir ve $F$, $\mathbb{F}_p$ üzerinde $x^q - x$ polinomunun bir parçalanma cismidir. Aynısı $F'$ için de geçerlidir. $\mathbb{F}_p$ üzerinde bir polinomun herhangi iki parçalanma cismi izomorftur (@cor:splf-unique-over-k).
:::

::: lean thm:ffld-uniqueness
:::

Bu yüzden $q$ elemanlı cisimden söz edebiliriz ve onu $\mathbb{F}_q$ diye yazarız. Eski kitaplar Galois cismi anlamında $\mathrm{GF}(q)$ yazar. İzomorfizma tek değildir. Örneğin $\mathbb{F}_4$ cisminin $\alpha \mapsto \alpha + 1$ otomorfizması vardır ve @sec:ffld-frobenius bütün otomorfizmaları bulur.

::: example ex:ffld-f9-two-ways (Dokuz elemanlı cismin iki betimlemesi)
@ex:ffld-f9 örneğinde $\mathbb{F}_3[x]/(x^2 + 1)$ ve $\mathbb{F}_3[x]/(x^2 + x + 2)$ cisimlerinin ikisinin de dokuz elemanı vardır, bu yüzden @thm:ffld-uniqueness gereğince izomorftur. @thm:splf-uniqueness teoreminin ispatı, ikinci cisimde $x$'in sınıfını $x^2 + x + 2$ polinomunun birinci cisimdeki bir köküne göndererek bir izomorfizma kurar. $1 + i$ kökü $a + bx \mapsto a + b(1 + i)$ dönüşümünü verir, öbür kök de ikinci bir izomorfizma verir. Öbür kök $1 + 2i$'dir, çünkü iki kökün toplamı $-1 = 2$'dir.
:::

@fig:ffld-xq-factor içindeki resim ileriye bakar. $\mathbb{F}_{16}$, $x^{16} - x$ polinomunun köklerinin kümesi olduğundan her elemanın minimal polinomu $x^{16} - x$ polinomunu böler. Elemanları minimal polinomlarına göre gruplamak, $x^{16} - x$ polinomunu $\mathbb{F}_2$ üzerinde çarpanlara ayırır.

::: figure fig:ffld-xq-factor {fig=a5-ffld-xq-factor width=0.95}
$\mathbb{F}_2$ üzerinde $x^{16} - x$ polinomunun on altı kökü, minimal polinomlarına göre gruplanmış: birinci dereceden iki, ikinci dereceden bir ve dördüncü dereceden üç polinom, $2 + 2 + 12 = 16$. $\mathbb{F}_{16}$ cisminin elemanları köklerdir ve @sec:ffld-irreducible bu gruplamanın, 1, 2 ve 4. dereceden bütün indirgenemez polinomların çarpımına bir ayrışım olduğunu ispatlar.
:::

::: check chk:ffld-exist
1. $\mathbb{F}_4[x]$ içinde $x^4 - x = x(x + 1)(x + \alpha)(x + \alpha + 1)$ özdeşliğini kontrol edin.
2. $x^q - x$ polinomu $\mathbb{F}_p$ üzerinde neden ayrılabilirdir, $x^q - 1$ ise neden değildir?
3. @prop:ffld-roots-xq önermesini kullanarak 8 elemanlı bir cismin 4 elemanlı bir alt cismi olmadığını gösterin.
:::
