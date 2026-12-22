---
title: Notlar
source: content/G5-algebraic-topology/01-homotopy/notes.md
source_hash: "91ed6643"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré'nin 1895 tarihli *Analysis situs* adlı eseri [@poincare1895], Betti sayılarıyla ve kapalı eğrilerin deformasyonlarından doğan, Bölüm 2'deki temel grupla cebirsel topolojiyi başlattı. Brouwer'in manifoldların dönüşümleri üzerine 1911 tarihli makalesi [@brouwer1911], sürekli dönüşüm ailelerini sistemli biçimde kullandı. Brouwer bir dönüşümün derecesini tanımladı, böyle bir ailede derecenin değişmediğini gösterdi ve yuvar için sabit nokta teoremini bu yöntemle ispatladı.

Hurewicz 1935'te her boyutun homotopi gruplarını tanımladı [@hurewicz1935]. Hatcher'ın kitabı [@hatcher2002, Bölüm 0], @thm:htpy-collapse ile @prop:htpy-hep-retract ifadelerinin bu bölümde kullanılan biçimini verir.

Stong 1966'da sonlu bir $T_0$ uzayının bir kısmi sıralama olduğunu ve bugün vuruş noktası denen noktaların çıkarılmasının homotopi tipine karar verdiğini gösterdi [@stong1966]. Makalesi @thm:htpy-stong ifadesini ispatlar. McCord aynı yıl her sonlu simpleksel kompleksin, yüzlerinin uzayı olan sonlu bir modeli olduğunu ve kompleksten bu modele zayıf bir homotopi denkliği bulunduğunu ispatladı [@mccord1966]. Böylece sonlu uzaylar, küçük olmalarına rağmen bütün sonlu çokyüzlülerin homolojisini taşır. Barmak'ın kitabı [@barmak2011] her iki sonucu ve sonraki teoriyi ele alır. Bu teori, sonlu bir uzayın daha zayıf bir çıkarma biçimiyle daha küçük bir uzaya ne zaman homotopi denk olduğunu da inceler.

## Buradan nereye

Bölüm 2, homotopi tipinin ilk değişmezi olan temel grubu kurar ve çemberin büzülebilir olmadığını gösterir. Bu, bu bölümün iki açık iddiasını karara bağlar: $S^1$ çemberi $D^2$ diskinin bir retraktı değildir ve çember harfleri büzülebilir değildir. Bölüm 3 çizgelere döner: @prop:htpy-graph-wedge, bu çizgelerin temel gruplarının hesabına dönüşür ve sekiz şeklinin çemberin homotopi tipine sahip olmadığı gösterilir. Bölüm 5, CW komplekslerini kurar ve CW çiftlerinin homotopi genişleme özelliğine sahip olduğunu ispatlar. Kısım 7.5, dört noktalı çemberin homolojisini hesaplar ve @exr:htpy-mccord alıştırmasındaki McCord teoremi, @sec:htpy-finite kısmındaki sonlu uzayları Bölüm 6'daki simpleksel komplekslere bağlar.

Mathlib'de [@mathlib2026] dönüşümlerin bir homotopisi `ContinuousMap.Homotopy`, homotop dönüşümler ise `ContinuousMap.Homotopic` ile yazılır. Bir kümeye göre homotopi `ContinuousMap.HomotopyRel` ile yazılır ve `ContinuousMap.HomotopicRel.equivalence`, @thm:htpy-equivalence-relation ifadesinin göreli biçimidir. Bir homotopi denkliği `ContinuousMap.HomotopyEquiv` ile yazılır. Sıfıra homotop bir dönüşüm `ContinuousMap.Nullhomotopic`, büzülebilir bir uzay ise `ContractibleSpace` ile yazılır. `contractible_iff_id_nullhomotopic`, @exr:htpy-contractible-id alıştırmasıdır. @prop:htpy-convex içindeki doğru homotopisi `ContinuousMap.Homotopy.affine` ile yazılır. `Convex.contractibleSpace` ve `StarConvex.contractibleSpace`, dışbükey ve yıldız biçimli kümelerin büzülebilir olduğunu söyler. Mathlib'de uzayların deformasyon retraksiyonları ya da dönüşüm silindirleri yoktur. Sonlu uzaylar `AlexandrovDiscrete` türündedir ve sıralamaları `Specialization` içindedir, ama vuruş noktaları ve çekirdekler Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Bölüm 0], Kısım 1.2 ile 1.6 arasındaki konuları baştan itibaren hücre kompleksleriyle ele alır ve @prop:htpy-hep-retract ile @prop:htpy-retract-converse için tam ispatlar verir. Munkres [@munkres2000, Bölüm 9], homotopiyi ve doğru homotopisini tanımlar ve temel gruba geçer. Sonlu uzaylar, vuruş noktaları ve çekirdekler hakkında daha fazlasını okumak için Barmak [@barmak2011, Bölüm 1] doğru yerdir.
