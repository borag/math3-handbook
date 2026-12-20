---
title: Vitali teoremi ve Scheffé lemması
source: content/P3-probability-theory/02-expectation-integral/05-pexp-vitali.md
source_hash: "85001ddf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzgün integrallenebilirlik, olasılıkta yakınsamayı ortalamaların yakınsamasına çeviren kesin koşuldur. Teoremden önce, ortalamada uzaklığı kesin olarak hesaplayabildiğimiz bir durum veriyoruz.

::: example ex:pexp-coin-mean (Turaların oranı ortalamada)
$\bar X_n$, hilesiz bir madenî paranın $n$ atışındaki turaların oranı olsun. P1'deki zayıf yasa, olasılıkta $\bar X_n \to \frac12$ olduğunu söyler. Değişkenler $1$ ile sınırlıdır, bu yüzden aile düzgün integrallenebilirdir. Ortalamada uzaklık $\mathbb{E}|\bar X_n - \frac12|$, binom dağılımı üzerinden toplanınca şu değerleri verir:

| $n$ | $\mathbb{E}\lvert \bar X_n - \frac12\rvert$ | sınır $\frac{1}{2\sqrt{n}}$ | $\sqrt{n} \, \mathbb{E}\lvert \bar X_n - \frac12\rvert$ |
| --- | --- | --- | --- |
| $10$ | $0.1230$ | $0.1581$ | $0.3891$ |
| $100$ | $0.0398$ | $0.0500$ | $0.3979$ |
| $1000$ | $0.0126$ | $0.0158$ | $0.3988$ |

Sınır, Lyapunov eşitsizliğinden gelir: $\mathbb{E}|\bar X_n - \frac12| \le \sqrt{\operatorname{Var}(\bar X_n)} = \frac{1}{2\sqrt{n}}$. Son sütun $\frac12 \sqrt{2/\pi} \approx 0.3989$ değerine yakınsar. Bu değer, standart normal $Z$ için $\frac12 |Z|$'nin ortalamasıdır. Burada Bölüm 7'deki merkezî limit teoremi iş başındadır.
:::

## Vitali teoremi

N6, Vitali teoremini sonlu bir ölçü uzayında ispatlar (@thm:mct-vitali). Aşağıda rastgele değişkenler için olasılıkta yakınsamayı kullanan biçimi var. $\mathbb{E}|X_n - X| \to 0$ olduğunda “$L^1$'de $X_n \to X$” yazarız. @sec:pexp-modes bu yakınsama türünü genel olarak tanımlar.

::: theorem thm:pexp-vitali (Vitali yakınsaklık teoremi)
$X_1, X_2, \ldots$ integrallenebilir rastgele değişkenler olsun ve olasılıkta $X_n \to X$ olsun. O zaman şu iki önerme denktir:

1. $(X_n)$ ailesi düzgün integrallenebilirdir;
2. $X$ integrallenebilirdir ve $\mathbb{E}|X_n - X| \to 0$.

Bunlar sağlanıyorsa $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur.
:::

::: proof
1'in 2'yi gerektirdiğini ispatlıyoruz. Karşıt yön @exr:pexp-vitali-converse alıştırmasında istenir.

Önce $X$ integrallenebilirdir. N6'daki Riesz teoremine göre (@prop:lsp-riesz-subsequence) bir $X_{n_k}$ alt dizisi hemen hemen kesin olarak $X$'e yakınsar. Fatou lemması ile $\mathbb{E}|X| \le \liminf_k \mathbb{E}|X_{n_k}| \le \sup_n \mathbb{E}|X_n|$ olur ve bu değer, @prop:pexp-ui-forms gereğince sonludur.

Sonra $\varepsilon > 0$ sabitleyin. $(X_n)$ ailesi ve tek başına $X$ düzgün integrallenebilirdir. Bu yüzden @prop:pexp-ui-forms önermesinin madde 2'si gereğince, her $n$ için ve $\mathbb{P}(A) < \delta$ olan her $A$ olayı için $\mathbb{E}[|X_n| \mathbf{1}_A] < \varepsilon$ ve $\mathbb{E}[|X| \mathbf{1}_A] < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır. $A_n = \{|X_n - X| > \varepsilon\}$ olsun. O zaman
$$ \mathbb{E}|X_n - X| \le \varepsilon + \mathbb{E}\big[|X_n - X| \mathbf{1}_{A_n}\big] \le \varepsilon + \mathbb{E}\big[|X_n| \mathbf{1}_{A_n}\big] + \mathbb{E}\big[|X| \mathbf{1}_{A_n}\big] . $$
Olasılıkta $X_n \to X$ olduğundan, yeterince büyük her $n$ için $\mathbb{P}(A_n) < \delta$ olur ve sağ taraf $3\varepsilon$'dan küçük kalır. Son olarak $|\mathbb{E}[X_n] - \mathbb{E}[X]| \le \mathbb{E}|X_n - X|$ olur.
:::

Vitali teoremi, @prop:pexp-bounded-lp-ui önermesinin madde 2'si sayesinde baskın yakınsaklık teoremini içerir ve ayrıca yalnızca olasılıkta yakınsamayı ister. Sivri uçlar için $X_n \to 0$ hemen hemen kesin olarak olur, ama $\mathbb{E}|X_n - 0| = 1$ değeri $0$'a yakınsamaz. Teorem, ailenin düzgün integrallenebilir olamayacağını söyler. Bunu @ex:pexp-ui-three-families örneğinde görmüştük. Daha küçük sivri uçlar için $\mathbb{E}|X_n| = 1/\sqrt{n} \to 0$ olur, teoremin öngördüğü gibi.

::: pitfall pit:pexp-vitali-means (Yakınsayan ortalamalar düzgün integrallenebilirlik vermez)
$\mathbb{E}[X_n] \to \mathbb{E}[X]$ ortalama yakınsaması, madde 2'deki önermeden daha zayıftır. $X_n = n \, \mathbf{1}\{U < 1/n\} - n \, \mathbf{1}\{U > 1 - 1/n\}$ olsun. O zaman her $n$ için $\mathbb{E}[X_n] = 0$ olur ve hemen hemen kesin olarak $X_n \to 0$ olur, ama $\mathbb{E}|X_n| = 2$ olur. Ters işaretli iki sivri uç ortalamada birbirini götürür. Negatif olmayan değişkenlerde bu götürme olamaz ve aşağıdaki Scheffé lemması bunu kesinleştirir.
:::

## Scheffé lemması

Negatif olmayan değişkenler için ortalamaların yakınsaması yeterlidir. Aynı yöntem yoğunluklara da uygulanır ve o zaman dağılımların yakınsamasının güçlü bir biçimini verir. İki biçime de **Scheffé lemması** (Scheffé's lemma) denir.

::: proposition prop:pexp-scheffe (Scheffé lemması)
1. $X_n \ge 0$ olsun, hemen hemen kesin olarak $X_n \to X$ olsun ve $\mathbb{E}[X_n] \to \mathbb{E}[X] < \infty$ olsun. O zaman $\mathbb{E}|X_n - X| \to 0$ olur.
2. $\mu$, bir $S$ uzayında bir ölçü olsun. $f_n$ ve $f$, $\mu$'ye göre olasılık yoğunlukları olsun ve $\mu$-hemen hemen her yerde $f_n \to f$ olsun. O zaman $\int |f_n - f| \, d\mu \to 0$ olur ve $P_n = f_n \mu$ ile $P = f \mu$ dağılımları için
$$ \sup_{A} |P_n(A) - P(A)| = \frac12 \int |f_n - f| \, d\mu \to 0 . $$ {#eq:pexp-total-variation}
:::

::: proof
1. $|x| = 2x^+ - x$ olduğundan $|X - X_n| = 2(X - X_n)^+ - (X - X_n)$ yazılır. $(X - X_n)^+$ değişkeni hemen hemen kesin olarak $0$'a yakınsar ve $0$ ile integrallenebilir olan $X$ arasında kalır. Baskın yakınsaklıkla $\mathbb{E}[(X - X_n)^+] \to 0$ olur. Varsayımdan $\mathbb{E}[X - X_n] \to 0$ da olur. Böylece $\mathbb{E}|X - X_n| \to 0$ olur.

2. İlk iddia, $(S, \mu)$ ölçü uzayında madde 1'dir ve $\int f_n \, d\mu = \int f \, d\mu = 1$ olur. İspat $\mu(S) = 1$ koşulunu kullanmadı, yalnızca $f$'nin integrallenebilir olmasını kullandı. Bir $A$ olayı için $P_n(A) - P(A) = \int_A (f_n - f) \, d\mu$ olur. Bu değer en büyük $A = \{f_n > f\}$ için olur ve o zaman $\int (f_n - f)^+ \, d\mu$ değerine eşittir. $\int (f_n - f) \, d\mu = 0$ olduğundan pozitif ve negatif kısımların integralleri eşittir ve her biri $\frac12 \int |f_n - f| \, d\mu$ olur. Aynı sınır $P(A) - P_n(A)$ için de geçerlidir.
:::

@eq:pexp-total-variation eşitliğinin sol tarafı, P1, Bölüm 12'deki gibi, $P_n$ ile $P$ arasındaki [[total-variation-distance|toplam varyasyon uzaklığıdır]]. Her olayın olasılığını aynı anda kontrol eder, bu yüzden P1'deki dağılımda yakınsaklıktan çok daha güçlüdür. Merkezî limit teoreminin verebildiği tek yakınsama olan bu daha zayıf yakınsamayı Bölüm 5 inceler.

::: example ex:pexp-scheffe-normal (İki normal dağılım)
Ortalaması $\frac1n$ ve varyansı $1$ olan normal dağılımın yoğunluğu her noktada standart normal yoğunluğa yakınsar. $\int |f_n - f| \, dx$ uzaklığı $2\big(2\Phi(\frac{1}{2n}) - 1\big)$ değerine eşittir. Burada $\Phi$, standart normal dağılım fonksiyonudur. Program bunu bu formülden ve $[-12, 12]$ üzerinde $200\,000$ hücreli orta nokta kuralıyla hesaplar. İkisi $10^{-6}$ hassasiyetle uyuşur.

| $n$ | $1$ | $2$ | $4$ | $8$ | $16$ |
| --- | --- | --- | --- | --- | --- |
| $\int \lvert f_n - f\rvert$ | $0.765850$ | $0.394825$ | $0.198953$ | $0.099671$ | $0.049860$ |

Büyük $n$ için uzaklık yaklaşık $\frac{0.8}{n}$ olur, çünkü $2\Phi'(0) \cdot 2 \cdot \frac{1}{2n} = \frac{2}{\sqrt{2\pi}} \cdot \frac1n \approx \frac{0.798}{n}$.
:::

::: example ex:pexp-scheffe-uniform (Daha uzun aralıklarda düzgün dağılımlar)
$f_n$, $[0, 1 + \frac1n]$ üzerindeki düzgün yoğunluk, $f$ ise $[0, 1]$ üzerindeki düzgün yoğunluk olsun. O zaman her $x \neq 1$ noktasında $f_n \to f$ olur. $[0, 1]$ üzerinde $f - f_n = 1 - \frac{n}{n + 1} = \frac{1}{n + 1}$ olur, $(1, 1 + \frac1n]$ üzerinde ise $f_n - f = \frac{n}{n + 1}$ olur. Böylece $\int |f_n - f| = \frac{1}{n + 1} + \frac1n \cdot \frac{n}{n + 1} = \frac{2}{n + 1}$ olur ve $A = [0, 1]$ olayı için $P(A) - P_n(A) = \frac{1}{n + 1}$ olur, yani uzaklığın yarısı.
:::

::: check chk:pexp-vitali
1. $\bar X_n$, $n$ adil atışta turaların oranı olsun ve $X_n = \bar X_n^2$ olsun. $\mathbb{E}[X_n]$ yakınsar mı, hangi değere?
2. $X_n \ge 0$ düzgün integrallenebilir olsun ve olasılıkta $X_n \to 0$ olsun. $\mathbb{E}[X_n] \to 0$ olduğunu gösterin.
3. @ex:pexp-scheffe-uniform örneğinde $n = 9$ için toplam varyasyon uzaklığını bulun.
:::
