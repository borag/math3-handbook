---
title: Kanal kapasitesi
source: content/P5-information-theory/07-channel-capacity/index.md
source_hash: "cbad369d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eski bir daktilonun 26 tuşu var. Bir tuşa bastığınızda daktilo, her biri $\frac12$ olasılıkla, tuşun harfini ya da alfabedeki bir sonraki harfi basıyor. Z'den sonra yine A gelir. Biri sayfayı okuyor ve hangi tuşlara bastığınızı bilmek istiyor. Bu okuyucuya bir vuruşla ne kadar şey söyleyebilirsiniz?

@fig:cpty-typewriter güvenli bir yol gösteriyor. Tuşları birer atlayarak kullanın. O zaman hiçbir iki tuş aynı harfi basamaz, bu yüzden okuyucu hiçbir zaman kuşkuya düşmez. Böyle 13 tuş vardır ve bir vuruş $\log 13 = 3.70$ bit taşır. Öteki 13 tuş hiç kullanılmaz. 26 tuşun hepsinin akıllıca bir kullanımı daha fazlasını taşıyabilir mi?

::: figure fig:cpty-typewriter {fig=p5-cpty-typewriter width=1.0}
Daktilonun bir parçası. Her tuş, her biri $\frac12$ olasılıkla, kendi harfini ya da bir sonrakini basar. Koyu A, C, E, G tuşları birer atlayarak seçilmiştir. Bunların hiçbir ikisi aynı harfi basamaz.
:::

Cevap hayırdır ve bu bölüm nedenini söyler. Makine bir kanaldır: her girdi için çıktılar üzerinde bir dağılım verir. Gönderici girdilerin dağılımını seçer ve girdi ile çıktı arasındaki bilgi bu seçime bağlıdır. Bu bilginin en büyük değeri kanalın kapasitesidir. Kapasite için bir üst sınır bütün girdi dağılımlarını aynı anda kapsamalıdır ve bunu tek bir kısa hesapla yapan bir test bulacağız.

Bölüme iki soru yol gösterir. En iyi girdi dağılımını nasıl buluruz ve onun en iyi olduğunu nasıl biliriz? Bir kanalı birçok kez ya da birkaç kanalı birlikte kullanırsak ne olur? Son kısım resmi tersine çevirir. Orada bilinmeyen girdi, bir metnin kaynağıdır ve kapasite, kaynağı bilmeyen bir kodlayıcının bunun için ödediği bedeldir.

Kapasite bu bölümde bir formüldür. Onun aynı zamanda küçük hatalı kodların en büyük oranı olması Bölüm 8 ve 9'un konusudur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kanalı matris olarak yazmak ve çıktının dağılımını bulmak;
- belleksiz bir kanalın ne olduğunu ve geri beslemenin bir kelime için olan formülü neden değiştirdiğini söylemek;
- en iyi bir girdi dağılımının var olduğunu ispatlamak ve verilen bir dağılımın en iyi olup olmadığını her harf için bir koşulla test etmek;
- sık karşılaşılan kanalların kapasitesini elle, herhangi bir sonlu kanalınkini ise hata sınırı ispatlanmış bir algoritmayla hesaplamak;
- yan yana ya da bir seçim olarak kullandığınız birkaç kanalın kapasitesini hesaplamak;
- hiçbir hataya izin verilmezse kapasitenin ne kadarının kaldığını söylemek;
- bir metni sonlu sayıda kaynaktan hangisinin yazdığını bilmemenin bedelini hesaplamak.

## Ön koşullar

Bölüm 1: @thm:entr-bounds, @def:entr-conditional, @thm:entr-chain-rule, @cor:entr-subadditivity ve bir kez @eq:entr-small. Bölüm 2: @def:mutu-divergence, @thm:mutu-nonnegative, @prop:mutu-forms, @thm:mutu-concave-convex, @prop:mutu-continuous, @thm:mutu-data-processing, @thm:mutu-divergence-processing ve bir kez @eq:mutu-cross. Alıştırmalar ayrıca @thm:mutu-contraction ve @thm:mutu-pinsker sonuçlarını kullanır. P1: @thm:jensen. N3: @thm:cpt-heine-borel, @prop:cpt-rm-sequential, @thm:mcont-extreme-value. İki alıştırma doğrusal cebir kullanır: vektörler, yalnızca bütün katsayıları 0 olan toplam sıfır vektörünü veriyorsa doğrusal bağımsızdır ve $\mathbb{R}^m$ içinde $m$'den çok vektör hiçbir zaman doğrusal bağımsız değildir. Sıfır hata üzerine olan metin, bir çizgeyi ve onun köşelerinin D1'deki anlamda bir [[independent-set|bağımsız kümesini]] kullanır.

Bütün alfabeler sonludur ve boş değildir, $\log$'un tabanı 2'dir ve $\ln$ doğal logaritmadır. Bölüm 2'deki gibi, $\mathcal{X}$'ten $\mathcal{Y}$'ye bir $W$ kanalı her $x$ girdisi için $\mathcal{Y}$ üzerinde $W_x(y) = W(y \mid x)$ olan bir $W_x$ dağılımı verir. Dağılımı $p$ olan bir girdinin çıktısının dağılımı $pW$'dir ve $I(p, W)$ bu ikisi arasındaki bilgidir. @eq:mutu-mean-divergence gereğince
$$ I(p, W) = \sum_{x \in \mathcal{X}} p(x) \, D(W_x \,\Vert\, pW) . $$ {#eq:cpty-mean}
Burada ve sonrasında, $p(x) = 0$ olan bir terim, ıraksaması $\infty$ olsa da $0$'dır. $\delta_x$ dağılımı $x$ harfine 1 olasılığını verir.

Programlar `examples/P5/capacity/` içindedir.
