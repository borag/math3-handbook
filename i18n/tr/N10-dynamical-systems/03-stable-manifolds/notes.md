---
title: Notlar
source: content/N10-dynamical-systems/03-stable-manifolds/notes.md
source_hash: "ca8fbf34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré, kararlı ve kararsız manifoldlarla üç cisim problemi üzerine yazdığı ödüllü makalesinde karşılaştı [@poincare1890]. Bunlara asimptotik yüzeyler dedi. Analitik bir sistemin hiperbolik periyodik yörüngesi için bu yüzeylerin var olduğunu kuvvet serileriyle ispatladı ve her ikisinin üzerinde yer alan çözümlere çift asimptotik adını verdi. Phragmén, ödülü kazanan sürümde bir hata buldu ve Poincaré makaleyi yeniden yazdı. Basılan sürüm, kısıtlı üç cisim probleminde bu yüzeylerin kesiştiğini ve bu kesişmenin dinamiği hiçbir serinin anlatamayacağı kadar karmaşık hâle getirdiğini gösterir. Bu, @sec:stm-homoclinic kısmındaki homoklinik yumaktır.

Jacques Hadamard geometrik ispatı 1901'de verdi [@hadamard1901]. Bir eğriyi dönüşümle ileri doğru itti ve görüntülerin bir değişmez eğriye yakınsadığını gösterdi. Bu, @sec:stm-graph-transform kısmındaki grafik dönüşümüdür. Oskar Perron analitik ispatı 1929'da verdi [@perron1929]: bir denge noktasına yakınsayan çözümler bir integral denklemini sağlar ve ardışık yaklaşım bu denklemi çözer. Bu, @sec:stm-perron kısmında anlatılmıştır. İki yöntem iki standart ispat hâline geldi. Hirsch, Pugh ve Shub'ın incelemesi [@hirsch1977] grafik dönüşümünü, @sec:stm-smoothness kısmındaki konilerle ve lif büzülmesiyle birlikte, değişmez manifoldlar üzerine genel bir teoriye dönüştürdü.

V. K. Melnikov, integralini 1963'te periyodik olarak pertürbe edilmiş bir eyerin kararlı ve kararsız manifoldları arasındaki uzaklığı ölçmek için getirdi [@melnikov1963]. Merkez manifoldu 1960'larda Pliss ve Kelley tarafından bulundu [@kelley1967]. Carr'ın kitabı [@carr1981] onun indirgenmesini uygulamalı dinamiğin standart bir aracı hâline getirdi.

## Buradan nereye

Bölüm 4, yapısal kararlılığı ifade etmek için kararlı ve kararsız manifoldları kullanır: kararlı ve kararsız manifoldları transversal olarak kesişen bir Morse-Smale sistemi, küçük pertürbasyonlar altında faz portresini korur. Bölüm 5, her yerel çatallanmayı merkez manifolduna indirger. @sec:stm-homoclinic kısmındaki transversal homoklinik nokta, Smale at nalının onun yakınında yer aldığı Bölüm 9'un ve oradaki dinamiğin kaotik olduğunu gösteren Bölüm 10'un başlangıcıdır. @fig:stm-opening içindeki Hénon dönüşümünün kararsız manifoldu, Bölüm 9 ve 10'da, garip çekicisinin iskeleti olarak yeniden karşımıza çıkar.

## Başka kitaplar

[@palis1982, Bölüm 2], dönüşümler ve akışlar için kararlı manifold teoremini grafik dönüşümüyle ispatlar ve transversal kesişimleri tartışır. [@guckenheimer1983, Bölüm 3 ve 4], merkez manifoldlarını ve Melnikov yöntemini mekanikten birçok örnekle ele alır. [@carr1981], merkez manifoldlarının ve onların kararlılık için kullanımının standart kısa anlatımıdır. [@hirsch1977], değişmez manifoldlar ve normal hiperbolik kümeler üzerine genel teoremleri ispatlar.

Mathlib'de kararlı manifold teoremi, merkez manifoldu ve Melnikov fonksiyonu yoktur [@mathlib2026]. Ama bu bölümün araçları vardır: `ContractingWith.fixedPoint` büzülme dönüşümü teoremi, `BoundedContinuousFunction` uzayı, `HasStrictFDerivAt.toOpenPartialHomeomorph` ters fonksiyon teoremi ve @exr:stm-lean içinde kullanılan `Function.iterate` yinelemeleri.
