---
title: Zorlama bağıntısı
source: content/F9-forcing/05-forcing-theorem/03-fnam-forcing.md
source_hash: "0af952d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\dot{c}$, Kısım 5.2'deki yeni sayı kümesinin $\operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesi için adı olsun. $p = \{(0, 1), (3, 0)\}$ koşulunun $G$ filtresinde olduğunu biliyorsunuz, başka hiçbir şey bilmiyorsunuz. $c = \dot{c}_G$ hakkında ne biliyorsunuz?

$0 \in c$ ve $3 \notin c$ olduğunu biliyorsunuz, çünkü $g = \bigcup G$ fonksiyonu $p$'yi genişletir. $5 \in c$ olup olmadığını bilmiyorsunuz. $p$'yi ve $\{(5, 1)\}$'i içeren jenerik filtreler vardır, $p$'yi ve $\{(5, 0)\}$'ı içeren başkaları da vardır. Ama $c$'nin sonsuz olduğunu biliyorsunuz. Her $m$ için
$$ D_m = \{q \in \mathbb{P} : q(n) = 1 \text{ en az bir } n \ge m \text{ sayısı için; bu sayı şunun tanım kümesinde: } q\} $$
kümesi $M$'dedir ve yoğundur, bu yüzden her jenerik filtre onunla kesişir.

## Tanım

::: definition def:fnam-forces (Zorlama bağıntısı)
$M$, ZFC'nin sayılabilir geçişken bir modeli ve $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi olsun. $\varphi(x_1, \dots, x_n)$ kümeler teorisinin bir formülü olsun, $\tau_1, \dots, \tau_n \in M^{\mathbb{P}}$ olsun ve $p \in \mathbb{P}$ olsun. $p \in G$ olan, $\mathbb{P}$ üzerinde $M$ üstünde jenerik her $G$ filtresi için $\varphi((\tau_1)_G, \dots, (\tau_n)_G)$ önermesi $M[G]$'de doğruysa $p$, $\varphi(\tau_1, \dots, \tau_n)$'yi *zorlar* deriz ve
$$ p \Vdash \varphi(\tau_1, \dots, \tau_n) , $$
yazarız. Koşullar ile önermeler arasındaki bu bağıntıya **zorlama bağıntısı** (forcing relation) denir. $p$ bir önermeyi zorluyorsa ya da onun değillemesini zorluyorsa, $p$ bu önermeye *karar verir* deriz.
:::

Adların bir listesi için $\bar{\tau}$, onların değerlerinin listesi için $\bar{\tau}_G$ yazarız. Değişkenlerin yerinde adlar bulunan $\varphi(\bar{\tau})$ formülü, *zorlama dilinin* bir önermesidir. Model ya da kısmi sıralı küme açık değilse $\Vdash_{M, \mathbb{P}}$ yazarız.

Tanım, $p$'yi içeren bütün jenerik filtrelerden söz eder. $M$ sayılabilir olduğundan böyle en az bir filtre vardır (@cor:fpos-generic-exists). Demek ki bir koşul, bir önermeyi hiçbir zaman ortada filtre bulunmadığı için zorlamaz.

::: example ex:fnam-cohen-forces (Fn(ω, 2)'nin bir koşulu neleri zorlar)
Yukarıdaki gibi $p = \{(0, 1), (3, 0)\}$ olsun. O zaman $p$, $\check{0} \in \dot{c}$ ve $\check{3} \notin \dot{c}$ önermelerini zorlar ve $\check{5} \in \dot{c}$ önermesine karar vermez. “$\dot{c}$ sonsuzdur” önermesini zorlar. Bu son önerme $p$'ye ihtiyaç duymaz, bu yüzden $\mathbb{1}$ de onu zorlar.

*$\mathbb{1}$'in karar vermediği bir önerme.* $\check{0} \in \dot{c}$ önermesi, $\{(0, 1)\} \in G$ ise $M[G]$'de doğru, $\{(0, 0)\} \in G$ ise yanlıştır. Demek ki $\mathbb{1}$ ona karar vermez. Ama her jenerik filtre bu iki koşuldan birini içerir, çünkü tanım kümesinde $0$ bulunan koşulların kümesi yoğundur. Demek ki her jenerik filtre bu önermeye karar verir.

*Eski kümeler üzerine bir önerme.* Her $x \in M$ için en büyük koşul $\dot{c} \ne \check{x}$ önermesini zorlar, çünkü $c \notin M$.
:::

## İlk kurallar

Bazı kurallar tanımdan hemen çıkar ve hiçbir teorem gerektirmez.

::: lemma lem:fnam-forces-rules (İlk kurallar)
$p, q \in \mathbb{P}$ olsun, $\varphi, \psi$ formüller olsun ve $\tau$, $\bar{\tau}$ harfleri $M^{\mathbb{P}}$'deki adların yerine geçsin.

1. $q \le p$ ve $p \Vdash \varphi(\bar{\tau})$ ise $q \Vdash \varphi(\bar{\tau})$ olur.
2. Hiçbir koşul $\varphi(\bar{\tau})$ ile $\neg \varphi(\bar{\tau})$'nun ikisini birden zorlamaz.
3. $p \Vdash \varphi(\bar{\tau}) \wedge \psi(\bar{\tau})$ ancak ve ancak $p \Vdash \varphi(\bar{\tau})$ ve $p \Vdash \psi(\bar{\tau})$ ise doğrudur.
4. $p \Vdash \forall x\, \varphi(x, \bar{\tau})$ ancak ve ancak $p \Vdash \varphi(\tau, \bar{\tau})$ her $\tau \in M^{\mathbb{P}}$ için geçerliyse doğrudur.
5. $p$ bazı önermeleri zorluyorsa ve $\psi(\bar{\tau})$ bunlardan mantık yoluyla çıkıyorsa $p \Vdash \psi(\bar{\tau})$ olur.
6. $\varphi(\bar{x})$ bir $\Delta_0$ formülü ve $\bar{x}$, $M$'deki kümeler olsun. $\varphi(\bar{x})$ doğruysa $\mathbb{1} \Vdash \varphi(\check{\bar{x}})$ olur. Yanlışsa $\mathbb{1} \Vdash \neg \varphi(\check{\bar{x}})$ olur.
:::

::: proof
*Madde 1.* $q$'yu içeren bir filtre $p$'yi de içerir. *Madde 2.* $p \in G$ olan bir jenerik $G$ filtresi vardır ve $M[G]$'de iki önermeden yalnız biri doğrudur. *Madde 3 ve 5.* Bir tümel evetleme $M[G]$'de ancak ve ancak her iki parçası da doğruysa doğrudur ve doğru önermelerin mantıksal sonuçları doğrudur. *Madde 4.* $M[G]$'nin elemanları, $\tau \in M^{\mathbb{P}}$ olmak üzere $\tau_G$ değerleridir. Demek ki $\forall x\, \varphi(x, \bar{\tau}_G)$ önermesi $M[G]$'de ancak ve ancak bütün $\varphi(\tau_G, \bar{\tau}_G)$ önermeleri orada doğruysa doğrudur. *Madde 6.* $M$ ve $M[G]$ geçişkendir ve $\Delta_0$ formülleri her ikisi için de mutlaktır (@thm:absm-delta-zero). $\check{x}$ adlarının değerleri $x$'tir.
:::

Madde 6'da $\check{\bar{x}}$, kanonik adların listesidir. Örneğin $M$'de $x \in y$ ise $\mathbb{1} \Vdash \check{x} \in \check{y}$ olur.

$\wedge$ ve $\forall$ için kurallar, insanın umduğu gibidir. $\vee$ için kural öyle değildir.

::: pitfall
$p$, $\varphi \vee \psi$'yi zorluyorsa $p$'nin $\varphi$'yi ya da $\psi$'yi zorlaması gerekmez. $\operatorname{Fn}(\omega, 2)$'nin $\mathbb{1}$ koşulu “$\check{0} \in \dot{c}$ ya da $\check{0} \notin \dot{c}$” önermesini zorlar ama parçalardan hiçbirini zorlamaz. Aynı şekilde “$p$, $\varphi$'yi zorlamaz” önermesi, “$p$, $\neg \varphi$'yi zorlar” önermesinden daha zayıftır.
:::

## Yöntemin gerektirdiği iki olgu

$M[G]$'de ayırma aksiyomunu ispatlamak istediğimizi varsayalım. $A = \{n \in \omega : \varphi(n) \text{ şurada doğrudur: } M[G]\}$ olsun. $A$ için $M$'de bir ada ihtiyacımız var. İyi bir deneme şudur:
$$ \dot{A} = \{(\check{n}, p) : n \in \omega,\ p \in \mathbb{P},\ p \Vdash \varphi(\check{n})\} . $$
İki şey geçerli olmalıdır.

*Doğruluk.* $n \in A$ ise $\check{n}$ içeren bir ikili hesaba katılmalıdır. Demek ki $\varphi(\check{n})$'yi zorlayan bir $p \in G$ koşulu bulunmalıdır. Sözle: $M[G]$'de doğru olan, $G$'nin bir koşulu tarafından zorlanır.

*Tanımlanabilirlik.* $\dot{A}$ kümesi $M$'nin bir elemanı olmalıdır. Demek ki $M$'deki kişi $p \Vdash \varphi(\check{n})$ bağıntısını tanımlayabilmelidir.

@fig:fnam-truth birinci olguyu gösteriyor. Olguların hiçbiri tanımdan açıkça görülmez. $M[G]$'deki doğruluk $G$'nin tamamına bağlıdır, bu da sonsuz bilgidir; $p$ ise tek bir koşuldur. $\Vdash$'nin tanımı $M$ üstündeki bütün jenerik filtrelerden söz eder ve bu filtreler $M$'de değildir.

::: figure fig:fnam-truth {fig=f9-fnam-truth width=0.72}
Birinci olgu. $G$ filtresi, 0 ve 1'lerden oluşan sonlu dizilerin kısmi sıralı kümesindeki renkli yoldur. $\varphi$ önermesi, boyalı kısımlardaki koşullar tarafından zorlanır. Önerme $M[G]$'de doğrudur ve bunun nedeni $G$'nin bir $p$ koşuludur. $p$'nin altında önerme, diğer her jenerik filtre için de doğrudur.
:::

Sonraki kısım ikinci bir bağıntıyı, $p \Vdash^* \varphi$ bağıntısını tanımlar. Bu bağıntı yalnızca koşullardan ve adlardan söz eder, bu yüzden $M$'de okunabilir. Kısım 5.5 iki bağıntının aynı olduğunu ispatlar.

::: check chk:fnam-forcing
1. $\{(0, 1), (1, 1)\}$ şu önermelerden hangilerine karar verir: $\check{1} \in \dot{c}$; “$\dot{c}$'nin en az iki elemanı vardır”; $\check{2} \in \dot{c}$; $\dot{c} = \check{\omega}$?
2. $\mathbb{P} = \{\mathbb{1}, a, b\}$ ve $\tau = \{(\emptyset, a)\}$ olsun. Hangi koşullar $\tau = \check{0}$ önermesini, hangileri $\tau = \check{1}$ önermesini zorlar?
3. Tanımı kullanarak gösterin: $p \Vdash \varphi$ ve $q \Vdash \neg \varphi$ ise $p \perp q$ olur.
:::
