---
title: Önerme formülleri ve doğruluk tabloları
source: content/F2-logic/01-propositional-formulas/index.md
source_hash: "97ba6f7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de $(p \wedge q) \Rightarrow \neg r$ formülünü yazdınız ve doğruluk tablosunu satır satır doldurdunuz. Formülü bir önermenin adı olarak ele aldınız ve doğruluk değeriyle ilgilendiniz. Bu bölümde formülün kendisi inceleme konusudur. Formül on sembolden oluşan bir dizgidir ve biz dizgilerle ilgili sorular soruyoruz. Hangi dizgiler formüldür? Bir dizgi iki farklı biçimde okunabilir mi? Bir program, metin olarak okuduğu bir formülün değerini nasıl hesaplar? @fig:plf-opening içindeki resim, bölümün birbirine bağladığı, tek bir formülün üç yüzünü gösteriyor: dizgi, oluşum ağacı ve doğruluk tablosu.

::: figure fig:plf-opening {fig=f2-plf-opening width=0.95}
$((p \wedge q) \to \neg r)$ formülü üç biçimde çizilmiş. Solda: on sembolünden oluşan dizgi. Ortada: ana bağlacı $\to$ kökte olan oluşum ağacı. Sağda: yalnızca $p$, $q$ ve $r$'nin üçünün de 1 değerini aldığı satırda 0 değerini veren doğruluk tablosu.
:::

Cevaplar özen ister, çünkü kitabın sonraki bütün konuları bunlara dayanır. Bölüm 3'teki bir ispat, formüllerden oluşan bir ağaçtır ve bir program onu sembol sembol denetler. Bölüm 4 ve 7'deki teoremler her formülün bir özelliği olduğunu söyler ve ispatları formüller üzerinde tümevarımla ilerler. Bölüm 5'teki doğruluk tanımı, formüller üzerinde bir özyinelemedir. Bu yüzden bu bölüm, kitabın en çok kullandığı üç aracı kurar. Bunlar, bir formülün tek bir oluşum ağacı olduğunu söyleyen tek türlü okunabilirlik teoremi, formüller üzerinde tümevarımla ispat ve formüller üzerinde özyinelemeyle tanımdır. Sonra önerme mantığının anlam tarafını, yani doğruluk atamalarını, sağlanabilir kümeleri ve anlamsal sonucu tanımlar ve doğruluk tablolarının maliyetiyle biter; bu maliyet Bölüm 2 ve 3'e götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sembol dizgisinin formül olup olmadığına karar vermek ve bir formülün oluşum ağacını çizmek;
- tek türlü okunabilirlik teoremini ispatlamak ve bir formülü bir programla okumak için kullanmak;
- tüm formüllerle ilgili bir olguyu formüller üzerinde tümevarımla ispatlamak ve formüller üzerinde özyinelemeyle bir fonksiyon tanımlamak;
- bir formülün bir doğruluk ataması altındaki değerini hesaplamak ve bu değerin yalnızca formülde geçen değişkenlere bağlı olduğunu ispatlamak;
- bir formül kümesinin sağlanabilir olup olmadığına ve $\Gamma \models \varphi$ olup olmadığına karar vermek, sonuç ile sağlanamazlık arasında geçiş yapmak;
- değişkenlerin yerine formüller koymak ve bir alt formülü ona denk bir formülle değiştirmek, her işlemin neyi koruduğunu söylemek;
- $n$ değişkenli doğruluk fonksiyonlarını saymak ve doğruluk tablolarının çok değişkenli formüllerde neden işe yaramadığını açıklamak.

## Ön koşullar

F1, Bölüm 1'i bilmeniz gerekir: bağlaçlar (@def:connective), doğruluk tabloları ve @alg:truth-table, totolojiler (@def:tautology), mantıksal denklik (@def:logical-equivalence) ve geçerli çıkarımlar (@def:stmt-valid-argument). F1, Bölüm 7'den tümevarımı, güçlü tümevarımı (@thm:strong-induction) ve özyinelemeli tanımları, Bölüm 11'den özyineleme teoremini (@thm:recursion-theorem) bilmeniz gerekir. F1, Bölüm 5'ten fonksiyonları ve sonlu dizileri bilmeniz gerekir. @sec:f2-are-you-ready kısmındaki sorular bu bilgileri test eder.
