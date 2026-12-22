---
title: Notlar
source: content/F7-type-theory/06-girard-normalization/notes.md
source_hash: "b1dc263f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tait, indirgenebilirliği 1967'de Gödel'in T sisteminin terimlerinin normalleştiğini ispatlamak için ortaya koydu [@tait1967]. Bu, Bölüm 2'deki yöntemdir. Girard bu yöntemi F sistemine, 1971'de yayımlanan İkinci İskandinav Mantık Sempozyumu konuşmasında genişletti [@girard1971]. Orada indirgenebilirlik adaylarını tanımladı, $\forall X$ niceleyicisini bütün adaylar üzerinde bir kesişim olarak okudu ve bu sonucu ikinci mertebeden aritmetik için kesme elemesini ispatlamakta kullandı. Aynı makale, başlığının söylediği gibi, Gödel'in yorumunu ikinci mertebeden aritmetiğe genişletti. 1972 tarihli tezi yöntemi F$\omega$ sistemine genişletti, ikinci mertebeden aritmetiğin F sistemindeki, @thm:girsn-unprovable teoreminin arkasında duran yorumunu tam olarak verdi ve terimlerin tanımladığı fonksiyonları karakterize etti [@girard1972].

@prop:girsn-ackermann içindeki fonksiyon, Ackermann'ın üç argümanlı fonksiyonuna dayanır [@ackermann1928]. @def:prec-ackermann içindeki iki argümanlı biçim Péter ve Robinson'dan gelir [@peter1935; @robinson1948].

Gallier, farklı yazarların adaylara koyduğu koşulları F sistemi ve genişlemeleri için karşılaştırdı [@gallier1990]. @exr:girsn-gallier1990 bu karşılaştırmalardan birini doymuş kümelerle izler.

## Buradan nereye

Bölüm 7, yapılar hesabının güçlü normalleşmesini ifade eder. Bunun ispatları, bu bölümdeki adayları genişletir. Bölüm 10, `Prop` evreninin impredikatifliğine döner. Bu özellik @sec:girsn-lean kısmındaki tanımları mümkün kıldı. Bölüm 13, Girard'ın teoremini, bir tip teorisinin gücünü onun tutarlılığını ispatlayan aritmetikle ölçen sonuçlar arasına yerleştirir.

## Başka kitaplar

[@girard1989], bu bölümdeki ispatı Girard'ın kendi biçiminde, CR1, CR2 ve CR3 koşullarıyla verir. Temsil teoremini de ana hatlarıyla verir. [@gallier1990], F sistemi ve genişlemeleri için yöntemin çeşitlemeleri üzerine uzun bir derlemedir.
