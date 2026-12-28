---
title: "Ortalama için bir test ve aralıklar"
source: content/S22-statistics/10-significance-tests/04-tst-mean.md
source_hash: "cb4e4244"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aynı yöntem, bir evren ortalaması hakkındaki bir iddiayı da test eder. İstatistik yine örneklemle iddia arasında kaç standart hata olduğunu sayar. Bu kısmın sonunda testlerin ve güven aralıklarının aynı cevapları verdiğini ispatlayacağız.

## Ortalama için z istatistiği

::: definition def:tst-z-mean (Ortalama için z istatistiği)
$H_0\colon \mu = \mu_0$ hipotezini, $n$ büyüklüğünde bir rastgele örneklem, örneklem ortalaması $\bar{x}$ ve örneklem standart sapması $s$ ile test etmek için şunu kullanın:
$$ z = \frac{\bar{x} - \mu_0}{s/\sqrt{n}} . $$
:::

Büyük bir örneklemde $\frac{s}{\sqrt{n}}$, @thm:sdi-mean teoremindeki $\frac{\sigma}{\sqrt{n}}$ standart hatasına yakındır ve merkezî limit teoremi $H_0$ altında $z$'yi standart normale yaklaştırır. Bu yüzden @prop:tst-two-sided önermesindeki p-değerleri, $p$ ve $p_0$ yerine $\mu$ ve $\mu_0$ alınarak geçerli kalır. Bu kitaptaki pratik kural $n \ge 30$'dur.

::: example ex:tst-bread (Ekmeğin ağırlığı)
Bir fırın, üzerinde 500 g yazan ekmekler satıyor. Bir müfettiş 64 ekmeklik rastgele bir örneklemi tartıyor ve $\bar{x} = 498.6$ g ile $s = 5.2$ g buluyor. Ekmekler ortalama olarak 500 g geliyor mu? $H_0\colon \mu = 500$ hipotezini $H_a\colon \mu \neq 500$ hipotezine karşı test edin. Standart hata $\frac{5.2}{8} = 0.65$'tir ve
$$ z = \frac{498.6 - 500}{0.65} \approx -2.15 . $$
İki yönlü p-değeri $2\bigl(1 - \Phi(2.15)\bigr) \approx 0.031$'dir. Sonuç %5 düzeyinde anlamlıdır: veriler, ortalama ağırlığın 500 g olmadığını gösteren bir kanıttır. Bölüm 9'daki %95 güven aralığı $498.6 \pm 1.96 \cdot 0.65$, yani 497.33 ile 499.87 arasıdır ve 500 bu aralığın içinde değildir.
:::

## Testler ve aralıklar

@ex:tst-bread örneğinde test 500'ü reddetti ve aralık 500'ü içermedi. Bu bir tesadüf değildir. Aşağıdaki teorem, iki yöntemin her zaman uyuştuğunu söyler.

::: theorem thm:tst-duality (Testler ve aralıklar uyuşur)
Ortalaması $\bar{x}$ ve standart hatası $\operatorname{SE} = \frac{s}{\sqrt{n}}$ olan bir rastgele örneklem alın. p-değerleri için normal eğriyi kullanın ve $\Phi(z^{*}) = 0.975$ olacak şekilde $z^{*} = 1.96$ alın. O zaman $H_0\colon \mu = \mu_0$ için iki yönlü test, ancak ve ancak $\mu_0$, $\bar{x} \pm 1.96\operatorname{SE}$ aralığının dışındaysa 0.05 düzeyinde anlamlıdır.
:::

::: proof
@prop:tst-two-sided gereğince test, ancak ve ancak $2\bigl(1 - \Phi(|z|)\bigr) < 0.05$, yani $\Phi(|z|) > 0.975$ ise anlamlıdır. $\Phi$ fonksiyonu artandır, çünkü daha büyük bir $z$ alana ekleme yapar. Bu yüzden $\Phi(|z|) > 0.975 = \Phi(1.96)$ eşitsizliği, ancak ve ancak $|z| > 1.96$ ise sağlanır. $z$'nin tanımına göre bu şu demektir:
$$ |\bar{x} - \mu_0| > 1.96\operatorname{SE} . $$
@prop:cfi-turn önermesinde $x = \bar{x}$, $p = \mu_0$ ve $m = 1.96\operatorname{SE}$ alınırsa, karşıt ifade olan $|\bar{x} - \mu_0| \le 1.96\operatorname{SE}$, ancak ve ancak $\mu_0$, $\bar{x} - 1.96\operatorname{SE}$ ile $\bar{x} + 1.96\operatorname{SE}$ arasındaki aralıkta ise sağlanır. Demek ki test, ancak ve ancak $\mu_0$ aralığın dışındaysa anlamlıdır.
:::

Aynı ispat her düzey için işler: $1 - C$ düzeyindeki iki yönlü test, tam olarak $C$ düzeyindeki güven aralığının dışında kalan değerleri reddeder. Sonra @thm:cfi-cover, %5'in ne demek olduğunu söyler. $\mu_0$ gerçek ortalamaysa aralık onu bütün örneklemlerin %5'inde içermez, bu yüzden test de doğru bir $H_0$'ı bütün örneklemlerin %5'inde reddeder.

@fig:tst-duality içindeki resim, teoremi @ex:tst-bread örneğindeki ekmekler için gösteriyor. Aralık, verinin %5 düzeyinde reddetmediği bütün $\mu$ değerlerini listeler.

::: figure fig:tst-duality {fig=s22-tst-duality width=1}
Ekmeklerin ortalama ağırlığı için 497.33 ile 499.87 g arasındaki %95'lik aralık ve iki yönlü p-değerleriyle birlikte iddia edilen üç ortalama. 497.5 ve 499 iddiaları aralığın içindedir ve reddedilmez. 500 iddiası dışındadır ve p-değeri 0.03, 0.05'in altındadır.
:::

Yani bir aralık, bir testten daha fazlasını verir. @ex:tst-bread örneğindeki test yalnızca 500 g değerinin pek olası olmadığını söyler. Aralık ayrıca fırının ne kadar sapma gösterdiğini de söyler: ortalama olarak yaklaşık 0.1 g ile 2.7 g arasında.

::: pitfall
Bir oran için uyuşma yalnızca yaklaşıktır, tam değildir. Kısım 3'teki test $\sqrt{p_0(1 - p_0)/n}$ standart hatasını kullanır, Bölüm 9'daki aralık ise $\sqrt{\hat{p}(1 - \hat{p})/n}$ kullanır. $\hat{p}$, $p_0$'a yakın olduğunda ikisi neredeyse eşittir. Aralığın bir ucuna yakın bir $p_0$ değeri için test ve aralık birbirinden ayrılabilir.
:::

## Küçük örneklemler

Normal bir evrenden alınmış küçük bir örneklemde normal eğrinin yerine Bölüm 9'daki $t$ eğrisini koyun (@rem:cfi-t). İstatistik aynıdır, şimdi adı $t$'dir ve serbestlik derecesi $n - 1$'dir. %5 düzeyindeki iki yönlü test, $|t| > t^{*}$ olduğunda $\mu_0$'ı reddeder. @thm:tst-duality, 1.96 yerine $t^{*}$ alınarak aynı ispatla geçerlidir.

::: example ex:tst-bread-small (On ekmek)
@ex:cfi-bread örneğinde on ekmek $\bar{x} = 500.0$ g ve $s = 4.83$ g verdi, yani $\operatorname{SE} \approx 1.53$. $H_0\colon \mu = 503$ hipotezini test edin. O zaman şunu buluruz:
$$ t = \frac{500.0 - 503}{1.53} \approx -1.96 . $$
9 serbestlik derecesiyle $t^{*} = 2.262$'dir ve $|t| < 2.262$ olduğu için test %5 düzeyinde anlamlı değildir. Normal eğri $|z| = 1.96$ verirdi, yani anlamlılığın sınırında olurdu. Bölüm 9'daki %95'lik $t$ aralığı 496.5 ile 503.5 arasıdır ve @thm:tst-duality teoreminin öngördüğü gibi 503'ü içerir.
:::

::: check chk:tst-mean
1. Rastgele seçilen 100 öğrenci ortalama $\bar{x} = 6.8$ saat uyuyor ve $s = 1.0$. $H_0\colon \mu = 7$ hipotezini $H_a\colon \mu \neq 7$ hipotezine karşı test edin.
2. Bir ortalama için %95'lik aralık 12.1 ile 14.5 arasıdır. 12, 13 ve 14.6 değerlerinden hangileri %5 düzeyindeki iki yönlü testle reddedilir?
3. @thm:tst-duality için test neden iki yönlü olmalıdır?
:::
