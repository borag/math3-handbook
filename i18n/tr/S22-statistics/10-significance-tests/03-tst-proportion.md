---
title: "Bir oran için test"
source: content/S22-statistics/10-significance-tests/03-tst-proportion.md
source_hash: "4af61608"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çay testinde p-değerini sayarak bulduk. Bir madenî paranın 100 kez atılmasında saymak hâlâ mümkündür ama uzundur. Bölüm 8 daha kısa bir yol veriyor: örneklem oranı normale yakındır, bu yüzden bir p-değeri normal eğrinin altındaki bir alandır.

## Önce bir simülasyon

@ex:tst-coin-claim örneğindeki madenî para 100 atışta 61 kez tura geliyor. Bu, şansın açıklayabileceğinden fazla mı? p-değeri, hilesiz bir madenî paranın 100 atışında 61 ya da daha fazla tura gelme olasılığıdır. Bunu, hilesiz bir madenî parayı 100 kez atan, turaları sayan ve bunu 1000 kez yineleyen bir bilgisayarla tahmin edebiliriz. @fig:tst-coins içindeki resim böyle bir simülasyonun sonucunu gösteriyor.

::: figure fig:tst-coins {fig=s22-tst-coins width=1}
Hilesiz bir madenî paranın 100 atışının 1000 simüle edilmiş tekrarı. Her çubuk, o sayıda tura gelen tekrarların payını gösterir. 61 ve daha fazla turaya ait çubuklar renklidir; bunlar 1000 tekrarın 18'ini içerir.
:::

1000 tekrarın 18'inde hilesiz madenî para 61 ya da daha fazla tura verdi. Bu yüzden p-değeri yaklaşık $\frac{18}{1000} = 0.018$ olur. Tam binom toplamı $\sum_{k = 61}^{100} \binom{100}{k} 2^{-100}$ ise 0.0176'dır. Hilesiz bir madenî para, 100 tekrarın 2'sinden azında 61 ya da daha fazla tura verir.

## z istatistiği

::: definition def:tst-z-proportion (Bir oran için z istatistiği)
$H_0\colon p = p_0$ hipotezini $n$ büyüklüğünde rastgele bir örneklemle test etmek için şunu kullanın:
$$ z = \frac{\hat{p} - p_0}{\sqrt{p_0(1 - p_0)/n}} . $$
:::

Payda, @thm:sdi-proportion gereğince $H_0$ doğru olduğunda $\hat{p}$'nin standart hatasıdır. Bu paydanın $\hat{p}$ ile değil $p_0$ ile hesaplandığına dikkat edin: test, $H_0$ doğruysa ne olacağını sorar, bu yüzden $H_0$'ın söylediği değeri kullanır. $z$ istatistiği, $\hat{p}$'nin $p_0$'dan kaç standart hata uzakta olduğunu söyler.

::: theorem thm:tst-z-normal (Sıfır hipotezi altında z istatistiği)
$H_0\colon p = p_0$ doğru olsun ve $n$ büyük olsun. O zaman her $c$ sayısı için $z \ge c$ olma olasılığı $1 - \Phi(c)$'ye, $z \le -c$ olma olasılığı $\Phi(-c)$'ye yakındır.
:::

::: proof
$H_0$ doğru olduğunda $\hat{p}$, ortalaması $p_0$ ve standart sapması $\sqrt{p_0(1 - p_0)}$ olan, sıfırlardan ve birlerden oluşan $n$ çekilişin ortalamasıdır. [[central-limit-theorem-school|Merkezî limit teoremi]] (@rem:sdi-clt) gereğince her $c$ için $P(z \le c)$ olasılığı $\Phi(c)$'ye yakındır. Böylece $P(z \ge c) = 1 - P(z < c)$ olasılığı $1 - \Phi(c)$'ye yakındır; $n$ büyüdükçe tek bir $z = c$ değerinin olasılığı 0'a gider. İkinci ifade, birinci kısımda $c$ yerine $-c$ yazılarak elde edilir.
:::

## Tek yönlü ya da iki yönlü

Madenî para testinde $H_a\colon p > 0.5$ vardır, bu yüzden yalnızca $\hat{p}$'nin büyük değerleri $H_0$'a karşı sayılır. Başka sorular her iki yönde bir fark arar.

::: definition def:tst-sides (Tek yönlü ve iki yönlü testler)
Alternatifi $H_a\colon p > p_0$ ya da $H_a\colon p < p_0$ biçiminde olan teste **tek yönlü test** denir. Onun p-değeri, tek tarafta $z$'nin ötesinde kalan alandır. Alternatifi $H_a\colon p \neq p_0$ olan teste **iki yönlü test** denir. Onun p-değeri, iki tarafta $|z|$'nin ötesinde kalan alanların toplamıdır.
:::

::: proposition prop:tst-two-sided (Normal eğriden p-değerleri)
$n$ büyük ve istatistiğin gözlenen değeri $z$ olsun. O zaman:

1. $H_a\colon p > p_0$ için p-değeri $1 - \Phi(z)$'ye yakındır;
2. $H_a\colon p < p_0$ için p-değeri $\Phi(z)$'ye yakındır;
3. $H_a\colon p \neq p_0$ için p-değeri $2\bigl(1 - \Phi(|z|)\bigr)$'ye yakındır.
:::

::: proof
Birinci ve ikinci maddeler, @thm:tst-z-normal teoreminin sırasıyla $c = z$ ve $c = -z$ için hâlidir. Üçüncü madde için uç sonuçlar $|Z| \ge |z|$ olanlardır; burada $Z$, $H_0$ altında yeni bir örneklemin istatistiğidir. Bunlar $Z \ge |z|$ ya da $Z \le -|z|$ olan sonuçlardır ve $z \neq 0$ iken bu iki olay ayrıktır. @thm:tst-z-normal gereğince olasılıkları $1 - \Phi(|z|)$ ve $\Phi(-|z|)$'ye yakındır. @prop:nor-rules gereğince $\Phi(-|z|) = 1 - \Phi(|z|)$ olur, bu yüzden toplam $2\bigl(1 - \Phi(|z|)\bigr)$'dir.
:::

::: example ex:tst-coin (Normal eğriyle madenî para)
100 atışta 61 tura için $\hat{p} = 0.61$ ve $H_0$ altında standart hata $\sqrt{0.5 \cdot 0.5/100} = 0.05$'tir. Böylece şunu buluruz:
$$ z = \frac{0.61 - 0.5}{0.05} = 2.2 . $$
Tek yönlü $p > 0.5$ alternatifi için p-değeri $1 - \Phi(2.2) \approx 0.014$'tür. İki yönlü $p \neq 0.5$ alternatifi için yaklaşık $2 \cdot 0.014 = 0.028$'dir. İkisi de 0.05'in altındadır. Bölüm 4'teki süreklilik düzeltmesiyle $z = \frac{60.5 - 50}{5} = 2.1$ olur ve tek yönlü p-değeri 0.018'dir; bu, tam 0.0176 değerine daha yakındır.
:::

@fig:tst-tails içindeki resim, @ex:tst-coin örneğindeki iki p-değerini standart normal eğrinin altındaki alanlar olarak gösteriyor.

::: figure fig:tst-tails {fig=s22-tst-tails width=1}
$z = 2.2$ için p-değeri. (a) Tek yönlü: 2.2'nin sağındaki alan, yaklaşık 0.014. (b) İki yönlü: $-2.2$'nin solundaki ve 2.2'nin sağındaki alanlar, birlikte yaklaşık 0.028.
:::

::: example ex:tst-school (Geçme oranı)
@ex:tst-school-claim örneğindeki muhabir rastgele 200 öğrenci seçiyor ve bunların 148'i geçiyor. Böylece $\hat{p} = 0.74$ olur. $H_0\colon p = 0.8$ altında standart hata $\sqrt{0.8 \cdot 0.2/200} \approx 0.0283$'tür ve $z$ şudur:
$$ z = \frac{0.74 - 0.80}{0.0283} \approx -2.12 . $$
Alternatif $p < 0.8$ olduğundan p-değeri $\Phi(-2.12) \approx 0.017$'dir. Sonuç %5 düzeyinde anlamlıdır ama %1 düzeyinde değildir. Örneklemde beklenen geçen sayısı $200 \cdot 0.8 = 160$, beklenen kalan sayısı 40'tır; bu yüzden normal eğri iyi bir kılavuzdur.
:::

Normal eğriyi $np_0 \ge 10$ ve $n(1 - p_0) \ge 10$ olduğunda kullanın. Bu, Bölüm 8'deki 10 başarı ve 10 başarısızlık kuralıdır; yalnızca $p$ yerine $p_0$ yazılır.

::: pitfall
Tek yönlü mü iki yönlü mü olacağını verileri görmeden önce seçin. Bir madenî paranın 39 tura verdiğini ve sonra $H_a\colon p < 0.5$ seçtiğinizi düşünün. Verileri gördükten sonra p-değerini yarıya indirmiş olursunuz. Tek yönlü testi yalnızca diğer yöndeki bir sonuç sizi hiç ilgilendirmeyecekse kullanın.
:::

::: check chk:tst-proportion
1. 400 atışta bir madenî para 224 tura veriyor. $H_0\colon p = 0.5$ için $z$ değerini hesaplayın.
2. $H_a\colon p > 0.5$ için tek yönlü p-değerini ve iki yönlü p-değerini bulun.
3. Testte standart hata neden $\hat{p}$ ile değil de $p_0$ ile hesaplanır?
:::
