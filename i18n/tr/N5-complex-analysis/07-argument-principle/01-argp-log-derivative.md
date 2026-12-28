---
title: Logaritmik türev
source: content/N5-complex-analysis/07-argument-principle/01-argp-log-derivative.md
source_hash: "8e562efb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$'nin sıfırının olmadığı bir diskte, holomorf bir $g$ için $f = e^{g}$ olur ve $g' = f'/f$ elde edilir. Yani $f'/f$ oranı, $f$'nin bir logaritmasının türevidir. Bu, $f$'nin bütün tanım kümesinde hiçbir logaritması bulunmasa bile geçerlidir. Bu oran, çarpımları toplamlara çevirir ve kutupları $f$'nin sıfırlarını ve kutuplarını işaretler.

## Tanım ve kurallar

::: definition def:argp-log-derivative (Logaritmik türev)
$f$, $U$ açık kümesinde meromorf olsun (@def:laur-meromorphic) ve $U$'nun hiçbir bileşeninde özdeş olarak $0$ olmasın. $U$ üzerindeki $f'/f$ meromorf fonksiyonuna $f$'nin **logaritmik türev**i (logarithmic derivative) denir.
:::

::: lean def:argp-log-derivative
:::

$f'/f$ oranı, $f$'nin holomorf olduğu ve $0$ olmadığı her noktada holomorftur. Diğer tekil noktaları $f$'nin sıfırları ve kutupları arasında bulunur. Bunlar, her bileşende @prop:cif-zeros-isolated gereğince ve meromorf fonksiyonun tanımıyla, $U$ içinde yığılma noktası olmayan bir küme oluşturur.

Kurallar, türev kurallarından çıkar. $f$ ve $g$ meromorf ve $0$ olmayan fonksiyonlar için
$$ \frac{(fg)'}{fg} = \frac{f'}{f} + \frac{g'}{g} , \qquad \frac{(f/g)'}{f/g} = \frac{f'}{f} - \frac{g'}{g} , \qquad \frac{(f^n)'}{f^n} = n \, \frac{f'}{f} \quad (n \in \mathbb{Z}) . $$ {#eq:argp-log-rules}
$f = e^{g}$ ise $f'/f = g'$ olur. Sıfırları mertebelerine göre tekrarlanan bir $p(z) = c (z - z_1) \cdots (z - z_n)$ polinomu için ilk kural şunu verir:
$$ \frac{p'(z)}{p(z)} = \sum_{j = 1}^{n} \frac{1}{z - z_j} . $$ {#eq:argp-polynomial-log}
$c$ sabitinin bir etkisi yoktur. Bir rasyonel fonksiyonda paydanın sıfırları $-1/(z - b)$ terimlerini ekler.

## Logaritmik türevin rezidüleri

::: proposition prop:argp-log-derivative-residues ($f'/f$'nin rezidüleri) {lean="none: this library has only the points where f is not zero, not the residues at zeros and poles"}
$f$, $U$ üzerinde meromorf olsun ve $a \in U$ yakınında özdeş olarak $0$ olmasın.

1. $f$'nin $a$'da mertebesi $m$ olan bir sıfırı varsa, $f'/f$'nin $a$'da rezidüsü $m$ olan basit bir kutbu vardır.
2. $f$'nin $a$'da mertebesi $m$ olan bir kutbu varsa, $f'/f$'nin $a$'da rezidüsü $-m$ olan basit bir kutbu vardır.
3. $f$, $a$'da holomorf ve $f(a) \ne 0$ ise, $f'/f$ da $a$'da holomorftur.
:::

::: proof
Her durumda, $a$ merkezli bir disk üzerinde $f(z) = (z - a)^k g(z)$ yazılır. Burada $k \in \mathbb{Z}$, $g$ ise diskte sıfırı olmayan holomorf bir fonksiyondur. Mertebesi $m$ olan bir sıfır için bu, $k = m$ ile @prop:cif-factor sonucudur. Mertebesi $m$ olan bir kutup için bu, $k = -m$ ile @thm:laur-pole-order sonucudur. Üçüncü durumda $k = 0$ ve $g = f$ alınır. @eq:argp-log-rules gereğince
$$ \frac{f'(z)}{f(z)} = \frac{k}{z - a} + \frac{g'(z)}{g(z)} , $$
olur ve $g'/g$ disk üzerinde holomorftur. Böylece $\operatorname{Res}(f'/f, a) = k$ bulunur (@def:res-residue).
:::

::: example ex:argp-log-derivative (Üç logaritmik türev)
$f(z) = \sin z$ için logaritmik türev $\cot z$'dir. $\sin z$'nin her $k\pi$ sıfırı basittir, bu yüzden $\cot z$'nin her $k\pi$ noktasında rezidüsü $1$ olan basit bir kutbu vardır. $f(z) = z^2/(z - 1)^3$ için kurallar $f'/f = 2/z - 3/(z - 1)$ verir. Rezidüler $2$ ve $-3$'tür. $f(z) = e^{z^2}$ için logaritmik türev $2z$'dir ve kutbu yoktur, çünkü $f$'nin sıfırı yoktur.
:::

## Bir logaritmanın değişimi olarak logaritmik türev

$\gamma \colon [\alpha, \beta] \to U$, üzerinde $f$'nin holomorf olduğu ve sıfırının bulunmadığı parçalı pürüzsüz bir eğri olsun. O zaman $f \circ \gamma$, $0$'dan geçmeyen parçalı pürüzsüz bir eğridir ve zincir kuralıyla $(f \circ \gamma)'(t) = f'(\gamma(t)) \gamma'(t)$ olur. Dolayısıyla
$$ \int_\gamma \frac{f'(z)}{f(z)} \, dz = \int_\alpha^\beta \frac{(f \circ \gamma)'(t)}{f(\gamma(t))} \, dt = \int_{f \circ \gamma} \frac{dw}{w} . $$ {#eq:argp-substitution}
$f'/f$'nin $\gamma$ boyunca integrali, $dw/w$'nin görüntü eğrisi boyunca integralidir. @thm:cint-index-integer ispatında, $dw/w$'nin bir eğri boyunca integrali olan $h(t)$, bir sabit farkıyla, eğrinin $t$ ile sürekli değişen bir logaritmasıdır. Böylece
$$ \int_\gamma \frac{f'}{f} \, dz = \log |f(\gamma(\beta))| - \log |f(\gamma(\alpha))| + i \, \Delta_\gamma \arg f , $$ {#eq:argp-change}
olur. Burada $\Delta_\gamma \arg f$, $f(\gamma(t))$'nin argümanının sürekli bir seçiminin değişimidir.

Kapalı bir eğri için ilk iki terim birbirini götürür ve integral, argüman değişiminin $i$ katıdır. $f$ ilk değerine döndüğü için bu değişim $2\pi$'nin bir katıdır. Sonraki kısım, bu katın eğrinin içindeki sıfır sayısı ile kutup sayısının farkını saydığını gösterir.

## Bir polinomun köklerinin kuvvet toplamları

$|z| > \max_j |z_j|$ için @eq:argp-polynomial-log içindeki her terim bir geometrik seridir:
$$ \frac{p'(z)}{p(z)} = \sum_{j = 1}^{n} \frac{1}{z} \cdot \frac{1}{1 - z_j/z} = \sum_{k = 0}^{\infty} \frac{s_k}{z^{k + 1}} , \qquad s_k = \sum_{j = 1}^{n} z_j^k . $$ {#eq:argp-power-series}
Yani $p'/p$'nin $\infty$'daki Laurent katsayıları, köklerin $s_k$ kuvvet toplamlarıdır. $s_0 = n$ katsayısı kökleri sayar. $p(z) = z^3 - 1$ için $p'/p = 3z^2/(z^3 - 1) = 3 z^{-1} (1 - z^{-3})^{-1} = 3 z^{-1} + 3 z^{-4} + \dots$ elde ederiz, dolayısıyla $s_0 = 3$, $s_1 = s_2 = 0$ ve $s_3 = 3$ olur. Kökler birimin küpkökleridir ve her birinin küpü $1$'dir. @sec:argp-counting, aynı toplamları polinom olmayan bir fonksiyonun sıfırları için hesaplar.

::: check chk:argp-log-derivative
1. $f(z) = (z - 2)^3 e^{z}/(z + 1)$ fonksiyonunun logaritmik türevini ve rezidülerini bulun.
2. $\tan z = -(\cos z)'/\cos z$ yazarak $\tan z$'nin $\pi/2$'deki rezidüsünü bulun.
3. $p(z) = z^2 - 2z + 5$ olsun. Kökleri çözmeden, @eq:argp-power-series ile köklerinin $s_1$ ve $s_2$ değerlerini bulun.
:::
