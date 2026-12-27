---
title: İlk sonuçlar
source: content/A5-galois-theory/06-galois-fundamental-theorem/07-ftgt-consequences.md
source_hash: "d0f93be6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Temel teorem, cisimlerle ilgili soruları sonlu gruplarla ilgili sorulara çevirir. Bu kısım temel teoremi üç kez kullanır. Cebirin temel teoremini Sylow teoreminden ispatlar. Bölüm 3'ün @sec:rcc-converse kısmında açık bıraktığı çizilebilir sayı ölçütünü tamamlar. Ayrıca iki küçük cisimden oluşan bir cismin Galois grubunu hesaplar.

## Cebirin temel teoremi

S23, sabit olmayan her karmaşık polinomun karmaşık bir kökü olduğunu söylemişti (@thm:fta-fundamental). İşte analizden yalnızca iki olgu kullanan ve geri kalan her şeyi gruba yükleyen bir ispat.

1. Derecesi tek sayı olan bir gerçek polinomun gerçek bir kökü vardır. Büyük $\lvert x\rvert$ için işareti baş teriminin işaretiyle aynıdır, yani iki işareti de alır ve ara değer teoremi (N1, @thm:intermediate-value) bir kök verir.
2. Her karmaşık sayının karmaşık bir karekökü vardır: $re^{i\varphi}$ sayısının karekökü $\sqrt r\,e^{i\varphi/2}$'dir.

Birinci olgudan şu çıkar: $\mathbb{R}$'nin derecesi $m > 1$ tek sayısı olan bir genişlemesi yoktur. İlkel eleman teoremine (@thm:sepn-primitive-element) göre böyle bir $E$ genişlemesi bir $\alpha$ için $\mathbb{R}(\alpha)$'dır. $\alpha$'nın minimal polinomu, derecesi tek sayı $m$ olan indirgenemez bir polinomdur. Birinci olguya göre gerçek bir kökü vardır, dolayısıyla $m = 1$. İkinci olgudan şu çıkar: $\mathbb{C}$'nin 2. dereceden bir genişlemesi yoktur. @thm:rcc-tower öncesindeki açıklamaya göre böyle bir genişleme $d \in \mathbb{C}$ için $\mathbb{C}(\sqrt d)$ olurdu ve $d$'nin $\mathbb{C}$ içinde zaten bir karekökü vardır.

::: theorem thm:ftgt-fta (Cebirin temel teoremi)
Sabit olmayan her $f \in \mathbb{C}[x]$ polinomunun $\mathbb{C}$ içinde bir kökü vardır.
:::

::: proof
$E$, $f$'nin $\mathbb{C}$ üzerindeki parçalanma cismi olsun. $\mathbb{C}$'nin her sonlu $E$ genişlemesinin $\mathbb{C}$'nin kendisi olduğunu göstermek yeterlidir.

Kule yasasına göre $E/\mathbb{R}$ sonludur ve karakteristik 0 olduğu için ayrılabilirdir. $L$, $E/\mathbb{R}$'nin bir normal kapanışı olsun (@def:sepn-normal-closure). O zaman @sec:ftgt-galois kısmının sonunda gösterildiği gibi $L/\mathbb{R}$ Galois'dır ve $\mathbb{R} \subset \mathbb{C} \subseteq E \subseteq L$. $G = \operatorname{Gal}(L/\mathbb{R})$ olsun ve $m$ tek sayı olmak üzere $\lvert G\rvert = 2^km$ yazın.

Birinci Sylow teoremine (A3, @thm:syl-first) göre $G$'nin mertebesi $2^k$ olan bir $P$ alt grubu vardır. @thm:ftgt-fundamental gereğince sabit cismi $L^P$'nin $\mathbb{R}$ üzerindeki derecesi $[G : P] = m$'dir. Bu derece tek sayıdır, yani $m = 1$ ve $G$ bir 2-grubudur.

Şimdi $H = \operatorname{Gal}(L/\mathbb{C})$ olsun. $[\mathbb{C} : \mathbb{R}] = 2$ olduğu için $H$, $G$'nin mertebesi $2^{k-1}$ olan bir alt grubudur. $k \geq 2$ olduğunu varsayalım. @prop:jh-p-group-series gereğince $H$'nin indeksi 2 olan bir $H_1$ alt grubu vardır. Sabit cismi $L^{H_1}$'in $\mathbb{C}$ üzerindeki derecesi $[H : H_1] = 2$ olur ve bu imkânsızdır. Demek ki $k = 1$ ve $L = \mathbb{C}$. $E \subseteq L$ olduğundan $E = \mathbb{C}$.
:::

::: lean thm:ftgt-fta
:::

@fig:ftgt-fta içindeki resim ispatın iki yarısını gösterir. Analiz yalnızca iki olguda görünür. Sylow teoremi derecenin tek sayı olan çarpanını $\mathbb{R}$'ye indirir; orada bu çarpan 1 olmak zorundadır. Geriye kalan 2-grubu ise $\mathbb{C}$'nin ikinci dereceden bir genişlemesini gerektirirdi.

::: figure fig:ftgt-fta {fig=a5-ftgt-fta width=0.7}
@thm:ftgt-fta ispatı, $\lvert\operatorname{Gal}(L/\mathbb{R})\rvert = 2^km$ ($m$ tek sayı) olan bir Galois genişlemesi $L$ içinde $\mathbb{R}$ üzerindeki iki kule olarak. Sağda: bir Sylow 2-alt grubunun sabit cismi $L^P$'nin $\mathbb{R}$ üzerindeki derecesi olan $m$ tek sayıdır, yani $m = 1$. Solda: $\mathbb{C}$ üzerinde derecesi 2 olan bir $E'$ cismi indeksi 2 olan bir alt gruptan gelirdi ve var olamaz, dolayısıyla $L = \mathbb{C}$.
:::

## Çizilebilir sayılar

@sec:rcc-converse kısmı, bir sayının ancak ve ancak minimal polinomunun parçalanma cisminin derecesi 2'nin bir kuvveti ise çizilebilir olduğunu ispatsız söylemişti. Temel teorem ispatı verir.

::: theorem thm:ftgt-constructible-2group (Çizilebilir sayılar ve 2-grupları) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
$z \in \mathbb{C}$ sayısı $\mathbb{Q}$ üzerinde cebirsel olsun ve $L \subset \mathbb{C}$, minimal polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismi olsun. O zaman $z$, ancak ve ancak $[L : \mathbb{Q}]$ 2'nin bir kuvveti ise, yani $\operatorname{Gal}(L/\mathbb{Q})$ bir 2-grubu ise çizilebilirdir.
:::

::: proof
$[L : \mathbb{Q}] = 2^k$ olsun ve $G = \operatorname{Gal}(L/\mathbb{Q})$ alalım. $L/\mathbb{Q}$ Galois olduğundan $\lvert G\rvert = 2^k$. @prop:jh-p-group-series gereğince $\lvert G_i\rvert = 2^{k-i}$ olan $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_k = \{1\}$ alt grupları vardır. $K_i = L^{G_i}$ olsun. @thm:ftgt-fundamental gereğince $\mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_k = L$ ve $[L : K_i] = 2^{k-i}$, yani her adımın derecesi 2'dir. Bu, tepesinde $z \in L$ bulunan bir ikinci dereceden genişlemeler kulesidir, dolayısıyla $z$, @thm:rcc-tower gereğince çizilebilirdir.

Tersine, $z$ çizilebilir olsun. @thm:rcc-tower gereğince $\mathbb{C}$ içinde $z \in K_n$ olan ve $\alpha_i^2 = d_i \in K_{i-1}$ olmak üzere $K_i = K_{i-1}(\alpha_i)$ koşulunu sağlayan bir $\mathbb{Q} = K_0 \subset \dots \subset K_n$ kulesi vardır. $M \subset \mathbb{C}$, $m_{\alpha_1}, \dots, m_{\alpha_n}$ polinomları arasındaki farklı olanların çarpımının $\mathbb{Q}$ üzerindeki parçalanma cismi olsun. $M$, $\mathbb{Q}$ üzerinde Galois'dır; $G = \operatorname{Gal}(M/\mathbb{Q})$ alalım. @prop:ftgt-orbit-minpoly gereğince $m_{\alpha_i}$'nin kökleri $\sigma \in G$ için $\sigma(\alpha_i)$ elemanlarıdır, dolayısıyla bunlar $M$'yi üretir.

$F_i = \mathbb{Q}(\sigma(\alpha_j) : \sigma \in G, \ j \leq i)$ olsun; böylece $F_0 = \mathbb{Q}$ ve $F_n = M$. $d_i$ elemanı, $\alpha_1, \dots, \alpha_{i-1}$ cinsinden rasyonel katsayılı bir polinomdur. Dolayısıyla $\sigma(d_i)$, $\sigma(\alpha_1), \dots, \sigma(\alpha_{i-1})$ cinsinden aynı polinomdur ve $F_{i-1}$ içindedir. Her $\sigma(\alpha_i)$, $\sigma(d_i)$'nin bir kareköküdür. Yani $F_i$, $F_{i-1}$'den karekökler tek tek eklenerek elde edilir ve her adımın derecesi 1 ya da 2'dir. Bu nedenle $[M : \mathbb{Q}]$, 2'nin bir kuvvetidir.

$M$, $\mathbb{Q}$ üzerinde normaldir ve $z \in K_n$ elemanını içerir; dolayısıyla $z$'nin minimal polinomunun her kökünü içerir ve $L \subseteq M$. Kule yasasına göre $[L : \mathbb{Q}]$, $[M : \mathbb{Q}]$'yu böler, yani 2'nin bir kuvvetidir.
:::

Teorem, derecenin çözemediği soruyu çözer. $x^4 - x - 1$ polinomunun bir kökünün derecesi 4'tür. Bölüm 10, parçalanma cisminin grubunun mertebesi 24 olan $S_4$ olduğunu gösterir, yani kök çizilebilir değildir. Öte yandan $x^4 - 4x^2 + 2$ polinomunun bir kökü $\sqrt{2 + \sqrt 2} = 2\cos(\pi/8)$'dir. Parçalanma cismi $\mathbb{Q}(\sqrt{2 + \sqrt 2})$'nin derecesi 4'tür ve teorem, iki karekökle yapılan çizimle uyuşur.

## Bileşik cisimler

İki Galois genişlemesi bir araya getirilince grupları birleşir. Sıradaki önerme bunun aracıdır ve Bölüm 7 ile 8 onu sık kullanır.

::: proposition prop:ftgt-compositum (Bileşik cisimlerin Galois grupları) {lean="none: the proof is long and is left to a later pass"}
$K \subseteq L$ ve $K \subseteq F$, ortak bir cismin içindeki cisimler olsun ve $L/K$ sonlu Galois olsun.

1. $LF/F$ Galois'dır ve $\sigma \mapsto \sigma|_L$ kısıtlaması bir $\operatorname{Gal}(LF/F) \to \operatorname{Gal}(L/L \cap F)$ izomorfizmasıdır. Özellikle $[LF : F] = [L : L \cap F]$.
2. $F/K$ de sonlu Galois ise $LF/K$ Galois'dır ve $\sigma \mapsto (\sigma|_L, \sigma|_F)$, $\operatorname{Gal}(LF/K) \to \operatorname{Gal}(L/K) \times \operatorname{Gal}(F/K)$ için birebir bir homomorfizmadır. Bu dönüşüm ancak ve ancak $L \cap F = K$ ise örtendir.
:::

::: proof
1. @thm:ftgt-galois-equiv gereğince $L$, ayrılabilir bir $f \in K[x]$ polinomunun $K$ üzerindeki parçalanma cismidir. O zaman $LF$, $F$ üzerinde $f$'nin kökleriyle üretilir; yani $f$'nin $F$ üzerindeki parçalanma cismidir ve $LF/F$ Galois'dır. Her $\sigma \in \operatorname{Gal}(LF/F)$, $K$'yı sabit bırakır ve $f$'nin $L$'yi üreten köklerini permüte eder; dolayısıyla $\sigma(L) = L$ ve $\sigma|_L \in \operatorname{Gal}(L/K)$. Kısıtlama bir homomorfizmadır. $\sigma|_L = 1$ ise $\sigma$, $L$'yi ve $F$'yi, dolayısıyla $LF$'yi sabit bırakır; yani $\sigma = 1$.

$H$ görüntü olsun. $L^H = L \cap F$ olduğunu gösterelim. $F$'nin her elemanı her $\sigma$ tarafından sabit bırakılır, dolayısıyla $L \cap F \subseteq L^H$. Tersine, $a \in L$ elemanı $H$ tarafından sabit bırakılıyorsa her $\sigma \in \operatorname{Gal}(LF/F)$ için $\sigma(a) = \sigma|_L(a) = a$. $LF/F$ için @thm:ftgt-galois-equiv teoreminin (d) koşuluna göre $a \in F$. Yani $L^H = L \cap F$ ve @thm:ftgt-fundamental gereğince $H = \operatorname{Gal}(L/L \cap F)$. Dereceler (c) koşulundan çıkar.

2. $L$ ve $F$, ayrılabilir $f$ ve $g$ polinomlarının $K$ üzerindeki parçalanma cisimleri olsun. O zaman $LF$, $fg$'nin farklı indirgenemez çarpanlarının çarpımının parçalanma cismidir ve bu çarpım ayrılabilirdir. Yani $LF/K$ Galois'dır. Madde 1'deki gibi her $\sigma \in \operatorname{Gal}(LF/K)$, $L$'yi $L$'ye ve $F$'yi $F$'ye götürür. Dolayısıyla dönüşüm tanımlıdır ve bir homomorfizmadır. Çekirdeğindeki bir eleman $L$'yi ve $F$'yi sabit bırakır, yani birim elemandır. Madde 1 ve kule yasasına göre
$$ [LF : K] = [LF : F][F : K] = [L : L \cap F][F : K] . $$
Dönüşüm ancak ve ancak $[LF : K] = [L : K][F : K]$ ise, yani $[L : L \cap F] = [L : K]$ ise, yani $L \cap F = K$ ise örtendir.
:::

::: example ex:ftgt-compositum (İki bileşik cisim)
1. $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $F = \mathbb{Q}(\sqrt 5)$ olsun. @prop:ftgt-v4 gereğince $L$'nin kuadratik alt cisimleri $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$ ve $\mathbb{Q}(\sqrt 6)$'dır ve hiçbiri $\mathbb{Q}(\sqrt 5)$ değildir. Yani $L \cap F = \mathbb{Q}$ ve madde 2'ye göre $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)/\mathbb{Q}) \cong V_4 \times \mathbb{Z}/2$, mertebesi 8.
2. $L = \mathbb{Q}(\omega)$ ve $F = \mathbb{Q}(\sqrt[3]{2})$ olsun. Dereceleri 2 ve 3 aralarında asaldır, dolayısıyla kule yasasına göre $L \cap F = \mathbb{Q}$. Madde 1'e göre $\operatorname{Gal}(\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}(\sqrt[3]{2})) \cong \operatorname{Gal}(\mathbb{Q}(\omega)/\mathbb{Q})$, mertebesi 2. Burada $F$, $\mathbb{Q}$ üzerinde Galois değildir ve madde 1 bunu gerektirmez.
:::

::: pitfall pit:ftgt-compositum-not-product (Çarpım için kesişim taban cisim olmalıdır)
$\mathbb{Q}(\sqrt 2)$ ve $\mathbb{Q}(\sqrt 2, \sqrt 3)$, $\mathbb{Q}$ üzerinde Galois'dır ve grupları 2 ve 4 mertebelidir. Bileşik cisimleri $\mathbb{Q}(\sqrt 2, \sqrt 3)$'tür ve derecesi 8 değil 4'tür. Kesişim $\mathbb{Q}$ değil $\mathbb{Q}(\sqrt 2)$'dir ve madde 2'deki dönüşüm örten değildir.
:::

::: check chk:ftgt-consequences
1. @thm:ftgt-fta ispatında $[L^P : \mathbb{R}]$ derecesi neden tek sayıdır?
2. $2\cos(2\pi/7)$ çizilebilir mi? $\mathbb{Q}(\zeta_7)$'nin derecesini ve @thm:ftgt-constructible-2group teoremini kullanın.
3. @prop:ftgt-compositum önermesinin 1. maddesiyle $[\mathbb{Q}(\sqrt 2, i) : \mathbb{Q}(i)]$ değerini bulun.
:::
