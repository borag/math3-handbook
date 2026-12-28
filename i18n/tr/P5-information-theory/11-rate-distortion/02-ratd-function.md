---
title: Oran-bozulma fonksiyonu
source: content/P5-information-theory/11-rate-distortion/02-ratd-function.md
source_hash: "21c73b43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $x$ harfi girer ve $\hat x$ cevabı çıkar. Cevabın bize bir maliyeti vardır ve bu maliyet iki harfe birden bağlı olan bir sayıdır.

::: definition def:ratd-distortion (Bozulma fonksiyonu) {lean="none: not in Mathlib"}
$\mathcal{X}$ ve $\hat{\mathcal{X}}$ sonlu alfabeler, yani *kaynak harfleri* ve *cevaplar* olsun. Bir $d : \mathcal{X} \times \hat{\mathcal{X}} \to [0, \infty)$ fonksiyonuna **bozulma fonksiyonu** (distortion function) denir. $n$ uzunluğundaki kelimeler için yerler üzerinden ortalamayı alırız:
$$ d(x^n, \hat x^n) = \frac1n \sum_{i=1}^n d(x_i, \hat x_i) . $$ {#eq:ratd-word-distortion}
:::

İki alfabe eşitken ilk seçim, $\hat x = x$ için $d(x, \hat x) = 0$ ve aksi durumda $d(x, \hat x) = 1$'dir. O zaman $d(x^n, \hat x^n)$ yanlış harflerin payıdır. Ona *hataların payı* deriz. Gerçek sayılar için sık sık $(x - \hat x)^2$ *karesel hatası* alınır. Fazladan bir “bilinmiyor” cevabı olan bir tabloya da izin vardır.

Şimdi cevap rastgele olsun. $\mathcal{X}$'ten $\hat{\mathcal{X}}$'ye bir $W$ geçiş matrisi, her $x$ için cevaplar üzerinde bir $W(\cdot \mid x)$ dağılımı verir. Kaynağın $p$ dağılımıyla birlikte onun bir ortalama bozulması ve bir karşılıklı bilgisi vardır. İki matriste birinci sayı aynı, ikincisi farklı olabilir.

::: example ex:ratd-two-channels (Bir çeyrek kaybetmenin iki yolu)
$X$ hilesiz bir bit olsun ve hataların payını alalım. $\frac14$ ortalama bozulmasına izin veririz.

1. *Ters çevirmek.* $x$ ne olursa olsun, cevap $\frac14$ olasılıkla yanlış bittir. @ex:mutu-noisy-bit gereğince $I(X; \hat X) = 1 - h(\frac14) = 0.189$'dur.
2. *Birleri düşürmek.* Bir 0 olduğu gibi kalır. Bir 1, $\frac12$ olasılıkla 0 olur. Ortalama bozulma yine $\frac12 \cdot \frac12 = \frac14$'tür. Cevap $\frac14$ olasılıkla 1'dir, bu yüzden $I(X; \hat X) = h(\frac14) - \frac12 \cdot 1 = 0.311$'dir.

Birinci cevap $X$ hakkında daha az şey söyler ve aynı hasarı verir. Demek ki daha iyi olan odur. Bilginin bedelini öderiz ve bozulmanın izin verdiği kadar az bilgi isteriz.
:::

::: definition def:ratd-function (Oran-bozulma fonksiyonu) {lean="none: a new tie, not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde bir dağılım, $d$ de bir bozulma fonksiyonu olsun. $\mathcal{X}$'ten $\hat{\mathcal{X}}$'ye bir $W$ geçiş matrisine **test kanalı** (test channel) denir. Ortalama bozulması şudur:
$$ d(p, W) = \sum_{x, \hat x} p(x) \, W(\hat x \mid x) \, d(x, \hat x) = \mathbb{E} \, d(X, \hat X) , $$ {#eq:ratd-mean-distortion}
burada $X$'in dağılımı $p$'dir ve $\hat X$, $W$'nin çıktısıdır. Olanaklı en küçük değer $D_{\min} = \sum_x p(x) \min_{\hat x} d(x, \hat x)$'tir. $D \ge D_{\min}$ için **oran-bozulma fonksiyonu** (rate distortion function) şudur:
$$ R(D) = \min \big\{ I(p, W) : d(p, W) \le D \big\} . $$ {#eq:ratd-function}
$D < D_{\min}$ için böyle bir $W$ yoktur ve $R(D)$ tanımlı değildir.
:::

$D_{\min}$ değeri, her $x$'e en yakın bir cevabı veren matrise aittir. Her harfin hasarsız bir cevabı varsa $D_{\min} = 0$'dır. Öteki uçta, $x$'e bakmayan en iyi cevap durur. Onun bozulması şudur:
$$ D_{\max} = \min_{\hat x} \sum_x p(x) \, d(x, \hat x) . $$ {#eq:ratd-dmax}
$D \ge D_{\max}$ için bu sabit cevaba izin vardır. $X$ hakkında hiçbir bilgi içermez, demek ki $R(D) = 0$'dır. Hilesiz bit için $D_{\max} = \frac12$'dir.

Tanım “min” der. Bir en küçük değerin var olduğunu göstermeliyiz ve aynı zamanda $R$'nin biçimi hakkındaki bilgileri topluyoruz.

::: theorem thm:ratd-function (Oran-bozulma fonksiyonunun biçimi) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde bir dağılım, $d$ de bir bozulma fonksiyonu olsun.

1. Her $D \ge D_{\min}$ için @eq:ratd-function içindeki minimum vardır ve $0 \le R(D) \le H(p)$'dir.
2. $R$, $[D_{\min}, \infty)$ üzerinde dışbükeydir ve artmaz.
3. $R$, $[D_{\min}, \infty)$ üzerinde, $D_{\min}$ ucunda da, süreklidir.
:::

::: proof
*Madde 1.* Test kanalları $\mathbb{R}^{\mathcal{X} \times \hat{\mathcal{X}}}$'nin bir alt kümesini oluşturur. $d(p, W) \le D$ olanlar bir $K_D$ kümesi oluşturur. Koşullar, elemanların sürekli fonksiyonları arasında eşitlikler ve kesin olmayan eşitsizliklerdir ve her eleman $[0, 1]$ içindedir. Demek ki $K_D$ kapalı ve sınırlıdır, dolayısıyla kompakttır (@thm:cpt-heine-borel). $D \ge D_{\min}$ için boş değildir. $W \mapsto I(p, W)$ fonksiyonu @prop:mutu-continuous gereğince süreklidir, bu yüzden $K_D$ üzerinde bir en küçük değeri vardır (@thm:mcont-extreme-value). Bir karşılıklı bilgi 0 ile $H(p)$ arasındadır.

*Madde 2.* $D$ büyürse $K_D$ kümesi büyür, bu yüzden minimum artmaz. Dışbükeylik için $W_0$ ve $W_1$, $D_0$ ve $D_1$ için en iyi matrisler olsun ve $0 \le \lambda \le 1$ olsun. $W = (1 - \lambda) W_0 + \lambda W_1$ matrisinin bozulması $(1 - \lambda) d(p, W_0) + \lambda d(p, W_1) \le (1 - \lambda) D_0 + \lambda D_1$'dir. @thm:mutu-concave-convex gereğince bilgi matrise göre dışbükeydir. Demek ki
$$ R\big( (1 - \lambda) D_0 + \lambda D_1 \big) \le I(p, W) \le (1 - \lambda) R(D_0) + \lambda R(D_1) . $$ {#eq:ratd-convex}

*Madde 3, sağdan.* $D \ge D_{\min}$ olsun ve $D_k > D$, azalarak $D$'ye yakınsasın. $W_k$, $D_k$ için en iyi bir matris olsun. Bütün $W_k$'ler kompakt bir kümededir, bu yüzden bir alt dizi bir $W$ matrisine yakınsar (@prop:cpt-rm-sequential). O zaman $d(p, W) \le \lim D_k = D$'dir ve alt dizi boyunca $I(p, W) = \lim R(D_k)$'dir. Demek ki $R(D) \le \lim R(D_k)$ olur. $R$ artmadığı için $R(D_k) \le R(D)$'dir. Demek ki limit $R(D)$'dir.

*Madde 3, soldan.* $D > D_{\min}$ ve $D_{\min} \le D' < D$ olsun. $D_{\min}$ ve $D$ noktalarıyla @eq:ratd-convex gereğince
$$ R(D) \le R(D') \le \frac{D - D'}{D - D_{\min}} \, R(D_{\min}) + \frac{D' - D_{\min}}{D - D_{\min}} \, R(D) . $$
$D' \to D$ için sağ taraf $R(D)$'ye yakınsar.
:::

Dışbükeyliğin bir anlamı vardır. $D_0$ için bir kod ve $D_1$ için bir kod alın. Birincisini harflerin bir yarısı, ikincisini öteki yarısı için kullanın. Karışımın oranı iki oranın ortalaması, bozulması iki bozulmanın ortalamasıdır. Demek ki ortadaki en iyi oran, en çok en iyi oranların ortalamasıdır.

0'da biten dışbükey bir eğrinin daha önce düz bir parçası yoktur. $D < D'$ olan sayılar için $R(D') = R(D) > 0$ olduğunu varsayalım. O zaman eğrinin $D$'deki noktası ile $D_{\max}$'ın ötesindeki bir noktası arasındaki doğru, $D'$ yerinde $R(D')$'nün altındadır ve bu, dışbükeylikle çelişir. Demek ki $R$, 0'a ulaşana kadar kesin olarak azalır.

::: remark rem:ratd-duality (Kapasite ve oran-bozulma)
Bölüm 7'de $W$ matrisini doğa verdi ve biz $p$ dağılımını seçtik. En büyük $I(p, W)$'yi aradık ve $I$, $p$'ye göre içbükeydir. Şimdi doğa $p$'yi verir, biz $W$'yi seçeriz. En küçük $I(p, W)$'yi ararız ve $I$, $W$'ye göre dışbükeydir. @thm:mutu-concave-convex teoremindeki iki nedenle iki problem de iyi davranır.
:::

::: check chk:ratd-function
1. Kaynağın harfleri, eşit olasılıklı 1, 2, 3'tür. Cevaplar 1 ve 3'tür ve $d(x, \hat x) = (x - \hat x)^2$'dir. $D_{\min}$ ve $D_{\max}$'ı bulun.
2. Bütün çiftler için $d(x, \hat x) = 0$ olsun. $R$ nedir?
3. $d$'nin yerine $2d$ koyuyorsunuz. $R$ nasıl değişir?
4. Bir cevap, $p(x) > 0$ olan her $x$ harfi için en yakın cevaplardan biriyse $R(D_{\min})$'nin 0 olduğunu gösterin.
:::
