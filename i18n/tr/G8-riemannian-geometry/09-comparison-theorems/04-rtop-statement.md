---
title: "Toponogov teoremi"
source: content/G8-riemannian-geometry/09-comparison-theorems/04-rtop-statement.md
source_hash: "fe006107"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki biçim

::: theorem thm:rtop-toponogov (Toponogov)
$M$, boyutu $n \ge 2$ olan, $K \ge k$ olan tam ve bağlantılı bir Riemann manifoldu olsun. Aşağıdaki bütün jeodezikler birim hızlıdır.

1. *Menteşeler.* $\gamma \colon [0, a] \to M$, $q$'dan $p$'ye bir en kısa jeodezik olsun ve $c \colon [0, b] \to M$, $q$'dan çıkan, $b \le D_k$ olan herhangi bir jeodezik olsun. $\alpha$, $\gamma'(0)$ ile $c'(0)$ arasındaki açı olsun. O zaman
$$ d(p, c(b)) \le \operatorname{side}_k(a, b, \alpha) . $$ {#eq:rtop-toponogov}
2. *Üçgenler.* $M$'nin üç farklı noktası, çevresi $2D_k$'den küçük olacak biçimde üç en kısa jeodezikle birleştirilmiş olsun. O zaman $M_k^2$'de kenarları aynı olan bir üçgen vardır ve $M$'deki üçgenin her açısı, $M_k^2$'deki üçgenin aynı yerdeki açısından küçük değildir.
:::

Bu, **Toponogov teoremi**dir (Toponogov's theorem) (@fig:rtop-toponogov). $k \le 0$ ise $D_k = \infty$'dur ve $b \le D_k$ koşulu da çevre üzerindeki koşul da boştur. 1\. maddede @thm:svar-bonnet-myers gereğince $a \le D_k$'dir, dolayısıyla $\operatorname{side}_k(a, b, \alpha)$ tanımlıdır.

2\. maddede $M_k^2$'deki üçgen vardır: her kenar en çok öbür ikisinin toplamıdır, dolayısıyla en çok çevrenin yarısıdır ve $D_k$'den küçüktür. O zaman @prop:rtop-cosines açıları verir.

::: lemma lem:rtop-equivalent (İki biçim denktir)
$0 < a, b < D_k$ olsun ve $d > 0$, $|a - b| \le d \le a + b$ ve $a + b + d < 2D_k$'yi sağlasın. O zaman $\alpha \in [0, \pi]$ için
$$ d \le \operatorname{side}_k(a, b, \alpha) \quad \Longleftrightarrow \quad \alpha \ge \angle_k(a, b, d) . $$ {#eq:rtop-equivalent}
:::

İspat @exr:rtop-equivalent alıştırmasındadır. 1\. madde geçerli olsun. 2\. maddedeki gibi bir üçgenin, uzunlukları $a$ ve $b$ olan ve aralarındaki açı $\alpha$ olan iki kenarını alın ve $d$ üçüncünün uzunluğu olsun. 1\. madde gereğince $d \le \operatorname{side}_k(a, b, \alpha)$'dır, dolayısıyla $\alpha \ge \angle_k(a, b, d)$'dir. Bu, 2\. maddeyi ispatlar. Demek ki sonraki kısma yalnızca 1\. madde kalır.

## Varsayımlar ne işe yarar

*Bir kenar en kısadır.* Öbür kenar herhangi bir jeodezik olabilir, en kısa olmayan bir jeodezik de. Ama kenarların ikisi de en kısa değilse teorem yanlıştır. $\frac23$ yarıçaplı küre üzerinde $K = \frac94 \ge 1$'dir. Aynı noktadan bir dik açıyla çıkan, uzunluğu $\pi$ olan iki jeodeziğin uçları birbirine $\frac{\pi}{3}$ uzaklığındadır. $k = 1$ için model $0$ verir (@exr:rtop-long-sides).

*Öbür kenarın uzunluğu.* $k = 1$ ve $b = 2\pi$ için modeldeki $c$ kenarı kapanır ve $S^2$'deki uç uzaklığı $a$'dır. $\frac23$ yarıçaplı küre üzerinde $c(2\pi)$ noktası $-q$'dur. $p$'ye uzaklığı $\frac{2\pi}{3} - a$'dır ve bu, $a < \frac{\pi}{3}$ için $a$'dan büyüktür.

*Çevre.* $K \ge k > 0$ için, kenarları en kısa olan bir üçgenin çevresi her zaman en çok $2D_k$'dir. @exr:rtop-perimeter bunu sonraki kısmın yöntemleriyle gösterir. Çevre $2D_k$ ise ve kenarlar $D_k$'den kısaysa, modeldeki üçgen bir büyük çemberdir ve bütün açıları $\pi$'dir.

*Boyut.* $n = 1$ için düzlem yoktur ve $K \ge k$ hiçbir şey söylemez. Uzunluğu $10$ olan bir çemberin, uzunluğu $5 > \pi$ olan en kısa jeodezikleri vardır.

*Tamlık.* İspat, $p$'den $c$'nin bütün noktalarına en kısa jeodezikler gerektirir.

## Örnekler

::: example ex:rtop-paraboloid-hinge (Bir paraboloit üzerinde bir menteşe)
$z = \frac12(x^2 + y^2)$ paraboloidini, onun en alçak $q$ noktasını ve kenarları $1$, $1$ ve açısı $60°$ olan menteşeyi alın. Kenarlar meridyenlerdir ve bunlar en kısadır. Eğrilik $q$'da $1$'dir ve her yerde pozitiftir. Dolayısıyla $k = 0$, $d \le 1$ verir. Bir program (@sec:rtop-computing) $d = 0.910548$ bulur. Bu, $1$ eğriliğinin değeri olan $0.86851$'den de büyüktür.
:::

::: figure fig:rtop-toponogov {fig=g8-rtop-toponogov width=1.0}
(a) $K \ge 0.30864$ olan, yarı eksenleri $1$, $1.2$, $1.5$ olan elipsoit üzerinde, kenarları en kısa olan bir üçgen. İki kenarın uzunluğu $1$, üçüncününki $0.92143$'tür. Açılar $60°$, $69.60°$ ve $68.15°$'dir. (b) $k = 0.30864$ için model düzlemde, yarıçapı $1.8$ olan bir küre üzerinde, kenarları aynı olan üçgen. Açıları daha küçüktür: $57.37°$, $65.07°$ ve $65.07°$.
:::

::: example ex:rtop-cpn (Bazı yönlerde eşitlik)
$n \ge 2$ olan $\mathbb{C}P^n$'de $K \ge 1$'dir. $z$, $w$, $w'$ birim vektörleriyle, $w$ ve $w'$'nün ikisi de $z$'de yatay olmak ve gerçek iç çarpıma göre $w' \perp w$ olmak üzere, uzunluğu $a < \frac{\pi}{2}$ olan iki $[\cos t \, z + \sin t \, w]$ ve $[\cos t \, z + \sin t \, w']$ jeodeziğini alın. Uçların uzaklığı $\arccos |\cos^2 a + \sin^2 a \, \langle w, w' \rangle_{\mathbb{C}}|$'dir (@ex:rgeo-cpn). $\langle w, w' \rangle_{\mathbb{C}} = 0$ ise uzaklık $\arccos(\cos^2 a) = \operatorname{side}_1(a, a, \frac{\pi}{2})$'dir. Demek ki eşitlik vardır. $w' = iw$ ise uzaklık $\arccos \sqrt{\cos^4 a + \sin^4 a}$'dır ve bu daha küçüktür. Bu, $\operatorname{side}_4(a, a, \frac{\pi}{2})$'dir: menteşe bir $\mathbb{C}P^1$'in, yani $\frac12$ yarıçaplı bir kürenin içindedir.
:::

::: check chk:rtop-statement
1. $K \ge 0$ olsun, $\gamma$ uzunluğu $3$ olan bir en kısa jeodezik ve $c$ uzunluğu $4$ olan bir jeodezik olsun; aralarında bir dik açı olsun. Olabilecek en büyük uç uzaklığı nedir?
2. $K \ge 1$ olan bir manifold üzerinde, kenarları en kısa ve $1$ uzunluğunda olan bir üçgen vardır. Açıları hakkında ne biliyorsunuz?
3. Teorem $K \le k$ için bir şey söyler mi?
:::
