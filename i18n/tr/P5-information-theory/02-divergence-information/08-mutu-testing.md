---
title: İki dağılımın testleri
source: content/P5-information-theory/02-divergence-information/08-mutu-testing.md
source_hash: "c00ad2b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fabrikada iki makine var. Biri ürünleri $p$ dağılımına göre, öbürü $q$ dağılımına göre yapıyor. Bunların birinden $n$ ürün alıyoruz ve ürünleri hangi makinenin yaptığını söylememiz gerekiyor. İki hata olanaklıdır ve çoğu zaman bunlardan biri öbüründen çok daha kötüdür. Öbür hata için sabit bir olasılığı kabul edersek bu hata ne kadar küçük olabilir?

Bir test, bir $A \subseteq \mathcal{X}^n$ kümesidir. $A$ içindeki bir kelime için “$p$”, diğer bütün kelimeler için “$q$” deriz. $p$ altındaki hata $p^n(A^c)$, $q$ altındaki hata $q^n(A)$ olur. $0 < \varepsilon < 1$ için şu tanımı yapalım:
$$ \beta_n(\varepsilon) = \min \{ q^n(A) : A \subseteq \mathcal{X}^n, \ p^n(A) \ge 1 - \varepsilon \} $$ {#eq:mutu-beta}
Bu sayı, $q$ altındaki hatanın, $p$ altındaki hata en çok $\varepsilon$ iken alabileceği en küçük değerdir.

Hangi kelimeler $A$ içinde olmalıdır? $p$ altında, $q$ altında olduğundan çok daha olası olanlar. Bu yüzden bir kelimenin önemli sayısı şudur:
$$ \ell(x^n) = \log \frac{p^n(x^n)}{q^n(x^n)} = \sum_{i=1}^n \log \frac{p(x_i)}{q(x_i)} . $$ {#eq:mutu-log-ratio}
$p$ altında bu, beklenen değeri $D(p \,\Vert\, q)$ olan $n$ bağımsız terimin toplamıdır. Bu yüzden $p$ altında $\ell(x^n)$ değerinin $n D(p \,\Vert\, q)$ yakınında olmasını bekleriz ve böyle bir kelime $q$ altında yaklaşık $2^{n D(p \,\Vert\, q)}$ kat daha az olasıdır. “Yakınında” sözü için gereken sınırlar dışında, ispatın tamamı budur.

::: theorem thm:mutu-stein (Stein lemması) {lean="none: not in Mathlib"}
$p$ ve $q$, $\mathcal{X}$ üzerinde $D = D(p \,\Vert\, q) < \infty$ koşulunu sağlayan dağılımlar olsun. $\sigma^2$, $\log \frac{p(X)}{q(X)}$ ifadesinin, $X$ değişkeninin dağılımı $p$ iken varyansı olsun. Bütün $n \ge 1$ ve $0 < \varepsilon < 1$ için şu geçerlidir:
$$ nD - \sigma \sqrt{\frac n\varepsilon} \ \le \ \log \frac1{\beta_n(\varepsilon)} \ \le \ nD + \sigma \sqrt{\frac{2n}{1 - \varepsilon}} + \log \frac2{1 - \varepsilon} . $$ {#eq:mutu-stein}
Dolayısıyla her sabit $\varepsilon$ için $-\frac1n \log \beta_n(\varepsilon) \to D(p \,\Vert\, q)$ olur. Buna **testler için Stein lemması** (Stein's lemma for tests) denir.
:::

::: proof
$X_1, \ldots, X_n$ bağımsız ve dağılımları $p$ olsun, $L = \ell(X^n)$ olsun. $D < \infty$ olduğundan $L$'nin terimleri $1$ olasılıkla sonludur. $L$'nin beklenen değeri $nD$'dir. @thm:variance-of-sum gereğince varyansı $n \sigma^2$ olur. Bu yüzden @thm:chebyshev-inequality, $s > 0$ için $\mathbb{P}(\lvert L - nD \rvert \ge s) \le n \sigma^2/s^2$ verir. $\sigma = 0$ ise $1$ olasılıkla $L = nD$ olur. Bu durumda aşağıdaki iki kısım $s = 0$ ve $t = 0$ ile geçerlidir.

*İyi bir test.* $s = \sigma \sqrt{n/\varepsilon}$ alalım ve $A$, $p^n(x^n) > 0$ ve $\ell(x^n) \ge nD - s$ koşullarını sağlayan kelimelerin kümesi olsun. O zaman $p^n(A^c) \le n \sigma^2/s^2 = \varepsilon$ olur. $x^n \in A$ için $q^n(x^n) \le 2^{-(nD - s)} p^n(x^n)$ elde ederiz. $A$ üzerinden toplayınca $q^n(A) \le 2^{-(nD - s)}$ buluruz. Bu, @eq:mutu-stein eşitsizliğinin sol yarısıdır.

*Hiçbir test çok daha iyi değildir.* $A$, $p^n(A) \ge 1 - \varepsilon$ koşulunu sağlayan herhangi bir küme olsun. $t = \sigma \sqrt{2n/(1 - \varepsilon)}$ alalım ve $B$, $p^n(x^n) > 0$ ve $\ell(x^n) \le nD + t$ koşullarını sağlayan kelimelerin kümesi olsun. O zaman $p^n(B^c) \le n \sigma^2/t^2 = \frac{1 - \varepsilon}2$ olur, dolayısıyla şunu elde ederiz:
$$ p^n(A \cap B) \ge (1 - \varepsilon) - \frac{1 - \varepsilon}2 = \frac{1 - \varepsilon}2 . $$
$B$ içindeki kelimeler için $q^n(x^n) \ge 2^{-(nD + t)} p^n(x^n)$ olur. Buradan $q^n(A) \ge q^n(A \cap B) \ge 2^{-(nD + t)} \frac{1 - \varepsilon}2$ çıkar. Bu, en iyi $A$ için de geçerlidir ve sağ yarı budur.

$n$ ile bölelim. Her iki sınır da $D$'ye yakınsar.
:::

$p = q$ için $D = \sigma = 0$ olur. Teorem o zaman $\beta_n(\varepsilon)$ değerinin küçülmediğini söyler; gerçekten de bu değer en az $1 - \varepsilon$ olur. Teorem sabit bir $\varepsilon$ içindir. $\varepsilon$, $n$ ile birlikte azalıyorsa sol sınır boş kalabilir ve üs $D$'den küçük olabilir.

::: remark rem:mutu-infinite (Sonsuz ıraksama)
$D(p \,\Vert\, q) = \infty$ olsun. O zaman en az bir $x$ harfi için $p(x) > 0 = q(x)$ olur. $A$, bu harfi içeren kelimelerin kümesi olsun. Bu küme $q$ altında hiç gerçekleşmez, dolayısıyla $q$ altındaki hata $0$ olur. $p$ altındaki hata $(1 - p(x))^n$ olur ve bu, yeterince büyük bütün $n$ değerleri için en çok $\varepsilon$ kadardır. Dolayısıyla belli bir $n$'den sonra $\beta_n(\varepsilon) = 0$ olur.
:::

@fig:mutu-stein testin neden işe yaradığını gösterir. $\frac1n \ell(X^n)$ için $p$ altındaki ve $q$ altındaki iki dağılımın beklenen değerleri $D(p \,\Vert\, q)$ ve $-D(q \,\Vert\, p)$ olur. Örnek sayısı arttıkça dağılımlar daralır ve birbirinden ayrılır.

::: figure fig:mutu-stein {fig=p5-mutu-stein width=1.0 panels=2}
$0.5$ ($p$ dağılımı) ve $0.6$ ($q$ dağılımı) paraları için ortalama log oranı $\frac1n \ell(X^n)$ değerinin dağılımları. Sol: $n = 20$. Dağılımlar büyük ölçüde örtüşür. Sağ: $n = 200$. Dağılımlar büyük ölçüde ayrılmıştır. Sağdaki yatay ölçek üç kat büyüktür. Düşey doğrular $D(p \,\Vert\, q) = 0.0294$ ve $-D(q \,\Vert\, p) = -0.0290$ beklenen değerleridir.
:::

## İki para ve bin atış

$p$ hilesiz para, $q$ ise tura olasılığı $0.6$ olan para olsun. O zaman $D(p \,\Vert\, q) = 0.02945$ ve $\sigma = \frac12 \log \frac{0.6}{0.4} = 0.2925$ olur. $n = 1000$ için ana terim $nD = 29.4$ olur, dolayısıyla $q$ altındaki hata için ilk tahmin yaklaşık $2^{-29}$ değeridir.

Kesin değer sonlu bir toplamdır. $p$ altında bütün kelimelerin olasılığı aynıdır: $2^{-n}$. Bu yüzden en iyi $A$ kümesi, $q$ altında en az olası olan $\lceil (1 - \varepsilon) 2^n \rceil$ kelimeyi alır ve bunlar en az tura içeren kelimelerdir. Program binom terimlerini kesin kesirler olarak toplar. Tablo $\log \frac1{\beta_n(\varepsilon)}$ değerini ve @thm:mutu-stein ile verilen iki sınırı gösterir.

| $n$ | $nD$ | kesin, $\varepsilon = 0.1$ | sınırlar, $\varepsilon = 0.1$ | kesin, $\varepsilon = 0.5$ | sınırlar, $\varepsilon = 0.5$ |
| --- | --- | --- | --- | --- | --- |
| $100$ | $2.9$ | $2.11$ | $-6.3$ ile $8.5$ arası | $5.51$ | $-1.2$ ile $10.8$ arası |
| $1000$ | $29.4$ | $22.50$ | $0.2$ ile $44.4$ arası | $33.47$ | $16.4$ ile $49.9$ arası |
| $5000$ | $147.2$ | $126.95$ | $81.8$ ile $179.2$ arası | $152.39$ | $118.0$ ile $190.6$ arası |

Demek ki $1000$ atışla ve $\varepsilon = 0.1$ için $q$ altındaki hata $2^{-22.5}$, yani $1.7 \cdot 10^{-7}$ olur. $\varepsilon = 0.5$ için hata $2^{-33.5}$ olur. $\varepsilon = 0.1$ için kesin değer, üç satırda $nD$'nin sırasıyla $0.8$, $6.9$ ve $20.3$ altındadır; bu, $\sqrt n$ mertebesinde bir büyümedir. $\varepsilon = 0.5$ için ise $nD$'nin yalnızca $2.6$, $4.0$ ve $5.2$ üstündedir. Dolayısıyla bir atış başına üs, $\varepsilon = 0.1$ için yavaş yakınsar: değerleri $0.0211$, $0.0225$ ve $0.0254$, limiti ise $0.0294$ olur. $\varepsilon$ değeri farkın büyüklüğünü değiştirir ama limiti değiştirmez.

## Veri işleme hızlı bir sınır verir

@eq:mutu-stein eşitsizliğinin sağ yarısına giden ikinci bir yol vardır. $a = p^n(A) \ge 1 - \varepsilon$ ve $b = q^n(A)$ olsun. @thm:mutu-divergence-processing ve @prop:mutu-divergence-chain gereğince $nD \ge d(a \,\Vert\, b)$ olur. $d(a \,\Vert\, b) \ge a \log \frac1b - h(a) \ge a \log \frac1b - 1$ olduğundan şunu elde ederiz:
$$ \log \frac1{\beta_n(\varepsilon)} \le \frac{nD + 1}{1 - \varepsilon} . $$ {#eq:mutu-weak-converse}
Bu yol iki satır sürer ve $n = 1000$ ve $\varepsilon = 0.1$ için $33.8$ verir; bu, $44.4$ değerinden daha iyidir. Ama büyük $n$ için $D$ üssünü değil, $D/(1 - \varepsilon)$ üssünü verir. $\varepsilon = 0.5$ için bu, doğru değerin iki katıdır. Bu türden bir sınıra zayıf karşıt denir, @eq:mutu-stein içindeki ise güçlüdür. Bölüm 8 aynı farkla kanallar için karşılaşır.

Ya her iki hata da eşit derecede kötüyse? O zaman iki hatadan büyük olanı için en iyi üs, $p$ ile $q$'yu aynı biçimde ele alan başka bir sayıdır. Bu sayı @exr:mutu-chernoff alıştırmasında bulunur.

::: check chk:mutu-testing
1. Bir tıbbi testte $p$ bir ölçümün sağlıklı kişiler için dağılımı, $q$ ise hasta kişiler için dağılımıdır. $\%5$ yanlış alarmı kabul ediyoruz ve olabildiğince az hastayı gözden kaçırmak istiyoruz. Üssü hangi ıraksama verir?
2. İki dağılım için $D(p \,\Vert\, q) = 0.5$ olur. $\beta_n(0.1) \approx 10^{-6}$ olması için yaklaşık kaç örnek gerekir?
3. $p = (\frac12, \frac12, 0)$ ve $q = (\frac14, \frac14, \frac12)$ olsun. $\varepsilon = 0.01$ için $\beta_n(\varepsilon)$ değerini yuvarlama farkıyla kesin olarak bulun ve @eq:mutu-stein ile karşılaştırın.
:::
