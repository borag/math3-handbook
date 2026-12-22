---
title: Düzlemin izometrileri
source: content/G2-classical-geometry/02-plane-isometries/index.md
source_hash: "1d3c0251"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kâğıda bir üçgen çizin ve onun bir kopyasını kâğıdın başka bir yerine taşıyın. Kopya kaydırılabilir, döndürülebilir ya da ters çevrilebilir, ama kenarları ve açıları değişmez. Bölüm 1'deki @fig:hax-opening içindeki resim bu hareketleri hiç söz etmeden kullandı: Öklid, eşlik testlerini bir üçgeni diğerinin üzerine koyarak ispatlar. Bu bölüm hareketlerin kendisini inceler. @fig:ipl-opening içindeki resim bir üçgeni ve onun dört görüntüsünü gösterir.

::: figure fig:ipl-opening {fig=g2-ipl-opening width=0.95}
Bir $T$ üçgeni ve onun, düzlemin dört tür izometrisi altındaki görüntüleri. Bir öteleme onu kaydırır, bir dönme onu bir $P$ noktası etrafında döndürür, bir yansıma onu bir $\ell$ doğrusuna göre ters çevirir. Bir kayan yansıma onu $\ell$ doğrusuna göre ters çevirir ve $\ell$ boyunca kaydırır. Beşinci tür olan birim dönüşüm onu yerinde bırakır. Nokta, bir köşeyi ve görüntüsünü işaretler. (c) ve (d)'de görüntünün yönü terstir.
:::

Düzlemin bir izometrisi, herhangi iki nokta arasındaki uzaklığı koruyan bir dönüşümdür. Her izometrinin, doğrulara göre en çok üç yansımanın çarpımı olduğunu ispatlıyoruz. Bu, kitabı bitiren teoremin ilk durumudur: aynı ifade kürede ve hiperbolik düzlemde de geçerlidir. Koordinatlarla bir izometri, bir ortogonal $A$ matrisi için $x \mapsto Ax + b$ biçiminde bir dönüşümdür. İzometriler bir grup oluşturur. Bu grup Öklid grubu $E(2)$'dir ve iki biçimden onun beş tür elemanını, eşlenik sınıflarını ve sonlu alt gruplarını buluruz. Sonlu alt gruplar devirli ya da dihedral olduğundan, sınırlı bir desenin simetri grubu A3 içindeki gruplardan biridir. Bölüm daha sonra benzerliklerle büyüklük değişimine de izin verir ve bir izometrinin türünü ve yansımalarını bulan bir programla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzlemin bir izometrisinin, aynı doğru üzerinde olmayan üç noktanın görüntüleriyle belirlendiğini ispatlamak;
- düzlemin her izometrisini en çok üç yansımanın çarpımı olarak yazmak;
- bir izometriyi $x \mapsto Ax + b$ olarak yazmak ve $A$ ile $b$'den onun bir öteleme, bir dönme, bir yansıma ya da bir kayan yansıma olduğuna karar vermek;
- dönmelerin, yansımaların ve ötelemelerin çarpımlarını ve eşleniklerini hesaplamak;
- düzlemin sonlu izometri gruplarının her birinin devirli ya da dihedral olduğunu ispatlamak;
- bir benzerliğin sabit noktasını bulmak ve benzerlikleri karmaşık sayılarla yazmak.

## Ön koşullar

A1'den [[dot-product|iç çarpımı]], [[orthogonal-matrix|ortogonal matrisleri]] ve $2 \times 2$ bir matrisin [[determinant|determinantını]] bilmeniz gerekir. A3'ten grupları ve alt grupları, [[dihedral-group|dihedral grupları]] (@def:grp-dihedral), [[conjugacy-class|eşlenik sınıflarını]] ve [[semidirect-product|yarı direkt çarpımı]] (@def:sdp-semidirect) bilmeniz gerekir. Okul geometrisinden kaydırmaları, ters çevirmeleri ve döndürmeleri, ayrıca $re^{i\theta}$ biçimindeki karmaşık sayıları bilmeniz gerekir. Bölüm 1 gerekmez: burada düzlem, olağan uzaklığıyla $\mathbb{R}^2$'dir.
