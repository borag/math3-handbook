---
title: Rastgele değişkenler ve dağılımlar
source: content/P1-probability/03-random-variables/index.md
source_hash: "d01b51bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir madenî parayı üç kez atın. Örnek uzayın TTT'den HHH'ye kadar ($\mathrm{H}$ tura, $\mathrm{T}$ yazı) sekiz sonucu vardır ve her birinin olasılığı $\frac18$'dir. Çoğu zaman sekiz sonuçtan hangisinin geldiğiyle ilgilenmezsiniz. Tek bir sayıyla ilgilenirsiniz, örneğin tura sayısıyla. Bu sayı sonuca bağlıdır: HHT için 2, TTT için 0 olur. Yani bu sayı, örnek uzay üzerinde tanımlı ve değerleri $\mathbb{R}$ içinde olan bir fonksiyondur. @fig:rv-map bu fonksiyonu, sonuçlardan doğrunun 0, 1, 2 ve 3 noktalarına giden oklarla çizer.

::: figure fig:rv-map {fig=p1-random-variable-map width=0.8}
Bir madenî paranın üç kez atılması ve tura sayısı $X$. Soldaki her sonuç, doğru üzerindeki tura sayısına gider. Doğrunun $B = [2, \infty)$ kümesi, “en az iki tura” olayı $X^{-1}(B)$ olarak geri gelir. Bu olayın dört sonucu ve $\frac12$ olasılığı vardır.
:::

Sonuçlardan sayılara giden bir fonksiyon rastgele değişkendir ve bu bölümden itibaren olasılığın ana nesnesidir. “$X$'in en az 2 olma şansı nedir?” sorusu, bir sonuçlar kümesi hakkında bir soruya dönüşür: $X(\omega) \ge 2$ olan $\omega$ kümesi. @fig:rv-map içinde bu küme boyalıdır. Bu küme $[2, \infty)$ kümesinin $X$ altındaki ters görüntüsüdür ve olasılığı $\frac48 = \frac12$'dir.

Sonlu bir modelde sonuçların her kümesi bir olaydır, bu yüzden bu her zaman işler. Bölüm 1'deki sonsuz sonuçlu modellerde her kümenin bir olay olduğu doğru değildir. Bu nedenle bir rastgele değişken, ters görüntüleri olay olan bir fonksiyon olmalıdır. Bu koşul ölçülebilirliktir ve @sec:rv-random-variables onu özenle açıklar. Bundan sonra sonuçlar arka plana geçer. $\mathbb{P}(X \in B)$ sayıları doğru üzerinde bir olasılık oluşturur. Bu olasılık $X$'in dağılımıdır ve tek değişkenli tek bir fonksiyon olan $F_X(x) = \mathbb{P}(X \le x)$ hepsini içinde tutar.

Bu dersin rastgele değişkenlerinin çoğu ya kesiklidir ve bir olasılık listesiyle anlatılır ya da bir yoğunluğa sahiptir ve bir integralle anlatılır. Sonda kantil fonksiyonu, düzgün dağılmış tek bir sayıyı istenen dağılıma sahip bir rastgele değişkene çevirir ve kısa bir Go programı bunu test eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir rastgele değişkenin neden ölçülebilir bir fonksiyon olması gerektiğini açıklamak ve ölçülebilirliği yarı doğrularla kontrol etmek;
- bir rastgele değişkenin dağılımını bulmak ve onu rastgele değişkenden ayırt etmek;
- bir dağılım fonksiyonunun özelliklerini belirtmek ve ispatlamak, aralıkların olasılıklarını bu fonksiyondan hesaplamak;
- olasılık kütle fonksiyonlarıyla ve yoğunluklarla çalışmak, bir rastgele değişkenin hangisine sahip olduğunu, varsa, söylemek;
- bir rastgele değişkenin fonksiyonunun dağılım fonksiyonunu ve yoğunluğunu bulmak;
- kantilleri ve ortancaları hesaplamak, düzgün bir sayıdan bir rastgele değişken simüle etmek.

## Ön koşullar

Bölüm 1 gerekir: olasılık uzayları, Borel kümelerinin $\mathcal{B}(\mathbb{R})$ σ-cebiri, olasılığın sürekliliği ve bir aralık üzerinde düzgün olasılık. Bölüm 2, bazı örneklerin ve alıştırmaların kullandığı bağımsız olayları verir. N1'den negatif olmayan terimli serileri (Bölüm 4), türevi (Bölüm 7) ve Riemann integralini (Bölüm 10) bilmeniz gerekir. Ayrıca analizin temel teoremini (Bölüm 11), değişken değiştirme kuralını ve yarı doğrular üzerindeki has olmayan integralleri (Bölüm 12) bilmelisiniz. F1'den bir fonksiyon altında kümelerin görüntülerini ve ters görüntülerini bilmeniz gerekir.
