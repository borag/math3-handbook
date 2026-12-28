---
title: Birden çok koşullu lemma
source: content/P7-mathematical-statistics/04-optimal-tests/02-umpt-generalized.md
source_hash: "6b3fb88d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Neyman ve Pearson lemmasının ispatı iki testi nokta nokta karşılaştırır. Bir testin birkaç denklemi sağlaması gerektiğinde de aynı karşılaştırma işe yarar. Lemmayı integrallenebilir fonksiyonlar için ifade ediyoruz, çünkü ileride bir koşul bir güç fonksiyonunun türevi olabilir.

## Genelleştirilmiş lemma

$\mu$, $\mathcal{X}$ örnek uzayı üzerinde bir ölçü olsun. Bir test, bir fonksiyonun ötekilerin bir bileşiminden büyük olduğu yerde reddediyorsa, **genelleştirilmiş Neyman-Pearson lemması** (generalized Neyman-Pearson lemma) gereğince birden çok koşul altında en iyidir.

::: theorem thm:umpt-generalized (Genelleştirilmiş Neyman-Pearson lemması) {lean="none: Mathlib has the law of the likelihood ratio, but no optimal tests"}
$f_0, f_1, \ldots, f_m$, $\mu$ için integrallenebilir gerçek fonksiyonlar, $c_1, \ldots, c_m$ gerçek sayılar ve $\mathcal{C}$, şu koşulları sağlayan bütün $\phi$ testlerinin kümesi olsun:
$$ \int \phi f_i \, d\mu = c_i , \qquad i = 1, \ldots, m . $$ {#eq:umpt-constraints}
Bir $\phi^* \in \mathcal{C}$ testinin ve $k_1, \ldots, k_m$ gerçek sayılarının hemen her $x$ için şunları sağladığını varsayın:
$$ \begin{aligned} \phi^*(x) &= 1 \ \text{ eğer } f_0(x) > \sum_{i = 1}^m k_i f_i(x) , \\ \phi^*(x) &= 0 \ \text{ eğer } f_0(x) < \sum_{i = 1}^m k_i f_i(x) . \end{aligned} $$ {#eq:umpt-form}

1. O zaman her $\phi \in \mathcal{C}$ için $\int \phi^* f_0 \, d\mu \ge \int \phi f_0 \, d\mu$ olur.
2. Bütün $i$'ler için $k_i \ge 0$ ise aynı eşitsizlik, bütün $i$'ler için $\int \phi f_i \, d\mu \le c_i$ olan her $\phi$ testi için geçerlidir.
:::

::: proof
$g = f_0 - \sum_i k_i f_i$ ve $\phi$ herhangi bir test olsun. $g > 0$ olan yerde $\phi^* = 1 \ge \phi$, $g < 0$ olan yerde $\phi^* = 0 \le \phi$'dir. Demek ki hemen her yerde $(\phi^* - \phi) \, g \ge 0$ olur. Testler sınırlı ve $f_i$'ler integrallenebilirdir, bu yüzden integral alıp parçalara ayırabiliriz:
$$ 0 \le \int (\phi^* - \phi) \, g \, d\mu = \int (\phi^* - \phi) f_0 \, d\mu - \sum_{i = 1}^m k_i \Big( c_i - \int \phi f_i \, d\mu \Big) . $$ {#eq:umpt-gnp-identity}
$\phi \in \mathcal{C}$ ise toplamın bütün terimleri $0$'dır. Bu, madde 1'dir. $k_i \ge 0$ ve $\int \phi f_i \, d\mu \le c_i$ ise toplamın bütün terimleri en az $0$'dır ve madde 2 çıkar.
:::

$m = 1$ ve iki yoğunluk için bu, @thm:hyt-neyman-pearson teoreminin 2. maddesidir.

::: pitfall pit:umpt-existence (Sabitler verilmiştir)
Teorem, $k_i$ sayılarının ve bir $\phi^*$ testinin var olduğunu söylemez. $m = 1$, $f_1$ ve $f_0$ sırasıyla $N(0, 1)$ ve $N(1, 1)$'in yoğunlukları ve $c_1 = 0$ ise $\mathcal{C}$ içinde yalnızca hemen her yerde $0$ olan testler vardır. Ama $f_0(x)/f_1(x) = e^{x - 1/2}$ sınırlı değildir, bu yüzden hiçbir $k_1$, @eq:umpt-form biçimini vermez. Bu bölümün problemleri için sabitler @lem:umpt-constants ile bulunur.
:::

::: example ex:umpt-chord (Dışbükey bir eğri ve bir doğru)
$X$'in dağılımı $N(\theta, 1)$ ve $\varphi_0$, $N(0, 1)$'in yoğunluğu olsun. Şu koşulları sağlayan bütün testler arasında $\theta = 1$ noktasındaki gücü en büyük olan testi arıyoruz:
$$ \int \phi(x) \, \varphi_0(x) \, dx = 0.05 , \qquad \int \phi(x) \, x \, \varphi_0(x) \, dx = 0 . $$ {#eq:umpt-two-conditions}
Burada $f_1 = \varphi_0$, $f_2 = x \varphi_0$ ve $f_0(x) = \varphi_0(x - 1) = e^{x - 1/2} \varphi_0(x)$'tir. $\varphi_0$'a böldükten sonra test, dışbükey $e^{x - 1/2}$ eğrisinin $k_1 + k_2 x$ doğrusunun üstünde olduğu yerde reddetmelidir. Kesin dışbükey bir eğrinin iki noktasından geçen bir doğru, bu noktalar arasında eğrinin üstünde, dışında altındadır. Demek ki en iyi test bir aralığın dışında reddeder (@fig:umpt-generalized, (a) paneli). Uçları $\pm z$, $z = 1.960$ olan simetrik aralık iki koşulu da sağlar. Eğrinin $\pm z$ üzerindeki iki noktasından geçen doğru için
$$ k_1 = e^{-1/2} \cosh z = 2.196 , \qquad k_2 = e^{-1/2} \, \frac{\sinh z}{z} = 1.077 . $$
Demek ki @eq:umpt-two-conditions koşulları altında en iyi test, olağan iki yönlü testtir. Her $\theta \ne 0$ ortalaması için aynı akıl yürütme aynı testi verir.
:::

::: figure fig:umpt-generalized {fig=p7-umpt-generalized width=1.0 panels=2}
(a) @ex:umpt-chord içindeki $f_0/\varphi_0 = e^{x - 1/2}$ oranı (eğri) ve $k_1 + k_2 x$ doğrusu. Test, $z = 1.960$ olmak üzere $\pm z$ noktalarının dışında, eğrinin doğrunun üstünde olduğu yerde reddeder. (b) $N(0, 1)$'in $f_0$, $N(-1, 1)$'in $f_1$ ve $N(1, 1)$'in $f_2$ yoğunluğu için $0$ yakınında $f_0/(f_1 + f_2)$ oranı (eğri) ve $k = 0.820$ yüksekliğindeki doğru. Eğri $\lvert x \rvert < 0.1033$ için doğrunun üstündedir (açık renkli şerit).
:::

Sabitlerin işaretleri önemlidir. (b) paneli, $N(-1, 1)$ altında ve $N(1, 1)$ altında olasılığı $0.05$ olan ve $0$ ortalamasındaki gücü en büyük olan testi gösteriyor. Bu test $k_1 = k_2 = 0.820$ ile $\lvert x \rvert < 0.1033$ için reddeder. İki sabit de pozitiftir, bu yüzden madde 2 gereğince bu test, iki dağılım altındaki olasılığı *en çok* $0.05$ olan bütün testler arasında en iyisidir. @ex:umpt-chord içinde ikinci koşul bir denklem olarak sağlanmalıdır, bu yüzden orada madde 1'i kullanırız.

## En elverişsiz bir karışım

Hipotezde birçok dağılım varsa onları tek bir dağılıma karıştırıp Neyman ve Pearson lemmasını kullanabiliriz. Karışımın iyi bir seçimi için, onun en iyi testi bütün hipotez için bir testtir. @thm:dcsn-minimax içindeki en elverişsiz önsel aynı fikirdir.

$p_\theta$, $\theta \in \Theta_0$ ve $q$, σ-sonlu bir $\mu$ ölçüsüne göre yoğunluklar olsun. $\Theta_0$ bir Öklid uzayında bir Borel kümesi ve $(\theta, x) \mapsto p_\theta(x)$ ölçülebilir olsun. $\Theta_0$ üzerindeki bir $\Pi$ olasılık ölçüsü için $p_\Pi(x) = \int_{\Theta_0} p_\theta(x) \, \Pi(d\theta)$ olsun. Tonelli teoremi (@thm:fub-tonelli) gereğince $p_\Pi$ bir olasılık yoğunluğudur.

::: theorem thm:umpt-least-favorable (En elverişsiz karışımlar) {lean="none: Mathlib has no composite hypotheses"}
$0 < \alpha < 1$ olsun, $\Pi$, $\Theta_0$ üzerinde bir olasılık ölçüsü olsun ve $\phi^*$, bir $k \ge 0$ için $q > k p_\Pi$ olan yerde $\phi^* = 1$, $q < k p_\Pi$ olan yerde $\phi^* = 0$ olan bir test olsun. $\int \phi^* p_\Pi \, d\mu = \alpha$ olduğunu ve her $\theta \in \Theta_0$ için $E_\theta \phi^* \le \alpha$ olduğunu varsayın.

1. O zaman $\Theta_0$ hipotezinin $\alpha$ düzeyindeki bütün testleri arasında $q$'daki gücü en büyük olan $\phi^*$'dır.
2. $\Theta_0$ üzerindeki başka her $\Pi'$ olasılık ölçüsü için, $p_{\Pi'}$ dağılımının $q$ karşısında $\alpha$ büyüklüğündeki en iyi testinin gücü en az $\phi^*$'nın gücü kadardır.
:::

::: proof
$\phi$, bütün $\theta \in \Theta_0$ için $E_\theta \phi \le \alpha$ olan bir test olsun. Tonelli teoremi $\int \phi \, p_\Pi \, d\mu = \int E_\theta \phi \, \Pi(d\theta) \le \alpha$ verir. Demek ki $\phi$, tek bir $p_\Pi$ dağılımı için $\alpha$ düzeyinde bir testtir. $f_0 = q$, $f_1 = p_\Pi$ ve $c_1 = \alpha$ ile @thm:umpt-generalized teoreminin 2. maddesi gereğince onun $q$'daki gücü en çok $\phi^*$'nın gücü kadardır.

Aynı hesapla $\phi^*$ testi $\int \phi^* p_{\Pi'} \, d\mu \le \alpha$ eşitsizliğini sağlar. Demek ki $p_{\Pi'}$ için en iyi test en az $\phi^*$ kadar iyidir.
:::

Madde 2 adı açıklar: $\Pi$ karışımı istatistikçinin problemini en zor hâle getirir. Monoton olabilirlik oranlı bir ailede $\theta \le \theta_0$ hipotezi için karışımın bütün kütlesi $\theta_0$'dadır.

## Sayımlar üzerindeki testler bir çekiliş gerektirir

Veri sayımlardan oluşuyorsa çekilişsiz bir testin yalnızca birkaç büyüklüğü olabilir. $32$ toplamı verildiğinde birinci makinenin arıza sayısı $X$ binom dağılımlıdır. Bu dağılımların $X$'e göre monoton olabilirlik oranı vardır, bu yüzden $p \ge \frac12$'nin $p < \frac12$ karşısındaki UMP testi, kesim noktasında bir çekilişle, küçük $X$ için reddeder.

::: example ex:umpt-draw (0.05 büyüklüğünde iki makine)
$p = \frac12$ için $P(X \le 10) = 0.0251$ ve $P(X = 11) = 0.0300$'dır. $0.05$ büyüklüğündeki bir test, $X \le 10$ için reddeder, $X = 11$ için ise şu olasılıkla reddeder:
$$ \gamma = \frac{0.05 - P(X \le 10)}{P(X = 11)} = 0.830 . $$
$10$ arızayla test reddeder ve hiçbir çekiliş gerekmez. İkinci makine birincinin iki katı sıklıkta arızalanıyorsa $p = \frac13$'tür ve testin gücü $0.605$'tir. Çekiliş olmadan büyüklük $0.0251$, güç $0.484$'tür.
:::

Uygulamada rastgele bir sayının karar vermesine izin veren azdır. Ama teoremler rastgeleleştirilmiş test için geçerlidir ve bu test, olağan testin ne kadar güçten vazgeçtiğini gösterir.

::: check chk:umpt-generalized
1. @thm:umpt-generalized içinde $m = 2$, $k_2 < 0$ ve $k_1 \ge 0$ olsun. $\int \phi f_2 \, d\mu$ için hangi eşitsizlik denklemin yerini alabilir?
2. Hiçbir koşul yoksa ve $f$ integrallenebilirse, $\int \phi f \, d\mu$'yü olabildiğince büyük yapan $\phi$ testi hangisidir?
3. $N(\theta, 1)$'den tek bir değer, $\theta \le 0$ hipotezi, $\theta = 1$ alternatifi ve bütün kütlesi $0$'da olan $\Pi$ karışımı için @thm:umpt-least-favorable teoreminin koşullarını kontrol edin.
:::
