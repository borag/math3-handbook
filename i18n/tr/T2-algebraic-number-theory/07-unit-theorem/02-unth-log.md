---
title: "Logaritmik gömme"
source: content/T2-algebraic-number-theory/07-unit-theorem/02-unth-log.md
source_hash: "bd4d9386"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@def:geon-embedding tanımındaki gibi, $\sigma_1, \dots, \sigma_{r_1}$, $K$'nin gerçek gömmeleri, $\sigma_{r_1+1}, \dots, \sigma_{r_1+r_2}$ ise her çiftten yalnız biri alınan karmaşık gömmeler olsun. @eq:geon-norm gereğince $\alpha$'nın normu, işaret farkıyla, $\lvert\sigma_i(\alpha)\rvert$'ların çarpımıdır; burada bir karmaşık gömmenin mutlak değeri iki kez bulunur. Bu $2$ çarpanını tanımın içine koyarız.

::: definition def:unth-log (Logaritmik gömme) {lean="none: Mathlib has the logarithmic map only on units, with one coordinate left out"}
$K$'nin **logaritmik gömme**si (logarithmic embedding), şu $\operatorname{Log}_K \colon K^{\times} \to \mathbb{R}^{r_1+r_2}$ dönüşümüdür:
$$ \operatorname{Log}_K(\alpha) = \bigl( e_1\log\lvert\sigma_1(\alpha)\rvert, \dots, e_{r_1+r_2}\log\lvert\sigma_{r_1+r_2}(\alpha)\rvert \bigr) , $$
burada bir $\sigma_i$ gerçek gömmesi için $e_i = 1$, bir karmaşık gömme için $e_i = 2$'dir.
:::

Dönüşüm çarpımları toplamlara dönüştürür: $\operatorname{Log}_K(\alpha\beta) = \operatorname{Log}_K(\alpha) + \operatorname{Log}_K(\beta)$. Her çiftteki seçime bağlı değildir, çünkü $\lvert\bar z\rvert = \lvert z\rvert$'dir. “Gömme” adı gelenekseldir, ama dönüşüm birebir değildir: $\alpha$ ile $-\alpha$'nın görüntüleri aynıdır. @eq:geon-norm gereğince $\operatorname{Log}_K(\alpha)$'nın koordinatlarının toplamı $\log\lvert\operatorname{N}(\alpha)\rvert$'dır. Bir birim için bu $0$'dır. Demek ki birimler şu uzaya gider:
$$ H = \{ (x_1, \dots, x_{r_1+r_2}) \in \mathbb{R}^{r_1+r_2} : x_1 + \dots + x_{r_1+r_2} = 0 \} , $$ {#eq:unth-hyperplane}
bu, boyutu $r = r_1 + r_2 - 1$ olan bir gerçek vektör uzayıdır. $r$ sayısının nedeni budur.

::: pitfall pit:unth-factor (2 çarpanı)
Bazı kitaplar bir karmaşık gömmede $\log\lvert\sigma_i(\alpha)\rvert$'yı $2$ çarpanı olmadan alır. O zaman birimler, koordinatların $e_i$ ağırlıklarıyla toplandığı başka bir alt uzaya gider. O durumda @sec:unth-regulator kısmındaki gibi bir minör, dışarıda bırakılan sütunun türüne göre bir $2$ çarpanı farkı gösterirdi. Bu kitapta çarpan her zaman oradadır.
:::

::: example ex:unth-log-cubic ($\sqrt[3]2 - 1$ birimi)
İmzası $(1, 1)$ olan $K = \mathbb{Q}(\theta)$'da $\theta = \sqrt[3]2$ ve $\varepsilon = 1 + \theta + \theta^2 = 3.847\ldots$ olsun. Gerçek gömmedeki koordinat $\log\varepsilon = 1.347\ldots$'dir. Öteki koordinat $-1.347\ldots$ olmalıdır, çünkü toplam $0$'dır. Demek ki $\lvert\sigma_2(\varepsilon)\rvert^2 = 1/\varepsilon$'dur ve $\sigma_2(\varepsilon)$ karmaşık sayısına ihtiyacımız olmadı. $\theta - 1 = 1/\varepsilon$ için her iki işaret de değişir.
:::

Birimlerin görüntüsü neye benzer? $\mathbb{R}$'de iki birim birbirine yakın olabilir: $\sqrt2 - 1$'in kuvvetleri $0$'a istediğimiz kadar yaklaşır. Ama $0$'ın yakınında öteki gömme büyüktür. $\operatorname{Log}_K$'nin bütün koordinatları sınırlıysa bütün eşlenikler sınırlıdır ve Bölüm 1 böyle yalnızca sonlu sayıda tam sayı olduğunu söyler.

::: proposition prop:unth-discrete (Birimlerin görüntüsü ayrıktır)
$\Lambda_K = \operatorname{Log}_K(\mathcal{O}_K^{\times})$ olsun.

1. $B \geq 0$ için, $\operatorname{Log}_K(u)$ vektörünün bütün koordinatlarının mutlak değeri en çok $B$ olan yalnızca sonlu sayıda $u$ birimi vardır.
2. $\operatorname{Log}_K(u) = 0$ olan $u$ birimleri $K$'nin birim kökleri, yani $\mu_K$'nin elemanlarıdır.
3. $\Lambda_K$, $H$'nin ayrık bir alt grubudur. Demek ki $H$'nin doğrusal bağımsız $v_1, \dots, v_s$ vektörleriyle $\Lambda_K = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_s$ ve $s \leq r$ olur.
:::

::: proof
1. $\operatorname{Log}_K(u)$'nun koordinatları en çok $B$ ise $K$'nin her $\sigma$ gömmesi için $\lvert\sigma(u)\rvert \leq e^B$ olur. $u$'nun eşlenikleri $\sigma(u)$'ların arasındadır. @thm:nfld-bounded gereğince böyle yalnızca sonlu sayıda $u$ vardır.
2. Bir birim kökün mutlak değeri her gömmede $1$'dir, dolayısıyla görüntüsü $0$'dır. $\operatorname{Log}_K(u) = 0$ ise $u$'nun bütün eşleniklerinin mutlak değeri $1$'dir ve Kronecker teoremi gereğince (@thm:nfld-kronecker) $u$ bir birim köktür.
3. $\operatorname{Log}_K$, $\mathcal{O}_K^{\times}$ üzerinde bir homomorfizmadır ve değerleri $H$'dedir. Demek ki $\Lambda_K$, $H$'nin bir alt grubudur. 1\. madde gereğince her sınırlı küme onun sonlu sayıda elemanını içerir, dolayısıyla ayrıktır. @thm:geon-discrete, $\Lambda_K \subseteq H$'nin $v_1, \dots, v_s$ vektörlerini verir. Bunlar doğrusal bağımsızdır, dolayısıyla $s \leq \dim H = r$ olur.
:::

::: lean prop:unth-discrete
:::

$\Lambda_K$ grubuna $K$'nin **birim kafesi** (unit lattice) denir. Bu noktada bu ad bir vaattir. $\Lambda_K$'nin en çok $r$ bağımsız yönü olduğunu biliyoruz, ama daha az yönü de olabilir.

Birimler grubunun biçimini şimdiden elde ederiz. $\operatorname{Log}_K(\varepsilon_i) = v_i$ olan $\varepsilon_1, \dots, \varepsilon_s$ birimlerini seçin. Bir $u$ birimi için $\operatorname{Log}_K(u) = \sum_i k_iv_i$ olan biricik $k_i$ tam sayıları vardır ve o zaman $u\varepsilon_1^{-k_1}\cdots\varepsilon_s^{-k_s}$, $\mu_K$ çekirdeğindedir. Demek ki şu geçerlidir:
$$ u = \zeta\,\varepsilon_1^{k_1}\cdots\varepsilon_s^{k_s}, \qquad \zeta \in \mu_K, \ k_1, \dots, k_s \in \mathbb{Z} , $$ {#eq:unth-form}
burada $\zeta$ ve $k_i$'ler biriciktir. Bölüm 1'in haber verdiği gibi, $\mu_K$ cevabın sonlu kısmıdır.

$r = 0$ için önerme her şeyi söyler. O zaman $H = \{0\}$'dır ve her birim bir birim köktür. $r_1 + r_2 = 1$ koşulu, birimleri $\pm1$ olan $\mathbb{Q}$ için ve sanal kuadratik cisimler için sağlanır. @eq:nfld-w-quadratic gereğince bir sanal kuadratik cismin $2$ birimi vardır; bunun dışında kalanlar yalnızca $4$ birimi olan $\mathbb{Q}(i)$ ve $6$ birimi olan $\mathbb{Q}(\sqrt{-3})$'tür.

::: check chk:unth-log
1. $K = \mathbb{Q}(\sqrt2)$ ve $\eta = 1 + \sqrt2$ için $\operatorname{Log}_K(\eta)$'yı hesaplayın. $H$'yi ve $\Lambda_K$'yi düzlemde çizin.
2. $K = \mathbb{Q}(i)$ için $\operatorname{Log}_K(1 + i)$'yi bulun. $K^{\times}$'in görüntüsü neden $H$'de değildir?
3. $\operatorname{Log}_K(\mathcal{O}_K \setminus \{0\})$ bir grup mudur? $K = \mathbb{Q}$ için $\operatorname{Log}_K(K^{\times})$ ayrık bir küme midir?
:::
