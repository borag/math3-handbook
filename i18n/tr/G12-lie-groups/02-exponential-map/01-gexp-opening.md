---
title: "İki dönmenin çarpımı"
source: content/G12-lie-groups/02-exponential-map/01-gexp-opening.md
source_hash: "f840d4e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\mathbf{a} \in \mathbb{R}^3$ vektörü için $\hat{\mathbf{a}} \in \mathfrak{so}(3)$, $\mathbf{x} \mapsto \mathbf{a} \times \mathbf{x}$ dönüşümünün matrisi olsun. [[rodrigues-formula|Rodrigues formülü]] (@prop:lgp-rodrigues) gereğince $\exp \hat{\mathbf{a}}$, $\mathbf{a}$ ekseni çevresinde $|\mathbf{a}|$ açılı dönmedir. $\mathbf{a}$'ya bu dönmenin bir dönme vektörü deriz. Açısı $\pi$'den küçük olan bir dönmenin, uzunluğu $\pi$'den küçük olan tek bir dönme vektörü vardır.

$\mathbf{a} = (\frac{\pi}{2}, 0, 0)$ ve $\mathbf{b} = (0, \frac{\pi}{2}, 0)$ alın. $\exp\hat{\mathbf{a}} \exp\hat{\mathbf{b}}$ çarpımı önce $y$ ekseni, sonra $x$ ekseni çevresinde döndürür. Birinci dönme $\mathbf{e}_1$'i $-\mathbf{e}_3$'e, ikincisi $-\mathbf{e}_3$'ü $\mathbf{e}_2$'ye gönderir. Ayrıca $\mathbf{e}_2$, $\mathbf{e}_3$'e ve $\mathbf{e}_3$, $\mathbf{e}_1$'e gider. Bu, $(1, 1, 1)$ çevresinde $120^\circ$'lik dönmedir. Dönme vektörü $\mathbf{c} = \frac{2\pi}{3\sqrt{3}} (1, 1, 1)$, yani $(1.2092, 1.2092, 1.2092)$'dir. $\mathbf{a} + \mathbf{b} = (1.5708, 1.5708, 0)$ toplamının uzunluğu $\pi/\sqrt{2}$'dir ve bu $127.28^\circ$'dir. Dönmelerin öteki sırası $\mathbf{c}$'nin üçüncü koordinatının işaretini değiştirir, toplam ise sırayı hiç görmez.

## Vektörü birim kuaterniyonlar verir

Dönmeler için kapalı bir formül vardır. Bir $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} \, \mathbf{n}$ birim kuaterniyonu, $\mathbf{n}$ birim vektörü çevresinde $\theta$ açılı dönmeyi verir ve çarpımlar çarpımlara gider (@thm:lgp-su2-so3). $\mathbf{a} = (\alpha, 0, 0)$ ve $\mathbf{b} = (0, \beta, 0)$ için çarpım şudur:
$$ \big( \cos\tfrac{\alpha}{2} + i \sin\tfrac{\alpha}{2} \big) \big( \cos\tfrac{\beta}{2} + j \sin\tfrac{\beta}{2} \big) = \cos\tfrac{\alpha}{2} \cos\tfrac{\beta}{2} + i \sin\tfrac{\alpha}{2} \cos\tfrac{\beta}{2} + j \cos\tfrac{\alpha}{2} \sin\tfrac{\beta}{2} + k \sin\tfrac{\alpha}{2} \sin\tfrac{\beta}{2} . $$ {#eq:gexp-quaternion}
Demek ki çarpımın $\theta$ açısı $\cos\frac{\theta}{2} = \cos\frac{\alpha}{2} \cos\frac{\beta}{2}$ eşitliğini sağlar ve eksen öteki üç terimin yönüdür. $90^\circ$'lik iki dönme $\cos\frac{\theta}{2} = \frac{1}{2}$ verir; bu yine $\theta = 120^\circ$'dir.

::: example ex:gexp-small-turns (Daha küçük iki dönme)
$\mathbf{a} = (0.3, 0, 0)$ ve $\mathbf{b} = (0, 0.4, 0)$ olsun. @eq:gexp-quaternion gereğince çarpımın dönme vektörü şudur:
$$ \mathbf{c} = (0.29598, 0.39698, 0.06000) . $$
$(0.3, 0.4, 0)$ toplamının bundan farkı $0.0602$'dir. Hatanın ana kısmı $0.06000$ olan üçüncü koordinattır ve bu, $\mathbf{a} \times \mathbf{b} = (0, 0, 0.12)$'nin yarısıdır. @prop:lgp-so3-cross gereğince vektörel çarpım, $\mathfrak{so}(3)$'ün parantezidir. $\mathbf{a} + \mathbf{b} + \frac{1}{2} \, \mathbf{a} \times \mathbf{b}$ toplamının $\mathbf{c}$'den farkı yalnızca $0.00503$'tür.
:::

Hatanın geri kalanı da parantezlerden oluşur. Üç çarpanlı iki parantez $\frac{1}{12} \, \mathbf{a} \times (\mathbf{a} \times \mathbf{b}) = (0, -0.003, 0)$ ve $\frac{1}{12} \, \mathbf{b} \times (\mathbf{b} \times \mathbf{a}) = (-0.004, 0, 0)$'dır. Bunlarla toplam $(0.296, 0.397, 0.06)$, hata ise $0.0000307$'dir. Kuaterniyon dönmelere özgüdür, parantez ise her Lie cebirinde vardır. Bu yüzden, Lie cebiri $\mathfrak{g}$ olan bir $G$ Lie grubu için üç soru sorarız.

1. Hangi $X$ ve $Y$ için $\exp X \exp Y = \exp(X + Y)$'dir ve bu, değişmeli gruplar hakkında ne söyler?
2. $X$, $0$'dan uzaklaşırken $\exp X$ nasıl değişir? G4 türevi yalnızca $X = 0$'da buldu.
3. $\log(\exp X \exp Y)$ için, yalnızca $\mathfrak{g}$'nin parantezini kullanan bir formül var mıdır? Varsa Lie cebiri, grubun $e$'nin yakınındaki bütün çarpımını bilir.

::: check chk:gexp-opening
1. Önce $x$ ekseni çevresinde $90^\circ$, sonra $y$ ekseni çevresinde $90^\circ$ döndürün. $\mathbf{e}_1$, $\mathbf{e}_2$ ve $\mathbf{e}_3$ nereye gider ve eksen nedir?
2. $x$ ekseni ve $y$ ekseni çevresinde $180^\circ$'lik iki dönme art arda yapılıyor. Çarpımın açısını ve eksenini @eq:gexp-quaternion yardımıyla bulun.
3. Küçük bir $\mathbf{a} \ne \mathbf{0}$ vektörü için, hangi $\mathbf{b}$ vektörlerinde $\exp\hat{\mathbf{a}}$ ve $\exp\hat{\mathbf{b}}$, $\exp(\hat{\mathbf{a}} + \hat{\mathbf{b}})$'yi verir? Yukarıdaki formüllerden tahmin edin.
:::
