---
title: "Sanal karakterler"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/07-chor-virtual.md
source_hash: "2787b45d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karakterlerin toplamları ve çarpımları karakterdir, ama farkları öyle değildir. $S_3$'te $\operatorname{sgn} - 1$, bir yansımada $-2$, $1$'de $0$ değerini alır. Karakteri bu olan bir temsilin derecesi $0$ olurdu, dolayısıyla temsil $0$, karakteri de $0$ olurdu. Farklar yine de yararlıdır, çünkü bir karakterin bildiğimiz parçalarını çıkarmamızı sağlarlar.

::: definition def:chor-virtual (Sanal karakter)
$G$'nin iki karakterinin $\chi - \psi$ farkına $G$'nin bir **sanal karakter**i (virtual character) denir. Sanal karakterler $R(G) \subset \mathcal{C}(G)$ kümesini oluşturur.
:::

::: lean def:chor-virtual
:::

Her karakter indirgenemez karakterlerin bir toplamıdır; bu yüzden sanal karakterler, $a_\chi \in \mathbb{Z}$ olmak üzere indirgenemez karakterlerin $\sum_{\chi}a_\chi\chi$ tam sayı katsayılı bileşimleridir. @thm:chor-basis gereğince bu katsayılar tektir. Demek ki $R(G)$, tabanı $\operatorname{Irr}(G)$ olan bir serbest değişmeli gruptur. @prop:chor-constructions gereğince çarpma altında kapalıdır, bu yüzden bir halkadır: sanal karakterler halkası. Bir sanal karakter ancak ve ancak bütün katsayıları en az $0$ ise bir karakterdir.

::: proposition prop:chor-virtual-irreducible (Sanal karakterlerin indirgenemezliği) {lean="none: the proof needs that the irreducible characters are an orthonormal basis of the virtual characters, which is left to a later pass"}
$\theta \in R(G)$, $\langle \theta, \theta \rangle = 1$ ve $\theta(1) > 0$ olsun. O zaman $\theta$ indirgenemez bir karakterdir.
:::

::: proof
$a_\chi$ tam sayılarıyla $\theta = \sum_\chi a_\chi\chi$ yazalım. @thm:chor-orthogonality gereğince $\langle \theta, \theta \rangle = \sum_\chi a_\chi^2$ olur. Tam sayıların karelerinin bir toplamı ancak bir $a_\chi$, $\pm 1$ ve ötekiler $0$ iken $1$'dir. Demek ki tek bir $\chi \in \operatorname{Irr}(G)$ için $\theta = \pm\chi$'dir. $\theta(1) > 0$ ve $\chi(1) > 0$ olduğundan işaret $+$'dır.
:::

İki koşul da gereklidir. $-\chi$ sanal karakterinin normu $1$'dir ama kendisi bir karakter değildir; $\theta(1) > 0$ koşulu onu dışlar. Normu $1$ olan ama $R(G)$ içinde olmayan bir sınıf fonksiyonu, örneğin $\frac{1}{\sqrt{2}}(1 + \operatorname{sgn})$, da bir karakter olmayabilir.

Önerme, indirgenemez karakterleri tablo olmadan bulur. $S_4$'te Kısım 3.4'ün $\varepsilon = 6, 2, 2, 0, 0$ ayrıt karakterini ve $\pi = 4, 2, 0, 1, 0$ nokta karakterini alın. O zaman $\varepsilon - \pi = 2, 0, 2, -1, 0$ olur; normu $\frac{1}{24}(4 + 0 + 3 \cdot 4 + 8 \cdot 1 + 0) = 1$ ve $1$'deki değeri $2$'dir. Demek ki $\varepsilon - \pi$ indirgenemez bir karakterdir; gerçekten de $\chi_2$'dir. $S_3$'te düzlemin $3, 1, 0$ simetrik karesinden aşikâr karakter çıkarılınca $2, 0, -1$, yani yine düzlem kalır. Bölüm 4 bu yöntemi $A_5$'in tablosunu tamamlamak için kullanır; Bölüm 5 ise indüklenmiş karakterlerden sanal karakterler kurar.

Küp ikinci bir örnek verir. $\varphi = 3, 1, 3, 0, 1$, $S_4$'ün üç karşılıklı yüz çifti üzerindeki karakteri olsun; bu, Kısım 3.4'e göre $1 + \chi_2$'dir. O zaman $\varepsilon - \varphi = 3, 1, -1, 0, -1$ olur; normu $\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$ ve $1$'deki değeri $3$'tür. Demek ki indirgenemezdir. Bu $\chi_3$'tür; burada noktalar kullanılmadan bulunmuştur.

Norm, bir sanal karakterin indirgenemez olmaktan ne kadar uzak olduğunu da ölçer. $\langle \theta, \theta \rangle = 2$ ise iki farklı indirgenemez $\chi$ ve $\psi$ karakteri için $\theta = \pm\chi \pm \psi$ olur, çünkü $2$'yi tam sayıların karelerinin toplamı olarak yazmanın tek yolu $1 + 1$'dir. $S_4$ için $\theta = \pi - 1 - \operatorname{sgn} = 2, 2, -2, -1, 0$ sanal karakterinin normu $\frac{1}{24}(4 + 24 + 12 + 8 + 0) = 2$'dir. $\langle \theta, \chi_3 \rangle = 1$ olduğundan bu, $\chi_3 - \operatorname{sgn}$'dir ve bir karakter değildir.

::: check chk:chor-virtual
1. $2, 0, -1$ eksi $1, 1, 1$, $S_3$'ün bir karakteri midir?
2. Bütün $\theta, \psi \in R(G)$ için $\langle \theta, \psi \rangle$'nin bir tam sayı olduğunu gösterin.
3. $S_4$ için $\chi_3 \cdot \chi_3$'ü $\operatorname{Irr}(S_4)$'ün tam sayı katsayılı bir bileşimi olarak yazın.
:::
