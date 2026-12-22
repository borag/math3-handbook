---
title: "Sırada ne var"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/08-padl-next.md
source_hash: "a8e3fda8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}_p$'nin sonlu bir $F$ genişlemesine *yerel cisim* denir. @thm:padl-local-degree gereğince $K_{\mathfrak{p}}$ tamlamaları yerel cisimlerdir. $L/K$ sayı cisimlerinin bir genişlemesi olsun. O zaman $L$'nin $\mathfrak{p}$'nin üstündeki bir $\mathfrak{P}$ asalı bir $L_{\mathfrak{P}}/K_{\mathfrak{p}}$ genişlemesi verir. T5, yerel cisimler üzerine üç olguyu ispatlar.

- *Her seferinde tek bir asal.* Bir yerel cismin tek bir asalı vardır, dolayısıyla tam sayıları bir esas ideal bölgesidir ve $n = ef$'dir. $e = 1$ ise genişlemeye *dallanmamış*, $f = 1$ ise *tam dallanan* denir. Yerel cisimlerin her genişlemesi, dallanmamış bir genişlemenin ardından gelen tam dallanan bir genişlemedir.
- *Dallanmamış genişlemeler kolaydır.* Her $f$ için, izomorfizma farkıyla, $\mathbb{Q}_p$'nin derecesi $f$ olan tam olarak bir dallanmamış genişlemesi vardır. Onu, mertebesi $p^f - 1$ olan birim kökler üretir. Galois grubu devirlidir ve onu Kısım 4.8'in Frobenius elemanı üretir.
- *Ayrışma grubu bir Galois grubudur.* $L/K$ Galois ise $\mathfrak{P}$'nin Kısım 4.7'deki ayrışma grubu, $L_{\mathfrak{P}}/K_{\mathfrak{p}}$'nin Galois grubudur.

Bütün yerleri birlikte kullanmak için bütün tamlamalar birleştirilir. $\mathbb{Q}$'nun bir *adeli*, $x_\infty \in \mathbb{R}$, $x_p \in \mathbb{Q}_p$ ve sonlu sayıda $p$ dışında bütün $p$'ler için $x_p \in \mathbb{Z}_p$ olan bir $(x_\infty, x_2, x_3, x_5, \dots)$ ailesidir. Ters bir adeli olan bir adele *idel* denir. Sıfırdan farklı bir $x$ rasyonel sayısı $(x, x, x, \dots)$ idelini verir, çünkü sonlu sayıda $p$ dışında bütün $p$'ler için $x$, $\mathbb{Z}_p$'de bir birimdir. Çarpım formülü, bu idellerin $(x_v) \mapsto \prod_v \lvert x_v \rvert_v$ dönüşümünün çekirdeğinde olduğunu söyler. Bir $K$ sayı cisminin idelleri, $K$'nin bütün yerleriyle, aynı biçimde tanımlanır. T6, sınıf cismi teorisini bu grup üzerine kurar ve $K$'nin ideal sınıf grubu onun bölüm gruplarından biridir.
