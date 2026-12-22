---
title: "x² + ny² biçimindeki asallar"
source: content/T2-algebraic-number-theory/08-quadratic-fields/01-qfld-opening.md
source_hash: "9c72fd5e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fermat teoremi hangi asalların iki karenin toplamı olduğunu söyler. $x^2 + ny^2$ sorusu küçük bir değişiklik gibi görünür, ama $n = 5$ için yeni bir şey olur.

## Tek bir cisim için iki form

$p$, $20$'yi bölmeyen bir asal olsun. $p = x^2 + 5y^2$ ise $p$, $y$'yi bölmez ve $-5 \equiv (x/y)^2 \pmod p$ olur. Demek ki $-5$, $p$ modülünde bir karedir. Bunun karşıtı yanlıştır. $2^2 \equiv -5 \pmod 3$ ve $3^2 \equiv -5 \pmod 7$'dir, ama $x^2 + 5y^2$ hiçbir zaman $3$ ya da $7$ değildir.

Eksik olanı idealler açıklar. $-5$, $p$ modülünde bir kare olduğunda $\mathbb{Z}[\sqrt{-5}]$'te $\operatorname{N}\mathfrak{p} = p$ ile $(p) = \mathfrak{p}\mathfrak{p}'$ olur. $\mathfrak{p}$'nin bir $x + y\sqrt{-5}$ üreteci varsa $p = x^2 + 5y^2$'dir. Öteki asallar, $\mathfrak{p}$'nin esas olmadığı asallardır. Onlar için $\operatorname{Cl}(\mathbb{Q}(\sqrt{-5}))$'in iki sınıfı olduğunu kullanırız (@prop:dede-class-z-sqrt-5). $\mathfrak{p}_2 = \mathbb{Z}2 + \mathbb{Z}(1 + \sqrt{-5})$ ideali öteki sınıftadır. Demek ki $\mathfrak{p}_2$'nin bir $\xi = 2x + (1 + \sqrt{-5})y$ elemanı için $\mathfrak{p}\mathfrak{p}_2 = (\xi)$ olur ve şu geçerlidir:
$$ 2p = \operatorname{N}(\xi) = (2x + y)^2 + 5y^2 = 4x^2 + 4xy + 6y^2 . $$
Buradan $p = 2x^2 + 2xy + 3y^2$ çıkar. Bu, girişin ikinci formudur. $\mathfrak{p}_2$ ideali üzerindeki normun, $\mathfrak{p}_2$'nin normuna bölümüdür.

Demek ki $-5$'in, modülünde bir kare olduğu her $p \nmid 20$ asalı iki biçimden tam olarak birindedir. İkisinde birden olamaz, çünkü $\mathfrak{p}$ ya esastır ya da değildir ve hesap geriye doğru okunabilir. Bu adım aşağıdaki @lem:qfld-values lemmasıdır. Bütün idealler için aynı argüman, @fig:idfn-classes içinde, oradaki sınıra kadar, neden hiçbir sayının iki sınıfta birden bir norm olmadığını açıklar.

## Bir denklik neyi görebilir

İki tür asal, $20$ modülünde de birbirinden ayrılır. $p = x^2 + 5y^2$ tek sayıysa $x$ ve $y$'den biri çift sayıdır, dolayısıyla $p \equiv 1 \pmod 4$ olur. $5$ modülünde $p \equiv x^2 \equiv \pm 1$'dir. Birlikte $p \equiv 1$ ya da $9 \pmod{20}$ olur. $p = 2x^2 + 2xy + 3y^2$ tek sayıysa $y$ tek sayıdır ve şu geçerlidir:
$$ 2p = (2x + y)^2 + 5y^2 \equiv 1 + 5 = 6 \pmod 8 , $$
dolayısıyla $p \equiv 3 \pmod 4$ olur. $5$ modülünde $2p$ sayısı bir karedir, dolayısıyla $p \equiv \pm 2$'dir. Birlikte $p \equiv 3$ ya da $7 \pmod{20}$ olur.

Demek ki $n = 5$ için, $20$ modülünde bir denklik hangi form olduğunu belirler. $n = 14$ için bu başarısız olur. $23 = 3^2 + 14 \cdot 1^2$ ve $79 = 2 \cdot 6^2 + 7 \cdot 1^2$ asallarının ikisi de $56$ modülünde $23$'tür. Birincisi $x^2 + 14y^2$ biçimindedir, ikincisi değildir. Bu bölüm her iki olguyu da açıklar.

Planın üç adımı vardır. @sec:qfld-character kısmı, $p$'nin parçalanıp parçalanmadığı sorusunu $\lvert d \rvert$ modülünde bir karakterle yanıtlar. @sec:qfld-forms kısmı ideal sınıflarını indirgenmiş formlar olarak listeler. @sec:qfld-genus kısmı, bir denkliğin sınıfın ne kadarını görebileceğini bulur. Cevap şudur: kareler farkıyla sınıfı.

::: check chk:qfld-opening
1. $61$ ve $109$'u $x^2 + 5y^2$ olarak, $43$ ve $67$'yi $2x^2 + 2xy + 3y^2$ olarak yazın.
2. $2$ ve $5$ asalları $20$'yi böler. Bunlar iki biçimden hangisindedir?
3. $p$ ve $q$, $2x^2 + 2xy + 3y^2$ biçiminde asallar olsun. $pq = x^2 + 5y^2$'nin bir çözümü olduğunu göstermek için ideal sınıflarını kullanın ve $p = 3$, $q = 7$ için bir çözüm bulun.
:::
