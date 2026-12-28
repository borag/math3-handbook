---
title: Alıştırmalar
source: content/S22-statistics/10-significance-tests/exercises.md
source_hash: "be902826"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tst-state {level=1}
Her soru için $H_0$ ve $H_a$ yazın. Testin tek yönlü mü yoksa iki yönlü mü olduğunu söyleyin. (a) Bir zar altı sayısını altıda birden daha sık mı gösteriyor? (b) Bir okulun öğrencilerinin ortalama boyu 165 cm'den farklı mı? (c) Bir kasabadaki seçmenlerin yarısından azı yeni bir yolu destekliyor mu?
:::

::: exercise exr:tst-read-p {level=1}
$H_0\colon p = 0.5$ testi 0.08 p-değerini veriyor. Bu ifadelerden hangileri doğrudur? (a) $p = 0.5$ ise bizimki kadar ya da ondan daha uç bir sonuç 100 denemede yaklaşık 8 kez ortaya çıkar. (b) $p = 0.5$ olma olasılığı %8'dir. (c) Sonuç 0.05 düzeyinde anlamlıdır. (d) Sonuç 0.10 düzeyinde anlamlıdır.
:::

::: exercise exr:tst-z-compute {level=1}
900 yetişkinden oluşan bir rastgele örneklemde 315 kişinin her gün gazete okuduğu görülüyor. $H_0\colon p = 0.4$ için $z$ istatistiğini hesaplayın.
:::

::: exercise exr:tst-sides-p {level=1}
Bir test $z = 1.5$ veriyor. $H_a\colon p > p_0$ için tek yönlü p-değerini ve iki yönlü p-değerini bulun. İkisinden biri %5 düzeyinde anlamlı mıdır?
:::

::: exercise exr:tst-level-decide {level=1}
Dört çalışma 0.003, 0.04, 0.06 ve 0.3 p-değerlerini veriyor. Hangileri 0.05 düzeyinde anlamlıdır? Hangileri 0.01 düzeyinde anlamlıdır?
:::

::: exercise exr:tst-errors-name {level=1}
Bir duman alarmı $H_0$: “yangın yok” hipotezini test ediyor. Alarmın birinci tür hatasını ve ikinci tür hatasını anlatın. Hangisi daha kötüdür?
:::

::: exercise exr:tst-tea-six {level=2}
Bir tadımcıya rastgele sırayla 6 fincan veriliyor. Bunların 3'ünde önce süt konmuş. Tadımcı, önce süt konmuş 3 fincanı seçmek zorunda. $H_0$ altında bulunan fincan sayısının her $k = 0, 1, 2, 3$ değeri için olasılığı bulun. Bu tasarım hiç 0.05 düzeyinde anlamlı bir sonuç verebilir mi?
:::

::: exercise exr:tst-dice {level=2}
Bir zar 600 kez atılıyor ve 120 kez altı geliyor. $H_0\colon p = \frac16$ hipotezini $H_a\colon p > \frac16$ hipotezine karşı test edin. $z$ değerini ve p-değerini bulun.
:::

::: exercise exr:tst-mean-test {level=2}
100 pilden oluşan bir rastgele örneklemde ortalama ömür $\bar{x} = 52.1$ saat ve $s = 8$ saattir. Üretici $\mu = 50$ olduğunu iddia ediyor. İddiayı iki yönlü bir testle test edin ve p-değerini verin.
:::

::: exercise exr:tst-interval-test {level=2}
Büyük bir örneklemden bulunan bir ortalama için %95 güven aralığı 3.2 ile 4.8 arasındadır. 3.0, 3.5, 4.0 ve 5.0 değerlerinden hangileri için %5 düzeyindeki iki yönlü test $H_0\colon \mu = \mu_0$ hipotezini reddeder? @thm:tst-duality teoremini kullanın.
:::

::: exercise exr:tst-restate {level=2}
Kısım 2'deki p-değerinin tek cümlelik okunuşunu kendi sözlerinizle yazın. Sonra her ifadenin neresinin yanlış olduğunu açıklayın. (a) “p-değeri, sonucun şansa bağlı olma olasılığıdır.” (b) “0.2 olan bir p-değeri $H_0$'ın doğru olduğunu ispatlar.”
:::

::: exercise exr:tst-power-200 {level=2}
@ex:tst-power-coin örneğindeki yazı tura testini $n = 200$ atış için ele alın. $\hat{p}$ için kesme noktasını ve $p = 0.6$ için testin gücünü bulun. @fig:tst-power-n içindeki resimle karşılaştırın.
:::

::: exercise exr:tst-many-10 {level=2}
Bir şirket 10 yeni reklamı eski reklamla karşılaştırıyor. Her test 0.05 düzeyinde yapılıyor ve testler bağımsız. Yeni reklamların hiçbiri daha iyi değilse, en az bir testin anlamlı çıkma olasılığı nedir? Bu olasılığın yaklaşık 0.05 olması için her testin düzeyi ne olmalıdır?
:::

::: exercise exr:tst-big-n {level=2}
İki madenî para da $\hat{p} = 0.51$ veriyor: birincisi 100 atışta, ikincisi 10 000 atışta. Her biri için $H_0\colon p = 0.5$ hipotezine göre $z$ değerini ve iki yönlü p-değerini hesaplayın. Farkı açıklayın.
:::

::: exercise exr:tst-t-small {level=2}
Beş şişenin hacimleri 498, 502, 497, 495 ve 498 ml'dir. $H_0\colon \mu = 500$ hipotezini %5 düzeyinde iki yönlü bir $t$ testiyle test edin. 4 serbestlik derecesi için $t^{*} = 2.776$ alın.
:::

::: exercise exr:tst-duality-level {level=3}
$0 < C < 1$ olsun ve $z^{*} > 0$ için $\Phi(z^{*}) = \frac{1 + C}{2}$ olsun. $1 - C$ düzeyindeki iki yönlü testin, ancak ve ancak $\mu_0$ değeri $\bar{x} \pm z^{*}\operatorname{SE}$ aralığının dışındaysa anlamlı olduğunu ispatlayın.
:::

::: exercise exr:tst-half {level=3}
$z > 0$ ise $H_a\colon p > p_0$ için tek yönlü p-değerinin, iki yönlü p-değerinin yarısı olduğunu ispatlayın. $z < 0$ olduğunda tek yönlü p-değeri nedir?
:::

::: exercise exr:tst-tea-general {level=3}
Bir tadımcıya $2m$ fincan veriliyor. Bunların $m$ tanesinde önce süt konmuş. Tadımcı, önce süt konmuş $m$ fincanı seçmek zorunda. $H_0$ altında hepsini bulma olasılığının $\frac{1}{\binom{2m}{m}}$ olduğunu ispatlayın. Bu olasılığın 0.01'in altında olduğu en küçük $m$ değerini bulun.
:::

::: exercise exr:tst-bonferroni {level=3}
Birbirinden bağımsız olmaları gerekmeyen $k$ test yapın. Her birinin birinci tür hata olasılığı $\alpha$ olsun ve her sıfır hipotezi doğru olsun. En az bir anlamlı sonuç çıkma olasılığının en çok $k\alpha$ olduğunu ispatlayın. $P(A \text{ veya } B) \le P(A) + P(B)$ eşitsizliğini kullanın.
:::

::: exercise exr:tst-power-grow {level=3}
Kısım 5'teki yazı tura testinde $n$ atış için $p = 0.6$ noktasındaki gücün $1 - \Phi(w)$ olduğunu gösterin. Burada
$$ w = \frac{0.5 + 1.645\sqrt{0.25/n} - 0.6}{\sqrt{0.24/n}} = \frac{0.8225}{\sqrt{0.24}} - \frac{0.1\sqrt{n}}{\sqrt{0.24}} . $$
Gücün $n$ ile arttığını ve istediğimiz kadar 1'e yaklaştığını çıkarın.
:::

::: exercise exr:tst-arbuthnot-ex {level=4 source=arbuthnot1710}
Arbuthnot'un savı, 82 yılın bağımsız olduğunu ve her yıl erkek çocukların daha çok olma olasılığının $\frac12$ olduğunu varsayar. Bunun yerine, her yıl $N$ doğum arasındaki erkek çocuk sayısının $p = \frac12$ ile binom dağıldığını varsayın. Yılda $N = 10\,000$ doğum için, bir yılda erkek çocukların kızlardan fazla olma olasılığını hesaplayın. Sonra Arbuthnot'un verilerinin $H_0$'ın hangi kısmını reddettiğini tartışın.
:::

::: exercise exr:tst-fisher-tea {level=4 source=fisher1935}
Fisher'ın tasarımında tadımcıya 8 fincan verilir ve her türden 4 fincan olduğu söylenir. Başka bir tasarımda 8 fincanın her biri için türü belirlemek üzere bir madenî para atılır ve tadımcı her fincanın türünü söyler. $H_0$ altında, ikinci tasarımda tadımcının 8 fincanı da doğru söyleme olasılığını bulun. Hangi tasarım daha duyarlıdır ve her birinin sakıncaları nelerdir?
:::

::: exercise exr:tst-neyman {level=4 source=neyman1933}
$n = 100$ ve $H_a\colon p > 0.5$ olan yazı tura testinde 0.05 düzeyindeki iki kuralı karşılaştırın: tek yönlü “$z > 1.645$ ise reddedin” kuralı ve iki yönlü “$|z| > 1.96$ ise reddedin” kuralı. Her kuralın $p = 0.6$ noktasındaki gücünü hesaplayın. Neyman ve Pearson'ın bu alternatif için neden birinci kuralı yeğlediğini açıklayın.
:::

## Konuşalım

1. Bu bölümü okumamış bir arkadaşınıza 0.01 olan bir p-değerinin ne anlama geldiğini açıklayın. Çay testini kullanın ve “$H_0$'ın doğru olma olasılığı” demeyin.
2. Bazı bilim insanları “istatistiksel olarak anlamlı” sözlerini ve 0.05 çizgisini kullanmayı bırakmak istiyor. Çizgi lehine bir neden ve çizgi aleyhine bir neden söyleyin.
3. Proje. Bir çalışmanın sonucuna “anlamlı” diyen bir haber bulun. Örneklem büyüklüğünü, etkinin büyüklüğünü ve mümkünse p-değerini ya da bir güven aralığını bulun. Etkinin önemli olup olmadığına ve çalışmada çok sayıda test yapılmış olabileceğine karar verin.
