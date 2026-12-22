---
title: Teoremi kullanmak
source: content/D12-algorithms/03-divide-conquer/04-dac-akra-examples.md
source_hash: "f7866b4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:dac-akra-bazzi teoremini kullanmak için $p$ üssünü bulun, integrali hesaplayın ve $x^p$ ile çarpın. Üs çoğu zaman $p = 1$ gibi bir tahminle bulunur ve $\varphi(p) - 1$ ifadesinin işareti, gerçek $p$ değerinin tahminin hangi yanında olduğunu söyler. $g(x) = x^c$ için integral üç duruma ayrılır ve bunlar ana teoremin üç durumudur.

::: example ex:dac-median-recurrence
Ortancaların ortancası: $T(x) = T(x/5) + T(7x/10) + x$. $p = 1$ için $\varphi(1) = \frac15 + \frac{7}{10} = \frac{9}{10} < 1$ olur ve $\varphi$ azalandır, bu yüzden $p < 1$. Sayısal bir çözüm $p \approx 0.840$ verir. O zaman
$$
\int_1^x \frac{u}{u^{p+1}} \, du = \int_1^x u^{-p} \, du = \frac{x^{1-p} - 1}{1 - p} ,
$$
ve $x^p (1 + (x^{1-p} - 1)/(1 - p)) = \Theta(x)$. Böylece $T(x) = \Theta(x)$. Bölüm 2'deki @thm:srt-linear-select teoreminin ispatı $T(n) \le Cn$ tahminini ve bir tümevarımı gerektiriyordu. Teorem mertebeyi tahmin yapmadan verir. $p$'nin kesin değeri önemli değildir, yalnızca $p < 1$ olması önemlidir.
:::

::: example ex:dac-third-recurrence
$T(x) = T(x/3) + T(2x/3) + x$. Burada $\varphi(1) = \frac13 + \frac23 = 1$, yani $p = 1$ ve
$$
\int_1^x \frac{u}{u^2} \, du = \ln x .
$$
Böylece $T(x) = \Theta(x(1 + \ln x)) = \Theta(x \log x)$. Özyineleme ağacında yapraklar $\log_3 x$ ile $\log_{3/2} x$ arasındaki derinliklerde bulunur. $\log_3 x$ derinliğine kadar olan düzeyler doludur ve her birinde iş $x$'tir, hiçbir düzeyde bundan fazla iş yoktur. Yani ağaç burada aynı mertebeyi verir. Ancak parçaları eşit olmayan çoğu indirgeme bağıntısında düzeyler bu kadar basit değildir.
:::

::: example ex:dac-master-case
Tek parça: $T(x) = aT(x/b) + x^c$, burada $a \ge 1$, $b > 1$ ve $c \ge 0$. Burada $a b^{-p} = 1$, yani $p = \log_b a$. İntegral $\int_1^x u^{c-p-1} \, du$ olur. $c < p$ ise en çok $1/(p - c)$ olur ve $T(x) = \Theta(x^p)$. $c = p$ ise $\ln x$ olur ve $T(x) = \Theta(x^p \log x)$. $c > p$ ise $(x^{c-p} - 1)/(c - p)$ olur ve $T(x) = \Theta(x^c)$. Bunlar @thm:master-theorem teoreminin üç durumudur, şimdi bütün gerçek $x$ değerleri ve bütün gerçek $c \ge 0$ değerleri için.
:::

Başka $g$ fonksiyonları için integral, ana teoremin veremeyeceği sonuçlar verir. $T(x) = 2T(x/2) + x/(1 + \ln x)$ için $p = 1$ olur ve $\int_1^x du/(u(1 + \ln u)) = \ln(1 + \ln x)$ bulunur, yani $T(x) = \Theta(x \log \log x)$.

::: pitfall pit:dac-akra-limits (Teoremin geçerli olmadığı yerler)
Teorem sabit bir $k$ parça sayısı, sabit $b_i < 1$ oranları, $a_i > 0$ katsayıları ve polinom büyümeli bir $g$ fonksiyonu ister. Şu indirgeme bağıntıları hakkında bir şey söylemez:

1. $T(n) = T(n - 1) + n$, hızlı sıralamanın en kötü durumu: $n - 1$ parçası $n$'nin sabit bir oranı değildir ve $T(n) = \Theta(n^2)$ bir toplamla bulunur.
2. $T(n) = \sqrt{n} \, T(\sqrt{n}) + n$: parça sayısı $n$ ile birlikte büyür. $S(n) = T(n)/n$ deyin; o zaman $S(n) = S(\sqrt{n}) + 1$ olur ve $T(n) = \Theta(n \log \log n)$.
3. $T(n) = 2T(n/2) + 2^n$: $g$ çok hızlı büyür. Burada kök baskın olduğu için $T(n) = \Theta(2^n)$.
4. $T(n) = 2T(n/2) - n$: $g$ negatiftir ve $T$ de negatif olabilir.
:::

::: check chk:dac-akra-examples
1. $T(x) = 2T(x/4) + \sqrt{x}$ indirgeme bağıntısını çözün.
2. $T(x) = T(x/2) + T(x/4) + T(x/8) + x$ indirgeme bağıntısını çözün.
3. $T(x) = 3T(x/3) + x \ln x$ indirgeme bağıntısını çözün.
:::
