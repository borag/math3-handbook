---
title: "Lie gruplarında kafesler: ilk örnekler ve Mahler kompaktlık ölçütü"
source: content/G12-lie-groups/12-lattices/index.md
source_hash: "e6a46544"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde, alanı $A$ olan bir bölge çizin. Sonra hücrelerinin alanı $1$ olan bütün kafesler arasından rastgele bir kafes seçin ve bölgede bulunan, sıfırdan farklı noktalarını sayın (@fig:mahl-opening). Bu sayının ortalaması her bölge için tam olarak $A$'dır. Rastgele bir kafes nasıl seçilebilir ve düzgün bir dağılım neden vardır?

::: figure fig:mahl-opening {fig=g12-mahl-opening width=1.0}
Hücrelerinin alanı $1$ olan üç rastgele kafes ve alanı $5$ olan bir bölge. Büyük noktalar, bölgedeki sıfırdan farklı kafes noktalarıdır. Sayılarının bütün kafesler üzerinden ortalaması $5$'tir.
:::

$\mathbb{R}^n$'de hücrelerinin hacmi $1$ olan kafesler, $X_n = SL(n, \mathbb{R})/SL(n, \mathbb{Z})$ uzayının noktalarıdır. $X_n$ üzerinde düzgün bir dağılım, toplam kütlesi $1$ olan değişmez bir ölçüdür. Böyle bir ölçü vardır, çünkü ayrık $SL(n, \mathbb{Z})$ grubu $SL(n, \mathbb{R})$ içinde büyüktür: bu Lie grubunda bir kafestir. Bu bölüm bu teoremi ispatlar ve $X_n$ uzayını kısa vektörleri, kuadratik formları ve kesirlerle yaklaşımı incelemek için kullanır.

Kısım 12.1 soruyu kesin hâle getirir. Kısım 12.2 bir Lie grubunda kafesi tanımlar. Kısım 12.3 ve 12.4, $SL(2, \mathbb{Z})$ ve $SL(n, \mathbb{Z})$'nin kafes olduğunu, tabanların indirgenmesiyle ispatlar. Kısım 12.5 $X_n$'nin kompakt alt kümelerini, Kısım 12.6 bir bölgedeki noktaların ortalama sayısını bulur. Kısım 12.7 bölüm uzayı kompakt olan bir kafes kurar. Kısım 12.8'de $X_2$ üzerindeki bir akışın yörüngeleri, bir gerçek sayıya kesirlerle ne kadar iyi yaklaşıldığını ölçer. Kısım 12.9'da algoritmalar vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit durumlarda ayrık bir alt grubun kafes olup olmadığına karar vermek ve eş hacmini hesaplamak;
- bir düzlem kafesinin bir tabanını indirgemek ve modüler bölgedeki noktasını bulmak;
- $SL(n, \mathbb{Z})$'nin $SL(n, \mathbb{R})$'de bir kafes olduğunu bir Siegel kümesiyle ispatlamak;
- bir kafesler kümesinin kapanışının kompakt olduğunu göstermek için Mahler ölçütünü kullanmak;
- rastgele kafesler üzerinden ortalama değerleri Siegel formülüyle hesaplamak;
- kesirlerle yaklaşım hakkındaki bir soruyu $X_2$'deki bir yörünge hakkında bir soruya çevirmek.

## Ön koşullar

Bölüm 2'den: $\mathbb{R}^n$'nin ayrık alt grupları. Bölüm 3'ten: $G/H$ bölüm uzayları ve yörüngeler. Bölüm 5'ten: Haar ölçüsü, modüler fonksiyon ve bölüm uzayları üzerinde değişmez ölçüler. A4'ten: $\mathbb{Z}^n$'nin alt grupları. N6'dan: Tonelli teoremi ve değişken değiştirme. Bölüm 8-11'in hiçbir sonucu gerekmez.
