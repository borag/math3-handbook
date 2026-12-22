---
title: Batırmalar, daldırmalar ve gömmeler
source: content/G4-manifolds/03-submersions-immersions/index.md
source_hash: "3714f542"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir pürüzsüz dönüşüm birçok biçimde difeomorfizma olmaktan çıkabilir. @fig:sie-opening içindeki (a) eğrisinin hızı hiçbir yerde sıfır olmaz ama eğri bir noktadan iki kez geçer. (b) panelindeki doğru bir simit üzerinde dolanır ve hiç kapanmaz, bu yüzden her noktasının yakınına tekrar tekrar döner. (c) panelindeki çemberler, $S^3$ küresinden $S^2$ küresine giden bir dönüşümün lifleridir ve bunlardan herhangi ikisi birbirine halka gibi geçmiştir. Üç dönüşümün de diferansiyellerinin rankı olabilecek en büyük değerdedir ama yine de farklı biçimlerde davranırlar.

::: figure fig:sie-opening {fig=g4-sie-opening width=1.0}
(a) $-\pi < t < \pi$ için $\beta(t) = (\sin 2t, \sin t)$ sekiz şekli. Aralığın iki ucu da $\beta(0)$ noktasına yaklaşır. (b) $0 \le t \le 10$ için, karşılıklı kenarları yapıştırılmış birim kare içinde çizilen simit üzerindeki $t \mapsto (t, \sqrt{2}\,t)$ doğrusu. (c) $S^3$'ün $\mathbb{R}^3$'e stereografik izdüşümünden sonra Hopf dönüşümü $S^3 \to S^2$'nin altı lifi; birim çember ve düşey eksen de iki lif daha oluşturur.
:::

Bu bölüm pürüzsüz dönüşümleri diferansiyellerinin rankına göre sınıflandırır. Bir daldırmanın diferansiyeli her noktada birebirdir, bir batırmanınki ise örtendir. Rank teoremi, sabit ranklı bir dönüşümün uygun haritalarda doğrusal bir izdüşüme benzediğini söyler. Ondan altmanifoldları bulmanın iki yolu çıkar: gömmelerin görüntüleri olarak ve regüler değerlerin seviye kümeleri olarak. İkinci yol, hiçbir harita yazmadan kürelerin, ortogonal grupların ve özel doğrusal grupların manifold olduğunu gösterir. Bölüm, (b) panelindeki doğru gibi daldırılmış altmanifoldlarla ve onların pürüzsüz dönüşümler arasındaki yeriyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir pürüzsüz dönüşümün rankını haritalarda hesaplamak ve kritik noktalarını bulmak;
- rank teoremini ifade etmek ve daldırmaların ile batırmaların yerel biçimlerini yazmak;
- birebir bir daldırmanın gömme olup olmadığına, has olma ya da kompaktlıkla karar vermek;
- bir alt kümenin gömülü altmanifold olduğunu dilim haritalarıyla, grafiklerle ya da regüler seviye kümeleriyle göstermek;
- $O(n)$, $SO(3)$, $SL(n, \mathbb{R})$ ve $O(2, 1)$ gruplarının boyutunu ve teğet uzaylarını hesaplamak;
- batırmaların yerel kesitlerini kullanmak ve Hopf dönüşümünün lifleri çember olan bir batırma olduğunu göstermek;
- gömülü ve daldırılmış altmanifoldları birbirinden ayırmak ve bir altmanifolda giden bir dönüşümün ne zaman pürüzsüz olduğunu bilmek;
- bir programla, bir diferansiyelin rankını tekil değerleri kullanarak ve Hopf dönüşümünün liflerini hesaplamak.

## Ön koşullar

Bölüm 2'den pürüzsüz dönüşümleri ve diferansiyelleri (@def:tgt-smooth-map, @def:tgt-differential), zincir kuralını (@thm:tgt-chain-rule), bir diferansiyelin haritalardaki matrisini (@prop:tgt-jacobian) ve manifoldlar için ters fonksiyon teoremini (@thm:tgt-inverse-function) bilmeniz gerekir. Bölüm 1'den manifold olarak küreleri, simiti ve $SO(3)$'ü (@thm:smf-sphere, @ex:smf-torus, @thm:smf-so3) bilmeniz gerekir. N2'den ters fonksiyon teoremini (@thm:inverse-function), açık kümeler arasındaki dönüşümlerin [[regular-value|regüler değerlerini]] (@def:regular-value) ve bir seviye kümesinin teğet uzayını (@prop:tangent-space-kernel) bilmeniz gerekir. G1'den [[top-embedding|gömmeleri]] (@def:tmap-embedding) ve [[proper-map|has dönüşümleri]] (@def:tcpt-proper) bilmeniz gerekir. A1'den bir doğrusal dönüşümün [[rank-of-map|rankını]] (@def:rank-of-map) bilmeniz gerekir.
