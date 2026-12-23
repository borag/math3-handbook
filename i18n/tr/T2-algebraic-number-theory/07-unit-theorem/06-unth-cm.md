---
title: "CM cisimleri"
source: content/T2-algebraic-number-theory/07-unit-theorem/06-unth-cm.md
source_hash: "146fd79d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}(\sqrt2)$ ve $\mathbb{Q}(\sqrt2, i)$ cisimlerinin dereceleri $2$ ve $4$'tür, ama ikisinin de birim rankı $1$'dir. Büyük cisimde daha çok birim kök vardır. Onda, mertebesi sonsuz olan yeni birimler var mıdır? Bu kısımda böyle iki cismin birimlerini karşılaştırırız.

::: definition def:unth-cm (CM cismi)
Hiç gerçek gömmesi olmayan ve [[totally-real-field|tümüyle gerçek]] bir $K^+$ cisminin derecesi $2$ olan bir genişlemesi olan bir $K$ sayı cismine **CM cismi** (CM field) denir.
:::

::: lean def:unth-cm
:::

Her sanal kuadratik cisim, $K^+ = \mathbb{Q}$ ile bir CM cismidir. Harfler *complex multiplication* (karmaşık çarpım) sözünün kısaltmasıdır; bu, sanal kuadratik cisimlerin ortaya çıktığı eliptik eğrilerle başlayan bir teoridir. $K^+$'nın derecesi $m$ ise $K$'nin derecesi $2m$ ve imzası $(0, m)$'dir. Demek ki her iki cismin birim rankı $m - 1$'dir.

$\delta \in K^+$ ile $K = K^+(\sqrt\delta)$ yazın. $K$'nin gerçek gömmesi olmadığından $\delta$, $K^+$'nın her gömmesinde negatiftir. $c$, $K$'nin $K^+$ üzerindeki, $c(\sqrt\delta) = -\sqrt\delta$ olan otomorfizması olsun. $K$'nin her $\sigma$ gömmesi için $\sigma(\sqrt\delta)$ sayısı salt sanaldır ve $\sigma(K^+) \subset \mathbb{R}$'dir. Demek ki şu geçerlidir:
$$ \sigma(c(\alpha)) = \overline{\sigma(\alpha)} \qquad \text{her } \alpha \in K \text{ için ve her } \sigma . $$ {#eq:unth-conjugation}
Böylece bir CM cisminde karmaşık eşlenik alma, her gömmede aynı olan tek bir otomorfizmadır. $c(\alpha)$ için $\bar\alpha$ yazarız. $K^+$ cismi, $\bar\alpha = \alpha$ olan bütün $\alpha$'ların kümesidir, dolayısıyla $K$ tarafından belirlenir. $K^+$'ya $K$'nin *gerçek alt cismi* deriz.

::: proposition prop:unth-cm (Bir CM cisminin birimleri)
$K$ bir CM cismi, $E = \mathcal{O}_K^{\times}$ ve $E^+ = \mathcal{O}_{K^+}^{\times}$ olsun.

1. Her $u \in E$ için $u/\bar u$ oranı bir birim köktür.
2. $[E : \mu_KE^+]$ indeksi $1$ ya da $2$'dir. Ancak ve ancak bir $u \in E$ için $u/\bar u$, $\mu_K$'de bir kare değilse $2$'dir.
:::

::: lean prop:unth-cm
:::

İspat @exr:unth-cm alıştırmasıdır. 1\. madde Kronecker teoremidir, çünkü $u/\bar u$'nun mutlak değeri her gömmede $1$'dir. 2\. madde, $E$'den $\mu_K$'ye giden $u \mapsto u/\bar u$ homomorfizmasını inceler. Demek ki bütün birimler, bir $2$ çarpanı farkıyla, gerçek alt cisimden ve birim köklerden gelir. Genel olarak bu türden hiçbir şey doğru değildir. $\mathbb{Q}(\sqrt2, \sqrt3)$ cisminin birim rankı $3$, $\mathbb{Q}(\sqrt2)$'nin birim rankı ise $1$'dir.

Önerme regülatörleri de karşılaştırır. $K^+$'nın bir biriminin $\operatorname{Log}_{K^+}$'daki koordinatı $\log\lvert\sigma_i(u)\rvert$, $\operatorname{Log}_K$'deki koordinatı ise $2\log\lvert\sigma_i(u)\rvert$'dur. Demek ki $K^+$'nın temel birimlerinin $K$'deki determinantı $2^{m-1}R_{K^+}$'dır ve @eq:unth-index şunu verir:
$$ R_K = \frac{2^{m-1}}{[E : \mu_KE^+]}\,R_{K^+} . $$ {#eq:unth-cm-regulator}

::: example ex:unth-zeta-5 ($\mathbb{Q}(\zeta_5)$'in birimleri)
$\zeta = \zeta_5$ ve $K = \mathbb{Q}(\zeta)$ olsun. O zaman $\mathcal{O}_K = \mathbb{Z}[\zeta]$ (@ex:nrmd-cyclotomic) ve $\mu_K = \{\pm\zeta^k\}$ olur. Gerçekten, $\mu_K$'nin mertebesi, $10$'un, Euler fonksiyonunun değeri $4$'ü bölen bir katıdır (@prop:nfld-roots-of-unity) ve yalnızca $10$'un bu özelliği vardır. $\zeta + \zeta^{-1} = (\sqrt5 - 1)/2$ sayısı gerçektir, dolayısıyla $K^+ = \mathbb{Q}(\sqrt5)$'tir.

$u$ bir birim olsun. $u/\bar u$'nun $-\zeta^k$ değil, $\zeta^k$ olduğunu ileri sürüyoruz. $\lambda = 1 - \zeta$ olsun. Normu, $x^4 + x^3 + x^2 + x + 1$'in $1$'deki değeridir, bu ise $5$'tir. $g \in \mathbb{Z}[x]$ ile $u = g(\zeta)$ yazın. $\lambda$ modülünde $\zeta \equiv 1$, dolayısıyla $u \equiv g(1) \equiv \bar u$ olur. $u = -\zeta^k\bar u$ ise $\lambda$ modülünde $u \equiv -u$ ve $2u \equiv 0$ olur. Ama $u$ bir birimdir ve $\mathcal{O}_K/(\lambda)$'nın $5$ elemanı vardır, dolayısıyla $2u \not\equiv 0$'dır.

Buradan $u = \zeta^k\bar u$ olur. $2j \equiv k \pmod 5$ olan bir $j$ seçin. O zaman $\zeta^{-j}u$ eşleniğine eşittir, dolayısıyla gerçek bir birimdir. $\mathbb{Q}(\sqrt5)$'in birimleri, $\varphi = (1 + \sqrt5)/2$ altın oranı ile $\pm\varphi^l$'dir. Gerçekten, bir $(a + b\sqrt5)/2 > 1$ birimi için $a, b \geq 1$'dir, dolayısıyla $\varphi$ en küçüğüdür. $K$'nin bütün birimlerini bulduk ve @fig:unth-cm bunlardan bazılarını gösterir:
$$ u = \pm\zeta^j\varphi^l , \qquad 0 \leq j \leq 4, \quad l \in \mathbb{Z} . $$
İndeks $1$'dir ve $R_K = 2\log\varphi = 0.962\ldots$'dir.
:::

::: figure fig:unth-cm {fig=t2-unth-cm width=0.6}
Karmaşık düzlemde $\mathbb{Q}(\zeta_5)$'in birimleri. Her birim, pozitif eksen üzerine çizilen gerçek bir $\varphi^l$ birimi ve $36^\circ$'nin bir katı kadar bir dönmedir. Çemberler $l = -1, 0, 1, 2$'ye aittir ve yay, $\varphi$'den $1 + \zeta_5$'e dönmedir.
:::

Şekil tek bir gömme kullanır. Öteki gömme $\varphi$'yi $-1/\varphi$'ye gönderir, dolayısıyla büyük ve küçük çemberlerin yerini değiştirir. Argüman yalnızca $\mathcal{O}_K = \mathbb{Z}[\zeta]$ olduğunu ve $\lambda$'nın normunun tek sayı olduğunu kullandı. Demek ki tek sayı olan her $p$ asalı için $\mathbb{Q}(\zeta_p)$'de geçerlidir: her birim, bir birim kök ile gerçek bir birimin çarpımıdır. Bölüm 9 bunu Fermat denklemi için kullanır.

::: example ex:unth-zeta-12 (İndeksi 2 olan bir CM cismi)
$\zeta = \zeta_{12}$ ve $K^+ = \mathbb{Q}(\sqrt3)$ ile $K = \mathbb{Q}(\zeta) = \mathbb{Q}(\sqrt3, i)$ olsun. $\zeta$'nın minimal polinomu $x^4 - x^2 + 1$'dir ve $x = 1$'deki değeri $1$'dir. Demek ki $u = 1 - \zeta$'nın normu $1$'dir ve $u$ bir birimdir. Şunu hesaplarız:
$$ \frac u{\bar u} = \frac{1 - \zeta}{1 - \zeta^{-1}} = -\zeta = \zeta^7 . $$
$\mu_K$ grubunu $\zeta$ üretir ve mertebesi, @ex:unth-zeta-5 örneğindekiyle aynı nedenle, $12$'dir; $\zeta^7$ onda bir kare değildir. Demek ki indeks $2$'dir. Neden, $u^2 = -\zeta\,u\bar u = -\zeta(2 - \sqrt3)$ eşitliğinde görülür. $2 - \sqrt3$ birimi $K^+$'da bir kare değildir, ama bir birim kökle çarpıldıktan sonra $K$'de bir kare olur.
:::

::: check chk:unth-cm
1. $\mathbb{Q}(\sqrt{-5})$, $\mathbb{Q}(\sqrt[4]2)$, $\mathbb{Q}(\zeta_7)$ ve $\mathbb{Q}(\sqrt2, \sqrt{-3})$ cisimlerinden hangileri CM cismidir? Bunlar için $K^+$'yı bulun.
2. $1 + \zeta_5$ birimini $\pm\zeta_5^j\varphi^l$ olarak yazın.
3. $K = \mathbb{Q}(\zeta_{12})$ için $R_K$'yi hesaplayın.
:::
