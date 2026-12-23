---
title: "Dönüm noktası"
source: content/N8-fourier-analysis/08-tempered-distributions/05-tdis-milestone.md
source_hash: "34ff5fa3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5'te dönüşüm $L^1(\mathbb{R}^n)$'yi sürekli fonksiyonların içine götürür ve tersi ek bir varsayım gerektirir. Bölüm 6'da üniter bir operatördür, ama yalnızca $L^2(\mathbb{R}^n)$ üzerinde. $\mathcal{S}'(\mathbb{R}^n)$ üzerinde bu iki kısıtlamanın hiçbiri kalmaz. Sıradaki teorem bu cildin dönüm noktasıdır. $T \in \mathcal{S}'(\mathbb{R}^n)$ için $\check T$, $\check T(\varphi) = T(\check \varphi)$ fonksiyoneli olsun. $\check \varphi(x) = \hat \varphi(-x)$ olduğundan @eq:tdis-hat-bound gereğince ılımlıdır. $L^1(\mathbb{R}^n)$'deki bir fonksiyon için, çarpma formülü gereğince, @def:ftr-inverse tanımındaki ters dönüşümdür.

::: theorem thm:tdis-isomorphism ($\mathcal{S}'$ üzerinde Fourier dönüşümü)
1. $T \mapsto \hat T$ dönüşümü, $\mathcal{S}'(\mathbb{R}^n)$'den kendi üzerine birebir örten bir doğrusal dönüşümdür ve tersi $T \mapsto \check T$'dir.
2. İki dönüşüm de $\mathcal{S}'(\mathbb{R}^n)$'nin zayıf-yıldız topolojisine göre süreklidir. Demek ki Fourier dönüşümü bu topolojiye göre $\mathcal{S}'(\mathbb{R}^n)$'nin bir homeomorfizmasıdır.
3. $T$, $L^1(\mathbb{R}^n)$'deki bir fonksiyonsa $\hat T$, $\hat T(\xi) = \int T(x) e^{-2\pi i x \cdot \xi} \, dx$ fonksiyonudur.
:::

::: lean thm:tdis-isomorphism
:::

::: theorem thm:tdis-l2-restriction ($L^2$'ye kısıtlama)
$T \in \mathcal{S}'(\mathbb{R}^n)$ olsun. O zaman $T \in L^2(\mathbb{R}^n)$ olması, ancak ve ancak $\hat T \in L^2(\mathbb{R}^n)$ ise geçerlidir. $T \mapsto \hat T$'nin $L^2(\mathbb{R}^n)$'ye kısıtlaması, @thm:plch-plancherel teoremindeki $\mathcal{F}$ üniter operatörüdür ve $T, S \in L^2(\mathbb{R}^n)$ için $\langle \hat T, \hat S \rangle = \langle T, S \rangle$ olur.
:::

::: lean thm:tdis-l2-restriction
:::

İki teoremin ispatı birlikte beş adımdır.

::: proof
Adım 1: dönüşüm uzayın içinde kalır. @eq:tdis-hat-bound sınırı, @thm:ftr-schwartz-invariant teoreminin verdiği, $\varphi \mapsto \hat \varphi$'nin $\mathcal{S}(\mathbb{R}^n)$ üzerindeki sürekliliğidir. Demek ki her $T \in \mathcal{S}'(\mathbb{R}^n)$ için $\hat T$ ve $\check T$ ılımlıdır. İki dönüşüm de, formüllerinden görüldüğü gibi, $T$'ye göre doğrusaldır.

Adım 2: yeni dönüşüm eskisini genişletir. $f \in L^1(\mathbb{R}^n)$ için bu, @prop:tdis-agreement önermesinin 1. maddesindeki gibi, @thm:ftr-multiplication çarpma formülüdür. Bu, 3. maddeyi ispatlar.

Adım 3: ters dönüşüm. $\mathcal{S}(\mathbb{R}^n)$ üzerindeki Fourier ters çevirme teoremi, yani @thm:ftr-inversion gereğince $\check \varphi$'nin dönüşümü de $\hat \varphi$'nin ters dönüşümü de $\varphi$'dir. $U = \hat T$ ve $W = \check T$ yazın. O zaman şunlar geçerlidir:
$$ \check U(\varphi) = U(\check \varphi) = T(\hat{\check \varphi}) = T(\varphi) , \qquad \hat W(\varphi) = W(\hat \varphi) = T(\check{\hat \varphi}) = T(\varphi) . $$
Demek ki her dönüşüm öbürünü geri alır ve ikisi de birebir örtendir. Bu, 1. maddeyi ispatlar.

Adım 4: zayıf-yıldız süreklilik. Topoloji, normlu bir uzayın duali için N7'de olduğu gibi tanımlanan @eq:tdis-weak-star topolojisidir. $\varphi_1, \dots, \varphi_r \in \mathcal{S}(\mathbb{R}^n)$ ve $\varepsilon > 0$ için $|\hat S(\varphi_i) - \hat T(\varphi_i)| < \varepsilon$ koşulu, $|S(\hat \varphi_i) - T(\hat \varphi_i)| < \varepsilon$ koşuludur. Demek ki $S \mapsto \hat S$, $V(T; \hat \varphi_1, \dots, \hat \varphi_r; \varepsilon)$'u $V(\hat T; \varphi_1, \dots, \varphi_r; \varepsilon)$'un içine götürür ve her $T$'de süreklidir. $\check \varphi_i$ ile aynı akıl yürütme ters dönüşümün sürekliliğini verir. Bu, 2. maddeyi ispatlar.

Adım 5: $L^2$'ye kısıtlama. @prop:tdis-agreement önermesinin 2. maddesi gereğince $T \in L^2(\mathbb{R}^n)$ için $\hat T = \mathcal{F} T$'dir. Plancherel teoremi, yani @thm:plch-plancherel gereğince $\mathcal{F}$, $L^2(\mathbb{R}^n)$'den kendi üzerine üniter bir operatördür. Demek ki $\hat T \in L^2$'dir ve iç çarpımlar eşittir. Tersine, $\hat T \in L^2(\mathbb{R}^n)$ olsun. $\mathcal{F}$ örten olduğundan bir $f \in L^2(\mathbb{R}^n)$ için $\hat T = \mathcal{F} f = \hat f$ olur. 1\. madde gereğince dönüşüm $\mathcal{S}'(\mathbb{R}^n)$ üzerinde birebirdir, dolayısıyla $T = f$ olur.
:::

@fig:tdis-milestone içindeki resim dört uzayı gösteriyor. Dönüşüm bunların üçünü korur, $L^1(\mathbb{R}^n)$'yi ise $C_0$'ın içine taşır.

::: figure fig:tdis-milestone {fig=n8-tdis-milestone width=0.9}
Dört uzay üzerinde dönüşüm. Gri bir çizgi bir uzayı üstündeki daha büyük bir uzaya bağlar. Burada $C_0$, sonsuzda limiti $0$ olan sürekli fonksiyonların uzayıdır. $L^1$'deki ok birebirdir, ama $C_0$ üzerine örten değildir. Öbür üç ok birebir örtendir.
:::

## Teoremi okumak

İspat kısadır, çünkü iş $\mathcal{S}(\mathbb{R}^n)$ üzerinde yapılmıştı. 4\. adımdaki süreklilik açık kümeler üzerine bir ifadedir, dolayısıyla yalnızca diziler için değil, ağlar için de geçerlidir. Diziler için, $\mathcal{S}'(\mathbb{R}^n)$'de $T_k \to T$ olmasının ancak ve ancak $\hat T_k \to \hat T$ ise geçerli olduğunu söyler. Bunu @prop:tdis-principal-value önermesinin ispatında kullandık.

Ters dönüşümün üssünün işareti zıttır, dolayısıyla $\hat{\hat T}$, $T$'nin yansıması, yani $\varphi \mapsto T(\tilde \varphi)$ fonksiyonelidir. Dört kez uygulanan dönüşüm, $L^2$ üzerinde olduğu gibi, birim dönüşümdür. $\hat T = U$ olan ve çift distribüsyon olan bir $T$ için $\hat U = T$ olur.

İki ılımlı distribüsyonun dönüşümleri aynıysa kendileri eşittir. Demek ki $T$ için bir denklem $\hat T$ için çözülüp sonra geri dönüştürülebilir; Kısım 8.6 ve 8.8 bunu yapar. $T$'nin ılımlı olduğu varsayımı orada kaldırılamaz. $\mathbb{R}$ üzerinde $e^x$ fonksiyonu $T' = T$ denklemini çözer, oysa ılımlı bir çözüm için $(2\pi i \xi - 1) \hat T = 0$, dolayısıyla $\hat T = 0$ ve $T = 0$ olur.

::: check chk:tdis-milestone
1. $T \in \mathcal{S}'(\mathbb{R}^n)$ tek distribüsyon olsun, yani $T(\tilde \varphi) = -T(\varphi)$ olsun. $\hat{\hat T} = -T$ olduğunu gösterin.
2. $\mathcal{S}(\mathbb{R}^n)$ yerine $C_c^\infty(\mathbb{R}^n)$ konursa ispatın hangi adımı bozulur?
3. Ne $T$'nin ne de $\hat T$'nin bir fonksiyon olduğu bir $T \in \mathcal{S}'(\mathbb{R})$ bulun.
:::
