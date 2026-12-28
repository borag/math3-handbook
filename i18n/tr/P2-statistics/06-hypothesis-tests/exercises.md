---
title: Alıştırmalar
source: content/P2-statistics/06-hypothesis-tests/exercises.md
source_hash: "a6702180"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hyt-t-data {level=1}
@ex:cint-batteries örneğindeki B markasının on pilinin ortalaması 17.58 saat ve $s^2 = 1.753$'tür. $\mu = 18$ hipotezinin iki yönlü t testini 0.05 düzeyinde yapın; $t_{9, 0.025} = 2.262$ alın ve p-değerini $t(9)$ tablosundan bir aralık olarak verin. Test ortalamanın 18 olduğunu gösteriyor mu?
:::

::: exercise exr:hyt-binomial-p {level=1}
Bir anket, 20 öğrencinin 8'inin okula yürüyerek gittiğini buluyor. $p$ yürüyenlerin oranı olmak üzere $H_0 : p = \frac12$ hipotezini $H_1 : p < \frac12$ karşısında test edin. Kesin p-değerini ve iki yönlü p-değerini verin.
:::

::: exercise exr:hyt-size-region {level=1}
Bir madenî para beş kez atılıyor ve $X$ tura sayısıdır. $H_0 : p = \frac12$ hipotezini $H_1 : p > \frac12$ karşısında test edin.

1. $X = 5$ olduğunda reddeden testin büyüklüğünü ve $X \ge 4$ olduğunda reddeden testin büyüklüğünü verin.
2. Her iki testin $p = 0.8$ için gücünü verin.
3. Bu biçimdeki rastgeleleştirilmemiş bir test hangi büyüklüklere sahip olabilir?
:::

::: exercise exr:hyt-exponential-np {level=2}
$X_1, \ldots, X_5$, hızı $\lambda$ olan bağımsız üstel bekleme süreleri olsun.

1. @thm:hyt-neyman-pearson ile $\lambda = 1$ hipotezinin $\lambda = 2$ karşısındaki büyüklüğü 0.05 olan en iyi testini bulun. $2 \lambda \sum_i X_i$ değerinin $\chi^2(10)$ dağılımına sahip olduğunu ve $\chi^2_{10, 0.95} = 3.940$ olduğunu kullanın.
2. Testin gücünü hesaplayın.
3. Aynı testin neden $\lambda \le 1$ hipotezinin $\lambda > 1$ karşısındaki düzgün en güçlü testi olduğunu açıklayın.
:::

::: exercise exr:hyt-z-power {level=2}
@prop:hyt-power-normal önermesindeki tek yönlü z testi için, 0.05 düzeyinde:

1. $d = 0.3$ etkisinde 0.8 gücünü veren örneklem büyüklüğünü bulun; $z_{0.2} = 0.842$ alın.
2. Aynı güç ve aynı etki için iki yönlü testin örneklem büyüklüğünü bulun; küçük uzak kuyruğu yok sayın.
3. Sabit bir $n$ için $\beta$'nın $d$'ye göre bir dağılım fonksiyonu olduğunu gösterin ve ortancasını bulun.
:::

::: exercise exr:hyt-die {level=2}
Bir zar 60 kez atılıyor ve 1'den 6'ya kadar yüzler için sayımlar 5, 8, 9, 8, 10 ve 20 çıkıyor. Zarın hilesiz olup olmadığını Pearson testiyle 0.05 düzeyinde test edin; $\chi^2_{5, 0.05} = 11.070$ alın. Hangi yüz $X^2$'ye en çok katkıyı yapıyor?
:::

::: exercise exr:hyt-two-by-two {level=2}
2'ye 2'lik bir tabloda birinci satırda $a$, $b$, ikinci satırda $c$, $d$ sayımları var ve $n = a + b + c + d$ olsun.

1. Şunu gösterin:
$$ X^2 = \frac{n\,(ad - bc)^2}{(a + b)(c + d)(a + c)(b + d)} . $$
2. Yeni bir tedavi gören 50 hastanın 30'u, eski tedaviyi gören 50 hastanın 15'i iyileşiyor. Bağımsızlığı 0.01 düzeyinde test edin; $\chi^2_{1, 0.01} = 6.635$ alın.
:::

::: exercise exr:hyt-sleep-paired {level=2}
@ex:hyt-sleep-t örneğindeki uyku farklarını kullanın.

1. $\mu$ saat cinsinden ortalama kazanç olmak üzere $H_0 : \mu \le 1$ hipotezini $H_1 : \mu > 1$ karşısında test edin; $t_{9, 0.05} = 1.833$ alın.
2. Eşleştirmeyi unutun ve ortalamaları 0.75 ile 2.33, varyansları 3.201 ile 4.009 olan iki sütuna Welch testini uygulayın. P-değerini eşleştirilmiş testinkiyle karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:hyt-t-power-compute {level=2 compute=true}
`examples/P2/hypothesis` paketini kullanın.

1. `TPower` ile, büyüklüğü 0.05 olan iki yönlü t testinin $d = 0.5$ için 0.8 gücüne sahip olduğu en küçük $n$ değerini bulun. Sonucu iki yönlü test için @sec:hyt-logic kısmındaki z formülüyle karşılaştırın.
2. $n$ değerinizi `TPowerSim` ve 20 000 çalıştırmayla kontrol edin. İki sayı birbirinden ne kadar uzak ve ne kadar uzak olmalı?
3. $d = 0.2$ ve $d = 0.8$ için tekrarlayın ve $n$'yi $d$'ye göre logaritmik ölçekte çizin.
:::

::: exercise exr:hyt-prove-np {level=3}
1. $\phi^*$, $f_0$'ın $f_1$ karşısında büyüklüğü $\alpha \in (0, 1)$ olan bir en iyi testi olsun. Gücünün en az $\alpha$ olduğunu ispatlayın. İpucu: onu $\phi \equiv \alpha$ testiyle karşılaştırın.
2. Gücün $\alpha$'ya eşit olması için hemen her yerde $f_0 = f_1$ olması gerektiğini ispatlayın.
3. Lemmayı kesikli dağılımlar için doğrudan ispatlayın; $E_1 \phi^* - E_1 \phi$ değerini örnek uzayın noktaları üzerinde bir toplam olarak yazın.
:::

::: exercise exr:hyt-prove-p-uniform {level=3}
1. $T$ sürekli bir dağılım fonksiyonuna sahip olsun ve $p = P_0(T \ge t)$ basit bir sıfır hipotezinin p-değeri olsun. @thm:hyt-p-uniform teoreminin ikinci iddiasını @thm:quantile-transform üzerinden yeniden ispatlayın.
2. $p_1, \ldots, p_k$, sürekli istatistikli doğru basit sıfır hipotezlerinin bağımsız p-değerleri olsun. $-2 \sum_i \ln p_i$ değerinin $\chi^2(2k)$ dağılımına sahip olduğunu ispatlayın.
3. Madde 2'yi kullanarak üç bağımsız çalışmanın 0.08, 0.11 ve 0.06 p-değerlerini 0.05 düzeyinde tek bir testte birleştirin; $\chi^2_{6, 0.05} = 12.592$ alın.
:::

::: exercise exr:hyt-t-lrt {level=3}
Büyüklükleri $m$ ve $n$ olan, ortalamaları bilinmeyen ve ortak varyansı bilinmeyen iki bağımsız normal örneklem için, $H_0 : \mu_1 = \mu_2$ hipotezinin olabilirlik oranı istatistiğinin şunu sağladığını ispatlayın:
$$ \Lambda^{2/(m+n)} = \Bigl(1 + \frac{T^2}{m + n - 2}\Bigr)^{-1} , $$
burada $T$, iki örneklem t testinin istatistiğidir.
:::

::: exercise exr:hyt-prove-holm {level=3}
Sıralanmış $p_{(1)} \le \cdots \le p_{(m)}$ p-değerleri için düzeltilmiş p-değerlerini şöyle tanımlayın:
$$ \tilde p_{(j)} = \max_{i \le j} \min\bigl(1, (m - i + 1)\, p_{(i)}\bigr) . $$

1. $\alpha$ düzeyindeki Holm yönteminin $H_{(j)}$ hipotezini ancak ve ancak $\tilde p_{(j)} \le \alpha$ ise reddettiğini ispatlayın.
2. @ex:hyt-ten-p-values örneğindeki düzeltilmiş p-değerlerini hesaplayın ve üç reddi kontrol edin.
3. @prop:hyt-holm önermesini bu biçimde yeniden ispatlayın: en az bir doğru sıfır hipotezi için $\tilde p_{(j)} \le \alpha$ olmasının $\min_{i \in I_0} p_i \le \frac{\alpha}{m_0}$ olmasını gerektirdiğini gösterin.
:::

::: exercise exr:hyt-uniform-ump {level=3}
$X_1, \ldots, X_n$, $(0, \theta)$ üzerinde düzgün dağılımdan bir örneklem olsun ve $H_0 : \theta \le 1$ hipotezini $H_1 : \theta > 1$ karşısında test edin.

1. $\max_i X_i > (1 - \alpha)^{1/n}$ olduğunda reddeden testin büyüklüğünün $\alpha$ olduğunu gösterin ve güç fonksiyonunu bulun.
2. Bunun $\alpha$ düzeyinde bir düzgün en güçlü test olduğunu @thm:hyt-karlin-rubin kullanmadan ispatlayın. İpucu: $\theta_1 > 1$ için, $\alpha$ düzeyindeki herhangi bir testin gücünü $\{\max_i x_i \le 1\}$ ve $\{\max_i x_i > 1\}$ kümelerinde sınırlayın.
3. $n = 10$ ve $\alpha = 0.05$ için $\theta = 1.2$ noktasındaki gücü bulun.
:::

::: exercise exr:hyt-neyman-pearson-1933 {level=4 source=neyman1933}
Neyman ve Pearson'ın 1933 tarihli makalesinin ilk kısımlarını okuyun. İki hata türünü ve kritik bölge seçme yöntemlerini bulun ve ana sonuçlarını @thm:hyt-neyman-pearson teoremindeki gösterimle ifade edin. Rastgeleleştirilmiş bir test onların akıl yürütmesine nasıl uyar?
:::

::: exercise exr:hyt-pearson-1900 {level=4 source=pearson1900}
Pearson'ın 1900 tarihli makalesi ölçütünü verilere uygular. Örneklerinden birini seçin ve $X^2$ hesabını yeniden yapın. Serbestlik derecesini nasıl saydı ve @prop:hyt-pearson-df onun hükmünü değiştirir mi? Onun “P değeri”ni @def:hyt-p-value tanımındaki p-değeriyle karşılaştırın.
:::

::: exercise exr:hyt-holm-1979 {level=4 source=holm1979}
Holm'un 1979 tarihli makalesindeki düzey ispatını izleyin ve @prop:hyt-holm önermesinin ispatıyla karşılaştırın. Sonra her hipoteze $\sum_i w_i = 1$ olacak biçimde bir $w_i > 0$ ağırlığı verin, hipotezleri $\frac{p_i}{w_i}$ değerine göre sıralayın, kalan hipotezler için eşikleri $\alpha w_{(j)} / \sum_{i \ge j} w_{(i)}$ ile değiştirin ve yeni yöntemin aile bazında hata oranını denetlediğini ispatlayın.
:::

## Konuşalım

- Bir ilaç denemesi ana sonucu için $p = 0.049$, bir başkası $p = 0.051$ bildiriyor. Bir gazete birinci ilacı başarılı, ikinciyi başarısız ilan ediyor. Okuyucuya ne söylerdiniz?
- Bir laboratuvar bir hipotezi test ediyor, reddetmiyor, yirmi değer daha topluyor, yeniden test ediyor ve reddettiğinde duruyor. Bu neden yanlış ret olasılığını düzeyin üzerine çıkarır?
- Kestirimi 0.03 olan ve $\mu = 0$ hipotezini reddeden büyük bir çalışma, kestirimi 0.5 olan ve aynı p-değerine sahip küçük bir çalışmayla aynı biçimde mi bildirilmelidir?
