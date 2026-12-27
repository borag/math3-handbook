---
title: On dört parantezleme
source: content/F14-monoidal-categories/02-coherence/01-mlch-opening.md
source_hash: "3526c2c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir monoidal kategorinin beş nesnesini, $a$, $b$, $c$, $d$, $e$ nesnelerini alalım. Bu kısımda $\otimes$ işaretini yazmıyoruz. Bütün parantezlerin solda olduğu $(((ab)c)d)e$ nesnesinden, parantezlerin sağda olduğu $a(b(c(de)))$ nesnesine gitmek istiyoruz. Bir birleştirici, bir $(xy)z$ parçasının yerine $x(yz)$ koyar ve buna bir adım deriz.

## İki yol

Bir yolun üç adımı vardır:
$$ (((ab)c)d)e \to ((ab)c)(de) \to (ab)(c(de)) \to a(b(c(de))) . $$ {#eq:mlch-short-route}
İlk adımı $\alpha_{(ab)c, d, e}$ birleştiricisidir. Burada $(ab)c$ tek parça bir blok olarak taşınır. Başka bir yol önce küçük blokları taşır ve altı adım gerektirir:
$$ \begin{aligned} (((ab)c)d)e &\to ((a(bc))d)e \to (a((bc)d))e \to (a(b(cd)))e \\ &\to a((b(cd))e) \to a(b((cd)e)) \to a(b(c(de))) . \end{aligned} $$ {#eq:mlch-long-route}
Her yol, ilk nesneden son nesneye bir izomorfizma verir. Bu iki izomorfizma eşit midir?

Kümeler için eşittir. $(((AB)C)D)E$ kümesinin bir elemanı $((((a, b), c), d), e)$ biçimindedir. Her adım parantezleri taşır ve beş bileşenin sırasını korur. Bu yüzden her iki yol da bu elemanı $(a, (b, (c, (d, e))))$ elemanına gönderir. Bu argüman elemanları kullanır, genel bir kategorinin nesnelerinin ise elemanları yoktur.

Monoidal kategorinin aksiyomları dört çarpandan söz eder, burada ise beş çarpanımız var.

## Bütün parantezlemelerin çizgesi

Beş çarpanı parantezlemenin 14 yolu vardır (@sec:mnct-opening). Bunların her biri için bir nokta çizin ve bir adım birinci noktadan ikinciye götürüyorsa bu iki noktayı bir ayrıtla birleştirin. @sec:mlch-rewriting kısmındaki program 21 ayrıt bulur. Sonuç, bu bölümün ilk sayfasındaki @fig:mlch-associahedron ile gösterilmiştir. Noktalar ve ayrıtlar, altısı beşgen ve üçü kare olmak üzere dokuz yüzü olan bir çokyüzlünün noktaları ve ayrıtlarıdır.

Bu resim, soruyu beş çarpan için yanıtlar. Beş ayrıtlı bir yüzün çevresini bir kez dolaşın: bu, bir çarpanın yerinde bir blok bulunan ya da bir çarpanla daha çarpılmış olan beşgen aksiyomudur. Bir karenin çevresini dolaşın: karenin iki adımı sözcüğün ayrı parçalarını değiştirir, bu yüzden sıraları önemli değildir. Her yüz değişmeliyse, yüzlerin bir birleşiminin çevresindeki iki yol da aynı sonucu verir.

Aynısını bütün sözcükler için yapabilir miyiz? Altı çarpan için 42 nokta ve 84 ayrıt vardır. Bir bilgisayar bu çizgelerin her birini kontrol edebilir ama hepsini kontrol edemez. Birim nesne durumu daha da zorlaştırır. $a$, $Ia$, $I(Ia)$ ve $(II)(aI)$ sözcüklerinin hepsi izomorfizma farkıyla $a$ nesnesinin yerine geçer, bu yüzden tek bir harf için bile sonsuz sayıda sözcük vardır.

Bütün sözcükleri aynı anda ele alan bir argümana ihtiyacımız var. Önce birleştiricilerden ve birim izomorfizmalarından oluşan bir diyagramın ne olduğunu kesin olarak söyleriz (@sec:mlch-formal). Sonra kategorinin yerine, parantezlerin önemli olmadığı denk bir kategori koyarız.

::: check chk:mlch-opening
1. @eq:mlch-long-route yolunun üçüncü adımı hangi üç bloğu, hangi birleştiriciyle taşır?
2. Çizgede $(ab)(c(de))$ noktasından çıkan üç ayrıt vardır. Bu ayrıtların öbür uçlarındaki üç parantezlemeyi bulun.
:::
