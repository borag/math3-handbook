---
title: Ampirik dağılım fonksiyonu
source: content/P2-statistics/01-descriptive-statistics/04-desc-ecdf.md
source_hash: "cb639586"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son iki kısmın her özeti verinin bir parçasını tutar. Bir fonksiyon ise sıra dışında verinin tamamını tutar: her $x$ için örneklemin $x$'te ya da altında kalan payı. P1 Bölüm 3 bu fonksiyonu 20 simüle bekleme süresi için çizmişti. Burada $F$'nin ana kestirimi oluyor.

## Tanım

::: definition def:desc-ecdf (Ampirik dağılım fonksiyonu)
$X_1, \ldots, X_n$ bir örneklem olsun. Şu fonksiyona bu örneklemin **ampirik dağılım fonksiyonu** (empirical distribution function) denir:
$$ F_n(x) = \frac1n \sum_{i=1}^n \mathbf{1}\{X_i \le x\} , \qquad x \in \mathbb{R} . $$
:::

::: lean def:desc-ecdf
:::

Her $\omega$ sonucu için $x \mapsto F_n(x)$ bir basamak fonksiyonudur. $X_{(1)}$'in solunda 0'dır, $X_{(n)}$'den itibaren 1'dir ve örneklemde $m$ kez görülen bir değerde $\frac{m}{n}$ kadar sıçrar. Azalmaz, sağdan süreklidir ve limitleri 0 ve 1'dir. Yani bir [[distribution-function|dağılım fonksiyonudur]]. Veriden rastgele seçilen, $n$ yerin her birinin olasılığı $\frac1n$ olan tek bir değerin dağılım fonksiyonudur. Bu dağılıma örneklemin ampirik dağılımı deriz. @fig:desc-ecdf-steps içindeki resim, uyku verileri için $F_{10}$'u çiziyor.

::: figure fig:desc-ecdf-steps {fig=p2-desc-ecdf-steps width=1}
Uyku verilerinin ampirik dağılım fonksiyonu. Her değerde $\frac{1}{10}$ kadar, iki kez görülen 1.3'te $\frac{2}{10}$ kadar sıçrar. Her basamak solda kapalı, sağda açıktır. Kesikli çizgiler $F_{10}(1) = 0.3$ değerini ve 1.3 olan $0.5$ mertebesinden örneklem kantilini okutur.
:::

::: example ex:desc-ecdf-three-points (Uyku fonksiyonunun üç değeri)
@fig:desc-ecdf-steps içindeki uyku verilerinde üç değer 1'de ya da altındadır: 0.0, 0.8 ve 1.0. Yani $F_{10}(1) = 0.3$. Altı değer 1.3'te ya da altındadır, bu yüzden $F_{10}(1.3) = 0.6$, oysa $F_{10}(1.29) = 0.4$. Dokuz değer 2.4'te ya da altındadır, bu yüzden $F_{10}(3) = 0.9$.
:::

Kısım 2 ve 3'teki özetler, ampirik dağılımın özetleridir. Ampirik dağılımın ortalaması $\int x \, dF_n(x) = \frac1n \sum_i X_i = \overline{X}_n$, varyansı $\hat{\sigma}_n^2$'dir. Kantil fonksiyonu, örneklem kantilidir.

::: proposition prop:desc-ecdf-quantile (Örneklem kantili, ampirik dağılımın bir kantilidir)
$0 < p \le 1$ ve $k = \lceil np \rceil$ için $\inf \{ x : F_n(x) \ge p \} = X_{(k)}$.
:::

::: proof
En çok $x$ olan örneklem değerlerinin sayısı $n F_n(x)$ bir tam sayıdır. Bu yüzden $F_n(x) \ge p$ eşitsizliği ancak ve ancak $n F_n(x) \ge \lceil np \rceil = k$ ise sağlanır, bu da ancak ve ancak $X_{(k)} \le x$ ise sağlanır. Böylece $\{ x : F_n(x) \ge p \}$ kümesi $[X_{(k)}, \infty)$ olur ve en küçük noktası $X_{(k)}$'dir.
:::

::: lean prop:desc-ecdf-quantile
:::

Bu, kestirici kurmak için genel bir kural verir. Ortalama, bir kantil ya da $\mathbb{P}(X > 3)$ gibi bir $T(F)$ sayısı dağılımı betimliyorsa, $T(F_n)$ onu kestirir. Bu kurala yerine koyma denir. Bölüm 9 bu kuralı ikinci kez, bir kestiricinin dağılımına uygular ve sonuca bootstrap der.

## Her seferinde bir nokta

Bir $x$ noktasını sabitleyin. O zaman $n F_n(x)$, her biri $F(x)$ olasılıklı $n$ bağımsız denemedeki başarı sayısıdır. İlk sonuçlar için ihtiyacımız olan tek şey budur.

::: proposition prop:desc-ecdf-moments (Ampirik dağılım fonksiyonunun beklenen değeri ve varyansı)
$X_1, \ldots, X_n$, $F$'den alınmış bir b.a.d. örneklem olsun ve $x$'i sabitleyin. O zaman $n F_n(x)$, $n$ ve $F(x)$ parametreli binom dağılımına sahiptir. Dolayısıyla
$$ \mathbb{E}[F_n(x)] = F(x), \qquad \operatorname{Var}(F_n(x)) = \frac{F(x) \bigl(1 - F(x)\bigr)}{n} \le \frac{1}{4n} . $$
:::

::: proof
$\mathbf{1}\{X_i \le x\}$ göstergeleri, bağımsız değişkenlerin fonksiyonları olarak bağımsızdır ve her biri $F(x)$ olasılığıyla 1 olur. Toplamları, $n$ ve $F(x)$ parametreli binom dağılımına sahiptir; beklenen değeri $nF(x)$, varyansı $nF(x)(1 - F(x))$'tir. Beklenen değeri $n$'ye, varyansı $n^2$'ye bölün. Sınır, her $t$ için $t(1 - t) \le \frac14$ olduğundan geçerlidir.
:::

::: lean prop:desc-ecdf-moments
:::

Demek ki $F_n(x)$ ortalamada doğru değeri verir ve standart sapması en çok $\frac{1}{2\sqrt n}$'dir. 100 değerle $F_n(x)$ tipik olarak $F(x)$'in 0.05 yakınındadır, 10 000 değerle 0.005 yakınında. Hata, $F(x)$'in $\frac12$'ye yakın olduğu yerde en büyük, hem $F$'nin hem $1 - F$'nin küçük olduğu kuyruklarda en küçüktür.

::: theorem thm:desc-ecdf-pointwise (Her noktada yakınsama)
$X_1, X_2, \ldots$, $F$ dağılım fonksiyonlu b.a.d. değişkenler olsun ve $x$'i sabitleyin. O zaman hemen hemen kesin olarak $F_n(x) \to F(x)$ ve hemen hemen kesin olarak $F_n(x^-) \to F(x^-)$ olur; burada $G(x^-)$, $G$'nin $x$'te soldan limitidir.
:::

::: proof
$\mathbf{1}\{X_i \le x\}$ göstergeleri b.a.d. ve sınırlıdır ve beklenen değerleri $F(x)$'tir. Güçlü büyük sayılar yasası (@thm:strong-law) gereğince bunların ortalaması $F_n(x)$ hemen hemen kesin olarak $F(x)$'e yakınsar. Bu, @cor:lln-frequency sonucunun $\{X \le x\}$ olayına uygulanmasıdır. İkinci iddia için, beklenen değeri $\mathbb{P}(X_1 < x) = F(x^-)$ olan $\mathbf{1}\{X_i < x\}$ göstergelerini kullanın. Bunların ortalaması $F_n(x^-)$'dir, yani basamak fonksiyonunun $x$'te soldan limitidir.
:::

::: lean thm:desc-ecdf-pointwise
:::

@fig:desc-ecdf-converge içindeki resim, teoremin 10, 100 ve 1000 büyüklüğündeki normal örneklemlerde işleyişini gösteriyor. Basamak fonksiyonu, yalnızca bir noktada değil, her noktada $\Phi$ eğrisine yaklaşıyor. Teorem, yazıldığı biçimiyle resimden daha zayıftır. Her $x$ için olasılığı 1 olan bir olay verir ve noktalar sayılamayacak kadar çoktur. Sayılabilir bir nokta ailesi sorun çıkarmaz: olasılığı 1 olan sayılabilir çoklukta olayın kesişiminin olasılığı 1'dir. Yani hemen hemen kesin olarak, bütün rasyonel $q$ için aynı anda $F_n(q) \to F(q)$ olur. Sayılabilir bir kümeden bütün doğruya, düzgün bir uzaklıkla geçmek Kısım 5'in konusudur.

::: figure fig:desc-ecdf-converge {fig=p2-desc-ecdf-converge width=1}
10, 100 ve 1000 büyüklüğündeki simüle standart normal örneklemlerin ampirik dağılım fonksiyonları; $\Phi$ eğrisi kesikli çizgiyle gösterilmiştir. Kısa koyu bir doğru parçası, basamaklarla eğri arasındaki en büyük dikey uzaklığı $D_n$'yi işaretler. Bu uzaklık yaklaşık 0.15, 0.06 ve 0.03'tür.
:::

::: pitfall pit:desc-ecdf-not-density (Basamaklar bir yoğunluk değildir)
$F_n$'nin sıçramaları verilerin olduğu yerdedir, bu yüzden $F$'nin bir yoğunluğu olsa bile $F_n$'nin yoğunluğu yoktur. Türevi, veri değerlerinin arasında 0'dır. Bir yoğunluğu kestirmek için düzleştirmemiz gerekir; Kısım 6 bunun nasıl yapıldığını gösteriyor. $F_n$ fonksiyonu ise hiç düzleştirme yapılmadan $F$'yi iyi kestirir.
:::

::: check chk:desc-ecdf
1. 3, 1, 4, 1, 5 verisi için $F_5(0)$, $F_5(1)$, $F_5(3.5)$ ve $F_5(5)$ değerlerini bulun.
2. 400 değerlik bir örneklem, $F(2) = 0.3$ olan bir dağılımdan geliyor. $F_{400}(2)$'nin beklenen değerini ve standart sapmasını bulun.
3. $\frac1n \sum_i \mathbf{1}\{X_i > x\} = 1 - F_n(x)$ ifadesinin neden hemen hemen kesin olarak $1 - F(x)$'e yakınsadığını açıklayın.
:::
