---
title: "Sendromlar ve anahtar denklem"
source: content/D5-coding-theory/08-berlekamp-welch/03-bwd-syndromes.md
source_hash: "09df1221"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 2.5'teki sendrom yalnızca hataya bağlıdır ve yalnızca $n - k$ harfi vardır. Sonraki üç kısmın çözücüleri ondan yola çıkar.

Buradan Kısım 8.6'ya kadar kod, $n = q - 1$, $1 \le k < n$ ve $\mathbb{F}_q^\times$ grubunun bir $\alpha$ üreteciyle, @thm:rsb-cyclic-rs teoremindeki devirli $\operatorname{RS}_q[n, k]$ kodudur. Konumlar 0'dan $n - 1$'e kadar numaralanır ve kod kelimeleri, $1 \le j \le n - k$ için $c(\alpha^j) = 0$ olan kelimelerdir. $t \ge 1$ olduğunu varsayarız.

## Hataların kuvvet toplamları

$y = c + e$ olsun; burada $e$'nin sıfırdan farklı harfleri, $i_1, \dots, i_w$ konumlarındaki $Y_1, \dots, Y_w$'dir. $X_l = \alpha^{i_l}$'ye bir hatanın yeri, $Y_l$'ye değeri deriz. Yerler birbirinden farklıdır ve 0 değildir. Sendromlar şunlardır:
$$ S_j = y(\alpha^j) = e(\alpha^j) = \sum_{l=1}^{w} Y_l X_l^j \qquad (1 \le j \le 2t) . $$ {#eq:bwd-syndromes}
Alıcı sol tarafı bilir ve $X_l$'leri ve $Y_l$'leri ister. Denklemler $X_l$'lere göre doğrusal değildir, ama doğru sıfırları olan bir polinom yine işe yarar.

::: definition def:bwd-error-locator (Hata yeri polinomu)
$e$'nin **hata yeri polinomu** (error locator polynomial) $\Lambda(x) = \prod_{l=1}^{w} (1 - X_l x) = 1 + \Lambda_1 x + \dots + \Lambda_w x^w$'dir.
:::

::: lean def:bwd-error-locator
:::

Sıfırları $X_l^{-1}$ tersleridir ve her biri basit bir sıfırdır. $w = 0$ için $\Lambda = 1$'dir.

::: definition def:bwd-error-evaluator (Hata değeri polinomu)
$e$'nin **hata değeri polinomu** (error evaluator polynomial) $\Omega(x) = \sum_{l=1}^{w} Y_l X_l \prod_{m \ne l} (1 - X_m x)$'tir.
:::

::: lean def:bwd-error-evaluator
:::

Derecesi $w$'den küçüktür ve $w = 0$ için $\Omega = 0$'dır. Sendromlar $S(x) = S_1 + S_2 x + \dots + S_{2t} x^{2t - 1}$'in katsayılarıdır.

::: definition def:bwd-key-equation (Anahtar denklem)
$S$ için **anahtar denklem** (key equation), $\mathbb{F}_q$ üzerinde şu koşulları sağlayan $A \ne 0$ ve $B$ polinomlarını ister:
$$ A(x) S(x) \equiv B(x) \pmod{x^{2t}} , \qquad \deg A \le t , \quad \deg B < t . $$ {#eq:bwd-key}
:::

::: lean def:bwd-key-equation
:::

::: theorem thm:bwd-key-equation (Anahtar denklem sağlanır) {lean="none: needs the syndromes as power series and the coprimality of the locator and the evaluator; the proof is long"}
Her $e$ hatası için $\Lambda S \equiv \Omega \pmod{x^{2t}}$ ve $\gcd(\Lambda, \Omega) = 1$'dir. $w \le t$ ise $(\Lambda, \Omega)$ anahtar denklemin bir çözümüdür.
:::

::: proof
@eq:bwd-syndromes gereğince $S(x) = \sum_{l=1}^{w} Y_l X_l \sum_{j=0}^{2t-1} (X_l x)^j$'dir. Geometrik toplam $(1 - X_l x) \sum_{j=0}^{2t-1} (X_l x)^j = 1 - (X_l x)^{2t} \equiv 1 \pmod{x^{2t}}$ koşulunu sağlar. Demek ki $\Lambda$'nın $l$ numaralı terimle çarpımı $Y_l X_l \prod_{m \ne l} (1 - X_m x)$'e denktir. Bunların toplamı $\Omega$'dır.

$\Lambda$ ile $\Omega$'nın pozitif dereceli bir ortak çarpanının, $\Lambda$ doğrusal çarpanların çarpımı olduğu için, bir $X_l^{-1}$ sıfırı olurdu. Ama
$$ \Omega(X_l^{-1}) = Y_l X_l \prod_{m \ne l} (1 - X_m X_l^{-1}) \ne 0 , $$ {#eq:bwd-omega-value}
çünkü $Y_l \ne 0$ ve yerler birbirinden farklıdır. $w = 0$ için 1 ile 0'ın en büyük ortak böleni 1'dir. Dereceler için $\deg \Lambda = w \le t$'dir ve $\deg \Omega < w$ ya da $\Omega = 0$'dır.
:::

$w \le t$ için kongrüansta, $w < j \le 2t$ olmak üzere, $x^{j-1}$'in katsayılarını karşılaştırın. Sağda bunlar 0'dır, dolayısıyla
$$ S_j + \Lambda_1 S_{j-1} + \dots + \Lambda_w S_{j-w} = 0 \qquad (w < j \le 2t) . $$ {#eq:bwd-recurrence}
Demek ki sendromlar, katsayıları $\Lambda$'nınkiler olan doğrusal bir indirgeme bağıntısı sağlar.

::: example ex:bwd-key (Yeniden Kısım 8.2'deki kelime)
$q = 7$, $\alpha = 3$ ve $k = 2$ olsun, dolayısıyla $t = 2$'dir. @ex:bwd-welch örneğinde hatalar, 1 konumunda $Y_1 = 6 - 5 = 1$ ve 4 konumunda $Y_2 = 2 - 6 = 3$'tür. Yerler $X_1 = 3$ ve $X_2 = 3^4 = 4$'tür. Alınan kelime $S_1, \dots, S_4 = 1, 1, 2, 2$ verir. İki polinom $\Lambda = (1 - 3x)(1 - 4x) = 1 + 5x^2$ ve $\Omega = 3(1 - 4x) + 12(1 - 3x) = 1 + x$'tir. $S\Lambda$ çarpımı $(1 + x + 2x^2 + 2x^3)(1 + 5x^2) \equiv 1 + x + 7x^2 + 7x^3 = 1 + x \pmod{x^4}$'tür.
:::

## Newton özdeşlikleri ve başka çarpanlar

Her ikili kodda olduğu gibi (Kısım 8.7) bütün hata değerlerinin 1 olduğunu varsayın. O zaman $S_j$, $p_j(X_1, \dots, X_w)$ kuvvet toplamıdır ve $e_m$ temel simetrik polinomlar olmak üzere $\Lambda_m = (-1)^m e_m(X_1, \dots, X_w)$'dir. [[newton-identities|Newton özdeşlikleri]] (@prop:splf-newton-identities), $m > w$ için $\Lambda_m = 0$ olmak üzere, $1 \le m \le 2t$ için $S_m + \Lambda_1 S_{m-1} + \dots + \Lambda_{m-1} S_1 = -m \Lambda_m$ olduğunu söyler. Sol taraf, $\Lambda S$'de $x^{m-1}$'in katsayısı, sağ taraf ise $-\Lambda'$ içindeki katsayısıdır. Demek ki bu durumda anahtar denklem Newton özdeşliklerinin bir listesidir ve $\Omega = -\Lambda'$'dür.

Bir GRS kodunun, elemanları $u_i \alpha_i^j$ olan bir parite denetim matrisi vardır (@thm:rsb-grs-dual). Sendromları $0 \le j < n - k$ için $\sum_i u_i e_i \alpha_i^j$'dir. Bunlar, $Y_l X_l$ yerine $u_i e_i$ ve $X_l$ yerine $\alpha_i$ ile, @eq:bwd-syndromes ile aynı biçimdedir. Hiçbir nokta 0 değilse bu kısımdaki her şey doğru kalır.

::: check chk:bwd-syndromes
1. $2t$ sendromun hepsi 0'dır ve $w \le t$'dir. $e$ hakkında ne biliyorsunuz?
2. $\mathbb{F}_7$ üzerinde $t = 2$ ile, $X_1 = 2$ ve $Y_1 = 4$ olan bir hata için $\Lambda$, $\Omega$ ve $S$'yi hesaplayın.
3. $w < t$ ise $(x\Lambda, x\Omega)$ anahtar denklemin bir çözümü müdür?
:::
