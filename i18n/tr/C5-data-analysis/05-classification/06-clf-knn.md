---
title: "En yakın komşular"
source: content/C5-data-analysis/05-classification/06-clf-knn.md
source_hash: "77ec6575"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bayes sınıflandırıcısını kestirmenin üçüncü yolu hiçbir model kullanmaz. $x$'e yakın noktaların $p_k(x)$ sonsalı yaklaşık aynı olmalıdır; bu yüzden $x$'in yakınındaki eğitim noktalarının sınıfları onu kestirir.

## Kural

::: definition def:clf-knn (k-en yakın komşu sınıflandırıcısı)
$x_1, \dots, x_n$, sınıfları $y_1, \dots, y_n$ olan eğitim noktaları ve $1 \le k \le n$ olsun. Yeni bir $x$ noktası için eğitim noktalarını $x$'e Öklid uzaklıklarına göre, eşitlikleri indisle bozarak sıralayın ve $N_k(x)$ ilk $k$ nokta olsun. $x$'e $N_k(x)$ içinde en sık görülen sınıfı atayan sınıflandırıcıya **k-en yakın komşu sınıflandırıcısı** (k-nearest neighbour classifier, **k-NN**) denir. Bu oylamada eşitlik olursa, eşit sınıflardan, $N_k(x)$ içinde $x$'e en yakın noktanın ait olduğu sınıf atanır.
:::

::: lean def:clf-knn
:::

İki sınıf için $N_k(x)$ içindeki sınıf 1 oranı $\hat p(x)$, $p(x)$'i kestirir ve kural, eşitlikler dışında, $\hat p(x) > 1/2$ olduğunda sınıf 1 der. $k = 1$ ile kural en yakın eğitim noktasının sınıfını kopyalar.

::: algorithm alg:clf-knn (k-en yakın komşu sınıflandırıcısı)
Girdi: sınıfları $y_i$ olan $x_i \in \mathbb{R}^p$ eğitim noktaları, bir $k \le n$ sayısı, yeni bir $x$ noktası.
1. Her $i$ için $d_i = |x - x_i|^2$'yi hesaplayın.
2. İndisleri $d_i$'ye göre, eşitlikleri indise göre bozarak sıralayın ve ilk $k$ tanesini tutun.
3. Tutulan $k$ nokta arasında her sınıfın oylarını sayın.
4. En çok oy alan sınıfı döndürün. Birkaç sınıf eşitse, 2. adımın sırasında ilk noktası en önce gelen sınıfı döndürün.
:::

Uydurulacak bir şey yoktur, ama her yeni nokta uzaklıklar için $O(n p)$, sıralama için $O(n \log n)$ işleme mal olur. `classify` paketinin `KNN` fonksiyonu bu adımları izler.

## k'nin seçimi

@fig:clf-knn içindeki resim $k$'nin etkisini gösterir. $k = 1$ ile sınır her eğitim noktasının çevresinden dolanır ve eğitim hatası 0'dır. $k$ büyüdükçe sınır daha pürüzsüz ve Bayes sınırına daha yakın olur. Aynı dağılımdan 2000 yeni noktada (tohum 20260604) test hataları $k = 1$ için 407, $k = 5$ için 326 ve $k = 25$ için 304'tür; eğitim hataları ise 0, 21 ve 24'tür. Bu dağılımın Bayes hatası $\Phi(-1.5/\sqrt 2) = 0.1444$'tür, yani 2000'de yaklaşık 289 hatadır.

::: figure fig:clf-knn {fig=c5-clf-knn width=0.95}
Simüle veriler üzerinde (tohum 20260504) $k = 1$, 5 ve 25 için (soldan sağa) k-NN bölgeleri. Sınıf 0'ın 100 noktası (dolu) vardır; normaldir, beklenen değeri $(0, 0)$ ve kovaryansı $I$'dır. Sınıf 1'in de 100 noktası (içi boş) vardır; normaldir, beklenen değeri $(1.5, 1.5)$ ve kovaryansı $I$'dır. Gölgeli bölgeye sınıf 1 denir. Kesikli doğru $x_1 + x_2 = 1.5$ Bayes sınırıdır.
:::

Küçük bir $k$ eğitim kümesinin gürültüsünü izler, büyük bir $k$ ise $p(x)$'in değiştiği bölgeler üzerinden ortalama alır. $k = n$ uç durumunda kural her noktaya çoğunluk sınıfını atar. Cover ve Hart'ın gösterdiği gibi $k = 1$ bile umutsuz değildir.

::: proposition prop:clf-cover-hart (Cover ve Hart) {lean="none: Mathlib has no convergence of the nearest neighbour in a sample to the query point, on which the limit of the 1-NN error rests"}
Eğitim ikilileri $(X, Y)$'nin bağımsız kopyaları olsun; iki sınıf, $p(x)$ sonsalı ve $X$'in $\mathbb{R}^p$ üzerinde herhangi bir dağılımı olsun. $n \to \infty$ iken 1-NN sınıflandırıcısının beklenen hata oranı $R_{\mathrm{NN}} = E[2 p(X) (1 - p(X))]$'e yakınsar ve
$$ R^* \le R_{\mathrm{NN}} \le 2 R^* (1 - R^*) \le 2 R^* . $$
:::

Cover ve Hart limiti, hemen hemen her yerde sürekli olan sınıf yoğunlukları için ispatladı; genel durum [@devroye1996, Bölüm 5] içindedir. Onu burada ispatlamıyoruz; @exr:clf-cover-hart sınırları ondan türetir. Yeni nokta ile en yakın komşusunun sonsalı hemen hemen aynıdır ve bağımsız olarak çekilen iki sınıfları farklı olduğunda kural yanılır. Bunun olasılığı $2 p (1 - p)$'dir. Simülasyonda 0.2035 olan 1-NN test hatası, $R^* = 0.1444$ ile $2 R^* (1 - R^*) = 0.2471$ arasındadır.

## Ölçekleme ve boyut

Uzaklıklar birimlere bağlıdır. Tümörlerin ham birimlerindeki 10 ortalama ölçümünde alan 143.5'ten 2501'e, düzgünlük ise 0.05'ten 0.16'ya kadar değişir. Bu yüzden hemen hemen her uzaklığı alan belirler. Test tümörlerinde k-NN şu hataları yapar:

| $k$ | 1 | 3 | 5 | 9 | 15 | 25 | 51 |
|---|---|---|---|---|---|---|---|
| standartlaştırılmış | 14 | 13 | 12 | 10 | 10 | 9 | 7 |
| ham birimler | 26 |  | 17 |  | 17 |  |  |

Eğitim ortalamaları ve standart sapmalarıyla standartlaştırmak (@def:dmx-standardized) 1-NN'nin hatalarını 26'dan 14'e indirir. Tablo $k$'yi seçmek için kullanılmamalıdır: test kümesi üzerinde seçilen bir $k$ kendi test hatasını gereğinden iyimser yapar. $k$'yi dürüstçe seçmek, sonraki bölümdeki çapraz doğrulamanın işidir.

Rakamların 64 pikseli vardır ve @sec:dmx-dimension yüksek boyutta uzaklıkların hepsinin birbirine benzeyebileceği konusunda uyarmıştı. Rakamlarda öyle değildir: en büyük uzaklığın en küçüğe oranının ortancası 4.12'dir; bağımsız düzgün dağılmış koordinatlar için bu yaklaşık 1.61'dir. Demek ki en yakın komşular işe yaramalıdır ve yarar da. @sec:clf-irls kısmındaki ayırmayla 1-NN 597 test rakamında 7 hata yapar; bunların üçü “bir” denen sekizlerdir. 3-NN ve 5-NN'nin her biri 9 hata yapar. Basit kural, 23 hatası olan multinom lojistik modeli geçer, çünkü rakamlar arasındaki sınırlar piksellere göre doğrusal olmaktan uzaktır.

::: check chk:clf-knn
1. Hiçbir iki eğitim noktası çakışmadığında 1-NN'nin eğitim hatası neden her zaman 0'dır?
2. $k = n$ ile k-NN ne öngörür?
3. $R^* = 0.05$ ise @prop:clf-cover-hart, $R_{\mathrm{NN}}$ için hangi aralığa izin verir?
:::
