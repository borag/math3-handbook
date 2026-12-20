---
title: Notlar
source: content/F2-logic/06-first-order-deduction/notes.md
source_hash: "942ceb32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

G. Gentzen'in 1935 tarihli makalesi, niceleyiciler için doğal çıkarım kurallarını, Bölüm 3'teki bağlaçların kurallarıyla birlikte verir [@gentzen1935]. *Eigenvariable* sözcüğü ona aittir: ${\forall}\mathrm{I}$ ya da ${\exists}\mathrm{E}$ adımındaki serbest değişkeni, yani o adıma ait olan değişkeni adlandırır. Onun hesabında serbest ve bağlı değişkenler farklı harflerle yazılır. @exr:fnd-gentzen alıştırması bunu bu bölümün kurallarıyla karşılaştırır.

## Buradan nereye

Bölüm 7, @thm:fnd-soundness teoreminin karşıtını ispatlar: her $\Gamma \models \varphi$ sonucunun bir türetimi vardır. İspat, tutarlı bir teorinin kapalı terimlerinden bir yapı kurar. Terimlerin ispatlanabilir denklemlere göre bölümünü iyi tanımlı yapmak için @sec:fnd-equality kısmındaki eşitlik kurallarını, tanık eklemek için de $\exists$ kurallarını kullanır. Bölüm 8, modellerin büyüklükleri üzerindeki sonuçları çıkarır. Bölüm 9 ise tanımlanabilir kümeleri incelemek için teorileri ve onların modellerini kullanır. Bölüm 10 ve 11 tek bir teoride, Peano aritmetiğinde çalışır; orada türetimler, teorinin hakkında konuşabildiği sayılara dönüşür. F13 cildi, İspat Teorisi, türetimlerin biçimini, örneğin @exr:fnd-gentzen alıştırmasındaki alt formül özelliğini inceler.

## Başka kitaplar

D. van Dalen, *Logic and Structure* [@vandalen2013], birinci mertebeden mantık için doğal çıkarımı bu bölümdeki ağaç biçiminde verir. Ayrıca sezgici mantığı ve @exr:fnd-drinker-intuitionistic alıştırmasında kullanılan Kripke modellerini işler. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001] ve H.-D. Ebbinghaus, J. Flum ve W. Thomas, *Mathematical Logic* [@ebbinghaus2021] başka hesaplar kullanır: birincisi, @exr:fnd-hilbert alıştırmasındaki gibi bir Hilbert sistemi, ikincisi bir sekans hesabı. Bu kitapların sağlamlık ve tamlık teoremleri bu ciltteki teoremlerle aynıdır, bu yüzden bu hesapların her biri aynı sonuçları türetir.
