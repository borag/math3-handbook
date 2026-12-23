---
title: "Blichfeldt lemması ve Minkowski teoremi"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/03-geon-minkowski.md
source_hash: "5db69d2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hangi kümelerin hacmi vardır

Bu bölümde hacim, N2'nin bir Riemann integrali olan $v(S)$ hacmidir. Bir $S \subseteq \mathbb{R}^n$ kümesinin, sınırlı olduğunda ve sınırının içeriği sıfır olduğunda *hacmi vardır* (N2, @def:jordan-measurable). Dört kural kullanıyoruz.

1. $S$ ve $T$'nin hacmi varsa $S \cup T$ ve $S \cap T$'nin de vardır. $S$ ve $T$ ayrıksa $v(S \cup T) = v(S) + v(T)$'dir (N2, @prop:volume-additive). $S \subseteq T$ ise $T \setminus S$'nin de hacmi vardır, dolayısıyla $v(S) \leq v(T)$'dir.
2. Bir öteleme hacmi değiştirmez.
3. $A$ tersinir bir matris ise $v(AS) = \lvert\det A\rvert\,v(S)$'dir (N2, @thm:linear-change-volume). Özel olarak $t > 0$ için $v(tS) = t^nv(S)$'dir.
4. Sınırlı bir dışbükey kümenin hacmi vardır.

1\. kural birleşimler, kesişimler ve farklar için geçerlidir, çünkü bunların sınırları iki sınırın birleşiminin içindedir. 2. kural, bir öteleme kutuları kenarları aynı olan kutulara götürdüğü için geçerlidir. 4. kural bir ispat ister. Bir $C$ kümesinin, herhangi iki noktası arasındaki doğru parçasını içerdiğinde [[convex-set|dışbükey]] olduğunu anımsayın.

::: proof
4\. kuralın ispatı. $C$ sınırlı ve dışbükey olsun. $n = 1$ için $C$ kümesi boştur, bir noktadır ya da bir aralıktır. $n \geq 2$ olsun. $C$ bir hiperdüzlemin içindeyse $C$ ve sınırı, $n - 1$ koordinatın bir doğrusal fonksiyonunun grafiğinin sınırlı bir parçasındadır. Demek ki sınırın içeriği sıfırdır (N2, @prop:content-zero-graph). Değilse $C$, tek bir hiperdüzlemde bulunmayan $n + 1$ nokta içerir, dolayısıyla bunların gerdiği simpleksi içerir. Bu simpleksin iç noktaları vardır. Bir ötelemeden sonra, merkezi $0$ ve yarıçapı $\rho > 0$ olan yuvar $C$'nin içindedir.

$\bar C$, $C$'nin kapanışı ve $C^\circ$, $C$'nin içi olsun ve $\lambda > 1$ olsun. $\lambda^{-1}\bar C \subseteq C^\circ$ olduğunu iddia ediyoruz. $x \in \bar C$ olsun ve $\lvert x - x' \rvert < \frac12(\lambda - 1)\rho$ olan bir $x' \in C$ seçin. $\lvert h \rvert < \frac12(1 - \lambda^{-1})\rho$ olan bir $h$ vektörü için şu geçerlidir:
$$ \lambda^{-1}x + h = \lambda^{-1}x' + (1 - \lambda^{-1})u, \qquad u = \frac{\lambda^{-1}(x - x') + h}{1 - \lambda^{-1}}, \quad \lvert u \rvert < \rho . $$
Bu, $x' \in C$ ile $u \in C$ arasındaki doğru parçasının bir noktasıdır. Demek ki $\lambda^{-1}x$ çevresindeki bir yuvar $C$'nin içindedir.

$\lambda^{-1}\bar C$ kümesi kompakttır, dolayısıyla $C^\circ$'nin tümleyenine olan uzaklığı pozitiftir. Demek ki ince bir ızgaranın onunla kesişen kapalı küplerinin hepsi $C^\circ$'nin içindedir. $W$ bu küplerin birleşimi olsun. O zaman $\bar C \subseteq \lambda W$'dir ve $C$'nin sınırı $\lambda W$'dedir, ama $W$'de değildir. $\lambda W$ ile $W \subseteq \lambda W$'nin farkı, toplam hacmi $v(\lambda W) - v(W) = (\lambda^n - 1)v(W)$ olan sonlu sayıda kutuyla örtülür. Burada $v(W)$, en çok $C$'yi içeren sabit bir kutunun hacmi kadardır. Demek ki $\lambda$, $1$'e yakın olduğunda toplam hacim istediğimiz kadar küçüktür ve sınırın içeriği sıfırdır.
:::

## Blichfeldt lemması

::: lemma lem:geon-blichfeldt (Blichfeldt lemması)
$\Lambda$, $\mathbb{R}^n$'de bir kafes ve $S \subseteq \mathbb{R}^n$, hacmi olan bir küme olsun. Şunlardan birini varsayalım:

1. $v(S) > \operatorname{covol}(\Lambda)$ ya da
2. $S$ kompakttır ve $v(S) \geq \operatorname{covol}(\Lambda)$'dır.

O zaman $S$, $x - y \in \Lambda$ olan iki farklı $x$ ve $y$ noktası içerir.
:::

::: proof
1. $P$, $\Lambda$'nın bir tabanının hücresi olsun. @eq:geon-tiling gereğince $S$, $\lambda \in \Lambda$ için $S_\lambda = S \cap (\lambda + P)$ parçalarının ayrık birleşimidir. $S$ ve $P$ kümeleri sınırlıdır, dolayısıyla yalnızca sonlu sayıda parça boş değildir. Her parçayı $P$'nin içine taşıyın ve $T_\lambda = S_\lambda - \lambda \subseteq P$ olsun (@fig:geon-blichfeldt). 1. ve 2. kural gereğince şu geçerlidir:
$$ \sum_\lambda v(T_\lambda) = \sum_\lambda v(S_\lambda) = v(S) > \operatorname{covol}(\Lambda) = v(P) . $$
$T_\lambda$ kümeleri ayrık olsaydı birleşimleri, $P$'nin, hacmi $P$'ninkinden büyük olan bir alt kümesi olurdu. Demek ki $\lambda \neq \mu$ olmak üzere $T_\lambda$ ve $T_\mu$'de bulunan bir $p$ noktası vardır. $x = p + \lambda$ ve $y = p + \mu$ noktaları $S$'dedir ve $x - y = \lambda - \mu$, $\Lambda$'dadır ve $0$ değildir.
2. $k \geq 1$ için $(1 + \frac1k)S$ kümesi 3. kural gereğince 1. koşulu sağlar. Demek ki $\lambda_k = (1 + \frac1k)(x_k - y_k) \in \Lambda$ ve $\lambda_k \neq 0$ olan $x_k, y_k \in S$ vardır. Bütün $\lambda_k$'ler sınırlı bir kümededir, dolayısıyla sonlu sayıda değerleri vardır ve bir $\lambda$ değeri sonsuz sayıda $k$ için ortaya çıkar. Bu $k$'ler için $x_k$ noktalarının, limiti bir $x \in S$ olan bir alt dizisi vardır, çünkü $S$ kompakttır. O zaman $y_k = x_k - \lambda/(1 + \frac1k)$, alt dizi boyunca $y = x - \lambda$'ya yakınsar ve $y \in S$'dir.
:::

::: lean lem:geon-blichfeldt
:::

::: figure fig:geon-blichfeldt {fig=t2-geon-blichfeldt width=0.85}
Alanı $1.33$ olan bir disk ve $\mathbb{Z}^2$ kafesi. Solda hücreler diski parçalara keser. Sağda bütün parçalar tek bir hücreye taşınmıştır. Toplam alanları $1$'den büyüktür, dolayısıyla bazıları koyu bölgede örtüşür. Oradaki bir nokta, diskin, farkı $\mathbb{Z}^2$'de olan iki noktasından gelir.
:::

## Minkowski teoremi

Bir $C$ kümesi, her $x \in C$ için $-x \in C$ olduğunda *simetrik*tir. Boş olmayan simetrik bir dışbükey küme, $x$ ile $-x$'in ortası olan $0$'ı içerir.

::: theorem thm:geon-minkowski (Minkowski dışbükey cisim teoremi)
$\Lambda$, $\mathbb{R}^n$'de bir kafes olsun ve $C \subseteq \mathbb{R}^n$ sınırlı, dışbükey ve simetrik olup şunu sağlasın:
$$ v(C) > 2^n\operatorname{covol}(\Lambda) . $$
O zaman $C$, $\Lambda$'nın $0$'dan başka bir noktasını içerir.
:::

::: proof
$\frac12C$ kümesinin hacmi $2^{-n}v(C) > \operatorname{covol}(\Lambda)$'dır. @lem:geon-blichfeldt gereğince $x - y \in \Lambda$ olan farklı $x, y \in \frac12C$ vardır. $2x$ ve $2y$ noktaları $C$'dedir. Simetri gereğince $-2y$, $C$'dedir. $2x$ ile $-2y$'nin ortası $x - y$'dir ve $C$ dışbükey olduğundan $C$'dedir.
:::

::: lean thm:geon-minkowski
:::

Bu, **Minkowski dışbükey cisim teoremi**dir (Minkowski's convex body theorem) ve lemmaya **Blichfeldt lemması** (Blichfeldt's lemma) denir. $\frac12C$ kümesi, @sec:geon-opening kısmındaki, yarıçapı $\rho$ olan disktir. $\frac12C$'nin her kafes noktası çevresindeki bir ötelemesi, örtüşen disklerin resmidir. @fig:geon-minkowski içinde küme bir elipstir.

::: figure fig:geon-minkowski {fig=t2-geon-minkowski width=0.72}
Eş hacmi $5$ olan bir kafes ve merkezi $0$, alanı $20.4$, yani $4 \cdot 5$'ten biraz büyük olan bir elips. Teorem onun içinde $0$'dan başka bir kafes noktası verir. Simetri gereğince bu noktanın negatifi de oradadır.
:::

::: corollary cor:geon-compact (Kompakt dışbükey cisimler)
$C$ kompakt, dışbükey ve simetrik ise @thm:geon-minkowski teoreminde $v(C) \geq 2^n\operatorname{covol}(\Lambda)$ yeterlidir.
:::

::: proof
$\frac12C$ kümesi kompakttır, dolayısıyla @lem:geon-blichfeldt lemmasının 2. maddesi uygulanır ve ispatın kalanı aynıdır.
:::

::: lean cor:geon-compact
:::

@exr:geon-compact alıştırmasında bu sonucu teoremin kendisinden çıkarırsınız.

::: pitfall pit:geon-hypotheses (Her varsayım gereklidir)
$-1 < x, y < 1$ açık karesi, alanı $4 = 2^2\operatorname{covol}(\mathbb{Z}^2)$ olan dışbükey ve simetrik bir kümedir ve $\mathbb{Z}^2$'nin onun içindeki biricik noktası $0$'dır (@fig:geon-sharp). Demek ki kompakt olmayan bir küme için kesin eşitsizlik gereklidir ve $2^n$ çarpanı daha küçük olamaz. $0.1 \leq x \leq 0.9$, $-100 \leq y \leq 100$ dikdörtgeni dışbükeydir ve alanı $160$'tır. Simetrik değildir ve $\mathbb{Z}^2$'nin hiçbir noktasını içermez. $0$ çevresindeki büyük bir kareden, $\mathbb{Z}^2$'nin $0$ dışındaki noktalarının çevresindeki küçük diskler çıkarılınca kalan küme simetriktir. Dışbükey değildir.
:::

::: figure fig:geon-sharp {fig=t2-geon-sharp width=0.75}
Solda, kenarı $2$ olan açık karenin alanı $4$'tür ve $\mathbb{Z}^2$'nin onun içindeki biricik noktası $0$'dır. Onun yakınındaki bütün kafes noktaları sınırın üzerindedir. Sağda, $\mathbb{Z}^2$'nin noktaları çevresindeki, kenarı $1$ olan açık kareler örtüşmez ve birlikte, doğrular farkıyla, düzlemi doldurur.
:::

::: check chk:geon-minkowski
1. Teoremin, merkezi $0$ olan bir diskin içinde $\mathbb{Z}^2$'nin $0$'dan başka bir noktasını vermesi için diskin $r$ yarıçapı ne kadar büyük olmalıdır? Gerçekle karşılaştırın.
2. $(-10, -10\sqrt2)$'den $(10, 10\sqrt2)$'ye doğru parçası dışbükeydir, simetriktir ve uzundur. $\mathbb{Z}^2$'nin $0$'dan başka bir noktasını içerir mi?
3. $S$'nin hacmi $\operatorname{covol}(\Lambda)$'dan büyük olsun. $S$'nin bir ötelemesinin $\Lambda$'nın en az iki noktasını içerdiğini gösterin.
:::
