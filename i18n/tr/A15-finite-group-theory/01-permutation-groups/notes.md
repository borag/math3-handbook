---
title: Notlar
source: content/A15-finite-group-theory/01-permutation-groups/notes.md
source_hash: "127531ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Galois, ilkel gruplar ile ilkel olmayan gruplar arasındaki farkı denklemler teorisindeki ana ayrım olarak gördü. Liouville'in 1846'da bastığı makaleleri, ilkel bir denklemin yalnızca derecesi bir asalın kuvvetiyse köklerle çözülebileceği ifadesini içerir [@galois1846]. Jordan'ın 1870 tarihli kitabı permütasyon gruplarının ilk uzun anlatımıdır ve $\mathbb{F}_p$ üzerindeki doğrusal grupları bu nedenle ele alır [@jordan1870]. Jordan 1872'de, geçişliliğin sınırları üzerine bir makalede, bütün çift permütasyonları içermeyen bir grubun ne kadar geçişli olabileceğini inceledi [@jordan1872]. @sec:prim-jordan kısmındaki teoremler onun bu yıllardaki çalışmasına dayanır.

Bochert, @exr:prim-bochert alıştırmasındaki sınırı 1889'da verdi [@bochert1889]. Burnside'ın 1911 tarihli kitabında, 2 kat geçişli ya da ilkel gruplar üzerine, minimal normal alt gruplarla birlikte bir bölüm vardır [@burnside1911]. Wielandt'ın dersleri konunun standart küçük kitabı oldu [@wielandt1964]. Bir grubun, ikililer üzerindeki yörüngeleri yoluyla, @sec:prim-orbitals kısmındaki çizgelerle incelenmesi büyük ölçüde Higman'a aittir [@higman1967].

Atkinson bloklar için algoritmayı 1975'te üç sayfada yayımladı [@atkinson1975]. Dixon 1969'da, rastgele iki permütasyonun $A_n$'yi ya da $S_n$'yi 1'e giden bir olasılıkla ürettiğini ispatladı [@dixon1969]. On iki kartın iki karıştırmasıyla ilgili bulmaca, Kriz ve Siegel'in popüler bir dergideki bir makalesindendir; makale onu bir bilgisayar oyunu olarak da sunar [@kriz2008].

## Buradan nereye

Bölüm 6, iki noktayı yalnızca birim elemanın sabit bıraktığı geçişli grupları inceler. Bölüm 8, $\mathrm{PSL}_n(q)$'nun basit olduğunu, doğrular üzerindeki 2 kat geçişli etkisiyle ispatlar. Bölüm 10, @thm:prim-two-minimal teoremini sürdürür: bütün ilkel grupları kaidelerinin biçimiyle betimler. Bölüm 11, iki karıştırmanın grubuna döner ve ona bir ad verir. D5'te aynı grup, on iki nokta üzerindeki bir blok tasarımının simetrilerinin grubu olarak geri gelir.

## Başka kitaplar

[@dixon1996, Bölüm 1-3] etkileri, blokları, orbital çizgeleri ve Jordan'ınki türünden teoremleri kapsar, [@dixon1996, Bölüm 7] ise çok kat geçişli gruplar üzerinedir. [@wielandt1964] kısadır ve hâlâ iyi okunur; etkiler sağdan yazılmıştır. [@praegerschneider2018, Bölüm 2 ve 3] permütasyon gruplarının minimal normal alt gruplarını modern yöntemlerle ele alır. Algoritmalar için [@seress2003] kitabına bakın: Bölüm 4'te sabitleyen zincirleri, Bölüm 5'te bloklar ve Bölüm 10'da $A_n$ ile $S_n$'nin tanınması vardır.

Mathlib'de bloklar `MulAction.IsBlock`, @thm:prim-blocks teoremindeki karşılıklılık `MulAction.block_stabilizerOrderIso`, ilkel etkiler `MulAction.IsPreprimitive`, çok kat geçişlilik `MulAction.IsMultiplyPretransitive` adıyla, Jordan'ın teoremleri ise `Mathlib/GroupTheory/GroupAction/Jordan.lean` dosyasında bulunur [@mathlib2026]. Orbital çizgeler ve @thm:prim-higman orada yoktur.
