---
title: Notlar
source: content/F2-logic/04-propositional-completeness/notes.md
source_hash: "21bac361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

E. Post'un 1921 tarihli makalesi doğruluk tablolarını bir yöntem olarak kullandı ve önerme mantığı için bir aksiyom sisteminin ispatlanabilir formüllerinin tam da totolojiler olduğunu ispatladı [@post1921]. Aynı makale, @exr:psc-post alıştırmasındaki tamlığın ikinci anlamını da ispatladı: ispatlanabilir olmayan hiçbir formül, çöküş olmadan yeni bir yasa olarak eklenemez.

W. Craig 1957'de birinci mertebeden mantık için interpolasyon teoremini ispatladı [@craig1957]. @exr:psc-interpolation bunun önerme mantığındaki durumudur ve @exr:psc-craig onun bu teoremi tanımlar için kullanışını izler.

N. G. de Bruijn ve P. Erdős 1951'de, sonlu alt çizgelerinin her birinin $k$ renkle boyaması varsa sonsuz bir çizgenin de $k$ renkle bir boyamasının olduğunu ispatladı [@debruijn1951]. @exr:psc-three-colors ve @exr:psc-de-bruijn-erdos bunu kompaktlıktan türetir. @sec:psc-konig kısmındaki sonsuz haritaların boyanması bunun bir durumudur.

## Buradan nereye

Bölüm 5 dili niceleyicilerle genişletir, Bölüm 6 doğal çıkarımı genişletir ve sağlamlığını @sec:psc-soundness kısmındaki gibi ispatlar. Bölüm 7, birinci mertebeden mantığın tamlığını bu bölümün planıyla ispatlar: tutarlı kümeler, maksimal tutarlı kümeler, bir doğruluk lemması ve kümeden okunan bir model. Oradaki yeni adım, varlıksal cümleler için tanıklar eklemektir. Bölüm 8, birinci mertebeden mantık için kompaktlığı @thm:psc-compactness ile aynı biçimde ispatlar ve onu birçok büyüklükte model kurmak için kullanır. F5, birinci mertebeden mantıkta türetilebilirliğin karar verilebilir olmadığını gösterir, bu yüzden @cor:psc-decidable için birinci mertebeden bir biçim yoktur. F13 başka ispat hesapları için tamlığı ispatlar.

## Başka kitaplar

D. van Dalen, *Logic and Structure* [@vandalen2013], doğal çıkarım için tamlığı bu bölümdeki gibi maksimal tutarlı kümelerle ispatlar ve sezgici mantık için Kripke modellerini ele alır. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], önce önerme mantığı için kompaktlığı hiçbir ispat sistemi kullanmadan doğrudan bir kuruluşla ispatlar, tamlığı ise daha sonra birinci mertebeden mantık için bir Hilbert sistemiyle ispatlar.
