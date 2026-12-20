---
title: Notlar
source: content/A5-galois-theory/09-quintic/notes.md
source_hash: "10014c92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lagrange 1771'de 3. ve 4. dereceden denklemlerin formüllerinin neden işe yaradığını gösterdi ve 5. derece için böyle bir formülün var olduğundan şüphe etti. Ruffini [@ruffini1799], 1799'da imkânsızlığın ilk ispatını verdi. Bu ispat 500 sayfayı aşan iki ciltten oluşuyordu ve Ruffini ona birkaç kez geri döndü. Onun argümanı, beş kökün bir fonksiyonunun permütasyonlar altında aldığı değerleri sayar. Çok az okuyucu bu argümanı kabul etti ve argümanda bir boşluk vardı: bir formüldeki her köklü ifadenin köklerin rasyonel bir fonksiyonu olduğunu varsayıyordu (@exr:quin-ruffini1799). Cauchy 1815'te, beş değişkenli ve beşten az değer alan bir fonksiyonun bir ya da iki değer aldığını ispatladı. Bu, Ruffini'nin argümanının bir parçasıydı.

Abel teoremi 1824'te bir broşürde, tam hâliyle de Crelle'nin dergisinin ilk cildinde ispatladı [@abel1826b] ve boşluğu kapattı (@exr:quin-abel1826b). Abel 1829'da öldü. Galois [@galois1846] her denkleme bir grup bağladı, Bölüm 8'deki ölçütü ispatladı ve asal dereceli denklemler için @thm:quin-galois-prime ile verilen testi ortaya koydu. Galois'nın incelemesi 1846'da Liouville tarafından yayımlandı. Sturm [@sturm1835], sayısal bir denklemin gerçek köklerini ayırmak için bir yöntem olarak kendi adını taşıyan dizileri 1829'da buldu.

Bring, 1786'da 5. dereceden denklemi $x^5 + x + a$ biçimine indirgedi. Çalışması unutuldu ve Jerrard indirgemeyi 1834'te yeniden buldu. Hermite [@hermite1858], Kronecker ve Brioschi 1858'de Bring biçimini eliptik modüler fonksiyonlarla çözdü. Klein [@klein1884] bu çözümleri tek bir resimde birleştirdi ve ikosahedronun dönme grubunu merkeze koydu. Tignol [@tignol2016], Lagrange'dan Galois'ya uzanan hikâyeyi özgün argümanlarla anlatır.

## Buradan nereye

Bölüm 10, Galois gruplarını hesaplar. Diskriminant grubun $A_n$ içinde kalıp kalmadığına karar verir, rezolventler 4. dereceden bir denklemin grubunu bulur ve asallar modülünde indirgeme devir tipleri verir. Bu araçlarla $x^5 - x - 1$ ve $x^5 - 5x + 12$ denklemlerinin grupları sırasıyla $S_5$ ve $D_5$ çıkar. Ters problem, hangi grupların $\mathbb{Q}$ üzerinde ortaya çıktığını sorar. Simetrik grupların hepsi ortaya çıkar. Bunu, Hilbert'in indirgenemezlik teoremini @sec:quin-general içindeki genel polinoma uygulayarak görürüz.

`quintic` paketi, $\mathbb{Q}$ üzerinde Sturm dizileriyle gerçek kökleri kesin olarak sayar, Eisenstein ölçütünü test eder ve $x^5 + ax + b$ üç terimlilerini tarar (@exr:quin-compute-search). Bir grubun mertebesini, A3'teki Schreier-Sims algoritmasıyla üreteçlerinden hesaplar. $S_5$'in beş geçişli alt grubunun mertebelerini ve çözülebilirliğini, `radicals` paketinin türetilmiş serisiyle kontrol eder.

Mathlib'de [@mathlib2026], `Equiv.Perm.not_isSolvable` ifadesi, $X$ en az beş elemanlıysa $S_X$'in çözülebilir olmadığını söyler. `solvableByRad` ve `isSolvable_gal_of_irreducible` ise Galois ölçütünün bir yönünü verir. Birlikte, grubu $S_n$ ($n \ge 5$) olan indirgenemez bir polinomun hiçbir kökünün köklerle çözülebilir olmadığını gösterirler. `Equiv.Perm.closure_prime_cycle_swap` lemması @prop:quin-cycle-transposition ile aynı sonuçtur. `Equiv.Perm.closure_cycle_adjacent_swap` ise onun herhangi bir $n$ için komşu durumudur. `Equiv.Perm.subgroup_eq_top_of_swap_mem` lemması geçişlilik yerine $p$'nin $\lvert H\rvert$'yi böldüğünü varsayar ve @exr:quin-transitive-transposition alıştırmasındaki sonucu gerektirir. `Polynomial.Gal.card_complex_roots_eq_card_real_add_card_not_gal_inv` lemması, @prop:quin-conjugation içindeki gibi, karmaşık eşlenik almanın yerinden oynattığı kökleri sayar. `Polynomial.Gal.galActionHom_bijective_of_prime_degree` ise @thm:quin-prime-two-nonreal ile aynı sonuçtur: $\mathbb{Q}$ üzerinde indirgenemez, asal dereceli ve tam iki gerçek olmayan köke sahip bir $f$ için grubun kökler üzerindeki etkisi $S_p$'nin tamamıdır. Adı üs işaretiyle biten biçimi, bir ile üç arasında gerçek olmayan kök varsayar. Bu sayı çift olmak zorunda olduğundan iki demektir. Genel polinomun grubu ve $S_5$'in geçişli alt grupları henüz Mathlib'de yoktur.

## Başka kitaplar

[@dummitfoote2004, Kısım 14.6 ve 14.7], genel polinomun Galois grubunu hesaplar ve genel beşinci dereceden polinomun köklerle çözülebilir olmadığını ispatlar. Kitap $x^5 - 6x + 3$ denklemini, bizim $x^5 - 4x + 2$ denklemini ele aldığımız gibi ele alır. Tignol [@tignol2016], Lagrange, Ruffini, Abel ve Galois'yı kendi terimleriyle izler. Klein'ın dersleri [@klein1884], 5. dereceden denklem ve ikosahedron konusunda klasik anlatım olmayı sürdürür.
