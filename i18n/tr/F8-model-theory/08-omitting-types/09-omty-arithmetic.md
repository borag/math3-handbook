---
title: Aritmetik modelleri
source: content/F8-model-theory/08-omitting-types/09-omty-arithmetic.md
source_hash: "8a08440c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm doğru aritmetikle başladı. Bu kısım $\mathsf{PA}$'nın (@def:pa-peano-arithmetic) modellerine geri döner ve belirli bir biçimi olan genişlemeler kurmak için tip atlama teoremini kullanır. Sonra Gödel cümlesinin yanlış olduğu bir modele bakar.

## Uç genişlemeler

$\mathfrak{M} \preccurlyeq \mathfrak{N}$, $\mathsf{PA}$'nın modelleri olsun. $N \setminus M$'nin her elemanı $M$'nin her elemanının üstündeyse $\mathfrak{N}$, $\mathfrak{M}$'nin bir **uç genişleme**sidir (end extension). Buna denk olarak, $b \in N$, $a \in M$ ve $b < a$ ise $b \in M$ olur. Standart modeli Kısım 8.1'deki gibi standart kısımla özdeşleştirirsek, @prop:pa-standard-initial önermesinin 2. maddesi gereğince doğru aritmetiğin her modeli standart modelin bir uç genişlemesidir.

Teoremin ispatı bir modelin içinde bir güvercin yuvası ilkesi gerektirir. Bu ilkede $\psi(x, y)$, parametreleri $M$'den olan bir $\mathcal{L}_A$-formülüdür. @def:pa-induction-schema tanımının tümevarım aksiyomları $\forall y_1 \cdots \forall y_m$ ile başladığından, $\mathfrak{M}$ içinde parametreli formüller için de geçerlidir.

::: lemma lem:omty-pigeonhole (Bir modelde güvercin yuvası ilkesi)
$\mathfrak{M} \models \mathsf{PA}$, $\psi(x, y)$, parametreleri $M$'den olan bir $\mathcal{L}_A$-formülü ve $z \in M$ olsun. $\mathfrak{M} \models \forall b \, \exists y > b \, \exists x < z \, \psi(x, y)$ olduğunu varsayalım. O zaman $\mathfrak{M} \models \exists x < z \, \forall b \, \exists y > b \, \psi(x, y)$ olur.
:::

::: proof
$\theta(z)$, $\forall b \, \exists y > b \, \exists x < z \, \psi \to \exists x < z \, \forall b \, \exists y > b \, \psi$ formülü olsun. Bütün $z$'ler için $\mathfrak{M} \models \theta(z)$ olduğunu $\mathfrak{M}$ içinde tümevarımla ispatlarız. @prop:pa-order önermesinin, $\mathfrak{M}$ içinde geçerli olan maddelerini kullanırız.

*Başlangıç.* Hiçbir $x$ için $x < 0$ değildir: madde 4 gereğince $0 \leq x$ olur ve $x < 0$ ile birlikte madde 1 $x < x$ verir. Demek ki $\theta(0)$'ın varsayımı yanlıştır ve $\theta(0)$ geçerlidir.

*Adım.* $\theta(z)$'yi ve $\theta(S(z))$'nin varsayımını kabul edelim. Madde 3 gereğince $x < S(z)$, $x < z$ ya da $x = z$ demektir. $\forall b \, \exists y > b \, \psi(z, y)$ geçerliyse $x = z$ işe yarar, çünkü madde 3 gereğince $z < S(z)$ olur. Geçerli değilse, bütün $y > b_0$ için $\neg \psi(z, y)$ olan bir $b_0$ alın. $b$ verildiğinde $b' = \max(b, b_0)$ olsun; bu, madde 2 gereğince vardır. Varsayım, $\psi(x, y)$ olan $y > b'$ ve $x < S(z)$ verir. Burada $y > b_0$ olduğundan $x \neq z$, dolayısıyla $x < z$ olur ve madde 1 gereğince $y > b$ olur. Demek ki $\theta(z)$'nin varsayımı geçerlidir ve $\theta(z)$ bir $x < z$ verir; madde 1 gereğince $x < S(z)$ olur.
:::

::: theorem thm:omty-end-extension (MacDowell ve Specker)
$\mathsf{PA}$'nın her sayılabilir $\mathfrak{M}$ modelinin, sayılabilir olan bir has elemanter uç genişlemesi vardır [@macdowellspecker1961].
:::

::: proof
$c$ yeni bir sabit ve sayılabilir $\mathcal{L}_A(M) \cup \{c\}$ dilinde $T = \operatorname{Th}(\mathfrak{M}_M) \cup \{m < c : m \in M\}$ olsun. $T$'nin sonlu bir parçası, $c$ söz ettiği sonlu sayıda $m$'nin üstünde alınınca, $\mathfrak{M}_M$ içinde doğrudur, dolayısıyla @thm:lsk-compactness gereğince $T$'nin bir modeli vardır. $a \in M$ için şöyle olsun:
$$ \Sigma_a(x) = \{x < a\} \cup \{x \neq m : m \in M\} . $$
$\Sigma_a$, $T$'nin bir kısmi tipi değilse $T$'nin her modeli onu atlar. Hiçbir $\Sigma_a$'nın $T$ üzerinde yalıtılmış olmadığını gösteririz. $\varphi(x, y)$, parametreleri $M$'den olan bir $\mathcal{L}_A$-formülü olmak üzere $\varphi(x, c)$'nin $\Sigma_a$'yı yalıttığını varsayalım.

*Adım 1.* $Y$, $\mathfrak{M} \models \exists x < a \, \varphi(x, y)$ olan $y \in M$'lerin kümesi olsun. Bir $b \in M$ için $Y$'nin hiçbir elemanının $b$'nin üstünde olmadığını varsayalım. O zaman $\forall y > b \, \neg \exists x < a \, \varphi(x, y)$ cümlesi $\operatorname{Th}(\mathfrak{M}_M)$ içinde, $b < c$ de $T$ içindedir. Demek ki $T \models \neg \exists x < a \, \varphi(x, c)$ olur. $T \models \forall x \, (\varphi(x, c) \to x < a)$ ile birlikte bu $T \models \neg \exists x \, \varphi(x, c)$ verir. Ama $T \cup \{\exists x \, \varphi(x, c)\}$'nin bir modeli vardır. Demek ki $\mathfrak{M} \models \forall b \, \exists y > b \, \exists x < a \, \varphi(x, y)$ olur.

*Adım 2.* $z = a$ ile @lem:omty-pigeonhole gereğince, $M$ içinde $\mathfrak{M} \models \forall b \, \exists y > b \, \varphi(m, y)$ olan bir $m < a$ vardır.

*Adım 3.* $T \cup \{\varphi(m, c)\}$'nin sonlu bir parçasını alın. Bu parça sonlu sayıda $m_i < c$ cümlesinden söz eder ve Adım 2 gereğince bütün $m_i$'lerin üstünde olan ve $\mathfrak{M} \models \varphi(m, y)$ olan bir $y \in M$ vardır. $c$ $y$ olarak yorumlanınca $\mathfrak{M}_M$ yapısı bu sonlu parçayı sağlar. Demek ki @thm:lsk-compactness gereğince $T \cup \{\varphi(m, c)\}$'nin bir modeli vardır. Ama $T \models \forall x \, (\varphi(x, c) \to x \neq m)$, dolayısıyla $T \models \neg \varphi(m, c)$ olur. Bu bir çelişkidir.

Sayılabilir çoklukta $a \in M$ vardır. $T$'nin kısmi tipi olan $\Sigma_a$'lara uygulanan @thm:omty-omitting-types gereğince $T$ teorisinin her $\Sigma_a$'yı atlayan sayılabilir bir $\mathfrak{N}'$ modeli vardır. Bunun $\mathcal{L}_A(M)$'ye indirgemesi $\operatorname{Th}(\mathfrak{M}_M)$'nin bir modelidir, dolayısıyla @prop:mstr-diagram gereğince $\mathcal{L}_A$'ya indirgemesi olan $\mathfrak{N}$'yi $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olacak biçimde alabiliriz. $c^{\mathfrak{N}'}$ elemanı $M$'nin üstündedir, dolayısıyla genişleme hastır. $b \in N$ ve $b < a \in M$ ise $b$, $\Sigma_a$'yı gerçeklemez, dolayısıyla $b \in M$ olur.
:::

@ex:omty-arithmetic-omit ile karşılaştırın. Orada yeni $c$ sabitinin altındaki yeni bir elemanın tipini $S(x) = c$ yalıtır. Burada $a$ sınırı eski bir elemandır ve tipi hiçbir formül yalıtamaz. @fig:omty-end-extension genişlemeyi gösterir.

::: figure fig:omty-end-extension {fig=f8-omty-end-extension width=0.85}
Bir has elemanter uç genişleme. Eski $\mathfrak{M}$ modeli $\mathfrak{N}$'nin bir başlangıç dilimidir. Aralarında $c$'nin değeri de olan yeni elemanların hepsi $M$'nin üstündedir. $\mathfrak{N}$ her $\Sigma_a$ tipini atladığından, hiçbir yeni eleman eski bir $a$ elemanının altındaki bir boşluğa düşmez.
:::

Teorem, sayılabilir ordinaller boyunca tekrar tekrar kullanılabilir.

::: corollary cor:omty-omega-one-like (Alef bir büyüklüğünde bir model)
$\mathsf{PA}$'nın, $\aleph_1$ büyüklüğünde olan ve her elemanının altında sayılabilir çoklukta eleman bulunan bir modeli vardır.
:::

::: proof
$\mathfrak{M}_0 = \mathfrak{N}$ olsun. Sayılabilir bir $\alpha$ ordinali için $\mathfrak{M}_{\alpha+1}$, $\mathfrak{M}_\alpha$'nın sayılabilir bir has elemanter uç genişlemesi olsun (@thm:omty-end-extension). Bir $\lambda < \omega_1$ limiti için $\mathfrak{M}_\lambda$, $\alpha < \lambda$ olan $\mathfrak{M}_\alpha$'ların birleşimi olsun. @thm:crd-union-bound gereğince sayılabilirdir. $\beta$ üzerinde tümevarımla, bütün $\alpha < \beta$ için $\mathfrak{M}_\beta$, $\mathfrak{M}_\alpha$'nın bir elemanter uç genişlemesidir. Limitlerde elemanter olmayı @thm:mstr-elementary-chain verir. $\mathfrak{M}_\lambda$'nın $a \in M_\alpha$'nın altındaki bir elemanı, $\alpha \leq \gamma < \lambda$ olan bir $M_\gamma$'nın içindedir, dolayısıyla tümevarım varsayımı gereğince $M_\alpha$ içindedir.

$\mathfrak{M}$, $\alpha < \omega_1$ olan bütün $\mathfrak{M}_\alpha$'ların birleşimi olsun. @thm:mstr-elementary-chain gereğince $\mathsf{PA}$'nın bir modelidir. Her adım yeni bir eleman ekler, dolayısıyla $|M| \geq \aleph_1$ olur. @thm:crd-union-bound ve @thm:crd-hessenberg gereğince $|M| \leq \aleph_1 \cdot \aleph_0 = \aleph_1$ olur. Her $a \in M$ bir $M_\alpha$'nın içindedir ve yukarıdakiyle aynı akıl yürütme, $a$'nın altındaki bütün elemanların sayılabilir $M_\alpha$ kümesinin içinde olduğunu gösterir.
:::

Yukarı doğru Löwenheim-Skolem teoremi $\aleph_1$ büyüklüğünde modeller verir, ama böyle bir modelde bir elemanın altında sayılamaz çoklukta eleman bulunabilir. Bu sonuç ise uzun ve ince bir model verir.

## Gödel cümlesinin yanlış olduğu bir model

$G$, F2'nin Bölüm 11'indeki $G_{\mathsf{PA}}$ Gödel cümlesi olsun; onun için $\mathsf{Q} \vdash G \leftrightarrow \neg \mathrm{Prov}_{\mathsf{PA}}(\overline{\ulcorner G \urcorner})$ olur (@def:inc-provability-predicate).

::: proposition prop:omty-not-godel (Gödel cümlesinin değillemesinin bir modeli)
1. $\mathsf{PA} \cup \{\neg G\}$ teorisinin sayılabilir bir modeli vardır.
2. $\mathsf{PA} \cup \{\neg G\}$'nin her modeli standart olmayandır.
3. $\mathsf{PA} \cup \{\neg G\}$'nin her $\mathfrak{M}$ modelinde $\mathfrak{M} \models \mathrm{Prf}_{\mathsf{PA}}[c, \ulcorner G \urcorner]$ olan bir $c$ vardır ve böyle her $c$ standart olmayandır.
:::

::: proof
1. $\mathfrak{N}$ yapısı $\mathsf{PA}$'nın bir modelidir, dolayısıyla $\mathsf{PA}$ @cor:fnd-consistent-if-model gereğince tutarlıdır. @thm:inc-first teoreminin 1. maddesi gereğince $\mathsf{PA} \nvdash G$ olur. Demek ki $\mathsf{PA} \cup \{\neg G\}$ tutarlıdır ve @cor:henk-strong-completeness gereğince bir modeli vardır. Modelleri sonsuzdur, dolayısıyla @thm:mstr-downward sayılabilir bir model verir.
2. @thm:inc-first teoreminin 1. maddesi gereğince $\mathfrak{N} \models G$ olur. Demek ki $\neg G$'nin bir modeli $\mathfrak{N}$'ye izomorf değildir ve @prop:pa-standard-initial önermesinin 3. maddesi gereğince standart olmayandır.
3. $\mathsf{PA}$ teorisi $\mathsf{Q}$'nun aksiyomlarını ispatlar, dolayısıyla $\mathfrak{M}$ bunları ve $\neg G$'yi sağlar; demek ki $\mathfrak{M} \models \exists x \, \mathrm{Prf}_{\mathsf{PA}}(x, \overline{\ulcorner G \urcorner})$ olur. $c$ bir tanık olsun. $\mathsf{PA} \nvdash G$ olduğundan @def:inc-provability-predicate tanımından sonraki ikinci olgu, her $n \in \mathbb{N}$ için $\mathsf{Q} \vdash \neg \mathrm{Prf}_{\mathsf{PA}}(\bar{n}, \overline{\ulcorner G \urcorner})$ verir. Demek ki $c$ bir sayı teriminin değeri değildir.
:::

Madde 3, @chk:inc-road içindeki 2. soruyu cevaplar. $c$ elemanı yalnızca $\mathfrak{M}$'nin içinde “$G$'nin bir ispatını kodlar”. $\mathfrak{N}$ içinde “bir türetimin kodudur” diyen formülü sağlar. Ama $c$ standart olmayandır, dolayısıyla sonlu bir türetimi kodlamaz ve $\mathsf{PA}$, $G$'yi ispatlamaz.

Bu bölümün sözcükleriyle, $T = \mathsf{PA} \cup \{\neg G\}$ ve $\Sigma(x) = \{x \neq \bar{n} : n \in \mathbb{N}\}$ olsun. $\mathrm{Prf}_{\mathsf{PA}}(x, \overline{\ulcorner G \urcorner})$ formülü $\Sigma$'yı $T$ üzerinde yalıtır. $T$'nin her modelinde bu formülü sağlayan bir eleman vardır ve bu eleman $\Sigma$'yı gerçekler. Bu, yeniden madde 2'dir.

::: check chk:omty-arithmetic

1. $\mathfrak{N}$'nin bir has elemanter uç genişlemesi, doğru aritmetiğin standart olmayan bir modeliyle aynı şey midir?
2. @thm:omty-end-extension ispatında, $a$ standart olduğunda $\Sigma_a$ neden $T$'nin bir kısmi tipi değildir?
3. @cor:omty-omega-one-like sonucunun modeli her $\mathfrak{M}_\alpha$'nın bir uç genişlemesi midir?
:::
