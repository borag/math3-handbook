---
title: Lévy yukarı doğru teoremi
source: content/P3-probability-theory/11-martingale-convergence/05-mconv-levy-upward.md
source_hash: "e20c73ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U$, $[0, 1)$ üzerinde düzgün dağılımlı olsun. $\mathcal{D}_n$, $[j 2^{-n}, (j + 1) 2^{-n})$ biçimindeki $2^n$ dyadik aralığın σ-cebiri olsun. Böylece $\mathcal{D}_n$, $U$'nun ilk $n$ ikili basamağını tutar. İntegrallenebilir bir $f$ için $\mathbb{E}[f(U) \mid \mathcal{D}_n]$ kestirimi, $f$'nin $U$'yu içeren $2^{-n}$ uzunluklu dyadik aralık üzerindeki ortalamasıdır. $f(u) = u^2$ ve $U = 0.7$ alın. Go fonksiyonu `DyadicMean` şu ortalamaları verir:

| $n$ | $0$ | $1$ | $2$ | $4$ | $8$ |
|---|---|---|---|---|---|
| $u^2$'nin ortalaması | $0.333333$ | $0.583333$ | $0.395833$ | $0.516927$ | $0.491643$ |

Ortalamalar $f(0.7) = 0.49$ değerine yaklaşır. $f = 1_{[0, 1/3)}$ için ortalama, $[0, \frac13)$ içindeki aralıklarda $1$, $[\frac13, 1)$ içindeki aralıklarda $0$ olur. $\frac13$ bir dyadik sayı olmadığından, $\frac13$'den farklı her $u$, yeterince büyük her $n$ için bu aralıklardan birinde yer alır. Bu yüzden ortalamalar $f(u)$'ya yakınsar. @fig:mconv-levy-upward her iki etkiyi gösteriyor. Kestirimler kapalı bir martingal oluşturur ve teorem bu martingalin nereye yakınsadığını söyler.

::: figure fig:mconv-levy-upward {fig=p3-mconv-levy-upward width=1.0 panels=2}
$f = 1_{[0, 1/3)}$ fonksiyonunun dyadik ortalamaları. (a) $f$ ve onun $4$, $16$ ve $64$ aralık üzerindeki ortalamaları. Yalnızca $\frac13$'i içeren aralığın değeri $0$ ile $1$ arasındadır. (b) numpy tohumu $4$ ile üretilen yirmi düzgün $U$ noktası için $\mathbb{E}[f(U) \mid \mathcal{D}_n]$ değerinin $n$'ye göre grafiği. Her yol $0$ ya da $1$'e ulaşır ve orada kalır.
:::

::: theorem thm:mconv-levy-upward (Lévy yukarı doğru teoremi)
$X$ integrallenebilir olsun, $(\mathcal{F}_n)$ bir filtrasyon olsun ve $\mathcal{F}_\infty = \sigma\big(\bigcup_n \mathcal{F}_n\big)$ olsun. O zaman
$$ \mathbb{E}[X \mid \mathcal{F}_n] \to \mathbb{E}[X \mid \mathcal{F}_\infty] \qquad \text{hemen hemen kesin olarak ve şu uzayda: } L^1 . $$
:::

::: proof
$X = X^+ - X^-$ yazın ve iddiayı her parça için ispatlayın. Öyleyse $X \ge 0$ olsun. $X_n = \mathbb{E}[X \mid \mathcal{F}_n]$ martingali $X$ ile kapalıdır. Bu yüzden @thm:mconv-ui gereğince, bir $X_\infty$ limitine hemen hemen kesin olarak ve $L^1$ içinde yakınsar. Her $X_n$, $\mathcal{F}_\infty$-ölçülebilirdir, dolayısıyla $X_\infty$ da $\mathcal{F}_\infty$-ölçülebilirdir. $n$'yi ve $A \in \mathcal{F}_n$ kümesini sabitleyin. @thm:mconv-ui ispatındaki gibi, $L^1$ içindeki yakınsama şunu verir:
$$ \mathbb{E}[X_\infty ; A] = \mathbb{E}[X_n ; A] = \mathbb{E}[X ; A] . $$
Demek ki $A \mapsto \mathbb{E}[X_\infty ; A]$ ve $A \mapsto \mathbb{E}[X ; A]$ sonlu ölçüleri $\bigcup_n \mathcal{F}_n$ üzerinde aynıdır. Bu sınıf $\Omega$'yı içerir ve $\mathcal{F}_n$ artan olduğundan bir π-sistemidir. π-λ teoremi (N6, @thm:salg-pi-lambda) gereğince iki ölçü $\mathcal{F}_\infty$ üzerinde de aynıdır. Dolayısıyla $X_\infty = \mathbb{E}[X \mid \mathcal{F}_\infty]$.
:::

Bu teoremin **Lévy yukarı doğru teoremi** (Lévy's upward theorem) adı, artan σ-cebirlere gönderme yapar. @sec:mconv-backward azalan olanları ele alır. $X$, $\mathcal{F}_\infty$-ölçülebilir ise limit $X$'in kendisidir: yeterli bilgiyle kestirimler kesin hâle gelir.

::: proposition prop:mconv-dyadic (Dyadik ortalamalar yakınsar)
$f$, $[0, 1)$ üzerinde integrallenebilir olsun ve $f_n(u)$, $f$'nin $u$'yu içeren $2^{-n}$ uzunluklu dyadik aralık üzerindeki ortalaması olsun. O zaman hemen hemen her $u$ için $f_n(u) \to f(u)$ olur ve $\int_0^1 \lvert f_n - f \rvert \, du \to 0$ olur. $f \in L^2$ ise ayrıca $\int_0^1 (f_n - f)^2 \, du \to 0$ olur.
:::

::: proof
$\big([0, 1), \text{Lebesgue}\big)$ üzerinde ve $U(u) = u$ için $f_n = \mathbb{E}[f \mid \mathcal{D}_n]$ olur. $[0, 1)$ içindeki her açık aralık, dyadik aralıkların sayılabilir bir birleşimidir. Bu yüzden $\sigma\big(\bigcup_n \mathcal{D}_n\big)$ Borel σ-cebiridir ve $f$ bu cebire göre ölçülebilirdir. @thm:mconv-levy-upward ilk iki iddiayı verir. $f \in L^2$ için $(f_n)$, $L^2$ içinde sınırlıdır (@sec:mconv-ui). Bu yüzden @prop:mconv-lp gereğince $L^2$ içinde yakınsar ve limit yine $f$'dir.
:::

Bu, Lebesgue türev teoreminin (N6, @thm:ldiff-lebesgue-differentiation) dyadik bir biçimidir. O teorem, dyadik aralıklar yerine $u$ çevresindeki tüm aralıkları kullanır. Bu sonuç, Bölüm 9'un verdiği sözü tutar: Bölüm 9'un açılışındaki tabloda yer alan hata, yalnızca $X(\omega) = \omega + \frac12 \sin(4\pi\omega)$ için değil, her $X \in L^2$ için $0$'a yakınsar. Teorem hızı hakkında bir şey söylemez. O tablo, pürüzsüz bir $X$ için $k = 4$'ten itibaren $1.3146 \cdot 2^{-k}$'ya yakın bir hata gösterir. $f = 1_{[0, 1/3)}$ için ise $L^1$ hatası en çok $2^{-n}$'dir.

Pólya torbası ikinci bir örnek verir. $\mathcal{F}_n$, ilk $n$ çekilişi tutsun. $M_\infty$ limiti $\mathcal{F}_\infty$-ölçülebilirdir. Bu yüzden @thm:mconv-levy-upward, her sınırlı ölçülebilir $g$ için $\mathbb{E}[g(M_\infty) \mid \mathcal{F}_n] \to g(M_\infty)$ sonucunu verir. $g(x) = x$ için bu yine $M_n \to M_\infty$ demektir. Bir gösterge $g$ için ise, limitle ilgili bir olayın koşullu olasılığının $0$'a ya da $1$'e yakınsadığını söyler. Bir sonraki kısım bu fikri izler.

::: check chk:mconv-levy-upward
1. $\mathbb{E}[U^2 \mid \mathcal{D}_1]$ değerini $U$'nun bir fonksiyonu olarak hesaplayın ve $U = 0.7$ için $0.583333$ değerini kontrol edin.
2. Her $n$ için $\mathcal{F}_n = \mathcal{F}_0$ olsun. @thm:mconv-levy-upward bu durumda ne söyler?
3. Hangi $f$ için her $n \ge N$ değerinde $f_n = f$ olur?
:::
