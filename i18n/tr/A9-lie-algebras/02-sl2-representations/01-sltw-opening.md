---
title: "Tek terimlilerin merdiveni"
source: content/A9-lie-algebras/02-sl2-representations/01-sltw-opening.md
source_hash: "0936f408"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Polinomlar üzerinde üç operatör

Bu bölümde, bir kısım başka bir cismin adını vermedikçe, $\mathfrak{sl}_2$, @eq:lalg-efh ile verilen $e, h, f$ tabanı ve @eq:lalg-sl2-table parantezleriyle birlikte $\mathfrak{sl}_2(\mathbb{C})$ Lie cebiridir. $x$ ve $y$'nin karmaşık katsayılı polinomları üzerinde şunlar olsun:
$$ e = x \frac{\partial}{\partial y}, \qquad h = x \frac{\partial}{\partial x} - y \frac{\partial}{\partial y}, \qquad f = y \frac{\partial}{\partial x} . $$ {#eq:sltw-operators}

Bunların her biri bir türetmedir: $D(pq) = D(p)q + pD(q)$ çarpım kuralına uyar. İki türetmenin komütatörü bir türetmedir, çünkü $D_1(D_2(pq)) - D_2(D_1(pq))$ içinde karışık terimler birbirini götürür. Demek ki komütatörleri $x$ ve $y$ üzerindeki değerleri belirler. Şunlar geçerlidir:
$$ e x = 0, \quad e y = x, \qquad h x = x, \quad h y = -y, \qquad f x = y, \quad f y = 0 . $$ {#eq:sltw-on-xy}
O zaman $(ef - fe)x = ey = x$ ve $(ef - fe)y = -fx = -y$'dir, dolayısıyla $[e, f] = h$'dir. Aynı biçimde $(he - eh)x = 0$ ve $(he - eh)y = x + x = 2x$'tir, dolayısıyla $[h, e] = 2e$'dir. Son olarak $(hf - fh)x = -y - y = -2y$ ve $(hf - fh)y = 0$'dır, dolayısıyla $[h, f] = -2f$'dir. Bunlar $\mathfrak{sl}_2$'nin parantezleridir, dolayısıyla polinomlar $\mathfrak{sl}_2$'nin bir [[lie-module|modülünü]] oluşturur.

Üç operatör dereceyi korur. Demek ki her $m \ge 0$ için derecesi $m$ olan homojen polinomlar, sıfır polinomuyla birlikte bir alt modül oluşturur. Tabanı $x^m, x^{m-1}y, \dots, y^m$, boyutu $m + 1$'dir. $m = 1$ için bu, $x = \mathbf{e}_1$ ve $y = \mathbf{e}_2$ olmak üzere $\mathbb{C}^2$ doğal modülüdür.

## Merdivende yukarı ve aşağı

Bir tek terimli üzerinde şunlar geçerlidir:
$$ \begin{aligned} h(x^{m-i}y^i) &= (m - 2i)\, x^{m-i}y^i, \\ e(x^{m-i}y^i) &= i\, x^{m-i+1}y^{i-1}, \\ f(x^{m-i}y^i) &= (m - i)\, x^{m-i-1}y^{i+1} . \end{aligned} $$ {#eq:sltw-on-monomials}
Demek ki tek terimliler $h$'nin [[eigenvector|özvektörleridir]] ve özdeğerleri $m, m - 2, \dots, -m$'dir. $e$ operatörü bir adım yukarı, $x^m$'ye doğru, $f$ ise bir adım aşağı, $y^m$'ye doğru götürür.

::: example ex:sltw-cubics (Derecesi 3 olan polinomlar)
$m = 3$ için merdiven, @fig:sltw-opening içindeki gibi, $3, 1, -1, -3$ özdeğerleriyle $x^3$, $x^2y$, $xy^2$, $y^3$'tür.

Bu modül indirgenemezdir. Bir alt modülde sıfırdan farklı bir polinom, örneğin $p = x^2y + 5xy^2$ alın. O zaman $e(p) = x^3 + 10x^2y$ ve $e^2(p) = 10x^3$'tür. Demek ki $x^3$ alt modüldedir ve $f$'yi üç kez uygulamak $3x^2y$, $6xy^2$ ve $6y^3$ verir. Demek ki alt modül tabanın tümünü içerir.
:::

Aynı adımlar her $p \ne 0$ ve her derece için geçerlidir, çünkü @eq:sltw-on-monomials formüllerinin merdivenin içindeki katsayıları $0$ değildir.

Demek ki $\mathfrak{sl}_2$'nin her $m + 1 \ge 1$ boyutunda bir indirgenemez modülü vardır. $\mathbb{C}$ üzerinde sonlu boyutlu indirgenemez modüllerin hepsi bunlar mıdır? Kısım 2.3 evet yanıtını verir. İspat, bilinmeyen bir modülde $x^m$'nin rolünü üstlenen vektörü bulur ve sonra merdiveni ondan yeniden kurar.

::: check chk:sltw-opening
1. $x^4y$'nin $e$, $h$ ve $f$ altındaki görüntülerini hesaplayın.
2. $e$, derecesi $3$ olan hangi polinomları $0$'a gönderir?
3. Derecesi en çok $3$ olan bütün polinomların germesi indirgenemez bir modül müdür?
:::
