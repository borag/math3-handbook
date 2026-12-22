---
title: "Notlar"
source: content/A9-lie-algebras/09-dynkin-classification/notes.md
source_hash: "2bf50fd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Basit Lie cebirlerinin listesini Killing buldu. Makale dizisi 1888'de başladı [@killing1888]. İkincisi [@killing1888b] bir tabanın, bugün Cartan tam sayıları dediğimiz tam sayılarıyla çalışır ve $G_2$ cebirini içerir. İspatlarında boşluklar vardı ve listesi, rankı $4$ olan ve aynı cebir olan iki istisnai cebir içeriyordu. Cartan 1894 tarihli tezinde eksiksiz ispatlar verdi ve bu iki cebirin izomorf olduğunu gördü [@cartan1894]. Hawkins bu hikâyeyi ayrıntılarıyla anlatır [@hawkins2000], Coleman ise sınıflandırmayı içeren makaleyi betimler [@coleman1989].

Çizgeler kırk yıl sonra geldi. Coxeter onları, yansımalarla üretilen gruplar için kullandı [@coxeter1934]. Van der Waerden 1933'te kök sistemlerini geometriyle sınıflandırdı [@waerden1933]. Dynkin basit kökleri tanıttı ve bir tabanın diyagramını çizdi [@dynkin1947]. Bunlarla sınıflandırma kısaldı ve @thm:dynk-diagrams teoreminin ispatı onun yöntemini izler.

Killing ve Cartan her istisnai cebiri ayrı ayrı ele almak zorundaydı. Serre 1966'da, @def:dynk-serre-relations tanımındaki bağıntıların cebiri her Cartan matrisi için tanımladığını gösterdi [@serre1966]. Geck 2017'de matrislerle kısa bir kuruluş verdi [@geck2017]. Gabriel, A, D ve E diyagramlarını sadaklar üzerine teoreminde yeniden buldu [@gabriel1972]. Baez, oktonyonların beş istisnai cebirin hepsiyle nasıl ilişkili olduğunu açıklar [@baez2002].

## Buradan nereye

Bölüm 11 listedeki cebirlerin modüllerini bulur, Bölüm 12 bunların karakterlerini ve boyutlarını hesaplar. İkisi de Cartan matrisini kullanır. Daha genel tam sayı matrisleri için benzer bağıntılar sonsuz boyutlu cebirlere, A20'nin Kac-Moody cebirlerine götürür. A19, Gabriel teoremini ispatlar.

Mathlib'de [@mathlib2026] @def:dynk-cartan-matrix tanımındaki matris, indislerin sırası aynı olmak üzere `RootPairing.Base.cartanMatrix`'tir. Mathlib, @thm:dynk-cartan-determines teoremini `RootPairing.Base.equivOfCartanMatrixEq` olarak ifade eder. `CartanMatrix.A`, `CartanMatrix.B`, `CartanMatrix.C`, `CartanMatrix.D`, `CartanMatrix.E` ve `CartanMatrix.F₄` matrisleri bizimkilerle uyuşur; Lean $0$'dan başladığı için numaralar $1$ kaymıştır. `CartanMatrix.G₂` matrisi bizimkinin devriğidir, dolayısıyla birinci kökü uzun olandır.

`Matrix.ToLieAlgebra`, bir $A$ matrisinin Serre bağıntılarıyla bir Lie cebiri tanımlar, ama bunu $[H_i, E_j] = A_{ij}E_j$ ile yapar. Bizim gösterimimizde bu, $A$'nın devriği olan $C$ için $L(C)$'dir. Demek ki $n \geq 3$ olan `CartanMatrix.B` orada bizim $C_n$ tipimizin bağıntılarını verir. `RootPairing.GeckConstruction.lieAlgebra`, Geck'in kuruluşudur. Kullandığımız sürümde diyagramların sınıflandırılması, Serre teoremi ve basit cebirlerin sınıflandırılması Mathlib'de yoktur. Daha sonraki bir sürüm, diyagramların sınıflandırılmasını `Matrix.IsFiniteCartan.hasDynkinType` olarak içerir.

## Başka kitaplar

[@humphreys1972, Bölüm III] diyagramların sınıflandırılmasının aynı ispatını verir ve kitabın Kısım 18'i Serre teoremini ispatlar. [@erdmannwildon2006] diyagramların sınıflandırılmasını birçok ayrıntıyla verir ve Serre teoremini ispatı olmadan ifade eder. [@serre1966] bağıntıların kaynağıdır. [@fultonharris1991] diyagramların sınıflandırılmasını ve istisnai cebirlerin kuruluşlarını içerir. [@bourbaki1968] kitabının tabloları her tip için kökleri, en yüksek kökü ve Cartan matrisini listeler.
