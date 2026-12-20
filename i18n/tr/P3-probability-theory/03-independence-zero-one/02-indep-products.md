---
title: Çarpım ölçüleri ve varlık
source: content/P3-probability-theory/03-independence-zero-one/02-indep-products.md
source_hash: "95ef1299"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağımsızlık, ortak dağılımın bir özelliğidir. İki rastgele değişken için bu özellik, ortak dağılımın iki dağılımın çarpımı olduğunu söyler. Ölçülerin çarpımları da N6, Bölüm 7'nin konusudur. Bu kısım iki dili birleştirir ve hangi bağımsız ailelerin var olduğunu sorar.

::: example ex:indep-diagonal (Bir çarpım dağılımı ve bir köşegen dağılımı)
$X$ ve $Y$ bağımsız olsun ve $(0, 1)$ üzerinde düzgün olsun. $(X, Y)$ ikilisi birim kare üzerinde düzgündür: dağılımı her $(a, b] \times (c, d]$ dikdörtgenine, alanı olan $(b - a)(d - c)$ olasılığını verir. Böylece $\mathbb{P}(X + Y \le 1) = \frac12$ olur, bu bir üçgenin alanıdır ve
$$ \mathbb{E}[XY] = \int_0^1 \int_0^1 xy \, dx \, dy = \frac12 \cdot \frac12 = \frac14 . $$
Şimdi $Y' = X$ alın. O zaman $Y'$ yine $(0, 1)$ üzerinde düzgündür ama $(X, Y')$ ikilisi karenin köşegeni üzerindedir ve bu, alanı $0$ olan bir kümedir. Dağılımı iki düzgün dağılımın çarpımı değildir, $\mathbb{P}(X + Y' \le 1) = \mathbb{P}(X \le \frac12) = \frac12$ değeri rastlantıyla çıkar ve $\mathbb{E}[XY'] = \mathbb{E}[X^2] = \frac13$ olur. İki ikilinin marjinal dağılımları aynıdır, ortak dağılımları farklıdır.
:::

## Bağımsız bir ikilinin dağılımı

$X$, $(E, \mathcal{E})$ üzerinde bir rastgele eleman, $Y$ de $(G, \mathcal{G})$ üzerinde bir rastgele eleman olsun ve ikisi aynı olasılık uzayında tanımlansın. $(X, Y)$ ikilisi, N6'nın $\mathcal{E} \otimes \mathcal{G}$ çarpım σ-cebiriyle donatılmış $E \times G$ üzerinde bir rastgele elemandır (@def:fub-product-sigma). Dağılımı $\mu_{(X, Y)}$ ortak dağılımdır ve $\mu_X \otimes \mu_Y$ çarpım ölçüsü, N6, @def:fub-product-measure tanımındaki ölçüdür.

::: proposition prop:indep-product-law (Bağımsızlık bir çarpım dağılımıdır)
$X$ ve $Y$ rastgele elemanları, ancak ve ancak $\mathcal{E} \otimes \mathcal{G}$ üzerinde $\mu_{(X, Y)} = \mu_X \otimes \mu_Y$ ise bağımsızdır. Aynısı $n$ rastgele eleman $X_1, \ldots, X_n$ ve onların $n$ dağılımının çarpımı için de geçerlidir.
:::

::: proof
$B \in \mathcal{E}$ ve $C \in \mathcal{G}$ olmak üzere bir $B \times C$ dikdörtgeni için şu eşitlikler geçerlidir:
$$ \mu_{(X, Y)}(B \times C) = \mathbb{P}(X \in B, Y \in C), \qquad (\mu_X \otimes \mu_Y)(B \times C) = \mathbb{P}(X \in B) \, \mathbb{P}(Y \in C) . $$
İki dağılım eşitse bu iki sayı bütün $B$ ve $C$ için eşittir ve bu, $\sigma(X)$ ile $\sigma(Y)$'nin bağımsızlığıdır. Tersine, $X$ ve $Y$ bağımsızsa iki olasılık dikdörtgenler üzerinde aynıdır. Dikdörtgenler $\mathcal{E} \otimes \mathcal{G}$'yi üreten bir π-sistemi oluşturur, bu yüzden iki olasılık @thm:pspace-law-unique gereğince $\mathcal{E} \otimes \mathcal{G}$ üzerinde aynıdır. $n$ çarpan için ispat aynıdır, yalnızca $B_1 \times \cdots \times B_n$ kutuları kullanılır.
:::

Önerme, bağımsız bir ikiliyle ilgili her soruyu bir çarpım ölçüsüyle ilgili soruya çevirir. Sonra N6'nın Tonelli ve Fubini teoremleri (@thm:fub-tonelli, @thm:fub-fubini) beklenen değerleri ardışık integraller olarak hesaplar. P1, sonraki sonucu kesikli değişkenlerle yaklaşıklık yaparak ispatlamıştı (@thm:expectation-product-independent). İşte ikinci bir ispat; çarpım dağılımından ve Fubini teoreminden gelir.

::: proposition prop:indep-mean-product (Bir çarpımın beklenen değeri)
$X$ ve $Y$ bağımsız gerçek rastgele değişkenler olsun.

1. $X, Y \ge 0$ ise $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ olur ve değerler $[0, \infty]$ içindedir.
2. $X$ ve $Y$ integrallenebilir ise $XY$ integrallenebilirdir ve $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ olur.
3. $f$ ve $g$ Borel fonksiyonları olsun ve $f(X)$ ile $g(Y)$ integrallenebilir olsun. O zaman $\mathbb{E}[f(X) g(Y)] = \mathbb{E}[f(X)] \, \mathbb{E}[g(Y)]$ olur.
:::

::: proof
$(X, Y)$ ikilisi ve $h(x, y) = xy$ fonksiyonu için değişken değiştirme formülü (@thm:pexp-change-variables) ve @prop:indep-product-law gereğince şu eşitlik geçerlidir:
$$ \mathbb{E}[XY] = \int_{\mathbb{R}^2} xy \, d\mu_{(X, Y)}(x, y) = \int_{\mathbb{R}^2} xy \, d(\mu_X \otimes \mu_Y)(x, y) . $$
Madde 1 için integrand, çarpım dağılımının desteği üzerinde negatif değildir ve Tonelli teoremi $\int \big( \int xy \, d\mu_Y(y) \big) d\mu_X(x) = \int x \, \mathbb{E}[Y] \, d\mu_X(x) = \mathbb{E}[X] \, \mathbb{E}[Y]$ sonucunu verir. Madde 2 için, madde 1'i $|X|$ ve $|Y|$ üzerine uygularsak $\mathbb{E}|XY| = \mathbb{E}|X| \, \mathbb{E}|Y| < \infty$ buluruz. Böylece $xy$ çarpım dağılımına göre integrallenebilirdir ve Fubini teoremi aynı ardışık integrali verir. Madde 3, $f(X)$ ve $g(Y)$ değişkenleri için madde 2'dir. Bu değişkenler bağımsızdır, çünkü $\sigma(f(X)) \subseteq \sigma(X)$ ve $\sigma(g(Y)) \subseteq \sigma(Y)$.
:::

@ex:indep-diagonal örneğinde $(X, Y')$ ikilisi için $\mathbb{E}[XY'] = \frac13 \ne \frac14$ olur, bu yüzden $X$ ve $Y'$ bağımsız değildir. Madde 2'nin karşıtı yanlıştır: $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ yalnızca $X$ ve $Y$'nin korelasyonsuz olduğunu söyler. Bütün sınırlı $f$ ve $g$ için madde 3 bağımsızlığa denktir, çünkü $f = \mathbf{1}_B$ ve $g = \mathbf{1}_C$ gösterge fonksiyonları çarpım kuralını verir.

## Bağımsız diziler vardır

Güçlü yasa, 0-1 yasaları ve sonraki bölümün rastgele serileri, dağılımları verilmiş bağımsız rastgele değişkenlerden oluşan bir $X_1, X_2, \ldots$ dizisinden yola çıkar. Böyle bir dizi vardır. Bölüm 1 onu $[0, 1)$ üzerinde Lebesgue ölçüsüyle kurdu (@prop:pspace-quantile-sample önermesinin madde 2'si). Bu kurulum, tek bir düzgün sayının ikili basamaklarını sonsuz sayıda oyuncuya dağıtır ve her oyuncu kendi basamaklarını kantil dönüşümüyle bir değişkene çevirir.

N6 ikinci bir kurulum verir: olasılıkların sonsuz çarpımı (@prop:fub-independent-sequences). $\mathbb{R}$ üzerindeki $\mu_1, \mu_2, \ldots$ dağılımları için, çarpım σ-cebiriyle donatılmış $\mathbb{R}^{\mathbb{N}}$ üzerinde tek bir $\bigotimes_n \mu_n$ olasılığı vardır. Bu olasılık altında $x \mapsto x_n$ koordinatları bağımsızdır ve $x_n$'nin dağılımı $\mu_n$'dir. Bu olasılık her $B_1 \times \cdots \times B_n \times \mathbb{R} \times \mathbb{R} \times \cdots$ kutusuna $\mu_1(B_1) \cdots \mu_n(B_n)$ olasılığını verir. @thm:pspace-law-unique gereğince bu dağılımlara sahip her bağımsız dizinin dağılımı $\bigotimes_n \mu_n$'dir. Böylece iki kurulum aynı dağılımı verir.

Olasılıktaki birçok dizi bağımsız değildir: bir rastgele yürüyüşün konumları, bir Markov zincirinin durumları, Brown hareketinin birçok andaki değerleri. Her biri, Bölüm 1'deki gibi, sonlu boyutlu dağılımlarıyla verilir. Soru, hangi sonlu boyutlu dağılım ailelerinin tek bir rastgele diziden geldiğidir. Kolmogorov'un cevabı genişleme teoremidir.

::: theorem thm:indep-kolmogorov-extension (Kolmogorov genişleme teoremi)
Her $n \ge 1$ için $\nu_n$, Borel kümeleriyle donatılmış $\mathbb{R}^n$ üzerinde bir olasılık olsun. Ailenin tutarlı olduğunu varsayın: her $n$ için ve her Borel kümesi $B \subseteq \mathbb{R}^n$ için şu eşitlik geçerlidir:
$$ \nu_{n+1}(B \times \mathbb{R}) = \nu_n(B) . $$
O zaman, çarpım σ-cebiriyle donatılmış $\mathbb{R}^{\mathbb{N}}$ üzerinde, her $n$ ve her Borel kümesi $B \subseteq \mathbb{R}^n$ için $\nu(B \times \mathbb{R} \times \mathbb{R} \times \cdots) = \nu_n(B)$ olacak şekilde tek bir $\nu$ olasılığı vardır.
:::

Teoremi burada ispatlamıyoruz. Teklik, $B \times \mathbb{R} \times \cdots$ silindirleri bir π-sistemi oluşturduğu için @thm:pspace-law-unique teoreminden çıkar. Varlık zor kısımdır: $\nu$ silindirler üzerinde teoremin formülüyle tanımlanır ve Carathéodory'nin genişleme teoremi (N6, Bölüm 3) silindirler üzerinde sayılabilir toplamsallığı ister. Bunun ispatı, $\mathbb{R}^n$ üzerindeki bir Borel olasılığının kompakt kümelerle içten düzenli olduğunu kullanır. P4, Bölüm 1 teoremi Polonya uzayları üzerindeki dağılımlar için ve $\mathbb{N}$'den başka indeks kümeleri için ispatlar. Çarpım dağılımları için, yani $\nu_n = \mu_1 \otimes \cdots \otimes \mu_n$ için, teorem N6'nın sonsuz çarpımını verir.

::: example ex:indep-markov-consistent (Bir rastgele yürüyüşün dağılımları tutarlıdır)
$\nu_n$, adımları $\pm 1$ olan ve her biri $\frac12$ olasılıklı basit bir rastgele yürüyüş için $(S_1, \ldots, S_n)$'nin dağılımı olsun: $\nu_n$, $s_0 = 0$'dan başlayan ve adımları $\pm 1$ olan her $(s_1, \ldots, s_n)$ yoluna $2^{-n}$ olasılığını verir. Tutarlılık sağlanır: uzunluğu $n$ olan bir yolun uzunluğu $n + 1$ olan tam olarak iki genişlemesi vardır ve her birinin olasılığı $2^{-n-1}$'dir. Burada genişleme teoremine gerek yoktur, çünkü $S_n = X_1 + \cdots + X_n$ ve adımlar bağımsızdır. Bir Markov zincirinde $\nu_n$ dağılımları geçiş olasılıklarının bir çarpımıyla verilir ve tutarlılık, matrisin her satırının toplamının $1$ olması olgusudur. Bölüm 12 bunu kullanır.
:::

::: check chk:indep-products
1. $X$ ve $Y$ bağımsız olsun ve ikisi de ortalaması $1$ olan üstel dağılıma sahip olsun. $\mathbb{P}(X \le Y)$ değerini çarpım dağılımına göre bir integral olarak hesaplayın.
2. $X$, $\{-1, 0, 1\}$ üzerinde düzgün olsun ve $Y = X^2$ olsun. $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ olduğunu ve $X$ ile $Y$'nin bağımsız olmadığını gösterin.
3. $\nu_1$, $[0, 1]$ üzerindeki düzgün dağılım olsun ve $\nu_2$, $\{(t, t) : 0 \le t \le 1\}$ köşegeni üzerindeki düzgün dağılım olsun. $n = 1$ için tutarlılık koşulunu sağlarlar mı? Hangi rastgele diziyi başlatırlar?
:::
