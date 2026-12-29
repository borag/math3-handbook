---
title: "Notlar"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/notes.md
source_hash: "c2a86c1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Serre demet kohomolojisini cebirsel varyetelere 1955'te getirdi [@serre1955]. Zariski topolojisinde birimin ayrışımları yoktur, dolayısıyla Leray ile Cartan'ın yöntemleri uygulanmıyordu. Grupları açık örtülerle, yani Čech yöntemiyle tanımladı ve uzun tam dizi yalnızca ihtiyaç duyduğu durumlarda elindeydi. Projektif uzaydaki bir varyete üzerindeki bir koherent demet için, boyutun üstünde $H^i = 0$ olduğunu ispatladı (No. 52). İki yıl sonra Grothendieck, $H^i(X, -)$'yi her uzay için bir türetilmiş funktör olarak tanımladı [@grothendieck1957]. Makalesinin 3.6 numaralı kısmında @thm:shfc-colimit ve, Teorem 3.6.5 olarak, @thm:shfc-vanishing vardır. Bir Noether uzayına Zariski uzayı der. Oradaki bir açıklama, teoremin Serre'in bir teoremini genelleştirdiğini söyler.

Gevşek demetler ve @eq:shfc-godement çözülümü Godement'dan gelir ve onun kitabı [@godement1958] teorinin tamamını verir. Leray'in demetler ve bir dönüşümün spektral dizisi üzerine çalışması A10'un notlarında (Bölüm 4 ve 10) anlatılır.

## Buradan nereye

Bölüm 2, bir afin şema üzerindeki bir kuazi koherent demetin yüksek kohomolojisi olmadığını ispatlar ve afin açık kümelerden oluşan bir açık örtüyü hesaplayabileceğiniz bir komplekse dönüştürür. Bölüm 3 bütün $H^i(\mathbb{P}^n_A, \mathcal{O}(d))$ gruplarını bulur. @eq:shfc-thickening-picard dizisi ve $R^if_\ast\mathcal{F}$ demetleri, şema aileleri için araçlardır.

Mathlib'de [@mathlib2026] $H^i(X, \mathcal{F})$ grubu, herhangi bir site üzerindeki değişmeli grup demetleri için, `CategoryTheory.Sheaf.H`'dir. Bağlantı dönüşümüyle birlikte uzun tam dizi `CategoryTheory.Sheaf.H.longSequence_exact`'tir. Gevşek demetler sınıfı `TopCat.Sheaf.IsFlasque`'tir. Bir şema üzerindeki modüllerin kategorisi `AlgebraicGeometry.Scheme.Modules`, direkt görüntü ise `AlgebraicGeometry.Scheme.Modules.pushforward`'dır. Orada @thm:shfc-compare teoremini, Noether uzayları için @thm:shfc-colimit teoremini ve @thm:shfc-vanishing teoremini bulamadık.

## Başka kitaplar

Hartshorne'da bu bölümün çoğu Kısım III.1 ve III.2'de, yüksek direkt görüntüler Kısım III.8'dedir [@hartshorne1977]. Stacks project torsorları ve $H^1$'i Kısım 20.4'te, gevşek demetleri Kısım 20.12'de ve sıfırlanma teoremini Kısım 20.20'de ele alır [@stacksproject2026].
