---
title: Notlar
source: content/D7-extremal-combinatorics/11-graph-limits/notes.md
source_hash: "1b5b9e4a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

L. Lovász ve B. Szegedy, grafonları yoğunlukları yakınsayan çizgelerin limitleri olarak tanıttı ve her grafonun böyle bir limit olduğunu gösterdi [@lovaszszegedy2006]. Uzayın kompaktlığı, düzenlilik lemmalarıyla bağlantılarıyla birlikte, bir sonraki makalelerinin konusudur [@lovaszszegedy2007]. C. Borgs, J. Chayes, L. Lovász, V. Sós ve K. Vesztergombi kesim uzaklığını geliştirdi ve yoğunlukların yakınsaması ile bu uzaklıkta yakınsamanın aynı şey olduğunu açık sınırlarla ispatladı [@borgs2008]. Kesim normunun kendisi, A. Frieze ve R. Kannan'ın matrisler üzerine çalışmasından gelir [@friezekannan1999]. Kuazi rastgele çizgeler teorinin ilk durumuydu: limitleri sabitlerdir [@chunggrahamwilson1989].

A. Sidorenko, iki parçalı çizgeler için eşitsizliğini integrallerin diliyle inceledi [@sidorenko1993]. Daha sonraki sonuçlar @sec:glim-status kısmındadır. @thm:glim-cfs için verilen ilk ispat, sonlu bir çizgede rastgele seçimler kullanan farklı bir akıl yürütmeydi [@conlonfoxsudakov2010]. Logaritmalı ispat, entropi ya da Jensen eşitsizliği kullanan birkaç ispattan biridir.

## Buradan nereye

D18 Rastgele Çizgeler cildi, rastgele çizgeleri ilk alt çizgelerden Hamilton döngülerine kadar izler. Az ayrıtlı çizgelerin, örneğin $n^{3/2}$ ayrıtlı olanların, hepsinin buradaki limiti 0'dır. Onlar için başka limitler gerekir.

## Başka kitaplar

Lovász, konunun standart kitabını yazdı [@lovasz2012]. Kitabın 7 ile 11 arasındaki bölümleri grafonları, kesim uzaklığını, örneklemeyi ve yakınsamayı daha genel önermelerle ve açık sabitlerle içerir. Zhao kısa bir giriş ve Sidorenko sanısı üzerine daha fazlasını verir [@zhao2023, Bölüm 4 ve 5]. Conlon ve Fox'un çıkarma lemmaları üzerine derleme makalesi, çıkarma lemmasının ispatlarını karşılaştırır [@conlonfox2013].

Mathlib, @sec:glim-compactness kısmının gerektirdiği martingal yakınsamasını içerir: `MeasureTheory.Submartingale.ae_tendsto_limitProcess`, $L^1$ içinde sınırlı olan bir alt martingal için limiti hemen her yerde verir [@mathlib2026]. Grafonlar, kesim normu ve kompaktlık teoremi, bulabildiğimiz kadarıyla, Mathlib'de yoktur.
