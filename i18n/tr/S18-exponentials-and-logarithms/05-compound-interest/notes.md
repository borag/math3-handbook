---
title: Notlar
source: content/S18-exponentials-and-logarithms/05-compound-interest/notes.md
source_hash: "798c0631"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Matbaadan önce bankacılar bileşik faiz tablolarını özel el yazmalarında tutardı. 1582'de Bruggeli Simon Stevin, basit ve bileşik faiz kurallarıyla birlikte bir faiz tabloları kitabı olan Tafelen van Interest'i yayımladı. Bu kitapla her tüccar bir bankanın hesaplarını kontrol edebiliyordu [@oconnor2004st]. Üç yıl sonra Stevin, ondalık kesirler üzerine küçük kitabını yazdı. Bu bölüm her oran için bu gösterimi kullanır.

@sec:cmpd-depreciation kısmının sonundaki soru Jacob Bernoulli'ye aittir. 1683'te, yıllık $\%100$ faizle duran bir paraya faiz altı ayda bir, ayda bir, günde bir ve böyle devam ederek eklenirse ne olacağını sordu. Çarpanın büyüdüğünü ama 3'ün altında kaldığını gördü [@maor1994]. Maor bu sorudan doğan sayının bütün hikâyesini anlatır ve Bölüm 6 bu soruyu ele alır.

## Buradan nereye

Bölüm 6, dönem sayısının sınırsız büyümesine izin verir ve $\left(1 + \frac1n\right)^n$ ifadesinin limitini bulur. Ayrıca her an eklenen faiz için kuralı verir. @sec:cmpd-yearly kısmındaki ve @exr:cmpd-two-accounts alıştırmasındaki “kaç yıl sonra?” soruları logaritma ister. Bölüm 7 logaritmayı tanımlar, Bölüm 9 denklemleri çözmek için onu kullanır. Bölüm 10, büyümeyi ikiye katlanma süresiyle ölçer ve para için 70 kuralını verir.

@prop:cmpd-sum önermesindeki toplam, bir geometrik dizinin ilk $n$ teriminin toplamıdır. S20 Diziler ve Seriler bunu her terim sayısı için ve sonsuz sayıda terim için de inceler. @exr:cmpd-forever alıştırmasındaki fonun bugünkü değeri böyle bir sonsuz toplamdır: $\frac{R}{1 + r} + \frac{R}{(1 + r)^2} + \dots = \frac{R}{r}$. N1 Analiz, $b^x$ fonksiyonunun türevini Bölüm 6'daki limitle bulur. Simmons [@simmons1981] ve Axler [@axler2012] bileşik faizi üniversite matematiğine hazırlık dersinde (precalculus) ele alır, Wu [@wu2020c] ise öğretmenler için açıklar.
