---
title: Bütün kestiriciler için bir sınır
source: content/P7-mathematical-statistics/03-unbiased-estimation/07-unbi-van-trees.md
source_hash: "19be62f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yanlı bir kestiricinin hata kareler ortalaması, yansız kestiriciler için Cramér-Rao alt sınırının altında olabilir; bu her noktada bile olabilir. Ortalaması $\beta$ olan $n$ üstel değer için $\frac{n}{n + 1} \bar X$ kestiricisinin hatası $\frac{\beta^2}{n + 1}$, alt sınır ise $\frac{\beta^2}{n}$'dir. Hatanın bir önsel dağılım üzerinden ortalaması için bütün kestiricilere uygulanan bir sınır vardır.

## Van Trees eşitsizliği

Bu kısımda $\theta$ gerçektir, yani $k = 1$'dir. $w$, kompakt bir $[\alpha, \beta]$ aralığı üzerinde bir önsel yoğunluk olsun. $w$'nin $[\alpha, \beta]$ üzerinde mutlak sürekli olduğunu ve şunları sağladığını varsayın:
$$ w(\alpha) = w(\beta) = 0 , \qquad J(w) = \int_{\{w > 0\}} \frac{w'(\theta)^2}{w(\theta)} \, d\theta < \infty . $$ {#eq:unbi-prior-information}
$J(w)$ sayısına önseldeki bilgi denir.

::: theorem thm:unbi-van-trees (Van Trees eşitsizliği) {lean="none: Mathlib has no Fisher information"}
$\Theta \subseteq \mathbb{R}$ açık bir aralık olsun ve model bilgi koşullarını sağlasın. $w$, $[\alpha, \beta] \subset \Theta$ üzerinde @eq:unbi-prior-information koşullarını sağlayan bir önsel yoğunluk ve $\psi \colon \Theta \to \mathbb{R}$ sürekli türevlenebilir olsun. O zaman her $T \colon \mathcal{X} \to \mathbb{R}$ istatistiği için
$$ \int_\alpha^\beta E_\theta (T - \psi(\theta))^2 \, w(\theta) \, d\theta \ge \frac{\Big( \int_\alpha^\beta \psi' \, w \, d\theta \Big)^2}{\int_\alpha^\beta I \, w \, d\theta + J(w)} . $$ {#eq:unbi-van-trees}
:::

::: proof
Payda sonludur, çünkü $I$, $[\alpha, \beta]$ üzerinde süreklidir. Pozitiftir, çünkü $J(w) > 0$'dır: $J(w) = 0$ ise hemen her yerde $w' = 0$ olur; bu, $w$'nin minimum aldığı $\{w = 0\}$ üzerinde de geçerlidir. O zaman $w$ sabit olurdu. Sol taraf sonlu olsun, çünkü değilse ispatlanacak bir şey yoktur.

*$\theta$ üzerinden integral alın.* $x \in \mathcal{X}_0$'ı sabitleyin. $\theta \mapsto p_\theta(x) w(\theta)$ fonksiyonu $[\alpha, \beta]$ üzerinde mutlak süreklidir ve iki uçta da $0$'dır. $T(x) - \psi(\theta)$ ile çarptıktan sonra da aynısı geçerlidir. Demek ki çarpımın türevinin integrali $0$'dır (@thm:ldiff-ftc):
$$ \int_\alpha^\beta ( T(x) - \psi(\theta) ) \, \frac{\partial}{\partial\theta} ( p_\theta(x) w(\theta) ) \, d\theta = \int_\alpha^\beta \psi'(\theta) \, p_\theta(x) \, w(\theta) \, d\theta . $$ {#eq:unbi-parts}

*Türevi yeniden yazın.* $w(\theta) = 0$ olan bir noktada $w \ge 0$ fonksiyonu minimum alır. Demek ki türev varsa orada $w'(\theta) = 0$'dır. Buradan hemen her $\theta$ için
$$ \frac{\partial}{\partial\theta} ( p_\theta(x) w(\theta) ) = D_\theta(x) \, p_\theta(x) \, w(\theta) , \qquad D_\theta(x) = s_\theta(x) + \frac{w'(\theta)}{w(\theta)} , $$
olur; burada $w(\theta) = 0$ ise son bölüm $0$ sayılır.

*$x$ üzerinden integral alın.* $Q$, $\theta$ ve $X$'in $p_\theta(x) w(\theta)$ yoğunluklu ortak dağılımı olsun. @eq:unbi-van-trees eşitsizliğinin sol tarafı, $(T - \psi)^2$'nin $Q$ altındaki ortalamasıdır. $E_\theta s_\theta = 0$ olduğundan
$$ \int D^2 \, dQ = \int_\alpha^\beta \Big( I(\theta) + \frac{w'(\theta)^2}{w(\theta)^2} \Big) w(\theta) \, d\theta = \int_\alpha^\beta I \, w \, d\theta + J(w) . $$ {#eq:unbi-total-information}
Demek ki $T - \psi$ ve $D$'nin kareleri $Q$ altında integrallenebilirdir ve çarpımları da integrallenebilirdir. $\psi'$ fonksiyonu $[\alpha, \beta]$ üzerinde sınırlıdır. Bu yüzden @eq:unbi-parts eşitliğinin $x$ üzerinden integralini alabilir ve sırayı değiştirebiliriz (@thm:fub-fubini). Sonuç $\int (T - \psi) D \, dQ = \int_\alpha^\beta \psi' \, w \, d\theta$'dır. Cauchy-Schwarz eşitsizliği gereğince bunun karesi en çok $\int (T - \psi)^2 \, dQ \cdot \int D^2 \, dQ$'dur.
:::

Bu, **van Trees eşitsizliği**dir (van Trees inequality) [@vantrees1968, s. 72]. Cramér-Rao alt sınırına benzer, ama bilginin ve eğimin ortalaması alınır ve önsel kendi bilgisini ekler. $n$ bağımsız gözlem için $I$ yerine $nI$ koyun.

::: example ex:unbi-cosine (Kosinüs önseli)
$m > 0$ için $[-m, m]$ üzerinde $w(\theta) = \frac1m \cos^2 \frac{\pi \theta}{2m}$ olsun. O zaman $w' = -\frac{\pi}{m^2} \cos \frac{\pi\theta}{2m} \sin \frac{\pi\theta}{2m}$'dir ve şu bulunur:
$$ J(w) = \int_{-m}^m \frac{\pi^2}{m^3} \sin^2 \frac{\pi\theta}{2m} \, d\theta = \frac{\pi^2}{m^2} . $$ {#eq:unbi-cosine}
$X$'in dağılımı $N(\theta, 1)$ olsun. Bir fonksiyonun ortalaması en çok en büyük değeri kadardır, bu yüzden $\theta$'nın her $T$ kestiricisi şunu sağlar:
$$ \sup_{\lvert \theta \rvert \le m} E_\theta (T - \theta)^2 \ge \frac{1}{1 + \pi^2/m^2} = \frac{m^2}{m^2 + \pi^2} . $$ {#eq:unbi-bounded-mean}

$m = 1, 3, 5, 10$ için sınır $0.092$, $0.477$, $0.717$, $0.910$'dur. @sec:dcsn-computing gereğince en iyi $cX$ kuralının en büyük riski $\frac{m^2}{1 + m^2}$'dir. Minimaks değer ikisinin arasındadır. O kısma göre $m = 1$ için $0.4496$'dır, bu yüzden sınır orada zayıftır. Büyük $m$ için iyidir (@fig:unbi-van-trees).
:::

::: figure fig:unbi-van-trees {fig=p7-unbi-van-trees width=1.0 panels=2}
$\lvert \theta \rvert \le m$ olan bir normal ortalama $\theta$ için önseller ve sınırlar. (a) $m = 1$ (renkli), $m = 3$ (siyah) ve $m = 5$ (gri) için kosinüs önseli. (b) $m$'ye karşı @eq:unbi-bounded-mean sınırı (siyah, $m = 1, 3, 5, 10$ noktaları işaretli), en iyi $cX$ kuralının en büyük riski (kesikli) ve $X$'in riski $1$ (gri).
:::

## Bir noktanın yakınındaki sınır

::: corollary cor:unbi-local (En büyük risk için yerel bir sınır) {lean="none: it rests on the van Trees inequality"}
$\Theta \subseteq \mathbb{R}$ açık bir aralık olsun ve tek bir gözlemin modeli bilgi koşullarını sağlasın. $\psi \colon \Theta \to \mathbb{R}$ sürekli türevlenebilir, $\theta_0 \in \Theta$ ve $c > 0$ olsun. Her $n$ için $T_n$, $n$ bağımsız gözlemin herhangi bir gerçek değerli istatistiği olsun. O zaman
$$ \liminf_{n \to \infty} \; \sup_{\lvert \theta - \theta_0 \rvert \le c/\sqrt n} n \, E_\theta (T_n - \psi(\theta))^2 \ge \frac{\psi'(\theta_0)^2}{I(\theta_0) + \pi^2/c^2} . $$ {#eq:unbi-local}
:::

::: proof
$w_n$, @ex:unbi-cosine içindeki kosinüs önselinin $m = c/\sqrt n$ için merkezi $\theta_0$'a taşınmış hâli olsun. Büyük $n$ için aralığı $\Theta$'nın içindedir. Şimdi $J(w_n) = n \pi^2/c^2$'dir ve supremum en az $w_n$ için ortalama kadardır. Bu yüzden $nI$ bilgisiyle @thm:unbi-van-trees gereğince supremum en az şu kadardır:
$$ \frac{n \, ( \int \psi' w_n \, d\theta )^2}{n \int I \, w_n \, d\theta + n \pi^2/c^2} . $$
$n$'yi sadeleştirin. $\psi'$ ve $I$, $\theta_0$ noktasında sürekli olduğundan $w_n$ için ortalamaları $\psi'(\theta_0)$ ve $I(\theta_0)$'a yakınsar.
:::

$I(\theta_0) > 0$ ise $c \to \infty$ iken sağ taraf $\psi'(\theta_0)^2/I(\theta_0)$'a yakınsar. Demek ki küçük aralıklardaki en büyük riske bakarsak Cramér-Rao alt sınırı bütün kestiriciler için geri gelir. Kısım 12.7'de ona ulaşan kestiriciler vardır.

::: check chk:unbi-van-trees
1. Veri hiçbir şey söylemesin, yani $I = 0$ olsun. $\psi(\theta) = \theta$ ile bir önselin varyansı için hangi eşitsizliği elde edersiniz?
2. $[-m, m]$ üzerindeki düzgün önsel için ispat nerede geçerli olmaz?
3. $X_1, \ldots, X_n$ bağımsız ve dağılımları $N(\theta, 1)$, $\lvert \theta \rvert \le m$ olsun. Hangi $m$'ler için en büyük riskin sınırı en az $\frac{0.9}{n}$'dir?
:::
