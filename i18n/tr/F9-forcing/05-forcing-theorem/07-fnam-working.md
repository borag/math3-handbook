---
title: Adlarla nasıl çalışılır
source: content/F9-forcing/05-forcing-theorem/07-fnam-working.md
source_hash: "3b01f5e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun. $0 \in c$ ise değeri $5$, $0 \notin c$ ise değeri $7$ olan bir ad istiyoruz. $q_0 = \{(0, 1)\}$ ve $q_1 = \{(0, 0)\}$ koşulları maksimal bir antizincir oluşturur, bu yüzden bunlardan yalnız biri $G$'dedir. $\check{5}$'in bütün ikililerini $\mathbb{1}$ yerine $q_0$ ile, $\check{7}$'nin bütün ikililerini de $q_1$ ile alın. Bu bir addır ve istediğimizi yapar. Bu kısım bu fikirden iki araç çıkarır: birbirine yapıştırılmış adlar ve normal biçimdeki adlar.

## Karıştırma

::: lemma lem:fnam-mixing (Karıştırma)
$A \in M$, $\mathbb{P}$'de bir antizincir olsun ve $(\nu_q)_{q \in A}$, $M$'de bulunan ve $M^{\mathbb{P}}$'deki adlardan oluşan bir aile olsun. O zaman öyle bir $\pi \in M^{\mathbb{P}}$ adı vardır ki her $q \in A$ için $q \Vdash \pi = \nu_q$ olur.
:::

::: proof
Şöyle tanımlayalım:
$$ \pi = \{(\sigma, r) : \text{öyle } q \in A \text{ ve } s \text{ vardır ki } r \le q,\ r \le s \text{ ve } (\sigma, s) \in \nu_q\} . $$
Bu ad $M$'dedir. $q \in A$ olsun ve $G$, $q \in G$ olan bir jenerik filtre olsun. $\pi_G = (\nu_q)_G$ olduğunu gösterelim.

$x \in \pi_G$ olsun; yani $(\sigma, r) \in \pi$ ve $r \in G$ olmak üzere $x = \sigma_G$ olsun. $q' \in A$ ve $s$'yi tanımdaki gibi alalım. $r \le q'$ olduğundan $q' \in G$ de doğrudur. $A$'nın aynı filtrede bulunan iki elemanı eşittir, bu yüzden $q' = q$ olur. $r \le s$ olmasından $s \in G$ elde ederiz. O hâlde $\sigma_G \in (\nu_q)_G$ olur. Tersine, $s \in G$ olmak üzere $(\sigma, s) \in \nu_q$ olsun. Filtre, $q$ ile $s$'nin bir ortak genişletmesi olan bir $r$ içerir. O zaman $(\sigma, r) \in \pi$ ve $\sigma_G \in \pi_G$ olur.
:::

@fig:fnam-mixing bu resmi gösterir. Kısmi sıralı kümenin, $A$'nın elemanlarının altında kalan parçaları kesişmez, bu yüzden her parçada başka bir ad seçebiliriz.

::: figure fig:fnam-mixing {fig=f9-fnam-mixing width=0.82}
Bir $\{q_0, q_1, q_2\}$ antizinciri üzerinde karıştırma. $q_i$'nin altında $\pi$ adı $\nu_{q_i}$ gibi davranır. Bir jenerik filtre en çok bir $q_i$ içerir ve o zaman $\pi$'nin değeri $\nu_{q_i}$'nin değeridir.
:::

## Maksimum ilkesi

$p \Vdash \exists x\, \varphi(x)$ ise $p \in G$ olan her $M[G]$ genişlemesinde bir tanık vardır. Farklı filtreler farklı tanıklar gerektirebilir ve @cor:fnam-rules içindeki kural yalnızca yoğun bir koşullar kümesi için bir ad verir. Karıştırmayla hepsi için ortak bir ad elde ederiz. Buna **zorlamanın maksimum ilkesi** (maximum principle of forcing) denir.

::: lemma lem:fnam-maximum (Maksimum ilkesi)
$p \in \mathbb{P}$ olsun, $\varphi(x, \bar{y})$ bir formül olsun ve $\bar{\tau}$, $M^{\mathbb{P}}$'de adlar olsun. $p \Vdash \exists x\, \varphi(x, \bar{\tau})$ ise $p \Vdash \varphi(\pi, \bar{\tau})$ olacak şekilde bir $\pi \in M^{\mathbb{P}}$ adı vardır.
:::

::: proof
$M$'de çalışıyoruz. @thm:fnam-definability gereğince
$$ E = \{q \le p : q \Vdash \varphi(\nu, \bar{\tau}) \text{, en az bir ad için: } \nu\} $$
kümesi $M$'dedir. @cor:fnam-rules gereğince bu küme $p$'nin altında yoğundur. $M$'de Zorn lemması (@thm:cho-zorn) gereğince, $E$'nin içerdiği antizincirler arasında maksimal olan bir $A \subseteq E$ antizinciri vardır. Her $q \in A$ için $q \Vdash \varphi(\nu_q, \bar{\tau})$ olan bir $\nu_q$ adı seçelim. Böyle adlar bir öz sınıf oluşturabilir. Bu yüzden önce yerine koyma aksiyomuyla, her $q \in A$ için böyle bir ad içeren bir adlar kümesi alırız, sonra $M$'de seçim aksiyomunu kullanırız. $\pi$, $A$ ve $(\nu_q)_{q \in A}$ için @lem:fnam-mixing ile elde edilen ad olsun.

$G$, $p \in G$ olan bir jenerik filtre olsun. $G \cap A \ne \emptyset$ olduğunu iddia ediyoruz. $A$ kümesi $p$'nin altında ön yoğundur: $q \le p$ ise en az bir $e \le q$ koşulu $E$'dedir. Maksimallik gereğince $e$, $A$'nın bir elemanıyla bağdaşır ya da $A$'nın bir elemanıdır. O hâlde $q$, $A$'nın bir elemanıyla bağdaşır. Dolayısıyla $A$'nın hiçbir elemanıyla bağdaşmayan bir $q \in G$ yoktur: böyle bir $q$ olsaydı, $q$ ile $p$'nin $G$'deki bir ortak genişletmesi de $A$'nın hiçbir elemanıyla bağdaşmazdı. @prop:fpos-dense-below içindeki madde 2 gereğince $G$ filtresi $A$ ile kesişir. $q \in G \cap A$ alalım. O zaman $\pi_G = (\nu_q)_G$ olur ve $\varphi((\nu_q)_G, \bar{\tau}_G)$, $M[G]$'de doğrudur. O hâlde $\varphi(\pi_G, \bar{\tau}_G)$, $M[G]$'de doğrudur.
:::

İspat, $M$'de seçim aksiyomunu iki kez kullanır. Bu bir rastlantı değildir: @exr:fnam-maximum-choice alıştırmasında ilkeden seçim aksiyomunun bir biçimi geri elde edilir.

## Bir koşul bir değeri belirler

$\tau$ bir ad ve $A \in M$ olsun, öyle ki $p \Vdash \tau \in \check{A}$ olsun. $p \in G$ olan her genişlemede $\tau_G$ değeri $A$'nın bir elemanıdır. Yani eski bir kümedir, ama hangisi olduğu $G$'ye bağlıdır.

::: lemma lem:fnam-decide (Bir değeri belirlemek)
$A \in M$, $\tau \in M^{\mathbb{P}}$ ve $p \Vdash \tau \in \check{A}$ olsun.

1. $\{q \le p : q \Vdash \tau = \check{x} \text{, en az bir eleman için: } x \in A\}$ kümesi $M$'dedir ve $p$'nin altında yoğundur.
2. $q \Vdash \tau = \check{x}$ ve $r \Vdash \tau = \check{y}$ ise ve $x \ne y$ ise $q \perp r$ olur.
:::

::: proof
*Madde 1.* Küme, @thm:fnam-definability gereğince $M$'dedir. $s \le p$ olsun ve $G$, $s \in G$ olan bir jenerik filtre olsun. O zaman $\tau_G \in A$ olur. $x = \tau_G$ olsun. @thm:fnam-truth gereğince en az bir $t \in G$, $\tau = \check{x}$ önermesini zorlar. $s$ ile $t$'nin bir ortak genişletmesi olan $q$ bu kümededir.

*Madde 2.* Bir ortak genişletme $\check{x} = \check{y}$ önermesini zorlardı, ama bu önerme her genişlemede yanlıştır.
:::

Böylece $M$'deki kişi, $\tau$'nun $p$'nin altındaki bütün *olası değerlerini* listeleyebilir: bunlar, en az bir $q \le p$ koşulunun $\tau = \check{x}$ önermesini zorladığı $x \in A$ elemanlarıdır. Farklı olası değerler bağdaşmayan koşullara aittir. $\mathbb{P}$'nin bütün antizincirleri küçükse olası değerler azdır. Bu gözlem Kısım 6.3'ün başlangıcıdır.

::: example ex:fnam-decide (Yeni kümenin en küçük elemanı)
$\operatorname{Fn}(\omega, 2)$'de $\dot{m}$, $\mathbb{1} \Vdash$ “$\dot{m}$, $\dot{c}$'nin en küçük elemanıdır” koşulunu sağlayan bir ad olsun. $\mathbb{1}$, $\dot{c} \ne \emptyset$ önermesini zorladığından, böyle bir ad maksimum ilkesi gereğince vardır. $p = \{(0, 0), (2, 1)\}$ koşulu $\dot{m}$'yi belirlemez. İki olası değer bırakır: $p \cup \{(1, 1)\}$, $\dot{m} = \check{1}$ önermesini zorlar; $p \cup \{(1, 0)\}$ ise $\dot{m} = \check{2}$ önermesini zorlar. $p$ olmadan her $n \in \omega$ bir olası değerdir.
:::

## Güzel adlar

Farklı adların değeri aynı olabilir ve $M^{\mathbb{P}}$, $M$ için bir öz sınıftır. Bu yüzden $\omega$'nın $M[G]$'deki alt kümelerini bütün adları sayarak sayamayız. Yeterince küçük olan ve yine de her alt kümeyi veren bir adlar kümesine ihtiyacımız var.

::: definition def:fnam-nice-name (Güzel ad)
$A \in M$ olsun. $A$'nın bir alt kümesi için
$$ \nu = \bigcup_{x \in A} \{\check{x}\} \times C_x , $$ {#eq:fnam-nice-name}
biçimindeki bir $\nu \in M^{\mathbb{P}}$ adına **güzel ad** (nice name) denir; burada her $C_x$, $\mathbb{P}$'de bir antizincirdir. Boş antizincire izin verilir.
:::

Bir güzel adın, @fig:fnam-nice-name içindeki gibi, $A$'nın her elemanı için bir antizinciri vardır. $x$ elemanı, ancak ve ancak $G$, $C_x$ ile kesişiyorsa $\nu_G$'dedir. @ex:fnam-cohen-name içindeki $\dot{c}$ adı güzeldir ve burada $C_n = \{\{(n, 1)\}\}$ olur.

::: figure fig:fnam-nice-name {fig=f9-fnam-nice-name width=0.9}
$\omega$'nın bir alt kümesi için bir güzel ad: her $n$ sayısı için bir $C_n$ antizinciri. Renkli yol, sonlu dizilerin kısmi sıralı kümesinde bir jenerik filtredir. $C_0$ ve $C_2$ ile kesişir, bu yüzden $0$ ve $2$ değerin içindedir, $1$ ise değildir.
:::

::: proposition prop:fnam-nice-names (Güzel adlar yeter)
$A \in M$ ve $\tau \in M^{\mathbb{P}}$ olsun. $A$'nın bir alt kümesi için öyle bir $\nu \in M^{\mathbb{P}}$ güzel adı vardır ki $\mathbb{P}$ üzerinde $M$'ye göre jenerik olan her $G$ filtresi için $\nu_G = \tau_G \cap A$ olur. Özel olarak, $A$'nın $M[G]$'deki her alt kümesi bir güzel adın değeridir.
:::

::: proof
$M$'de her $x \in A$ için, $E_x = \{p \in \mathbb{P} : p \Vdash \check{x} \in \tau\}$ kümesinin içerdiği antizincirler arasında maksimal olan bir $C_x$ antizinciri seçelim. $E_x$ kümeleri @thm:fnam-definability gereğince $M$'de bir aile oluşturur, bu yüzden $M$'deki seçim aksiyomu yeter. $\nu$, bu antizincirlerle kurulan güzel ad olsun.

$G$ jenerik olsun. $x \in \nu_G$ ise $G$, $C_x \subseteq E_x$ ile kesişir, bu yüzden $x \in \tau_G$ olur. Ayrıca $x \in A$ olur. Şimdi $x \in \tau_G \cap A$ olsun. @thm:fnam-truth gereğince bir $p \in G \cap E_x$ vardır. $G$'nin $C_x$ ile kesişmediğini varsayalım. @prop:fpos-dense-below içindeki madde 2 gereğince, $C_x$'in hiçbir elemanıyla bağdaşmayan bir $q \in G$ vardır. $r \in G$, $p$ ile $q$'nun bir ortak genişletmesi olsun. O zaman $r \in E_x$ olur ve $r$, $C_x$'in hiçbir elemanıyla bağdaşmaz. O hâlde $C_x \cup \{r\}$, $E_x$'te daha büyük bir antizincirdir. Bu bir çelişkidir. O hâlde $G$, $C_x$ ile kesişir ve $x \in \nu_G$ olur.

$B \in M[G]$ ve $B \subseteq A$ ise $\tau_G = B$ olan bir $\tau$ adı alalım.
:::

Sıraya dikkat edin: güzel ad $\tau$'ya bağlıdır, $G$'ye bağlı değildir.

::: example ex:fnam-count (Yeni bir gerçek sayı kaç gerçek sayı ekler?)
$\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun. Bu kısmi sıralı küme $M$'de sayılabilirdir. Bu yüzden $M$'de en çok $(2^{\aleph_0})^M$ antizinciri vardır ve $\omega$'nın alt kümeleri için güzel adların sayısı en çok şudur:
$$ \bigl( (2^{\aleph_0})^{\aleph_0} \bigr)^M = (2^{\aleph_0})^M $$
Güzel adlardan değerlerine giden dönüşüm $M[G]$'dedir ve önerme gereğince $\mathcal{P}(\omega) \cap M[G]$ üzerine örtendir. O hâlde $\omega$'nın $M[G]$'deki alt kümelerinin sayısı en çok $(2^{\aleph_0})^M$ ordinalinin eleman sayısı kadardır. Özel olarak, CH $M$'de doğruysa $M[G]$'de de doğrudur: $\omega_1^M$'den $\mathcal{P}(\omega)$ üzerine örten bir dönüşüm, $M[G]$'nin sürekliliğinin orada en çok $\aleph_1$ olduğunu gösterir.
:::

Demek ki $\operatorname{Fn}(\omega, 2)$ ile zorlama CH'yi bozmaz. Bölüm 6 birçok gerçek sayı ekler.

::: check chk:fnam-working
1. Bu kısmın başında anlatılan adı, $\operatorname{Fn}(\omega, 2)$ için ve $5$ ile $7$ yerine $1$ ve $2$ değerleriyle yazın.
2. $G$, $A$ ile kesişmiyorsa @lem:fnam-mixing ispatındaki $\pi$ adının değeri nedir?
3. $\mathbb{P} = \{\mathbb{1}, a, b\}$ için antizincirleri listeleyin. $\{0\}$'ın bir alt kümesi için kaç güzel ad vardır?
4. $\{(\check{0}, \{(0, 1)\}), (\check{0}, \{(1, 1)\})\}$, $\operatorname{Fn}(\omega, 2)$ için bir güzel ad mıdır? Aynı değere sahip bir güzel ad bulun.
:::
