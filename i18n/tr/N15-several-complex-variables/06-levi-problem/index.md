---
title: "Levi problemi"
source: content/N15-several-complex-variables/06-levi-problem/index.md
source_hash: "7d62d8cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3 holomorfluk bölgesinin ne olduğunu söyler, Bölüm 4 ise her holomorfluk bölgesinin sağladığı bir koşul bulur: sözde dışbükeylik. Bu koşul gerçek fonksiyonların ikinci türevlerinden söz eder. Yeterli midir? Cevap evettir ve ispat, gerçek bir fonksiyondan $\Omega$ üzerinde holomorf fonksiyonlar üretmek zorundadır. Bu, @fig:lvpb-implications içindeki kalın oktur.

::: figure fig:lvpb-implications {fig=n15-lvpb-implications width=0.8}
Bir çember olarak ispat, adımları içeren kısımlarla birlikte. Yalnızca kalın ok $\bar\partial$-denklemini kullanır. Levi koşulu, $C^2$ sınıfından bir sınır gerektirir.
:::

Araç, $\bar\partial u = f$'nin bir ağırlıkla çözümüdür. Sözde dışbükey bir $\Omega$'da kompakt bir $K$ kümesi ve çoklu alt harmonik bir fonksiyonun $K$'den ayırdığı bir $a$ noktası alın. 1 sabitini $a$ yakınında kesiyor ve hatayı düzeltiyoruz. Ağırlığın $a$'da bir kutbu varsa ve ağırlık hatanın olduğu yerde büyükse sonuç, şunu sağlayan bir $F \in \mathcal{O}(\Omega)$'dır:
$$ F(a) = 1 \qquad \text{ve} \qquad \lvert F \rvert \le \varepsilon \text{, şu küme üzerinde: } K . $$ {#eq:lvpb-goal}
Çözüm, bu bir tek lemmadan birkaç satırda çıkar.

Aynı üç adım aynı türden başka problemleri de çözer: yaklaşım, bir hiperdüzlemden genişletme ve kutupları ya da değerleri verilen fonksiyonlar. Sıfırlar verildiğinde $\Omega$'nın topolojisi bizi durdurabilir; bunun bir örneğini göreceğiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir noktadaki değeri 1 olan ve kompakt bir küme üzerinde küçük olan holomorf bir fonksiyon yapmak ve sabitlerin hangi sırayla seçildiğini söylemek;
- holomorfluk bölgelerinin, holomorf dışbükey kümelerin ve sözde dışbükey kümelerin aynı olduğunu ispatlamak;
- düzlemin hangi kompakt kümelerinin polinomlara göre dışbükey olduğuna karar vermek ve bunlar üzerinde fonksiyonlara yaklaşmak;
- birinci Cousin problemini bir birimin ayrışımı ve bir $\bar\partial u = f$ denklemiyle çözmek;
- ikinci Cousin problemindeki topolojik engeli bulmak.

## Ön koşullar

Bu kitabın önceki bölümlerinden şunları kullanıyoruz:

- Bölüm 1: @thm:hsev-taylor, @thm:hsev-identity, @prop:hsev-dbar ve @eq:hsev-l2-bound;
- Bölüm 2: @thm:hart-figure, @thm:hart-laurent, @cor:hart-isolated ve @prop:hart-punctured;
- Bölüm 3: @def:dhol-domain, @lem:dhol-boundary, @def:dhol-hull, @thm:dhol-cartan-thullen, @prop:dhol-operations, @thm:dhol-reinhardt ve, Kısım 3.8 ile birlikte, @def:dhol-polynomial;
- Bölüm 4: @prop:plsh-operations, @prop:plsh-calculus, @thm:plsh-holomorphy, @cor:plsh-local, @prop:plsh-hartogs-domain, @thm:plsh-exhaustion, @cor:plsh-hull, @thm:plsh-levi ve @thm:plsh-tube;
- Bölüm 5: her şeyden önce @thm:dbar-smooth ile @lem:dbar-vanish ve @thm:dbar-hormander teoreminin ispatındaki 2. adım.

Bazı alıştırmalar @prop:plsh-narasimhan, @lem:plsh-strong, @cor:dbar-degenerate, @cor:dbar-local ve @lem:dbar-weyl sonuçlarını kullanır.

G4, pürüzsüz birimin ayrışımlarını verir, @thm:pou-partition-exists. N6'dan @thm:mct-monotone teoremini ve kutupsal koordinatları, @thm:cvar-polar, kullanıyoruz.

Önceki gibi $\mathcal{O}(\Omega)$, $\Omega$ üzerindeki holomorf fonksiyonların kümesi, $\lambda$ Lebesgue ölçüsü ve $\Delta$ birim disktir. Program `examples/N15/levi-problem/` içindedir.
