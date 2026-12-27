---
title: En küçük iç model
source: content/F9-forcing/02-constructible-universe/05-cstr-minimal.md
source_hash: "f7cfb9f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N$, ZF'yi sağlayan ve bütün ordinalleri içeren geçişken bir sınıf olsun. $N$ içinde yaşayan biri, Kısım 2.3'teki inşayı orada yapabilir. $\emptyset$ ile başlar, tanımlanabilir alt kümeleri tekrar tekrar oluşturur ve $N$'nin $L_0^N, L_1^N, L_2^N, \dots$ aşamalarını elde eder. Bunlar bizimkilerden farklı mıdır? Bir kümenin tanımlanabilir alt kümeleri, @prop:cstr-def-absolute gereğince, onun için ve bizim için aynıdır. Limit adımları birleşimlerdir. Demek ki aynı aşamaları elde etmek zorundadır.

Bu kişi $\mathbf{L}$ içinde yaşıyorsa, her kümenin bir $L_\alpha$ içinde olduğunu bulur. “Her küme inşa edilebilirdir” der.

::: definition def:cstr-v-equals-l (İnşa edilebilirlik aksiyomu)
$\forall x\, \exists \alpha\ (\alpha \text{ bir ordinaldir} \wedge x \in L_\alpha)$ önermesine **inşa edilebilirlik aksiyomu** (axiom of constructibility) denir. Bunun için $\mathbf{V} = \mathbf{L}$ yazarız.
:::

$\mathbf{V}$ ve $\mathbf{L}$ harfleri sınıftır, ama $\mathbf{V} = \mathbf{L}$ kümeler teorisinin dilinde bir cümledir. Bu cümlede $L_\alpha$, özyinelemenin formülüyle açık olarak yazılır.

::: proposition prop:cstr-l-absolute (Aşamalar mutlaktır)
$M$, kuvvet kümesi aksiyomu dışındaki ZF aksiyomlarının içinde doğru olduğu geçişken bir sınıf olsun. O zaman her $\alpha \in M$ ordinali için $L_\alpha \in M$ ve $L_\alpha^M = L_\alpha$ olur. Bunun için bu aksiyomların belli bir sonlu $\Lambda_L$ listesi yeterlidir.
:::

::: proof
Her $\alpha$ ordinali için şu eşitlik vardır:
$$ L_\alpha = \bigcup_{\beta < \alpha} \operatorname{Def}(L_\beta) . $$ {#eq:cstr-one-clause}
$\alpha = 0$ için iki taraf da boştur. $\alpha = \gamma + 1$ için, $\operatorname{Def}(L_\beta) = L_{\beta + 1}$ kümeleri, $\beta \le \gamma$ olmak üzere, sonuncularının, yani $L_{\gamma + 1}$ kümesinin alt kümeleridir. Bir limit $\alpha$ için $L_{\beta + 1}$ aşamalarının birleşimi, $\alpha$'nın altındaki bütün aşamaların birleşimidir. Böylece tek bir kural, @def:cstr-l içindeki üç durumun yerini alır.

Bu, $\mathbf{Ord}$ üzerinde $\in$ bağıntısıyla yapılan bir özyinelemedir. $\alpha$'nın öncülleri $\alpha$ kümesinin kendisini oluşturur. Adım, parametresiz bir formülle verilir: $s$, tanım kümesi $\alpha$ olan bir fonksiyon ise $G(\alpha, s) = \bigcup \{\operatorname{Def}(s(\beta)) : \beta \in \alpha\}$, değilse $G(\alpha, s) = \emptyset$. $\alpha, s \in M$ ise, @prop:cstr-def-absolute gereğince her $\operatorname{Def}(s(\beta))$, $M$'nin içindedir ve orada aynı anlama gelir. $M$ içindeki yerine koyma ve birleşim aksiyomları gereğince $G(\alpha, s) \in M$ de olur ve $G$, $M$ için mutlaktır. Şimdi @thm:absm-recursion içindeki madde 2, $\alpha \mapsto L_\alpha$ fonksiyonunun $M$ için mutlak olduğunu söyler. @rem:absm-finite-list ve @prop:cstr-def-absolute için yapılan aynı açıklama gereğince, ispat sonlu sayıda aksiyom kullanır.
:::

$M$'nin anladığı anlamda $\mathbf{L}$ sınıfı $\mathbf{L}^M = \bigcup_{\alpha \in M} L_\alpha$ sınıfıdır. Demek ki yalnızca $M$'nin ordinallerine bağlıdır. $M$ bütün ordinalleri içeriyorsa $\mathbf{L}^M = \mathbf{L}$ olur. $M$, $M \cap \mathbf{Ord} = \delta$ olan bir küme ise, $\delta$ bir limit ordinaldir ve $\mathbf{L}^M = L_\delta$ olur.

::: theorem thm:cstr-minimal (L en küçük iç modeldir)
1. $\mathbf{V} = \mathbf{L}$ cümlesi $\mathbf{L}$ içinde doğrudur.
2. $N$ bir iç model ise $\mathbf{L} \subseteq N$ ve $\mathbf{L}^N = \mathbf{L}$ olur.
:::

Madde 1, ZF'nin bir teoremidir. Madde 2'de $N$ bir formülle verilir, bu yüzden bu bir şemadır.

::: proof
*Madde 1.* @thm:cstr-zf gereğince ZF aksiyomları $\mathbf{L}$ içinde doğrudur ve $\mathbf{L}$ geçişkendir. $x \in \mathbf{L}$ olsun. $x \in L_\alpha$ olan bir $\alpha$ ordinali vardır ve $\alpha \in \mathbf{L}$ olur. @prop:cstr-l-absolute, $M = \mathbf{L}$ için $L_\alpha^{\mathbf{L}} = L_\alpha$ eşitliğini verir. Demek ki “$x \in L_\alpha$” önermesi $\mathbf{L}$ içinde doğrudur. $x$, $\mathbf{L}$'nin herhangi bir elemanı olduğundan, $\forall x\, \exists \alpha\ x \in L_\alpha$ cümlesi $\mathbf{L}$ içinde doğrudur.

*Madde 2.* $x \in \mathbf{L}$ ve $x \in L_\alpha$ olsun. $N$ bütün ordinalleri içerdiğinden $\alpha \in N$ olur. @prop:cstr-l-absolute, $M = N$ için $L_\alpha \in N$ olduğunu verir. $N$ geçişken olduğundan $x \in N$ olur. Demek ki $\mathbf{L} \subseteq N$. $\mathbf{L}^N$ ise $L_\alpha^N = L_\alpha$ kümelerinin, $\alpha \in N$ olmak üzere, birleşimidir. Bunlar bütün aşamalardır.
:::

@fig:cstr-minimal, madde 2'yi üç iç model için gösteriyor.

::: figure fig:cstr-minimal {fig=f9-cstr-minimal width=0.95}
Her birinin içinde $\mathbf{L}$ bulunan üç iç model. Ordinalleri aynıdır, genişlikleri farklıdır. Bunların herhangi birinde inşa edilebilir kümeleri kuran biri aynı $\mathbf{L}$ sınıfını elde eder.
:::

$\mathbf{V} = \mathbf{L}$ olan bir evrende $\mathbf{V}$'nin kendisinden daha küçük bir iç model yoktur. Bu yüzden iç modellerle $\mathbf{V} = \mathbf{L}$ cümlesinin değillemesinin tutarlı olduğunu gösteremeyiz. Cohen'in 1963 tarihli yöntemi öbür yönde ilerler ve bir modeli büyütür.

::: corollary cor:cstr-v-equals-l (V = L, ZF'ye göre tutarlıdır)
1. ZF ile $\mathbf{V} = \mathbf{L}$ aksiyomundan oluşan teori tutarsızsa ZF tutarsızdır.
2. ZF, $\mathbf{V} = \mathbf{L}$ aksiyomuyla birlikte seçim aksiyomunu ispatlar.
:::

::: proof
Madde 1 için @thm:absm-relative-consistency teoremini $T = \mathrm{ZF}$ ile, ZF ve $\mathbf{V} = \mathbf{L}$ cümlesinden oluşan $S$ teorisiyle ve $\mathbf{L}$ sınıfıyla kullanırız. Sınıf, parametresiz bir formülle verilir ve ZF onun boş olmadığını ispatlar. ZF, ZF'nin her $\varphi$ aksiyomu için $\varphi^{\mathbf{L}}$ cümlesini @thm:cstr-zf gereğince, $(\mathbf{V} = \mathbf{L})^{\mathbf{L}}$ cümlesini de @thm:cstr-minimal gereğince ispatlar.

Madde 2 için $x$ bir küme olsun. $\mathbf{V} = \mathbf{L}$ gereğince $x \in L_\alpha$ olan sonsuz bir $\alpha$ vardır ve o zaman $x \subseteq L_\alpha$ olur. @prop:cstr-levels içindeki madde 4 gereğince $L_\alpha$ ile $|\alpha|$ ordinali arasında birebir örten bir fonksiyon vardır. Bu fonksiyon $x$'in bir iyi sıralamasını verir. Demek ki her kümenin bir iyi sıralaması vardır ve bu, seçim aksiyomunu gerektirir (@thm:cho-equivalence).
:::

Demek ki ZF tutarlıysa ZFC de tutarlıdır. Seçim aksiyomu, daha önce orada olmayan bir çelişki getirmez. Madde 2'de her küme kendi iyi sıralamasını alır. Kısım 3.2 daha iyisini yapar: bütün $\mathbf{L}$ sınıfının bir iyi sıralamasını tanımlar.

## L'nin kardinalleri

::: example ex:cstr-cardinals (L'nin, kardinal olmayabilen bir kardinali)
$\omega_1^{\mathbf{L}}$, $\mathbf{L}$'nin sayılamaz dediği en küçük ordinal olsun. Demek ki $\mathbf{L}$ içinde $\omega$'dan onun üzerine örten bir fonksiyon yoktur.

$\mathbf{V}$'nin her $\kappa$ kardinali $\mathbf{L}$'nin de bir kardinalidir: $\mathbf{L}$'de $\kappa$'dan, $\kappa$'dan küçük bir ordinal üzerine birebir örten bir fonksiyon olsaydı, aynı birebir örten fonksiyon $\mathbf{V}$'de de olurdu. Demek ki $\omega_1$, $\mathbf{L}$'nin sayılamaz bir kardinalidir ve $\omega_1^{\mathbf{L}} \le \omega_1$ olur. Öbür yön geçerli olmayabilir. $\omega$'dan $\omega_1^{\mathbf{L}}$ üzerine örten bir fonksiyon bir kümedir ve $\mathbf{L}$'de böyle bir fonksiyon yokken $\mathbf{V}$'de olabilir. O zaman $\omega_1^{\mathbf{L}}$ sayılabilir bir ordinaldir.

ZFC içinde hangi durumun geçerli olduğuna karar veremeyiz. $\mathbf{V} = \mathbf{L}$ ise $\omega_1^{\mathbf{L}} = \omega_1$ olur. Bölüm 4 ve 5, bir modele, $\omega$'dan önceden verilmiş bir ordinalin üzerine örten yeni bir fonksiyon ekler ve böyle bir genişlemede $\omega_1^{\mathbf{L}}$ sayılabilir olabilir.
:::

Aynı örnek neyin mutlak olmadığını gösterir. $\alpha \mapsto L_\alpha$ fonksiyonu $\mathbf{L}$'de ve $\mathbf{V}$'de aynıdır, ama $\alpha \mapsto \omega_\alpha$ fonksiyonunun aynı olması gerekmez.

::: pitfall
$\mathbf{L}$ küçük değildir. Her aşama yalnızca az sayıda yeni küme alır, ama $\mathbf{L}$ bir öz sınıftır ve bütün ordinalleri içerir. $\mathbf{V} = \mathbf{L}$ ise bütün kümeleri içerir. ZFC'deki hiçbir şey bize $\mathbf{L}$'de bir kümenin eksik olduğunu söylemez.
:::

::: check chk:cstr-minimal
1. $N_1$ ve $N_2$ iç modeller olsun. $\mathbf{L} \subseteq N_1 \cap N_2$ olduğunu gösterin.
2. $M$, ZF'nin $M \cap \mathbf{Ord} = \delta$ olan sayılabilir geçişken bir modeli olsun. $\mathbf{L}^M$ nedir? ZF'nin bir modeli midir?
3. @thm:cstr-minimal içindeki madde 2'nin ispatı neden $N$'nin bütün ordinalleri içermesine ihtiyaç duyar?
4. “$\mathbf{V} = \mathbf{L}$, $\mathbf{L}$ içinde doğrudur” önermesi neden tanım gereği doğru değildir?
:::
