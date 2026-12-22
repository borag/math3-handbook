---
title: Yerine koyma ilkesi
source: content/P2-statistics/09-bootstrap/01-boot-plug-in.md
source_hash: "b7a7af4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dağılımın çoğu parametresi dağılım fonksiyonundan hesaplanır. $F$'nin beklenen değeri $F$'ye göre alınan bir integraldir, ortanca $F$'nin kantil fonksiyonunun bir değeridir ve varyans yine bir integraldir. $F$ yerine ampirik dağılım fonksiyonu $F_n$'yi koyarsak parametrenin bir kestirimini elde ederiz. Bu kısım fikri kesinleştirir ve bu fikrin bilinen kestirimleri verdiğini gösterir.

## Fonksiyonel olarak parametreler

$\mathcal{F}$, $\mathbb{R}$ üzerinde tanımlı ve her ampirik dağılım fonksiyonunu içeren bir dağılım fonksiyonları kümesi olsun. Bu bölümde $F_n$, verinin [[empirical-distribution-function|ampirik dağılım fonksiyonudur]] (@def:desc-ecdf). Bu, her veri değerine $\frac1n$ kütle koyan, $k$ kez görünen bir değere ise $\frac{k}{n}$ kütle koyan dağılımın dağılım fonksiyonudur.

::: definition def:boot-functional (İstatistiksel fonksiyonel)
$T : \mathcal{F} \to \mathbb{R}$ biçimindeki bir dönüşüme **istatistiksel fonksiyonel** (statistical functional) denir. Veri, $F \in \mathcal{F}$ dağılımından bir [[iid-sample|b.a.d. örneklem]] olduğunda, $\theta = T(F)$ sayısı $T$'nin betimlediği parametredir.
:::

::: lean def:boot-functional
:::

::: example ex:boot-functionals (Dört fonksiyonel)
1. Beklenen değer: $T(F) = \int x \, dF(x)$, $\int |x| \, dF(x) < \infty$ olan dağılımlarda. $f$ yoğunluklu bir dağılım için bu $\int x f(x) \, dx$ olur. $a_1, \dots, a_k$ noktaları üzerinde $p_1, \dots, p_k$ kütleleri olan bir dağılım için ise $\sum_j a_j p_j$ olur.
2. Varyans: $T(F) = \int (x - \mu_F)^2 \, dF(x)$. Burada $\mu_F$, $F$'nin beklenen değeridir.
3. Ortanca: $T(F) = F^{-1}(\frac12)$, yani [[quantile-function|kantil fonksiyonunun]] $\frac12$'deki değeri (@def:quantile-function).
4. Korelasyon: sonlu varyanslı, $\mathbb{R}^2$ üzerindeki bir $F$ dağılımı için $T(F)$, iki koordinatın [[correlation|korelasyonudur]].
:::

$F$'nin bir fonksiyonu olmayan bir parametre b.a.d. verilerden kestirilemez, çünkü veri başka bir bilgi taşımaz. Bu yüzden tanım, b.a.d. bir modelin her parametresini kapsar.

## Yerine koyma kestirimi

::: definition def:boot-plug-in (Yerine koyma kestirimi)
$\theta = T(F)$ parametresini, aynı fonksiyonelin ampirik dağılım fonksiyonuna uygulanmasıyla bulunan $\hat\theta = T(F_n)$ ile kestirmeye **yerine koyma ilkesi** (plug-in principle) denir. $T(F_n)$ sayısı, $\theta$'nın yerine koyma kestirimidir.
:::

::: lean def:boot-plug-in
:::

Beklenen değer için $T(F_n) = \sum_i x_i \cdot \frac1n = \bar x$ olur. Varyans için $F_n$'nin beklenen değeri $\bar x$ olduğundan şu bulunur:
$$ T(F_n) = \frac1n \sum_{i=1}^n (x_i - \bar x)^2 = \hat\sigma_n^2 , $$
Bu, @def:desc-sample-variance içindeki $n$ bölenli varyanstır. Ortanca için $F_n^{-1}(\frac12)$, $\frac12$ mertebeli [[sample-quantile|örneklem kantilidir]]. Bu kantil, $n = 2m$ ya da $n = 2m - 1$ olduğunda $x_{(m)}$'dir (@prop:desc-ecdf-quantile). Korelasyon için çiftlerin ampirik dağılımı, örneklem korelasyonu $r$'yi verir.

::: example ex:boot-sleep-plug-in (Uyku verisi)
Uyku verisi için yerine koyma ortalaması $\bar x = 1.58$ ve yerine koyma varyansı $\hat\sigma^2 = 1.3616$'dır. Örneklem varyansı $s^2 = \frac{10}{9} \cdot 1.3616 = 1.5129$ olur, dolayısıyla $s = 1.230$'dur. Yerine koyma ortancası $x_{(5)} = 1.3$'tür ve burada olağan ortanca $\frac12(x_{(5)} + x_{(6)})$ de 1.3'tür, çünkü $x_{(5)} = x_{(6)} = 1.3$.
:::

Çift sayıda gözlemi olan bir örneklemin olağan ortancası, yani iki orta değerin ortalaması, tam olarak bir yerine koyma kestirimi değildir. Bootstrap yerine koyma biçimine ihtiyaç duymaz: herhangi bir $\hat\theta = s(x_1, \dots, x_n)$ istatistiğiyle çalışır. Yerine koyma biçimi, yöntemin neden işe yaradığını görmeye yardım eder.

## Yerine koyma kestiriminin yanlılığı

Bir yerine koyma kestirimi çoğu zaman yanlıdır. En basit örnek varyanstır.

::: proposition prop:boot-plug-in-variance (Yerine koyma varyansı)
$X_1, \dots, X_n$, varyansı $\sigma^2$ olan b.a.d. değişkenler olsun ve $\hat\sigma_n^2 = T(F_n)$ yerine koyma varyansı olsun. O zaman
$$ E\, \hat\sigma_n^2 = \frac{n-1}{n} \sigma^2 , \qquad b(\sigma^2) = -\frac{\sigma^2}{n} . $$
$\bar X_n$'nin $\frac{\sigma^2}{n}$ varyansının yerine koyma kestirimi $\frac{\hat\sigma_n^2}{n}$'dir.
:::

::: proof
@def:desc-sample-variance gereğince $\hat\sigma_n^2 = \frac{n-1}{n} S_n^2$ ve $E\, S_n^2 = \sigma^2$ (Bölüm 3). Dolayısıyla $E\, \hat\sigma_n^2 = \frac{n-1}{n} \sigma^2$ olur ve @def:pest-bias içindeki yanlılık $\frac{n-1}{n}\sigma^2 - \sigma^2 = -\frac{\sigma^2}{n}$'dir. $\bar X_n$'nin varyansı $F \mapsto \frac1n \operatorname{Var}_F(X)$ fonksiyonelidir ve bunun yerine koyma değeri $\frac1n \hat\sigma_n^2$'dir.
:::

::: lean prop:boot-plug-in-variance
:::

Yanlılık $\frac1n$ mertebesindedir, $\hat\sigma_n^2$'nin standart hatası ise $\frac{1}{\sqrt n}$ mertebesindedir. Bu yüzden büyük $n$ için yanlılık, rastgele hataya göre küçüktür. Bu örüntü pürüzsüz fonksiyoneller için yaygındır ve Kısım 7 yanlılığı gidermek için bunu kullanır.

## Yerine koyma ilkesi neden işe yarar

Glivenko-Cantelli teoremi (@thm:desc-glivenko-cantelli) şunu söyler:
$$ \sup_x |F_n(x) - F(x)| \to 0 \quad \text{hemen hemen kesin olarak.} $$
Dolayısıyla $T$, $F$'de $\sup_x |G(x) - H(x)|$ uzaklığına göre sürekliyse $T(F_n) \to T(F)$ hemen hemen kesin olarak olur ve yerine koyma kestirimi tutarlıdır (@def:pest-consistent). $F$ sürekliyse ve ortancasının yakınında kesin artansa ortanca böyle bir fonksiyoneldir: o zaman $F_n^{-1}(\frac12) \to F^{-1}(\frac12)$ olur.

::: pitfall pit:boot-plug-in-continuity (Beklenen değer sürekli bir fonksiyonel değildir)
Beklenen değer, sup uzaklığına göre sürekli değildir. Bir dağılımın $\varepsilon$ kütlesini $\frac{1}{\varepsilon^2}$ noktasına taşıyın: dağılım fonksiyonu en çok $\varepsilon$ kadar kayar, ama beklenen değer yaklaşık $\frac1\varepsilon$ kadar kayar. Yerine koyma ortalaması $\bar x$ yine de güçlü büyük sayılar yasası sayesinde tutarlıdır, ama nedeni Glivenko-Cantelli teoremi değildir. Kuyrukta uzakta duran birkaç büyük değer $\bar x$'i çok uzağa taşıyabilir ve $F_n$ bu riski görmez.
:::

Yerine koyma ilkesi bir kestirim verir, ama kestirimin doğruluğunu vermez. Doğruluk, $\hat\theta$'nın [[sampling-distribution|örnekleme dağılımının]] bir özelliğidir (@def:sdist-sampling-distribution) ve bu dağılım da yine $F$'nin bir fonksiyonudur. Sonraki kısım yerine koyma ilkesini ona uygular.

::: check chk:boot-plug-in
1. Uyku verisi için $P(X > 1.5)$'in yerine koyma kestirimini bulun.
2. 1, 2, 6 verisi için yerine koyma varyansını ve örneklem varyansını bulun.
3. $E X^2$'nin yerine koyma kestirimi yansız mıdır? $(E X)^2$'nin yerine koyma kestirimi yansız mıdır?
:::
