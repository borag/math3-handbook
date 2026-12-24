---
title: Kaybolan eğriler
source: content/N20-geometric-measure-theory/08-currents/01-curr-opening.md
source_hash: "b7ed8b78"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tel üzerindeki sabun zarı, alanı en küçük olan bir yüzeydir. Doğrudan yöntem, sınırları aynı olan ve alanları en küçük değere giden $S_1, S_2, \dots$ yüzeylerini alır ve bir limit arar. Bu kısım, kümelerin bir limitinin yanlış gittiği iki yolu ve doğru gittiği bir yolu gösterir.

## Küçük çemberler

$C_{k,1}, \dots, C_{k,k}$, @fig:curr-opening içindeki çemberler olsun; her biri saat yönünün tersine dolaşılsın. Bunlar, yarıçapı $1/k$ olan ve üst üste binmeyen $D_{k,i}$ disklerini sınırlar. Pürüzsüz bir $\omega = a \, dx + b \, dy$ $1$-formu için Stokes teoremi şunu verir:
$$ \sum_{i=1}^k \int_{C_{k,i}} \omega = \sum_{i=1}^k \int_{D_{k,i}} \Big( \frac{\partial b}{\partial x} - \frac{\partial a}{\partial y} \Big) dx \, dy . $$
Sağ taraf en çok, $k \cdot \frac{\pi}{k^2} = \frac{\pi}{k}$ ile $\big| \frac{\partial b}{\partial x} - \frac{\partial a}{\partial y} \big|$ ifadesinin kare üzerindeki maksimumunun çarpımı kadardır. Demek ki çemberler her pürüzsüz forma gitgide daha az etki eder. Fonksiyoneller olarak $0$'a yakınsarlar.

Başka limitler bununla uyuşmaz. Çemberler eşit biçimde yayılmışsa birleşimleri küme olarak dolu kareye yakınsar, uzunlukları da alanın bir katına zayıf yıldız yakınsar. Fonksiyoneller küçük çemberleri unutur, çünkü bunlar neredeyse hiçbir şeyi sınırlamaz.

## İnce dokunaçlar

İkinci örnek, en küçük alan probleminin kendisindedir. $\mathbb{R}^3$ içinde sınırı birim çember olan en küçük alanlı yüzey, düz $D$ diskidir. $D$'nin $k \ge 2$ noktasını, bu noktaların çevresindeki $k^{-2}$ yarıçaplı diskler ayrık olacak ve $D$ içinde kalacak şekilde alın. Bu diskleri kesip çıkarın ve her deliğin üzerine, yüksekliği $1$ olan kapaklı ince bir silindir koyun. $k$ dokunaçlı bu yüzeye $S_k$ deyin (@fig:curr-tentacle).

::: figure fig:curr-tentacle {fig=n20-curr-tentacle width=0.95}
Yandan görülen $S_k$ yüzeyi; dokunaçların yarıçapı büyütülmüştür. (a) Birkaç dokunaç. (b) Daha çok ve daha ince dokunaçlar. Gitgide daha yoğun bir nokta kümesi üzerinde $1$ yüksekliğine kadar uzanırlar.
:::

Kapaklar deliklerin yerini alır, bu yüzden yalnızca yan yüzler alan ekler:
$$ \operatorname{area}(S_k) = \pi + k \cdot 2\pi k^{-2} \cdot 1 = \pi + \frac{2\pi}{k} . $$
Demek ki $S_k$ yüzeyleri doğru sınıra sahiptir ve alanları en küçük değere gider. Noktalar $D$ içinde yoğun hâle gelirse yüzeyler küme olarak dolu $D \times [0, 1]$ silindirine yakınsar.

$\mathbb{R}^3$ üzerinde pürüzsüz bir $\omega$ $2$-formu için fark küçüktür. $S_k$'nin $D$ içinde olmayan parçası, $k$ küçük diskle birlikte, dolu dokunaçların sınırıdır. Bunların hacmi $k \cdot \pi k^{-4} = \pi/k^3$ olur. Stokes teoremi gereğince şu geçerlidir:
$$ \Big| \int_{S_k} \omega - \int_D \omega \Big| \le \frac{\pi}{k^3} \max |d\omega| \to 0 . $$
Fonksiyoneller olarak yüzeyler diske yakınsar.

## Neyi koruyoruz

Her iki örnekte de iki yüzeyin farkı, hacmi küçük olan bir şeyin sınırıdır. Bu fikir, @sec:curr-flat-norm kısmındaki düz norma dönüşür. Bunun bir bedeli vardır. Birinci örnekte limitin uzunluğu, dizinin her bir elemanınınkinden küçüktür. Bir limitin kütlesi daha küçük olabilir; daha büyük olamayacağını da göreceğiz.

Formlar üzerindeki bir fonksiyoneli ölçmek için önce formları bir noktada ölçeriz (@sec:curr-comass).

::: check chk:curr-opening
1. $k$ çemberin $1/k$ yarıçapı yerine $1/\sqrt{k}$ koyun. Disklerle yapılan kestirim ne verir? Bu hâlâ $0$'a giden bir kestirim midir?
2. Bir dokunacın kapağı neden hiç alan eklemez?
3. Fonksiyoneller olarak $0$'a yakınsarken uzunlukları sonsuza giden bir kapalı eğri dizisi verin.
:::
