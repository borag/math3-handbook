---
title: Kesişmeyen kafes yolları ve Lindström-Gessel-Viennot lemması
source: content/D2-combinatorics/02-lgv/index.md
source_hash: "146cf8fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:lgv-opening içindeki resim, $A_1, A_2, A_3$ noktalarından $B_1, B_2, B_3$ noktalarına giden ve birbirine değmeyen üç kafes yolunu gösteriyor. Böyle kaç aile vardır? Tek bir yol için cevap bir binom katsayısıdır. Üç yol için cevap, binom katsayılarından oluşan $3 \times 3$ bir determinanttır ve burada 4116'dır. Bu bölüm, determinantların kesişmeyen yol ailelerini saydığını ispatlar ve sonra bu olguyu düzlem bölüntülerini, bir altıgenin döşemelerini ve tabloları saymak için kullanır.

::: figure fig:lgv-opening {fig=d2-lgv-opening width=1.0}
$A_r = (r, -r)$ kaynaklarından $B_r = (r + 4, 3 - r)$ hedeflerine giden, kesişmeyen ve renkli çizilmiş üç kafes yolu. Böyle 4116 aile vardır; bu sayı $\bigl(\binom{7}{4 - i + j}\bigr)_{i,j=1}^{3}$ matrisinin determinantıdır.
:::

Bir matrisin determinantı, permütasyonlar üzerinden alınan işaretli bir toplamdır. Matrisin elemanları yolları sayıyorsa her terim, bir işaretle, yol ailelerini sayar. Bölüm 1'deki türden işaret değiştiren bir involüsyon, iki yolun kuyruklarının yerini bir kesişme noktasında değiştirir ve iki yolun kesiştiği bütün aileleri birbirine götürür. Bu, Lindström, Gessel ve Viennot'nun lemmasıdır. Kaynaklar ve hedefler düzlemde doğru sırada durduğunda yalnızca birim permütasyon kalır ve determinant bir sayımdır. Uygulamalar şunlardır: bir kutudaki düzlem bölüntüleri için MacMahon formülü, Catalan sayılarının Hankel determinantları ve yarı standart tabloların sayımı.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ağırlıklı döngüsüz bir çizgenin yol matrisini ve onun determinantını kesirsiz yok etmeyle hesaplamak;
- Lindström-Gessel-Viennot lemmasını ifade etmek ve kuyruk değişimiyle ispatlamak;
- kafes yollarının kaynaklarının ve hedeflerinin birim permütasyonu zorunlu kıldığını kontrol etmek ve yol çiftlerini $2 \times 2$ bir determinantla saymak;
- bir kutudaki düzlem bölüntüleri, bir altıgenin eşkenar dörtgen döşemeleri ve yol aileleri arasında geçiş yapmak ve MacMahon formülünü ifade etmek;
- Catalan ve Motzkin sayılarının Hankel determinantlarını yol aileleriyle hesaplamak;
- bir biçimin yarı standart tablolarını binom katsayılarından oluşan bir determinantla saymak.

## Ön koşullar

D1'den [[lattice-path|kafes yolları]] ve bunların binom katsayılarıyla sayımı (Bölüm 3) ile [[integer-partition|bölüntüler]] ve [[catalan-number|Catalan sayıları]] (Bölüm 7) gerekir. A1'den, permütasyonlar üzerinden işaretli bir toplam olarak [[determinant|determinant]] (Bölüm 7) gerekir. Bölüm 1'den [[sign-reversing-involution|işaret değiştiren involüsyonlar]] ve [[dyck-path|Dyck yolları]] gerekir.
