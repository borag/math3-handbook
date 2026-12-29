---
title: "Projektif uzaya dönüşümler"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/04-rrcv-embedding.md
source_hash: "7566304b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çok bol olmak için bir test

Kesitleriyle üretilen bir doğru demeti, bir projektif uzaya bir morfizma verir (@thm:lbd-maps). Bir eğri üzerinde bu morfizma ya sonludur ya da sabittir.

::: lemma lem:rrcv-finite (Bir eğriden çıkan morfizmalar) {lean="none: left to a later pass"}
$C$, bir $k$ cismi üzerinde, tamlık şeması olan bir eğri, $Y$, $k$ üzerinde sonlu tipli ayrılmış bir şema ve $f : C \to Y$, görüntüsü bir noktadan ibaret olmayan bir $k$-morfizması olsun. O zaman $f$ sonludur.
:::

::: proof
$C$ şeması $k$ üzerinde hastır ve $Y$ ayrılmıştır, dolayısıyla $f$ hastır (@prop:vlc-proper-rules). @thm:sfin-proper gereğince $f_\ast\mathcal{O}_C$ demeti koherenttir. Demek ki $f$'nin afin olduğunu göstermek yeter.

$y \in Y$ kapalı bir nokta olsun. O zaman $S = f^{-1}(y)$, $C$'nin, $C$'nin tamamı olmayan bir kapalı alt kümesidir, dolayısıyla kapalı noktaların sonlu bir kümesidir.

*$S$ kümesi, $C$'nin afin açık bir alt kümesinin içindedir.* $S$ boş ise $U = \emptyset$ alın. Değilse $C \subset \mathbb{P}^N_k$ kapalı bir daldırma ve $\mathcal{J}$, indirgenmiş yapısıyla $S$'nin $\mathbb{P}^N_k$'deki ideal demeti olsun. @thm:sfin-serre gereğince $H^1(\mathbb{P}^N_k, \mathcal{J}(m)) = 0$ olan bir $m \geq 1$ vardır. Demek ki $m$. dereceden formlar $\bigoplus_{P \in S}\kappa(P)$'nin üzerine gider ve $S$'de sıfırı olmayan bir $F$ formu vardır. $U = C \cap D_+(F)$ olsun. Bu, $D_+(F)$ afin şemasının kapalı bir alt şemasıdır, dolayısıyla afindir ve $S$'yi içerir.

*$y$'nin yakınındaki lifler $U$'nun içindedir.* $f$ has olduğundan $f(C \setminus U)$ kümesi kapalıdır ve $y$'yi içermez. $V$, $y$'nin bu kümeyle kesişmeyen bir afin açık komşuluğu olsun. O zaman $f^{-1}(V) \subseteq U$'dur, dolayısıyla $f^{-1}(V) = U \times_Y V$'dir. $Y$ ayrılmış olduğundan bu, $U \times_k V$ afin şemasının kapalı bir alt şemasıdır. Demek ki $f^{-1}(V)$ afindir.

$Y$'nin boş olmayan her kapalı alt kümesi kapalı bir nokta içerir. Demek ki $V$ kümeleri $Y$'yi örter ve $f$ afindir (@thm:mph-affine-local).
:::

::: lemma lem:rrcv-test (İki noktayla test) {lean="none: Mathlib has no complete linear systems on a curve"}
$C$, cebirsel kapalı bir $k$ cismi üzerinde, tamlık şeması olan pürüzsüz bir eğri ve $\mathcal{L}$, $C$ üzerinde bir tersinir demet olsun.

1. $\mathcal{L}$ ancak ve ancak bütün $P$ noktaları için $h^0(\mathcal{L}(-P)) = h^0(\mathcal{L}) - 1$ ise kesitleriyle üretilir.
2. $\mathcal{L}$ ancak ve ancak bütün $P$ ve $Q$ noktaları için $h^0(\mathcal{L}(-P - Q)) = h^0(\mathcal{L}) - 2$ ise çok boldur; burada $P = Q$ olabilir. Bu durumda $\mathcal{L}$'nin kesitleri, $n = h^0(\mathcal{L}) - 1$ ile $\mathbb{P}^n_k$'ye bir kapalı daldırma verir.
:::

::: proof

1. $H^0(\mathcal{L}(-P))$ uzayı $H^0(\mathcal{L}) \to \mathcal{L} \otimes \kappa(P) = k$'nin çekirdeğidir. Bu dönüşüm ancak ve ancak kesitler $\mathcal{L}$'yi $P$'nin yakınında üretiyorsa örtendir (@prop:qcoh-nakayama).
2. Bir $i$ daldırması için $\mathcal{L} = i^\ast\mathcal{O}(1)$ ve $Z$, $P + Q$ böleninin kapalı alt şeması olsun. Hem $P$'de hem $Q$'da sıfırdan farklı bir doğrusal form vardır. Ona bölün. $P \neq Q$ ise $i(P)$ ile $i(Q)$'yu ayıran bir doğrusal form vardır. $P = Q$ ise $P$'de sıfır olan afin koordinatlar $\mathcal{O}_{C, P}$'nin maksimal idealini üretir, dolayısıyla bunlardan biri $Z$ üzerinde $0$ değildir. İki durumda da $H^0(\mathcal{L}) \to H^0(\mathcal{L}|_Z)$, boyutu $2$ olan bir uzayın üzerine gider ve çekirdeği $H^0(\mathcal{L}(-P - Q))$'dur.

   Tersine, koşulu varsayalım. Her nokta $h^0$'ı en çok $1$ düşürür, dolayısıyla $h^0(\mathcal{L}(-P)) = h^0(\mathcal{L}) - 1$'dir ve $\mathcal{L}$ kesitleriyle üretilir. $\varphi : C \to \mathbb{P}^n$ bir tabanın morfizması olsun. $P \neq Q$ ise $P$'de $0$ olan ve $Q$'da olmayan bir kesit vardır. Demek ki $\varphi$ kapalı noktalar üzerinde birebirdir ve @lem:rrcv-finite gereğince sonludur. $A$, $\mathbb{P}^n$'nin $\varphi(P)$'deki yerel halkası ve $B = \mathcal{O}_{C, P}$ olsun. $P$, $\varphi(P)$'nin üstündeki biricik nokta olduğundan $B$ halkası $\varphi_\ast\mathcal{O}_C$'nin oradaki sapıdır ve sonlu bir $A$-modülüdür. $P$'deki sıfırının mertebesi tam olarak $1$ olan bir kesit vardır. Demek ki $\mathfrak{m}_AB = \mathfrak{m}_B$ ve $B/\mathfrak{m}_AB = k$'dir. @thm:jrad-nakayama gereğince $A \to B$ örtendir. Demek ki $\varphi$ bir kapalı daldırmadır.
:::

::: theorem thm:rrcv-embedding (2g ve 2g + 1 dereceleri) {lean="none: Mathlib has no complete linear systems on a curve"}
$C$, bir $k$ cismi üzerinde, cinsi $g$ olan pürüzsüz ve geometrik olarak bağlantılı bir eğri, $\mathcal{L}$ de $C$ üzerinde bir tersinir demet olsun.

1. $\deg\mathcal{L} \geq 2g$ ise $\mathcal{L}$ kesitleriyle üretilir.
2. $\deg\mathcal{L} \geq 2g + 1$ ise $\mathcal{L}$ çok boldur ve kesitleri, $n = \deg\mathcal{L} - g$ ile $\mathbb{P}^n_k$'ye bir kapalı daldırma verir.
:::

::: proof
Önce $k$ cebirsel kapalı olsun. $\deg\mathcal{L} \geq 2g$ ise $\mathcal{L}$ ve $\mathcal{L}(-P)$'nin dereceleri $2g - 2$'den büyüktür. @cor:rrcv-vanishing gereğince ikisi için de $h^0$, $\deg + 1 - g$'dir ve @lem:rrcv-test uygulanır. $\deg\mathcal{L} \geq 2g + 1$ ise aynısı $\mathcal{L}(-P - Q)$ için de geçerlidir.

Genel $k$ için $\bar{k}$ bir cebirsel kapanış olsun. Kohomoloji bu taban değişimiyle değişmelidir (@thm:cech-flat-base-change) ve derece değişmez. $H^0(\mathcal{L}) \otimes \mathcal{O}_C \to \mathcal{L}$ dönüşümü örtendir, çünkü $\bar{k}$ üzerinde örtendir ve taban değişimi sadık düzdür. Demek ki $\bar{k}$ üzerinde kapalı daldırma olan bir $\varphi : C \to \mathbb{P}^n_k$ morfizması elde ederiz. @lem:rrcv-finite gereğince sonludur ve $\mathcal{O}_{\mathbb{P}^n} \to \varphi_\ast\mathcal{O}_C$ örtendir, çünkü $\bar{k}$ üzerinde örtendir.
:::

İki sınır da olabileceklerin en iyisidir. Cebirsel kapalı $k$ için $g \geq 1$ ve $P, Q$, $C$ üzerinde noktalar olsun. $\Omega_C(P)$ demetinin derecesi $2g - 1$'dir ve $h^0(\Omega_C(P)) = g = h^0(\Omega_C)$'dir. Demek ki bütün kesitleri $P$'de sıfırdır. $\Omega_C(P + Q)$ demetinin derecesi $2g$'dir ve $h^0 = g + 1$'dir. $h^0(\Omega_C) = g$ olup $g - 1$ olmadığından @lem:rrcv-test gereğince çok bol değildir.

## Cins sıfır

::: proposition prop:rrcv-genus-zero (Cins sıfır) {lean="none: Mathlib has no genus of a curve"}
$C$, bir $k$ cismi üzerinde, cinsi $0$ olan pürüzsüz ve geometrik olarak bağlantılı bir eğri olsun.

1. $C$ pürüzsüz bir koniğe, yani $\mathbb{P}^2_k$'de derecesi $2$ olan bir düzlem eğrisine izomorftur.
2. $C$ ancak ve ancak bir rasyonel noktası varsa $\mathbb{P}^1_k$'ye izomorftur; ayrıca ancak ve ancak $C$ üzerinde derecesi tek sayı olan bir tersinir demet varsa ona izomorftur.
:::

::: proof

1. $\Omega_C$'nin dualinin derecesi $2 \geq 2g + 1$'dir. $\mathbb{P}^2_k$'ye bir kapalı daldırma verir. Görüntü, tamlık şeması olan, derecesi bir $d$ olan bir düzlem eğrisidir ve @eq:rrcv-plane-degree gereğince $\mathcal{O}(1)$'in onun üzerindeki derecesi $d$'dir. Demek ki $d = 2$'dir.
2. Doğrunun bir rasyonel noktası vardır ve $P$, $C$'nin bir rasyonel noktası ise $\mathcal{O}_C(P)$'nin derecesi $1$'dir. $\mathcal{L}$'nin derecesi $2n + 1$ tek sayısı ise $\mathcal{L} \otimes \Omega_C^{\otimes n}$'nin derecesi $1$'dir. @thm:rrcv-embedding gereğince bir $C \to \mathbb{P}^1_k$ kapalı daldırması verir. İki şema da boyutu $1$ olan tamlık şemaları olduğundan bu bir izomorfizmadır.
:::

$\mathbb{R}$ üzerindeki $x^2 + y^2 + z^2 = 0$ koniğinin rasyonel noktası yoktur. Demek ki $\mathbb{P}^1_{\mathbb{R}}$'ye izomorf değildir (@ex:flm-conic) ve üzerindeki doğru demetlerinin bütün dereceleri çifttir. Cebirsel kapalı bir cisim üzerinde, cinsi $0$ olan her pürüzsüz bağlantılı eğri $\mathbb{P}^1$'dir.

## Cins bir

::: proposition prop:rrcv-genus-one (Bir rasyonel noktayla cins bir) {lean="none: Mathlib has Weierstrass curves, but no genus of a curve"}
$E$, bir $k$ cismi üzerinde, cinsi $1$ olan pürüzsüz ve geometrik olarak bağlantılı bir eğri, $O$ da onun bir rasyonel noktası olsun.

1. Öyle $x \in L(2O)$ ve $y \in L(3O)$ fonksiyonları vardır ki $(x : y : 1)$, $E$'nin şu düzlem kübiğinin tamamıyla bir izomorfizmasıdır:
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 , \qquad a_i \in k . $$ {#eq:rrcv-weierstrass}
   Özel olarak bu kübik pürüzsüzdür. $O$ noktası $(0 : 1 : 0)$'a gider.
2. $P \mapsto \mathcal{O}_E(P - O)$ dönüşümü, rasyonel noktaların $E(k)$ kümesinden, derecesi $0$ olan sınıfların $\operatorname{Pic}^0(E)$ grubuna birebir örten bir dönüşümdür. Demek ki $E(k)$, sıfır elemanı $O$ olan değişmeli bir gruptur. Bu grupta ancak ve ancak $P, Q, R$, katlılıklarıyla sayılarak, $E$'nin bir doğruyla kesişimi ise $P + Q + R = O$'dur.
:::

::: proof

1. Burada $2g - 2 = 0$'dır. Demek ki @cor:rrcv-vanishing gereğince $n \geq 1$ için $h^0(nO) = n$'dir. $x$'i $L(2O)$'da $L(O) = k$ dışından, $y$'yi $L(3O)$'da $L(2O)$ dışından seçin. Şu yedi fonksiyonun
$$ 1, \quad x, \quad y, \quad x^2, \quad xy, \quad x^3, \quad y^2 $$
   $O$'daki kutup mertebeleri $0, 2, 3, 4, 5, 6, 6$'dır ve bunlar, boyutu $6$ olan $L(6O)$'dadır. Demek ki bir doğrusal bağıntı vardır. Kutup mertebeleri farklı olan fonksiyonlar bağımsızdır, dolayısıyla bağıntıda $c, c' \neq 0$ ile $cy^2 - c'x^3$ geçer. $x$'in yerine $cc'x$, $y$'nin yerine $cc'^2y$ koyun ve $c^3c'^4$'e bölün. Bu, @eq:rrcv-weierstrass denklemini verir.

   $\mathcal{O}_E(3O)$ demetinin derecesi $3 = 2g + 1$'dir. Demek ki $L(3O)$'nun $x, y, 1$ tabanı $\mathbb{P}^2_k$'ye bir kapalı daldırma verir. Görüntü, tamlık şeması olan bir eğridir: derecesi $3$ olan indirgenemez bir $G$ formunun sıfır kümesi. @eq:rrcv-weierstrass denkleminin kübik formu onun üzerinde sıfırdır, dolayısıyla $G$'nin sabit bir katıdır. $O$'da mertebesi en büyük olan kutup $y$ fonksiyonununkidir, dolayısıyla $O$, $(0 : 1 : 0)$'a gider.
2. $\mathcal{L}$'nin derecesi $0$ olsun. O zaman $h^0(\mathcal{L}(O)) = 1$'dir. Demek ki $\mathcal{O}_E(D) \cong \mathcal{L}(O)$ olan tam olarak bir $D$ efektif böleni vardır. Derecesi $1$'dir, dolayısıyla bir $P$ rasyonel noktasıdır. Bu, dönüşümün birebir örten olduğunu ispatlar. Doğrular $\mathcal{O}_E(3O)$'nun kesitlerinin bölenlerini keser. Demek ki $P + Q + R$'yi ancak ve ancak $\mathcal{O}_E(P + Q + R) \cong \mathcal{O}_E(3O)$ ise bir doğru keser ve bu, üç sınıfın toplamının $0$ olduğunu söyler.
:::

::: check chk:rrcv-embedding

1. $C$'nin, cebirsel kapalı bir cisim üzerinde, cinsi $2$ olsun. Her doğru demetinin çok bol olduğu en küçük derece hangisidir ve böyle bir doğru demeti $C$'yi hangi $\mathbb{P}^n$'ye gönderir?
2. $E$, cebirsel kapalı bir cisim üzerinde, @eq:rrcv-weierstrass denklemindeki gibi bir kübik olsun. $x : E \to \mathbb{P}^1$, $\infty$'un üstünde nasıl görünür ve derecesi nedir?
3. $C$, $\mathbb{Q}$ üzerinde, cinsi $0$ olan, derecesi $3$ olan bir noktası bulunan pürüzsüz ve geometrik olarak bağlantılı bir eğri olsun. $C \cong \mathbb{P}^1$ midir?
:::
