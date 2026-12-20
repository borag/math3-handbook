---
title: Simetriler ve bir grubun aksiyomları
source: content/A3-groups/01-symmetries/index.md
source_hash: "ca19f5dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kâğıttan bir kareyi kare biçimli bir deliğe yerleştirin, kaldırın ve geri koyun. Bunu sekiz biçimde yapabilirsiniz: dört dönme ve bir eksene göre dört çevirme. @fig:grp-opening içindeki resim sekizini de çizer. Bir hareket yapın, sonra bir tane daha yapın. Sonuç yine sekizden biridir. Her hareket başka bir hareketle geri alınabilir ve hiçbir şey yapmayan hareket bunlardan biridir. Bu üç olgu, bir hareket zincirinde parantezlerin sırasının önemli olmadığı kuralıyla birlikte, bir grubun aksiyomlarıdır.

::: figure fig:grp-opening {fig=a3-grp-opening width=0.95}
Bir karenin sekiz simetrisi. 1'den 4'e kadar olan yerler sabittir ve sağ üstten başlayarak saat yönünün tersine sıralanır ve her kare, hareketten sonra hangi köşenin hangi yerde durduğunu gösterir. Üst satırda $0$, $90$, $180$ ve $270$ derecelik $e$, $r$, $r^2$, $r^3$ dönmeleri vardır. Alt satırda dört yansıma vardır; her birinin ekseni kesikli çizilmiştir. $r^k s$ çarpımı önce $s$, sonra $r^k$ anlamına gelir.
:::

Aynı aksiyomlar toplamayla tam sayılar için, çarpmayla $n$ modülündeki tersinir elemanlar için, A1'deki tersinir matrisler için ve $n$ nesneli bir kümenin karıştırmaları için de geçerlidir. Aksiyomlardan ispatlanan bir teorem, bütün bu yerlerde aynı anda geçerlidir. Grupları incelemenin nedeni budur. Küçük grupların tabloları, kısa bir programla hesaplayıp sonra ispatlayabileceğiniz örüntülerin de kaynağıdır.

Bölüm, bir karenin, bir üçgenin ve bir kar tanesinin simetrileriyle başlar ve aksiyomları ifade eder. Sonra sayı ve matris gruplarını, düzgün çokgenlerin dihedral gruplarını ve permütasyonların simetrik gruplarını bir araya getirir. Bir elemanın mertebesini tanımlar ve izomorfizmalarla biter; izomorfizmalar, iki grubun ne zaman farklı adlar altında aynı grup olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzgün bir çokgenin simetrilerini bulmak, bileşkelerini almak ve tablolarını yazmak;
- işlemli bir kümenin grup olup olmadığını test etmek, sadeleştirmeyi ve $(ab)^{-1} = b^{-1}a^{-1}$ kuralını kullanmak;
- $\mathbb{Z}/n$ içinde, $U(n)$ tersinir elemanlar grubunda, $GL_n(F)$ içinde ve $D_n$ dihedral grubunda hesap yapmak;
- devir gösterimindeki permütasyonları sağdan sola çarpmak, mertebelerini ve terslerini bulmak;
- bir elemanın ve kuvvetlerinin mertebesini bulmak;
- iki grubun izomorf olduğunu bir yeniden adlandırmayla, izomorf olmadığını ise bir değişmezle ispatlamak.

## Ön koşullar

İspatlar üzerine olan eş ciltten [[function|fonksiyonlar]], [[composition|bileşke]], [[bijective|birebir örten fonksiyonlar]] ve [[inverse-function|ters fonksiyonlar]] (Bölüm 5), [[equivalence-relation|denklik bağıntıları]] (Bölüm 6), [[strong-induction|güçlü tümevarım]] (Bölüm 7), [[greatest-common-divisor|en büyük ortak bölen]] ve [[least-common-multiple|en küçük ortak kat]] (Bölüm 8), ayrıca [[residue-class|kalan sınıfları]], [[modular-inverse|n modülünde tersler]] ve [[euler-phi|Euler fonksiyonu]] (Bölüm 9) konularını bilmeniz gerekir. A1'den [[matrix-product|matris çarpımı]] ve [[inverse-matrix|ters matrisler]] (Bölüm 3), [[determinant|determinant]] (Bölüm 7) ve [[orthogonal-matrix|ortogonal matrisler]] (Bölüm 10) gerekir. @sec:grp-examples, vektörler ve karmaşık sayılar üzerine olan okul cildinden (S23, Bölüm 6 ve 11) karmaşık sayıları ve birim kökleri kullanır.
