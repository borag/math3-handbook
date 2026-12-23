---
title: "Üzerinde sıfır olmayan bir doğru"
source: content/T3-analytic-number-theory/03-prime-number-theorem/03-anpt-line.md
source_hash: "bc0e75e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sigma > 1$ için $\sum \Lambda(n) n^{-s}$ serisi, @eq:ands-mu-lambda gereğince $-\frac{\zeta'(s)}{\zeta(s)}$'dir. Bu kısmın sorusu, bu fonksiyonun sola doğru ne kadar uzağa devam ettiğidir. $\zeta'$ fonksiyonu sorun çıkarmaz, ama $\zeta$'nın her sıfırı oranın bir kutbudur.

## Devam

@thm:gz-zeta-continuation gereğince $h(s) = \zeta(s) - \frac{1}{s - 1}$ fonksiyonu $\sigma > 0$ için holomorftur. 1'deki değerine ihtiyacımız var. @eq:gz-zeta-minus-pole formülü $s = 1$'de şunu verir:
$$ h(1) = \sum_{n = 1}^\infty \int_n^{n + 1} \Big( \frac1n - \frac1x \Big)\, dx = \lim_{N \to \infty} \Big( \sum_{n = 1}^N \frac1n - \log(N + 1) \Big) = \gamma , $$ {#eq:anpt-zeta-gamma}
son eşitlik @cor:euler-constant gereğincedir. Örneğin $\zeta(1.01) = 100.5779\ldots$ ve $100 + \gamma = 100.5772\ldots$'dir.

::: lemma lem:anpt-log-derivative (Doğru üzerinde logaritmik türev)
$\sigma \ge 1$ olan bütün $s$'leri içeren öyle bir açık $U$ kümesi vardır ki $\frac{\zeta'(s)}{\zeta(s)} + \frac{1}{s - 1}$, $U$ üzerinde holomorftur. $s = 1$'deki değeri $\gamma$'dır. Demek ki $-\frac{\zeta'(s)}{\zeta(s)} - \zeta(s)$ de $U$ üzerinde holomorftur ve $s = 1$'deki değeri $-2\gamma$'dır.
:::

::: proof
$g(s) = (s - 1)\, \zeta(s) = 1 + (s - 1)\, h(s)$ olsun. Bu fonksiyon $\sigma > 0$ için holomorftur. $g(1) = 1$'dir. $\sigma > 1$ için Euler çarpımı $\zeta(s) \ne 0$ verir (@prop:ands-first-series); $\sigma = 1$, $t \ne 0$ için de @thm:gz-no-zeros-line gereğince $\zeta(1 + it) \ne 0$'dır. Demek ki $g$'nin $\sigma \ge 1$ olan hiçbir sıfırı yoktur. $U$, $\sigma > 0$ ve $g(s) \ne 0$ olan bütün $s$'lerin kümesi olsun. $g$ sürekli olduğundan bu küme açıktır.

$U$ üzerinde $\frac{g'(s)}{g(s)}$ fonksiyonu holomorftur ve $s \ne 1$ için $\frac{1}{s - 1} + \frac{\zeta'(s)}{\zeta(s)}$'ye eşittir. $s = 1$'de $g'(1) = h(1) = \gamma$'dır. Son iddia, $-\frac{\zeta'(s)}{\zeta(s)} - \zeta(s) = -\frac{g'(s)}{g(s)} - h(s)$ olmasından çıkar.
:::

İspat, $U$'nun doğrunun solunda kalan parçası için bir genişlik vermez. $\lvert t \rvert$ büyüdükçe $\zeta(s)$'nin sıfırları, @fig:anpt-line içindeki gibi, doğruya gitgide yaklaşabilir. Bölüm 6, $t$'ye bağlı bir genişlik verir, Bölüm 7 de bunu $\psi(x)$ için bir hata terimine dönüştürür.

::: figure fig:anpt-line {fig=t3-anpt-line width=0.66}
$\frac{\zeta'(s)}{\zeta(s)}$ fonksiyonunun kutupları çarpı işaretlerindedir. $\sigma > 1$ için (koyu) onu seri verir. Lemma onu $\sigma = 1$ doğrusunun (kalın) ötesine, bir açık kümeye (açık renkli) devam ettirir; bu kümenin sol sınırı (kesikli) yalnızca bir taslaktır. Doğrunun üzerindeki çarpı $s = 1$'deki kutuptur, öteki çarpılar $\zeta(s)$'nin sıfırlarıdır.
:::

## Bir sıfır bir salınım yaratırdı

Lemma $\zeta(1 + it) \ne 0$ olmasını kullanır. Asal sayı teoreminin kendisi de doğru üzerinde bir sıfırı yasaklar.

::: proposition prop:anpt-converse (Karşıtı)
$\psi(x) \sim x$ olduğunu varsayın. O zaman her gerçek $t \ne 0$ için $\zeta(1 + it) \ne 0$'dır.
:::

::: proof
Burada @thm:gz-no-zeros-line teoremini kullanmıyoruz. @prop:ands-integral-formula gereğince $\sigma > 1$ için $-\frac{\zeta'(s)}{\zeta(s)} = s \int_1^\infty \psi(x)\, x^{-s - 1}\, dx$'tir. Ayrıca $s \int_1^\infty x \cdot x^{-s - 1}\, dx = \frac{s}{s - 1}$'dir. Çıkarın:
$$ \Phi(s) = -\frac{\zeta'(s)}{\zeta(s)} - \frac{s}{s - 1} = s \int_1^\infty \frac{\psi(x) - x}{x^{s + 1}}\, dx . $$ {#eq:anpt-phi}
$\varepsilon > 0$ olsun ve $x \ge X$ için $\lvert \psi(x) - x \rvert \le \varepsilon x$ olacak biçimde bir $X \ge 1$ seçin. $\sigma > 1$ için integralin $X$'e kadar olan parçasının mutlak değeri en çok $C_X = \int_1^X \lvert \psi(x) - x \rvert\, x^{-2}\, dx$'tir. Geri kalanı en çok $\varepsilon \int_X^\infty x^{-\sigma}\, dx \le \frac{\varepsilon}{\sigma - 1}$'dir. Demek ki
$$ (\sigma - 1)\, \lvert \Phi(\sigma + it) \rvert \le \lvert \sigma + it \rvert\, \big( (\sigma - 1)\, C_X + \varepsilon \big) . $$
$t$'yi sabit tutun ve $\sigma \to 1$ yapın. Sol tarafın üst limiti her $\varepsilon > 0$ için en çok $\varepsilon \lvert 1 + it \rvert$'dir, dolayısıyla $(\sigma - 1)\, \Phi(\sigma + it) \to 0$ olur.

Şimdi $t \ne 0$ olsun ve $m \ge 0$, $1 + it$'nin $\zeta$'nın sıfırı olarak katlılığı olsun. Bu nokta $\zeta$'nın bir sıfırı değilse $m = 0$ alırız. $1 + it$ yakınında $\frac{\zeta'(s)}{\zeta(s)}$ fonksiyonu, $\frac{m}{s - 1 - it}$ ile holomorf bir fonksiyonun toplamıdır ve $\frac{s}{s - 1}$ sınırlıdır. Demek ki $(\sigma - 1)\, \Phi(\sigma + it) \to -m$ olur. İki limit eşittir ve $m = 0$'dır.
:::

$1 + i\tau$ bir sıfır olsaydı asallar nasıl görünürdü? $\zeta(\bar s) = \overline{\zeta(s)}$ olduğundan $1 - i\tau$ sayısı da bir sıfır olurdu. Basit sıfırlar için $-\frac{\zeta'(s)}{\zeta(s)}$ fonksiyonunun kutupları $\frac{1}{s - 1}$, $\frac{-1}{s - 1 - i\tau}$ ve $\frac{-1}{s - 1 + i\tau}$ olurdu. $s \int_1^\infty \frac{x^{1 + i\tau}}{1 + i\tau}\, x^{-s - 1}\, dx = \frac{s}{(1 + i\tau)(s - 1 - i\tau)}$ formülü, $x$'in hangi fonksiyonunun rezidüsü 1 olan böyle bir kutbu olduğunu gösterir. Demek ki şunu beklerdik:
$$ \frac{\psi(x)}{x} \approx 1 - \frac{x^{i\tau}}{1 + i\tau} - \frac{x^{-i\tau}}{1 - i\tau} = 1 - 2 \operatorname{Re} \frac{x^{i\tau}}{1 + i\tau} . $$ {#eq:anpt-swing}
Sağ tarafın $\log x$ değişkenine göre periyodu $\frac{2\pi}{\tau}$'dur ve sağ taraf hiçbir zaman durulmaz (@fig:anpt-swing).

::: figure fig:anpt-swing {fig=t3-anpt-swing width=0.95}
$1 \le x \le 10^4$ için, $\tau = 5$ ile @eq:anpt-swing eşitliğinin fonksiyonu (kalın) ve gerçek $\frac{\psi(x)}{x}$ (ince). Dalganın genliği bütün $x$'ler için $\frac{2}{\sqrt{26}} = 0.392$'dir. Yatay eksen logaritmiktir.
:::

::: check chk:anpt-line
1. $-\frac{\zeta'(s)}{\zeta(s)}$'nin $s = 1$'deki rezidüsü nedir, katlılığı $m$ olan bir sıfırdaki rezidüsü nedir?
2. @prop:anpt-converse ispatının neresinde $t \ne 0$ olduğunu kullanıyoruz? Bu akıl yürütme $t = 0$ için ne verir?
3. Yeterince büyük $x$ için yalnızca $\lvert \psi(x) - x \rvert \le \frac{x}{10}$ olduğunu varsayın. İspat, $\lvert t \rvert < 9$ olmak üzere $1 + it$'deki bir sıfır hakkında ne söyler?
:::
