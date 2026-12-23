---
title: "Bağlantı: Kolmogorov-Smirnov testi"
source: content/P4-stochastic-processes/13-donsker/08-dnsk-link-p2.md
source_hash: "5d03e72e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, P2'nin kullandığı bir limit yasasını açıklar. Bölümün geri kalanı buna bağlı değildir.

## Bir ampirik dağılım fonksiyonunun en büyük farkı {#sec:dnsk-largest-gap link=P2}

$U_1, \ldots, U_n$ bağımsız ve $[0, 1]$ üzerinde düzgün dağılımlı olsun; ampirik dağılım fonksiyonu $F_n(t) = \frac1n \#\{i : U_i \le t\}$ olsun. Sabit tutulan $t$ için $n F_n(t)$ sayısı binom dağılımlıdır. Demek ki $\sqrt n (F_n(t) - t)$ dağılımda $N(0, t (1 - t))$'ye yakınsar ve bu, bir [[brownian-bridge|Brown köprüsünün]] $t$ anındaki dağılımıdır. Birkaç anda limit, köprünün vektörüdür; bu, kovaryansları $\min(s, t) - st$ olan $\mathbf{1}\{U_i \le t_j\}$ göstergelerinin vektörleri için merkezî limit teoreminden gelir. @thm:dnsk-donsker teoreminde olduğu gibi yolun bütünü yakınsar (@fig:dnsk-bridge).

$F_n$ fonksiyonunun sıçramaları vardır, dolayısıyla $C[0, 1]$'de değildir. $U_{(1)} \le \cdots \le U_{(n)}$ sıralanmış noktalar olsun ve $G_n$, $(0, 0)$'dan, $(U_{(i)}, \frac{i}{n+1})$ noktalarından ve $(1, 1)$'den geçen çokgen olsun. Hemen hemen kesin olarak $U_{(i)}$'ler farklıdır ve o zaman $\lvert F_n - G_n \rvert \le \frac1n$ olur. Demek ki $G_n$'nin limitleri aynıdır.

::: proposition prop:dnsk-empirical (Düzgün ampirik süreç) {lean="none: the proof rests on the Donsker invariance principle, which is not in Lean yet"}
$X$ bir Brown köprüsü olsun. O zaman $C[0, 1]$ üzerinde $\sqrt n (G_n(t) - t)_{0 \le t \le 1} \Rightarrow X$ olur. Buradan $D_n = \sup_t \lvert F_n(t) - t \rvert$ Kolmogorov-Smirnov istatistiği için $\sqrt n \, D_n \Rightarrow \max_t \lvert X_t \rvert$ çıkar.
:::

Birinci kısmı ispatsız olarak belirtiyoruz [@billingsley1999]. Olağan ispat, sıçramalı yolların $D[0, 1]$ uzayında çalışır. İkinci kısım dönüşüm teoreminden çıkar, çünkü $\lvert \sqrt n D_n - \max_t \sqrt n \lvert G_n(t) - t \rvert \rvert \le \frac{1}{\sqrt n}$'dir. Üstel adımlar için @thm:dnsk-donsker teoreminden gelen bir ispatı da vardır (@exr:dnsk-exponential-ks).

P2, $\mathbb{P}(\sqrt n \, D_n \le a)$'nın Kolmogorov'un $K(a)$ fonksiyonuna yakınsadığını belirtir (@eq:perm-kolmogorov). Demek ki artık $K$'nin ne olduğunu söyleyebiliriz: bir Brown köprüsünün en büyük mutlak değerinin dağılım fonksiyonu,
$$ \mathbb{P}\big(\max_{t \le 1} \lvert X_t \rvert \le a\big) = K(a) = 1 - 2 \sum_{k \ge 1} (-1)^{k-1} e^{-2 k^2 a^2} , \qquad a > 0 . $$ {#eq:dnsk-kolmogorov}
Bir taraftaki fark daha basittir. @ex:ctm-bridge gereğince $\mathbb{P}(\sqrt n \sup_t (F_n(t) - t) \ge a)$'nın limiti $e^{-2 a^2}$'dir. Büyük $a$ için ilk terim olan $2 e^{-2 a^2}$, $1 - K(a)$'nın hemen hemen tamamıdır, her bir taraf için bir tane $e^{-2 a^2}$.

::: figure fig:dnsk-bridge {fig=p4-dnsk-bridge width=1.0 panels=2}
(a) Simüle edilmiş $n = 1000$ düzgün dağılımlı nokta için $\sqrt n (F_n(t) - t)$ süreci. (b) $1000$ adımlı bir ızgara üzerinde simüle edilmiş bir Brown köprüsü. Numpy tohumu $17$'dir. Noktalı doğrular $\pm 1.358$'dedir ve köprünün bir yolu, aralarındaki şeritten $0.05$ olasılıkla çıkar.
:::

::: example ex:dnsk-quakes (Büyük depremlerin zamanları)
@ex:ppp-quiet-months örneğindeki katalogda $1990$'dan $2019$'a kadarki $30$ yılda $457$ deprem vardır. Bunlar homojen bir Poisson süreci oluşturuyorsa, sayıları verildiğinde zamanlar bağımsızdır ve $30$ yıl üzerinde düzgün dağılımlıdır (@prop:ppp-conditional). $30$ yılı $[0, 1]$'e ölçekleyin. $F_n$ ile köşegen arasındaki en büyük fark $D_n = 0.03028$'dir. Demek ki $\sqrt n \, D_n = 0.647$ ve $1 - K(0.647) = 0.80$'dir. Test, sabit hızı reddetmez. Kaydın uzun vadesine bakar. Bölüm 5'in bulduğu gibi bazı depremlerin bir gün içinde çiftler hâlinde geldiğini görmez.
:::

## Aynı verilerden parametreler {#sec:dnsk-fitted link=P2}

Limit, veriler görülmeden önce belirlenen bir dağılım için geçerlidir. Parametreleri verilere uydurursak $F_n$ yolu, kendisini izleyen bir eğriyle karşılaştırılır. O zaman sürecin, köprü olmayan başka bir limiti vardır ve en büyük farkın limit dağılımı $K$ değildir. Bu, yolların diliyle @pit:perm-ks-estimated uyarısıdır.

Go testi $5$ tohumuyla, $100$ standart normal sayıdan oluşan $20000$ örneklem çeker. Gerçek ortalama ve varyansla $\sqrt n \, D_n$, örneklemlerin $0.0428$'lik bir oranında $1.358$'in üstündedir. Örneklemin ortalaması ve varyansıyla bu oran $0.00015$'tir ve değerlerin $\%95$'i $0.894$'ün altındadır. Demek ki $K$ tablosunu kullanan bir test burada hemen hemen hiç reddetmez.
