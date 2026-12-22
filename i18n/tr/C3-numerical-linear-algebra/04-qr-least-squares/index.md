---
title: QR ayrışımı ve en küçük kareler
source: content/C3-numerical-linear-algebra/04-qr-least-squares/index.md
source_hash: "5ca151df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, QR ayrışımını iki yolla hesapladı: Gram-Schmidt ile ve Householder yansımalarıyla. İki yolun doğrulukta farklı olduğunu gördü. Bu bölüm farkı ölçer ve nereden kaynaklandığını ispatlar. 60 satırlı ve 12 sütunlu, koşul sayısı $10^{6}$ olan bir matris alın. Klasik Gram-Schmidt, sütunları yaklaşık beş basamağa kadar ortogonal olan bir $Q$ verir. Değiştirilmiş Gram-Schmidt yaklaşık on basamağı korur. Householder QR ise on altı basamağın hepsini korur. @fig:qrl-orthogonality, bu üç davranışı 10 ile $10^{14}$ arasındaki her koşul sayısı için gösteriyor.

::: figure fig:qrl-orthogonality {fig=c3-qrl-orthogonality width=0.9}
Dört yöntemin $\lVert I - Q^{\mathsf T} Q \rVert_2$ ile ölçülen ortogonallik kaybı, $\kappa_2(A)$'ya karşı, 60 satırlı ve 12 sütunlu matrisler için, logaritmik ölçeklerde. Klasik Gram-Schmidt (renkli noktalar) $u \kappa^{2}$ doğrusunun yakınında ya da altında kalır ve $\kappa = 10^{9}$ değerinden itibaren bütün ortogonalliği kaybeder. Değiştirilmiş Gram-Schmidt (siyah noktalar) $u \kappa$ doğrusunu izler. İki kez uygulanan klasik Gram-Schmidt (gri daireler) ve Householder QR (siyah kareler), kesikli çizgi olan $u$'nun yakınında kalır.
:::

Bölüm yansımaları ve dönmeleri inceler, Householder QR'nin geriye doğru kararlı olduğunu ispatlar ve bu ispattan değiştirilmiş Gram-Schmidt'in davranışını türetir. İkinci yarı en küçük kareleri ele alır: koşullanmasını, genişletilmiş sistemi ve sayısal rankı düşük matrisler için sütun pivotlamayı.

Programlar `examples/C3/qr/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- klasik Gram-Schmidt, değiştirilmiş Gram-Schmidt ve Householder QR'nin ortogonalliği neden $u \kappa^{2}$, $u \kappa$ ve $u$ hızlarında kaybettiğini açıklamak;
- bir Householder vektörünün işaretini seçmek, bir yansımayı oluşturmadan uygulamak, Householder QR'nin flop sayısını hesaplamak ve yansımaların çarpımının sıkıştırılmış WY biçimini kurmak;
- taşma olmadan bir Givens dönmesi hesaplamak ve bir Hessenberg matrisini $n - 1$ dönmeyle ayrıştırmak;
- Householder QR'nin geriye doğru kararlı olduğunu ve değiştirilmiş Gram-Schmidt'in, doldurulmuş bir matris üzerinde Householder QR olduğunu ispatlamak;
- veri değiştiğinde bir en küçük kareler çözümünün değişimini sınırlamak ve normal denklemlerin ne zaman QR kadar iyi olduğunu söylemek;
- bir en küçük kareler probleminin genişletilmiş sistemini kurmak ve ölçeklemek;
- sayısal rankı bulmak için sütun pivotlamalı QR kullanmak ve onun başarısız olduğu Kahan matrisini tanımak.

## Ön koşullar

A1'den [[qr-factorization|QR ayrışımını]] (@def:qr-factorization, @thm:qr), [[gram-schmidt|Gram-Schmidt yöntemini]] (@alg:gram-schmidt) ve [[householder-reflection|Householder yansımasını]] (@def:householder-reflection, @prop:orth-householder, @alg:householder-qr) bilmeniz gerekir. Ayrıca [[normal-equations|normal denklemleri]] (@thm:normal-equations), QR ile en küçük kareleri (@thm:least-squares-qr) ve bunun $b$'ye duyarlılığını (@prop:lsq-sensitivity), bir de [[pseudoinverse|sözde tersi]] (@thm:pseudoinverse) bilmeniz gerekir. A2'den, bu bölümün ispatladığı @prop:nla-householder-stable gerekir. C1'den normal denklemlerin koşullanmasını (@prop:dls-normal-equations-condition) ve bir üçgen çözümün geri hatasını (@thm:dls-triangular-backward) bilmelisiniz. Bölüm 1'den [[condition-number|koşul sayısı]] ve 2-normu, Bölüm 2'den @eq:bks-model modeli ile $\gamma_n$ kurallarını (@lem:bks-gamma-rules) bilmeniz gerekir.
