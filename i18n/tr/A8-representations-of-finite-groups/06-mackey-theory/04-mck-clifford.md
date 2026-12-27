---
title: "Clifford teorisi"
source: content/A8-representations-of-finite-groups/06-mackey-theory/04-mck-clifford.md
source_hash: "3b99d76a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6.3 normal bir alt gruptan indükledi. Bu kısım öteki yönde gider: $G$'nin indirgenemez bir temsilini bir $N$ normal alt grubuna kısıtlar. Cevabın katı bir biçimi vardır ve $G$'nin indirgenemez karakterlerini, $N$ ile $G$ arasındaki bir alt grubun indirgenemez karakterlerine indirger.

Kısım boyunca $N$, $G$'nin bir normal alt grubudur. Kısım 6.2'ye göre $G$, $N$'nin karakterleri üzerinde $({}^g\theta)(n) = \theta(g^{-1}ng)$ ile etki eder ve $\operatorname{Irr}(N)$'yi permüte eder.

## Eylemsizlik grubu

::: definition def:mck-inertia (Eylemsizlik grubu)
$\theta \in \operatorname{Irr}(N)$ olsun. $\theta$'nın şu sabitleyenine **karakterin eylemsizlik grubu** (inertia group of a character) denir:
$$ I_G(\theta) = \{g \in G : {}^g\theta = \theta\}. $$
:::

::: lean def:mck-inertia
:::

Eylemsizlik grubu bir alt gruptur ve $N$'yi içerir, çünkü $n \in N$ için ${}^n\theta = \theta$'dır. Yörünge-sabitleyen teoremi gereğince $\theta$'nın tam olarak $[G : I_G(\theta)]$ farklı eşleniği vardır.

$\chi \in \operatorname{Irr}(G)$ ve $\theta \in \operatorname{Irr}(N)$ için $\langle \operatorname{Res}_N\chi, \theta \rangle \ne 0$ ise $\chi$, $\theta$'nın üzerindedir deriz ve bu $\chi$'lerin kümesi için $\operatorname{Irr}(G \mid \theta)$ yazarız.

## Clifford teoremi

::: theorem thm:mck-clifford (Clifford teoremi) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
$\chi \in \operatorname{Irr}(G)$ olsun ve $\theta$, $\operatorname{Res}_N\chi$'nin bir indirgenemez bileşeni olsun. $\theta_1 = \theta, \theta_2, \dots, \theta_t$, $\theta$'nın $G$ altındaki farklı eşlenikleri olsun. O zaman
$$ \operatorname{Res}_N\chi = e\,(\theta_1 + \theta_2 + \dots + \theta_t), $$
burada $e = \langle \operatorname{Res}_N\chi, \theta \rangle$ ve $t = [G : I_G(\theta)]$'dır. Özel olarak $\chi(1) = et\,\theta(1)$ olur.
:::

Buna **Clifford teoremi** (Clifford's theorem) deriz. Kısıtlamanın indirgenemez bileşenleri $G$'nin tek bir yörüngesini oluşturur ve hepsinin katlılığı aynıdır.

::: proof
$g \in G$ için $\operatorname{Res}_N\chi$ fonksiyonu $\chi(g^{-1}ng) = \chi(n)$ eşitliğini sağlar, dolayısıyla ${}^g(\operatorname{Res}_N\chi) = \operatorname{Res}_N\chi$ olur. $n \mapsto g^{-1}ng$ değişken değiştirmesi $N$'den $N$'ye birebir örtendir, dolayısıyla
$$ \langle \operatorname{Res}_N\chi, {}^g\theta \rangle = \frac{1}{|N|}\sum_{n \in N}\chi(n)\overline{\theta(g^{-1}ng)} = \frac{1}{|N|}\sum_{m \in N}\chi(m)\overline{\theta(m)} = e. $$
Demek ki her $\theta_i$ eşleniği $e$ katlılığıyla geçer.

Geriye, $\operatorname{Res}_N\chi$'nin her $\varphi$ indirgenemez bileşeninin $\theta$'nın bir eşleniği olduğunu göstermek kalır. @thm:indr-frobenius-reciprocity gereğince $\chi$, $\operatorname{Ind}_N^G\theta$'nın bir indirgenemez bileşenidir, dolayısıyla $\varphi$, $\operatorname{Res}_N\operatorname{Ind}_N^G\theta$'nın bir indirgenemez bileşenidir. @thm:mck-formula teoremini $H = K = N$ ile uygulayın. $N$ normal olduğundan $NsN = sN$'dir; dolayısıyla çift yan kümeler $N$'nin yan kümeleridir ve $N \cap sNs^{-1} = N$ olur. Demek ki
$$ \operatorname{Res}_N\operatorname{Ind}_N^G\theta = \sum_{sN \in G/N}{}^s\theta, $$
ve bir $s$ için $\varphi = {}^s\theta$ olur. Son olarak, yörünge-sabitleyen teoremi gereğince $t = [G : I_G(\theta)]$'dır ve dereceler $\chi(1) = et\,\theta(1)$ verir.
:::

İşte ilk örnek. $A_4$'te $N = V_4$ olsun; dört doğrusal karakteri $1, \mu_1, \mu_2, \mu_3$'tür. $(1\ 2\ 3)$ ile eşleme üç çift transpozisyonu devirli olarak permüte eder, dolayısıyla $\mu_1, \mu_2, \mu_3$'ü de devirli olarak permüte eder. Demek ki $I_{A_4}(\mu_1) = V_4$ ve $t = 3$ olur. Derecesi $3$ olan $\psi$ karakterinin $V_4$'e kısıtlaması $3, -1, -1, -1$'dir; bu, $e = 1$ ile $\mu_1 + \mu_2 + \mu_3$'tür.

Aynı $N = V_4$ ile $S_4$'te $S_4/V_4 \cong S_3$ grubu $\mu_1, \mu_2, \mu_3$'ü olanaklı her biçimde permüte eder (@fig:mck-clifford). $\mu_1$'in eylemsizlik grubunun mertebesi $8$'dir, dolayısıyla $t = 3$ olur. Hem $\chi_3$'ün hem $\chi_3'$'nün kısıtlaması $\mu_1 + \mu_2 + \mu_3$'tür. $\chi_2 = 2, 0, 2, -1, 0$ karakteri $V_4$ üzerinde $2$'dir, dolayısıyla $t = 1$ ve $e = 2$ ile $\operatorname{Res}\chi_2 = 2 \cdot 1$ olur. $e$ katlılığı $1$'den büyük olabilir.

::: figure fig:mck-clifford {fig=a8-mck-clifford width=0.85}
$V_4$'ün dört doğrusal karakteri, üç çift transpozisyondaki değerleriyle. $S_3 \cong S_4/V_4$ grubu aşikâr karakteri sabit bırakır ve öteki üçünü olanaklı her biçimde permüte eder, dolayısıyla iki yörünge vardır. $\mu_1$'in eylemsizlik grubu $V_4 \rtimes \langle (1\ 2) \rangle$, yani mertebesi $8$ olan bir dihedral gruptur.
:::

## Clifford karşılık gelmesi

$\theta \in \operatorname{Irr}(N)$ ve $I = I_G(\theta)$ olsun. $G$'nin $\theta$'nın üzerindeki karakterleri, daha küçük olan $I$ grubununkilerden gelir.

::: proposition prop:mck-clifford-correspondence (Clifford karşılık gelmesi) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
$\eta \mapsto \operatorname{Ind}_I^G\eta$ dönüşümü, $\operatorname{Irr}(I \mid \theta)$'dan $\operatorname{Irr}(G \mid \theta)$ üzerine birebir örten bir dönüşümdür.
:::

::: proof
$t = [G : I]$ olsun ve $\theta_1, \dots, \theta_t$, $\theta$'nın eşlenikleri olsun. $\eta \in \operatorname{Irr}(I \mid \theta)$ olsun. $\theta$, $I$ altında değişmez olduğundan, $N \le I$ için @thm:mck-clifford, $f \ge 1$ olmak üzere $\operatorname{Res}_N\eta = f\theta$ verir. @thm:mck-formula teoremini $\operatorname{Res}_N\operatorname{Ind}_I^G\eta$'ya uygulayın. $N \subseteq I$ ve $N$ normal olduğundan $NsI = sI$ ve $N \cap sIs^{-1} = N$ olur. Demek ki
$$ \operatorname{Res}_N\operatorname{Ind}_I^G\eta = \sum_{sI \in G/I}{}^s(f\theta) = f(\theta_1 + \dots + \theta_t), $$
çünkü $sI$ yan kümeleri $\theta$'nın her eşleniğini bir kez verir.

$\chi$, $\operatorname{Ind}\eta$'nın bir indirgenemez bileşeni olsun. Karşılıklılık gereğince $\eta$, $\operatorname{Res}_I\chi$'nin bir indirgenemez bileşenidir, dolayısıyla $\operatorname{Res}_N\chi$, $f\theta$'yı içerir. @thm:mck-clifford gereğince $e \ge f$ olmak üzere $\operatorname{Res}_N\chi = e(\theta_1 + \dots + \theta_t)$ olur. Ama $\chi$, $\operatorname{Ind}\eta$'nın bir parçasıdır, dolayısıyla $e \le f$'dir. Buradan $\operatorname{Res}_N\chi = \operatorname{Res}_N\operatorname{Ind}\eta$ ve $\chi(1) = \operatorname{Ind}\eta(1)$ olur. Demek ki $\operatorname{Ind}\eta = \chi$ indirgenemezdir ve $\theta$'nın üzerindedir.

Birebirlik için, $\beta$ bir karakter ya da $0$ olmak üzere $\operatorname{Res}_I\chi = \eta + \beta$ yazın. O zaman $\operatorname{Res}_N\beta = e(\theta_2 + \dots + \theta_t)$, $\theta$'yı içermez. Demek ki $\eta$, $\operatorname{Res}_I\chi$'nin $\theta$'nın üzerindeki tek indirgenemez bileşenidir. Bir $\eta' \in \operatorname{Irr}(I \mid \theta)$ için $\operatorname{Ind}\eta' = \chi$ ise karşılıklılık gereğince $\eta'$ de böyle bir bileşendir ve $\eta' = \eta$ olur.

Örtenlik için $\chi \in \operatorname{Irr}(G \mid \theta)$ olsun. $\operatorname{Res}_I\chi$'nin bir $\eta$ indirgenemez bileşeninin $N$'ye kısıtlaması $\theta$'yı içerir, dolayısıyla $\eta \in \operatorname{Irr}(I \mid \theta)$ olur. Karşılıklılık gereğince $\chi$, indirgenemez olan $\operatorname{Ind}\eta$'nın bir indirgenemez bileşenidir. Demek ki $\chi = \operatorname{Ind}\eta$ olur.
:::

Demek ki $\theta$'nın üzerinde $G$ için olan problem, $\theta$'nın üzerinde, $\theta$'nın değişmez olduğu $I$ için olan probleme dönüşür. $I = N$ olduğunda $\operatorname{Irr}(N \mid \theta)$ kümesi $\{\theta\}$'dır ve $\operatorname{Ind}\theta$ indirgenemezdir. Bu, yine @prop:mck-normal-criterion önermesidir.

## İndeksi iki olan alt gruplar

::: corollary cor:mck-index-two (İndeksi 2 olan bir alt gruba kısıtlama) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
$N$'nin $G$'deki indeksi $2$ olsun, $\varepsilon$, $G$'nin çekirdeği $N$ olan doğrusal karakteri olsun ve $\chi \in \operatorname{Irr}(G)$ olsun. O zaman $\operatorname{Res}_N\chi$ ya indirgenemezdir ya da derecesi $\chi(1)/2$ olan, birbirine eşlenik, farklı iki indirgenemez karakterin toplamıdır. İkinci durum ancak ve ancak $N$'nin dışında $\chi = 0$ ise, yani $\chi\varepsilon = \chi$ ise ortaya çıkar.
:::

::: proof
$\langle \chi, \chi \rangle_G = 1$ içindeki toplamı $N$'ye ve tümleyenine ayırın:
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_N = \frac{2}{|G|}\sum_{n \in N}|\chi(n)|^2 = 2 - \frac{2}{|G|}\sum_{g \notin N}|\chi(g)|^2. $$
@thm:mck-clifford gereğince sol taraf $e^2t$'dir. Bu en çok $2$'dir, dolayısıyla $e = 1$ ve $t \in \{1, 2\}$ olur. $t = 1$ ise kısıtlama indirgenemezdir. $t = 2$ ise kısıtlama, $\theta_1(1) = \theta_2(1)$ olmak üzere $\theta_1 + \theta_2$'dir ve normun $2$ olması, $N$'nin dışında $\chi = 0$ demektir. Tersine, $N$'nin dışında $\chi = 0$ ise norm $2$'dir, dolayısıyla $t = 2$ olur. $N$'nin dışında $\varepsilon = -1$ olduğundan bu, $\chi\varepsilon = \chi$ ile aynı şeydir.
:::

$S_4$ ve $A_4$ için $\chi_2 = 2, 0, 2, -1, 0$ karakteri, $(1\ 2)$ ve $(1\ 2\ 3\ 4)$'ün tek permütasyonlardan oluşan sınıflarında $0$'dır. Demek ki $\lambda + \bar\lambda$'ya ayrılır. $\chi_3$ karakteri $(1\ 2)$'de $1$'dir, dolayısıyla $\psi$ olarak indirgenemez kalır. Bu, Bölüm 5'in resmidir. $S_5$ ve $A_5$ için $V$, derecesi $4$ ve karakteri $\pi - 1$ olan temsil olsun; $\Lambda^2 V$'nin, derecesi $6$ olan karakterini alın. $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3\ 4)$ ve $(1\ 2\ 3\ 4\ 5)$ elemanlarının sınıfları üzerindeki değerleri $6, 0, -2, 0, 0, 0, 1$'dir ve normu $1$'dir. Tek permütasyonlardan oluşan üç sınıfta $0$'dır, dolayısıyla $A_5$'in derecesi $3$ olan iki karakterine ayrılır (@thm:ctab-a5).

::: check chk:mck-clifford
1. $N$ değişmeli ve normal, $\chi \in \operatorname{Irr}(G)$ olsun. Clifford teoreminde $\chi(1) = et$ olduğunu gösterin.
2. $D_4$'te $N = C_4 = \langle r \rangle$ için $I_{D_4}(\lambda_1)$'i bulun.
3. $S_3$'ün hangi indirgenemez karakterleri $A_3$ üzerinde ayrılır?
:::
