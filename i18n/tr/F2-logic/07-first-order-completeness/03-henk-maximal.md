---
title: Maksimal Henkin teorileri
source: content/F2-logic/07-first-order-completeness/03-henk-maximal.md
source_hash: "40470f9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Planın ikinci adımı, Bölüm 4'teki Lindenbaum lemmasını $\mathcal{L}^{+}$ dilinin cümleleri için yineler. Cümlelerin bir listesine, maksimal tutarlılığın birinci mertebeden biçimine ve maksimalliğin verdiği özelliklere ihtiyacımız var; bu özelliklerin şimdi niceleyiciler için iki maddesi daha vardır.

## Tanık dilinin cümleleri sayılabilirdir

::: lemma lem:henk-formulas-countable (Tanık dili sayılabilirdir)
$\mathcal{L}$ sayılabilir olsun. O zaman $\mathcal{L}^{+}$ sayılabilirdir ve $\mathcal{L}^{+}$ dilinin cümleleri kümesi de sayılabilirdir. Yani $\mathcal{L}^{+}$ dilinin her cümlesinin yer aldığı bir $\sigma_0, \sigma_1, \sigma_2, \dots$ listesi vardır.
:::

::: proof
$\mathcal{L}$ sayılabilir olduğu için, mantıksal sembollerden ve $\mathcal{L}$ dilinin sembollerinden $\mathbb{N}$'ye giden bire bir bir $e$ dönüşümü vardır. $\mathcal{L}^{+}$ dilinin sembolleri üzerinde bir $e^{+}$ dönüşümünü, aşamalar üzerinde özyinelemeyle tanımlayalım. Eski bir $s$ sembolü için $e^{+}(s) = 2 e(s)$ olsun. $\mathcal{L}_n$ dilinin $s_1 \cdots s_k$ sembol dizgisine $\gamma(e^{+}(s_1), \dots, e^{+}(s_k))$ sayısı verilir. Burada $\gamma$, @prop:card-finite-sequences önermesindeki bire bir dönüşümdür ve $\sigma$ dizgisinin sayısını $\langle \sigma \rangle$ ile yazarız. $\mathcal{L}_n$ dilinin bir $\sigma$ cümlesinin $c_\sigma$ tanığı için $e^{+}(c_\sigma) = 2 \langle \sigma \rangle + 1$ olsun. $n$ üzerinde tümevarımla $e^{+}$, $\mathcal{L}_n$ dilinin sembolleri üzerinde bire birdir. Bu yüzden $\sigma \mapsto \langle \sigma \rangle$ dönüşümü $\mathcal{L}_n$ dilinin dizgileri üzerinde bire birdir. Çift ve tek sayılar çakışmadığı için $e^{+}$, $\mathcal{L}_{n + 1}$ üzerinde de bire birdir. Böylece $e^{+}$, $\mathcal{L}^{+}$ üzerinde bire birdir ve $\mathcal{L}^{+}$ sayılabilirdir. $\mathcal{L}^{+}$ dilinin cümleleri üzerinde $\sigma \mapsto \langle \sigma \rangle$ dönüşümü de bire birdir, dolayısıyla cümleler kümesi sayılabilirdir. Bu küme sonsuzdur, çünkü sonsuz sayıdaki tanığın her biri $c$ için $c = c$ cümlesini içerir.
:::

İspatta hiçbir seçim yapılmaz: $\mathcal{L}^{+}$ dilinin her sembolünün sayısı bir formülle verilir. Bu, bir programın cümleleri listelemesi gereken @sec:henk-consequences kısmı için önemlidir.

## Tanıklı maksimal tutarlı teoriler

::: definition def:henk-henkin-theory (Maksimal tutarlı teori ve Henkin teorisi)
$T$, $\mathcal{L}'$ dilinde bir teori olsun. $T$ tutarlıysa ve $\mathcal{L}'$ dilinin $\sigma \notin T$ olan her $\sigma$ cümlesi için $T \cup \{\sigma\}$ tutarsızsa, $T$'ye *maksimal tutarlı teori* denir. $\mathcal{L}'$ dilinin her $\exists x \, \varphi$ cümlesi için $\mathcal{L}'$ dilinin $T \vdash \exists x \, \varphi \to \varphi[c/x]$ olan bir $c$ sabit sembolü varsa, $\mathcal{L}'$ dilindeki $T$ teorisine **Henkin teorisi** (Henkin theory) denir.
:::

::: lean def:henk-henkin-theory
:::

$\mathcal{L}$ dilindeki her $T$ teorisi için $\mathcal{L}^{+}$ dilindeki $T \cup W$ teorisi bir Henkin teorisidir, çünkü $\mathcal{L}^{+}$ dilinin her $\exists x \, \varphi$ cümlesinin tanık aksiyomu $W$ içindedir. $\mathcal{L}^{+}$ dilindeki her daha büyük teori de bir Henkin teorisidir. $\mathcal{L}$ dilindeki $T$ teorisi genellikle bir Henkin teorisi değildir: $\mathcal{L} = \{P\}$ dilinde hiç sabit yoktur.

::: proposition prop:henk-maximal-properties (Maksimal tutarlı Henkin teorilerinin özellikleri)
$T^{*}$, $\mathcal{L}'$ dilinde maksimal tutarlı bir Henkin teorisi olsun. $\mathcal{L}'$ dilinin bütün $\sigma$ ve $\tau$ cümleleri ve $x$ dışında serbest değişkeni olmayan her $\varphi$ formülü için:

1. $T^{*} \vdash \sigma$ ise $\sigma \in T^{*}$;
2. $\bot \notin T^{*}$;
3. $\sigma$ ve $\neg \sigma$ cümlelerinden tek biri $T^{*}$ içindedir;
4. $\sigma \wedge \tau \in T^{*}$ ancak ve ancak $\sigma \in T^{*}$ ve $\tau \in T^{*}$ ise;
5. $\sigma \vee \tau \in T^{*}$ ancak ve ancak $\sigma \in T^{*}$ ya da $\tau \in T^{*}$ ise;
6. $\sigma \to \tau \in T^{*}$ ancak ve ancak $\sigma \notin T^{*}$ ya da $\tau \in T^{*}$ ise;
7. $\exists x \, \varphi \in T^{*}$ ancak ve ancak bir kapalı $t$ terimi için $\varphi[t/x] \in T^{*}$ ise;
8. $\forall x \, \varphi \in T^{*}$ ancak ve ancak her kapalı $t$ terimi için $\varphi[t/x] \in T^{*}$ ise.
:::

::: proof
Madde 1'den 6'ya kadar ispatlar, formüllerin yerine cümleler konarak @prop:psc-maximal-properties önermesindeki ispatlardır. Bu ispatlar Bölüm 3'ün kurallarını, kesmeyi ve @prop:psc-consistent-iff önermesindeki olguları kullanır; bunlar teoriler için de doğrudur (@sec:fnd-theories).

7. $\exists x \, \varphi \in T^{*}$ olsun. $T^{*}$ bir Henkin teorisi olduğu için bir $c$ sabiti için $T^{*} \vdash \exists x \, \varphi \to \varphi[c/x]$ olur. Böylece ${\to}\mathrm{E}$ kuralı $T^{*} \vdash \varphi[c/x]$ verir. Madde 1'den $\varphi[c/x] \in T^{*}$ çıkar ve $c$ bir kapalı terimdir. Tersine, bir kapalı $t$ terimi için $\varphi[t/x] \in T^{*}$ olsun. Kapalı bir terim $x$ için yerine konabilir olduğundan ${\exists}\mathrm{I}$ kuralı $T^{*} \vdash \exists x \, \varphi$ verir ve madde 1'den $\exists x \, \varphi \in T^{*}$ çıkar.
8. $\forall x \, \varphi \in T^{*}$ ise $t$ terimiyle ${\forall}\mathrm{E}$ kuralı $T^{*} \vdash \varphi[t/x]$ verir ve madde 1 uygulanır. Tersine, $\forall x \, \varphi \notin T^{*}$ olsun. Madde 3'ten $\neg \forall x \, \varphi \in T^{*}$ olur. @prop:fnd-quantifier-negation önermesinin 1. maddesinden ve buradaki madde 1'den $\exists x \, \neg \varphi \in T^{*}$ çıkar. $(\neg \varphi)[t/x] = \neg \varphi[t/x]$ olduğundan madde 7'den bir kapalı $t$ terimi için $\neg \varphi[t/x] \in T^{*}$ olur. Madde 3'ten $\varphi[t/x] \notin T^{*}$ çıkar.
:::

::: lean prop:henk-maximal-properties
:::

Madde 7 ve 8, sağlama tanımındaki $\exists$ ve $\forall$ maddelerinin biçimindedir; yalnızca elemanların yerinde kapalı terimler vardır. Tanıklar madde 7'de soldan sağa yön için gereklidir. Madde 8 de madde 7'den çıkar. Tanıklar olmadan madde 7 bozulur: $\mathcal{L} = \{c, P\}$ dilinde $\{\exists x \, P(x), \neg P(c)\}$ teorisi tutarlıdır ve $\exists x \, P(x)$ cümlesini içeren, hiçbir $P(t)$ cümlesini içermeyen maksimal tutarlı bir genişlemesi vardır (@exr:henk-no-witness).

## Tanıklı Lindenbaum lemması

::: theorem thm:henk-lindenbaum (Henkin teorileri için Lindenbaum lemması)
$\mathcal{L}$ sayılabilir olsun ve $T$, $\mathcal{L}$ dilinde tutarlı bir teori olsun. O zaman $\mathcal{L}^{+}$ dilinde, $T \cup W \subseteq T^{*}$ olan maksimal tutarlı bir $T^{*}$ Henkin teorisi vardır.
:::

::: proof
@thm:henk-witness-conservative gereğince $T \cup W$ tutarlıdır. $\sigma_0, \sigma_1, \dots$, @lem:henk-formulas-countable lemmasındaki liste olsun ve $\mathcal{L}^{+}$ dilindeki $T_n$ teorilerini özyinelemeyle tanımlayalım:
$$ T_0 = T \cup W, \qquad T_{n + 1} = \begin{cases} T_n \cup \{\sigma_n\} & \text{eğer } T_n \cup \{\sigma_n\} \text{ tutarlıysa}, \\ T_n & \text{aksi hâlde}. \end{cases} $$
$T^{*}$, bütün $T_n$ teorilerinin birleşimi olsun. @thm:psc-lindenbaum teoreminin ispatı, kelimesi kelimesine, $T^{*}$ teorisinin tutarlı ve maksimal olduğunu gösterir. $T^{*}$ kümesinden $\bot$ çıkaran bir türetimin sonlu sayıda açık varsayımı vardır, dolayısıyla hepsi tek bir $T_N$ içindedir. Ayrıca bir $\sigma_n \notin T^{*}$ cümlesi adım $n$'de eklenmemiştir, bu yüzden $T_n \cup \{\sigma_n\} \subseteq T^{*} \cup \{\sigma_n\}$ tutarsızdır. $W \subseteq T^{*}$ olduğu için $T^{*}$ bir Henkin teorisidir.
:::

Tanıkların hepsi baştan vardır, bu yüzden özyineleme Bölüm 4'tekiyle aynıdır, hiçbir değişiklik gerekmez. @fig:henk-enumeration içindeki resim, küçük bir teori için ilk adımları izler.

::: example ex:henk-enumeration (Özyinelemenin ilk adımları)
$\mathcal{L} = \{P\}$ dili tekli bir $P$ bağıntı sembolünden oluşsun ve $T = \{\exists x \, P(x), \exists x \, \neg P(x)\}$ olsun. $\exists x \, P(x)$ ve $\exists x \, \neg P(x)$ cümlelerinin tanıklarına $a$ ve $b$ deyin. $T \cup W$ kümesinden ${\to}\mathrm{E}$ kuralı $P(a)$ ve $\neg P(b)$ verir. $\mathcal{L}^{+}$ dilinin cümleleri listesinin $a = b$, $P(a)$, $P(b)$, $\forall x \, P(x)$ ve $\exists x \, (x = a)$ ile başladığını varsayın.

- $a = b$ eklenmez: $a = b$ ve $P(a)$ cümlelerinden ${=}\mathrm{E}$ kuralı $P(b)$ verir ve $\neg P(b)$ ile birlikte $\bot$ çıkar.
- $P(a)$ eklenir, çünkü zaten $T_1 \vdash P(a)$ olur.
- $P(b)$ eklenmez, çünkü $T_2 \vdash \neg P(b)$ olur.
- $\forall x \, P(x)$ eklenmez: $b$ terimiyle ${\forall}\mathrm{E}$ kuralı $P(b)$ verir.
- $\exists x \, (x = a)$ eklenir, ${=}\mathrm{I}$ ve ${\exists}\mathrm{I}$ kurallarıyla. Tanığı $d$, $\mathcal{L}_2$ dilinin bir sabitidir ve tanık aksiyomu $d = a$ verir.

Eklenmeyen cümleler yine de karara bağlanır: değillemeleri listede sonra gelir ve o zaman eklenir. Bir sonraki kısımdaki terim modelinde $a$ ve $d$ aynı elemanı, $b$ ise başka bir elemanı adlandıracaktır.
:::

::: figure fig:henk-enumeration {fig=f2-henk-enumeration width=0.95}
$T = \{\exists x \, P(x), \exists x \, \neg P(x)\}$ için @thm:henk-lindenbaum ispatının ilk beş adımı. Teori $T \cup W$ olarak başlar. Listedeki her cümle eklenir (dolu işaret) ya da atlanır (boş işaret). Gerekçe sağındadır: o âna kadarki teori bir cümlenin değillemesini türetiyorsa cümle atlanır. $\exists x \, (x = a)$ girdiğinde, tanığı $d$ ve $W$ içindeki aksiyom $d = a$ verir.
:::

Özyineleme bir tanımdır, bir program değildir. $T_n \cup \{\sigma_n\}$ teorisinin tutarlı olup olmadığına karar vermek için $\bot$ türeten hiçbir türetimin olmadığını bilmemiz gerekir ve türetimler arasında yapılan bir arama bunu genel olarak gösteremez. Yani $T^{*}$ vardır ama genel olarak onu hesaplayamayız. @sec:henk-consequences bu noktaya geri döner.

::: check chk:henk-maximal
1. $T^{*}$, @ex:henk-enumeration örneğindeki gibi olsun. $\exists x \, \neg (x = a) \in T^{*}$ midir? $\neg (t = a) \in T^{*}$ olan bir kapalı $t$ terimi söyleyin.
2. @prop:henk-maximal-properties önermesinin 5. ve 3. maddelerini kullanarak, maksimal tutarlı bir teorinin her $\sigma$ cümlesi için $\sigma \vee \neg \sigma$ cümlesini içerdiğini gösterin.
3. Madde 8'in ispatında hangi yön, $T^{*}$ teorisinin bir Henkin teorisi olmasını kullandı?
:::
