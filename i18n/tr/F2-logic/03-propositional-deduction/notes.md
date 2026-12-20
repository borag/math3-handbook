---
title: Notlar
source: content/F2-logic/03-propositional-deduction/notes.md
source_hash: "9fd00c98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

G. Frege'nin 1879 tarihli *Begriffsschrift* adlı eseri, koşullu önerme, değilleme ve niceleyicilerle mantık için ilk biçimsel dili verdi. Bu dilde aksiyomlar ve ispat kuralları vardı [@frege1879]. Önerme kısmında @exr:pnd-frege alıştırmasındaki altı aksiyom ve modus ponens bulunur. @sec:pnd-hilbert kısmındaki Hilbert sistemi de bu biçimdedir. Bu tür sistemlerin kuralları azdır. Bu yüzden onlar hakkındaki teoremlerin ispatı kısadır. Ama türetimleri uzundur ve bir matematikçinin akıl yürütme biçimini izlemez.

G. Gentzen doğal çıkarımı 1935'te yayımladı [@gentzen1935]. Amacı, gerçek akıl yürütmeye yakın bir hesap kurmaktı. Bu hesapta varsayımlar yapılır ve sonra kapatılır. Her bağlaca onu getiren ve onu kullanan kurallar verdi. Türetimleri, @sec:pnd-trees kısmındaki gibi, etiketli varsayımlarla ağaçlar olarak yazdı. Sezgici hesabı NJ ile klasik hesabı NK, değillemenin ele alınışı farkıyla, @sec:pnd-classical kısmındaki iki sistemdir (@exr:pnd-gentzen). Aynı makalede, @sec:pnd-hilbert kısmındaki sekans hesabını da verdi. Bu hesabın sezgici biçimi LJ, klasik biçimi LK'dir [@gentzen1935].

W. A. Howard 1969'da, doğal çıkarımın türetimlerini tipli lambda hesabının terimleriyle eşleyen bir el yazması yazdı. Bu yazı 1980'de basıldı [@howard1980]. Lean'in ispatları terim olarak kontrol edebilmesinin nedeni bu eşlemedir. Bunu @sec:pnd-lean kısmında görürsünüz.

## Buradan nereye

Bölüm 4, ancak ve ancak $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$ olduğunu ispatlar. Kompaktlığı ispatlamak için @prop:pnd-finite-assumptions sonucunu kullanır. Ayrıca $\nvdash_{\mathrm{i}} p \vee \neg p$ olduğunu gösteren üç doğruluk değerli tabloyu verir. Bölüm 6, bu bölümün sistemine niceleyiciler için kurallar ekler ve examples/F2/nd paketini genişletir. F4, bu bölümün kurallarını Lean terimleri ve taktikleri olarak kullanır. F7 ise tip teorisinde türetimlerle terimlerin eşlenmesini geliştirir. F13, dolambaçsız türetimleri ve sekans hesabını inceler.

## Başka kitaplar

D. van Dalen, *Logic and Structure* [@vandalen2013], doğal çıkarımı baştan sona ağaç biçiminde kullanır. Kripke modelleri ve Glivenko teoremiyle sezgici mantık üzerine bir bölümü de vardır. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], birinci mertebeden mantık için tek kuralı modus ponens olan bir Hilbert sistemi kullanır ve bu sistem için çıkarım teoremini ispatlar.
