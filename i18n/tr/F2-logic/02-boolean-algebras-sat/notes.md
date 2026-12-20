---
title: Notlar
source: content/F2-logic/02-boolean-algebras-sat/notes.md
source_hash: "7798ee86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

G. Boole'un 1854 tarihli *Laws of Thought* adlı kitabı, mantığı sınıfların cebiri olarak ele aldı. Bütün sınıf için 1'i, boş sınıf için 0'ı kullandı [@boole1854]. E. V. Huntington 1904'te bu cebir için birkaç bağımsız postulat kümesi verdi ve her küme için hiçbir postulatın diğerlerinden çıkmadığını ispatladı [@huntington1904]. Birleşme özelliği onun ilk kümesindeki postulatlar arasında yoktur (@exr:bool-huntington). M. H. Stone 1936'da her Boole cebirinin bir küme cebirine izomorf olduğunu ispatladı. Bu ispatta noktaların yerini maksimal idealler alır [@stone1936] (@exr:bool-stone-ideals).

C. E. Shannon 1938'de Boole cebirini röle ve anahtar devrelerine uyguladı ve devreleri sadeleştirmek ve tasarlamak için kullandı (@exr:bool-shannon) [@shannon1938]. W. V. Quine 1952'de en kısa normal biçim problemini asal gerektirenlerle inceledi (@exr:bool-quine) [@quine1952].

M. Davis ve H. Putnam 1960'ta tümce kümeleri için kendi yöntemlerini verdi. Bu yöntem, birinci mertebeden mantık için geliştirilen bir yaklaşımın parçasıydı [@davis1960]. Yöntemin değişken eleme kuralı çok fazla bellek kullanıyordu. 1962'de M. Davis, G. Logemann ve D. Loveland bu kuralın yerine ayırmayı koydu [@davis1962]. Ortaya çıkan, @sec:bool-dpll kısmındaki DPLL algoritmasıdır. S. Cook 1971'de, deterministik olmayan bir makinenin polinom zamanda karar verdiği her problemin SAT'a indirgendiğini ispatladı [@cook1971]. A. Haken 1985'te güvercin yuvası formüllerinin çözümleme ile kısa çürütmelerinin olmadığını ispatladı [@haken1985].

## Buradan nereye

Bölüm 3, bir formülün totoloji olduğunu göstermek için ikinci bir yöntem verir: bir tablodan çok daha kısa olabilen bir türetim. Bölüm 4 iki yöntemin uyuştuğunu ispatlar ve kompaktlık ispatı, @lem:bool-ultrafilter-exists lemmasındaki gibi bir sıralama kullanır. Bölüm 8, bir kuvvet kümesinin ultrafiltrelerinden ultraçarpımlar kurar. F5 makineleri ve NP sınıfını tanımlar ve Cook teoremini ispatlar.

## Başka kitaplar

S. Givant ve P. Halmos, *Introduction to Boolean Algebras* [@givant2009], bu bölümün teorisini Stone uzayının topolojisiyle birlikte çok daha ileri götürür. H. Enderton'ın *A Mathematical Introduction to Logic* kitabı [@enderton2001, Kısım 1.5 ve 1.6], tam bağlaç kümelerini ve anahtarlama devrelerini ele alır.
