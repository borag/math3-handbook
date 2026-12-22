---
title: "Örtü uzayları"
source: content/G5-algebraic-topology/04-covering-spaces/index.md
source_hash: "beda69d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2, çemberin grubunu her ilmeği gerçek doğrudaki bir yola yükselterek buldu. Doğru, çemberin üzerinde bir helis olarak durur ve çemberin her kısa yayının üzerinde, yayın kopyalarından oluşan bir yığındır (@fig:covr-opening). Bu bölüm bu türden bütün dönüşümleri, yani örtü dönüşümlerini inceler ve bunların temel grubun ikinci bir resmi olduğunu bulur.

::: figure fig:covr-opening {fig=g5-covr-opening width=0.85}
Çemberin üzerindeki helis. Çemberin $U$ açık yayının ters görüntüsü, her biri homeomorfizmayla $U$ üzerine giden ayrık yaylardan oluşan bir yığındır. $x_0$'daki $\omega_1$ ilmeği, helis üzerinde $0$'dan $1$'e giden yola yükselir ve $x_0$'ın üzerindeki noktalar tam sayılardır.
:::

$\pi_1(X)$'in alt grupları ile $X$'in örtü uzayları birbirine karşılık gelir. Bir örtü uzayı, yükseltmeleri ilmek olan ilmeklerin alt grubunu verir ve yaprak sayısı bu alt grubun indeksidir. Tersine, çok kötü davranmayan bir uzay için her alt grup bir örtü uzayından gelir ve aşikâr alt grup basit bağlantılı bir örtü uzayını, yani evrensel örtüyü verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün örtü dönüşümü olup olmadığına karar vermek ve yolları, homotopileri ve dönüşümleri bu dönüşüm boyunca yükseltmek;
- bir örtü uzayının alt grubunu, yaprak sayısını ve güverte grubunu hesaplamak;
- bir dönüşümün yükseltildiğini ya da sıfıra homotop olduğunu göstermek için yükseltme ölçütünü kullanmak;
- basit bağlantılı bir uzayın $Y / G$ yörünge uzayının, örneğin $\mathbb{R}P^n$'nin, Klein şişesinin ve mercek uzaylarının temel grubunu bulmak;
- evrensel örtüyü yol sınıflarından kurmak ve bir uzayın bağlantılı örtü uzaylarını, grubunun alt gruplarının eşlenik sınıflarıyla listelemek;
- bir buketin örtü çizgelerini çizmek, bir kelimenin serbest bir grubun bir alt grubunda olup olmadığına katlamayla karar vermek ve $n$ indeksli alt grupları Go paketi `covers` ile saymak.

## Ön koşullar

Bölüm 2'den temel gruba ve indüklenmiş homomorfizmalara (@def:fgrp-induced), taban noktası değişimine (@thm:fgrp-basepoint) ve homotopi değişmezliğine (@thm:fgrp-homotopy-invariance) ihtiyacınız var. Ayrıca [[loop-degree|bir ilmeğin derecesine]] (@def:fgrp-loop-degree) ve $\mathbb{R} \to S^1$ için yolların ve homotopilerin yükseltilmesine (@lem:fgrp-unique-lift, @prop:fgrp-homotopy-lifting, @thm:fgrp-circle) ihtiyacınız var. Bölüm 3'ten çember buketlerine ve çizgelerin gruplarına (@def:svk-bouquet, @thm:svk-graph-free, @cor:svk-graph-rank) ihtiyacınız var. G1'den [[orbit-space|yörünge uzaylarına]] (@def:spq-orbit-space, @prop:spq-orbit-open) ve [[locally-path-connected|yerel yol bağlantılı uzaylara]] (@def:tcon-locally-path-connected, @thm:tcon-open-path-connected) ihtiyacınız var. A3'ten [[group-action|grup etkilerine]] (@def:act-action, @thm:act-orbit-stabilizer), bir alt grubun indeksine (@def:cos-index) ve [[normalizer|normalleyenlere]] ihtiyacınız var. Schreier çizgelerine ve Nielsen-Schreier teoremine (@prop:pres-schreier-index, @thm:pres-nielsen-schreier) de ihtiyacınız var.
