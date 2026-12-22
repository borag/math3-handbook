---
title: "Notlar"
source: content/T2-algebraic-number-theory/07-unit-theorem/notes.md
source_hash: "581309d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Gerçek kuadratik cisimler durumu Pell denklemidir ve T1 onun uzun tarihini anlatır. Lenstra, denklemin bugün büyük sayılar için nasıl çözüldüğünü açıklar [@lenstra2002]. Dirichlet 1846'da, bir $\vartheta$ cebirsel tam sayısı için $\mathbb{Z}[\vartheta]$ halkasının birimlerini belirledi [@dirichlet1846]. Kübik durumu daha önce ele almıştı. Bildirisi bir taslaktı ve ayrıntıları daha sonra öğrencisi Bachmann verdi. Elstrodt bu öyküyü ve ayrıca Kummer'in bir sözünü anlatır: Dirichlet ispatın fikrini, Roma'da Sistina Şapeli'nde Paskalya müziğini dinlerken buldu [@elstrodt2007]. Jacobi teoremi sayı teorisinin en önemlilerinden, ama aynı zamanda en dikenlilerinden biri diye nitelendirdi. Dirichlet birimleri elde etmek için güvercin yuvası ilkesini kullandı. Dışbükey bir cisimden geçen yol, Bölüm 5'teki gibi, Minkowski teoremine dayanır [@minkowski1896].

Bütün eşlenikleri birim diskte bulunan tam sayılar üzerine Kronecker teoremi 1857'dendir [@kronecker1857]. Bu bölümde, logaritmaların çekirdeğini ve bir CM cismindeki $u/\bar u$ oranını verir.

@lem:unth-artin lemmasındaki sınır, Emil Artin'in 1956 ve 1957'deki derslerindendir [@artin1959, s. 169-170].

Remak, regülatörün hangi cisimler için diskriminantı denetlediğini sordu [@remak1952]. Tam olarak CM cisimlerinin dışarıda bırakılması gerektiğini buldu. Makalesi 1938'de sunuldu ve ölümünden sonra, 1952'de basıldı.

Birimlerde $x + y = 1$ denklemi Siegel'e [@siegel1921a] ve $\mathbb{Q}$'daki sonlu sayıda asal için Mahler'e [@mahler1933] geri gider. Parry'nin 1950 tarihli teoremi, bir sayı cisminin $S$-birimleri durumunu içerir [@parry1950]. Evertse ve Győry, sonlu üreteçli bölgelere ve hesaplanabilen sınırlara kadar, sonraki tarihi betimler [@evertsegyory2013].

## Buradan nereye

Bölüm 8 gerçek kuadratik cisimlere geri döner. Orada temel birim, indirgenmiş formların bir devrinin çevresinde bir turdur. Bölüm 9, $\mathbb{Q}(\zeta_p)$'nin birçok birimini betimler ve her birimin bir birim kök ile gerçek bir birimin çarpımı olduğunu kullanır. Bölüm 10'da regülatör, $K$'nin zeta fonksiyonunun rezidüsünün formülünde sınıf sayısının yanında durur. Eliptik eğriler üzerinde iniş için T4 bu cildin iki olgusunu gerektirir: sınıf grubu sonludur ve $S$-birimler sonlu üreteçli bir grup oluşturur.

Mathlib'de [@mathlib2026] birimlerin logaritmik gömmesi `NumberField.Units.logEmbedding`'dir. Bir gömmeyi dışarıda bırakır, dolayısıyla değerleri bir hiperdüzlemi değil, bir $\mathbb{R}^r$ uzayını doldurur. Birim kafesi `NumberField.Units.unitLattice`'tir ve `NumberField.Units.unitLattice_rank` onun rankıdır. $u = \zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$ biçimi `NumberField.Units.exist_unique_eq_mul_prod`, regülatör ise `NumberField.Units.regulator`'dır. CM cisimleri için indeksin $1$ ya da $2$ olduğunu `NumberField.IsCMField.indexRealUnits_eq_one_or_two` söyler.

## Başka kitaplar

[@marcus2018] ve [@stewarttall2015], birim teoremini benzer bir düzeyde, birçok alıştırmayla ispatlar. [@neukirch1999, Bölüm I], sınıf grubunun ve birimlerin birlikte ortaya çıktığı bir ispat verir. [@cohen1993], derecesi daha yüksek olan cisimler için ikisinin de nasıl hesaplandığını açıklar.
