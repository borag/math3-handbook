---
title: "sl_2'nin temsilleri"
source: content/A9-lie-algebras/02-sl2-representations/index.md
source_hash: "16f3673e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y\, \partial/\partial x$ operatörü $x^3$'ü $3x^2y$'ye, sonra $6xy^2$'ye, sonra $6y^3$'e, sonra da $0$'a gönderir. $x\, \partial/\partial y$ operatörü yeniden yukarı çıkar ve ikisinin komütatörü her tek terimliyi ölçekler (@fig:sltw-opening). Bu üç operatör, $\mathfrak{sl}_2$'nin $f$, $e$ ve $h$ matrislerinin kurallarını sağlar. Demek ki derecesi $3$ olan polinomlar, boyutu $4$ olan bir modül oluşturur.

::: figure fig:sltw-opening {fig=a9-sltw-opening width=0.95}
Derecesi $3$ olan tek terimlilerin merdiveni. $f = y\, \partial/\partial x$ operatörü bir adım sağa, $e = x\, \partial/\partial y$ bir adım sola götürür; katsayılar okların üzerindedir. Her tek terimlinin altındaki sayı, onun $h = x\, \partial/\partial x - y\, \partial/\partial y$ için özdeğeridir.
:::

Bu bölüm, $\mathbb{C}$ üzerinde sonlu boyutlu başka indirgenemez modül olmadığını gösterir: her $m \ge 0$ derecesi için yalnız bir merdiven. Sonlu boyutlu her modül merdivenlerin bir direkt toplamıdır ve özdeğerleri saymak onları bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathfrak{sl}_2$'nin bir modülünün ağırlıklarını ve ilkel vektörlerini bulmak ve $[e, f^k]$ kuralını kullanmak;
- $\mathbb{C}$ üzerinde sonlu boyutlu indirgenemez modüllerin, her $m \ge 0$ tam sayısı için yalnız bir tane olmak üzere, $V(m)$ modülleri olduğunu ispatlamak ve matrislerini yazmak;
- bir modülün indirgenemez toplam terimlerini ağırlıklarının katlılıklarından okumak;
- bir Lie cebirinde bir sl2-üçlüsünü tanımak ve $\mathfrak{sl}_3$'ün adjoint modülünü bunların ikisi altında parçalarına ayırmak;
- $V(m) \otimes V(n)$ tensör çarpımlarını ve $V(1)$'in simetrik kuvvetlerini parçalarına ayırmak;
- $ef + fe + \tfrac12 h^2$ merkezî operatörüyle, $\mathbb{C}$ üzerinde sonlu boyutlu her modülün yarı basit olduğunu ispatlamak;
- karakteristik $3$'te, sonsuz boyutta ve $\mathbb{R}$ üzerinde neyin bozulduğunu örneklerle göstermek.

## Ön koşullar

Bölüm 1'den $\mathfrak{sl}_2$'nin $e, h, f$ tabanı ve parantezleri, [[lie-module|modüller]] ve [[irreducible-lie-module|indirgenemez modüller]], [[adjoint-representation|adjoint temsil]] ve modüllerin bölüm modülleri, direkt toplamları ve tensör çarpımları gerekir. A1'den [[eigenvector|özvektörler]] ve karakteristik polinom gerekir. A2'den [[tensor-product|tensör çarpımı]] (Bölüm 11), [[symmetric-power|simetrik kuvvetler]] ve [[exterior-power|dış kuvvetler]] (Bölüm 12) ve bir uzayın [[generalized-eigenspace|genelleştirilmiş özuzaylara]] ayrışması (Bölüm 6) gerekir. A6, Bölüm 10'dan [[schur-lemma|Schur lemması]] ve [[semisimple-module|yarı basit modüller]] gerekir. D2, Bölüm 4'ü yalnızca Kısım 2.9 kullanır.
