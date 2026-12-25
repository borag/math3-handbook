---
title: Easton çarpımı
source: content/F9-forcing/08-easton/05-east-product.md
source_hash: "a1125f64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi birçok kardinali aynı anda ele alıyoruz. Önce bir planın ne olduğunu kesin olarak söyleyelim.

::: definition def:east-function (Easton fonksiyonu)
Şu özellikleri olan bir $E$ fonksiyonuna **Easton fonksiyonu** (Easton function) denir.

- $E$'nin tanım kümesi sonsuz düzenli kardinallerden oluşan bir kümedir ve $E$'nin değerleri kardinallerdir.
- $\kappa \le \mu$ tanım kümesindeyse $E(\kappa) \le E(\mu)$ olur.
- Her $\kappa \in \operatorname{dom}(E)$ için $\operatorname{cf}(E(\kappa)) > \kappa$ olur.
:::

Üçüncü özellik $E(\kappa) > \kappa$ olmasını gerektirir. $M$ üzerinde zorlama yaparken $E \in M$ alırız ve tanımdaki bütün sözcükler $M$ içinde anlaşılır. Kısım 8.1'deki $(3, 5, 5, 7)$ listesi, tanım kümesi $\{\aleph_0, \aleph_1, \aleph_2, \aleph_3\}$ ve değerleri $\aleph_3, \aleph_5, \aleph_5, \aleph_7$ olan Easton fonksiyonudur.

Tanım kümesindeki her $\kappa$ için $2^\kappa = E(\kappa)$ yapan bir kısmi sıralı küme biliyoruz. Bütün bu kısmi sıralı kümelerin çarpımını istiyoruz. İki kardinal için bir koşul bir ikilidir. Sonsuz sayıda kardinal için, bir koşulun kaç yerde bir şey söyleyebileceğine karar vermeliyiz. Easton'ın cevabı yere bağlıdır.

::: definition def:east-product (Easton çarpımı)
$E$ bir Easton fonksiyonu olsun. *Easton çarpımı* $\mathbb{P}_E$, şu özellikleri olan bütün $p$ fonksiyonlarının kümesidir.

- $\operatorname{dom}(p) \subseteq \operatorname{dom}(E)$ ve her $\kappa \in \operatorname{dom}(p)$ için $p(\kappa) \in \operatorname{Fn}(E(\kappa) \times \kappa, 2, \kappa)$.
- Her düzenli $\theta$ kardinali için $|\operatorname{dom}(p) \cap \theta| < \theta$.

Sıralama şöyledir: $\operatorname{dom}(p) \supseteq \operatorname{dom}(q)$ ve her $\kappa \in \operatorname{dom}(q)$ için $p(\kappa) \supseteq q(\kappa)$ ise $p \le q$ olur. $\operatorname{dom}(p)$ kümesi $p$'nin desteğidir. Düzenli kardinallerden oluşan ve ikinci koşulu sağlayan bir kümeye **Easton desteği** (Easton support) denir.
:::

En büyük koşul boş fonksiyondur. $\kappa \notin \operatorname{dom}(p)$ ise $p$, $\kappa$'nın alt kümeleri hakkında hiçbir şey söylemez. Yani bu, $p(\kappa) = \emptyset$ ile aynı anlama gelir.

::: example ex:east-condition (Hangi desteklere izin verilir?)
$\operatorname{dom}(E)$, yeterince büyük bir kardinalin altındaki bütün düzenli kardinallerin kümesi olsun ve $X \subseteq \operatorname{dom}(E)$ olsun. $X$ ne zaman bir Easton desteğidir? Düzenli $\theta$ kardinallerine sırayla bakalım.

- $\theta = \omega$. $\omega$'nın altında sonsuz kardinal yoktur, bu yüzden $X \cap \omega = \emptyset$ olur.
- $\theta = \aleph_{\alpha + 1}$. $\theta$'nın altındaki sonsuz kardinaller, $\beta \le \alpha$ olan $\aleph_\beta$'lardır. Bunların sayısı $|\alpha + 1| \le \aleph_\alpha$'dır. Bu yüzden $|X \cap \theta| < \theta$ her $X$ için doğrudur.
- $\theta$ sayılamaz bir düzenli limit kardinaldir. $\theta$'nın altında $\theta$ tane düzenli kardinal vardır. Şimdi koşul bir şey söyler: $X \cap \theta$ kümesinin büyüklüğü $\theta$'dan küçük olmalıdır. $\theta$ düzenli olduğundan, bu ancak ve ancak $X \cap \theta$ kümesi $\theta$ içinde sınırlı ise doğrudur.

Demek ki $X = \{\aleph_n : n \in \omega\}$ kümesine izin verilir, $\alpha < \omega_1$ olan bütün $\aleph_{\alpha + 1}$'lerin kümesine de izin verilir. Hiçbir sayılamaz düzenli limit kardinal $\theta$, $\theta \le \sup \operatorname{dom}(E)$ eşitsizliğini sağlamıyorsa, her koşul bütün yerlerde konuşabilir. GCH, her sayılamaz düzenli limit kardinali erişilemez yapar, çünkü böyle bir kardinal o zaman bir güçlü limit kardinaldir. Bu yüzden GCH altında destek koşulu yalnızca erişilemez kardinaller hakkında bir şey söyler (@fig:east-support).
:::

::: figure fig:east-support {fig=f9-east-support width=0.92}
Easton çarpımının bir koşulu. Sütunlar düzenli kardinallerdir ve koyu bir bölüm $p(\kappa)$ parçasıdır. Erişilemez $\theta_0$ ve $\theta_1$ kardinallerinin altında destek sınırlıdır, bu yüzden her birinden önce boş bir aralık gelir. $\theta_0$'ın kendisinde koşul yeniden konuşabilir.
:::

## Çarpımı kesmek

Easton lemması iki çarpanlı bir çarpım ister. Her düzenli $\lambda$ için $\mathbb{P}_E$'yi $\lambda$'da keseriz. $p \in \mathbb{P}_E$ için $p^{\le \lambda}$, $p$'nin $\kappa \le \lambda$ kardinallerine kısıtlaması, $p^{> \lambda}$ ise $\kappa > \lambda$ kardinallerine kısıtlaması olsun. Şöyle tanımlayalım:
$$ \mathbb{P}_E^{\le \lambda} = \{p \in \mathbb{P}_E : \operatorname{dom}(p) \subseteq \lambda \cup \{\lambda\}\}, \qquad \mathbb{P}_E^{> \lambda} = \{p \in \mathbb{P}_E : \operatorname{dom}(p) \cap (\lambda \cup \{\lambda\}) = \emptyset\} . $$
Bunlar $\lambda$'daki alt parça ve üst parçadır (@fig:east-split). $\lambda$ koordinatı alt parçaya aittir.

::: lemma lem:east-split (λ'da kesmek)
GCH doğru olsun, $E$ bir Easton fonksiyonu olsun ve $\lambda$ sonsuz bir düzenli kardinal olsun.

1. $p \mapsto (p^{\le \lambda}, p^{> \lambda})$ dönüşümü, $\mathbb{P}_E$'den $\mathbb{P}_E^{\le \lambda} \times \mathbb{P}_E^{> \lambda}$ üzerine bir izomorfizmadır.
2. $\mathbb{P}_E^{> \lambda}$, $\lambda^+$-kapalıdır.
3. $\mathbb{P}_E^{\le \lambda}$, $\lambda^+$-zincir koşulunu sağlar.
:::

::: proof
*Madde 1.* Ters dönüşüm $(p, q) \mapsto p \cup q$ dönüşümüdür. $p \cup q$ fonksiyonu destek koşulunu sağlar, çünkü her sonsuz $\theta$ kardinali için, büyüklüğü $\theta$'dan küçük olan iki kümenin birleşiminin büyüklüğü de $\theta$'dan küçüktür. Her iki dönüşüm de sıralamayı korur.

*Madde 2.* $(p_\xi)_{\xi < \beta}$, üst parçada $\beta < \lambda^+$ olan azalan bir dizi olsun. Her koordinatta birleşimi alırız. $q$'nun tanım kümesi $\bigcup_{\xi < \beta} \operatorname{dom}(p_\xi)$ olsun ve $q(\kappa)$, $\kappa \in \operatorname{dom}(p_\xi)$ olan bütün $\xi$'ler üzerinden $p_\xi(\kappa)$'ların birleşimi olsun. $q$'nun bir koşul olduğunu kontrol edelim.

- *Koordinatlar.* $\kappa \in \operatorname{dom}(q)$ olsun. $p_\xi(\kappa)$ kümeleri artar, bu yüzden $q(\kappa)$ bir fonksiyondur. Bu fonksiyon, büyüklüğü $\kappa$'dan küçük olan en çok $\lambda$ tane kümenin birleşimidir. $\kappa > \lambda$ düzenli olduğundan $|q(\kappa)| < \kappa$ olur.
- *Destek.* $\theta$ düzenli olsun. $\theta \le \lambda$ ise $\operatorname{dom}(q) \cap \theta = \emptyset$ olur. $\theta > \lambda$ ise $\operatorname{dom}(q) \cap \theta$, büyüklüğü $\theta$'dan küçük olan en çok $\lambda$ tane kümenin birleşimidir. Bu yüzden büyüklüğü $\theta$'dan küçüktür, çünkü $\theta$ düzenlidir.

Demek ki $q$ üst parçadadır ve dizinin bir alt sınırıdır.

*Madde 3.* Alt parçanın bir $p$ koşulunu tek bir fonksiyon olarak yazarız. $I$, $\kappa \in \operatorname{dom}(E)$, $\kappa \le \lambda$, $\alpha < E(\kappa)$ ve $\xi < \kappa$ olan bütün $(\kappa, \alpha, \xi)$ üçlülerinin kümesi olsun. $\hat p$, tanımlı olduğu her yerde $\hat p(\kappa, \alpha, \xi) = p(\kappa)(\alpha, \xi)$ olan fonksiyon olsun.

$|\hat p| < \lambda$ olduğunu gösterelim. $\lambda$ koordinatındaki parça $p(\lambda)$'dır ve büyüklüğü $\lambda$'dan küçüktür. $\lambda$'nın altında, $\theta = \lambda$ için destek koşulu gereğince, $|\operatorname{dom}(p) \cap \lambda| < \lambda$ tane $\kappa$ koordinatı vardır. Bunların her biri, büyüklüğü $\kappa$'dan, dolayısıyla $\lambda$'dan küçük olan bir $p(\kappa)$ kümesi verir. $\lambda$ düzenli olduğundan, büyüklüğü $\lambda$'dan küçük olan ve sayısı $\lambda$'dan az olan kümelerin birleşiminin büyüklüğü $\lambda$'dan küçüktür. Demek ki $\hat p \in \operatorname{Fn}(I, 2, \lambda)$ olur.

$\hat p \cup \hat q$ bir fonksiyonsa $p$ ile $q$ bağdaşır: $r(\kappa) = p(\kappa) \cup q(\kappa)$ olan $r$ koşulu her ikisinin de altındadır. (İkisinden birinin tanımlı olmadığı yerde öbürünü alırız.) Bu yüzden $p$ ile $q$ bağdaşmıyorsa, $\hat p$ ile $\hat q$ da $\operatorname{Fn}(I, 2, \lambda)$ içinde bağdaşmaz. Alt parçadaki bir antizincir, $\operatorname{Fn}(I, 2, \lambda)$ içinde aynı büyüklükte bir antizincir verir. @cor:pcar-fn gereğince bu büyüklük en çok $2^{<\lambda}$'dır ve GCH gereğince $2^{<\lambda} = \lambda$ olur.
:::

Madde 3'te üç tür $\lambda$ vardır. $\lambda = \omega$ için en çok bir koordinat vardır ve bir ardıl kardinal için destek koşulu hiç iş çıkarmaz. Erişilemez bir $\lambda$ için $\hat p$'yi küçük yapan bu koşuldur. @cor:pcar-fn sonucunun arkasında Δ-sistemi lemması durur ve bu lemma $\lambda^{<\lambda} = \lambda$ olmasını ister. Zemin modeldeki GCH'nin kullanıldığı yer burasıdır.

::: figure fig:east-split {fig=f9-east-split width=0.92}
$\lambda$'da kesilmiş $\mathbb{P}_E$ çarpımı. Alt parçanın koordinatları $\kappa \le \lambda$'dır ve koşullarının büyüklüğü $\lambda$'dan küçüktür. Alt parça $\lambda^+$-cc'yi sağlar. Üst parçanın koordinatları $\kappa > \lambda$'dır ve üst parça $\lambda^+$-kapalıdır. $\lambda$'nın $M[G]$ içindeki bütün alt kümeleri alt parçadan gelir.
:::

::: example ex:east-full-support (Neden tam destek değil?)
Her $X \subseteq \operatorname{dom}(E)$ kümesine destek olarak izin verdiğimizi varsayalım. O zaman lemmanın 2. maddesi yine doğrudur. Madde 3'e ne olur?

GCH doğru olsun, $\theta$ ilk erişilemez kardinal olsun ve bütün düzenli $\kappa < \theta$ için $E(\kappa) = \kappa^{++}$ olsun. O zaman $\operatorname{dom}(E)$ kümesinin $\theta$ tane elemanı vardır. Her $d : \operatorname{dom}(E) \to 2$ için $p_d$ şu fonksiyon olsun:
$$ p_d(\kappa) = \{((0, 0), d(\kappa))\} \quad \text{şu değerlerin hepsi için: } \kappa \in \operatorname{dom}(E) . $$
Yani $p_d$ her koordinatta bir bit söyler. $d \ne e$ ise $d(\kappa) \ne e(\kappa)$ olan bir $\kappa$ vardır ve orada $p_d$ ile $p_e$ birbiriyle çelişir. Demek ki $p_d$'ler büyüklüğü $2^\theta = \theta^+$ olan bir antizincir oluşturur. Tam destekli çarpım $\theta^+$-zincir koşulunu sağlamaz ve $\lambda = \theta$ için madde 3 geçerli olmaz. Bu, bir kardinalin kaybolduğunu göstermez. İspatımızın $\theta^+$'yı korumanın bir yoluna sahip olmadığını gösterir.
:::

::: check chk:east-product
1. $E$'nin tanım kümesi $\{\aleph_0, \aleph_1\}$, değerleri $\aleph_3$ ve $\aleph_5$ olsun. $\mathbb{P}_E$'yi Kısım 8.3'teki kısmi sıralı kümelerle betimleyin.
2. Bütün $n \ge 1$ için $E(\aleph_n) = \aleph_\omega$ bir Easton fonksiyonu mudur? $E(\aleph_n) = \aleph_{\omega_n}$ bir Easton fonksiyonu mudur?
3. Bütün $n$ için $E(\aleph_n) = \aleph_{n + 2}$ olsun. $\aleph_1$'deki alt parçayı betimleyin. Bu parça hangi zincir koşulunu sağlar?
4. Lemma $\lambda$ koordinatını neden üst parçaya değil de alt parçaya koyar?
:::
