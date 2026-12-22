---
title: Distribüsyonlar ve Frobenius teoremi
source: content/G4-manifolds/11-frobenius/index.md
source_hash: "8a0ab12f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör alanı her noktada bir doğru verir ve Bölüm 5, bu doğruların her zaman eğrilere teğet olduğunu gösterdi. Bir düzlem alanı ise bunun yerine yüzeyler ister. $\mathbb{R}^3$ içindeki $dz = 0$ yatay düzlemleri, $z = c$ düzlemlerine teğettir. $\ker(dz - y \, dx)$ düzlemleri ise $y$ büyüdükçe giderek daha fazla eğilir ve ne kadar küçük olursa olsun hiçbir yüzey onlara teğet değildir. @fig:frb-opening iki düzlem alanını gösteriyor. Frobenius teoremi, bu iki durumdan hangisinin geçerli olduğuna Lie parantezinin karar verdiğini söyler.

::: figure fig:frb-opening {fig=g4-frb-opening width=1.0}
$\mathbb{R}^3$ içinde iki düzlem alanı. (a) Bir nokta ızgarasında $dz = 0$ yatay düzlemleri, $z = c$ yüzeyleri olarak üst üste dizilmiş. (b) Aynı noktalarda $\ker(dz - y \, dx)$ düzlemleri. Her biri $\partial/\partial y$ yönünü içerir ve $x$ yönündeki eğimi $y$'dir, bu yüzden düzlemler $y$ büyüdükçe döner. Hiçbir yüzey onlara teğet değildir.
:::

Kısım 11.1, pürüzsüz bir $k$-düzlemler alanı olan distribüsyonu tanımlar ve bölümün örneklerini verir. Kısım 11.2, integral manifoldlarını ve involütif distribüsyonları tanımlar ve integral manifoldları olan bir distribüsyonun involütif olduğunu ispatlar. Bir $\theta$ $1$-formunun çekirdeği için involütifliği $\theta \wedge d\theta = 0$ denklemine çevirir. Kısım 11.3, Frobenius teoremini Bölüm 5'teki akış kutusu teoreminden tümevarımla ispatlar ve değişmeli bağımsız alanların koordinat alanları olduğunu gösterir.

Kısım 11.4, integral manifoldlarını birbirine yapıştırarak bir yapraklanmanın yapraklarını kurar. Örnekleri orijin merkezli küreler, simit üzerindeki Kronecker doğruları ve dolu simidin Reeb yapraklanmasıdır. Kısım 11.5, teoremi $u_x = f$, $u_y = g$ toplam denklemlerine uygular. Kısım 11.6, teoremin geçersiz olduğu duruma döner: ilerleyen ve direksiyon kıran bir arabanın düzlemleri ve parantezlerin arabanın her konuma ulaşmasını sağladığını söyleyen Chow teoremi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir düzlem alanının involütif olup olmadığına, yerel bir çatının parantezleriyle ya da $\theta \wedge d\theta = 0$ ile karar vermek;
- Frobenius teoremini akış kutusu teoreminden ispatlamak ve örneklerde düz haritalar bulmak;
- değişmeli bağımsız alanlardan oluşan bir aileyi koordinat alanlarına düzleştirmek;
- kürelerle, Kronecker doğrularıyla ve Reeb ile verilen yapraklanmaların yapraklarını betimlemek;
- uyumlu bir $u_x = f$, $u_y = g$ toplam denklemini çözmek ve uyumluluk koşulunu test etmek;
- park eden bir arabanın yana doğru hareketini bir parantez olarak hesaplamak ve Chow teoremini ifade etmek;
- involütifliği test etmek ve düzlem alanlarını bilgisayarla izlemek.

## Ön koşullar

Bölüm 5: akışlar, Lie parantezi, dört akışın oluşturduğu boşluk, değişmeli akışlar ve akış kutusu teoremi. Bölüm 3: daldırılmış altmanifoldlar, rank teoremi ve simit üzerindeki yoğun doğru. Bölüm 6: altdemetler. Bölüm 8: dış türev ve onun değişmez formülü. Bölüm 10: Poincaré lemması. N2'den: kapalı $1$-formlar ve karışık kısmi türevlerin eşitliği.
