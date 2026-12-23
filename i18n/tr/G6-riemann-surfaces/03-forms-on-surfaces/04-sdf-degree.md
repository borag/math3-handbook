---
title: "Bir diferansiyelin derecesi"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/04-sdf-degree.md
source_hash: "d64813b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir yüzey üzerinde sıfırdan farklı bir meromorf fonksiyonun sıfırlarının sayısı kutuplarının sayısına eşittir. Cinsi $g$ olan bir yüzey üzerinde sıfırdan farklı bir meromorf diferansiyel için bu iki sayının farkı $2g - 2$'dir. Buradaki ispat, yüzey üzerinde sabit olmayan bir meromorf fonksiyon gerektirir.

## Sıfırları ve kutupları saymak

$X$ kompakt bir Riemann yüzeyi, $\omega \neq 0$ onun üzerinde meromorf bir diferansiyel olsun. Kısım 3.3 gereğince $\omega$'nın sonlu sayıda sıfırı ve kutbu vardır. $\omega$'nın *derecesi*, mertebeleriyle sayıldığında, sıfırlarının sayısı eksi kutuplarının sayısıdır:
$$ \deg \omega = \sum_{p \in X} \operatorname{ord}_p \omega . $$ {#eq:sdf-degree-def}

::: theorem thm:sdf-degree (Bir diferansiyelin derecesi) {lean="none: the proof needs the genus and the Riemann-Hurwitz formula, which Mathlib does not have"}
$X$, cinsi $g$ olan ve üzerinde sabit olmayan bir meromorf fonksiyon bulunan kompakt bir Riemann yüzeyi olsun. O zaman $X$ üzerinde sıfırdan farklı her $\omega$ meromorf diferansiyeli için
$$ \deg \omega = 2g - 2 . $$ {#eq:sdf-degree}
:::

::: proof
*Bütün dereceler eşittir.* $\omega$ ve $\eta$ sıfırdan farklı meromorf diferansiyeller olsun. @prop:sdf-quotient gereğince, $\varphi$ sıfırdan farklı bir meromorf fonksiyon olmak üzere $\omega = \varphi \, \eta$'dır ve $\deg \omega = \deg \eta + \sum_p \operatorname{ord}_p \varphi$ olur. Son toplam $0$'dır. Sabit olan bir $\varphi$ için her terim $0$'dır. Aksi hâlde @thm:brc-degree gereğince $\varphi$, $0$ ve $\infty$ değerlerini aynı sayıda kez alır.

*$df$'nin derecesi.* $f$ sabit olmayan bir meromorf fonksiyon olsun. $f$, holomorf bir $X \to \mathbb{P}^1$ dönüşümüdür (@prop:rsurf-meromorphic-maps). $n$ onun derecesi (@def:brc-degree) ve $e_p$ onun $p$'deki katlılığı (@def:brc-multiplicity) olsun. $f$'nin bir $p$ kutbunda kutbun mertebesi $e_p$'dir. Demek ki @eq:sdf-order-df gereğince $\operatorname{ord}_p (df)$, $f(p) \neq \infty$ ise $e_p - 1$'dir, $f(p) = \infty$ ise $- e_p - 1 = (e_p - 1) - 2 e_p$'dir. $e_p$'nin kutuplar üzerinden toplamı $n$'dir, dolayısıyla $\deg (df) = \sum_p (e_p - 1) - 2n$ olur. $f \colon X \to \mathbb{P}^1$ için Riemann-Hurwitz formülü (@thm:brc-riemann-hurwitz) $2g - 2 = n \cdot (-2) + \sum_p (e_p - 1)$ der. Demek ki $\deg (df) = 2g - 2$'dir.
:::

Bölüm 4, her kompakt Riemann yüzeyinin sabit olmayan bir meromorf fonksiyonu olduğunu ispatlar. Bundan sonra bu varsayım bırakılabilir. Şimdiye kadarki bütün örneklerin böyle fonksiyonları vardır.

Teoremdeki gibi bir $X$ yüzeyi için üç durum vardır.

- $g = 0$ için derece $-2$'dir, dolayısıyla sıfırdan farklı her diferansiyelin bir kutbu vardır ve $\Omega(X) = 0$'dır.
- $g = 1$ için derece $0$'dır, dolayısıyla sıfırdan farklı bir holomorf diferansiyelin sıfırı yoktur. Böyle iki diferansiyelin oranı holomorf bir fonksiyondur, bu yüzden sabittir ve $\dim \Omega(X) \leq 1$'dir.
- $g \geq 2$ için sıfırdan farklı bir holomorf diferansiyelin, mertebeleriyle sayıldığında, tam olarak $2g - 2$ sıfırı vardır.

## Örnekler

| Yüzey | Cins | Diferansiyel | Sıfırlar | Kutuplar | Derece |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}^1$ | $0$ | $dz$ | yok | $\infty$, çift katlı | $-2$ |
| $\mathbb{C}/\Lambda$ | $1$ | $dz$ | yok | yok | $0$ |
| $y^2 = x^5 - 1$ | $2$ | $dx/y$ | $\infty$, çift katlı | yok | $2$ |
| $y^2 = x^5 - 1$ | $2$ | $x \, dx/y$ | $(0, \pm i)$, basit | yok | $2$ |
| Klein kuartiği | $3$ | $dx/f_y$ | $(0 : 1 : 0)$, üç katlı, ve $(1 : 0 : 0)$, basit | yok | $4$ |

::: example ex:sdf-klein-zeros (Son satır)
$f = x^3 y + y^3 + x$ ve $P = 1$ olsun. Afin kısımda $\omega_1$'in sıfırı yoktur, çünkü orada $x$ ya da $y$ bir haritadır. Sonsuzdaki noktalar $(1 : 0 : 0)$ ve $(0 : 1 : 0)$'dır. $Q = t^{d - 3} = t$ ile @eq:sdf-plane-infinity gereğince $\omega_1$'in $(1 : 0 : 0)$'daki mertebesi $t = Z/X$'in oradaki mertebesidir. $X = 1$ haritasında eğri $s + s^3 t + t^3 = 0$'dır, dolayısıyla $t$, $(0, 0)$'da bir haritadır ve mertebe $1$'dir. $(0 : 1 : 0)$'da $x$ ile $y$'nin yerlerini değiştirin. $r = X/Y$ ve $t = Z/Y$ ile $Y = 1$ haritasında eğri $r^3 + t + t^3 r = 0$'dır. Demek ki $r$ bir haritadır, $t = - r^3 + \cdots$'dır ve mertebe $3$'tür. Toplam $4 = 2 \cdot 3 - 2$'dir.
:::

Aynı akıl yürütme, herhangi bir pürüzsüz düzlem eğrisi üzerinde $\omega_P$'nin sıfırlarını bulur. $P^* (X, Y, Z) = Z^{d - 3} P(X/Z, Y/Z)$, $P$'ye ait olan, $d - 3$ dereceli homojen form ise $\omega_P$ tam olarak $C$'nin $P^* = 0$ olan noktalarında sıfır olur.

::: check chk:sdf-degree
1. $\mathbb{C}/\Lambda$ üzerinde $d\wp$'nin sıfırlarını ve kutuplarını bulun ve @eq:sdf-degree eşitliğini kontrol edin.
2. Kompakt bir $X$ yüzeyi üzerindeki holomorf bir diferansiyelin, mertebeleri $1$ ve $5$ olan tam iki sıfırı vardır ve $X$'in sabit olmayan bir meromorf fonksiyonu vardır. $X$'in cinsini bulun.
3. Klein kuartiği üzerinde $x \, dx/f_y$'nin sıfırlarını mertebeleriyle birlikte bulun.
:::
