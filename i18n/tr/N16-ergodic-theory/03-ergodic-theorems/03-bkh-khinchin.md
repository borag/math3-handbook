---
title: "Büyük dönüşler"
source: content/N16-ergodic-theory/03-ergodic-theorems/03-bkh-khinchin.md
source_hash: "cf391f4c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2, ölçüsü pozitif olan bir $A$ kümesinin birçok $n$ için $T^{-n}A$ ile ölçüsü pozitif bir kümede kesiştiğini gösterir (@thm:prc-difference). $\mu(A \cap T^{-n}A)$'nın ne kadar büyük olmasını bekleyebiliriz? $A$ ile $T^{-n}A$ bağımsız olsaydı ölçü $\mu(A)^2$ olurdu. Khinchin'in teoremi, bu değere $\varepsilon$ farkıyla ve sınırlı boşluklarla ulaşıldığını söyler.

::: theorem thm:bkh-khinchin (Khinchin'in tekrarlama teoremi)
$(X, \mathcal{B}, \mu, T)$ bir sistem, $A \in \mathcal{B}$ ve $\varepsilon > 0$ olsun. Şu koşulu sağlayan $n \ge 1$ sayılarının kümesi sindetiktir:
$$ \mu(A \cap T^{-n}A) > \mu(A)^2 - \varepsilon $$ {#eq:bkh-khinchin}
:::

::: proof
$f = 1_A$ ve $U = U_T$ olsun. O zaman $\langle U^n f, f \rangle = \int 1_A(T^n x) \, 1_A(x) \, d\mu = \mu(A \cap T^{-n}A)$ olur. $M, N \ge 1$ için $B_{M,N} = \frac1N \sum_{n=M}^{M+N-1} U^n f$ olsun. @eq:bkh-uniform ve Cauchy-Schwarz eşitsizliği gereğince
$$ \Big\lvert \frac1N \sum_{n=M}^{M+N-1} \mu(A \cap T^{-n}A) - \langle Pf, f \rangle \Big\rvert = \lvert \langle B_{M,N} - Pf, f \rangle \rvert \le \lVert A_N f - Pf \rVert_2 . $$
@thm:bkh-von-neumann gereğince sağ taraf $\varepsilon$'dan küçük olacak biçimde bir $N$ seçip sabit tutabiliriz. Aynı $N$ bütün $M$ için yeter.

$\langle Pf, f \rangle$ sayısı $\lVert Pf \rVert_2^2$'dir. $1$ sabit fonksiyonu değişmezdir, dolayısıyla $\langle Pf, 1 \rangle = \langle f, P1 \rangle = \langle f, 1 \rangle = \mu(A)$ olur. Cauchy-Schwarz eşitsizliği gereğince $\mu(A)^2 = \langle Pf, 1 \rangle^2 \le \lVert Pf \rVert_2^2$'dir.

Demek ki her $M \ge 1$ için, $M \le n < M + N$ olmak üzere $\mu(A \cap T^{-n}A)$ sayılarının ortalaması $\mu(A)^2 - \varepsilon$'dan büyüktür. Bu sayıların en az biri de ondan büyüktür, dolayısıyla ardışık $N$ pozitif tam sayıdan oluşan her blok @eq:bkh-khinchin koşulunu sağlayan bir $n$ içerir.
:::

$\varepsilon$'u atıp kesin eşitsizliği koruyamayız. $(\frac12, \frac12)$'nin Bernoulli kaydırmasında $A = [1]$ olsun. O zaman $A$ ile $\sigma^{-n}A$ bağımsızdır ve her $n \ge 1$ için $\mu(A \cap \sigma^{-n}A) = \mu(A)^2$ olur.

::: example ex:bkh-golden (Altın dönme)
$\alpha = \frac{\sqrt5 - 1}{2}$ olsun ve çember üzerinde $A = [0, 0.3)$ olsun. $t$'nin en yakın tam sayıya uzaklığı için $\lVert t \rVert_{\mathbb{Z}}$ yazın. $R_\alpha^{-n}A$ yayı, bir yana doğru $\lVert n\alpha \rVert_{\mathbb{Z}}$ kadar taşınmış $A$'dır, dolayısıyla
$$ m(A \cap R_\alpha^{-n}A) = \max \big( 0, \ 0.3 - \lVert n\alpha \rVert_{\mathbb{Z}} \big) . $$
$\varepsilon = 0.01$ için @eq:bkh-khinchin koşulu $\lVert n\alpha \rVert_{\mathbb{Z}} < 0.22$'dir. Bu, $n = 3, 5, 8, 10, 11, 13, 16, 18, 21, 23, 24, \dots$ için sağlanır. $\alpha$'nın katları çemberi eşit biçimde doldurur, dolayısıyla bu $n$'lerin oranı $0.44$'tür. $n = 10^6$'ya kadar en büyük boşluk $3$'tür. @fig:bkh-khinchin, diğer dönüşlerin birçoğunun boş olduğunu ve ortalama değerin $\mu(A)^2 = 0.09$ olduğunu gösterir.
:::

::: figure fig:bkh-khinchin {fig=n16-bkh-khinchin width=0.95}
Altın dönme, $A = [0, 0.3)$ ve $1 \le n \le 60$ için $A \cap R_\alpha^{-n}A$'nın ölçüsü. $0.08$'in üstündeki çubuklar renklidir. Çizgi $\mu(A)^2 = 0.09$ düzeyindedir.
:::

İspat daha fazlasını gösterir: $\mu(A \cap T^{-n}A)$'nın ortalaması $\lVert \mathbb{E}[1_A \mid \mathcal{I}] \rVert_2^2$'ye yakınsar. Ergodik bir sistemde bu sayı $\mu(A)^2$'dir. $T$ birim dönüşüm ise $\mu(A)$'dır. Bölüm 11 aynı soruyu üç ve daha çok $A, T^{-n}A, T^{-2n}A, \dots$ kümesi için sorar ve orada ortalama ergodik teorem yalnızca ilk adımdır.

::: check chk:bkh-khinchin
1. $T$, $x \mapsto x + \frac12 \bmod 1$ ile $[0, 1)$'in iki yarısının yerlerini değiştirsin ve $A = [0, \frac12)$ olsun. $\varepsilon = \frac18$ ile @eq:bkh-khinchin hangi $n$ için sağlanır? $\mu(A \cap T^{-n}A)$'nın ortalaması nedir?
2. İspat için $A_N f \to Pf$ olması neden yetmez?
:::
