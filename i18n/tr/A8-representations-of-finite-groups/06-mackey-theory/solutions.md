---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/06-mackey-theory/solutions.md
source_hash: "3facabb6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mck-opening
1. $C_3$ normal olduğundan $C_3gC_3 = gC_3C_3 = gC_3$ olur. Demek ki çift yan kümeler iki yan küme, $C_3$ ve $(1\ 2)C_3$'tür.
2. Her iki çift yan kümenin de $12$ elemanı vardır. $g = 1$ için $H \cap Y = \{1, (1\ 2)\}$, dolayısıyla $|HY| = 6 \cdot 4/2 = 12$ olur. Öteki çift yan küme geri kalan $12$ elemandan oluşur.
3. $1$'in çift yan kümesi $HK$'dir. Ancak ve ancak bu küme $G$'nin tamamı ise tek bir çift yan küme vardır.
:::

::: answer chk:mck-formula
1. Burada $K \backslash G / 1$, $Ks$ sağ yan kümelerinin kümesidir ve $K_s = 1$'dir. Demek ki $\operatorname{Res}_K\chi_{\mathrm{reg}} = [G : K]\operatorname{Ind}_1^K 1$ olur; bu, $K$'nin düzenli karakterinin $[G : K]$ katıdır.
2. $H$ normal olduğundan $HsH = sH$ ve $H_s = H \cap sHs^{-1} = H$ olur. Her terim $\operatorname{Ind}_H^H{}^s\psi = {}^s\psi$'dir ve her $sH$ yan kümesi için bir terim vardır.
3. İki $S_3 \backslash S_4 / Y$ çift yan kümesi vardır (Kısım 6.1, Kendinizi sınayın, soru 2). Her terim $\langle 1, 1 \rangle = 1$'dir, dolayısıyla cevap $2$'dir. Gerçekten de $\operatorname{Ind}_Y 1 = 1 + \chi_2 + \chi_3$ ve $\operatorname{Ind}_{S_3}1 = 1 + \chi_3$ olur.
:::

::: answer chk:mck-criterion
1. Burada $H$ normaldir ve $H$'nin dışındaki elemanlar tek bir $sH$ yan kümesi oluşturur. $h \in H$ için ${}^{sh}\psi = {}^s({}^h\psi) = {}^s\psi$ olduğundan, @prop:mck-normal-criterion testinin bir $s$ için yapılması hepsini kapsar.
2. $D_6$'da ${}^s\lambda_k = \lambda_{-k}$'dir ve $\lambda_{-k} \ne \lambda_k$ ancak ve ancak $2k \not\equiv 0 \pmod 6$ ise geçerlidir. Demek ki $\operatorname{Ind}\lambda_k$, $k = 1, 2, 4, 5$ için indirgenemez, $k = 0, 3$ için indirgenebilirdir.
3. $s \notin H$ alın. $H_s$ üzerinde, 2. koşuldaki her iki kısıtlama da aşikâr karakterdir, dolayısıyla ayrık değildir.
:::

::: answer chk:mck-clifford
1. Değişmeli bir grubun her indirgenemez karakteri doğrusaldır, dolayısıyla $\theta(1) = 1$'dir.
2. $\lambda_1(r) = i$ ve $srs^{-1} = r^{-1}$ ile ${}^s\lambda_1(r) = \lambda_1(r^{-1}) = -i$ olur. Demek ki ${}^s\lambda_1 \ne \lambda_1$ ve $I_{D_4}(\lambda_1) = C_4$'tür.
3. @cor:mck-index-two gereğince $\chi$ ancak ve ancak $A_3$'ün dışında $0$ ise ayrılır. Bu, derecesi $2$ olan $2, 0, -1$ karakteri için geçerlidir; kısıtlaması, $A_3$'ün $1$'den farklı iki doğrusal karakterinin toplamıdır. $1$ ve $\operatorname{sgn}$ karakterleri indirgenemez kalır.
:::

::: answer chk:mck-little-group
1. $D_4 = C_4 \rtimes \langle s \rangle$ yazın. $\hat C_4$ üzerindeki yörüngeler $\{\lambda_0\}$, $\{\lambda_2\}$ ve $\{\lambda_1, \lambda_3\}$'tür. Sabit kalan iki karakterin küçük grubu $C_2$'dir ve bunlar $4$ doğrusal karakter verir. Çift, derecesi $2$ olan bir karakter verir.
2. Burada $H$ her $\lambda \in \hat A$'yı sabit bırakır. Her yörünge, küçük grubu $H$ olan bir $\lambda$ karakteridir, dolayısıyla indirgenemez karakterler, $\lambda \in \hat A$ ve $\rho \in \operatorname{Irr}(H)$ olmak üzere $\lambda\rho$ çarpımlarıdır.
3. $q$ indirgenemez karakteri vardır. $x \mapsto x + c$ ile eşleme $x \mapsto ax + b$'yi $x \mapsto ax + b + (1 - a)c$'ye, $x \mapsto dx$ ile eşleme ise $x \mapsto ax + db$'ye gönderir. Demek ki sınıflar; $\{1\}$, $1$'den farklı $q - 1$ öteleme ve her $a \ne 1$ için bu $a$'ya sahip $q$ dönüşümdür. Bu, $1 + 1 + (q - 2) = q$ sınıf eder.
:::

::: answer chk:mck-gl2
1. $|B| = q(q - 1)^2 = 36$, $|T| = (q - 1)^2 = 9$ ve $|U| = q = 4$'tür; $9 \cdot 4 = 36$ olur.
2. Sabit kalan doğrular, özdeğeri $a$ olan $\langle e_1 \rangle$ ile özdeğeri $b$ olan $\langle e_2 \rangle$'dir. $\det = ab$ olduğundan $W(\alpha, \beta) = \alpha(a)\beta(b) + \alpha(b)\beta(a)$ olur.
3. $q(q - 1)/2 = 6$ kuspidal karakter vardır; her birinin derecesi $q - 1 = 3$'tür.
:::

## Alıştırmalar

::: solution exr:mck-s3-double-cosets
$1$'in çift yan kümesi $2$ elemanlı $H$'dir ve $|H| \cdot |H|/|H \cap H| = 2$ olur. $g = (1\ 3)$ için $H \cap gHg^{-1} = \{1, (1\ 2)\} \cap \{1, (2\ 3)\} = 1$, dolayısıyla $|HgH| = 4$ olur. Bu, $H$'nin $\{(1\ 3), (2\ 3), (1\ 2\ 3), (1\ 3\ 2)\}$ tümleyenidir. Demek ki iki çift yan küme vardır ve bunların toplam $2 + 4 = 6$ elemanı vardır.
:::

::: solution exr:mck-a4-inertia
$(1\ 2\ 3)$ ile eşleme, $1$'den farklı üç karakteri devirli olarak permüte eder (Kısım 6.4). Demek ki $A_4/V_4 \cong C_3$, $\mu$'yü yerinden oynatır ve $I_{A_4}(\mu) = V_4$ olur. @prop:mck-normal-criterion gereğince $\operatorname{Ind}\mu$ indirgenemezdir ve derecesi $[A_4 : V_4] = 3$'tür.
:::

::: solution exr:mck-gl2-order
Birinci sütun sıfırdan farklı $8$ vektörden biridir, ikinci sütun ise birincinin doğrusu dışındaki $9 - 3 = 6$ vektörden biridir. Demek ki $|G| = 48$ olur. Ayrıca $|B| = q(q - 1)^2 = 12$'dir ve $q + 1 = 4 = 48/12$ doğru vardır. @thm:mck-gl2-degrees gereğince derecesi $1$ olan $2$, derecesi $3$ olan $2$, derecesi $4$ olan $1$ ve derecesi $2$ olan $3$ karakter vardır. Kontrol olarak $2 + 18 + 16 + 12 = 48$ olur.
:::

::: solution exr:mck-s4-s3
$gS_3 \mapsto g(4)$ dönüşümü $S_4/S_3$'ü $\{1, 2, 3, 4\}$ ile birebir eşler, dolayısıyla çift yan kümeler $S_3$'ün $\{4\}$ ve $\{1, 2, 3\}$ yörüngelerine birebir karşılık gelir. Bunlar $6$ elemanlı $S_3$ ile $6 \cdot 6/2 = 18$ elemanlı $S_3(3\ 4)S_3$'tür, çünkü $S_3 \cap (3\ 4)S_3(3\ 4) = \{1, (1\ 2)\}$ olur. Formül şunu verir:
$$ \operatorname{Res}_{S_3}\operatorname{Ind}_{S_3}^{S_4}1 = 1 + \operatorname{Ind}_{\{1, (1\ 2)\}}^{S_3}1 = 2 \cdot 1 + \chi, $$
$1$, $(1\ 2)$ ve $(1\ 2\ 3)$'teki değerleri $4, 2, 1$'dir. Bunlar, bu elemanların $\{1, 2, 3, 4\}$ üzerindeki sabit noktalarının sayılarıdır.
:::

::: solution exr:mck-size-fibers
Dönüşüm örtendir. $h'gk' = hgk$ olsun. O zaman $h^{-1}h' = g(kk'^{-1})g^{-1}$, dolayısıyla $x = h^{-1}h'$, $H \cap gKg^{-1}$ içindedir. Tersine, her $x \in H \cap gKg^{-1}$, $hxg \cdot g^{-1}x^{-1}gk = hgk$'ye giden $(hx, g^{-1}x^{-1}gk)$ ikilisini verir. Bu iki kural birbirinin tersidir. Demek ki her lifin $|H \cap gKg^{-1}|$ elemanı vardır ve $|H|\,|K| = |HgK| \cdot |H \cap gKg^{-1}|$ olur.
:::

::: solution exr:mck-normal-norm
Karşılıklılık ve Kısım 6.2'nin Kendinizi sınayın kutusundaki soru 2 gereğince
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \operatorname{Res}_H\operatorname{Ind}\psi, \psi \rangle_H = \sum_{sH \in G/H}\langle {}^s\psi, \psi \rangle_H. $$
$\psi$ indirgenemez ise her ${}^s\psi$ de indirgenemezdir ve terim ${}^s\psi = \psi$ ise $1$, değilse $0$'dır (@thm:chor-orthogonality). ${}^s\psi = \psi$ olan yan kümeler, $H$'nin $I_G(\psi)$ içindeki yan kümeleridir. Demek ki norm $[I_G(\psi) : H]$'dir; bu, ancak ve ancak $I_G(\psi) = H$ ise $1$'dir. $\psi$ indirgenebilir ise $sH = H$ için olan terim $\langle \psi, \psi \rangle \ge 2$'dir ve öteki terimler en az $0$'dır (@cor:chor-multiplicity). Demek ki $\operatorname{Ind}\psi$ indirgenebilirdir. @thm:chor-irreducibility ile birlikte bu, @prop:mck-normal-criterion önermesini ispatlar.
:::

::: solution exr:mck-rank-pairs
$\pi = \operatorname{Ind}_H^G 1$ için rank $\langle \pi, \pi \rangle$'dir (@prop:indr-rank). $K = H$ ve $\psi = \varphi = 1$ ile @cor:mck-intertwining gereğince her terim $\langle 1, 1 \rangle = 1$'dir, dolayısıyla rank $|H \backslash G / H|$'dir. $S_n$'nin çiftler üzerindeki etkisi için $H = S_2 \times S_{n-2}$, $\{1, 2\}$ çiftini sabit bıraksın. Çift yan kümeler $H$'nin çiftler üzerindeki yörüngelerine birebir karşılık gelir. Bir çiftin $\{1, 2\}$ ile $2$, $1$ ya da $0$ ortak noktası vardır ve $H$, bu türlerin her birindeki çiftler üzerinde geçişlidir. $n \ge 4$ için üç tür de ortaya çıkar, dolayısıyla rank $3$'tür.
:::

::: solution exr:mck-affine-seven
Grubun mertebesi $42$'dir. Kısım 6.5'in Kendinizi sınayın kutusundaki soru 3 gereğince sınıflar; $\{1\}$, $1$'den farklı $6$ öteleme ve her $a \in \{3, 2, 6, 4, 5\}$ için $7$ tane $x \mapsto ax + b$ dönüşümüdür. Büyüklükler $1, 6, 7, 7, 7, 7, 7$'dir. $3$ elemanı $(\mathbb{Z}/7)^{\times}$'ı üretir; $k = 1, \dots, 5$ için $3^k = 3, 2, 6, 4, 5$'tir. $\omega = e^{2\pi i/6}$ olsun. @prop:mck-affine-group gereğince tablo, $j = 0, \dots, 5$ için şudur:

| | $1$ | $x + b$ | $3x + b$ | $2x + b$ | $6x + b$ | $4x + b$ | $5x + b$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\chi_j$ | $1$ | $1$ | $\omega^j$ | $\omega^{2j}$ | $\omega^{3j}$ | $\omega^{4j}$ | $\omega^{5j}$ |
| $\psi_6$ | $6$ | $-1$ | $0$ | $0$ | $0$ | $0$ | $0$ |

$j \ne j'$ için $42\langle \chi_j, \chi_{j'} \rangle = 1 + 6 + 7\sum_{k=1}^{5}\omega^{(j - j')k} = 7 - 7 = 0$ olur. Ayrıca $42\langle \chi_j, \psi_6 \rangle = 6 - 6 = 0$, $42\langle \psi_6, \psi_6 \rangle = 36 + 6 = 42$ ve $42\langle \chi_j, \chi_j \rangle = 7 + 35 = 42$'dir.
:::

::: solution exr:mck-steinberg-norm
$|\mathrm{St}|^2$ ile sınıf büyüklüklerinin çarpımını, Kısım 6.6'daki tablonun dört ailesi üzerinden toplayın:
$$ |G|\,\langle \mathrm{St}, \mathrm{St} \rangle = (q - 1)q^2 + \frac{(q - 1)(q - 2)}{2}q(q + 1) + \frac{q(q - 1)}{2}q(q - 1). $$
Bu, $\frac{q(q - 1)}{2}\bigl(2q + (q^2 - q - 2) + (q^2 - q)\bigr) = q(q - 1)(q^2 - 1) = |G|$'dir. Tek bloklu aile $0$ ekler.
:::

::: solution exr:mck-index-two-induction
$s \notin N$ olsun. ${}^s\psi = \psi$ olduğundan @exr:mck-normal-norm gereğince $\operatorname{Ind}\psi$'nin normu $[I_G(\psi) : N] = 2$'dir. Demek ki farklı indirgenemez $\chi_1, \chi_2$ ile $\operatorname{Ind}\psi = \chi_1 + \chi_2$ olur. @prop:indr-push-pull gereğince $\varepsilon \cdot \operatorname{Ind}\psi = \operatorname{Ind}(\psi \cdot \operatorname{Res}\varepsilon) = \operatorname{Ind}\psi$ olur, dolayısıyla $\varepsilon$ ile çarpma $\{\chi_1, \chi_2\}$'yi permüte eder. Şimdi @thm:mck-formula gereğince $\operatorname{Res}_N\operatorname{Ind}\psi = 2\psi$ ve $\langle \operatorname{Res}\chi_i, \psi \rangle = \langle \chi_i, \operatorname{Ind}\psi \rangle = 1$'dir. Demek ki $\operatorname{Res}\chi_1 = \operatorname{Res}\chi_2 = \psi$ olur. $\operatorname{Res}\chi_1$ indirgenemez olduğundan @cor:mck-index-two gereğince $\chi_1\varepsilon \ne \chi_1$'dir. Demek ki $\chi_1\varepsilon = \chi_2$ olur.
:::

::: solution exr:mck-compute
`examples/A8/mackey/mackey_test.go` içindeki `TestGL2` testi `Principal` fonksiyonunu $p = 3, 5, 7$ için çağırır ve `Degrees`'ten gelen dereceleri sıralar. $8$, $24$ ve $48$ karakter bulur. $q = 3$ için dereceler $1, 1, 2, 2, 2, 3, 3, 4$'tür. $q = 5$ için dört kez $1$, on kez $4$, dört kez $5$ ve altı kez $6$'dır ve $4 + 160 + 100 + 216 = 480$ olur. $q = 7$ için altı kez $1$, yirmi bir kez $6$, altı kez $7$ ve on beş kez $8$'dir ve $6 + 756 + 294 + 960 = 2016$ olur. Kuspidal karakter sayıları $3$, $10$ ve $21$'dir; bu, $q(q - 1)/2$'dir. `Principal`, saklanan karakterlerin ortonormal olduğunu ve kuspidal derecenin karesi ile sayılarının çarpımının kalan olduğunu kendi içinde kontrol eder.
:::

::: solution exr:mck-lean-double-coset
```lean
import Mathlib.GroupTheory.DoubleCoset

example {G : Type*} [Group G] (H K : Subgroup G) (a : G) :
    a ∈ DoubleCoset.doubleCoset a (H : Set G) K := by
  exact DoubleCoset.mem_doubleCoset_self H K a
```
Lemma, $1 \in H$ ve $1 \in K$ ile $a = 1 \cdot a \cdot 1$ yazar. `DoubleCoset.doubleCoset_eq_of_mem` lemması $b \in HaK$ için $HbK = HaK$ olduğunu söyler, dolayısıyla iki çift yan küme ya eşittir ya da ayrıktır.
:::

::: solution exr:mck-intertwining-direct
@def:indr-induced-character tanımı gereğince
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\varphi \rangle = \frac{1}{|G|\,|H|\,|K|}\sum_{g, x, y \in G}\psi^{\circ}(x^{-1}gx)\overline{\varphi^{\circ}(y^{-1}gy)}. $$
$g = xhx^{-1}$ ve $z = y^{-1}x$ koyun. Her $z$ için $|G|$ tane $(x, y)$ ikilisi vardır, dolayısıyla toplam $\frac{1}{|H|\,|K|}\sum_{z \in G}f(z)$'dir; burada $f(z) = \sum_{h \in H}\psi(h)\overline{\varphi^{\circ}(zhz^{-1})}$'dir. $\psi$ ve $\varphi$ sınıf fonksiyonları olduğundan $k \in K$ ve $h' \in H$ için $f(kzh') = f(z)$ olur. Demek ki $f$, @prop:mck-double-coset-size gereğince $|K|\,|H|/|K_s|$ elemanı olan her $KsH$ üzerinde sabittir. Ayrıca $shs^{-1} \in K$ ancak ve ancak $shs^{-1} \in K_s$ ise geçerlidir, dolayısıyla $f(s) = |K_s|\,\langle {}^s\psi, \varphi \rangle_{K_s}$ olur. Toplamak @cor:mck-intertwining sonucunu verir.

Formül için $\varphi \in \operatorname{Irr}(K)$ olsun. Karşılıklılık gereğince $\operatorname{Res}_K\operatorname{Ind}\psi$'nin $\varphi$ ile iç çarpımı sol taraf, $\sum_s\operatorname{Ind}_{K_s}^K\operatorname{Res}{}^s\psi$'nin $\varphi$ ile iç çarpımı ise sağ taraftır. $K$ üzerinde, $\operatorname{Irr}(K)$'nin bütün elemanlarıyla iç çarpımları aynı olan iki sınıf fonksiyonu eşittir (@thm:chor-basis).
:::

::: solution exr:mck-clifford-module
$n \in N$ ve $w \in W$ için, $g^{-1}ng \in N$ olduğundan $n(gw) = g(g^{-1}ng)w \in gW$ olur. Demek ki $gW$, $N$ altında kararlıdır. $w \mapsto gw$ dönüşümü ${}^gW$'den $gW$'ye doğrusal ve birebir örtendir ve ${}^g\sigma(n)w = (g^{-1}ng)w$ etkisini $n$'nin $gW$ üzerindeki etkisine taşır. Demek ki $gW \cong {}^gW$'dir ve $gW$ indirgenemezdir. $\sum_g gW$ toplamı sıfırdan farklıdır ve $G$ altında kararlıdır, dolayısıyla $V$'dir. $N$ için Maschke teoremi (@thm:msk-maschke) gereğince indirgenemez $N$-alt uzaylarının bir toplamı, bunlardan bazılarının direkt toplamıdır, dolayısıyla bir $R$ kümesi için $\operatorname{Res}_N V = \bigoplus_{g \in R}gW$ olur.

$\theta \in \operatorname{Irr}(N)$ için $V_\theta$, karakteri $\theta$ olan $N$-alt uzaylarının toplamı olsun. Birinci adım gereğince $g$, $V_\theta$'yı $V_{{}^g\theta}$ üzerine götürür. $\theta_W$, $W$'nin karakteri olmak üzere her $gW$ toplam teriminin karakteri ${}^g\theta_W$'dir. Demek ki sıfırdan farklı parçalar $V_{{}^g\theta_W}$'lerdir ve $G$ onları geçişli olarak permüte eder. $V_{\theta_W}$'nin sabitleyeni $I_G(\theta_W)$'dir. Bu, modüller için @thm:mck-clifford teoremidir.
:::

::: solution exr:mck-little-group-count
Madde 1 metindeki gibi ispatlanır. $A$'nın her elemanı $\hat A$'daki her karakteri sabit bırakır, dolayısıyla $G_i$, $\lambda_i$'nin $G$'deki sabitleyenidir. @thm:mck-formula teoremini $\operatorname{Res}_A\operatorname{Ind}_{G_i}^G$'ye uygulayın. $A$ normal ve $A \subseteq G_i$ olduğundan $AsG_i = sG_i$ ve $A_s = A$ olur. Demek ki $\operatorname{Res}_A\theta_{i, \rho} = \rho(1)\sum_{sG_i}{}^s\lambda_i$ olur; bu, $\lambda_i$'nin yörüngesi üzerinden toplamın $\rho(1)$ katıdır. $\theta_{i, \rho}$'nun her indirgenemez bileşeninin $A$'ya kısıtlaması bu yörüngenin içindedir. Demek ki $i \ne j$ için $\theta_{i, \rho}$ ile $\theta_{j, \rho'}$'nün ortak indirgenemez bileşeni yoktur ve $\langle \theta_{i, \rho}, \theta_{j, \rho'} \rangle = 0$ olur.

Şimdi $i = j$ olsun ve $\eta = \tilde\lambda_i\tilde\rho$, $\eta' = \tilde\lambda_i\tilde\rho'$ yazın. Karşılıklılık gereğince $\langle \theta_{i, \rho}, \theta_{i, \rho'} \rangle = \langle \operatorname{Res}_{G_i}\operatorname{Ind}\eta, \eta' \rangle$ olur. $H = K = G_i$ ile @thm:mck-formula gereğince $s = 1$'e ait terim $\eta$'dır. $s \notin G_i$ için $A \subseteq K_s$'dir ve aynı argüman, terimin $A$'ya kısıtlamasının, $xs \notin G_i$ olmak üzere ${}^{xs}\lambda_i$ karakterlerinin bir toplamı olduğunu gösterir; dolayısıyla bunların hiçbiri $\lambda_i$ değildir. Ama $\operatorname{Res}_A\eta' = \rho'(1)\lambda_i$'dir. Demek ki bu terimler $\eta'$'ye ortogonaldir ve
$$ \langle \theta_{i, \rho}, \theta_{i, \rho'} \rangle = \langle \eta, \eta' \rangle_{G_i} = \langle \tilde\rho, \tilde\rho' \rangle_{G_i} = \langle \rho, \rho' \rangle_{H_i}, $$
çünkü $|\tilde\lambda_i| = 1$'dir ve $\tilde\rho\overline{\tilde\rho'}$, $A$'nın yan kümeleri üzerinde sabittir. Demek ki $\theta_{i, \rho}$'lar ortonormaldir: indirgenemezdirler, birbirinden farklıdırlar ve dereceleri $[G : G_i]\rho(1) = [H : H_i]\rho(1)$'dir. İspattan sonraki sayım $\sum\theta_{i, \rho}(1)^2 = |G|$ verir. @cor:chor-sum-squares gereğince $G$'nin hiçbir indirgenemez karakteri eksik değildir.
:::

::: solution exr:mck-borel
$u(b) = \begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$ ve $t = \operatorname{diag}(a, d)$ yazın. O zaman $tu(b)t^{-1} = u(ab/d)$ olur. @prop:mck-affine-group önermesinin ispatındaki gibi $\tau_c(u(b)) = \tau(cb)$ ile ${}^t\tau_c = \tau_{cd/a}$'dır. Demek ki $T$'nin $\hat U$ üzerinde iki yörüngesi vardır. $\{\tau_0\}$ yörüngesinin küçük grubu $T$'dir ve bu yörünge $B$'nin, hepsi $U$ üzerinde $1$ olan $(q - 1)^2$ doğrusal karakterini verir. $c \ne 0$ olan $q - 1$ tane $\tau_c$ karakterinin yörüngesinin küçük grubu, mertebesi $q - 1$ olan $Z = \{aI\}$'dır ve bu yörünge derecesi $[T : Z] = q - 1$ olan $q - 1$ karakter verir. Kontrol olarak $(q - 1)^2 + (q - 1)(q - 1)^2 = |B|$ olur.

$\chi$ kuspidal olsun. $\operatorname{Res}_B\chi$'nin doğrusal bir bileşeni $U$ üzerinde $1$'dir, dolayısıyla $U$'nun sabit bıraktığı bir vektör verir. Bu yanlıştır, dolayısıyla her indirgenemez bileşenin derecesi $q - 1$'dir. $\chi(1) = q - 1$ olduğundan $\operatorname{Res}_B\chi$ tek bir indirgenemez karakterdir.
:::

::: solution exr:mck-cuspidal-values
Kısım 6.6'nın sınıf tablosunu kullanın. Her eliptik sınıf, bir $\zeta \in E^{\times} \setminus F^{\times}$ elemanının eşleniklerinin kümesidir ve $E^{\times}$ ile kesişimi $\{\zeta, \zeta^q\}$'dur. Demek ki $\{\zeta, \zeta^q\}$'nun bir fonksiyonunun eliptik sınıflar üzerinden toplamı, $E^{\times} \setminus F^{\times}$ üzerinden toplamın yarısıdır. $a \in F$ için $a^q = a$'dır, dolayısıyla $F^{\times}$ üzerinde $\varphi^q = \varphi$ olur.

Norm. $\mu = \varphi\,\overline{\varphi^q}$ koyun; bu, $E^{\times}$'ın $1$'den farklı bir doğrusal karakteridir ve $F^{\times}$ üzerinde $\mu = 1$'dir. O zaman $|\varphi(\zeta) + \varphi(\zeta^q)|^2 = 2 + 2\operatorname{Re}\mu(\zeta)$ ve $\sum_{E^{\times} \setminus F^{\times}}\mu = 0 - (q - 1)$ olur. Demek ki eliptik toplam $\frac{1}{2}\bigl(2(q^2 - q) - 2(q - 1)\bigr) = (q - 1)^2$'dir ve
$$ |G|\,\langle \chi_{\varphi}, \chi_{\varphi} \rangle = (q - 1)(q - 1)^2 + (q - 1)(q^2 - 1) + q(q - 1)(q - 1)^2 = q(q - 1)^2(q + 1). $$

1-3 listesi. @thm:mck-principal-series teoreminin 4\. maddesi gereğince $W(\alpha, \beta)$; $aI$'da $(q + 1)\alpha\beta(a)$, $J(a)$'da $\alpha\beta(a)$, eliptik sınıflarda $0$'dır; $\chi_{\varphi}$ ise parçalanmış sınıflarda $0$'dır. $s = \sum_{a \in F^{\times}}\varphi(a)\overline{\alpha\beta(a)}$ ile, iç çarpımın $|G|$ katı $(q - 1)(q + 1)s - (q^2 - 1)s = 0$ olur. $\alpha(\det)$ için $s' = \sum_a\varphi(a)\overline{\alpha(a^2)}$ koyun. Skaler ve tek bloklu sınıflar $(q - 1)s' - (q^2 - 1)s'$ verir. $N(\zeta) = \zeta^{q+1}$ normu $\det\zeta = N(\zeta)$ eşitliğini sağlar ve $\varphi \ne \alpha \circ N$'dir, çünkü $\alpha \circ N$, $\zeta \mapsto \zeta^q$ altında sabit kalır. Demek ki $\sum_{E^{\times}}\varphi\,\overline{\alpha \circ N} = 0$ olur ve eliptik sınıflar $-q(q - 1)(0 - s') = q(q - 1)s'$ verir. Toplam $0$'dır. $\alpha(\det)\mathrm{St} = W(\alpha, \alpha) - \alpha(\det)$ olduğundan $\chi_{\varphi}$ buna da ortogonaldir.

İki karakter. $\varphi' \notin \{\varphi, \varphi^q\}$ ve $s = \sum_{F^{\times}}\varphi\overline{\varphi'}$ olsun. O zaman $E$ üzerinde $x^{q^2} = x$ olduğundan $\varphi'^q \notin \{\varphi, \varphi^q\}$ de olur. Demek ki $\varphi\overline{\varphi'}$, $\varphi\overline{\varphi'^q}$, $\varphi^q\overline{\varphi'}$, $\varphi^q\overline{\varphi'^q}$ çarpımlarının dördünün de $E^{\times}$ üzerinden toplamı $0$, $F^{\times}$ üzerinden toplamı $s$'dir. Toplam $(q - 1)^2s + (q^2 - 1)s + q(q - 1)\frac{1}{2}(-4s) = (q - 1)s\bigl((q - 1) + (q + 1) - 2q\bigr) = 0$ olur.

Kaynak, $\chi_{\varphi}$'nin karakterlerin tam sayı katsayılı bir bileşimi olduğunu gösterir. Normu $1$ ve $\chi_{\varphi}(1) = q - 1 > 0$ olduğundan @prop:chor-virtual-irreducible gereğince indirgenemezdir; listede olmadığından da kuspidaldir.
:::

::: solution exr:mck-tensor
$K \le G$ için @prop:indr-push-pull gereğince $\operatorname{Ind}_K\varphi \cdot \operatorname{Ind}_H\psi = \operatorname{Ind}_K(\varphi \cdot \operatorname{Res}_K\operatorname{Ind}_H\psi)$ olur. $\operatorname{Res}_K\operatorname{Ind}_H\psi$'yi @thm:mck-formula ile açın. $K_s \le K$ için @prop:indr-push-pull gereğince $\varphi \cdot \operatorname{Ind}_{K_s}^K\operatorname{Res}{}^s\psi = \operatorname{Ind}_{K_s}^K(\operatorname{Res}_{K_s}\varphi \cdot \operatorname{Res}{}^s\psi)$ olur. O zaman @prop:indr-transitivity teoremi verir.

$\psi = \varphi = 1$ için sol taraf $\pi_{G/H}\pi_{G/K}$'dir; bu, $G$'nin $G/H \times G/K$ üzerindeki permütasyon karakteridir, çünkü $g$ bir ikiliyi ancak ve ancak iki bileşenini de sabit bırakıyorsa sabit bırakır. $G$'nin ikililer üzerindeki her yörüngesi bir $(sH, K)$ ikilisi içerir ve $(sH, K)$ ve $(s'H, K)$ ikilileri ancak ve ancak $KsH = Ks'H$ ise aynı yörüngededir. $(sH, K)$'nin sabitleyeni $K \cap sHs^{-1} = K_s$'dir. Demek ki teorem, etkiyi yörüngelerine ayırır; her yörünge $G/K_s$'ye izomorftur ve permütasyon karakteri $\operatorname{Ind}_{K_s}^G 1$'dir.
:::
