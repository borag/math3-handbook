---
title: "Sıkıştırılmış algılama"
source: content/C6-signal-processing/10-compressed-sensing/index.md
source_hash: "edaf8fc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir manyetik rezonans tarayıcısında makine vücudun fotoğrafını çekmez. Resmin Fourier dönüşümünden sayılar ölçer; bunu frekans düzleminden geçen doğrular boyunca, birbiri ardına yapar. Her doğru zaman alır ve hasta kıpırdamamalıdır. Bu yüzden daha az doğru ölçmek isteriz.

@fig:cpsr-scan ne olabileceğini gösterir. Resim, @sec:imgp-radon kısmının $128 \times 128$ değerli fantomudur. Ayrık Fourier dönüşümünü orijinden geçen $16$ doğru üzerinde tutuyoruz; bu, katsayıların sekizde biridir. Eksik katsayıların yerine $0$ koyup geri dönüştürürsek bağıl hata $\%38$'dir ve resim çizgiler hâlinde izlerle doludur. Son resim aynı verileri kullanır. Bu verilere sahip bütün resimler arasında toplam değişimi en küçük olan odur ve bağıl hatası $\%1.8$'dir. $17$ doğruyla aynı yöntem fantomu, yuvarlama hataları dışında, geri verir.

::: figure fig:cpsr-scan {fig=c6-cpsr-scan width=1}
Soldan sağa: fantom, orijin ortada olmak üzere ölçülen frekansların $16$ doğrusu ve bu verilerden iki resim. Birincisinde eksik katsayıların yerinde $0$ vardır, ikincisinin toplam değişimi en küçüktür.
:::

Bir kamera milyonlarca sayı kaydeder, sonra çoğunu atar, çünkü resim iyi bir tabanda seyrektir. Bölüm 9 neden bu kadar az katsayının yettiğini açıkladı. Bu bölüm, en baştan yalnızca az sayıda sayı ölçüp ölçemeyeceğimizi sorar.

Zorluk, hangi katsayıların büyük olacağını bilmememizdir. $N > m$ uzunluğundaki bir vektörden $m$ sayının doğrusal bir ölçümü bilgi yitirir ve sonsuz çoklukta vektörün verileri aynıdır. Ama bunların çoğu seyrek değildir. Yaklaşık $k \log \frac Nk$ satırı olan rastgele bir matrisin bütün $k$-seyrek vektörleri birbirinden ayrı tuttuğunu ve bir doğrusal programın doğru olanı bulduğunu göreceğiz.

Cildin dönüm noktası @thm:cpsr-exact-recovery teoremidir. Bu teorem, matris bütün $2k$-seyrek vektörlerin uzunluklarını neredeyse koruyorsa taban takibinin her $k$-seyrek vektörü geri kazandığını söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- taban takibinin bütün $k$-seyrek vektörleri geri kazanıp kazanmadığına bir matrisin sıfır uzayından karar vermek;
- küçük matrislerin izometri sabitlerini hesaplamak ve onları eşevrelilikle sınırlamak;
- küçük bir izometri sabitinin tam geri kazanma ve gürültülü verilerden kararlı geri kazanma verdiğini ispatlamak;
- rastgele bir matrisin, yeterince satırı olduğunda, küçük bir izometri sabiti olduğunu ispatlamak;
- taban takibinin en az kaç ölçüme ihtiyaç duyduğunu söylemek;
- Prony yöntemini çalıştırmak ve verilerde hatalar olduğunda neden başarısız olduğunu açıklamak;
- ayırmayla taban takibini ve yinelemeli sert eşiklemeyi programlamak.

## Ön koşullar

Bölüm 9 gerekir: seyrek vektörler (@def:sprs-sparse), eşevrelilik (@def:sprs-coherence), taban takibi (@def:sprs-basis-pursuit) ve @thm:sprs-basis-pursuit teoreminin ispatı. P1'den Chernoff sınırı (@thm:chernoff-bound), birleşim sınırı (@thm:union-bound) ve moment üreten fonksiyonlar (@def:mgf) gerekir. N3'ten ağlar (@def:cpt-epsilon-net), A1'den spektral teorem (@thm:spectral-real) gerekir. @sec:cpsr-lower, @sec:ztrf-difference kısmının fark denklemlerini ve Vandermonde matrisini (@def:itp-vandermonde) kullanır. @sec:cpsr-stable lassonun (@def:prox-lasso) adını anar. @sec:cpsr-algorithms, ADMM'yi (@def:prox-admm) ve toplam değişimi (@def:imgp-total-variation) kullanır. Bir alıştırma Hoeffding eşitsizliğini (@thm:hoeffding) kullanır.

Gösterim Bölüm 9'unkidir. $\mathbb{K}$, $\mathbb{R}$ ya da $\mathbb{C}$'dir, $\langle u, v \rangle = \sum_i \overline{u_i} v_i$ çarpımı $u$'ya göre eşlenik doğrusaldır ve $\lVert x \rVert$ Öklid normudur. $A$ bir $m \times N$ matristir. Bir $S$ indis kümesi için $h_S$ burada, $S$ üzerinde $h$ ile aynı olan ve başka her yerde $0$ olan $N$ uzunluğundaki vektördür; $S^c$ öteki indislerin kümesidir.
