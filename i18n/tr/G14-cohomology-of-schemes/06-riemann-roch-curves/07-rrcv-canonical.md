---
title: "Özel bölenler ve kanonik eğri"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/07-rrcv-canonical.md
source_hash: "7aa475b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $k$ cebirsel kapalıdır ve $C$, $k$ üzerinde, cinsi $g \geq 2$ ve bir kanonik böleni $K$ olan pürüzsüz ve bağlantılı bir eğridir.

## Clifford sınırı

$h^1(D) = 0$ ise $h^0(D) = \deg D + 1 - g$'dir. $h^1(D) = h^0(K - D) > 0$ olan bir $D$ efektif bölenine **özel bölen** (special divisor) denir. @cor:rrcv-vanishing gereğince derecesi en çok $2g - 2$'dir.

::: lemma lem:rrcv-sum (Bir toplamın kesitleri) {lean="none: Mathlib has no complete linear systems on a curve"}
$D$ ve $E$, $C$ üzerinde $h^0(D) > 0$ ve $h^0(E) > 0$ olan bölenler olsun. O zaman $h^0(D) + h^0(E) \leq h^0(D + E) + 1$'dir.
:::

::: proof
$a = h^0(D)$, $b = h^0(E)$ ve $c = h^0(D + E)$ olsun. İki çarpan da $0$ değilse kesitlerin çarpımı $0$ değildir. Demek ki çarpım bir $\mathbb{P}^{a-1} \times \mathbb{P}^{b-1} \to \mathbb{P}^{c-1}$ morfizması verir. $\mathbb{P}^{c-1}$'in bir noktası, bir $F \sim D + E$ efektif bölenidir. Üstündeki noktalar, $F$'yi $\sim D$ olan bir efektif bölen ile $\sim E$ olan bir efektif bölenin toplamı olarak yazmanın yollarıdır. Bunlar yalnızca sonlu sayıdadır. Demek ki @thm:mph-fibre-dimension gereğince görüntünün boyutu $(a - 1) + (b - 1)$'dir ve bu en çok $c - 1$'dir.
:::

$C$ üzerinde derecesi $2$ ve $h^0(G) = 2$ olan bir $G$ böleni varsa $C$'ye **cisim üzerinde hipereliptik eğri** (hyperelliptic curve over a field) deriz. Her $P$ noktası için $h^0(P) = 1$ olduğuna dikkat edin. Çünkü $h^0(P) = 2$ ise derecesi $1$ olan sonlu bir $C \to \mathbb{P}^1$ morfizması vardır; bu bir izomorfizmadır ve $g = 0$'dır. Demek ki bütün $P$'ler için $h^0(G - P) = 1$'dir ve @lem:rrcv-test gereğince $\mathcal{O}_C(G)$'nin kesitleri, derecesi $2$ olan bir $C \to \mathbb{P}^1$ morfizması verir. Tersine, böyle bir morfizmanın lifleri $G$ gibi bölenlerdir. Cinsi $2$ olan bir eğri, $G = K$ ile, hipereliptiktir.

Sıradaki teorem, **cisim üzerindeki eğriler için Clifford teoremi**dir (Clifford's theorem for curves).

::: theorem thm:rrcv-clifford (Clifford) {lean="none: Mathlib has no complete linear systems on a curve"}
$k$ cebirsel kapalı, $C$, $k$ üzerinde cinsi $g \geq 2$ olan pürüzsüz ve bağlantılı bir eğri ve $D$, $C$ üzerinde bir özel bölen olsun.

1. $h^0(D) - 1 \leq \frac{1}{2}\deg D$'dir.
2. Eşitlik geçerli ise $D = 0$'dır ya da $D \sim K$'dir ya da $C$ hipereliptiktir ve $r = h^0(D) - 1$ ile $D \sim rG$'dir.
3. $C$ hipereliptik ise $G$'nin sınıfı tek türlü belirlidir, $K \sim (g - 1)G$'dir ve $0 \leq r \leq g - 1$ için $h^0(rG) = r + 1$'dir.
:::

::: proof
Plan şöyledir.

- Madde 1, $D$ ve $K - D$ için @lem:rrcv-sum lemmasının Riemann-Roch teoremiyle birleşimidir.
- Madde 2 için, derecesi $2$ ve $h^0(G) = 2$ olan bir $G$ bölenine ulaşıncaya kadar, eşitliği koruyarak $D$'yi küçültürüz.
- Sonra $2g - 2$ derecesine kadar $D$'ye $G$'nin kopyalarını ekler ve $K$ ile karşılaştırırız.
- Bu karşılaştırma 3. maddeyi de verir.

*Madde 1.* Lemma $h^0(D) + h^0(K - D) \leq h^0(K) + 1 = g + 1$'i verir. @eq:rrcv-divisor-form gereğince $h^0(D) - h^0(K - D) = \deg D + 1 - g$'dir. Toplam $2h^0(D) \leq \deg D + 2$'dir.

*Daha küçük bir bölen.* $r = h^0(D) - 1$ ve $\deg D = 2r$ olsun. O zaman $h^0(K - D) = g - r$ ve $\deg(K - D) = 2(g - 1 - r)$'dir. $D \neq 0$ ve $D \not\sim K$ olsun. Derecesi $0$ olan ve sıfırdan farklı bir kesiti olan bir bölen $\sim 0$ olduğundan $1 \leq r$ ve $r \leq g - 2$'dir. Derecesi $2$ ve $h^0(G) = 2$ olan bir $G$ böleni bulunduğunu $r$ üzerinde tümevarımla gösteririz. $r = 1$ için $G = D$ alın. $r \geq 2$ olsun. Bir $E \sim K - D$ efektif böleni, $E$'de bir $P$ noktası ve $E$'de olmayan bir $Q$ noktası seçin. $h^0(D - P - Q) \geq r - 1 > 0$ olduğundan $D$'nin yerine, $P$ ve $Q$'yu içeren ve $\sim D$ olan bir efektif bölen koyabiliriz. $D'$, $D' \leq D$ ve $D' \leq E$ olan en büyük bölen olsun. $P$'yi içerir ve $Q$'yu içermez, dolayısıyla $0 < \deg D' < \deg D$'dir. $K(C)$ sabit demetinde $\mathcal{O}_C(D)$ ve $\mathcal{O}_C(E)$ alt demetlerinin kesişimi $\mathcal{O}_C(D')$, toplamı $\mathcal{O}_C(D + E - D')$'dür. Bu, şu tam diziyi verir:
$$ 0 \to \mathcal{O}_C(D') \to \mathcal{O}_C(D) \oplus \mathcal{O}_C(E) \to \mathcal{O}_C(D + E - D') \to 0 . $$ {#eq:rrcv-clifford-sequence}
$D + E \sim K$ olduğundan $g + 1 = h^0(D) + h^0(E) \leq h^0(D') + h^0(K - D')$ elde ederiz. Lemma ters eşitsizliği verir. Demek ki eşitlik geçerlidir ve 1. maddedeki gibi $h^0(D') - 1 = \frac{1}{2}\deg D'$ çıkar. Ayrıca $D' \leq D$ olduğundan $D'$ özeldir. Derecesi $2r < 2g - 2$'den küçüktür, dolayısıyla $D' \not\sim K$'dir. Tümevarım gereğince $G$ vardır.

*$K$ ile karşılaştırma.* $G$, derecesi $2$ ve $h^0(G) = 2$ olan herhangi bir bölen, $F$ de $0 \leq r \leq g - 1$ olmak üzere $\deg F = 2r$ ve $h^0(F) = r + 1$ olan bir efektif bölen olsun. @lem:rrcv-sum gereğince eklediğimiz her $G$ kopyası $h^0$'ı en az $1$ artırır. Demek ki $F' = F + (g - 1 - r)G$'nin derecesi $2g - 2$'dir ve $h^0(F') \geq g$'dir. O zaman $h^0(K - F') = h^0(F') - (2g - 2) - 1 + g \geq 1$ ve $\deg(K - F') = 0$'dır, dolayısıyla $F' \sim K$'dir. $F = 0$ için bu, $(g - 1)G \sim K$ olduğunu söyler. Çıkarır ve $F \sim rG$ elde ederiz.

*2. ve 3. maddeler.* $F = D$ ile bu, 2. maddedir. $F$, derecesi $2$ ve $h^0(F) = 2$ olan başka bir bölen olsun. Yerine $\sim F$ olan bir efektif bölen koyabiliriz ve $r = 1$ ile $F \sim G$ elde ederiz. @lem:rrcv-sum gereğince $h^0(rG) \geq r + 1$'dir. $r \leq g - 1$ için $(g - 1 - r)G \sim K - rG$ böleninin sıfırdan farklı bir kesiti vardır, dolayısıyla $rG$ özeldir ve 1. madde eşitliği verir.
:::

@fig:rrcv-clifford olanaklı ikilileri gösterir. Üçgenin dışında $h^0$'ı derece belirler.

::: figure fig:rrcv-clifford {fig=g14-rrcv-clifford width=0.95}
Cinsi $6$ olan bir eğri üzerindeki efektif bölenlerin derecesi ve $h^0 - 1$'i. Özel olmayan bölenler sağdaki doğrunun üzerindedir. Özel bölenler bu doğru ile Clifford doğrusu arasındadır. Üst doğruya yalnızca $0$, $K$ ve bir boyutlu hipereliptik doğrusal sistemin toplamları ulaşır.
:::

## Kanonik dönüşüm

::: theorem thm:rrcv-canonical (Kanonik dönüşüm) {lean="none: Mathlib has no complete linear systems on a curve"}
$k$ cebirsel kapalı ve $C$, $k$ üzerinde cinsi $g \geq 2$ olan pürüzsüz ve bağlantılı bir eğri olsun.

1. $\Omega_C$ demeti kesitleriyle üretilir. Demek ki bir $\varphi_K : C \to \mathbb{P}^{g-1}_k$ morfizması verir.
2. $\varphi_K$ morfizması ancak ve ancak $C$ hipereliptik değilse bir kapalı daldırmadır. O zaman görüntünün derecesi $2g - 2$'dir.
3. $C$ hipereliptik ise $\varphi_K$, derecesi $2$ olan $C \to \mathbb{P}^1$ morfizması ve ardından $\mathbb{P}^1$'in $\mathcal{O}(g - 1)$'in kesitleriyle verilen gömmesidir.
:::

::: proof
Bir $D$ efektif böleni için Riemann-Roch teoremi şunu verir:
$$ h^0(K - D) = g - \deg D + (h^0(D) - 1) . $$ {#eq:rrcv-canonical-span}

1. $D = P$ için $h^0(D) = 1$'dir, dolayısıyla $h^0(K - P) = g - 1$'dir. @lem:rrcv-test lemmasını kullanın.
2. $D = P + Q$ için $h^0(K - P - Q) = g - 2$'yi ancak ve ancak $h^0(P + Q) = 1$ ise elde ederiz. Bu, bütün $P$ ve $Q$'lar için ancak ve ancak $C$ hipereliptik değilse geçerlidir. İddiayı yine @lem:rrcv-test verir.
3. $\psi : C \to \mathbb{P}^1$, $G$'nin morfizması olsun. @thm:rrcv-clifford gereğince $\Omega_C \cong \psi^\ast\mathcal{O}(g - 1)$'dir. $H^0(\mathbb{P}^1, \mathcal{O}(g - 1)) \to H^0(C, \Omega_C)$ geri çekmesi birebirdir ve iki uzayın da boyutu $g$'dir.
:::

$C$ hipereliptik değilse $\varphi_K$'nin görüntüsüne **projektif uzayda kanonik eğri** (canonical curve in projective space) denir. $\Omega_C$ hiçbir seçim gerektirmediğinden, böyle iki eğri arasındaki her izomorfizma bir doğrusal dönüşümden gelir. Bir $D$ efektif böleni için $h^0(K - D)$ sayısı, $D$ üzerinde sıfır olan doğrusal formların uzayının boyutudur. Demek ki @eq:rrcv-canonical-span, kanonik eğri üzerindeki, derecesi $d$ olan bir bölenin, boyutu $d - h^0(D)$ olan bir projektif uzayı gerdiğini söyler.

## Küçük cins

::: proposition prop:rrcv-low-genus (Cinsi 3, 4 ve 5 olan kanonik eğriler) {lean="none: Mathlib has no complete linear systems on a curve"}
$k$ cebirsel kapalı ve $C \subset \mathbb{P}^{g-1}_k$, cinsi $g$ olan bir kanonik eğri olsun.

1. $g = 3$ için $C$ eğrisi pürüzsüz bir düzlem kuartiğidir. Tersine, her pürüzsüz düzlem kuartiği, cinsi $3$ olan bir kanonik eğridir.
2. $g = 4$ için $C$'yi içeren tam olarak bir kuadrik vardır. İndirgenemezdir ve $C$, onun bir kübik yüzeyle kesişimidir. Tersine, $\mathbb{P}^3_k$'de tipi $(2, 3)$ olan her pürüzsüz tam kesişim, cinsi $4$ olan bir kanonik eğridir.
3. $g = 5$ için $C$ eğrisi, doğrusal bağımsız üç kuadriğin üzerindedir. Böyle üç kuadrik boyutu $1$ olan bir şemada kesişiyorsa $C$ bu şemadır. Tersine, $\mathbb{P}^4_k$'deki üç kuadriğin her pürüzsüz tam kesişimi, cinsi $5$ olan bir kanonik eğridir ve onun, derecesi $3$ ve $h^0(D) = 2$ olan bir $D$ böleni yoktur.
:::

::: proof
$m \geq 2$ için @cor:rrcv-vanishing gereğince $h^0(C, \mathcal{O}_C(m)) = h^0(mK) = (2m - 1)(g - 1)$'dir. Sıfırdan farklı hiçbir doğrusal form $C$ üzerinde sıfır olmaz.

*Karşıt ifadeler.* $Z$, $\mathbb{P}^2$'de tipi $(4)$, $\mathbb{P}^3$'te tipi $(2, 3)$ ya da $\mathbb{P}^4$'te tipi $(2, 2, 2)$ olan pürüzsüz bir tam kesişim olsun. @eq:sdua-complete-intersection gereğince $\Omega_Z \cong \mathcal{O}_Z(1)$'dir. @thm:cpsp-intersection gereğince $h^0(\mathcal{O}_Z) = 1$'dir ve $\mathcal{O}_Z(1)$'in kesitleri, aralarında bağıntı olmadan, doğrusal formlardır. Demek ki $Z$ bağlantılıdır, $g = h^0(\Omega_Z)$ sayısı $3$, $4$ ya da $5$'tir ve gömme, kanonik dönüşümdür. @thm:rrcv-canonical gereğince $Z$ hipereliptik değildir.

1. $C$'nin $\mathbb{P}^2$'deki derecesi $2g - 2 = 4$'tür.
2. Dört değişkenli $10$ tane ikinci dereceden tek terimli vardır ve $h^0(\mathcal{O}_C(2)) = 9$'dur. Demek ki ikinci dereceden bir $F \neq 0$ formu $C$ üzerinde sıfırdır. Sıfırdan farklı hiçbir doğrusal form $C$ üzerinde sıfır olmadığından $F$ indirgenemezdir. $F'$, $C$ üzerinde sıfır olan ve $F$'nin bir katı olmayan, ikinci dereceden bir form daha olsun. O zaman $Z = V_+(F, F')$, $C$'yi içeren, boyutu $1$ olan bir tam kesişimdir ve $\mathcal{O}_Z(1)$'in derecesi $4$'tür. @thm:rrcv-degree teoreminin 2. maddesi gereğince bu derece, $C$'nin derecesi olan $6$'dan küçük olamaz; bu yanlıştır. Demek ki $F$ tek türlü belirlidir.

   $20$ tane kübik tek terimli vardır ve $h^0(\mathcal{O}_C(3)) = 15$'tir. Demek ki $C$ üzerinde sıfır olan kübik formların boyutu en az $5$, $F$'nin katlarının boyutu $4$'tür. $G$, $C$ üzerinde sıfır olan ve $F$'nin bir katı olmayan bir kübik form olsun. O zaman $Z = V_+(F, G)$, $C$'yi içeren bir tam kesişimdir. @thm:cpsp-intersection ve Riemann-Roch teoremi gereğince
$$ \chi(\mathcal{O}_Z(m)) = 6m - 3 = \chi(\mathcal{O}_C(m)) . $$ {#eq:rrcv-genus-four}
   Demek ki $\mathcal{O}_Z \to \mathcal{O}_C$'nin çekirdeğinin Euler karakteristiği her burgudan sonra $0$'dır. Büyük $m$ için burgusu kesitlerle üretilir (@thm:qcoh-serre) ve $H^1$'i sıfırdır (@thm:sfin-serre). Demek ki çekirdek $0$'dır ve $C = Z$'dir.
3. Beş değişkenli $15$ tane ikinci dereceden tek terimli vardır ve $h^0(\mathcal{O}_C(2)) = 12$'dir. Demek ki en az üç bağımsız kuadrik $C$'yi içerir. Bunlardan üçü, boyutu $1$ olan bir $Z$ şemasında kesişiyorsa $Z$ bir tam kesişimdir ve $\chi(\mathcal{O}_Z(m)) = 8m - 4 = \chi(\mathcal{O}_C(m))$'dir. Demek ki 2. maddedeki gibi $C = Z$'dir.

   Şimdi $C$ üç kuadriğin kesişimi, $D$ de derecesi $3$ ve $h^0(D) = 2$ olan bir efektif bölen olsun. @eq:rrcv-canonical-span gereğince üç bağımsız doğrusal form $D$ üzerinde sıfırdır. Demek ki $D$ bir $\ell$ doğrusunun içindedir. Kuadriklerin her biri $\ell$ ile, uzunluğu $3$ olan $D$'yi içeren bir şemada kesişir. $\ell$ üzerinde bu özelliği olan ikinci dereceden bir form $0$'dır. Demek ki üç kuadriğin hepsi $\ell$'yi içerir ve $\ell \subseteq C$'dir. $C$ indirgenemez ve derecesi $8$ olduğundan bu yanlıştır.
:::

*Cinsi $4$ olan bir eğri üzerinde bir boyutlu doğrusal sistemler.* Kuadrik pürüzsüz ise $\mathbb{P}^1 \times \mathbb{P}^1$'dir (@fig:rrcv-genus-four). İki izdüşüm, derecesi $3$ olan iki $C \to \mathbb{P}^1$ morfizması verir. Kuadrik bir koni ise yalnızca bir tane vardır (@exr:rrcv-cone).

::: figure fig:rrcv-genus-four {fig=g14-rrcv-genus-four width=0.9}
Pürüzsüz bir kuadrik üzerinde, cinsi $4$ olan bir kanonik eğri. İki ailenin her doğrusu eğriyi üç noktada keser. Demek ki eğrinin, derecesi $3$ olan bir boyutlu iki doğrusal sistemi vardır.
:::

## Bütün cinslerde denklemler

Genel olarak bir kanonik eğri kaç denkleme gerek duyar? Sıradaki ifade burada ispatlanmaz ve bu ciltteki hiçbir ispat ona dayanmaz. İkinci maddesi **Petri teoremi**dir (Petri's theorem).

::: theorem thm:rrcv-petri (Noether ve Petri) {lean="none: the statement is not proved in the text, and Mathlib has no canonical curves"}
$C \subset \mathbb{P}^{g-1}_{\mathbb{C}}$, $\mathbb{C}$ üzerinde, cinsi $g \geq 3$ olan bir kanonik eğri ve $I_C \subset S = \mathbb{C}[x_1, \dots, x_g]$ onun homojen ideali olsun.

1. $S_n \to H^0(C, \Omega_C^{\otimes n})$ dönüşümleri bütün $n \geq 0$'lar için örtendir. Demek ki $n \geq 2$ için $\dim(S/I_C)_n = (2n - 1)(g - 1)$'dir.
2. Derecesi $3$ olan bir $C \to \mathbb{P}^1$ morfizması yoksa ve $C$, derecesi $5$ olan pürüzsüz bir düzlem eğrisine izomorf değilse $I_C$ ideali ikinci dereceden formlarla üretilir.
:::

Bir ispat [@berkeschschreyer2015, Teorem 2.1 ve 2.2 ile Sonuç 2.3] kaynağındadır. Park, herhangi bir karakteristikteki cebirsel kapalı bir cisim üzerinde aynı sonuç için [@saintdonat1973] makalesine gönderir [@park2022, s. 1].

$g = 5$ için 1. madde, $C$'yi içeren tam olarak üç bağımsız kuadrik olduğunu söyler. Bir boyutlu bir doğrusal sistemde hareket eden, derecesi $3$ olan bir bölen bir doğru gerer ve yukarıdaki ispattaki gibi, $C$'yi içeren her kuadrik bu doğruyu içerir. Demek ki @prop:rrcv-low-genus ve 2. madde gereğince üç kuadrik ancak ve ancak $C$'nin derecesi $3$ olan bir boyutlu doğrusal sistemi yoksa bir eğride kesişir.

::: check chk:rrcv-canonical

1. $D$, cinsi $5$ olan pürüzsüz bir eğri üzerinde, derecesi $4$ olan bir efektif bölen olsun. $h^0(D)$ hangi değerleri alabilir ve hangisi eğrinin hipereliptik olduğunu gösterir?
2. Bunlardan hangileri kanonik eğridir: pürüzsüz bir düzlem kuintiği, $\mathbb{P}^1 \times \mathbb{P}^1$ üzerinde tipi $(3, 3)$ olan pürüzsüz bir eğri, orada tipi $(2, 4)$ olan pürüzsüz bir eğri?
3. $C$, karakteristik $0$ iken, cinsi $2$ olan $y^2 = x^6 + 1$ eğrisi olsun. $\varphi_K$ nedir?
:::
