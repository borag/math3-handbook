---
title: "Kapalı alt grup teoremi"
source: content/G12-lie-groups/03-closed-subgroups/02-gsub-closed.md
source_hash: "270b13ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$GL(n, \mathbb{R})$'nin kapalı bir alt küme olan bir alt grubu bir Lie grubudur. G4, bu [[closed-subgroup-theorem|kapalı alt grup teoremini]] (@thm:lgp-closed-subgroup) $e^Xe^Y$ matris çarpımlarıyla ispatlar. Genel bir Lie grubunda matris yoktur. Onların yerini üstel dönüşüm alır ve işi dizilerle ilgili bir lemma yapar.

$G$, Lie cebiri $\mathfrak{g}$ olan bir Lie grubu, $H$ de kapalı bir alt grup olsun. $\mathfrak{g}$ üzerinde bir norm sabitliyoruz. $H$ bir Lie grubu olacaksa Lie cebiri şu olmalıdır:
$$ \mathfrak{h} = \{ X \in \mathfrak{g} : \exp(tX) \in H \text{, şu değerlerin her biri için: } t \in \mathbb{R} \} . $$ {#eq:gsub-algebra}

## Yönlerin limitleri

::: lemma lem:gsub-limit (Yönlerin limitleri) {lean="none: Mathlib has no exponential map of a Lie group"}
$H$, $G$'nin kapalı bir alt grubu olsun. $X_k \in \mathfrak{g}$ olsun; her $k$ için $X_k \ne 0$ ve $\exp X_k \in H$, ayrıca $X_k \to 0$ olsun. $X_k/|X_k| \to X$ ise $X \in \mathfrak{h}$'dir.
:::

::: proof
$t \in \mathbb{R}$'yi sabitleyin ve $m_k$, $m_k|X_k| \le t$ olan en büyük tam sayı olsun. O zaman $\big| m_k|X_k| - t \big| \le |X_k| \to 0$ olur. Demek ki
$$ m_kX_k = \big( m_k|X_k| \big) \, \frac{X_k}{|X_k|} \longrightarrow tX . $$
Şimdi $\exp(m_kX_k) = (\exp X_k)^{m_k} \in H$ olur. Üstel dönüşüm süreklidir ve $H$ kapalıdır, dolayısıyla $\exp(tX) \in H$ olur.
:::

Lemma şunu söyler: $H$'nin $e$'ye giden bir dizisi, yönleri yakınsarsa, $H$'nin tek parametreli bir alt grubunu bütünüyle verir (@fig:gsub-limit). Yaklaşık olarak $X$ yönündeki küçük adımlar toplanınca $X$ yönünde uzun bir yol eder. $X_k$ elemanlarının $\mathfrak{h}$ içinde olması gerekmez.

::: figure fig:gsub-limit {fig=g12-gsub-limit width=1.0}
Limit lemması. (a) $H$'nin elemanlarının $X_k$ logaritmaları ve bunların, yarıçapı $t$ olan çembere yakın $m_kX_k$ katları. Yönler $X$'e yakınsar, son katlar da $tX$'e yakınsar. (b) Simit üzerinde eğimi $\sqrt 2$ olan yoğun $L$ doğrusu ve düşey eksene dönüşleri. Bunlar $(0, 1)$ yönünde $(0, 0)$'a yakınsar. Ama $(0, t)$ yalnızca sayılabilir çoklukta $t$ için $L$ içindedir. Lemma geçersizdir, çünkü $L$ kapalı değildir.
:::

## Teorem

::: theorem thm:gsub-closed-subgroup (Kapalı alt gruplar Lie gruplarıdır) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$H$, bir $G$ Lie grubunun kapalı bir alt grubu olsun. O zaman $H$, $G$'nin bir [[embedded-submanifold|gömülü altmanifoldudur]] ve bu pürüzsüz yapıyla bir Lie grubudur. Lie cebiri, @eq:gsub-algebra ile verilen $\mathfrak{h}$ alt cebiridir.
:::

::: proof
*Adım 1: $\mathfrak{h}$ bir alt cebirdir ve $h \in H$ için $\operatorname{Ad}(h)\mathfrak{h} = \mathfrak{h}$'dir.* Tanım gereği $\mathfrak{h}$, elemanlarının katlarını içerir. $X, Y \in \mathfrak{h}$ ve $X + Y \ne 0$ olsun. Büyük $k$ için Baker-Campbell-Hausdorff formülü (@eq:gexp-remainder ile birlikte @thm:gexp-dynkin) şunu verir:
$$ \exp(X/k) \exp(Y/k) = \exp Z_k , \qquad Z_k = \frac{1}{k}(X + Y) + O(k^{-2}) . $$ {#eq:gsub-sum}
Demek ki $Z_k \to 0$ olur ve büyük $k$ için $Z_k \ne 0$'dır. $Z_k/|Z_k|$ yönü $(X + Y)/|X + Y|$'ye yakınsar ve $\exp Z_k \in H$'dir. @lem:gsub-limit gereğince $X + Y \in \mathfrak{h}$ olur. $h \in H$ ve $Y \in \mathfrak{h}$ için @thm:gliea-ad gereğince $\exp(t\operatorname{Ad}(h)Y) = h\exp(tY)h^{-1} \in H$ olur, dolayısıyla $\operatorname{Ad}(h)Y \in \mathfrak{h}$'dir. Bu yüzden $X, Y \in \mathfrak{h}$ için $\operatorname{Ad}(\exp tX)Y$ eğrisi $\mathfrak{h}$ vektör uzayının içindedir ve $t = 0$'daki $[X, Y]$ türevi de öyledir.

*Adım 2: $e$'nin yakınında yalnızca $\exp \mathfrak{h}$, $H$ içindedir.* $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{h}$ olan bir $\mathfrak{m}$ vektör uzayı seçin. Şu özelliği olan bir $\varepsilon > 0$ bulunduğunu iddia ediyoruz: $Y \in \mathfrak{m}$, $|Y| < \varepsilon$ ve $\exp Y \in H$ ise $Y = 0$'dır. Bulunmasaydı $Y_k \ne 0$, $Y_k \to 0$ ve $\exp Y_k \in H$ olan $Y_k \in \mathfrak{m}$ elemanları olurdu. $\mathfrak{m}$'nin birim küresi kompakttır, dolayısıyla $Y_k/|Y_k| \to Y \in \mathfrak{m}$ ve $|Y| = 1$ olan bir alt diziye geçebiliriz. @lem:gsub-limit gereğince $Y \in \mathfrak{h}$ olur. Ama $\mathfrak{m} \cap \mathfrak{h} = \{0\}$'dır; bu bir çelişkidir.

*Adım 3: $e$'de bir [[slice-chart|dilim haritası]].* Şu dönüşümü alalım:
$$ \Phi \colon \mathfrak{m} \times \mathfrak{h} \to G , \qquad \Phi(Y, X) = \exp Y \, \exp X . $$ {#eq:gsub-phi}
Bunun $(0, 0)$'daki diferansiyeli $(Y, X) \mapsto Y + X$'tir ve bu tersinirdir. Ters fonksiyon teoremi gereğince $0$ merkezli öyle $U_{\mathfrak{m}}$ ve $U_{\mathfrak{h}}$ yuvarları vardır ki $\Phi$, $U_{\mathfrak{m}} \times U_{\mathfrak{h}}$'den açık bir $W$ kümesi üzerine bir difeomorfizmadır. $U_{\mathfrak{m}}$'nin yarıçapını $\varepsilon$'dan küçük alıyoruz. $\exp Y \exp X \in W \cap H$ olsun. O zaman $\exp Y \in H$ olur ve Adım 2 gereğince $Y = 0$'dır. Demek ki
$$ H \cap W = \Phi(\{0\} \times U_{\mathfrak{h}}) = \exp U_{\mathfrak{h}} . $$ {#eq:gsub-slice}

*Adım 4: $H$'nin tamamı.* @eq:gsub-slice gereğince $\Phi^{-1}$, $H$ için $e$'de bir dilim haritasıdır. $h \in H$ için $L_h$ dönüşümü $G$'nin, $L_h(H) = H$ olan bir difeomorfizmasıdır, dolayısıyla dilim haritasını $h$'deki bir dilim haritasına taşır. @thm:sie-slice-chart gereğince $H$, $T_eH = \mathfrak{h}$ olan bir gömülü altmanifolddur. $H \times H \to G$ çarpımı ve $H \to G$ ters alma dönüşümü pürüzsüzdür ve değerleri $H$ içindedir. Demek ki @thm:sie-immersed-smooth gereğince $H$'nin içine dönüşümler olarak da pürüzsüzdürler ve $H$ bir Lie grubudur. $H \to G$ içerme dönüşümü bir Lie grubu homomorfizmasıdır. Bu yüzden @thm:lgp-homomorphism gereğince $\mathfrak{h}$'nin parantezi ve üstel dönüşümü $\mathfrak{g}$'ninkilerdir.
:::

$\mathfrak{h} = 0$ ve $\mathfrak{h} = \mathfrak{g}$ durumlarına izin vardır. Birincisinde $H \cap W = \{e\}$ olur ve $H$ ayrıktır. İkincisinde $H$ açıktır. @fig:gsub-chart, $Y$ koordinatıyla $gH$ yan kümelerinin parçalarına kesilmiş $W$ kümesini gösterir.

::: figure fig:gsub-chart {fig=g12-gsub-chart width=1.0}
$G = T^2$ ve $H = L_{2/3}$ için $e$'nin bir $W$ komşuluğu. (a) Simit üzerinde $W$. $H$ çemberi $e$'nin yakınına geri döner ve bir sonraki kolu $1/\sqrt{13} \approx 0.277$ uzaklığındadır. (b) $(Y, X)$ koordinatlarında $W$. Yalnızca $Y = 0$ doğrusu $H$ içindedir. Diğer her $Y = c$ doğrusu, $(\exp Y)H$ yan kümesinin bir parçasıdır.
:::

## Bir koşulla tanımlanan alt gruplar

Sürekli fonksiyonlar arasındaki denklemlerle tanımlanan bir alt grup kapalıdır. Demek ki bir Lie grubudur ve geriye yalnızca Lie cebirini bulmak kalır.

::: corollary cor:gsub-centralizer (Merkezleyenler, normalleyenler ve sabitleyenler) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
$G$ bir Lie grubu olsun.

1. $G$'nin bir $S$ alt kümesi için $Z_G(S) = \{ g : gs = sg \text{, şu elemanların her biri için: } s \in S \}$ [[centralizer|merkezleyeni]] kapalı bir alt gruptur. Lie cebiri $\{ X : \operatorname{Ad}(s)X = X \text{, şu elemanların her biri için: } s \in S \}$'dir.
2. Kapalı bir $H$ alt grubu için $N_G(H) = \{ g : gHg^{-1} = H \}$ [[normalizer|normalleyeni]] kapalı bir alt gruptur. $H$ bağlantılı ise bunun Lie cebiri $\{ X : [X, \mathfrak{h}] \subseteq \mathfrak{h} \}$'dir.
3. $G$, bir $M$ manifoldu üzerinde pürüzsüz olarak etki etsin ve $x \in M$ olsun. $G_x$ [[stabilizer|sabitleyeni]] kapalı bir alt gruptur. Lie cebiri $\{ X : V_X(x) = 0 \}$'dır; burada $V_X$, @eq:lgp-generator ile verilen vektör alanıdır.
:::

::: proof
1\. Küme, $\{ g : gsg^{-1} = s \}$ kapalı kümelerinin kesişimi olarak kapalıdır. $\exp(tX)$ elemanı ancak ve ancak $\exp(t\operatorname{Ad}(s)X) = s\exp(tX)s^{-1} = \exp(tX)$ ise $s$ ile değişmelidir. Bu her $t$ için geçerliyse $0$'daki türev $\operatorname{Ad}(s)X = X$ verir. Tersine, $\operatorname{Ad}(s)X = X$ ise aynı formül $\exp(tX)$'in $s$ ile değişmeli olduğunu gösterir.

2\. $N_G(H)$, her $h \in H$ için $ghg^{-1} \in H$ ve $g^{-1}hg \in H$ olan $g$ elemanlarının kümesidir. Her $h$ için bunlar kapalı koşullardır. Her $t$ için $\exp(tX) \in N_G(H)$ ise $\operatorname{Ad}(\exp tX)\mathfrak{h} = \mathfrak{h}$ olur ve $0$'daki türev $[X, \mathfrak{h}] \subseteq \mathfrak{h}$ verir. Tersine, $[X, \mathfrak{h}] \subseteq \mathfrak{h}$ olsun. O zaman $\operatorname{Ad}(\exp tX) = e^{t\operatorname{ad} X}$, her $t$ için $\mathfrak{h}$'yi $\mathfrak{h}$'nin içine gönderir. Demek ki $\exp(\pm tX)$ ile eşleme $\exp \mathfrak{h}$'yi $H$'nin içine götürür. $H$ bağlantılı ise $\exp \mathfrak{h}$ onu üretir (@lem:lgp-generated) ve $\exp(tX) \in N_G(H)$ olur.

3\. $G_x$, $\{x\}$ kapalı kümesinin $g \mapsto gx$ altındaki ters görüntüsüdür. Her $t$ için $\exp(tX)x = x$ ise $V_X(x) = 0$'dır. Tersine, $t \mapsto \exp(tX)x$, $V_X$'in $x$'ten geçen integral eğrisidir. $V_X(x) = 0$ ise sabit eğri de bir integral eğrisidir ve ikisi eşittir.
:::

::: example ex:gsub-normalizer (2. maddede bağlantılılık gereklidir)
$G = SL(2, \mathbb{R})$ olsun ve $H$, $n \in \mathbb{Z}$ olmak üzere $\begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$ matrislerinin grubu olsun. Bu grup kapalı ve ayrıktır, dolayısıyla $\mathfrak{h} = 0$'dır ve $[X, \mathfrak{h}] \subseteq \mathfrak{h}$ her $X$ için geçerlidir. $H$'yi normalleyen bir eleman, $H$'nin sabit bıraktığı $\mathbb{R}e_1$ doğrusunu korur, dolayısıyla üst üçgendir. Köşegeni $(a, 1/a)$ olduğunda $n$'yi $a^2n$'ye götürür, dolayısıyla $a = \pm 1$'dir. Normalleyenin boyutu $3$ değil, $1$'dir.
:::

::: check chk:gsub-closed
1. @lem:gsub-limit ispatı, $H$'nin kapalı olduğunu nerede kullanır?
2. $GL(3, \mathbb{R})$ içinde $\operatorname{diag}(1, 1, 2)$'nin merkezleyeninin Lie cebirini ve boyutunu bulun.
3. $H$, $G$'nin $\mathfrak{h} = 0$ olan kapalı bir alt grubu olsun. $G$'nin kompakt bir alt kümesinin $H$'nin yalnızca sonlu sayıda elemanını içerdiğini gösterin.
:::
