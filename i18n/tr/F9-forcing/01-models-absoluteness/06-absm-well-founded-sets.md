---
title: İyi temelli kümeler
source: content/F9-forcing/01-models-absoluteness/06-absm-well-founded-sets.md
source_hash: "a80e256d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi, öbür aksiyomlar bir çelişkiye yol açmıyorsa temel aksiyomunun da yol açamayacağını göstermek için Kısım 1.2'deki yöntemi kullanıyoruz. Bu kısımda temel aksiyomu olmadan ZF içinde çalışıyoruz. Aksini söylemedikçe seçim aksiyomu kullanılmaz.

## Aşamaların dışındaki kümeler

Temel aksiyomu olmadan $x = \{x\}$ olan bir $x$ kümesi bulunabilir. Bu kümenin yalnız bir elemanı vardır, o da $x$'in kendisidir. Rankını arayalım: $\operatorname{rank}(x)$, her elemanın rankından büyük olan en küçük ordinaldir, bu yüzden $\operatorname{rank}(x)$'ten büyük olurdu. Demek ki $x$'in rankı yoktur ve $x$ hiçbir $V_\alpha$ aşamasında değildir. Aksiyomlar böyle bir $x$'in var olduğunu çürütmez. Yönlendirmeli bir ispat @exr:absm-quine-atom alıştırmasındadır.

$V_\alpha$ aşamaları ordinaller üzerinde özyineleme ile tanımlanır (@def:cum-stage). F3'te ordinal, $\in$ ile iyi sıralanmış geçişken bir küme olarak tanımlanır. Bu yüzden ordinaller teorisi, ordinaller üzerinde özyineleme ve aşamalar temel aksiyomunu gerektirmez. Aynısı, bir aşamada bulunan kümeler için, aşamalar ve rank hakkında @prop:cum-stage-transitive ve @prop:cum-rank-properties içindeki olgular için de geçerlidir.

::: definition def:absm-wf (İyi temelli kümelerin sınıfı)
$\mathrm{WF}$, en az bir $\alpha$ ordinali için $x \in V_\alpha$ olan bütün $x$ kümelerinin sınıfı olsun. $\mathrm{WF}$'nin elemanlarına *iyi temelli kümeler* denir.
:::

Temel aksiyomu $\mathrm{WF}$'nin her şey olduğunu söyler: F3, bu aksiyomdan $\mathbf{V} = \mathrm{WF}$ eşitliğini ispatlar (@thm:cum-foundation-hierarchy).

::: lemma lem:absm-wf ($\mathrm{WF}$'nin elemanları ve alt kümeleri)
1. $\mathrm{WF}$ geçişkendir ve bütün ordinalleri içerir.
2. Bir $x$ kümesi $\mathrm{WF}$'nin alt kümesiyse $x \in \mathrm{WF}$ olur.
3. Bir $x$ kümesi ancak ve ancak $\in$ bağıntısı $\{x\} \cup \operatorname{TC}(x)$ üzerinde iyi temelli ise $\mathrm{WF}$'dedir.
:::

::: proof
*Madde 1.* Her $V_\alpha$ geçişkendir, bu yüzden birleşimleri de geçişkendir. $\alpha$'nın rankı $\alpha$'dır, bu yüzden $\alpha \in V_{\alpha + 1}$ olur.

*Madde 2.* Yerine koyma aksiyomu gereğince $\{\operatorname{rank}(y) + 1 : y \in x\}$ bir ordinaller kümesidir. $\alpha$ bu kümenin supremumu olsun. O zaman her $y \in x$ için $\operatorname{rank}(y) < \alpha$ olur. Demek ki $x \subseteq V_\alpha$ ve $x \in V_{\alpha + 1}$ olur.

*Madde 3.* $x \in \mathrm{WF}$ olsun. O zaman madde 1 gereğince $\{x\} \cup \operatorname{TC}(x) \subseteq \mathrm{WF}$ olur. Bu kümenin boş olmayan bir $X$ alt kümesinin, rankı en küçük olan bir $y$ elemanı vardır. Hiçbir $z \in X$, $y$'nin elemanı değildir, çünkü öyle olsaydı rankı daha küçük olurdu. Demek ki $y$, $X$ içinde $\in$-minimaldir. Tersine, $\in$ bağıntısı $\{x\} \cup \operatorname{TC}(x)$ üzerinde iyi temelli olsun ve $X$, bu kümenin $\mathrm{WF}$'de olmayan elemanlarının kümesi olsun. $X$ boş değilse $\in$-minimal bir $y$ elemanı vardır. $y$'nin her elemanı $\operatorname{TC}(x)$ içindedir ve $X$'te değildir, bu yüzden $\mathrm{WF}$'dedir. Madde 2 gereğince $y \in \mathrm{WF}$ olur, bu ise bir çelişkidir. Demek ki $X$ boştur ve $x \in \mathrm{WF}$ olur.
:::

Madde 3 bu adı açıklar. Bir $x = \{x\}$ kümesi için $\in$ bağıntısı $\{x\}$ üzerinde iyi temelli değildir. $a \ne b$ olmak üzere $a = \{b\}$ ve $b = \{a\}$ ise $\{a, b\}$ kümesinin minimal elemanı yoktur.

## Bütün aksiyomlar WF'de doğrudur

::: theorem thm:absm-wf ($\mathrm{WF}$ modeli)
Temel aksiyomu olmadan ZF, ZF'nin her aksiyomunun $\mathrm{WF}$'ye görelileştirilmiş hâlini ispatlar. Teoriye seçim aksiyomunu eklersek, teori $\mathrm{WF}$'de seçim aksiyomunu da ispatlar.
:::

Bu, Kısım 1.2'deki birinci anlamıyla bir şemadır: $\mathrm{WF}$ bir küme değildir.

::: proof
$\mathrm{WF}$ geçişken bir sınıftır, bu yüzden @prop:absm-axiom-tests içindeki testleri kullanırız. O önermenin 2 ile 6 arasındaki maddeleri ve 8 numaralı maddesi, madde 1'deki genişleme aksiyomu ve madde 7'nin ilk cümlesi $\mathbf{V}$'de temel aksiyomunu kullanmaz. Kullandığımız maddeler bunlardır. Her durumda bize gereken küme $\mathrm{WF}$'nin bir alt kümesidir, bu yüzden @lem:absm-wf madde 2 gereğince $\mathrm{WF}$'nin bir elemanıdır.

*Genişleme aksiyomu* sağlanır, çünkü $\mathrm{WF}$ geçişkendir.

*Temel aksiyomu.* $x \in \mathrm{WF}$ boş olmasın ve $y \in x$ en küçük ranklı olsun. $z \in y$ ise $\operatorname{rank}(z) < \operatorname{rank}(y)$ olur, bu yüzden $z \notin x$ olur. Demek ki $y \cap x = \emptyset$ olur.

*Ayırma.* Bir $A \in \mathrm{WF}$ kümesinin bir alt kümesi, $\mathrm{WF}$'nin de alt kümesidir.

*Çiftleme ve birleşim.* $a, b, A \in \mathrm{WF}$ ise $\{a, b\}$ ve $\bigcup A$, $\mathrm{WF}$'nin alt kümeleridir.

*Kuvvet kümesi.* $A \in \mathrm{WF}$ olsun. Her $x \subseteq A$, $\mathrm{WF}$'nin bir alt kümesidir, bu yüzden $\mathrm{WF}$'dedir. Demek ki $\mathcal{P}(A)$, $\mathrm{WF}$'nin bir alt kümesidir.

*Yerine koyma.* $A \in \mathrm{WF}$ olsun ve $\psi^{\mathrm{WF}}$ her $x \in A$ için tek bir $y \in \mathrm{WF}$ versin. $\mathbf{V}$'deki yerine koyma ve ayırma aksiyomları gereğince bu $y$'lerin $B$ kümesi vardır. Bu küme $\mathrm{WF}$'nin bir alt kümesidir.

*Sonsuzluk.* $\omega \in \mathrm{WF}$ olur, çünkü $\mathrm{WF}$ bütün ordinalleri içerir.

*Seçim.* $A \in \mathrm{WF}$ boş olmayan kümelerin bir kümesi olsun ve $f$, $A$ için bir seçim fonksiyonu olsun. $f$'nin elemanları, $X \in \mathrm{WF}$ ve $f(X) \in \mathrm{WF}$ olmak üzere $(X, f(X))$ ikilileridir. Çiftleme adımını iki kez kullanınca bu ikililerin $\mathrm{WF}$'de olduğu görülür. Demek ki $f \subseteq \mathrm{WF}$ olur.
:::

::: corollary cor:absm-foundation-consistent (Temel aksiyomu zararsızdır)
Temel aksiyomu olmadan ZF tutarlıysa ZF tutarlıdır. Temel aksiyomu olmadan ZFC tutarlıysa ZFC tutarlıdır.
:::

::: proof
@thm:absm-relative-consistency teoremini uygulayın. Birinci iddia için $S$ ZF, $T$ temel aksiyomu olmadan ZF, $N$ ise $\mathrm{WF}$'dir. $T$, $\mathrm{WF}$'nin boş olmadığını ispatlar, çünkü $\emptyset \in V_1$ olur. @thm:absm-wf gereğince $T$, $S$'nin her aksiyomunu $\mathrm{WF}$'de ispatlar. İkinci iddia, her iki teoriye de seçim aksiyomu eklenerek aynı biçimde elde edilir.
:::

Bölüm 2 ve 3'te $\mathrm{WF}$'nin yerini $\mathbf{L}$ sınıfı alır. Bir sonraki kısımdan başlayarak, F3'ün yaptığı gibi, temel aksiyomunu yeniden varsayıyoruz ve o zaman $\mathbf{V} = \mathrm{WF}$ olur.

::: check chk:absm-well-founded-sets
1. $a \ne b$ olmak üzere $a = \{b\}$ ve $b = \{a\}$ olsun. $a$, $\{a, 1\}$, $\emptyset$ ve $a \cap b$ kümelerinden hangileri $\mathrm{WF}$'dedir?
2. @thm:absm-wf ispatı, yerine koyma adımı dışında, $\mathbf{V}$'deki yerine koyma aksiyomunu nerede kullanır?
3. Yukarıdaki sonuçta $\mathrm{WF}$ yerine bir $V_\alpha$ kümesi kullanmak neden mümkün değildir?
:::
