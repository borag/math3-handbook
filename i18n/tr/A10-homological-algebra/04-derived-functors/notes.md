---
title: "Notlar"
source: content/A10-homological-algebra/04-derived-functors/notes.md
source_hash: "31495fc3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarih

Cartan ve Eilenberg, konuya adını veren kitapta, modüllerin toplamsal funktörleri için türetilmiş funktörleri çözülümlerle tanımladı [@cartaneilenberg1956]. Bu tek tanımla grupların, birleşmeli cebirlerin ve Lie cebirlerinin homoloji teorilerini birleştirdiler. Bölüm 5-7 onları izler.

Leray'nin II. Dünya Savaşı'nda savaş esiri olarak topoloji üzerine yaptığı çalışma onu demetlere ve onların kohomolojisine götürdü; bunları 1946'da duyurdu [@leray1946]. Tanımı injektif çözülümler kullanmıyordu. Grothendieck, bir uzay üzerindeki değişmeli grup demetlerinin yeterince injektif nesnesi olan bir Abel kategorisi oluşturduğunu gördü. Böylece demet kohomolojisini bir türetilmiş funktör olarak tanımlayabildi [@grothendieck1957]. Delta funktörleri ve evrensel delta funktörleri de bu makaleye dayanır. Godement'in kitabı gevşek demetleri standart bir araç yaptı [@godement1958]. Konunun daha uzun bir tarihi [@weibel1999]'dadır.

Milnor, bir kulenin limitinin türetilmiş funktörünü $\Delta$'nın koçekirdeği olarak tanımladı; bu kurulumu Steenrod'dan almıştı [@milnor1962]. Onu CW komplekslerinin artan bir birleşiminin kohomolojisi için kullandı; orada @thm:drvf-milnor teoremindekiyle aynı tam dizi ortaya çıkar. Bu funktörün daha önceki iki incelemesinin adını verir: Yeh'nin 1959 tarihli tezi ve Roos'un çalışması [@roos1961]. @def:drvf-mittag-leffler tanımındaki koşul, Mittag-Leffler'in kutupları verilen fonksiyonlar üzerine teoremi nedeniyle onun adını taşır [@mittagleffler1884]. Bu teoremin ispatı, her disk üzerindeki seçimi, kendinden önceki disk üzerinde $0$'a yakın olan bir fonksiyonla düzeltir ve düzeltmeler yakınsar.

## Buradan nereye

Bölüm 5, $F = \operatorname{Hom}(M, -)$ ve $F = M \otimes -$ alır ve grupları Ext ve Tor'dur. Bölüm 6, herhangi bir grubun değişmezlerini alır. @eq:drvf-t1 içindeki $T^1$ grubu, o bölümün $C_2$ için birinci kohomoloji grubudur. Bölüm 10 bir bileşkenin türetilmiş funktörlerini bulur ve birçok kümeli bir örtünün kohomolojisini içerir. Bölüm 13'te, kohomoloji alınmadan önce, $F(I)$ kompleksinin kendisi türetilmiş funktörün değeridir. Şemaların kohomolojisi üzerine planlanan cilt @sec:drvf-sheaf kısmındaki demet kohomolojisini kullanacaktır.

Mathlib'de [@mathlib2026] @def:drvf-right için `CategoryTheory.Functor.rightDerived` vardır. Mathlib demet kohomolojisini Ext gruplarıyla, `CategoryTheory.Sheaf.H` olarak tanımlar. Gevşek demetlerin sınıfı `TopCat.Sheaf.IsFlasque`'tir ve @lem:drvf-flasque-sequence lemmasının 1. maddesi `TopCat.Sheaf.IsFlasque.epi_of_shortExact`'tir.

## Başka kitaplar

[@weibel1994, Bölüm 2] türetilmiş funktörleri ve delta funktörlerini, oradaki Kısım 3.5 ise türetilmiş limiti işler. [@gelfandmanin2003, Bölüm III] türetilmiş funktörlere türetilmiş kategori üzerinden ulaşır. [@godement1958] gevşek ve yumuşak demetler hakkında okumak için hâlâ iyi bir yerdir.
