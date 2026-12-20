---
title: Notlar
source: content/F2-logic/05-first-order-languages/notes.md
source_hash: "62c13be1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

G. Frege'nin 1879 tarihli *Begriffsschrift* adlı eseri, niceleyicili mantık için ilk biçimsel dili verdi. Bu dil koşullu önermeyi, değillemeyi ve ispat kurallarını da içeriyordu [@frege1879]. Gösterimi iki boyutludur ve bütün nesneler üzerindeki niceleyicisi, bu bölümdeki $\forall$ sembolüdür.

C. S. Peirce, mantık cebiri üzerine 1885 tarihli bir makalesinde “niceleyici” sözcüğünü getirdi [@peirce1885]. İki niceleyiciyi, bütün nesneler üzerinde bir toplam ve bir çarpım olarak yazdı: $\exists x \, \varphi$ ifadesini $\varphi$'nin örneklerinin uzun bir “veya”sı olarak, $\forall x \, \varphi$ ifadesini ise uzun bir “ve”si olarak. Sonlu bir evrende @alg:fol-eval algoritmasının hesapladığı tam da budur.

A. Tarski'nin biçimselleştirilmiş dillerde doğruluk kavramı üzerine makalesi, bir formülün sağlanmasını formül üzerinde özyinelemeyle, bir cümlenin doğruluğunu da bundan tanımlar [@tarski1971]. @def:fol-satisfaction bu tanımın bir biçimidir ve @exr:fol-tarski-sequences onu dizilerle yapılan tanımla karşılaştırır.

## Buradan nereye

Bölüm 6, Bölüm 3'teki kurallara $\forall$, $\exists$ ve $=$ için doğal çıkarım kurallarını ekler. $\forall$ eleme ve $\exists$ giriş kuralları, @cor:fol-instance sonucunun kural olarak okunmasıdır ve bunların yan koşulları @def:fol-substitutable içindeki yerine konabilirliktir. Sağlamlık, türetimler üzerinde tümevarımla, @thm:fol-substitution ve @thm:fol-coincidence ile ispatlanır. Bölüm 7, kuralların her $\Gamma \models \varphi$ sonucunu türettiğini ispatlar. Bunu Bölüm 4'ün planıyla ve tanık olarak yeni sabit sembolleriyle yapar. Bölüm 8, kompaktlığı ve modellerin büyüklüğü üzerine Löwenheim ve Skolem teoremlerini ispatlar. Kompaktlık nedeniyle hiçbir cümle kümesinin modelleri tam olarak sonlu yapılar olamaz. Bölüm 9, $(\mathbb{Q}, <)$ ve $(\mathbb{R}, <)$ yapılarının aynı cümleleri sağladığını ispatlar ve formüllerin tanımladığı kümeleri inceler. F8 cildi, Model Teorisi, bu bölümlerden başlar.

## Başka kitaplar

H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], bu bölümün yaptığı gibi terimleri ve atomik formülleri Polonya biçiminde tanımlar, tek türlü okunabilirliği saymayla ispatlar ve yerine koymayı aynı yerine konabilir terim kavramıyla ele alır. H.-D. Ebbinghaus, J. Flum ve W. Thomas, *Mathematical Logic* [@ebbinghaus2021], sağlamayı atamalarla tanımlar ve çakışma, yerine koyma ve izomorfizma lemmalarını ispatlar. D. van Dalen, *Logic and Structure* [@vandalen2013], terimlerin ve formüllerin sözdiziminden önce yapıları tanıtır ve prenex biçimleri de ele alır.
