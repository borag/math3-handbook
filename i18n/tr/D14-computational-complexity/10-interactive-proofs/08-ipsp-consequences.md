---
title: Buradan çıkanlar
source: content/D14-computational-complexity/10-interactive-proofs/08-ipsp-consequences.md
source_hash: "5ee4efca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir devre olarak ispatlayıcı

En iyi ispatlayıcı yalnızca polinom alan gerektirir (@prop:ipsp-in-pspace). Böyle hesapların küçük devreleri varsa bütün ispatlayıcı bir mesaja sığar.

::: theorem thm:ipsp-pspace-ma (PSPACE için küçük devreler) {lean="none: Mathlib has no circuits of polynomial size and no such classes"}
$\mathrm{PSPACE} \subseteq \mathrm{P/poly}$ ise $\mathrm{PSPACE} = \mathrm{MA}$ olur.
:::

::: proof
*MA, PSPACE içindedir.* Merlin'in mesajı boş bir soruya bir cevaptır. Demek ki $\mathrm{MA} \subseteq \mathrm{IP}$ olur ve @prop:ipsp-in-pspace uygulanır.

*PSPACE, MA içindedir.* $A \in \mathrm{PSPACE}$ olsun. @thm:ipsp-shamir gereğince $A$ için, sınırı $p$ ve tamlığı $1$ olan bir $V$ doğrulayıcısı vardır. $P$, $V$ için polinom alanda çalışan bir en iyi ispatlayıcı olsun. Bir $x$ girdisinden, soruların bir $h$ listesinden, bir $i \leq p(|x|)$ sayısından ve bir $\sigma \in \{0, 1\}$ işaretinden oluşan ve şu özelliği olan bütün sıralı dörtlülerin $B$ kümesini ele alın. $P$'nin $h$'ye verdiği cevabın en az $i$ harfi vardır ve $\sigma = 1$ ise $i$ numaralı harfi $1$'dir. O zaman $B \in \mathrm{PSPACE}$ olur. Uzunluğu $n$ olan $x$ girdileri için bütün bu dörtlüleri, uzunluğu aynı $\ell(n)$ olan kelimeler olarak yazarız; burada $\ell(n)$, $n$'nin bir polinomudur.

Varsayım gereğince $B$'nin polinom büyüklükte devreleri vardır. Merlin $\ell(n)$ uzunluğu için bir $C$ devresi gönderir. Arthur $V$'nin paralarını atar ve iki tarafı da oynar: $V$'yi çalıştırır ve her cevabın harflerini $C$ ile bulur. $V$ kabul ederse kabul eder.

$x \in A$ ise doğru devre $P$'yi oynar ve Arthur $1$ olasılıkla kabul eder. $x \notin A$ ise Merlin herhangi bir devre göndersin. Devre, paralar atılmadan önce sabittir, dolayısıyla Arthur onunla soruların bir fonksiyonunu oynar. Bu, $V$ için bir ispatlayıcıdır. Demek ki Arthur en çok $\frac13$ olasılıkla kabul eder.
:::

@thm:ckts-karp-lipton gereğince bu varsayım zaten $\mathrm{PH} = \Sigma_2^p$ verir. Orada $\mathrm{SAT}$ için bir devre denetlenebilir, çünkü devrenin bir atama göstermesi sağlanabilir. $\mathrm{PSPACE}$ için denetleme, etkileşimli ispatın kendisidir, dolayısıyla ispatımız bu hâliyle görelileşmez.

## Etkileşimli ispatları olmayan bir kâhin

Bir $A$ kâhini için $\mathrm{IP}^A$'nın doğrulayıcıları, @def:ipsp-protocol içindeki makinelerin $A$ için bir soru şeridi olanlarıdır. Bir ispatlayıcı herhangi bir fonksiyondur, dolayısıyla $A$'nın tamamını bilebilir.

::: theorem thm:ipsp-fortnow-sipser (Fortnow, Sipser) {lean="none: Mathlib has no oracle machines with clocks"}
$\mathrm{coNP}^A \not\subseteq \mathrm{IP}^A$ olan bir $A$ kümesi vardır.
:::

Teorem 1988'dendir [@fortnowsipser1988]. Fikir: bir ispatlayıcı $A$'nın $n$ uzunluğunda hiçbir kelimesi olmadığını söyler. Her şeyi bilebilir, ama doğrulayıcı yalnızca kendisinin sorduğu birkaç kelimeyi görür. Hemen hemen hiç sorulmayan bir kelime eklersek konuşma hemen hemen her zaman aynıdır.

::: proof
Her $A$ kümesi için $L_A = \{ 1^n : A \text{'nın uzunluğu } n \text{ olan hiçbir kelimesi yoktur} \}$ olsun. O zaman $L_A \in \mathrm{coNP}^A$ olur, çünkü $A$'daki $n$ uzunluğunda bir kelime $1^n \notin L_A$ için bir sertifikadır. $A$'yı, $A$ kâhinli hiçbir doğrulayıcı $L_A$ için bir doğrulayıcı olmayacak şekilde kurarız.

*Liste.* @sec:phie-two-oracles içindeki gibi, her birinin bir $p_i(n) = n^i + i$ saati olan, kâhinli bütün doğrulayıcıların bir $V_1, V_2, \dots$ listesi vardır. Saat; paraları, adımları, dolayısıyla kâhine sorulan soruların sayısını ve uzunluğunu da, hepsini bütün konuşma için sınırlar. Her doğrulayıcı listede, kendisi için yeterince büyük bir saatle bulunur.

*Aşamalar.* $A_0 = \emptyset$ ile başlayın. $i \geq 1$ aşamasında şu koşulları sağlayan bir $n_i$ sayısı seçin:
$$ n_i > n_{i-1} , \qquad n_i > p_j(n_j) \text{, şunlar için: } j < i , \qquad 3 \, p_i(n_i) < 2^{n_i} , $$ {#eq:ipsp-stage}
burada $n_0 = 0$'dır. O ana kadarki $A_{i-1}$ kümesi sonludur ve uzunluğu $n_i$ ya da daha büyük olan hiçbir kelimesi yoktur. $V_i$, $A_{i-1}$ kâhiniyle $x = 1^{n_i}$ üzerinde çalışsın.

*Durum 1.* $V_i$, $x$'i hiçbir ispatlayıcı için en az $\frac23$ olasılıkla kabul etmez. $A_i = A_{i-1}$ koyun.

*Durum 2.* Böyle bir $P$ ispatlayıcısı vardır. Bu fonksiyonu sabitleriz. Uzunluğu $n_i$ olan bir $w$ kelimesi için $\pi(w)$, $V_i$'nin $P$ ile konuşmasında kâhine $w$'yi sormasının olasılığı olsun. Her konuşmada $V_i$ en çok $p_i(n_i)$ kelime sorar. Demek ki bütün $\pi(w)$'lerin toplamı en çok $p_i(n_i)$'dir ve en az bir $w$ için $\pi(w) \leq p_i(n_i) / 2^{n_i} < \frac13$ olur. $A_i = A_{i-1} \cup \{w\}$ koyun.

*Sonuç.* $A = \bigcup_i A_i$ olsun. Sonraki aşamalarda yalnızca uzunluğu en az $n_{i+1} > p_i(n_i)$ olan kelimeler eklenir ve $V_i$, $1^{n_i}$ üzerinde bunları soramaz. Demek ki $A$ kâhiniyle konuşmaları, $A_i$ kâhiniyle konuşmalarıyla aynıdır.

Durum 1'de $A$'nın $n_i$ uzunluğunda hiçbir kelimesi yoktur. Demek ki $1^{n_i} \in L_A$ olur, ama hiçbir ispatlayıcı $V_i$'yi $\frac23$ olasılıkla ikna etmez. Tamlık sağlanmaz.

Durum 2'de $w$ kelimesi $A$'dadır, dolayısıyla $1^{n_i} \notin L_A$ olur. Aynı $P$ ispatlayıcısını ve $A_{i-1}$ kâhiniyle $w$'nin sorulmadığı herhangi bir rastgele seçim kelimesini alın. $A_i$ ile her kâhin cevabı aynıdır, dolayısıyla $P$'ye sorulan her soru ve sonuç da aynıdır. Demek ki $V_i$, $1^{n_i}$'yi $\frac23 - \frac13 = \frac13$'ten büyük bir olasılıkla kabul eder. Sağlamlık sağlanmaz.

Demek ki $L_A \notin \mathrm{IP}^A$ olur.
:::

$\mathrm{coNP} \subseteq \mathrm{IP}$ için görelileşen bir ispat bu $A$ için de geçerli olurdu. Demek ki @sec:ipsp-sum-check ve @sec:ipsp-shamir kısımlarındaki ispatlar görelileşmez. @prop:ipsp-algebrizes ile bir çelişki yoktur. Bu $A$ ve bir $\tilde{A}$ genişletmesi için, $\tilde{A}$'lı bir doğrulayıcının $L_A$ için bir protokolü vardır. $\tilde{A}$'nın $\{0, 1\}^n$ dışındaki bir noktadaki değeri, $n$ uzunluğundaki $2^n$ kelimenin hepsine bağlı olabilir.

::: check chk:ipsp-consequences
1. @thm:ipsp-pspace-ma ispatında Merlin neden devreyi paralar atılmadan önce göndermek zorundadır?
2. @thm:ipsp-fortnow-sipser ispatı, $w$ eklendiğinde $P$ ispatlayıcısının değişmemesini nerede kullanır?
3. Her $A$ için $\overline{L_A} \in \mathrm{IP}^A$ mıdır?
:::
