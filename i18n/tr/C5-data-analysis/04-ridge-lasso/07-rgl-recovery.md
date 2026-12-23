---
title: "Lasso gerçeği ne zaman bulur"
source: content/C5-data-analysis/04-ridge-lasso/07-rgl-recovery.md
source_hash: "b6d399d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verinin, katsayı vektörünün az sayıda elemanı sıfırdan farklı olan bir doğrusal modelden geldiğini varsayalım. Lasso ona ne kadar yakındır ve sıfırdan farklı elemanları ne zaman doğru bulur? Bu kısım uyumun hatası için bir sınır ispatlar, daha keskin iki sonucu ifade eder ve bunları simüle veriler üzerinde kontrol eder.

$y = X\beta^* + \varepsilon$ olsun; burada $\beta^* \in \mathbb{R}^p$ bilinmiyor, $\varepsilon$ ise gürültüdür. $S$, $\beta^*$'ın desteği, yani sıfırdan farklı elemanlarının kümesi, $k$ de bu kümenin büyüklüğü olsun. $p$ sayısı $n$'den büyük olabilir.

## Yavaş yakınsama hızı

::: theorem thm:rgl-slow-rate (Yavaş yakınsama hızı)
$\hat\beta_\lambda$, @eq:rgl-lasso fonksiyonunu minimize etsin ve $\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$ olduğunu varsayalım. O zaman
$$ \frac{1}{n} \lVert X(\hat\beta_\lambda - \beta^*) \rVert^2 \le 3 \lambda \lVert \beta^* \rVert_1 . $$ {#eq:rgl-slow-rate}
:::

::: proof
$\Delta = \hat\beta_\lambda - \beta^*$ olsun. O zaman $y - X\hat\beta_\lambda = \varepsilon - X\Delta$ olur. $\hat\beta_\lambda$, $F$'yi minimize ettiğinden $F(\hat\beta_\lambda) \le F(\beta^*)$'dır:
$$ \frac{1}{2n} \lVert \varepsilon - X\Delta \rVert^2 + \lambda \lVert \hat\beta_\lambda \rVert_1 \le \frac{1}{2n} \lVert \varepsilon \rVert^2 + \lambda \lVert \beta^* \rVert_1 . $$
Soldaki kareyi açın ve $\lVert \varepsilon \rVert^2 / (2n)$ terimini sadeleştirin. Bu, temel eşitsizliği verir:
$$ \frac{1}{2n} \lVert X\Delta \rVert^2 \le \frac{1}{n} \varepsilon^{\mathsf T} X \Delta + \lambda \big( \lVert \beta^* \rVert_1 - \lVert \hat\beta_\lambda \rVert_1 \big) . $$ {#eq:rgl-basic}
Hölder eşitsizliği ve $\lambda$ hakkındaki varsayım gereğince
$$ \frac{1}{n} \lvert \varepsilon^{\mathsf T} X \Delta \rvert \le \frac{1}{n} \lVert X^{\mathsf T} \varepsilon \rVert_\infty \lVert \Delta \rVert_1 \le \frac{\lambda}{2} \big( \lVert \hat\beta_\lambda \rVert_1 + \lVert \beta^* \rVert_1 \big) . $$
Bunu @eq:rgl-basic içinde yerine koyun. Sağ taraf $\frac{3\lambda}{2} \lVert \beta^* \rVert_1 - \frac{\lambda}{2} \lVert \hat\beta_\lambda \rVert_1 \le \frac{3\lambda}{2} \lVert \beta^* \rVert_1$ olur. 2 ile çarpın.
:::

::: lean thm:rgl-slow-rate
:::

Teorem $X$ üzerinde hiçbir koşul gerektirmez. $\lambda$ ne kadar büyük olmalıdır? $X$ sabit ve her $j$ için $\lVert x_j \rVert^2 \le n$ olsun, $\varepsilon \sim N(0, \sigma^2 I)$ olsun. O zaman $x_j^{\mathsf T} \varepsilon / n$ normaldir, beklenen değeri 0, varyansı en çok $\sigma^2/n$'dir. Normal dağılımın moment üreten fonksiyonuyla (@prop:mgf-normal) Chernoff sınırı (@thm:chernoff-bound), $P(\lvert x_j^{\mathsf T} \varepsilon / n \rvert \ge s) \le 2 e^{-ns^2/(2\sigma^2)}$ verir. $p$ sütun üzerinden birleşim sınırı da şunu verir:
$$ P\Big( \frac{1}{n} \lVert X^{\mathsf T} \varepsilon \rVert_\infty \ge s \Big) \le 2p \, e^{-ns^2/(2\sigma^2)} . $$
$s = \sigma \sqrt{2 \ln(2p/\delta)/n}$ için sağ taraf $\delta$'dır. Demek ki $\lambda = 2s$, @thm:rgl-slow-rate teoreminin koşulunu en az $1 - \delta$ olasılıkla sağlar. O zaman uyumun hatası en çok $3\lambda \lVert \beta^* \rVert_1$'dir, yani $\sigma \lVert \beta^* \rVert_1 \sqrt{\ln p / n}$ mertebesindedir. $p$, $n$'den çok daha büyük olsa bile, $\lVert \beta^* \rVert_1 \sqrt{\ln p / n}$ 0'a yakınsadığında hata da 0'a yakınsar.

## Hızlı yakınsama hızı

Yavaş yakınsama hızı $\lVert \beta^* \rVert_1$ ile büyür ve $n^{-1/2}$ gibi azalır. $X$ üzerindeki bir koşul daha iyi bir hız verir.

::: definition def:rgl-restricted-eigenvalue (Kısıtlı özdeğer koşulu)
$S \subseteq \{1, \dots, p\}$ ve $\kappa > 0$ olsun. Şu koşul sağlandığında $X$ matrisi $S$ üzerinde $\kappa$ sabitiyle **kısıtlı özdeğer koşulu**nu (restricted eigenvalue condition) sağlar denir:
$$ \frac{1}{n} \lVert X\Delta \rVert^2 \ge \kappa \lVert \Delta \rVert^2 \quad \text{şu koşulu sağlayan her } \Delta \text{ için: } \sum_{j \notin S} \lvert \Delta_j \rvert \le 3 \sum_{j \in S} \lvert \Delta_j \rvert . $$
:::

::: lean def:rgl-restricted-eigenvalue
:::

$X^{\mathsf T} X / n$ pozitif tanımlıysa en küçük özdeğeri böyle bir $\kappa$'dır. $p > n$ olduğunda $X$'in bir sıfır uzayı vardır ve koşul yalnızca, sıfır uzayının $S$ koordinatlarının çevresindeki bir koniden kaçınmasını ister.

::: proposition prop:rgl-fast-rate (Hızlı yakınsama hızı)
$X$, $\beta^*$'ın $k$ büyüklüğündeki $S$ desteği üzerinde $\kappa$ sabitiyle kısıtlı özdeğer koşulunu sağlasın. $\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$ ise
$$ \frac{1}{n} \lVert X(\hat\beta_\lambda - \beta^*) \rVert^2 \le \frac{9 k \lambda^2}{\kappa} , \qquad \lVert \hat\beta_\lambda - \beta^* \rVert \le \frac{3 \sqrt{k} \, \lambda}{\kappa} . $$
:::

::: lean prop:rgl-fast-rate
:::

P. Bickel, Y. Ritov ve A. Tsybakov bu biçimde sınırlar ispatladı [@bickel2009]. $\lambda$, $\sigma \sqrt{\ln p / n}$ mertebesindeyken uyum hatası $\sigma^2 k \ln p / n$ mertebesindedir. $\ln p$ çarpanı farkıyla bu, sanki $S$'yi biliyormuşuz gibi, $S$'nin $k$ sütunu üzerindeki en küçük karelerin hatasıdır. @exr:rgl-fast-rate önermeyi @eq:rgl-basic eşitsizliğinden ispatlar.

## Desteği bulmak

Küçük bir hata, sıfırdan farklı elemanların doğru bulunduğu anlamına gelmez. Bunun için $S$'nin dışındaki sütunların $S$'nin içindeki sütunlarla iyi açıklanmaması gerekir.

::: definition def:rgl-irrepresentable (Temsil edilemezlik koşulu)
$X_S$'nin sütunları bağımsız olsun ve $\gamma \in (0, 1]$ olsun. Şu eşitsizlik geçerli olduğunda $X$ matrisi $S$ üzerinde $\gamma$ sabitiyle **temsil edilemezlik koşulu**nu (irrepresentable condition) sağlar denir:
$$ \max_{j \notin S} \big\lVert (X_S^{\mathsf T} X_S)^{-1} X_S^{\mathsf T} x_j \big\rVert_1 \le 1 - \gamma . $$
:::

::: lean def:rgl-irrepresentable
:::

$(X_S^{\mathsf T} X_S)^{-1} X_S^{\mathsf T} x_j$ vektörü, $j$ sütununun $S$'nin sütunları üzerindeki en küçük kareler katsayılarını tutar. Koşul, bu vektörlerin her birinin 1-normunun 1'in altında olmasını ister.

::: theorem thm:rgl-support (Desteğin bulunması) {lean="none: Mathlib has sub-Gaussian tails, but not the lasso, its optimality conditions or the primal-dual witness argument of the proof"}
$\varepsilon \sim N(0, \sigma^2 I)$ olmak üzere $y = X\beta^* + \varepsilon$ olsun ve her $j$ için $\lVert x_j \rVert^2 \le n$ olsun. $X_S^{\mathsf T} X_S / n$'nin en küçük özdeğeri en az $c > 0$ olsun ve $X$, $S$ üzerinde $\gamma$ sabitiyle temsil edilemezlik koşulunu sağlasın. $\lambda \ge (8\sigma/\gamma) \sqrt{\ln p / n}$ olsun. Öyle $c_1, c_2 > 0$ sabitleri vardır ki en az $1 - c_1 e^{-c_2 n \lambda^2}$ olasılıkla lassonun tek bir minimum noktası vardır, bu noktanın desteği $S$'nin içindedir ve
$$ \max_{j \in S} \lvert \hat\beta_{\lambda, j} - \beta^*_j \rvert \le \lambda \Big( \frac{4\sigma}{\sqrt{c}} + \big\lVert (X_S^{\mathsf T} X_S / n)^{-1} \big\rVert_\infty \Big) . $$
$j \in S$ olan her $\lvert \beta^*_j \rvert$ bu sınırdan büyükse $\hat\beta_\lambda$'nın desteği, $\beta^*$'ın işaretleriyle, $S$'dir.
:::

P. Zhao ve B. Yu, lassonun desteği bulması için temsil edilemezlik koşulunun neredeyse gerekli olduğunu gösterdi [@zhao2006]. M. Wainwright yukarıdaki biçimi verdi ve elemanları bağımsız standart normal olan bir $X$ matrisi için lassonun, $n$ yaklaşık $2k \ln(p - k)$'yi aştığında desteği bulduğunu, bunun altında ise bulamadığını gösterdi [@wainwright2009]. Burada bir matrisin $\lVert \cdot \rVert_\infty$ normu, mutlak değerlerin satır toplamlarının en büyüğüdür.

## Bir simülasyon

@fig:rgl-recovery içindeki resim bu sonuçları şaraplar üzerinde değil, simüle veriler üzerinde test eder. $p = 200$, $\sigma = 0.5$ alın; $k = 5$ ve $k = 10$ için $\beta^*$, ilk $k$ koordinatta $(1, -1, 1, -1, \dots)$, öteki koordinatlarda 0 olsun. Her $n = 20, 40, \dots, 300$ için 100 deneme çalıştırırız. $t = 0, \dots, 99$ olmak üzere $n$ satırlı $t$ denemesi, `examples/C5/cluster` içindeki SplitMix64 üretecini $1000n + t$ tohumuyla kullanır. Üreteç önce $X$'i, elemanları bağımsız standart normal olmak üzere, satır satır, sonra gürültüyü çeker. Her normal sayı, @ex:sim-polar-method içindeki kutupsal yöntemle elde edilir; bu yöntemde her çiftin birinci sayısı tutulur. Lasso $\lambda = 2\sigma\sqrt{2 \ln p / n}$ ağırlığını ve 0'dan başlayıp $10^{-10}$ toleransına kadar çalışan koordinat inişini kullanır. Sıfırdan farklı katsayılar tam olarak ilk $k$ katsayı olduğunda bir deneme başarılıdır.

::: figure fig:rgl-recovery {fig=c5-rgl-recovery width=0.85}
$p = 200$ sütunlu simüle veriler: $k = 5$ (sürekli çizgi) ve $k = 10$ (kesikli çizgi) gerçek katsayı için, 100 denemeden lassonun tam olarak gerçek desteği bulduklarının payı, $n$ satır sayısına karşı. Eksendeki çentikler $2k \ln(p - k)$ değerlerini, yani 53 ve 105'i gösterir.
:::

$k = 5$ için pay $n = 20$'de 0, $n = 60$'ta 0.48, $n = 100$'de 0.94'tür ve $n = 160$'tan itibaren 1'dir. $k = 10$ için $n = 60$'a kadar 0, $n = 100$'de 0.42, $n = 200$'de 0.99'dur. Her eğri 1/2 düzeyini Wainwright'ın eşiğinin yakınında geçer. $n < 200$ iken en küçük kareler tek bir biçimde tanımlanamaz bile; oysa lasso, iki yüz sütun arasından beş ya da on gerçek sütunu bulur.

Bizim $\lambda$'mız teorinin istediğinden küçüktür; bu yüzden $\lambda \ge 2\lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$ olayı denemelerin $\%78$'inde gerçekleşti. Gerçekleştiği her denemede uyumun hatası, @thm:rgl-slow-rate teoreminin $3\lambda k$ sınırının en çok 0.29 katıydı; sınır böyledir, çünkü $\lVert \beta^* \rVert_1 = k$'dir. Yavaş yakınsama hızı güvenli bir sınırdır, keskin bir sınır değildir.

## Elastik ağ ve ötesi

Lassonun iki zayıf noktası vardır. İki sütun neredeyse eşit olduğunda birini tutup ötekini atma eğilimindedir ve hangisini tutacağı verideki küçük değişikliklere bağlıdır. $p > n$ olduğunda, sıfırdan farklı en çok $n$ katsayısı olan bir minimum noktası vardır; dolayısıyla lasso $n$'den çok sütun tutamaz. H. Zou ve T. Hastie karışıma bir ridge cezası kattı [@zou2005].

::: definition def:rgl-elastic-net (Elastik ağ)
$\lambda > 0$ ve $\alpha \in [0, 1]$ olsun. Şu ifadeyi minimize eden yönteme **elastik ağ** (elastic net) denir:
$$ \frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \Big( \alpha \lVert b \rVert_1 + \frac{1 - \alpha}{2} \lVert b \rVert^2 \Big) . $$ {#eq:rgl-elastic-net}
:::

::: lean def:rgl-elastic-net
:::

$\alpha = 1$ için bu lassodur, $\alpha = 0$ için ise $n\lambda$ ağırlıklı ridge regresyonudur. $\alpha < 1$ için amaç fonksiyonu kesin dışbükeydir; bu yüzden minimum noktası tektir ve eşit sütunlar eşit katsayılar alır. @fig:rgl-elastic içindeki resim onun yuvarını gösterir: bu yuvar, 1-normun yuvarının sıfırlar veren köşelerini korur ve kenarları yuvarlak yuvarınkiler gibi dışarı doğru şişer. Koordinat inişinde tek bir değişiklik gerekir; o da @exr:rgl-elastic-update alıştırmasındadır.

::: figure fig:rgl-elastic {fig=c5-rgl-elastic width=0.55}
$(\pm 1, 0)$ ve $(0, \pm 1)$ noktalarından geçen üç yuvar: 1-normun yuvarı (sürekli çizgi), $\alpha = \frac12$ ile elastik ağın yuvarı (kesikli çizgi) ve yuvarlak yuvar (noktalı çizgi). Elastik ağın yuvarı köşegeni $(0.581, 0.581)$ noktasında keser.
:::

Sütunlar, nitel bir değişkenin gösterge sütunları gibi, gruplar hâlinde gelebilir. O zaman grup lasso, grupların normlarının toplamına ceza uygular ve her grubu bütün olarak tutar ya da atar. Bu bölüm, lassonun seçtiği katsayılar için güven aralıklarını ve yumuşak eşiklemenin yanlılığını azaltan dışbükey olmayan cezaları dışarıda bırakır. J. Friedman, T. Hastie ve R. Tibshirani'nin aynı koordinat inişiyle uydurduğu, lojistik modeller ve öteki genelleştirilmiş doğrusal modeller için lassoyu da dışarıda bırakır [@friedman2010].

::: check chk:rgl-recovery
1. @thm:rgl-slow-rate teoreminde $\beta^* = 0$ olduğunda sınır neye dönüşür ve lasso o zaman ne yapar?
2. $S$'nin dışındaki sütunlar $S$'nin içindekilere ortogonal olduğunda temsil edilemezlik koşulunun $\gamma = 1$ ile sağlandığını kontrol edin.
3. $p = 200$ ve $k = 10$ için Wainwright'ın eşiği kaç satır ister?
:::
