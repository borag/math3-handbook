---
title: Notlar
source: content/A5-galois-theory/08-radicals/notes.md
source_hash: "f5142713"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Scipione del Ferro, $x^3 + px = q$ kübik denklemini 1515 dolaylarında çözdü ve yöntemi gizli tuttu. Tartaglia yöntemi 1535'te yeniden buldu ve 1539'da Cardano'ya bir şiir olarak anlattı. Cardano yöntemi, öğrencisi Ferrari'nin dördüncü dereceden denklem çözümüyle birlikte, 1545 tarihli Ars Magna'da yayımladı [@cardano1545] (@exr:kumm-ars-magna). Cardano pozitif sayılarla çalıştığı için terimlerin her dizilişi için ayrı bir kurala ihtiyaç duydu. Bombelli, 1572 tarihli Algebra'sında $x^3 = 15x + 4$ kübik denklemiyle karşılaştı. Formülün kökü olan 4'ü, $2 \pm 11i$ sayılarının küpkökleri aracılığıyla verdiğini gördü (@ex:kumm-bombelli) ve bu tür sayılarla hesap yapmak için kurallar yazdı.

Lagrange [@lagrange1771] ve Vandermonde [@vandermonde1771], 1771'de yöntemlerin neden işe yaradığını sordu. Lagrange, @def:kumm-resolvent tanımındaki rezolventleri buldu. Çözülmüş her denklemin, daha düşük dereceden bir yardımcı denklemi olduğunu gösterdi. Bu yardımcı denklemin kökleri, köklerin permütasyonlar altında az sayıda değer alan fonksiyonlarıdır (@exr:kumm-lagrange-quartic). Beşinci dereceden denklemde yardımcı denklemlerin derecesi 6 ya da daha fazladır ve Lagrange bir formülün var olduğundan şüphe etti. Galois [@galois1846] bu şüpheyi kendi ölçütüne dönüştürdü. Her denkleme bir grup bağladı ve bir $p$. dereceden kök eklemenin bu grup üzerinde nasıl etki ettiğini gösterdi. $p$. dereceden birim kökler mevcut olduğunda, yeni kök grubu indeksi 1 ya da $p$ olan bir normal alt gruba küçültür. Çalışması 1830'da yazıldı ve ancak 1846'da yayımlandı.

Kummer [@kummer1847], Fermat'nın son teoremi üzerindeki çalışmasında birim köklerin ve onların $p$. dereceden köklerinin ürettiği cisimleri inceledi. @def:kumm-kummer tanımındaki genişlemeler onun adını taşır. Hilbert'in sayı cisimleri üzerine raporu [@hilbert1897] zamanının teorisini bir araya getirdi ve onun doksanıncı teoremi @thm:kumm-hilbert90 teoremidir. Artin ve Schreier, @prop:kumm-artin-schreier önermesindeki genişlemeleri 1927'de gerçek kapalı cisimler üzerindeki çalışmalarında buldu.

## Buradan nereye

Bölüm 9, beşinci dereceden genel denklemin köklerle çözülemediğini ispatlamak için Galois ölçütünü kullanır ve $\mathbb{Q}$ üzerinde grubu $S_5$ olan beşinci dereceden polinomlar verir. Bölüm 10, üçüncü ve dördüncü dereceden denklemlerin Galois gruplarını diskriminant ve kübik rezolvent ile hesaplar. Bu kübik rezolvent @exr:kumm-lagrange-quartic alıştırmasındaki kübiktir. Bölüm 7'deki siklotomik cisimler, Kummer adımlarının ihtiyaç duyduğu birim kökleri sağlar. Sayılar teorisinde Kummer teorisi, $n$. dereceden birim kökleri içeren bir cismin üssü $n$ olan bütün Abel genişlemelerini tanımlar. Hilbert 90 teoremi, birinci kohomoloji grubunun sıfır olduğu ifadesine dönüşür.

`radicals` paketi Cardano formülünü, Ferrari yöntemini ve Lagrange rezolventini karmaşık kayan noktalı sayılarla uygular ve sonuçları Newton yöntemiyle kontrol eder. Ayrıca $F_{20}$, $S_4$ ve $S_5$ gruplarının türetilmiş serisini permütasyon grupları olarak hesaplar. Mathlib'de [@mathlib2026] `solvableByRad F E`, $E$ içindeki elemanlardan $F$ üzerinde köklerle çözülebilir olanların oluşturduğu ara cisimdir. @thm:kumm-criterion teoreminin bir yönü `isSolvable_gal_of_irreducible`'dir. Bu teorem, indirgenemez bir $q$ polinomunun bir kökü köklerle çözülebilirse $q$ polinomunun Galois grubunun çözülebilir olduğunu söyler. `gal_X_pow_sub_C_isSolvable` ve `gal_X_pow_sub_one_isSolvable`, $x^n - a$ ve $x^n - 1$ polinomlarının gruplarının çözülebilir olduğunu söyler (@exr:kumm-lean-x5-minus-2). Kummer teorisi için `isCyclic_of_isSplittingField_X_pow_sub_C`, $x^n - a$ indirgenemez olduğunda @thm:kumm-pure teoremidir, `autEquivRootsOfUnity` bundan sonra grubu $n$. dereceden birim köklerle özdeşleştirir ve `isCyclic_tfae`, @thm:kumm-pure ile @thm:kumm-cyclic teoremlerini birleştirir. Hilbert 90 teoremi, koçevrimler diliyle `groupCohomology.isMulCoboundary₁_of_isMulCocycle₁_of_aut_to_units`'tir.

## Başka kitaplar

[@dummitfoote2004, Kısım 14.6 ve 14.7], üçüncü ve dördüncü dereceden denklemlerin Galois gruplarını hesaplar ve köklerle çözülebilirlik ölçütünü Lagrange rezolventleri ve Kummer teorisiyle ispatlar. Artin [@artin1944], @sec:kumm-cyclic kısmında olduğu gibi, Hilbert 90 teoremini ve Kummer genişlemeleri teorisini karakterlerin bağımsızlığı ile ispatlar.
