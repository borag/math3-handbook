---
title: H.s. dereceler
source: content/F5-computability/11-turing-degrees/07-tdeg-structure.md
source_hash: "47708454"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

H.s. dereceler $\mathbf{0}$ ile $\mathbf{0}'$ arasında yer alır. $A$ ve $B$ h.s. kümeler ise $A \oplus B$ de öyledir, dolayısıyla iki h.s. derecenin birleşimi de h.s. derecedir. Friedberg ve Muchnik sıralamanın doğrusal olmadığını gösterdi. Onların yöntemi, biraz daha özenle uygulandığında çok daha fazlasını verir. Üç sonucu ispatsız olarak ifade ediyoruz.

::: theorem thm:tdeg-sacks (Sacks yoğunluk teoremi; ispatsız) {lean="none: the book states this result without a proof"}
$\mathbf{a} < \mathbf{b}$ olan h.s. dereceler için $\mathbf{a} < \mathbf{c} < \mathbf{b}$ olacak şekilde bir h.s. derece $\mathbf{c}$ vardır [@sacks1964].
:::

Demek ki $\mathbf{0}$'ın üstünde en küçük bir h.s. derece yoktur ve $\mathbf{a} < \mathbf{b}$ olan herhangi iki h.s. derece arasında sonsuz çoklukta h.s. derece vardır. İspat, sonsuz kez zarar görebilen gereksinimler kullanır. Bir yıl önce Sacks *bölme teoremini* ispatlamıştı: $\mathbf{b} > \mathbf{0}$ olan her h.s. derece, $\mathbf{b}$'nin altında yer alan karşılaştırılamaz iki h.s. derecenin birleşimidir [@sacks1963].

::: theorem thm:tdeg-minimal-pair (Minimal ikililer; ispatsız) {lean="none: the book states this result without a proof"}
Öyle $\mathbf{a}, \mathbf{b} > \mathbf{0}$ h.s. dereceleri vardır ki ikisinin de altında olan tek derece $\mathbf{0}$'dır [@lachlan1966; @yates1966].
:::

Böyle $\mathbf{a}$ ve $\mathbf{b}$ bir *minimal ikili* oluşturur. Bir minimal ikilide, hem derecesi $\mathbf{a}$ olan bir kümeden hem de derecesi $\mathbf{b}$ olan bir kümeden hesaplanabilen bir küme karar verilebilirdir. Lachlan ve Yates sonucu birbirinden bağımsız olarak buldu. H.s. derecelerle ilgili birçok soru hâlâ açıktır ve hesaplanabilirlik üzerine olan lisansüstü cilt sonsuz zarar yöntemini ele alır.

::: check chk:tdeg-structure
1. @thm:tdeg-friedberg-muchnik teoremindeki $A$ için $\mathbf{a} = \deg(A)$ olsun. $\mathbf{0} < \mathbf{c} < \mathbf{a}$ olan bir h.s. derece $\mathbf{c}$ var mıdır?
2. Bir minimal ikili $\mathbf{0}'$ içerebilir mi?
3. $\mathbf{0}'$, karşılaştırılamaz iki h.s. derecenin birleşimi midir? Bu dereceler $\mathbf{0}'$'ın kesin olarak altında mıdır?
:::
