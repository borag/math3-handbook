---
title: "Kurulan temsillerin karakterleri"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/02-chor-constructions.md
source_hash: "8a7dc6d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, eski temsillerden toplamlar, dualler, tensör çarpımları ve doğrusal dönüşüm uzayları yoluyla yeni temsiller kurar. Bunların karakterleri blok matrislerin izlerinden çıkar.

::: proposition prop:chor-constructions (Kurulan temsillerin karakterleri)
$V$ ve $W$, $G$'nin karakterleri $\chi_V$ ve $\chi_W$ olan temsilleri olsun. O zaman her $g \in G$ için:

1. $\chi_{V \oplus W}(g) = \chi_V(g) + \chi_W(g)$;
2. $\chi_{V^{*}}(g) = \overline{\chi_V(g)}$;
3. $\chi_{V \otimes W}(g) = \chi_V(g)\chi_W(g)$;
4. $\chi_{\operatorname{Hom}(V, W)}(g) = \overline{\chi_V(g)}\,\chi_W(g)$.
:::

::: proof
1. Önce $V$'nin, sonra $W$'nin bir tabanından oluşan tabanda, $g$'nin $V \oplus W$ üzerindeki matrisi, blokları $\rho(g)$ ve $\sigma(g)$ olan blok köşegen matristir. Bunun izi, blokların izlerinin toplamıdır.
2. @def:rgal-dual gereğince $\rho^{*}(g)$'nin dual tabandaki matrisi $\rho(g^{-1})^{\mathsf{T}}$'dir. Devriğin izi aynıdır, dolayısıyla $\chi_{V^{*}}(g) = \chi_V(g^{-1})$ olur ve bu, @prop:chor-basic gereğince $\overline{\chi_V(g)}$'dir.
3. @def:rgal-tensor gereğince $g$'nin matrisi, $A = \rho(g)$ ile $B = \sigma(g)$'nin $A \otimes B$ Kronecker çarpımıdır. Köşegen blokları $a_{ii}B$'dir, dolayısıyla izi $\sum_i a_{ii}\operatorname{tr}B = \operatorname{tr}A \cdot \operatorname{tr}B$ olur.
4. $\operatorname{Hom}(V, W)$, @prop:rgal-dual-tensor-hom gereğince $V^{*} \otimes W$'ye denktir ve denk temsillerin karakteri aynıdır. Şimdi 2. ve 3. maddeleri uygulayın.
:::

::: lean prop:chor-constructions
:::

Demek ki $G$'nin temsillerinin karakterleri toplama ve çarpma altında kapalıdır. Örneğin $S_3$'ün işaret temsilinin düzlemle tensör çarpımının karakteri $\operatorname{sgn} \cdot \chi$'dir ve bu yine $2, 0, -1$'dir. $S_3$'ün düzleminin kendisiyle tensör çarpımının karakteri $\chi^2 = 4, 0, 1$'dir.

## Simetrik ve dış kareler

$V \otimes V$ tensör karesinin $\tau(u \otimes v) = v \otimes u$ yer değiştirme dönüşümü vardır. A2, @prop:wedge-tensor-square gereğince $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ olur; burada $\mathrm{Sym}$ ve $\mathrm{Alt}$, $\tau t = t$ ve $\tau t = -t$ olan tensörlerdir. Ayrıca $\mathrm{Sym} \cong S^2 V$ ve $\mathrm{Alt} \cong \Lambda^2 V$'dir. Yer değiştirme dönüşümü her $\rho(g) \otimes \rho(g)$ ile değişmelidir, bu yüzden iki parça da alt temsildir. Bunlara temsilin $S^2 V$ simetrik karesi ve $\Lambda^2 V$ dış karesi deriz.

::: proposition prop:chor-sym-alt (Simetrik ve dış kareler) {lean="none: Mathlib has no symmetric or exterior square of a representation"}
$\chi$, $V$'nin karakteri olsun. O zaman her $g \in G$ için şu geçerlidir:
$$ \chi_{S^2 V}(g) = \frac{\chi(g)^2 + \chi(g^2)}{2}, \qquad \chi_{\Lambda^2 V}(g) = \frac{\chi(g)^2 - \chi(g^2)}{2}. $$
:::

::: proof
$g$'yi sabitleyin. @prop:chor-basic gereğince $V$'nin, $\rho(g)e_i = \lambda_i e_i$ olan bir $e_1, \dots, e_n$ tabanı vardır. $i \le j$ olan $e_i \otimes e_j + e_j \otimes e_i$ tensörleri $\mathrm{Sym}$'in, $i < j$ olan $e_i \otimes e_j - e_j \otimes e_i$ tensörleri $\mathrm{Alt}$'ın bir tabanıdır. $g$ elemanı bunların her birini $\lambda_i\lambda_j$ ile çarpar. Demek ki
$$ \chi_{S^2 V}(g) = \sum_{i \le j}\lambda_i\lambda_j, \qquad \chi_{\Lambda^2 V}(g) = \sum_{i < j}\lambda_i\lambda_j. $$
Şimdi $\chi(g)^2 = (\sum_i \lambda_i)^2 = \sum_i \lambda_i^2 + 2\sum_{i<j}\lambda_i\lambda_j$ olur; $\rho(g^2)$'nin özdeğerleri $\lambda_i^2$ olduğundan $\chi(g^2) = \sum_i \lambda_i^2$'dir. İki toplamı buradan çözün.
:::

İki değerin toplamı $\chi(g)^2$'dir; $S^2 V \oplus \Lambda^2 V = V \otimes V$ olduğundan böyle olması gerekir. $g = 1$'de bunlar $n(n+1)/2$ ve $n(n-1)/2$ derecelerini verir.

$S_3$'ün $V$ düzlemi için $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanlarının kareleri sırasıyla $1$, $1$ ve $(1\ 2\ 3)$ elemanlarının sınıflarındadır. Demek ki $\chi(g^2) = 2, 2, -1$ ve $\chi(g)^2 = 4, 0, 1$ olur. Simetrik karenin karakteri $3, 1, 0$, dış karenin karakteri ise $1, -1, 1$, yani $\operatorname{sgn}$'dir.

$S_4$'ün, karakteri $\chi = 3, 1, -1, 0, -1$ olan standart temsili için beş sınıfın kareleri sırasıyla $1$, $1$, $1$, $(1\ 2\ 3)$ ve $(1\ 2)(3\ 4)$ elemanlarının sınıflarındadır. Demek ki $\chi(g^2) = 3, 3, 3, 0, -1$ olur ve sonucu @fig:chor-sym-alt gösterir: $S^2 V$'nin karakteri $6, 2, 2, 0, 0$, $\Lambda^2 V$'nin karakteri $3, -1, -1, 0, 1$'dir. Kısım 3.4 ikisini de parçalarına ayırır.

::: figure fig:chor-sym-alt {fig=a8-chor-sym-alt width=0.95}
$S_4$'ün $V$ standart temsili için $V \otimes V$, $S^2 V$ ve $\Lambda^2 V$'nin karakterleri, beş sınıfın üstünde çubuklar olarak. Her sütunda $S^2 V$ ve $\Lambda^2 V$ çubuklarının toplamı $V \otimes V$ çubuğudur: $9 = 6 + 3$, $1 = 2 - 1$, $1 = 2 - 1$, $0 = 0 + 0$ ve $1 = 0 + 1$.
:::

## Sınıf fonksiyonları

Karakterler eşlenik sınıfları üzerinde sabittir, bu yüzden bu özelliği taşıyan fonksiyonların bir uzayında bulunurlar.

::: definition def:chor-class-function (Sınıf fonksiyonu)
Her $g, h \in G$ için $\varphi(hgh^{-1}) = \varphi(g)$ olan bir $\varphi: G \to \mathbb{C}$ fonksiyonuna $G$ üzerinde bir **sınıf fonksiyonu** (class function) denir. Sınıf fonksiyonları $\mathcal{C}(G)$ karmaşık vektör uzayını oluşturur.
:::

::: lean def:chor-class-function
:::

Bir sınıf fonksiyonu, $G$'nin $C_1, \dots, C_r$ sınıfları üzerindeki değerleriyle belirlidir ve bu değerler serbestçe seçilebilir. Demek ki sınıfların gösterge fonksiyonları $\mathcal{C}(G)$'nin bir tabanıdır ve $\dim \mathcal{C}(G) = r$, yani sınıf sayısıdır. Bu, $S_3$ için $3$, $S_4$ için $5$'tir. @prop:chor-basic gereğince her karakter bir sınıf fonksiyonudur; karakterlerin her toplamı ve her farkı da öyledir. Kısım 3.5, indirgenemez karakterlerin $\mathcal{C}(G)$'nin bir tabanı olduğunu gösterir.

::: check chk:chor-constructions
1. $S_3$'ün $V$ düzlemi için $V \otimes V^{*}$'ın karakterini bulun.
2. $S_n$ için $\operatorname{sgn} \otimes \operatorname{sgn}$'nin karakteri nedir?
3. Hangi $n$ dereceleri için $\Lambda^2 V$, $0$'a eşittir?
:::
