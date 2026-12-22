---
title: "Bayes sınıflandırıcısı"
source: content/C5-data-analysis/05-classification/02-clf-bayes.md
source_hash: "d9f414da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verinin nasıl oluştuğunu bildiğimizi varsayalım. O zaman hangi kural en az hatayı yapardı? Cevap, bölümün her yöntemi için bir hedeftir.

## En iyi kural

$(X, Y)$ rastgele bir ikili olsun; $X$ $\mathbb{R}^p$ içinde, $Y$ $\{1, \dots, K\}$ içinde olsun. $\pi_k = P(Y = k)$, $k$ sınıfının önsel olasılığı olsun ve $Y = k$ verildiğinde $X$'in yoğunluğu $f_k$ olsun. O zaman $X$'in yoğunluğu $f = \sum_l \pi_l f_l$'dir ve Bayes kuralı (@thm:bayes) gereğince, $f(x) > 0$ olan bir $x$ noktasında $k$ sınıfının olasılığı şudur:
$$ p_k(x) = P(Y = k \mid X = x) = \frac{\pi_k f_k(x)}{\sum_{l=1}^K \pi_l f_l(x)} $$ {#eq:clf-posterior}
İki sınıf için $p(x) = p_1(x)$ yazarız.

::: definition def:clf-bayes (Bayes sınıflandırıcısı)
Bir $g$ sınıflandırıcısının hata oranı $R(g) = P(g(X) \ne Y)$'dir; bu, yanlış bir sınıfın maliyeti 1, doğru bir sınıfın maliyeti 0 olduğunda beklenen kayıptır. $x$'e $p_k(x)$'i, ya da aynı şey demek olan $\pi_k f_k(x)$'i, en büyük olan bir $k$ sınıfını atayan $g^*$ sınıflandırıcısına **Bayes sınıflandırıcısı** (Bayes classifier) denir; eşitlik durumunda böyle $k$'lerin en küçüğü atanır. Onun $R^* = R(g^*)$ hata oranına **Bayes hatası** (Bayes error) denir.
:::

::: lean def:clf-bayes
:::

::: theorem thm:clf-bayes-optimal (Bayes sınıflandırıcısı optimaldir)
$\{x : g(x) = k\}$ kümeleri Borel kümeleri olan her $g$ sınıflandırıcısı için $R(g) \ge R^*$'dır ve
$$ R^* = 1 - E\Big[ \max_k p_k(X) \Big] . $$
:::

::: proof
$g$'nin doğru olma olasılığı şudur:
$$ P(g(X) = Y) = \sum_{k=1}^K \int_{\{g = k\}} \pi_k f_k(x) \, dx = \int \pi_{g(x)} f_{g(x)}(x) \, dx = E\big[ p_{g(X)}(X) \big] , $$
çünkü $\pi_k f_k(x) = p_k(x) f(x)$'tir. Her $x$ için $p_{g(x)}(x) \le \max_k p_k(x) = p_{g^*(x)}(x)$ olur. Beklenen değer almak $1 - R(g) \le E[\max_k p_k(X)] = 1 - R^*$ verir.
:::

::: lean thm:clf-bayes-optimal
:::

İki sınıf için, $p(x) > 1/2$ olduğunda $g^*(x) = 1$'dir ve $R^* = E[\min(p(X), 1 - p(X))]$ olur. Bayes hatası, dağılım bilindiğinde bile kalan hatadır: aynı ölçümlere sahip iki tümörün sınıfları yine de farklı olabilir.

## İki Gauss sınıfı

$\pi_0 = 0.7$ ve $\pi_1 = 0.3$ olsun; $X$ normal, varyansı 1, beklenen değeri sınıf 0'da 0, sınıf 1'de 2 olsun. O zaman $\pi_1 f_1(x) > \pi_0 f_0(x)$, $\log 0.3 - (x - 2)^2 / 2 > \log 0.7 - x^2 / 2$ demektir, yani
$$ x > 1 + \tfrac12 \log \tfrac73 = 1.4236 . $$
Sınır, 1 orta noktasının sağındadır, çünkü sınıf 0 daha sıktır. $\Phi$ standart normal dağılım fonksiyonu olmak üzere Bayes hatası şudur:
$$ R^* = 0.7 \, \big( 1 - \Phi(1.4236) \big) + 0.3 \, \Phi(1.4236 - 2) = 0.0541 + 0.0847 = 0.1387 . $$

@fig:clf-bayes içindeki resim ayrıca 200 simüle edilmiş ikiliyi gösterir: her biri için, 0.3'ün altındaki bir düzgün dağılmış sayı sınıfı 1 yapar, sonra $X$ kendi sınıfından çekilir. Bayes sınıflandırıcısı 200 ikilinin 22'sini yanlış yerleştirir; bu 0.11 oranı, bu büyüklükteki bir örneklem için $R^*$'a yakındır.

::: figure fig:clf-bayes {fig=c5-clf-bayes width=0.95}
Doğru üzerinde iki Gauss sınıfı: $0.7 f_0$, burada $f_0$ beklenen değeri 0 olan normal yoğunluktur ve $0.3 f_1$, burada $f_1$ beklenen değeri 2 olan normal yoğunluktur; ikisinin de varyansı 1'dir. Bayes sınıflandırıcısı $x = 1.4236$ kesikli doğrusunun sağında sınıf 1 der. Küçük olan eğrinin altındaki gölgeli alan 0.1387 olan Bayes hatasıdır. Alttaki çentikler 200 simüle edilmiş ikilidir (tohum 20260501): sınıf 0'dan 158'i eksenin altında, sınıf 1'den 42'si eksenin üstündedir; Bayes sınıflandırıcısı bunların 22'sini yanlış yerleştirir.
:::

$\pi_k$ ve $f_k$'yi hiçbir zaman bilmeyiz. Bu bölümün yöntemleri Bayes sınıflandırıcısını üç yolla kestirir: her $f_k$'yi kestirerek (@sec:clf-lda), $p_k(x)$'i doğrudan kestirerek (@sec:clf-logistic) ya da yakındaki eğitim noktaları arasında oylama yaparak (@sec:clf-knn).

## Eşit olmayan maliyetler

Bir kanseri kaçırmanın maliyeti bir yanlış alarmınkinden büyüktür. İyi huylu denen kötü huylu bir tümörün maliyeti $c_1 > 0$, kötü huylu denen iyi huylu bir tümörün maliyeti $c_0 > 0$ ve doğru bir kararın maliyeti 0 olsun.

::: proposition prop:clf-cost-threshold (Eşit olmayan maliyetler için eşik)
Beklenen maliyeti en küçük olan sınıflandırıcı, $x$'e şu koşul sağlandığında kötü huylu der:
$$ p(x) > \frac{c_0}{c_0 + c_1} . $$
:::

::: proof
@thm:clf-bayes-optimal ispatındaki gibi, $g$'nin beklenen maliyeti şudur:
$$ \int \Big( c_1 \, p(x) \, \mathbf{1}\{g(x) = 0\} + c_0 \, (1 - p(x)) \, \mathbf{1}\{g(x) = 1\} \Big) f(x) \, dx . $$
Her $x$'te integrand, $c_0 (1 - p(x)) < c_1 p(x)$ ise $g(x) = 1$ için, aksi hâlde $g(x) = 0$ için en küçüktür; bu eşitsizlik ifade edilen koşuldur.
:::

::: lean prop:clf-cost-threshold
:::

$c_0 = c_1$ için bu, Bayes sınıflandırıcısıdır. Kaçırılan bir kanserin maliyeti bir yanlış alarmınkinin 10 katıysa eşik $1/11 \approx 0.091$'dir. Gauss örneğinde sınır sola, $x = 1 + \frac12 \log \frac{7}{30} = 0.2724$'e kayar. Kaçırılan bir sınıf 1'in olasılığı 0.0847'den 0.0126'ya iner, bir yanlış alarmın olasılığı ise 0.0541'den 0.2749'a çıkar.

::: check chk:clf-bayes
1. Gauss örneğinde $x = 1.4236$ ve $x = 0$ için $p(x)$'i bulun.
2. $K$ sınıf varken neden $R^* \le 1 - 1/K$'dir?
3. Bir yanlış alarmın maliyeti kaçırılan bir kanserinkinin 3 katıysa $p(x)$ üzerindeki eşik nedir?
:::
