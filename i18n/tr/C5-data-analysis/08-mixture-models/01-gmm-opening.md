---
title: "İki çeşit püskürme"
source: content/C5-data-analysis/08-mixture-models/01-gmm-opening.md
source_hash: "50e45e4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:gmm-opening içindeki bekleme sürelerini, dakika cinsinden, $x_1, \dots, x_{299}$ ile gösterin. Ortalamaları 72.31, standart sapmaları, $n$ böleniyle, 13.87'dir. Tek bir $\mathcal{N}(\mu, \sigma^2)$ normal modeli tepesini ortalamaya koyar; oysa histogramın orada bir çukuru vardır. Maksimumdaki log-olabilirliği $-1210.49$'dur.

## Gizli çeşitli bir model

Her $i$ püskürmesinin bir $z_i \in \{1, 2\}$ çeşidi vardır ve farklı püskürmelerin çeşitleri, $P(z_i = j) = \pi_j$ olmak üzere, bağımsızdır. Çeşidi $j$ olarak verildiğinde $x_i$ bekleme süresi, beklenen değeri $\mu_j$ ve varyansı $\sigma_j^2$ olan normal dağılımdadır. Toplam olasılık kuralı gereğince bekleme süresinin yoğunluğu o zaman şudur:
$$ f(x) = \pi_1 \, f(x; \mu_1, \sigma_1^2) + \pi_2 \, f(x; \mu_2, \sigma_2^2) , $$ {#eq:gmm-two}
burada $f(x; \mu, \sigma^2)$ normal yoğunluktur. Modelin beş parametresi vardır: $\pi_2 = 1 - \pi_1$ olduğundan bir ağırlık, iki beklenen değer ve iki varyans.

@eq:gmm-two modelinin 299 bekleme süresine en çok olabilirlik uyumu şudur:
$$ \pi_1 = 0.3076 , \quad \mu_1 = 54.20 , \quad \sigma_1 = 4.95 , \qquad \pi_2 = 0.6924 , \quad \mu_2 = 80.36 , \quad \sigma_2 = 7.51 . $$
Log-olabilirliği $-1157.54$'tür; bu, tek normal dağılımınkinden $52.95$ yüksektir ve bedeli üç parametre daha olmasıdır.

Çeşit, modelin bir özelliğidir ve veri onu hiçbir zaman göstermez. Azzalini ve Bowman, art arda gelen püskürmelerin bekleme sürelerinin ve püskürme sürelerinin birbirine nasıl bağlı olduğunu inceledi [@azzalini1990]; iki çeşit, bu bağımlılığın kaba bir özetidir.

## İki kolay problem ve bir zor problem

Çeşitler bilinirse problem iki normal örnekleme ayrılır ve P2'nin kestirimleri her birine uygulanır.

Parametreler bilinirse Bayes formülü, bekleme süresi verildiğinde $i$ püskürmesinin çeşit 1'den olma şansını verir:
$$ P(z_i = 1 \mid x_i) = \frac{\pi_1 \, f(x_i; \mu_1, \sigma_1^2)}{\pi_1 \, f(x_i; \mu_1, \sigma_1^2) + \pi_2 \, f(x_i; \mu_2, \sigma_2^2)} . $$
Uydurulan parametreler ve 65 dakikalık bir bekleme süresi için bu şans 0.336'dır.

Gerçek problemde ne çeşitler ne de parametreler bellidir. EM algoritması iki kolay problem arasında gidip gelir ve @sec:gmm-em kısmı her turun olabilirliği yükselttiğini ispatlar.

::: check chk:gmm-opening
1. @eq:gmm-two modelinde, uydurulan değerlerle, püskürmelerin hangi payının bekleme süresi uzun çeşittendir?
2. Beklenen değeri ve varyansı doğru olduğu hâlde, tek bir normal eğri bekleme sürelerine neden kötü uyar?
3. 54 dakikalık bir bekleme süresi, kısa çeşidin ortalamasındadır. Bunun kısa çeşitten gelme şansı 1'e eşit midir? Neden eşittir ya da neden değildir?
:::
