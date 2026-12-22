---
title: Maksimal tutarlı kümeler
source: content/F2-logic/04-propositional-completeness/03-psc-maximal.md
source_hash: "91272d2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir atama her formülü belirler. Bu kısımda aynı işi yapan formül kümeleri buluyoruz: bunlar tutarlıdır ve her $\varphi$ için $\varphi$ ya da $\neg \varphi$ formülünü içerir. Böyle bir küme, tek bir atama altında doğru olan formüllerin kümesi gibi davranır. Lindenbaum lemması, her tutarlı kümenin böyle bir kümenin parçası olduğunu söyler.

## Maksimal tutarlı kümeler

::: definition def:psc-maximal-consistent (Maksimal tutarlı küme)
$\Gamma$ formül kümesi tutarlıysa ve $\varphi \notin \Gamma$ olan her formül için $\Gamma \cup \{\varphi\}$ kümesi tutarsızsa, $\Gamma$ kümesine **maksimal tutarlı küme** (maximal consistent set) denir.
:::

::: lean def:psc-maximal-consistent
:::

Yani $\Gamma$ kümesine, tutarlılığı yitirmeden hiçbir formül eklenemez. Bir örnek bir atamadan gelir. $v$ bir atama olsun ve $\Gamma_v$, $\overline{v}(\varphi) = 1$ olan $\varphi$ formüllerinin kümesi olsun. O zaman $v$ bu kümeyi sağladığı için $\Gamma_v$, @cor:psc-satisfiable-consistent gereğince tutarlıdır. $\varphi \notin \Gamma_v$ ise $\overline{v}(\neg \varphi) = 1$ olur, yani $\neg \varphi \in \Gamma_v$ ve $\Gamma_v \cup \{\varphi\}$ kümesi $\varphi$ ile $\neg \varphi$ formüllerini içerir. Bunlar $\bot$ türetir. Böylece $\Gamma_v$ maksimal tutarlıdır. @sec:psc-completeness kısmındaki doğruluk lemması, her maksimal tutarlı kümenin bu biçimde olduğunu gösterir (@exr:psc-maximal-is-assignment).

::: proposition prop:psc-maximal-properties (Maksimal tutarlı kümelerin özellikleri)
$\Gamma$ maksimal tutarlı bir küme olsun. Her $\varphi$ ve $\psi$ formülü için:

1. $\Gamma \vdash \varphi$ ise $\varphi \in \Gamma$;
2. $\bot \notin \Gamma$;
3. $\varphi$ ve $\neg \varphi$ formüllerinden tek biri $\Gamma$ içindedir;
4. ancak ve ancak $\varphi \in \Gamma$ ve $\psi \in \Gamma$ ise $\varphi \wedge \psi \in \Gamma$;
5. ancak ve ancak $\varphi \in \Gamma$ ya da $\psi \in \Gamma$ ise $\varphi \vee \psi \in \Gamma$;
6. ancak ve ancak $\varphi \notin \Gamma$ ya da $\psi \in \Gamma$ ise $\varphi \to \psi \in \Gamma$.
:::

::: proof
1. $\Gamma \vdash \varphi$ ve $\varphi \notin \Gamma$ olsun. O zaman maksimallik gereğince $\Gamma \cup \{\varphi\} \vdash \bot$ olur ve kesme (@prop:pnd-cut) $\Gamma \vdash \bot$ verir. Bu, tutarlılıkla çelişir.
2. $\bot \in \Gamma$ ise $\Gamma \vdash \bot$ olur.
3. İkisi birden olmaz: $\varphi$ ve $\neg \varphi$, ${\to}\mathrm{E}$ ile $\bot$ türetir. En az biri vardır: $\varphi \notin \Gamma$ ise $\Gamma \cup \{\varphi\}$ tutarsızdır, bu yüzden @prop:psc-consistent-iff önermesindeki 3. madde gereğince $\Gamma \vdash \neg \varphi$ olur ve 1. madde gereğince $\neg \varphi \in \Gamma$ olur.
4. $\varphi \wedge \psi \in \Gamma$ ise ${\wedge}\mathrm{E}$ hem $\Gamma \vdash \varphi$ hem $\Gamma \vdash \psi$ verir ve 1. madde ikisini de $\Gamma$ içine koyar. Tersine, ${\wedge}\mathrm{I}$, $\Gamma \vdash \varphi \wedge \psi$ verir.
5. $\varphi \in \Gamma$ ya da $\psi \in \Gamma$ ise ${\vee}\mathrm{I}$, $\Gamma \vdash \varphi \vee \psi$ verir. Tersine, $\varphi \vee \psi \in \Gamma$ olsun ve $\varphi \notin \Gamma$, $\psi \notin \Gamma$ varsayalım. 3. madde gereğince $\neg \varphi \in \Gamma$ ve $\neg \psi \in \Gamma$ olur. $\varphi \vee \psi$ üzerine ${\vee}\mathrm{E}$ uygulayın: $[\varphi]^1$ durumunda $\neg \varphi$ ile ${\to}\mathrm{E}$, $\bot$ verir, $[\psi]^2$ durumunda da $\neg \psi$ ile ${\to}\mathrm{E}$, $\bot$ verir. Böylece $\Gamma \vdash \bot$ olur ve bu yanlıştır.
6. $\psi \in \Gamma$ ise kapatılmış yaprak olmadan ${\to}\mathrm{I}$, $\Gamma \vdash \varphi \to \psi$ verir. $\varphi \notin \Gamma$ ise 3. madde gereğince $\neg \varphi \in \Gamma$ olur. $[\varphi]^1$ ve $\neg \varphi$ üzerinden ${\to}\mathrm{E}$, $\bot$ verir, ${\bot}\mathrm{E}$, $\psi$ verir ve ${\to}\mathrm{I}^1$, $\varphi \to \psi$ verir. Tersine, $\varphi \to \psi \in \Gamma$ ve $\varphi \in \Gamma$ ise ${\to}\mathrm{E}$, $\Gamma \vdash \psi$ verir, dolayısıyla $\psi \in \Gamma$ olur.
:::

::: lean prop:psc-maximal-properties
:::

3, 4, 5 ve 6. maddeleri doğruluk tablolarıyla karşılaştırın. “$\varphi \in \Gamma$” ifadesini “$\varphi$ doğrudur” diye okuyun. O zaman 3. madde $\neg$ tablosu, 4. madde $\wedge$ tablosu, 5. madde $\vee$ tablosu ve 6. madde $\to$ tablosudur. Tutarlı kümelerin hepsinde geçerli olmayan madde 5. maddedir: $\{p \vee q\}$ kümesi bir tikel evetleme içerir ama parçalarından hiçbirini içermez.

## Lindenbaum lemması

Şimdi tutarlı bir kümeyi maksimal tutarlı bir kümeye genişletiyoruz. Fikir, bütün formülleri tek tek gezmek ve her formülü, kümeyi tutarlı bırakıyorsa eklemektir. Bunun için formüllerin bir listede olması gerekir.

::: lemma lem:psc-formulas-countable (Formüller sayılabilirdir)
Bütün formüllerin kümesi sayılabilir sonsuzdur. Yani her formülün yer aldığı bir $\varphi_0, \varphi_1, \varphi_2, \dots$ listesi vardır.
:::

::: proof
Her sembole bir doğal sayı verin: $\bot$, $\neg$, $\wedge$, $\vee$, $\to$, $\leftrightarrow$, $($ ve $)$ sembolleri sırasıyla $0, 1, \dots, 7$ sayılarını alsın, $p_i$ değişkeni de $8 + i$ sayısını alsın. Semboller kümesinden $\mathbb{N}$ kümesine giden bu dönüşüm birebirdir. O zaman her formül, yani bir sembol dizgisi, sonlu bir doğal sayı listesine dönüşür ve farklı formüller farklı listeler verir. @prop:card-finite-sequences gereğince bu listelerin kümesi sayılabilirdir, dolayısıyla formüllerin kümesi sayılabilirdir. Her $p_i$ değişkenini içerdiği için sonsuzdur.
:::

::: lean lem:psc-formulas-countable
:::

::: theorem thm:psc-lindenbaum (Lindenbaum lemması)
Her tutarlı formül kümesi, bir maksimal tutarlı kümenin içinde yer alır.
:::

::: proof
$\Gamma$ tutarlı olsun ve $\varphi_0, \varphi_1, \dots$, @lem:psc-formulas-countable lemmasındaki liste olsun. $\Gamma_n$ kümelerini özyinelemeyle tanımlayın:
$$ \Gamma_0 = \Gamma, \qquad \Gamma_{n + 1} = \begin{cases} \Gamma_n \cup \{\varphi_n\} & \text{eğer } \Gamma_n \cup \{\varphi_n\} \text{ tutarlıysa}, \\ \Gamma_n & \text{aksi hâlde}. \end{cases} $$
$\Gamma^*$, bütün $\Gamma_n$ kümelerinin birleşimi olsun. Her $\Gamma_n$ tutarlıdır; bunu $n$ üzerinde tümevarımla görürüz: $\Gamma_0$ tutarlıdır ve tanım gereğince $\Gamma_{n + 1}$, $\Gamma_n$ ya da tutarlı bir kümedir.

$\Gamma^*$ tutarlıdır. Değilse, @prop:psc-consistent-iff önermesindeki 4. madde gereğince $\Gamma^*$ kümesinin sonlu bir $\Delta$ alt kümesi $\bot$ türetir. $\Delta$ içindeki her formül bir $\Gamma_n$ kümesindedir ve $\Gamma_n$ kümeleri $n$ ile büyür. Böylece, bu $n$ sayılarının en büyüğüne $N$ dersek, $\Delta \subseteq \Gamma_N$ olur. O zaman zayıflatma gereğince $\Gamma_N \vdash \bot$ olur ve bu yanlıştır.

$\Gamma^*$ maksimaldir. $\varphi \notin \Gamma^*$ olsun. O zaman bir $n$ için $\varphi = \varphi_n$ olur ve $\varphi_n \notin \Gamma_{n + 1}$ olur. Yani $\Gamma_n \cup \{\varphi_n\}$ tutarsızdır ve zayıflatma gereğince daha büyük olan $\Gamma^* \cup \{\varphi\}$ kümesi de tutarsızdır.
:::

::: lean thm:psc-lindenbaum
:::

“Tutarlı” olmaktan “her formülü belirleyen” olmaya geçiş adımı **Lindenbaum lemması**dır (Lindenbaum's lemma). @fig:psc-lindenbaum ilk adımlarını bir örnek üzerinde izliyor.

::: example ex:psc-lindenbaum-steps (İlk adımlar)
$\Gamma = \{p \vee q, \neg p\}$ olsun ve liste $p$, $\neg p$, $q$, $\neg q$, $q \to p$, $r$ ile başlasın. $\Gamma_n \cup \{\varphi_n\}$ kümesinin tutarlı olup olmadığına karar vermek için “tutarlı” durumunda @cor:psc-satisfiable-consistent, “tutarsız” durumunda ise $\bot$ türeten bir türetim kullanırız.

1. $\Gamma \cup \{p\}$ kümesi $p$ ve $\neg p$ içerir, bu yüzden tutarsızdır; $p$ atlanır.
2. $\neg p$ zaten kümededir ve küme tutarlı kalır.
3. $\Gamma \cup \{q\}$ kümesini $p = 0$, $q = 1$ sağlar; $q$ eklenir.
4. Küme $q$ içerdiği için $\neg q$ atlanır.
5. $q \to p$ atlanır: $q$ ile birlikte $p$ verir, $\neg p$ ile birlikte de $\bot$ verir.
6. $p = 0$, $q = 1$, $r = 1$ kümeyi sağladığı için $r$ eklenir.

Bu adımlardan sonra küme $q$ ve $r$ formüllerini içerir, $p$ formülünü dışarıda bırakır. @sec:psc-completeness kısmındaki atamanın değerleri bu üç değişken için sabitlenmiştir: $v(p) = 0$, $v(q) = 1$, $v(r) = 1$.
:::

::: figure fig:psc-lindenbaum {fig=f2-psc-lindenbaum width=0.95}
$\Gamma = \{p \vee q, \neg p\}$ için Lindenbaum lemması ispatının ilk altı adımı. Her sütun listedeki bir formüldür. Eklenen formül işaretlenir ve altındaki büyüyen kümeye katılır. Atlanan formülün üstü çizilir ve nedeni altına yazılır. $\Gamma_0 \subseteq \Gamma_1 \subseteq \dots$ kümeleri en alttaki çubuğu oluşturur.
:::

İspat $\Gamma^*$ kümesini tanımlar ama onu hesaplamak için bir yöntem vermez. $\Gamma_n \cup \{\varphi_n\}$ kümesinin tutarlı olup olmadığına karar vermek için, $\bot$ türeten bir türetimin var olup olmadığını bilmemiz gerekir. Sonlu bir $\Gamma$ için, bir sonraki kısımdaki @cor:psc-decidable sonucu, bir doğruluk tablosunun buna karar verdiğini gösterir ve o zaman her adım hesaplanabilir. Sonsuz bir $\Gamma$ için hiçbir hesap tek başına $\Gamma$ kümesinin tamamına bakamaz. Bu, tamlık için önemli değildir: ispatın yalnızca $\Gamma^*$ kümesinin var olmasına ihtiyacı vardır.

İspat bütün formüllerin listesini kullandı, dolayısıyla sayılabilir çoklukta değişken olduğunu kullandı. @sec:psc-zorn, lemmayı A2'deki Zorn lemmasıyla herhangi bir değişken kümesi için ispatlar. Bölüm 2, sayılabilir bir Boole cebirinin ultrafiltresini, aynı biçimde bir karar listesiyle kurdu (@lem:bool-ultrafilter-exists).

::: check chk:psc-maximal
1. $\Gamma$ maksimal tutarlı olsun ve $p \in \Gamma$, $q \notin \Gamma$ olsun. $p \to q$, $q \to p$, $\neg q$, $p \wedge \neg q$ formüllerinden hangileri $\Gamma$ içindedir?
2. Maksimal tutarlı bir küme sonlu olabilir mi?
3. @ex:psc-lindenbaum-steps örneğinde 7. adım $q \wedge r$ formülü için ne yapar?
:::
