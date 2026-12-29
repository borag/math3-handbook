---
title: "Bağlantı: sayısal integral"
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/10-opol-link-numerical-integration.md
source_hash: "78f25738"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayısal analiz, programlar için kuadratür kuralları kurar. Bu kısım onun bakışını bizimkiyle karşılaştırır ve pratik bir soruyu ele alır: hatayı nasıl biliriz?

## Ağırlıklar ve ölçüler {#sec:opol-link-weights link=C1}

C1, [[orthogonal-polynomial|ortogonal polinomları]] bir araç olarak kullanır. Onları bir aralık üzerindeki sürekli bir ağırlık için tanımlar (@def:bap-orthogonal-polynomials). İndirgeme bağıntısı, baş katsayısı 1 olan polinomlar içindir. Demek ki oradaki [[three-term-recurrence]] (@thm:bap-three-term), $\alpha_k = b_k$ ve $\beta_k = a_k^2$ ile bizim @eq:opol-monic bağıntımızdır. Gauss kuralının kesin olduğuna ilişkin ispatı (@thm:qdr-gauss-exact), @sec:opol-opening kısmındaki bölmedir. Düğümler aynı matristen gelir (@prop:qdr-golub-welsch).

Bir ölçü iki bakımdan daha geneldir. @ex:opol-singular içindeki gibi tekil bir ağırlığa izin verir ve toplamlara izin verir. $\mu$'nün her $0, 1, 2, \dots$ tam sayısında bir kütlesi varsa, bir Gauss kuralı sonsuz bir serinin yerine, fonksiyonun tam sayı olması gerekmeyen noktalardaki birkaç terimini koyar. İspatlar değişmez ve Favard teoremi daha genel hiçbir şeyin olanaklı olmadığını söyler.

## İspat olan bir hata kestirimi {#sec:opol-link-error link=C1}

Bir program @thm:opol-gauss-error teoremini doğrudan kullanamaz, çünkü $f^{(2n)}$'yi bilmez. Üç cevap yaygındır.

- C1, ortak düğümleri olan kuralları karşılaştırır. [[clenshaw-curtis-quadrature|Clenshaw-Curtis kuadratürü]] (@def:qdr-clenshaw-curtis) $\cos\frac{k\pi}{n}$ noktalarını kullanır. $n$ iki katına çıkarılırsa bütün eski değerler yeniden kullanılır. Gauss kurallarının bu özelliği yoktur (@pit:qdr-gauss-not-nested).
- [[adaptive-quadrature|Uyarlamalı kuadratür]] (@def:qdr-adaptive) her küçük aralıkta iki kuralı karşılaştırır ve farkın büyük olduğu aralıkları böler. Fark bir kestirimdir, bir sınır değildir.
- İki türevin işaretini biliyorsak iki kural her iki yandan birer sınır verir.

Son düşünce bu bölümü kullanır. $\mu$'nün desteği $[a, b]$ içinde olsun ve $[a, b]$ üzerinde $f^{(2n)} \ge 0$ olsun. @thm:opol-gauss-error gereğince $n$ düğümlü Gauss kuralı en çok $\int f \, d\mu$'dür. Bir Radau kuralının, aralığın bir ucunda bir düğümü daha vardır. $b$'de bir düğüm ve $n$ düğüm daha ile $2n$. dereceye kadar kesindir. Bu kuralı, $(b - x) \, d\mu$ ölçüsüyle @exr:opol-radau içindeki akıl yürütme verir. Hatası, $\frac{f^{(2n+1)}(\xi)}{(2n+1)!}$ çarpı, bir $q$ polinomu için $(x - b) \, q(x)^2$'nin integralidir ve bu integral negatiftir. İspat, $b$'de $f(b)$ değerini de alan bir interpolasyon polinomuyla, @thm:opol-gauss-error ispatıdır. Demek ki $f^{(2n+1)} \ge 0$ için kural en az $\int f \, d\mu$'dür. Golub ve Meurant böyle sınır çiftlerini matris fonksiyonlarının girdileri için kullanır [@golubmeurant2010].

::: example ex:opol-link-bounds (İki sınır)
Legendre ağırlığıyla $[-1, 1]$ üzerinde $f(x) = e^x$ olsun. Bütün türevler pozitiftir. 3 düğümlü Gauss kuralı $2.3503369$ verir. 1'de bir düğümü ve iki düğümü daha olan Radau kuralı $2.3513512$ verir. Demek ki başka hiçbir bilgi olmadan
$$ 2.3503369 \le \int_{-1}^1 e^x \, dx \le 2.3513512 . $$
Gerçek değer $2.3504024$'tür. 1 yerine $-1$ düğümüyle Radau kuralı $2.3495063$ verir. Bu bir alt sınırdır, çünkü o zaman çarpan $x + 1 \ge 0$'dır; 3 düğümlü Gauss kuralı ise daha iyidir.
:::

Nasıl seçmeli? Pürüzsüz bir fonksiyon için ucuz bir kural gerekiyorsa Gauss kuralını ya da Clenshaw-Curtis kuralını alın ve iki değer uyuşana kadar $n$'yi iki katına çıkarın. Uçlarda tekil bir çarpanı olan bir fonksiyon için bu çarpanın Gauss kuralını alın. Bilinmeyen bir yerde tepesi olan bir fonksiyon için uyarlamalı kuadratürü alın.

::: check chk:opol-link-numerical-integration
1. Legendre ağırlığı için C1'in $\alpha_k$ ve $\beta_k$ sayıları nelerdir?
2. $[-1, 1]$ üzerinde $f(x) = \frac{1}{2 + x}$ olsun. Gauss kuralı integralin hangi yanındadır? $1$'de bir düğümü olan ve $-1$'de bir düğümü olan Radau kuralları için durum nedir?
:::
