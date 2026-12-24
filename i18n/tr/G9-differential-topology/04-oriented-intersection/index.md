---
title: Yönlü kesişim teorisi ve Poincaré-Hopf teoremi
source: content/G9-differential-topology/04-oriented-intersection/index.md
source_hash: "5a2ffc3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küreyi tarayın, bir yerde saç dik durur. Bir simit üzerine oklar çizin, böyle bir yer gerekmez. Kapalı iki tel ilmeği izleyin, iki integralli bir formül size birinin öbürünün çevresini kaç kez dolandığını söyler. Cevaplar $2$, $0$ ve örneğin $-3$ tam sayılarıdır. Her biri, @fig:oint-opening içindeki gibi, işaret taşıyan kesişmelerden gelir. Hangi manifoldların sıfırı olmayan bir ok alanı vardır ve sıfırların işaretlerle sayılan sayısı neden yalnızca şekle bağlıdır?

::: figure fig:oint-opening {fig=g9-oint-opening width=0.9}
Yönlü $X$ eğrisinin yönlü $Z$ doğrusuyla her kesişmesinin işareti, $X$ soldan sağa gidiyorsa $+1$, aksi hâlde $-1$ olur. (a) Düzlemde toplam $0$'dır. (b) Kenarları yapıştırılmış bir kare olarak çizilen simit üzerinde, bükülmüş eğrinin toplamı $1 - 1 + 1 = 1$'dir.
:::

Bu bölüm işaretlerle sayar. Bölüm 3'teki sayım bir pariteydi, yönlendirmelerle bir tam sayı olur. Bu tam sayı bir küreye giden dönüşümleri sınıflandırır, Euler karakteristiğini bir alanın sıfırlarından hesaplar ve iki eğrinin nasıl kenetlendiğini ölçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir altmanifoldun ters görüntüsünü yönlendirmek ve bir sınırın getirdiği işareti hesaplamak;
- transversal bir resimden bir kesişim sayısını, bir dereceyi ve bir öz kesişimi hesaplamak;
- bir küreye giden iki dönüşümün homotop olup olmadığına ve bir dönüşümün bir sınırdan genişleyip genişlemediğine karar vermek;
- bir vektör alanının bir sıfırının indisini bulmak ve indislerin toplamını $\chi(M)$'yi hesaplamak ya da bir sıfırın var olduğunu ispatlamak için kullanmak;
- bir kesişim sayısını, formların bir çarpımının integraline dönüştürmek;
- bir dönüşümün sabit noktalarını, kohomoloji üzerindeki etkisinden yararlanarak işaretlerle saymak;
- bir kenetlenme sayısını üç yolla hesaplamak: bir derece olarak, bir eğrinin sınırladığı bir yüzeyden ve bir diyagramdan.

## Ön koşullar

Bölüm 2'den sınırı olan ters görüntülere (@thm:trnv-preimage-boundary), transversallik teoremlerine (@thm:trnv-homotopy, @cor:trnv-fixed-boundary, @thm:trnv-parametric), pürüzsüz yaklaşıma (@thm:trnv-whitney-approximation) ve kompakt bir altmanifoldun tüpüne (@lem:trnv-compact-tube) ihtiyacınız var. Bölüm 3'ten mod $2$ sayım fikrine (@def:mint-intersection-number, @thm:mint-homotopy) ihtiyacınız var. G4'ten [[orientation-of-manifold|yönlendirmelere]] ve [[boundary-orientation|sınır yönlendirmesine]] (@def:stk-boundary-orientation), Stokes teoremine (@thm:stk-stokes), [[de-rham-cohomology|de Rham kohomolojisine]] ve [[poincare-duality|Poincaré dualitesine]] (@prop:drc-poincare-duality), ayrıca [[degree-of-smooth-map|dereceye]] (@def:drc-degree) ihtiyacınız var. G5'ten [[fundamental-class|temel sınıfa]] (@thm:pdual-fundamental-class) ve [[lefschetz-number|Lefschetz sayısına]] (@def:lef-number) ihtiyacınız var.
