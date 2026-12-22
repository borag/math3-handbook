---
title: "Wiener lemması"
source: content/N7-functional-analysis/11-banach-algebras/01-gelf-examples.md
source_hash: "0d7fb77b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, açılıştaki soruyu kurar. Mutlak yakınsak Fourier serilerinin cebirini tanımlar, onun içinde bir tersi elle hesaplar ve bölümün geri kalanının soruyu genel durumda nasıl yanıtladığını ana çizgileriyle anlatır.

## Wiener cebiri

$c = (c_n)_{n \in \mathbb{Z}}$, $\sum_n |c_n| < \infty$ olan bir dizi olsun. $|c_n e^{i n t}| = |c_n|$ olduğundan $f(t) = \sum_n c_n e^{i n t}$ serisi $\mathbb{R}$ üzerinde düzgün yakınsar. Demek ki $f$ süreklidir ve $2 \pi$ periyotludur. Terim terim integral alınırsa şu elde edilir:
$$ \frac{1}{2 \pi} \int_0^{2 \pi} f(t) \, e^{-i k t} \, dt = c_k \qquad (k \in \mathbb{Z}) . $$
Demek ki $f$ katsayılarını belirler; bunlar onun [[fourier-coefficient|Fourier katsayılarıdır]]. Bu $f$ fonksiyonlarının, $\lVert f \rVert_W = \sum_n |c_n|$ normuyla alınan $W$ kümesine **Wiener cebiri** (Wiener algebra) denir. $|f(t)| \le \sum_n |c_n|$ olduğundan maksimum normu $\lVert f \rVert_\infty \le \lVert f \rVert_W$ eşitsizliğini sağlar.

Her [[trigonometric-polynomial|trigonometrik polinom]] $W$'dedir. Türevi sürekli olan $2 \pi$ periyotlu her sürekli fonksiyon da $W$'dedir, ama buna ihtiyacımız yok. $f(t) = \sum_{n \ge 1} n^{-2} \cos (n t)$ fonksiyonu $W$'dedir ve $\lVert f \rVert_W = 2 \sum_{n \ge 1} \frac{1}{2 n^2} = \frac{\pi^2}{6}$'dır.

## Çarpımlar

$f = \sum_k a_k e^{i k t}$ ve $g = \sum_m b_m e^{i m t}$, $W$'de olsun. $\sum_{k, m} a_k b_m e^{i (k + m) t}$ çift serisi mutlak yakınsar, dolayısıyla terimlerini $n = k + m$'ye göre gruplayabiliriz:
$$ f(t) g(t) = \sum_n d_n e^{i n t} , \qquad d_n = \sum_k a_k b_{n - k} . $$ {#eq:gelf-product}
Burada $\sum_n |d_n| \le \sum_n \sum_k |a_k| |b_{n - k}| = \sum_k |a_k| \sum_m |b_m|$ olur. Demek ki $f g \in W$'dir ve şu geçerlidir:
$$ \lVert f g \rVert_W \le \lVert f \rVert_W \, \lVert g \rVert_W . $$
$d$ dizisi, $a$ ve $b$ dizilerinin evrişimidir. Demek ki $W$ çarpma altında kapalıdır ve normu çarpımlara saygı gösterir. Bu, Kısım 11.2'nin Banach cebiri dediği yapıdır.

## Lemma

$f \in W$'nin bir sıfırı varsa $1/f$ tanımlı bile değildir. $f$'nin sıfırı yoksa $1/f$ süreklidir ve $2 \pi$ periyotludur. Bu durumda $1/f$'nin $W$'de olduğunu söyleyen önermeye **Wiener lemması** (Wiener's lemma) denir. Bu açık değildir: $2 \pi$ periyotlu sürekli bir fonksiyon $W$'de olmayabilir ve $1/f$'nin katsayılarının formülü bunların toplamı için bir sınır vermez.

Wiener lemmayı 1932'de ispatladı [@wiener1932]. Önce $1/f$'nin her noktanın yakınında $W$'nin bir fonksiyonuyla uyuştuğunu gösterdi. Sonra bu yerel parçaları birimin bir ayrışımıyla bir araya getirdi ve her parçanın $\lVert \cdot \rVert_W$ normunu kontrol etmek zorunda kaldı. Kısım 11.4, lemmayı @thm:gelf-wiener olarak birkaç satırda ispatlar.

## Bir örnek

$f(t) = 2 + \cos t$ olsun; yani $f$'nin katsayıları $c_0 = 2$ ve $c_{\pm 1} = \frac12$'dir ve $1 \le f \le 3$'tür. $z = e^{i t}$ ve $r = 2 - \sqrt3 \approx 0.267949$ diyelim. $r + 1/r = 4$ olduğundan şu geçerlidir:
$$ 2 + \cos t = \frac{z^2 + 4 z + 1}{2 z} = \frac{(z + r)(z + 1/r)}{2 z} . $$
Basit kesirler, $1/r - r = 2 \sqrt3$ ile, şunu verir:
$$ \frac{1}{2 + \cos t} = \frac{1}{\sqrt3} \Big( \frac{1}{1 + r z} - \frac{r}{z + r} \Big) . $$
$|z| = 1$ çemberi üzerinde $|r z| < 1$ ve $|r / z| < 1$'dir, dolayısıyla iki terim de geometrik seridir:
$$ \frac{1}{1 + r z} = \sum_{n \ge 0} (-r)^n z^n , \qquad - \frac{r}{z + r} = - \frac{r / z}{1 + r / z} = \sum_{n \ge 1} (-r)^n z^{-n} . $$
Buradan şu çıkar:
$$ \frac{1}{2 + \cos t} = \frac{1}{\sqrt3} \sum_{n \in \mathbb{Z}} (-r)^{|n|} e^{i n t} . $$ {#eq:gelf-two-plus-cos}
Katsayılar $\frac{1}{\sqrt3} \approx 0.577350$, $-\frac{r}{\sqrt3} \approx -0.154701$, $\frac{r^2}{\sqrt3} \approx 0.041452$ diye, $-r$ oranıyla sürer. @fig:gelf-opening içindeki doğru budur. Modüllerinin toplamı
$$ \Big\lVert \frac{1}{f} \Big\rVert_W = \frac{1}{\sqrt3} \Big( 1 + \frac{2 r}{1 - r} \Big) = \frac{1}{\sqrt3} \cdot \frac{1 + r}{1 - r} = 1 , $$
olur, çünkü $(1 + r)/(1 - r) = (3 - \sqrt3)/(\sqrt3 - 1) = \sqrt3$'tür. İşaretler sırayla değişir, dolayısıyla bu toplam $1/f$'nin $t = \pi$'deki değeridir ve bu, onun maksimumudur.

Geometrik azalma, $z^2 + 4 z + 1$'in $-r$ ve $-1/r$ sıfırlarından gelir. Bunlar birim çemberin üzerinde değildir; biri $1 - r$ uzaklıkta içeride, öteki $1/r - 1$ uzaklıkta dışarıdadır. Sıfırları çembere daha yakın olan bir fonksiyon daha yavaş bir azalma verirdi.

## Bölümün planı

Hesap, $f$'nin özel biçimini kullandı. Genel bir $f \in W$ için basit kesirler yoktur ve $1/f$'nin katsayılarının bir formülü yoktur. Gelfand'ın ispatı yalnızca $W$ cebirini ve normunu kullanır. Kısım 11.2, Banach cebirlerini tanımlar ve Bölüm 8'in spektrumunu onlara genişletir. Kısım 11.3 karakterleri, yani $\varphi(a b) = \varphi(a) \varphi(b)$ olan sıfırdan farklı doğrusal $\varphi$ dönüşümlerini inceler. Kısım 11.4 her elemanı karakterlerin uzayı üzerinde bir fonksiyona çevirir ve Wiener lemmasını ispatlar. Kısım 11.5 ve 11.6 bir involüsyon ekler ve teoriyi bir Hilbert uzayı üzerindeki normal operatörlere uygular.

::: check chk:gelf-examples
1. $\cos^2 t$'nin katsayılarını ve $W$'deki normunu bulun.
2. $\lVert f \rVert_\infty < \lVert f \rVert_W$ olan bir $f \in W$ bulun.
3. @eq:gelf-two-plus-cos açılımını kullanarak $\frac{1}{2 \pi} \int_0^{2 \pi} \frac{dt}{2 + \cos t}$ integralini bulun.
:::
