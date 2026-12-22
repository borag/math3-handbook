---
title: Notlar
source: content/A5-galois-theory/06-galois-fundamental-theorem/notes.md
source_hash: "06d0bb04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Galois, bu teoremi içeren makaleyi 1830 ve 1831 yıllarında yazdı. Makale, ölümünden on dört yıl sonra, 1846'da basıldı [@galois1846]. Bir denklemin grubuyla, köklerinin permütasyonlarından oluşan bir küme olarak çalıştı. Bu permütasyonlar, @exr:ftgt-galois1846 ile verilen kabul edilebilir permütasyonlardır. İlk önermesi şunu söyler: köklerin, değeri grup altında değişmeyen bir rasyonel fonksiyonu taban üzerinde rasyoneldir ve karşıtı da doğrudur. Bu, @thm:ftgt-galois-equiv teoremindeki (d) koşuludur. Yardımcı bir denklemin bir kökünü ekleme işlemi ve grubun bir alt gruba küçülmesi, @thm:ftgt-fundamental teoreminin ilk yarısıdır. Galois'nın cisimleri ve bölüm grupları yoktu ve eşlemeyi bir birebir örten fonksiyon olarak ifade etmedi.

Dedekind, teoriyi cisimler ve onların otomorfizmaları diliyle yeniden kurdu. Dirichlet'nin sayı teorisi derslerine yazdığı XI. Ek [@dedekind1894], bir alt cisim üzerindeki normal bir cismin grubunu bir dönüşümler grubu olarak ele alır. Ek, farklı cisim homomorfizmalarının bağımsızlığını ispatlar. Bu, @thm:ftgt-dedekind teoremidir. Artin'in Notre Dame dersleri [@artin1944] bu bölümün biçimini verdi. Artin, otomorfizmaların sonlu bir grubundan yola çıktı, $[L : L^H] = \lvert H\rvert$ eşitliğini doğrusal cebirle ispatladı (@thm:ftgt-artin) ve eşlemeyi ilkel elemanı hiç kullanmadan elde etti. @sec:ftgt-consequences kısmındaki cebirin temel teoreminin, Sylow teoremi ve $\mathbb{C}$'nin ikinci dereceden genişlemesinin bulunmaması ile yapılan ispatı da Artin'e aittir.

Kleiner [@kleiner2007], Lagrange ve Galois'dan Dedekind ve Artin'e geçişi izler. Tignol [@tignol2016] ise Galois'nın makalesini ayrıntılı biçimde okur ve önermelerinin gerekçelerini modern terimlerle verir.

## Buradan nereye

Bölüm 7, eşlemeyi siklotomik cisimlere uygular. $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$ olur ve @fig:ftgt-zeta7-preview içindeki $\mathbb{Q}(\zeta_7)$ alt cisimleri ilk örnektir. Bölüm 8, yeterince birim kökü olan bir cismin devirli bir genişlemesinin bir kökle üretildiğini ispatlamak için @thm:ftgt-dedekind teoremini kullanır. Bunu @thm:ftgt-fundamental teoreminin 3. maddesiyle birleştirerek köklerle çözülebilirlik için Galois ölçütünü ispatlar ve Bölüm 9 bu ölçütü beşinci dereceden denkleme uygular. Bölüm 10, verilen bir polinomun grubunu köklerinin bir permütasyon grubu olarak hesaplar ve @prop:ftgt-transitive ile başlar.

`galois` paketi, küçük bir permütasyon grubunun alt grup kafesini ve her sabit cisim için bir üreteci yörünge toplamlarıyla bulur. Mathlib'de [@mathlib2026], $L/K$ genişlemesinin otomorfizmaları `AlgEquiv` üzerine kurulu `L ≃ₐ[K] L` ile gösterilir. Bir polinomun grubu `Polynomial.Gal` ile gösterilir ve bu grup, `Polynomial.Gal.galActionHom_injective` ile kökler üzerinde sadık biçimde etki eder. İndirgenemez bir polinom için bu etki `Polynomial.Gal.galAction_isPretransitive` ile geçişlidir. Sabit cisimler `IntermediateField.fixedField` ile gösterilir ve @thm:ftgt-dedekind teoremi `linearIndependent_monoidHom` adını taşır. @thm:ftgt-artin teoremi `FixedPoints.finrank_eq_card` adını taşır. Galois genişlemeleri `IsGalois` sınıfıdır ve `IsGalois.tfae`, @thm:ftgt-galois-equiv teoremindeki denk koşulları listeler. @thm:ftgt-fundamental teoremindeki eşleme `IsGalois.intermediateFieldEquivSubgroup` adını taşır. İki ters yasası `IsGalois.fixedField_fixingSubgroup` ve `IntermediateField.fixingSubgroup_fixedField`, indeks `IntermediateField.finrank_eq_fixingSubgroup_index`, bölüm grubu ise `IsGalois.normalAutEquivQuotient` adını taşır. Cebirin temel teoremi `Complex.isAlgClosed` adını taşır ve Mathlib'de analizle ispatlanmıştır.

## Başka kitaplar

[@dummitfoote2004, Kısım 14.1], bir genişlemenin otomorfizma grubunu ve sabit cisimleri tanımlar. Kısım 14.2, temel teoremi ispatlar ve örnek olarak $\mathbb{Q}(\sqrt 2, \sqrt 3)$, $\mathbb{Q}(\sqrt[3]{2}, \omega)$ ve $x^4 - 2$ polinomunun parçalanma cismini verir. Kısım 14.4 bileşik genişlemeleri ekler, Kısım 14.6 ise üçüncü ve dördüncü dereceden polinomların gruplarını hesaplar.
