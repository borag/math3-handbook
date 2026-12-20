---
title: Klein'ın Erlangen programı ve üç yansıma teoremi
source: content/G2-classical-geometry/12-erlangen/index.md
source_hash: "13890a88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cilt Öklid düzlemini (Bölüm 2), afin düzlemi (Bölüm 5), projektif düzlemi (Bölüm 8 ve 9), küreyi (Bölüm 7) ve hiperbolik düzlemi (Bölüm 10) inceledi. Her biri kendi hareket grubuyla geldi. @fig:erl-opening içindeki resim bir üçgeni bu grupların üçüyle hareket ettirir. Öklid grubu kenarlarını korur, afin grup yalnızca her kenar üzerindeki oranları korur, projektif grup ise yalnızca doğruları korur.

::: figure fig:erl-opening {fig=g2-erl-opening width=0.9}
Bir $T$ üçgeni ve üç grup altındaki görüntüleri. Solda: Öklid hareketleri uzunlukları ve açıları korur. Ortada: afin dönüşümler paralel doğruları ve kenarların orta noktalarını korur. Sağda: projektif dönüşümler doğruları korur ama bir orta nokta ortadan kayabilir.
:::

Felix Klein 1872'de bir geometriyi grubuyla tanımlamayı önerdi. Bir özellik, grup onu koruyorsa geometriktir ve iki geometri, grupları nasıl karşılaştırılıyorsa öyle karşılaştırılır. Bu bölüm fikri kesinleştirir ve üç biçimde kullanır. Birincisi, daha büyük bir grup için ispatlanan bir teorem daha küçük her grup için de geçerlidir ve bir ispat, başlamadan önce bir şekli basit bir konuma taşıyabilir. İkincisi, hiperbolik düzlem de eliptik düzlem de projektif düzlemde yaşar: her biri bir koniği koruyan projektif dönüşümlerin geometrisidir ve uzaklık bir çapraz orandan gelir. Üçüncüsü, üç yansıma teoreminin tek bir ispatı kürede, hiperbolik düzlemde ve afin harita aracılığıyla Öklid düzleminde işler. Bu ispat her boyutta Cartan-Dieudonné teoremine genişler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir geometriyi bir grupla birlikte bir küme olarak tanımlamak ve bir grubun değişmezlerini bulmak;
- Öklid, benzerlik, afin ve projektif grupları tek bir zincire yerleştirmek ve bir ispatı zincirde aşağı taşımak;
- $\mathrm{E}^2$, $S^2$ ve $\mathbf{H}^2$ için bir homojen uzay $X$'i $G / G_x$ ile özdeşleştirmek;
- Klein modelinde uzaklıkları bir çapraz oranın logaritmasının yarısı olarak hesaplamak ve eliptik düzlemin ile Öklid düzleminin aynı şemaya nasıl uyduğunu açıklamak;
- imzası $(3, 0)$ ya da $(2, 1)$ olan bir $B$ formu için $\mathrm{O}(B)$'nin her elemanının $B$'nin en çok üç yansımasının çarpımı olduğunu ispatlamak ve Cartan-Dieudonné teoremini ispatlamak;
- bir $\mathrm{E}^2$, $S^2$ ya da $\mathbf{H}^2$ izometrisini yansımalara ayrıştıran tek bir program yazmak.

## Ön koşullar

A3'ten grup etkileri, yörüngeler ve sabitleyenler (@def:act-action, @def:act-stabilizer, @thm:act-orbit-stabilizer) gerekir. A2'den simetrik çift doğrusal formlar ve Sylvester'in yasası (@def:form-bilinear, @def:form-nondegenerate, @thm:form-sylvester) gerekir. Bu bölüm cildin çoğunu kullanır: Bölüm 2'den düzlemin izometrilerini (@thm:ipl-three-reflections), Bölüm 5'ten afin grubu (@def:afg-affine-group) ve Bölüm 7'den küreyi (@thm:sph-three-reflections). Ayrıca Bölüm 9'dan projektif dönüşümleri ve çapraz oranı (@def:pmap-cross-ratio), Bölüm 10'dan da hiperboloit modelini (@thm:hyb-three-reflections) kullanır. Bölüm 11 yalnızca açıklamalarda kullanılır.
