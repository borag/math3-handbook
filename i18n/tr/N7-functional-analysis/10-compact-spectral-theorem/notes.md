---
title: "Notlar"
source: content/N7-functional-analysis/10-compact-spectral-theorem/notes.md
source_hash: "b0036348"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert teoriyi 1904'te, integral denklemleri üzerine bildirilerinin ilkinde başlattı [@hilbert1904]. Sürekli simetrik çekirdekli bir denklemi doğrusal denklem sistemlerinin bir limiti olarak ele aldı ve fonksiyonları özfonksiyonlar cinsinden açtı. Schmidt 1907'de sonuçları, matrislerin hiçbir limitini kullanmadan ispatladı [@schmidt1907]. Aynı makalede simetrik olmayan bir çekirdeği fonksiyon çiftleri cinsinden, yani @eq:cst-schmidt biçiminde açtı ve, @exr:cst-schmidt-best alıştırmasındaki gibi, onun $N$ çarpımın toplamlarıyla en iyi yaklaşımını buldu.

Mercer 1909'da, pozitif türden sürekli bir çekirdeğin, özfonksiyon serisinin düzgün toplamı olduğunu ispatladı [@mercer1909]. Weyl 1912'de bir zarın özdeğerlerinin sayısı için @eq:cst-weyl yasasını buldu [@weyl1912]. Fischer, kuadratik bir formun özdeğerlerinin min-max biçimini 1905'te bulmuştu [@fischer1905]. Courant 1920'de bunu diferansiyel operatörler için bir yöntem yaptı [@courant1920]. Riesz ile Szőkefalvi-Nagy'nin kitabı, bu bölümün teoremlerini soyut kompakt operatörler için, Kısım 10.2'nin sırasıyla ispatlar [@riesznagy1955].

## Buradan nereye

Bölüm 11, bir C*-cebirinin normal bir elemanının fonksiyonlarını tanımlar ve böylece @eq:cst-function tanımını kompakt bir operatörün özdeğerlerinden spektrumun tamamına genişletir. N12, spektral teoremi kompakt olmayan öz-eşlenik operatörler ve $-d^2/dx^2$ gibi sınırsız olanlar için, toplamın yerine spektrum üzerinden bir integral koyarak ispatlar.

## Başka kitaplar

[@lax2002, Bölüm 28 ile 30 arası] kompakt simetrik operatörler için spektral teoremi ispatlar, integral operatörlerinden ve diferansiyel operatörlerden örnekler verir ve tekil değerleri, iz sınıfını ve Hilbert-Schmidt sınıfını işler. [@brezis2011, Bölüm 6] teoremi kompakt operatörlerin spektral teorisiyle ispatlar ve Bölüm 8 onu Sturm-Liouville problemlerine uygular.

Mathlib'de karmaşık ya da gerçek bir Hilbert uzayı üzerindeki kompakt simetrik bir operatör için teorem vardır [@mathlib2026]. `ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot`, özuzayların yoğun bir alt uzay gerdiğini söyler; bu, @thm:cst-spectral teoreminin 3. maddesidir. Min-max ilkesi, Hilbert-Schmidt operatörleri, iz sınıfı ve Mercer teoremi henüz Mathlib'de yoktur.
