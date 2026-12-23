---
title: "Entropi fonksiyonu ve bir yuvarın hacmi"
source: content/D5-coding-theory/01-codes-channel/05-chan-entropy.md
source_hash: "2bc9a775"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkili simetrik kanalda $z$ gürültüsünde yaklaşık $pn$ tane 1 vardır. Yaklaşık $2^{h(p) n}$ kelimede yaklaşık $pn$ tane 1 vardır ve bu kısım bu üssü bulur.

::: definition def:chan-entropy (Entropi fonksiyonları)
Şu fonksiyona **ikili entropi fonksiyonu** (binary entropy function) denir:
$$ h(x) = -x \log_2 x - (1 - x) \log_2 (1 - x) \quad (0 \le x \le 1) , $$
burada $0 \log_2 0 = 0$'dır. Bir $q \ge 2$ tam sayısı için **q'lu entropi fonksiyonu** (q-ary entropy function) şudur:
$$ h_q(x) = x \log_q (q - 1) - x \log_q x - (1 - x) \log_q (1 - x) \quad (0 \le x \le 1) . $$
:::

::: lean def:chan-entropy
:::

Demek ki $h_2 = h$'dir ve $h(0.01) = 0.0808$, $h(0.1) = 0.4690$, $h(1/2) = 1$ olur. Mathlib doğal logaritmayı kullanır: `Real.binEntropy` $h \ln 2$'dir, `Real.qaryEntropy q` ise $h_q \ln q$'dur.

::: proposition prop:chan-entropy-increasing ($h_q$'nun biçimi)
$h_q$ fonksiyonu $[0, 1]$ üzerinde süreklidir, $h_q(0) = 0$ ve $h_q(1 - 1/q) = 1$'dir. $[0, 1 - 1/q]$ üzerinde kesin artandır, dolayısıyla bu aralığı $[0, 1]$ üzerine birebir gönderir.
:::

::: proof
Uçlardaki süreklilik, $x \to 0$ iken $x \log_q x \to 0$ olmasından gelir. $x = 1 - 1/q$'da, $h_q(x) = 1$ bulmak için tanımda $\log_q x = \log_q (q - 1) - 1$ ve $\log_q (1 - x) = -1$ yazın. $0 < x < 1$ için türevdeki $\pm 1/\ln q$ terimleri sadeleşir ve
$$ h_q'(x) = \log_q \frac{(q - 1)(1 - x)}{x} . $$
Bu, $(q - 1)(1 - x) > x$ olduğunda, yani $x < 1 - 1/q$ olduğunda pozitiftir.
:::

::: lean prop:chan-entropy-increasing
:::

@fig:chan-entropy $h_q$'yu $q = 2, 3, 4$ için çizer.

::: figure fig:chan-entropy {fig=d5-chan-entropy width=1}
$[0, 1]$ üzerinde $h_2 = h$, $h_3$ ve $h_4$ entropi fonksiyonları. Her biri $x = 1 - 1/q$'da 1 olan tepe değerine çıkar (noktalar) ve $x = 1$'de $\log_q (q - 1)$'e iner.
:::

## Bir yuvarın hacmi

::: theorem thm:chan-ball-entropy (Yuvarlar ve entropi) {lean="none: Mathlib has no estimate of the sums of binomial coefficients by the entropy function; the proof is long"}
$q \ge 2$ ve $n \ge 1$ olsun; $r$, $0 \le r \le (1 - 1/q) n$ olan bir tam sayı olsun. $x = r/n$ yazın. O zaman
$$ \frac{1}{n + 1} \, q^{h_q(x) n} \le V_q(n, r) \le q^{h_q(x) n} . $$ {#eq:chan-ball-entropy}
:::

::: proof
$x = 0$ için iki sınır da geçerlidir, çünkü $V_q(n, 0) = 1$'dir. $x > 0$ olsun. $\log_q$ almak şunu gösterir:
$$ \Bigl( \frac{x}{q - 1} \Bigr)^{r} (1 - x)^{n - r} = q^{-h_q(x) n} , $$ {#eq:chan-entropy-term}
çünkü $r = xn$ ve $n - r = (1 - x) n$'dir.

Üst sınır için $1 = (x + (1 - x))^n$ ifadesini açın ve $i \le r$ olan terimleri tutun:
$$ 1 \ge \sum_{i=0}^{r} \binom{n}{i} x^i (1 - x)^{n - i} = \sum_{i=0}^{r} \binom{n}{i} (q - 1)^i \, (1 - x)^n \Bigl( \frac{x}{(q - 1)(1 - x)} \Bigr)^{i} . $$
$x \le 1 - 1/q$ olduğu için parantezin içindeki sayı en çok 1'dir, dolayısıyla onun $i$. kuvveti en az $r$. kuvveti kadardır. @eq:chan-entropy-term gereğince her terim en az $\binom{n}{i} (q - 1)^i q^{-h_q(x) n}$'dir ve $1 \ge V_q(n, r) \, q^{-h_q(x) n}$ olur.

Alt sınır için, $T_i = \binom{n}{i} x^i (1 - x)^{n - i}$ biçimindeki $n + 1$ sayının toplamı 1'dir, dolayısıyla en büyüğü en az $1/(n + 1)$'dir. En büyüğü $T_r$'dir, çünkü
$$ \frac{T_{i+1}}{T_i} = \frac{(n - i) \, x}{(i + 1)(1 - x)} \ge 1 \iff i \le xn - 1 + x = r - 1 + x $$
ve $0 < x < 1$'dir, dolayısıyla terimler $T_r$'ye kadar yükselir ve ondan sonra düşer. @eq:chan-entropy-term gereğince
$$ V_q(n, r) \ge \binom{n}{r} (q - 1)^r = T_r \, q^{h_q(x) n} \ge \frac{1}{n + 1} \, q^{h_q(x) n} . $$
:::

$n = 100$ ve $r = 10$ için hacim $V_2(100, 10) = 1.94 \cdot 10^{13}$'tür ve @eq:chan-ball-entropy $1.3 \cdot 10^{12} \le V_2(100, 10) \le 1.3 \cdot 10^{14}$ verir. İki sınır arasındaki $n + 1$ çarpanı hacmin yanında küçüktür. Demek ki $\frac{1}{n} \log_2 V_2(n, xn)$, $h(x) - \frac{1}{n} \log_2 (n + 1)$ ile $h(x)$ arasındadır. $x = 0.1$ için bu sayı $n = 100$'de $0.4414$, $n = 1000$'de $0.4646$'dır; $h(0.1) = 0.4690$'dır (@fig:chan-ball-volume, @exr:chan-ball-entropy-limit).

::: figure fig:chan-ball-volume {fig=d5-chan-ball-volume width=1}
$n = 20, 100, 1000$ için $\frac{1}{n} \log_2 V_2(n, \lfloor xn \rfloor)$ üssü ve $h(x)$ (koyu eğri), $[0, 1/2]$ üzerinde. Eğriler $h$'nin altındadır ve $n$ büyürken ona yaklaşır.
:::

Kanal için gürültü, yaklaşık $2^{h(p) n}$ kelimelik bir kümededir. Alıcının çözebildiği bir kod, farklı kod kelimelerinin etrafındaki bu kümeleri birbirinden ayrı tutar, bu yüzden oranı en çok yaklaşık $1 - h(p)$'dir.

::: check chk:chan-entropy
1. $h(1/4)$ ve $h_3(1/3)$ değerlerini üç basamağa kadar hesaplayın.
2. @eq:chan-ball-entropy eşitsizliklerini $q = 2$, $n = 4$ ve $r = 2$ için kontrol edin.
3. Üst sınırın ispatı neden $x \le 1 - 1/q$ koşuluna ihtiyaç duyar?
:::
