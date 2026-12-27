---
title: Notlar
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/notes.md
source_hash: "3b4ccd9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Thue, denklemleri için sonluluğu 1909'da ispatladı [@thue1909]. Siegel 1921'de üssü iyileştirdi [@siegel1921a] ve 1929'da eğriler üzerindeki tam noktalar sorusunu çözdü [@siegel1929]. Mahler 1933'te verilen asalların kuvvetlerini ekledi [@mahler1933]. İlk açık sınırlar Baker'a aittir: 1964'te $\sqrt[3]2$ için [@baker1964] ve 1968'de bütün Thue denklemleri için [@baker1968b]. Győry 1979'da $S$-birim denkleminin çözümlerini sınırladı [@gyory1979], Evertse de 1984'te bu çözümlerin sayısını sınırladı [@evertse1984]. Kısım 10.5'teki ispat, Beukers ve Schlickewei'nin fikrini izler [@beukersschlickewei1996], ama onların sayımını içermez. Bennett'in teoremi 2001 tarihlidir [@bennett2001]. Evertse, Schlickewei ve Schmidt 2002'de çok sayıda toplananı ele aldı [@evertseschlickeweischmidt2002].

Stothers üç polinom üzerine teoremi 1981'de ispatladı [@stothers1981], Mason ise 1984'te [@mason1984]. abc sanısı, bildiğimiz hakemli literatürde, tartışmalı bir istisna dışında, çözülmemiştir. Mochizuki'nin 2021'de basılan makaleleri [@mochizuki2021] bir ispat iddia eder. Scholze ve Stix, bu ispatta neden bir boşluk gördüklerini 2018'de açıkladı [@scholzestix2018]. Mochizuki bir boşluk olduğunu kabul etmiyor. İddia genel olarak kabul görmüş değildir. 2026-12-25 itibarıyla, Aralık 2026 tarihli bir ön baskı da bir ispat iddia ediyor [@openai2026ak]. Bu ön baskı hakemli değildir.

## Buradan nereye

T4 eliptik eğriler üzerindeki tam noktaları ele alır. Mathlib'de [@mathlib2026] Mason ve Stothers teoremi `Polynomial.abc` adını taşır, `Set.unit` ise $S$-birimlerin grubudur.

## Başka kitaplar

Evertse ve Győry [@evertsegyory2015], birim denklemleri üzerine, açık sınırlar ve uygulamalar içeren bir kitaptır. Bombieri ve Gubler [@bombierigubler2006, Bölüm 5, 12 ve 14] birim denklemini, abc sanısını ve bu sanının bağlantılarını ele alır. Tzanakis ve de Weger [@tzanakisdeweger1989] Thue denklemlerinin uygulamada nasıl çözüleceğini gösterir.
