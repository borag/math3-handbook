---
title: Olabilirlik oranı testleri
source: content/P2-statistics/06-hypothesis-tests/06-hyt-likelihood-ratio.md
source_hash: "c8fe691a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Neyman-Pearson lemması, iki olabilirlik fonksiyonunun oranı büyük olduğunda reddeder. İki hipotez de bileşik olduğunda her olabilirlik fonksiyonu bir sayı değil, $\theta$'nın bir fonksiyonudur. Doğal adım, $H_0$ altındaki en iyi uyumu $\Theta$'nın tamamı üzerindeki en iyi uyumla karşılaştırmaktır.

::: definition def:hyt-lrt (Olabilirlik oranı testi)
$L_n$, verinin [[likelihood-function|olabilirlik fonksiyonu]] olsun (@def:mle-likelihood). $H_0 : \theta \in \Theta_0$ için olabilirlik oranı istatistiği şudur:
$$ \Lambda_n = \frac{\sup_{\theta \in \Theta_0} L_n(\theta)}{\sup_{\theta \in \Theta} L_n(\theta)} . $$
$\Lambda_n$ küçük olduğunda, yani $-2 \ln \Lambda_n$ bir kritik değerden büyük olduğunda $H_0$'ı reddeden teste **olabilirlik oranı testi** (likelihood ratio test) denir.
:::

::: lean def:hyt-lrt
:::

Her zaman $0 \le \Lambda_n \le 1$ olur, çünkü daha büyük küme üzerindeki supremum en az o kadar büyüktür. $\hat\theta_n$, $L_n$'yi $\Theta$ üzerinde ve $\hat\theta_{0}$ onu $\Theta_0$ üzerinde maksimum yapıyorsa şu olur:
$$ -2 \ln \Lambda_n = 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\hat\theta_0)\bigr) , $$
Bu, sıfır hipotezinin zorladığı [[log-likelihood|log-olabilirlik]] düşüşünün iki katıdır. Basit bir sıfır hipotezi ve basit bir alternatif için bu test, Neyman-Pearson lemmasının testidir. Genel olarak her zaman en iyi test değildir, ama olabilirlik fonksiyonu olan her modelde tanımlıdır ve büyük örneklemlerde düzeyi bilinir.

## t testi bir olabilirlik oranı testidir

::: proposition prop:hyt-t-test-lrt (Olabilirlik oranı testi olarak t testi)
$X_1, \ldots, X_n$, $\mathcal N(\mu, \sigma^2)$ dağılımına sahip bağımsız değişkenler olsun, iki parametre de bilinmesin ve $H_0 : \mu = \mu_0$ olsun. O zaman şu olur:
$$ \Lambda_n^{2/n} = \Bigl(1 + \frac{T^2}{n - 1}\Bigr)^{-1} , $$
Burada $T$, t testinin istatistiğidir. Yani olabilirlik oranı testi, iki yönlü t testidir.
:::

::: proof
Sabit bir $\mu$ için $-\frac n2 \ln(2\pi\sigma^2) - \frac{1}{2\sigma^2} \sum_i (x_i - \mu)^2$ log-olabilirliği $\sigma^2 = \frac1n \sum_i (x_i - \mu)^2$ noktasında en büyüktür ve maksimum değeri $-\frac n2 \ln\bigl(\frac{2\pi}{n}\sum_i (x_i - \mu)^2\bigr) - \frac n2$ olur. $\Theta$ üzerinde en iyi $\mu$ değeri $\bar x$'tir. $H_0$ altında ise $\mu_0$'dır. Böylece şu bulunur:
$$ \Lambda_n = \Bigl(\frac{\sum_i (x_i - \bar x)^2}{\sum_i (x_i - \mu_0)^2}\Bigr)^{n/2} . $$
Şimdi $\sum_i (x_i - \mu_0)^2 = \sum_i (x_i - \bar x)^2 + n(\bar x - \mu_0)^2$ ve $\sum_i (x_i - \bar x)^2 = (n - 1) s^2$ olur. Dolayısıyla şu elde edilir:
$$ \Lambda_n^{-2/n} = 1 + \frac{n (\bar x - \mu_0)^2}{(n - 1) s^2} = 1 + \frac{T^2}{n - 1} . $$
$\Lambda_n$, $|T|$ arttıkça azaldığı için küçük $\Lambda_n$ için reddetmek, büyük $|T|$ için reddetmektir.
:::

::: lean prop:hyt-t-test-lrt
:::

Demek ki Student'in kendi istatistiğinin dağılımından bulduğu t testi, genel bir kuraldan da çıkar. @sec:hyt-t-tests kısmındaki iki örneklem t testi ve F testi de aynı biçimde olabilirlik oranı testleridir (@exr:hyt-t-lrt).

## Wilks teoremi

t testinde $\Lambda_n$'nin dağılımı kesindir. Çoğu modelde öyle değildir, ama büyük $n$ için $H_0$ altında $-2 \ln \Lambda_n$'nin dağılımı modele bağlı değildir.

::: theorem thm:hyt-wilks (Wilks) {lean="none: rests on thm:mle-asymptotic-normal"}
1. $\Theta \subseteq \mathbb R$ açık bir aralık olsun, model @thm:mle-asymptotic-normal teoremindeki koşulları sağlasın ve $H_0 : \theta = \theta_0$ olsun. $\theta_0$ altında $-2 \ln \Lambda_n$, dağılımda $\chi^2(1)$'e yakınsar.
2. $\Theta \subseteq \mathbb R^k$ açık olsun ve $\Theta_0$, $\theta$'nın $r$ tane pürüzsüz fonksiyonunun sıfır olduğu küme olsun ve bu fonksiyonların gradyanları bağımsız olsun. Düzenlilik koşulları altında ve $\theta_0 \in \Theta_0$ için, $\theta_0$ altında $-2 \ln \Lambda_n$ dağılımda $\chi^2(r)$'ye yakınsar.
:::

::: proof
Madde 1'i ispatlıyoruz. Burada $\Theta_0 = \{\theta_0\}$ olduğundan $-2 \ln \Lambda_n = 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta_0)\bigr)$ olur, bu da @prop:cint-likelihood-asymptotic önermesindeki istatistiktir. Oradaki ispat, $B_n$ üzerinde $-2 \ln \Lambda_n = W_n^2$ olacak biçimde, $P(B_n) \to 1$ olan $B_n$ olaylarını ve dağılımda $W_n \to \mathcal N(0, 1)$ olan $W_n$ değişkenlerini verir. $w \mapsto w^2$ dönüşümü süreklidir, bu yüzden $W_n^2$ dağılımda $\chi^2(1)$'e yakınsar. $-2 \ln \Lambda_n - W_n^2$ farkı $B_n$ üzerinde 0'dır, bu yüzden olasılıkta 0'a yakınsar ve Slutsky teoremi (@thm:sdist-slutsky) limiti verir.
:::

Bu, **Wilks teoremi**dir (Wilks's theorem). S. S. Wilks genel durumu, bileşik hipotezler için 1938'de yayımladı [@wilks1938]. Neyman ve Pearson ise olabilirlik oranını test teorilerinde 1928'den beri kullanıyordu [@miller2026l]. Madde 2, P7'de $k$ değişkenli bir Taylor açılımıyla ispatlanır. Serbestlik derecesi, $H_0$'ın sabitlediği parametreleri sayar: $r = \dim \Theta - \dim \Theta_0$. $-2 \ln \Lambda_n > \chi^2_{r, \alpha}$ olduğunda reddeden testin büyüklüğü, büyük $n$ için $\alpha$'ya yakındır.

Bölüm 5'teki olabilirlik aralığı, bu testin kabul ettiği $\theta_0$ değerlerinin kümesidir ve burada $\chi^2_{1, 0.05} = 3.841$ alınır. @sec:hyt-duality, testler ile aralıklar arasındaki bağı genel hâle getirir.

::: example ex:hyt-kenji-lrt (Kenji'nin arabaları yine)
On dakikada 12 araba sayılmışken $H_0 : \lambda = 0.8$ hipotezini $\lambda \ne 0.8$ karşısında test edin. $\ell(\lambda) = 12 \ln \lambda - 10 \lambda$ ve $\hat\lambda = 1.2$ ile şu bulunur:
$$ -2 \ln \Lambda = 2\Bigl(12 \ln \frac{1.2}{0.8} - 10\,(1.2 - 0.8)\Bigr) = 1.731 . $$
$\chi^2(1)$'den bulunan p-değeri $P(\chi^2(1) > 1.731) = 0.188$ olur. @ex:hyt-kenji-ump örneğindeki kesin tek yönlü p-değeri 0.112 idi, bu yüzden iki yönlü bir soru için iki katı olan 0.224 bulunur. On iki sayımla yaklaşım kabadır, ama ikisi de verinin 0.8'i reddetmediği konusunda aynı fikirdedir.
:::

$n$ ne kadar büyük olmalıdır? @fig:hyt-wilks, bir üstel örneklemin hızını test eder. $H_0 : \lambda = 1$ için $n \ln \lambda - \lambda n \bar x$ log-olabilirliğinin maksimumu $\hat\lambda = \frac{1}{\bar x}$ noktasındadır ve şu olur:
$$ -2 \ln \Lambda_n = 2n\,(\bar x - 1 - \ln \bar x) . $$
Simülasyonla elde edilen dağılım, daha $n = 10$ iken $\chi^2(1)$'e yakındır.

::: figure fig:hyt-wilks {fig=p2-hyt-wilks width=1}
Hızı 1 olan, $n = 10$ büyüklüğünde, 20 000 simüle edilmiş üstel örneklemden elde edilen $-2 \ln \Lambda_n = 2n(\bar x - 1 - \ln \bar x)$ değerlerinin histogramı (sabit tohum) ve $\chi^2(1)$ yoğunluğu. $\chi^2_{1, 0.05} = 3.841$ değerinin üstünde kalan oran 0.053'tür, yani 0.05'e yakındır.
:::

::: pitfall pit:hyt-wilks-boundary (Wilks teoremi sınırda geçersizdir)
Teorem, $\theta_0$'ın $\Theta$'nın içinde olmasını ister. $X_1, \ldots, X_n$, $\mathcal N(\mu, 1)$ dağılımına sahip olsun, $\mu \ge 0$ olduğu bilinsin ve $\mu = 0$ hipotezi test edilsin. Kestirim $\hat\mu = \max(\bar x, 0)$ olur ve $-2 \ln \Lambda_n = n \max(\bar x, 0)^2$ bulunur. $H_0$ altında bu değer $\frac12$ olasılıkla 0'dır ve $\bar x > 0$ verildiğinde $\chi^2(1)$ dağılımına sahiptir. Limit, yarısı 0'daki bir nokta kütlesi, yarısı $\chi^2(1)$ olan bir dağılımdır. $\chi^2_{1, 0.05}$ ile kurulan testin büyüklüğü 0.05 değil, 0.025'tir. $H_0$ bir varyansın 0 olduğunu söylediğinde de aynısı olur.
:::

::: check chk:hyt-likelihood-ratio
1. $n$ denemede binom sayısı $x$ ve $H_0 : p = p_0$ için $-2 \ln \Lambda$ ifadesini $x$, $n$ ve $p_0$ cinsinden bir fonksiyon olarak yazın.
2. Bir modelin 5 parametresi var ve $H_0$ bunlardan ikisini sabitliyor, üçüncüsünü de dördüncüsüne eşitliyor. $-2 \ln \Lambda_n$'nin limit dağılımının kaç serbestlik derecesi vardır?
3. $n = 10$ olan t testinde, $|T| = t_{9, 0.025} = 2.262$ değerine karşılık gelen $\Lambda_n$ değerini bulun.
:::
