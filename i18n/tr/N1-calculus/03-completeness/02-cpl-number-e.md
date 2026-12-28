---
title: e sayısı
source: content/N1-calculus/03-completeness/02-cpl-number-e.md
source_hash: "b5b40465"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir birim parayı yılda $\%100$ faiz veren bir bankaya yatırın. Banka faizi yılın sonunda bir kez eklerse 2 birim paranız olur. Faizin yarısını altı ay sonra, öbür yarısını yılın sonunda eklerse $(1 + \tfrac12)^2 = 2.25$ birim paranız olur. $n$ eşit ödemeyle paranız şu kadar olur:
$$ e_n = \Bigl( 1 + \frac{1}{n} \Bigr)^n . $$
Ödeme sayısı arttıkça para artar: $e_4 = 2.4414$, $e_{12} = 2.6130$, $e_{365} = 2.7146$. Para sınırsız mı büyür, yoksa bir değere mi yaklaşır? Bu sorunun ünlü bir cevabı var ve monoton yakınsaklık teoremi onu ispatlar.

## İki monoton dizi

$n$ büyüdükçe her $1 + 1/n$ çarpanı 1'e yaklaşır, ama çarpan sayısı da artar. Bu iki etki zıt yönde çeker, bu yüzden limitlerin cebiri burada bir şey söylemez. $e_n$ dizisini ikinci bir dizi ile karşılaştırırız:
$$ f_n = \Bigl( 1 + \frac{1}{n} \Bigr)^{n+1} = e_n \Bigl( 1 + \frac{1}{n} \Bigr) . $$
İkisi için de araç, F1, Bölüm 7'deki Bernoulli eşitsizliğidir: $x \ge -1$ ve her $m \ge 1$ tam sayısı için $(1 + x)^m \ge 1 + mx$ olur. $x \ne 0$ ve $m \ge 2$ ise eşitsizlik kesindir.

::: proposition prop:e-limit-exists (e limiti vardır)
$e_n = (1 + 1/n)^n$ dizisi kesin artandır, $f_n = (1 + 1/n)^{n+1}$ dizisi kesin azalandır ve her $n$ için $e_n < f_n$ olur. İki dizi de yakınsar ve aynı limite sahiptir.
:::

::: proof
$e_n$ için, iki terimin oranını tek bir üsle yazalım:
$$ \frac{e_{n+1}}{e_n} = \Bigl( \frac{n+2}{n+1} \Bigr)^{n+1} \Bigl( \frac{n}{n+1} \Bigr)^{n} = \Bigl( \frac{n(n+2)}{(n+1)^2} \Bigr)^{n+1} \frac{n+1}{n} = \Bigl( 1 - \frac{1}{(n+1)^2} \Bigr)^{n+1} \frac{n+1}{n} . $$
$x = -1/(n+1)^2$ ve $m = n + 1 \ge 2$ ile Bernoulli eşitsizliği şunu verir:
$$ \frac{e_{n+1}}{e_n} > \Bigl( 1 - \frac{1}{n+1} \Bigr) \frac{n+1}{n} = \frac{n}{n+1} \cdot \frac{n+1}{n} = 1 . $$
$f_n$ için $n \ge 2$ alalım ve aynısını $f_{n-1}$ ile $f_n$ için yapalım:
$$ \frac{f_{n-1}}{f_n} = \Bigl( \frac{n}{n-1} \Bigr)^{n} \Bigl( \frac{n}{n+1} \Bigr)^{n+1} = \Bigl( \frac{n^2}{n^2 - 1} \Bigr)^{n} \frac{n}{n+1} = \Bigl( 1 + \frac{1}{n^2 - 1} \Bigr)^{n} \frac{n}{n+1} . $$
Bernoulli eşitsizliği ve sonra $n/(n^2 - 1) > n/n^2 = 1/n$ eşitsizliği şunu verir:
$$ \frac{f_{n-1}}{f_n} > \Bigl( 1 + \frac{n}{n^2 - 1} \Bigr) \frac{n}{n+1} > \Bigl( 1 + \frac{1}{n} \Bigr) \frac{n}{n+1} = 1 . $$
Demek ki $e_1 < e_2 < \dots$ ve $f_1 > f_2 > \dots$ olur. Ayrıca $e_n < e_n (1 + 1/n) = f_n$ olur. Birlikte, her $n$ için $2 = e_1 \le e_n < f_n \le f_1 = 4$ elde edilir. @thm:monotone-convergence gereğince $(e_n)$ dizisi artan ve 4 ile üstten sınırlı olduğu için yakınsar. O zaman $f_n = e_n (1 + 1/n)$ dizisi de @thm:limit-algebra gereğince aynı limite yakınsar.
:::

::: lean prop:e-limit-exists
:::

::: definition def:euler-number (Euler sayısı)
Şu limite **Euler sayısı** (Euler's number) denir:
$$ e = \lim_{n \to \infty} \Bigl( 1 + \frac{1}{n} \Bigr)^n . $$
:::

::: lean def:euler-number
:::

Böylece banka hesabı bir değere yaklaşır: hiçbir ödeme sayısı $e \approx 2.71828$ değerinden fazla para vermez. @fig:cpl-e-sequence, iki dizinin $e$'ye iki yandan yaklaştığını gösteriyor.

::: figure fig:cpl-e-sequence {fig=n1-e-sequence width=1}
$n = 1, \dots, 30$ için $e_n = (1 + 1/n)^n$ (dolu noktalar) ve $f_n = (1 + 1/n)^{n+1}$ (boş noktalar) dizileri. Birincisi 2'den artar, ikincisi 4'ten azalır ve ikisi de $e$'ye (kesikli doğru) yakınsar. $f_n - e_n = e_n / n$ farkı $1/n$ gibi küçülür.
:::

## Hesaplanabilen sınırlar

Artan bir dizi limitinin altında, azalan bir dizi limitinin üstünde kalır. İki dizi de kesin monoton olduğu için şu sağlanır:
$$ e_n < e < f_n \quad \text{şu değerlerin her biri için: } n . $$ {#eq:cpl-e-bounds}
Bu, hesaplanabilen bir sınır çiftidir. $n \ge 6$ için aralarındaki fark $f_n - e_n = e_n / n < 3/n$ olur, çünkü o zaman $e_n < f_n \le f_6 < 3$ olur.

| $n$ | $e_n$ | $f_n$ | $f_n - e_n$ |
| --- | --- | --- | --- |
| 1 | 2 | 4 | 2 |
| 10 | 2.59374 | 2.85312 | 0.25937 |
| 100 | 2.70481 | 2.73186 | 0.02705 |
| 1000 | 2.71692 | 2.71964 | 0.00272 |
| $10^6$ | 2.7182805 | 2.7182832 | 0.0000027 |

@eq:cpl-e-bounds ile verilen sınırlar $n = 1000$ ile $2.71692 < e < 2.71964$ sonucunu verir. Yani $e = 2.71\dots$ olur ve iki ondalık basamak doğrudur. Yakınsama yavaştır: her yeni ondalık basamak için $n$'yi 10 ile çarpmak gerekir. Bölüm 16 şunu ispatlar:
$$ e = \sum_{k=0}^{\infty} \frac{1}{k!} = 1 + 1 + \frac{1}{2} + \frac{1}{6} + \frac{1}{24} + \dots , $$
ve bu seri 14 terimle on ondalık basamak verir. Bölüm 4 bu seriyi zaten yakınsak bir seri örneği olarak kullanır.

::: remark rem:cpl-e-closed-form (Kullanmadıklarımız)
Üstel fonksiyonun ya da logaritmanın hiçbir özelliğini kullanmadık. $e$ sayısı burada bir limit olarak tanımlanır ve varlığı tamlığa dayanır. Sonraki bölümler $\exp$ ve $\ln$ fonksiyonlarını tanımlar ve $e = \exp(1)$ olduğunu, ayrıca her gerçek $x$ için $(1 + x/n)^n \to e^x$ olduğunu ispatlar. @exr:cpl-e-variants şimdilik bazı özel durumları ele alır.
:::

::: check chk:cpl-number-e
1. $e_2$, $e_3$, $f_2$ ve $f_3$ değerlerini kesir olarak hesaplayın ve $e_2 < e_3 < f_3 < f_2$ olduğunu kontrol edin.
2. Hangi $n$ için $f_n - e_n < 3/n$ sınırı $10^{-4}$'ten küçük olur?
3. $(f_n)$ dizisinin azalan olduğunun ispatı neden $n \ge 2$ koşulunu gerektirir?
:::
