---
title: Markov ve Chebyshev eşitsizlikleri
source: content/P1-probability/04-expectation/06-exp-inequalities.md
source_hash: "db721c0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kasabada aylık ortalama gelir 2000 avrodur. İnsanların hangi oranı 20 000 avro ya da daha fazla kazanabilir? On kişiden birinden fazlası bu kadar kazansaydı, bu kişilerin geliri ortalamayı $\frac{1}{10} \cdot 20\,000 = 2000$ avronun üzerine çıkarırdı, çünkü kimse 0'dan az kazanmaz. Demek ki on kişiden en çok biri bu kadar kazanır. Yalnızca ortalamayı biliyorduk ve bir olasılık için bir sınır bulduk. Bu kısım, bu akıl yürütmeyi iki eşitsizliğe dönüştürür.

## Markov eşitsizliği

::: theorem thm:markov-inequality (Markov eşitsizliği)
$X \ge 0$ bir rastgele değişken olsun ve $a > 0$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$
:::

::: proof
$A = \{X \ge a\}$ olsun. Her sonuçta $a \mathbf{1}_A \le X$ olur: $A$ üzerinde sol taraf $a \le X$'tir, $A$ dışında ise $0 \le X$'tir. Monotonluk ve doğrusallıkla (@thm:linearity-expectation) $a \, \mathbb{P}(A) = \mathbb{E}[a \mathbf{1}_A] \le \mathbb{E}[X]$ bulunur. $a$'ya bölün. $\mathbb{E}[X] = \infty$ ise iddia yine de geçerlidir.
:::

::: lean thm:markov-inequality
:::

$f$ yoğunluğu için ispat şöyle okunur. $\mathbb{E}[X] = \int_0^\infty x f(x) \, dx$ içinde $[0, a)$ üzerindeki kısım en az 0'dır. $[a, \infty)$ üzerindeki kısım en az $a \int_a^\infty f(x) \, dx = a \, \mathbb{P}(X \ge a)$'dır. @fig:exp-markov-bound sınırı gerçek kuyrukla karşılaştırıyor.

::: figure fig:exp-markov-bound {fig=p1-markov-bound width=1}
Ortalaması 1 olan üstel dağılım için Markov eşitsizliği. (a) Yoğunluk; $a = 2$ için $\mathbb{P}(X \ge a)$ kuyruğu boyalıdır. (b) Tam kuyruk $\mathbb{P}(X \ge a) = e^{-a}$ (renkli) ve $\frac{1}{a}$ sınırı (gri). Sınır her $a > 0$ için kuyruğun üstündedir ve $a \le 1$ için işe yaramaz.
:::

Bu sınır, yalnızca ortalamayı kullanan en iyi sınırdır. $X$, $p$ olasılığıyla $a$ olsun, aksi hâlde 0 olsun. O zaman $\mathbb{E}[X] = ap$ ve $\mathbb{P}(X \ge a) = p = \mathbb{E}[X]/a$ olur: eşitlik. Eşitsizlik $X \ge 0$ ister. Her iki işareti de alan ve ortalaması 0 olan bir değişkende, örneğin eşit olasılıkla $\pm 1$ değerlerini alan değişkende, $\mathbb{P}(X \ge 1) = \frac12$ ve $\mathbb{E}[X]/1 = 0$ olur.

## Chebyshev eşitsizliği

Markov eşitsizliğini $(X - \mu)^2$'ye uygulamak, ortalamadan büyük bir sapmanın şansını varyansla sınırlar.

::: theorem thm:chebyshev-inequality (Chebyshev eşitsizliği)
$X$, $\mathbb{E}[X^2] < \infty$ koşulunu sağlayan, ortalaması $\mu$ ve standart sapması $\sigma$ olan bir rastgele değişken olsun. Her $t > 0$ için şu eşitsizlik geçerlidir:
$$ \mathbb{P}(|X - \mu| \ge t) \le \frac{\operatorname{Var}(X)}{t^2} . $$
$k > 0$ ve $\sigma > 0$ için $t = k\sigma$ alınırsa bu, $\mathbb{P}(|X - \mu| \ge k\sigma) \le \frac{1}{k^2}$ olur.
:::

::: proof
$\{|X - \mu| \ge t\}$ ve $\{(X - \mu)^2 \ge t^2\}$ olayları eşittir. @thm:markov-inequality teoremini $(X - \mu)^2 \ge 0$ değişkenine ve $t^2$ sayısına uygulayın:
$$ \mathbb{P}\big((X - \mu)^2 \ge t^2\big) \le \frac{\mathbb{E}[(X - \mu)^2]}{t^2} = \frac{\operatorname{Var}(X)}{t^2} . $$
:::

::: lean thm:chebyshev-inequality
:::

Demek ki bir değişken, ortalamasının 2 standart sapma yakınında en az $\frac34$ olasılıkla, 3 standart sapma yakınında en az $\frac89$ olasılıkla bulunur. Bu sınırlar varyansı olan her dağılım için geçerlidir. Verilen bir dağılım için gerçek olasılıklar çoğu zaman çok daha büyüktür; @fig:exp-chebyshev-bound bunu gösteriyor.

::: figure fig:exp-chebyshev-bound {fig=p1-chebyshev-bound width=1}
Standart normal dağılım için Chebyshev eşitsizliği. (a) $\pm k\sigma$ ötesindeki iki kuyruk; $k = 1.5$ için boyalıdır. (b) $\mathbb{P}(|X - \mu| \ge k\sigma)$ olasılığı: normal dağılım için (renkli), düzgün dağılım için (kesikli) ve $\frac{1}{k^2}$ sınırı (gri). Sınır ikisinin de üstündedir ve onlardan çok uzaktır.
:::

$\frac{1}{k^2}$ sınırı bütün dağılımlar için aynı anda iyileştirilemez. $k \ge 1$ için $X$, $-k$ ve $k$ değerlerini her biri $\frac{1}{2k^2}$ olasılıkla, aksi hâlde 0 değerini alsın. O zaman $\mu = 0$, $\operatorname{Var}(X) = k^2 \cdot \frac{1}{k^2} = 1$ ve $\mathbb{P}(|X| \ge k) = \frac{1}{k^2}$ olur.

## Kullanımlar

::: example ex:exp-chebyshev-worked (Çözümlü bir örnek: bir bekleme süresi)
Bir $X$ bekleme süresi, ortalaması 10 dakika olan üstel dağılıma sahiptir. $\mathbb{P}(X \ge 30)$ olasılığını her eşitsizlikle sınırlayın ve gerçek değerle karşılaştırın.

Markov: $\mathbb{P}(X \ge 30) \le \frac{10}{30} = \frac13$. Chebyshev: varyans $10^2 = 100$'dür (@ex:exp-variance-examples) ve $X \ge 30$ olması $|X - 10| \ge 20$ demektir, bu yüzden $\mathbb{P}(X \ge 30) \le \frac{100}{400} = \frac14$. Gerçek değer $e^{-3} \approx 0.050$'dir. İki sınır da doğrudur ve ikisi de zayıftır. Dağılımın yalnızca bir ya da iki sayısını kullanırlar ve bu sayılara sahip bütün dağılımlar için geçerlidirler.
:::

Sıradaki sonuç, gayriresmî olarak kullandığımız bir olguyu ispatlamak için Chebyshev eşitsizliğini kullanır: yayılımı olmayan bir değişken sabittir.

::: proposition prop:exp-variance-zero (Sıfır varyans)
$\mathbb{E}[X^2] < \infty$ olsun. O zaman ancak ve ancak $\mathbb{P}(X = \mu) = 1$ ise $\operatorname{Var}(X) = 0$ olur; burada $\mu = \mathbb{E}[X]$.
:::

::: proof
$\mathbb{P}(X = \mu) = 1$ ise $(X - \mu)^2$ 1 olasılıkla 0'dır ve beklenen değeri 0'dır. Tersine, $\operatorname{Var}(X) = 0$ olsun. @thm:chebyshev-inequality teoremine göre her $n \ge 1$ için $\mathbb{P}(|X - \mu| \ge \frac1n) \le 0$ olur. $\{|X - \mu| \ge \frac1n\}$ olayları $n$ ile artar ve birleşimleri $\{X \ne \mu\}$'dür. Olasılığın sürekliliğiyle (@thm:continuity-of-probability) $\mathbb{P}(X \ne \mu) = \lim_n 0 = 0$ bulunur.
:::

::: lean prop:exp-variance-zero
:::

Bölüm 10'da Chebyshev eşitsizliği, $n$ bağımsız denemenin ortalamasına uygulanarak zayıf büyük sayılar yasasını ispatlar. Denemelerin ortalaması, 1'e yakın bir olasılıkla beklenen değere yakındır.

::: pitfall pit:exp-bounds-above-one (1'in üstündeki bir sınır hiçbir şey söylemez)
$k \le 1$ için $\frac{1}{k^2}$ sınırı en az 1'dir ve hiçbir şey söylemez. Aynı biçimde Markov sınırı da $a \le \mathbb{E}[X]$ için hiçbir şey söylemez. Ayrıca Markov eşitsizliğini kullanmadan önce $X \ge 0$ koşulunu, Chebyshev eşitsizliğini kullanmadan önce $\mathbb{E}[X^2] < \infty$ koşulunu kontrol edin.
:::

::: check chk:exp-inequalities
1. Bir öğrencinin sınavı bitirmek için gereken $T$ süresinin ortalaması 60 dakikadır. Bir öğrencinin 2 saat ya da daha fazla süreye ihtiyaç duyma olasılığını sınırlayın.
2. Bir değişkenin ortalaması 50, standart sapması 5'tir. $\mathbb{P}(40 < X < 60)$ için bir alt sınır verin.
3. Markov eşitsizliği negatif değerler alan bir değişken için neden başarısız olur? Bir örnek verin.
:::
