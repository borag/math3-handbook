---
title: Yaklaşık sayma
source: content/D14-computational-complexity/07-counting-complexity/08-shrp-approximate.md
source_hash: "0918cc42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

L. J. Stockmeyer, $\mathrm{NP}$ içindeki bir kâhinin ve rastgele seçimlerin bir sayımın iyi bir yaklaşıklığı için yeterli olduğunu gösterdi [@stockmeyer1983].

Fikir, bir kümeyi rastgele denklemlerle ölçmektir. Her denklem kümenin yaklaşık yarısını eler. Küme yaklaşık $k$ denklemden sonra boşsa, yaklaşık $2^k$ elemanı vardı.

## Rastgele denklemlerle bir test

$T \subseteq \{0, 1\}^M$ bir küme olsun ve @sec:shrp-unique kısmındaki gibi $M$ bit için $k$ bağımsız rastgele denklem verilsin. $Z_k$, $T$'nin bunların hepsini sağlayan kelimelerinin sayısı olsun.

::: lemma lem:shrp-size-test (Geriye bir şey kaldı mı?) {lean="none: a variance of a sum of pairwise independent variables, for a family that Mathlib does not have"}
1. $|T| \leq \frac18 \cdot 2^k$ ise $Z_k \geq 1$ olması olasılığı en çok $\frac18$'dir.
2. $|T| \geq 8 \cdot 2^k$ ise $Z_k \geq 1$ olması olasılığı en az $\frac78$'dir.
:::

::: proof
@lem:shrp-survivor gereğince $T$'nin her kelimesi $2^{-k}$ olasılıkla sağ kalır ve iki farklı kelime için bu olaylar bağımsızdır. Demek ki $Z_k$'nin ortalaması $\mu = |T| \, 2^{-k}$'dir. Markov eşitsizliği (@thm:markov-inequality) gereğince $Z_k \geq 1$ olması olasılığı en çok $\mu$'dür. Bu, Madde 1'dir. $Z_k$'nin varyansı varyansların toplamıdır (@prop:indep-variance-pairwise) ve bunların her biri en çok $2^{-k}$'dir. Demek ki $\operatorname{Var}(Z_k) \leq \mu$ olur. @thm:chebyshev-inequality gereğince
$$ \Pr[Z_k = 0] \leq \Pr[|Z_k - \mu| \geq \mu] \leq \frac{\operatorname{Var}(Z_k)}{\mu^2} \leq \frac{1}{\mu} \leq \frac18 $$
eşitsizlikleri geçerlidir ve bu, Madde 2'yi verir.
:::

$\frac18 \cdot 2^k$ ile $8 \cdot 2^k$ arasındaki büyüklükler için lemma hiçbir şey söylemez. Demek ki test, $|T|$'yi sabit bir çarpan farkıyla bulur. Bir hile bu çarpanı küçültür. $|T|$ bir $c$ çarpanı farkıyla biliniyorsa ve $T = S^\ell$, $S$'nin $\ell$ elemanlık bütün listelerinin kümesi ise, $|T| = |S|^\ell$ olur ve $|S|$, $c^{1/\ell}$ çarpanı farkıyla bilinir.

## Stockmeyer teoremi

::: theorem thm:shrp-stockmeyer (Stockmeyer) {lean="none: Mathlib has no class of counting functions and no machines with an oracle in NP"}
$f \in \mathrm{\#P}$ olsun ve $p \geq 1$ bir polinom olsun. $\mathrm{NP}$ içinde bir kâhini olan ve uzunluğu $n$ olan her $x$ için
$$ \left( 1 - \frac{1}{p(n)} \right) f(x) \leq F \leq \left( 1 + \frac{1}{p(n)} \right) f(x) $$ {#eq:shrp-stockmeyer}
eşitsizliklerini en az $1 - 2^{-n}$ olasılıkla sağlayan bir $F$ rasyonel sayısını hesaplayan, polinom zamanlı olasılıksal bir makine vardır.
:::

::: proof
$m = q(n)$ sertifikaların uzunluğu olsun. $m \geq 1$ kabul edebiliriz, çünkü her sertifikanın önüne $0$ harfini koyabiliriz. $B \in \mathrm{P}$, $f$'nin kümesi olsun ve $S = \{y \in \{0, 1\}^m : \langle x, y \rangle \in B\}$ olsun. Böylece $f(x) = |S|$ olur. $p(n)$ yerine $p$ yazın.

*Sıfır.* Makine $S$'nin boş olup olmadığını sorar. Boşsa makine $F = 0$ cevabını verir ve bu kesindir. Bundan sonra $|S| \geq 1$'dir.

*Testler.* $\ell = 12 p$, $M = m \ell$ ve $T = S^\ell \subseteq \{0, 1\}^M$ olsun. Makine her $k \in \{1, \dots, M + 3\}$ için $t = 4 (M + 3 + n)$ bağımsız test yapar. Bir testte $M$ bit için $k$ rastgele denklem seçer ve $T$'nin en az bir kelimesinin bunları sağlayıp sağlamadığını sorar. Bu, $\mathrm{NP}$ içindeki bir kümeye sorulan bir sorudur, çünkü sertifika kelimenin kendisidir. Soru $x$'i, $1^{\ell}$ kelimesini ve $k (M + 1)$ bit olan denklemleri içerir.

*Oylar.* $|T| \geq 8 \cdot 2^k$ ise $k$'ye *düşük*, $|T| \leq \frac18 \cdot 2^k$ ise *yüksek* deriz. Düşük bir $k$ için bir test en çok $\frac18$ olasılıkla “hayır” der, yüksek bir $k$ için ise en çok $\frac18$ olasılıkla “evet” der. @thm:hoeffding gereğince, $t$ testin en az yarısının yanlış olması olasılığı en çok şudur:
$$ \exp \left( - \frac{2 (\frac38 t)^2}{t} \right) = \exp \left( - \frac{9 t}{32} \right) = \exp \left( - \frac98 (M + 3 + n) \right) . $$
$k$'nin $M + 3$ değeri vardır ve $M + 3 \leq \exp(M + 3)$'tür. Demek ki çoğunluk, en az $1 - 2^{-n}$ olasılıkla, bütün düşük ve bütün yüksek $k$'ler için aynı anda doğrudur. Bundan sonra bunu kabul ederiz.

*İlk “hayır”.* $k^*$, “evet” için çoğunluk bulunmayan en küçük $k$ olsun. Böyle bir $k$ vardır: $|T| \leq 2^M$ olduğundan $k = M + 3$ yüksektir. $k^*$ sayısı düşük değildir, dolayısıyla $|T| < 8 \cdot 2^{k^*}$ olur. $k^* \geq 2$ ise $k^* - 1$ yüksek değildir, dolayısıyla $|T| > \frac{1}{16} \cdot 2^{k^*}$ olur. $k^* = 1$ için bu, $|T| \geq 1$ olduğu için doğrudur.

*Kök.* $R = 2^{k^* / \ell}$ olsun. İki sınırda $\ell$. dereceden kök alırız ve şunu elde ederiz:
$$ 2^{-3/\ell} \, |S| < R < 2^{4/\ell} \, |S| . $$ {#eq:shrp-root}
$0 \leq t \leq 1$ için $2^t \leq 1 + t$ olduğundan sağdaki çarpan en çok $1 + \frac{1}{3p}$'dir. $t \geq 0$ için $2^{-t} \geq 1 - t$ olduğundan da $2^{-3/\ell} = 2^{-1/(4p)} \geq 1 - \frac{1}{4p}$ olur.

*Yuvarlama.* $j$, $2^j \geq 2p$ olan en küçük sayı olsun ve $F$, $2^{-j}$'nin $F^\ell \geq 2^{k^*}$ koşulunu sağlayan en küçük katı olsun. Polinom uzunluktaki tam sayılarla bir ikili arama onu bulur. $R \geq 1$ olduğundan $R \leq F \leq R + \frac{1}{2p} \leq (1 + \frac{1}{2p}) R$ olur. Demek ki
$$ F \leq \left( 1 + \frac{1}{2p} \right) \left( 1 + \frac{1}{3p} \right) |S| \leq \left( 1 + \frac{1}{p} \right) |S| , \qquad F \geq \left( 1 - \frac{1}{4p} \right) |S| . $$
:::

::: example ex:shrp-stockmeyer (1000 elemanlı bir küme)
$|S| = 1000$ olsun. $\ell = 1$ için $k \leq 6$ değerleri düşüktür, çünkü $8 \cdot 2^6 = 512$'dir; $k \geq 13$ değerleri ise yüksektir, çünkü $\frac18 \cdot 2^{13} = 1024$'tür. Demek ki $k^*$, $7$ ile $13$ arasında, $R$ ise $128$ ile $8192$ arasındadır.

$\ell = 120$ için $\log |T| \approx 1195.9$'dur. $k \leq 1192$ değerleri düşük, $k \geq 1199$ değerleri yüksektir. Demek ki $1193 \leq k^* \leq 1199$ olur ve $R$, $983$ ile $1019$ arasındadır. Bu, $|S|$'den en çok $\%2$ sapar.
:::

## Üçüncü düzey

Rastgele seçimlerin yerine bir niceleyici denklemleri seçebilir ve ikinci bir niceleyici onları denetleyebilir. $\Sigma_2^p$ içinde bir kâhini olan, polinom zamanlı deterministik bir makine her $x$ için @eq:shrp-stockmeyer eşitsizliklerini sağlayan bir $F$ sayısı bulur. İspatı @exr:shrp-third-level alıştırmasıdır. Demek ki yaklaşık sayma üçüncü düzeye aittir.

@fig:shrp-scale, $\Delta_3^p = \mathrm{P}^{\Sigma_2^p}$ ile, saymanın iki yolunu karşılaştırır.

::: figure fig:shrp-scale {fig=d14-shrp-scale width=0.95}
Soldan sağa, her biri bir sonrakinin içinde olan sınıflar. $\Delta_3^p$'nin gücüne sahip bir makine yaklaşık olarak sayar. Kesin sayımlar, bütün hiyerarşiyi içeren $\mathrm{P}^{\mathrm{\#P}}$'nin kâhinidir.
:::

Resimdeki son kapsama, $\mathrm{P}^{\mathrm{\#P}} = \mathrm{P}^{\mathrm{PP}}$ (@exr:shrp-pp-oracle) ve $\mathrm{PP} \subseteq \mathrm{PSPACE}$ (@prop:bppr-pp) olduğu için geçerlidir.

::: check chk:shrp-approximate
1. Makine neden öbür bütün adımlardan önce $S$'nin boş olup olmadığını sorar? İspatın hangi adımı $|S| \geq 1$ olmasını kullanır?
2. $p = 1$, $m = 5$ ve $n = 10$ olsun. $\ell$, $M$ ve $t$ nedir ve makine $k$'nin kaç değeri için test yapar?
3. $|T|$'yi $8$ çarpanı farkıyla bildiğimizi ve $\ell = 1$ kullandığımızı varsayalım. O zaman $|S|$'yi hangi çarpan farkıyla biliriz, $\ell = 3$ için hangi çarpan farkıyla biliriz?
:::
