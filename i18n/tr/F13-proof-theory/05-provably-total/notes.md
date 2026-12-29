---
title: Notlar
source: content/F13-proof-theory/05-provably-total/notes.md
source_hash: "2496dd7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

G. H. Hardy, sayılabilir ordinaller boyunca fonksiyonları 1904'te, kümeler hakkında bir soru için tanımladı [@hardy1904]. Bir ardılda argümanı bir kaydırdı, bir limitte bir köşegen aldı. Kardinali $\aleph_1$ olan bir gerçek sayılar kümesi istiyordu. Bu fonksiyonların ispatları ölçtüğü çok sonra bulundu ve onun adı bu fonksiyonlarda kaldı.

A. Grzegorczyk 1953'te ilkel özyinelemeli fonksiyonları, $F_0, F_1, F_2, \dots$ gibi bir fonksiyon dizisiyle sınıflara ayırdı [@grzegorczyk1953]. M. Löb ve S. Wainer onun dizisini, her limit için sabit bir temel diziyle, $\varepsilon_0$'dan küçük ordinaller boyunca sürdürdü [@lobwainer1970a; @lobwainer1970b]. Aynı ciltte Wainer, bu fonksiyonların sınıflarının, ordinaller boyunca özyinelemeyle elde edilen sınıflar olduğunu gösterdi [@wainer1970]. H. Schwichtenberg aşağı yukarı aynı zamanda bu türden bir sonuç ispatladı [@schwichtenberg1971].

Aritmetiğin ispatlanabilir biçimde tam fonksiyonlarının ilk betimlemesi, 1952'de G. Kreisel'e aittir [@kreisel1952]. Kreisel, $\varepsilon_0$'dan küçük ordinaller boyunca özyinelemeleri ve Ackermann'ın yerine koyma yöntemi üzerine çalışmasını kullandı. Bu özyinelemelerin sınıflandırılmasıyla birlikte bu, @thm:ptot-classification teoremini verir. W. Buchholz ve S. Wainer, ordinaller boyunca özyineleme olmadan, bir ispattan sınıra giden doğrudan bir yol buldu [@buchholzwainer1987]. Büyümeyi sonsuz dallı türetimlerin içine koydular: her sekuentte bir ordinal ve bir sayı durur, kurallar da ikisinin nasıl değişebileceğini söyler. Biz Bölüm 4'ün adlarını oldukları gibi bırakır, bir yolu izler ve bu yolu denetimli bir diziyle ölçeriz. İki yol, aynı fonksiyonları ve kesme elemesinin aynı adımlarını kullanır.

## Yavaş büyüyen hiyerarşi

Aynı ordinallerle başka bir fonksiyon ailesi, *yavaş büyüyen hiyerarşi* vardır:
$$ G_0(n) = 0 , \qquad G_{\alpha + 1}(n) = G_\alpha(n) + 1 , \qquad G_\lambda(n) = G_{\lambda[n]}(n) . $$

(Bu $G_\alpha$'lar, @exr:ptot-n-iterations alıştırmasının $G_k$ fonksiyonları değildir.) Bir ardılda yineleme yapılmaz; 1 eklenir. $G_\alpha(n)$ değeri, $\alpha$'nın normal biçimindeki her $\omega$'nın yerine $n + 1$ yazınca çıkan sayıdır. Demek ki $e_n$ dizisiyle $G_{\varepsilon_0}$ bir kule gibi büyür ve $F_4$ ona baskındır. Aynı ordinallerle iki hiyerarşi birbirinden uzaktır. J.-Y. Girard, yavaş olanın hızlı olanı sonunda, $\varepsilon_0$'dan çok daha büyük bir ordinalde yakaladığını gösterdi [@girard1981]. E. Cichon ve S. Wainer ikisini daha ayrıntılı karşılaştırdı [@cichonwainer1983]. @exr:ptot-inverse alıştırmasının $v(a)$ sayısı bu türden bir değerdir ve içinde sayının küçük kaldığı bir Hardy yürüyüşünü sayar.

## Başka gelenekler

Birçok kitapta $F_{\alpha + 1}(n)$, $n$ kez yineler ve $\omega[n]$, $n$'dir. @exr:ptot-n-iterations gereğince bu, argümanı bir kaydırır ve hiçbir teoremi değiştirmez. Mathlib'de fonksiyon `ONote.fastGrowing`'dir. $n$ kez yineler, ama onda $\omega[n] = n + 1$'dir. Bu yüzden indisi 1 ve 2 olan fonksiyonları $2n$ ve $2^n n$'dir, limitlerdeki fonksiyonları da, argüman bir kaydırıldıktan sonra bile, bu bölümünkiler değildir. `ONote.fastGrowingε₀` fonksiyonu bizim $F_{\varepsilon_0}$'ımızın yerini tutar; ilk üç değeri 1, 2 ve 2048'dir. Aralık 2026'dan beri Mathlib'in bu parçası *deprecated* (kullanımdan kaldırılacak) işaretini taşır. Ackermann fonksiyonu Mathlib'de `ack`'tir ve `not_primrec₂_ack` onun ilkel özyinelemeli olmadığını söyler.

## Buradan nereye

Bölüm 6 sınıflandırmayı bir test olarak kullanır. Orada sayılar ya da sonlu kümeler hakkında bir ifade, $\alpha < \varepsilon_0$ olan bütün $F_\alpha$'lardan daha hızlı büyüyen bir fonksiyon verir ve bu yüzden $\mathsf{PA}$ ifadeyi ispatlamaz. Bölüm 7, ispatlardaki programları başka bir yöntemle bulur. Bölüm 8 daha az tümevarıma izin verir. Orada tümevarım aksiyomundaki niceleyiciler üzerindeki sınır daha küçük bir ordinal verir ve $k$ doğal sayılarıyla $F_k$ fonksiyonları geri gelir. Bölüm 9 daha aşağıya, fonksiyonları $2^x$ gibi bile büyümeyen teorilere iner.

## Başka kitaplar

Schwichtenberg ve Wainer'in kitabının Bölüm 4'ü [@schwichtenbergwainer2012] sınıflandırmayı Buchholz ve Wainer'in yöntemiyle ele alır. Aritmetiğin tümevarımı kısıtlanmış parçalarını da içerir. Fairtlough ve Wainer'in derleme makalesi [@fairtloughwainer1998] birkaç hiyerarşiyi karşılaştırır ve daha güçlü teorilere geçer. L. Beklemishev [@beklemishev2005] yansıma ilkelerini ve bunların teorilerin ordinalleri için kullanımını derler.
