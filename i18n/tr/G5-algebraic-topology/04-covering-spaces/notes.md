---
title: "Notlar"
source: content/G5-algebraic-topology/04-covering-spaces/notes.md
source_hash: "4182b132"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Örtü uzayları, $\sqrt{z}$ ve $\log z$ gibi çok değerli fonksiyonların, düzlemin üzerinde yapraklar hâlinde duran Riemann yüzeylerinden gelir. Poincaré temel grubu 1895'te tanımladı [@poincare1895] ve grup ile bu yüzeyler arasındaki bağı uniformizasyon üzerine çalışmasında kullandı. Weyl'in Riemann yüzeyleri üzerine 1913 tarihli kitabı, örtü yüzeyinin ve @thm:covr-universal teoremindeki evrensel örtü yüzeyinin ilk özenli tanımını verdi.

Tietze 1908'de mercek uzaylarını, dolu bir mercekten yapıştırılan $3$ boyutlu uzaylar olarak betimledi [@tietze1908] ve temel grupları aynı olan iki kapalı manifoldun homeomorf olmak zorunda olup olmadığını sordu. Alexander 1919'da, ikisinin de grubu $\mathbb{Z}/5$ olmasına rağmen $L(5, 1)$ ile $L(5, 2)$'nin homeomorf olmadığını gösterdi. Reidemeister'ın 1935 tarihli sınıflandırması yeni bir değişmezi, burulmayı kullandı. Whitehead 1941'de bunları homotopi denkliği farkıyla sınıflandırdı.

Nielsen 1921'de serbest bir grubun sonlu üreteçli alt gruplarının serbest olduğunu ispatladı [@nielsen1921], Schreier ise 1927'de bunu, @prop:covr-schreier içindeki yan kümelerle ve çizgeyle bütün alt gruplara genişletti [@schreier1927]. Baer ve Levi örtü uzaylarıyla yapılan ispatı 1936'da verdi. Hall 1949'da serbest bir grubun sonlu indeksli alt gruplarını, $n$ nokta üzerindeki geçişli etkilerle saydı [@hall1949]. Artin örgü gruplarını 1925'te tanıttı [@artin1925], Fox ve Neuwirth ise 1962'de bunların konfigürasyon uzaylarının temel grupları olduğunu gösterdi. Stallings 1983'te katlamaları tanıttı [@stallings1983] ve bunlarla Howson'ın ve Marshall Hall'un @exr:covr-stallings-howson alıştırmasındaki teoremlerini yeniden ispatladı. Katlamalar bugün kombinatorik grup teorisinin standart bir algoritmasıdır.

## Buradan nereye

Bölüm 5, $\mathbb{R}P^n$'yi ve mercek uzaylarını, her boyutta bir hücresi olan CW kompleksleri olarak kurar. Bölüm 8 bunların homolojisini bu hücrelerden hesaplar ve homoloji de $L(7, 1)$'i $L(7, 2)$'den ayırt etmez. Bölüm 9 bunların kohomolojisini hesaplar. Bölüm 10, Borsuk-Ulam teoremini, $S^n \to \mathbb{R}P^n$ çift örtüsüyle ve $\mathbb{R}P^n$'nin kohomoloji halkasıyla bütün boyutlarda ispatlar. @sec:covr-graphs kısmındaki örtü çizgeleri, ağaçlar üzerinde etki eden gruplar teorisine götürür.

Mathlib'de [@mathlib2026] örtü dönüşümü `IsCoveringMap` ile yazılır. Yükseltmelerin tekliği `IsCoveringMap.eq_of_comp_eq`, homotopilerin yükseltilmesi `IsCoveringMap.liftHomotopy`, yükseltme ölçütü ise `IsCoveringMap.existsUnique_continuousMap_lifts_of_range_le`'dir. Bir lif üzerindeki etki `IsCoveringMap.monodromy`, güverte grubu `deck p` ile yazılır. @thm:covr-orbit teoreminin 3. maddesi, $G^{\mathrm{op}} \cong G$ karşıt grubuyla ifade edilen `IsQuotientCoveringMap.fundamentalGroupEquiv`'dir. Evrensel örtü ve sınıflandırma Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 1.3] yükseltme ölçütünü ve sınıflandırmayı, evrensel örtünün aynı kuruluşuyla ispatlar ve sekiz şeklinin $2$ ve $3$ yapraklı örtü uzaylarını çizer. Massey [@massey1991] örtü uzaylarını ve güverte gruplarını, çok sayıda alıştırmayla eksiksiz biçimde ele alır. Fulton [@fulton1995], teorinin kaynağı olan, bir noktası çıkarılmış düzlemin örtü uzaylarından ve Riemann yüzeylerinden başlar. Stillwell [@stillwell1993] örtü çizgelerini, Nielsen-Schreier teoremini ve mercek uzaylarını tarihleriyle birlikte işler.
