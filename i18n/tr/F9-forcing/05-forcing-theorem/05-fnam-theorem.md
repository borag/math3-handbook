---
title: Zorlama teoremi
source: content/F9-forcing/05-forcing-theorem/05-fnam-theorem.md
source_hash: "65f3bef4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:fnam-star-computation içindeki adlar için $a \Vdash^* \tau = \check{1}$ bağıntısını yalnızca $a$ koşulunun sağladığını hesapladık. $\tau = \check{1}$ önermesini zorlayan tek koşul da $a$'dır. Bu, her formül, her kısmi sıralı küme ve bütün adlar için doğrudur.

Bu kısımda $M$ ZFC'nin sayılabilir geçişken bir modelidir, $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesidir ve $\Vdash^*$ bağıntısı $M$'de okunur. Bir $G$ filtresi her zaman $\mathbb{P}$'nin $\mathbf{V}$'deki bir alt kümesidir.

## Bağıntıdan doğruluğa

::: lemma lem:fnam-star-truth (Doğruluk ve ⊩*)
$G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun, $\varphi(\bar{x})$ bir formül olsun ve $\bar{\tau}$, $M^{\mathbb{P}}$'deki adlar olsun. O zaman şu geçerlidir:
$$ \varphi(\bar{\tau}_G) \text{ şurada doğrudur: } M[G] \iff p \Vdash^* \varphi(\bar{\tau}) \text{ en az bir eleman için: } p \in G . $$ {#eq:fnam-star-truth}
:::

Bu, bölümün teknik merkezidir. İspatın iki parçası vardır: önce adların düzeyi üzerinde tümevarımla eşitlik ve elemanlık, sonra formül üzerinde tümevarımla öbür formüller. Her iki parçada da tek bir yöntem vardır. Doğruluktan bir koşula geçmek için $M$'de, elemanları konuyu karara bağlayan yoğun bir küme kurarız ve $G$ bu kümeyle kesişir. İlk okuyuşta atomik durumun 2. adımını atlayabilir ve önce değilleme adımını okuyabilirsiniz.

::: proof
Bu ispattaki bütün koşul kümeleri, $M$'de ayırma ile $\Vdash^*$ bağıntısından tanımlanır. Bu yüzden $M$'nin elemanlarıdır. “Yoğun” kavramı mutlaktır.

*Atomik formüller, adım 1.* $\sigma, \tau \in M^{\mathbb{P}}$ ve $S = \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ olsun. $\pi, \rho \in S$ olduğu her durumda @eq:fnam-star-truth denkliğinin $\pi = \rho$ için doğru olduğunu varsayalım. Denkliğin $\pi \in \nu$ için doğru olduğunu gösterelim; burada $\pi \in S$'dir ve $\nu$, $\sigma$ ya da $\tau$'dur.

$\pi_G \in \nu_G$ olsun. O zaman $r \in G$ ve $\pi_G = \rho_G$ olacak şekilde bir $(\rho, r) \in \nu$ elemanı vardır. Varsayım gereğince en az bir $s \in G$, $s \Vdash^* \pi = \rho$ bağıntısını sağlar. $p \in G$, $r$ ile $s$'nin ortak bir genişlemesi olsun. O zaman her $q \le p$, $q \le r$ ve $q \Vdash^* \pi = \rho$ koşullarını sağlar. Demek ki madde 2'deki küme bütün $q \le p$ koşullarını içerir ve $p \Vdash^* \pi \in \nu$ olur.

Şimdi $p \in G$ ve $p \Vdash^* \pi \in \nu$ olsun. En az bir $(\rho, r) \in \nu$ elemanı için $q \le r$ ve $q \Vdash^* \pi = \rho$ olan $q \le p$ koşullarının kümesi $p$'nin altında yoğundur. @prop:fpos-dense-below gereğince $G$'de böyle bir $q$ vardır. $q \le r$ olduğundan $r \in G$ olur. Böylece $\rho_G \in \nu_G$ olur ve varsayım gereğince $\pi_G = \rho_G$'dir. O hâlde $\pi_G \in \nu_G$ olur.

*Atomik formüller, adım 2.* Aynı varsayım altında @eq:fnam-star-truth denkliğini $\sigma = \tau$ için gösterelim.

$p \in G$ ve $p \Vdash^* \sigma = \tau$ olsun. $\sigma_G$'nin bir elemanını alalım. Bu eleman, en az bir $\pi \in \operatorname{dom}(\sigma)$ için $\pi_G$'dir. Adım 1 gereğince en az bir $s \in G$, $s \Vdash^* \pi \in \sigma$ bağıntısını sağlar. $q \in G$, $p$ ile $s$'nin ortak bir genişlemesi olsun. O zaman $q \Vdash^* \pi \in \sigma$ olur ve $q \le p$ olması $q \Vdash^* \pi \in \tau$ verir. Adım 1 gereğince $\pi_G \in \tau_G$ olur. Demek ki $\sigma_G \subseteq \tau_G$ ve aynı yolla $\tau_G \subseteq \sigma_G$ olur.

Şimdi $\sigma_G = \tau_G$ olsun. $D$, şu üç özellikten birini taşıyan $r$ koşullarının kümesi olsun:

- $r \Vdash^* \sigma = \tau$;
- $r \Vdash^* \pi \in \sigma$ ve $r \Vdash^* \neg\, \pi \in \tau$ olacak şekilde bir $\pi \in S$ vardır;
- $r \Vdash^* \pi \in \tau$ ve $r \Vdash^* \neg\, \pi \in \sigma$ olacak şekilde bir $\pi \in S$ vardır.

$D$ kümesi yoğundur. $p \in \mathbb{P}$ olsun ve $p \Vdash^* \sigma = \tau$ yanlış olsun. Madde 1 gereğince öyle $\pi \in S$ ve $q \le p$ vardır ki $q$, iki elemanlık önermesinin yalnız birini sağlar; bu, diyelim $q \Vdash^* \pi \in \sigma$ olsun. O zaman $q \Vdash^* \pi \in \tau$ yanlıştır ve @lem:fnam-star-rules, madde 3 gereğince en az bir $r \le q$, $r \Vdash^* \neg\, \pi \in \tau$ bağıntısını sağlar. Demek ki $r \in D$ olur.

$G$ jenerik olduğundan bir $r \in G \cap D$ vardır. $r$'nin ikinci özelliği taşıdığını varsayalım. O zaman adım 1 gereğince $\pi_G \in \sigma_G = \tau_G$ olur ve yine adım 1 gereğince en az bir $s \in G$, $s \Vdash^* \pi \in \tau$ bağıntısını sağlar. $r$ ile $s$'nin ortak bir genişlemesi hem $\pi \in \tau$ önermesini hem de onun değillemesini sağlar; bu, @lem:fnam-star-rules, madde 4 ile çelişir. Üçüncü özellik de aynı yolla olanaksızdır. Demek ki $r \Vdash^* \sigma = \tau$ olur.

*Atomik formüller, bütün adlar.* @eq:fnam-levels gereğince $S$'den alınan ikililerin düzeylerinin maksimumu, $(\sigma, \tau)$ ikilisininkinden küçüktür. Bu yüzden adım 2, iddiayı bu maksimum üzerinde tümevarımla bütün eşitlikler için ispatlar. Artık adım 1'in varsayımı bütün adlar için doğrudur. O hâlde adım 1, iddiayı bütün $\pi \in \tau$ önermeleri için ispatlar: $\pi \in S$ olsun diye adımı $\sigma = \{(\pi, \mathbb{1})\}$ ve $\tau$ için kullanın.

*Değilleme.* İddianın $\varphi$ için doğru olduğunu varsayalım ve $\varphi(\bar{\tau})$ yerine $\varphi$ yazalım. Şu küme yoğundur:
$$ D = \{p \in \mathbb{P} : p \Vdash^* \varphi \text{ veya } p \Vdash^* \neg \varphi\} $$
Bu, @lem:fnam-star-rules, madde 3 gereğince böyledir. Demek ki en az bir $p \in G$, $D$'nin içindedir. $G$'nin iki elemanından birinin $\varphi$'yi, öbürünün $\neg \varphi$'yi sağlaması olanaksızdır, çünkü ortak bir genişleme her ikisini de sağlardı. Bu yüzden $G$'de iki durumdan yalnız biri ortaya çıkar. $G$'nin en az bir elemanı $p \Vdash^* \varphi$ bağıntısını sağlıyorsa $\varphi$, $M[G]$'de doğrudur. Hiçbir elemanı sağlamıyorsa $\varphi$, $M[G]$'de yanlıştır. O hâlde $\neg \varphi$, ancak ve ancak en az bir $p \in G$, $p \Vdash^* \neg \varphi$ bağıntısını sağlıyorsa $M[G]$'de doğrudur.

*Tümel evetleme.* $p, q \in G$ koşulları $p \Vdash^* \varphi$ ve $q \Vdash^* \psi$ bağıntılarını sağlıyorsa, $G$'deki ortak bir genişleme $\varphi \wedge \psi$'yi sağlar. Karşıtı açıktır.

*Niceleyici.* $p \in G$ ve $p \Vdash^* \forall x\, \varphi(x)$ olsun. O zaman her $\tau \in M^{\mathbb{P}}$ için $p \Vdash^* \varphi(\tau)$ olur, bu yüzden her $\varphi(\tau_G)$, $M[G]$'de doğrudur. $M[G]$'nin bütün elemanları böyle değerlerdir. Demek ki $\forall x\, \varphi(x)$, $M[G]$'de doğrudur. Karşıtı için $D$, $p \Vdash^* \forall x\, \varphi(x)$ olan ya da en az bir $\tau \in M^{\mathbb{P}}$ için $p \Vdash^* \neg \varphi(\tau)$ olan $p$ koşullarının kümesi olsun. Bu küme yoğundur: $p \Vdash^* \forall x\, \varphi(x)$ yanlışsa, en az bir $\tau$ için $p \Vdash^* \varphi(\tau)$ yanlıştır ve en az bir $r \le p$, $r \Vdash^* \neg \varphi(\tau)$ bağıntısını sağlar. Bir $p \in G \cap D$ alalım. $p \Vdash^* \neg \varphi(\tau)$ ise değilleme adımı gereğince $\varphi(\tau_G)$, $M[G]$'de yanlıştır. $\forall x\, \varphi(x)$, $M[G]$'de doğruysa bu olanaksızdır. Demek ki $p \Vdash^* \forall x\, \varphi(x)$ olur.
:::

İspatın $G$ hakkında ne kullandığına dönüp bakın. $G$ bir filtredir ve $M$'deki belirli yoğun kümelerle kesişir. Değilleme adımındaki $D$ yoğun kümesi olmasaydı, bir önerme $M[G]$'de doğru olup $G$'nin hiçbir elemanı tarafından zorlanmayabilirdi.

## İki teorem

::: theorem thm:fnam-truth (Genişlemede doğruluk)
$\varphi(\bar{x})$ bir formül olsun, $\bar{\tau}$, $M^{\mathbb{P}}$'deki adlar olsun ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun. O zaman $\varphi(\bar{\tau}_G)$, $M[G]$'de ancak ve ancak $p \Vdash \varphi(\bar{\tau})$ olacak şekilde bir $p \in G$ varsa doğrudur.
:::

::: theorem thm:fnam-definability (Zorlamanın tanımlanabilirliği)
$\varphi(\bar{x})$ bir formül olsun. ZFC'nin her sayılabilir geçişken $M$ modeli, her $\mathbb{P} \in M$ zorlama kısmi sıralı kümesi, her $p \in \mathbb{P}$ ve $M^{\mathbb{P}}$'deki bütün $\bar{\tau}$ adları için şu geçerlidir:
$$ p \Vdash \varphi(\bar{\tau}) \iff p \Vdash^* \varphi(\bar{\tau}) \text{ şurada doğrudur: } M . $$ {#eq:fnam-definability}
Demek ki $p$ ile $\bar{\tau}$ arasındaki $p \Vdash \varphi(\bar{\tau})$ bağıntısı, $M$'de $\mathbb{P}$ parametreli bir formülle tanımlanır. Özel olarak $\{p \in \mathbb{P} : p \Vdash \varphi(\bar{\tau})\} \in M$ olur.
:::

Bu iki teoreme birlikte **zorlama teoremi** (forcing theorem) denir. Önce ikincisini ispatlayalım.

::: proof
*@thm:fnam-definability için ispat.* $p \Vdash^* \varphi(\bar{\tau})$ olsun ve $G$, $p \in G$ olan jenerik bir filtre olsun. @lem:fnam-star-truth gereğince $\varphi(\bar{\tau}_G)$, $M[G]$'de doğrudur. Demek ki $p \Vdash \varphi(\bar{\tau})$ olur.

Şimdi $p \Vdash^* \varphi(\bar{\tau})$ bağıntısının yanlış olduğunu varsayalım. @lem:fnam-star-rules, madde 3 gereğince en az bir $q \le p$, $q \Vdash^* \neg \varphi(\bar{\tau})$ bağıntısını sağlar. $M$ sayılabilir olduğundan $q \in G$ olan jenerik bir $G$ filtresi vardır (@cor:fpos-generic-exists). O zaman $p \in G$ olur ve @lem:fnam-star-truth gereğince $\varphi(\bar{\tau}_G)$, $M[G]$'de yanlıştır. Demek ki $p$, $\varphi(\bar{\tau})$ önermesini zorlamaz.

*@thm:fnam-truth için ispat.* $p \in G$ ve $p \Vdash \varphi(\bar{\tau})$ ise tanım gereğince $\varphi(\bar{\tau}_G)$, $M[G]$'de doğrudur. $\varphi(\bar{\tau}_G)$, $M[G]$'de doğruysa @lem:fnam-star-truth, $p \Vdash^* \varphi(\bar{\tau})$ olan bir $p \in G$ verir. @thm:fnam-definability gereğince $p \Vdash \varphi(\bar{\tau})$ olur.
:::

Bundan sonra her iki bağıntı için de $\Vdash$ yazarız.

::: corollary cor:fnam-rules (Zorlama bağıntısının kuralları)
$\varphi, \psi$, zorlama dilinin $M^{\mathbb{P}}$'deki adlarla yazılmış önermeleri olsun.

1. Ancak ve ancak $\{q \le p : q \Vdash \varphi\}$ kümesi $p$'nin altında yoğun ise $p \Vdash \varphi$ olur.
2. Ancak ve ancak hiçbir $q \le p$, $\varphi$'yi zorlamıyor ise $p \Vdash \neg \varphi$ olur.
3. Ancak ve ancak $\varphi$'yi zorlayan ya da $\psi$'yi zorlayan $q \le p$ koşullarının kümesi $p$'nin altında yoğun ise $p \Vdash \varphi \vee \psi$ olur.
4. Ancak ve ancak $\varphi$'yi zorlayan her $q \le p$, $\psi$'yi de zorluyor ise $p \Vdash \varphi \to \psi$ olur.
5. Ancak ve ancak en az bir $\tau \in M^{\mathbb{P}}$ için $q \Vdash \varphi(\tau)$ olan $q \le p$ koşullarının kümesi $p$'nin altında yoğun ise $p \Vdash \exists x\, \varphi(x)$ olur.
6. Her koşulun $\varphi$'yi karara bağlayan bir genişlemesi vardır.
:::

::: proof
@thm:fnam-definability gereğince bunlar @lem:fnam-star-rules içindeki kurallar, @def:fnam-star, madde 3 ve @lem:fnam-star-derived içindeki kurallardır.
:::

::: example ex:fnam-rules-used (Filtresiz bir ispat)
@ex:fnam-cohen-name içindeki $\dot{c}$ adı için $\mathbb{1}$'in “$\dot{c}$ sonsuzdur” önermesini zorladığını yeniden, bu kez kurallarla gösterelim. $q \Vdash \tau \in \check{\omega}$ ise @def:fnam-star, madde 2 gereğince, en az bir $m \in \omega$ için $r \Vdash \tau = \check{m}$ olan $r$ koşulları $q$'nun altında yoğundur. Bu yüzden @cor:fnam-rules, kural 1 gereğince her $m \in \omega$ için şunu göstermek yeter: $\mathbb{1}$, $\dot{c}$'nin bir $n \ge m$ elemanı olduğunu zorlar. @cor:fnam-rules, kural 5 gereğince her $p$ koşulunun altında, $q \Vdash \check{n} \in \dot{c}$ olacak şekilde bir $q$ koşulu ve bir $n \ge m$ sayısı gerekir. $n \ge m$, $p$'nin tanım kümesinin dışında olsun ve $q = p \cup \{(n, 1)\}$ olsun. $\dot{c}$'nin $(\check{n}, \{(n, 1)\})$ elemanı $q \Vdash \check{n} \in \dot{c}$ verir.
:::

Böyle ispatlar $M$'de geçer. Yalnızca koşullardan ve adlardan söz ederler. Zorlama akıl yürütmelerinin büyük bölümü böyle ilerler.

## Bir şema ve nedeni

Bu iki teorem tekil teoremler değildir. Her $\varphi$ formülü için bir teoremimiz vardır ve ispatı $\varphi$'nin kuruluşunu izler. @eq:fnam-definability içindeki “$p \Vdash^* \varphi(\bar{\tau})$” formülü her $\varphi$ için farklı bir formüldür.

Bunu $M$'de bütün $\varphi$'ler için aynı anda yapan bir $\Phi(p, \ulcorner \varphi \urcorner, x)$ formülü olamaz. $\{\mathbb{1}\}$ kısmi sıralı kümesini alalım. Bunun tek filtresi $\{\mathbb{1}\}$'dir ve $M[G] = M$ olur. O zaman $\mathbb{1} \Vdash \varphi(\check{x})$, $\varphi(x)$'in $M$'de doğru olduğunu söyler. Demek ki $\Phi$, $M$'deki doğruluğu $M$'deki bir formülle tanımlardı. Tarski'nin doğruluk üzerine teoremi gereğince bu olanaksızdır: @thm:inc-tarski bunu aritmetik için ifade eder ve aynı ispat $M$ için de geçerlidir.

*Atomik* formüller için özyinelemeyle verilen tek bir tanım vardır. Bu, bir arada alınan $\Delta_0$ formülleri için (@exr:fnam-delta-zero) ve sabit tutulan her $n$ için en çok $n$ niceleyici bloğu olan formüller için de doğrudur.

::: check chk:fnam-theorem
1. Değilleme adımında $G$'nin yoğun bir kümeyle kesiştiğini tam olarak nerede kullanıyoruz ve bu hangi kümedir?
2. $\mathbb{1}$, $\{\mathbb{1}, a, b\}$ üzerindeki bir filtrenin tek elemanı olsun. Bu filtre jenerik değildir. $\{(\emptyset, a)\}$ adını içeren, değerler için doğru olan ve $\mathbb{1}$'in zorlamadığı bir önerme bulun.
3. @thm:fnam-definability ispatının hangi parçası $M$'nin sayılabilir olmasını gerektirir?
4. $p \Vdash \varphi \to \psi$ olsun ve $q$, $p$ ile bağdaşan ve $q \Vdash \varphi$ olan bir koşul olsun. $\psi$'yi zorlayan bir koşul var mıdır?
:::
