---
title: "Morfizmaları tersinir yapmak"
source: content/A10-homological-algebra/11-triangulated-categories/05-tria-fractions.md
source_hash: "4a3bf34f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kategorinin yerelleştirilmesi

Bir $R$ halkasının, paydaları bir $S$ kümesinde olan kesirleri vardır. Bir kategorinin de, payda olarak bir morfizmalar sınıfıyla, kesirleri vardır.

::: definition def:tria-localization (Bir kategorinin yerelleştirilmesi)
$S$, bir $\mathcal{C}$ kategorisinin morfizmalarının bir sınıfı olsun. $\mathcal{C}$'nin $S$'deki yerelleştirilmesi, yani bir **kategorinin yerelleştirilmesi** (localization of a category), her $s \in S$'yi bir izomorfizmaya gönderen ve evrensel olan bir $Q\colon \mathcal{C} \to \mathcal{C}[S^{-1}]$ funktörüdür. Bu şu demektir: $\mathcal{C}$ üzerinde bu özelliği olan her $F$ funktörü, yalnız bir $\bar{F}$ funktörü için $\bar{F}Q$'dur.
:::

::: lean def:tria-localization
:::

$\mathcal{C}[S^{-1}]$'in bir morfizması, $f_1 s_1^{-1} f_2 s_2^{-1}$ gibi, morfizmalardan ve terslerden oluşan bir zincirdir. Genel olarak iki zincirin ne zaman eşit olduğunu görmek zordur. Üç koşul, tek bir paydayı yeterli kılar.

::: definition def:tria-calculus (Kesirler hesabı)
Üç koşul geçerliyse $S$ sınıfı bir **kesirler hesabı**na (calculus of fractions) izin verir.

- **F1.** $S$ birim morfizmaları içerir ve bileşke altında kapalıdır.
- **F2.** $f\colon X \to Y$ ve $S$'deki $s\colon Y' \to Y$ için, $sf' = ft$ olan, $S$'de bir $t\colon X' \to X$ ve bir $f'\colon X' \to Y'$ vardır.
- **F3.** $s \in S$ ile $sf = sg$ ise bir $t \in S$ için $ft = gt$ olur.
:::

::: lean def:tria-calculus
:::

F2, $s^{-1}f$'yi $f't^{-1}$'e çevirir (@fig:tria-ore). $X$'ten $Y$'ye bir *çatı*, $(s, f)$ diye yazılan bir
$$ X \xleftarrow{\ s\ } X' \xrightarrow{\ f\ } Y, \qquad s \in S , $$
çiftidir ve $fs^{-1}$'in yerini tutar. $X$'ten $Y$'ye iki $(s, f)$ ve $(t, g)$ çatısına, $sa = tb \in S$ ve $fa = gb$ olan $a$ ve $b$ varsa *denk* denir (@fig:tria-roof). $a$ ve $b$ morfizmaları $S$'de olmayabilir. Özel olarak, $sa \in S$ olduğunda $(s, f)$, $(sa, fa)$'ya denktir. $X$'ten $Y$'ye çatıların denklik sınıflarının bir küme oluşturduğunu varsayarız.

::: figure fig:tria-ore {fig=a10-tria-ore width=0.8}
F2 koşulu. Solda: $f$ ve $s$ verilmiştir ve koşul kesikli $t$ ve $f'$ oklarını verir. $S$'nin okları renklidir. Sağda: morfizma olarak tam sayılar. $f = 4$ ve $s = 6$ için $t = 3$ ve $f' = 2$ alabiliriz, çünkü $4 \cdot 3 = 6 \cdot 2$'dir.
:::

::: figure fig:tria-roof {fig=a10-tria-roof width=0.85}
$X$'ten $Y$'ye iki denk çatı. $a$ ve $b$ okları ortak bir nesneden çıkar. $X$'e giden $sa = tb$ yolu $S$'dedir ve $Y$'ye giden iki yol uyuşur.
:::

::: theorem thm:tria-fractions (Morfizmalar çatılardır)
$S$, $\mathcal{C}$'de bir kesirler hesabına izin versin.

1. Çatıların denklik sınıfları, nesneleri $\mathcal{C}$'nin nesneleri olan bir $\mathcal{C}[S^{-1}]$ kategorisinin morfizmalarıdır. $Q(f) = (1, f)$ funktörü $\mathcal{C}$'nin $S$'deki bir yerelleştirilmesidir ve $(s, f) = Q(f)Q(s)^{-1}$'dir.
2. Ancak ve ancak bir $t \in S$ için $ft = gt$ ise $Q(f) = Q(g)$ olur.
3. $\mathcal{C}$ toplamsal ise $\mathcal{C}[S^{-1}]$ ve $Q$ da toplamsaldır.
:::

::: proof
*Denklik.* Üç $(s, f)$, $(t, g)$, $(r, h)$ çatısı için $sa = tb \in S$, $fa = gb$ ve $tb' = rc \in S$, $gb' = hc$ olsun. $tb$ ve $tb'$ için F2, $tbp = tb'q$ olan bir $p \in S$ ve bir $q$ verir. F3 gereğince $bpm = b'qm$ olan bir $m \in S$ vardır. O zaman $s(apm) = tbpm = tb'qm = r(cqm)$, $S$'dedir, çünkü $sa$, $p$ ve $m$ öyledir. Ayrıca $fapm = gbpm = gb'qm = hcqm$'dir.

*Bileşke.* $(s, f)$, $X$'ten $Y$'ye kaynağı $A$ olan bir çatı, $(t, g)$ de $Y$'den $Z$'ye kaynağı $B$ olan bir çatı olsun. Bir *tamamlama*, $sx \in S$ ve $fx = tf'$ olan bir $x\colon D \to A$, $f'\colon D \to B$ çiftidir. F2 gereğince $x \in S$ olan bir tamamlama vardır. Bileşke, $(sx, gf')$ çatısının sınıfıdır.

İki $(x, f')$ ve $(y, f'')$ tamamlaması aynı sınıfı verir. Önceki gibi, F2 ve F3 gereğince, $xpm = yqm$ olan $p, m \in S$ ve $q$ vardır. O zaman $tf'pm = fxpm = fyqm = tf''qm$ olur. F3 gereğince $f'pmn = f''qmn$ olan bir $n \in S$ vardır. Dolayısıyla $pmn$ ve $qmn$, $(sx, gf')$ ile $(sy, gf'')$'nün denkliğini gösterir.

Bileşkenin sınıfı çatılara bağlı değildir. $(s, f)$ yerine $(sa, fa)$ ya da $(t, g)$ yerine $(tb, gb)$ koymak yeter. $(sa, fa)$ için bir $(x, f')$ tamamlaması, $(s, f)$ için aynı bileşkeli $(ax, f')$ tamamlamasını verir. $(tb, gb)$ için bir $(x, f')$ tamamlaması, $(t, g)$ için aynı bileşkeli $(x, bf')$'yü verir.

Kaynakları $A$, $B$ ve $C$ olan üç çatı için, ilk ikisinin $D \to A$, $D \to B$ tamamlamasını ve son ikisinin $E \to B$, $E \to C$ tamamlamasını, $D \to A$ ve $E \to B$, $S$'de olacak biçimde alın. $D \to B \leftarrow E$'yi, $H \to D$, $S$'de olacak biçimde, $D \leftarrow H \to E$'ye tamamlayın. İki bileşke de kaynağı $H$ olan çatının sınıfıdır. Dolayısıyla bileşke birleşmelidir ve $(1, 1)$'ler birim morfizmalardır.

*Evrensel özellik.* $Q$ bir funktördür. $s \in S$ için $(s, 1)$ çatısı $Q(s)$'nin tersidir: bileşkelerden biri $(s, s) \sim (1, 1)$, öteki $(1, 1)$'dir. $(s, 1)$ ile $(1, f)$'nin bileşkesi $(s, f)$'dir. $F$, $S$'yi izomorfizmalara göndersin. $\bar{F}(s, f) = F(f)F(s)^{-1}$ koymak zorundayız. $sa \in S$ ise $F(a)$ tersinirdir, dolayısıyla $\bar{F}(sa, fa) = \bar{F}(s, f)$'dir. Bir tamamlama için $F(x)$ tersinirdir ve $F(t)F(f') = F(f)F(x)$'tir. Dolayısıyla
$$ \bar{F}(t, g)\bar{F}(s, f) = F(g)F(t)^{-1}F(f)F(s)^{-1} = F(gf')F(sx)^{-1} , $$
olur ve $\bar{F}$ bir funktördür.

*Madde 2.* $(1, f)$ ile $(1, g)$'nin bir denkliği, $fa = gb$ olan bir $a = b \in S$ çiftidir.

*Madde 3.* F2 gereğince $X$'ten $Y$'ye iki çatı, ortak paydalı $(r, f)$ ve $(r, g)$ çatılarına denktir. Toplamları $(r, f + g)$'dir. $(r', f')$ ve $(r', g')$ başka bir seçim olsun ve $rc = r'c' \in S$ olsun. O zaman $Q(fc) = Q(f'c')$ ve $Q(gc) = Q(g'c')$'dür. Madde 2 gereğince $fcm = f'c'm$ ve $gcm = g'c'm$ olan bir $m \in S$ vardır ve $(r, f + g) \sim (r', f' + g')$ olur. Bileşke bilineerdir: topladığımız çatıların ortak bir paydası vardır ve $f \mapsto fc$ ile $f \mapsto gf$, $\mathcal{C}$'de toplamsaldır. Dolayısıyla $Q$ toplamsaldır. Sıfır nesnesini ve bir biçarpımın eşitliklerini korur.
:::

::: lean thm:tria-fractions
:::

Buradaki koşullar, $fs^{-1}$'deki gibi, sağdaki paydalar içindir. Bütün okları ters çevrilmiş koşullar $s^{-1}f$ kesirlerini verir ve iki koşul takımı da geçerliyse iki kategori aynı yerelleştirmedir.

::: check chk:tria-fractions
1. $\mathcal{C}$'nin, endomorfizma halkası $\mathbb{Z}$ olan tek bir nesnesi olsun ve $S = \mathbb{Z} \setminus \{0\}$ olsun. $\mathcal{C}[S^{-1}]$ nedir?
2. $0\colon X \to X$ için $0 \in S$ olsun. $Q(X)$ nedir?
3. 1\. maddedeki $(2, 3)$ ve $(6, 5)$ çatılarının bileşkesini alın.
:::
