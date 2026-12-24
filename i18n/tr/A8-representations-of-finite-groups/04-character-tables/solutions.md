---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/04-character-tables/solutions.md
source_hash: "26c0b0b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ctab-opening
1. $\frac{1}{24}(1 \cdot 2 \cdot 3 + 6 \cdot 0 \cdot 1 + 3 \cdot 2 \cdot (-1) + 8 \cdot (-1) \cdot 0 + 6 \cdot 0 \cdot (-1)) = \frac{1}{24}(6 - 6) = 0$.
2. $\chi_2$, $\operatorname{sgn}$'nin $-1$ olduğu iki sınıfta $0$'dır ve $\operatorname{sgn}$ öteki sınıflarda $1$'dir. Demek ki çarpım her sınıfta $\chi_2$'ye eşittir.
3. $1$, $\operatorname{sgn}$ ve $\chi_2$ satırları, $1, 1, 2$ değerleriyle. $\chi_3$ ve $\chi_3'$ satırları orada $-1$ değerini alır.
:::

::: answer chk:ctab-columns
1. $1 + 1 + 0 + 1 + 1 = 4$. Merkezleyen, $4$ elemanı olan $\langle (1\ 2\ 3\ 4) \rangle$ grubunu içerir, dolayısıyla merkezleyen bu devirli gruptur.
2. Birinci sütun $|G| = \sum_\chi \chi(1)^2$ verir ve her biri en az $1$ olan $r$ terim vardır. Bütün dereceler ancak ve ancak $|G| = r$ ise, yani her sınıfın tek bir elemanı varsa, yani $G$ değişmeli ise $1$'dir.
3. Aralarında aşikâr karakterin $1$ derecesi bulunan ve kareleri toplamı $8$ olan beş derece aranır. Grup değişmeli değildir, çünkü değişmeli olsaydı $8$ sınıfı olurdu. Demek ki derecelerin en az biri $1$'den farklıdır ve tek seçenek $1, 1, 1, 1, 2$'dir.
:::

::: answer chk:ctab-kernels
1. $\operatorname{sgn} \cdot \chi_2 = \chi_2$'dir, dolayısıyla çekirdek $V_4$'tür.
2. Çekirdeği $V_4$'ü içeren satırlar: $1$, $\operatorname{sgn}$ ve $\chi_2$. Bunlar $S_3$'ün tablosunu verir.
3. $\rho$ sadık ve indirgenemez olsun. @cor:rgal-center-scalar gereğince her $g \in Z(G)$ bir $c(g)$ skaleri olarak etki eder ve $g \mapsto c(g)$ bir $Z(G) \to \mathbb{C}^\times$ homomorfizmasıdır. $\rho$ sadık olduğundan bu homomorfizma birebirdir. $\mathbb{C}^\times$'ın sonlu bir alt grubu devirlidir, dolayısıyla $Z(G)$ devirlidir.
:::

::: answer chk:ctab-small
1. $n = 8$ için $8/2 + 3 = 7$ sınıf, dört doğrusal karakter ve derecesi $2$ olan $\psi_1, \psi_2, \psi_3$ vardır. Gerçekten de $4 + 3 \cdot 4 = 16$.
2. $u$'nun mertebesi $2$, $v$'nin mertebesi $3$ olmak üzere $g = (u, v)$ ile, @prop:ctab-direct-product önermesinin $\lambda \times \mu$ karakterleri $g$'yi bir altıncı birim köküne gönderir ve altı seçim altı tane altıncı birim kökünü verir. Demek ki bunlar, bir sırayla, $\zeta = e^{2\pi i/6}$ için $\chi_j$ karakterleridir.
3. $3$-devirler. $(1\ 2\ 3)$'ün sütunu $1, \omega, \omega^2, 0$'dır ve gerçek değildir. Öteki sütunlar gerçektir; birim eleman ve iki transpozisyonun çarpımları kendi tersleridir.
:::

::: answer chk:ctab-a5
1. $\frac{1}{60}(9 + 15 + 0 + 12\varphi(1 - \varphi) + 12(1 - \varphi)\varphi)$. $\varphi(1 - \varphi) = \varphi - \varphi^2 = -1$ olduğundan bu $\frac{1}{60}(24 - 24) = 0$'dır.
2. $1 + \varphi^2 + (1 - \varphi)^2 + 1 + 0 = 1 + 3 + 1 = 5$. Merkezleyen $\langle (1\ 2\ 3\ 4\ 5) \rangle$'tir.
3. $A_4$, $5$'in sabitleyenidir. $1$, $(1\ 2\ 3)$, $(1\ 2)(3\ 4)$, $(1\ 3\ 2)$ sınıfları, $A_5$'in $3, 0, -1, 0$ değerli sınıflarındadır. Bu $\psi$'dir.
:::

::: answer chk:ctab-class-algebra
1. $\chi(t)^2\overline{\chi(1)}/\chi(1)$'in üç satır üzerinden toplamı $1 + 1 + 0 = 2$'dir, dolayısıyla $a_{tt1} = \frac{9}{6} \cdot 2 = 3$'tür. Gerçekten de transpozisyonlarla $xy = 1$, $y = x$ demektir ve üç seçenek vardır.
2. İki transpozisyonun çarpımı bir çift permütasyondur, $(1\ 2\ 3\ 4)$ ise tek permütasyondur. Formül de $0$ verir.
3. $A_4$'ün $4$ sınıfı vardır, dolayısıyla $4 \cdot 12 = 48$ ikili vardır.
:::

::: answer chk:ctab-dixon
1. Kısım 4.7'deki listenin 2. maddesi: $(M_iw^\chi)_j = w^\chi_iw^\chi_j$. Demek ki $M_iw^\chi = w^\chi_iw^\chi$ olur.
2. Elemanların mertebeleri $1, 2, 3, 5$'tir, dolayısıyla $e = 30$'dur. O zaman $31 \equiv 1 \pmod{30}$'dur, $31$ asaldır ve $31^2 = 961 > 240$'tır.
3. $s = 1 + \frac{4}{6} + \frac{1}{3} + 0 + \frac{4}{6} = \frac{8}{3}$'tür, dolayısıyla $\chi(1)^2 = 24 \cdot \frac{3}{8} = 9$ ve $\chi(1) = 3$ olur. Satır $3, 1, -1, 0, -1$, yani $\chi_3$'tür.
:::

::: answer chk:ctab-limits
1. İki tane, derecesi $1$ olan satırlar. Demek ki $|G : G'| = 2$ ve $|G'| = 24$'tür. Aslında $G' = \mathrm{SL}_2(\mathbb{F}_3)$'tür.
2. $1 \subset V_4 \subset A_4$; çarpanlarının mertebeleri $4$ ve $3$'tür.
3. Hayır. $D_4$'ün mertebesi $4$ olan $2$, $Q_8$'in ise $6$ elemanı vardır, ama tabloları eşittir.
:::

## Alıştırmalar

::: solution exr:ctab-klein
$C_2 \times C_2 = \{1, a, b, ab\}$ olsun. $C_2$'nin karakterleri $1$ ve $\varepsilon(\text{üreteç}) = -1$ olan $\varepsilon$'dur, dolayısıyla çarpımlar aşağıdaki tabloyu verir.

| | $1$ | $a$ | $b$ | $ab$ |
|---|---|---|---|---|
| $1 \times 1$ | $1$ | $1$ | $1$ | $1$ |
| $\varepsilon \times 1$ | $1$ | $-1$ | $1$ | $-1$ |
| $1 \times \varepsilon$ | $1$ | $1$ | $-1$ | $-1$ |
| $\varepsilon \times \varepsilon$ | $1$ | $-1$ | $-1$ | $1$ |

Her sınıfın tek bir elemanı vardır. Farklı iki satır iki yerde aynı, iki yerde farklıdır, dolayısıyla iç çarpımları $\frac{1}{4}(1 + 1 - 1 - 1) = 0$'dır ve her satırın normu $1$'dir. Aynısı sütunlar için de geçerlidir ve her sütunun kareler toplamı $4 = |C_G(g)|$'dir. Çekirdekler $G$, $\{1, b\}$, $\{1, a\}$ ve $\{1, ab\}$'dir. Kesişimleri bunlara $1$'i ekler. Demek ki normal alt gruplar $1$, mertebesi $2$ olan üç alt grup ve $G$'dir. Değişmeli bir gruptan beklendiği gibi bunlar bütün alt gruplardır.
:::

::: solution exr:ctab-centralizers
$D_5$ için, $\varphi^2 = \varphi + 1$ ve $(\varphi - 1)^2 = 2 - \varphi$ ile: $1$'in sütunu $1 + 1 + 4 + 4 = 10$ verir. $r$'nin sütunu $1 + 1 + (2 - \varphi) + (\varphi + 1) = 5$ verir, $r^2$'nin sütunu da öyle. $s$'nin sütunu $1 + 1 = 2$ verir. Sınıf büyüklükleri $10/10, 10/5, 10/5, 10/2 = 1, 2, 2, 5$'tir.

$A_4$ için: $1$'in sütunu $1 + 1 + 1 + 9 = 12$ verir. $(1\ 2\ 3)$ ve $(1\ 3\ 2)$'nin sütunları $1 + |\omega|^2 + |\omega^2|^2 + 0 = 3$ verir. $(1\ 2)(3\ 4)$'ün sütunu $1 + 1 + 1 + 1 = 4$ verir. @fig:ctab-a4 içindeki $1, (1\ 2\ 3), (1\ 2)(3\ 4), (1\ 3\ 2)$ sütun sırasıyla sınıf büyüklükleri $1, 4, 3, 4$'tür.
:::

::: solution exr:ctab-s3-last-row
Derece, $\psi(1)^2 = 6 - 1 - 1$ olan $\psi(1)$'dir, dolayısıyla $\psi(1) = 2$'dir. Bir $t$ transpozisyonunda $\psi(t) = -\frac{1}{2}(1 \cdot 1 + 1 \cdot (-1)) = 0$'dır. Bir $c$ $3$-devrinde $\psi(c) = -\frac{1}{2}(1 + 1) = -1$'dir. Demek ki son satır $2, 0, -1$'dir.
:::

::: solution exr:ctab-a4-kernels
$1$ satırının çekirdeği $A_4$'tür. $\omega \ne 1$ olduğundan $\chi_2$ ve $\chi_3$ satırları yalnızca $1$'de ve $(1\ 2)(3\ 4)$'te $1$ değerini alır. Demek ki ikisinin de çekirdeği $V_4$'tür. $\psi = 3, 0, -1, 0$ satırı yalnızca $1$'de $3$ değerini alır, bu yüzden sadıktır. Kesişimler $A_4$, $V_4$ ve $1$'i verir ve bunlar bütün normal alt gruplardır. Doğrusal karakterler $1, \chi_2, \chi_3$'tür, dolayısıyla $A_4' = V_4$ ve indeksi $3$'tür. $\psi$ satırında yalnızca $g = 1$'de $|\psi(g)| = 3$'tür, dolayısıyla @prop:ctab-centre gereğince $Z(A_4) = 1$'dir.
:::

::: solution exr:ctab-column-proof
1. $\langle \delta_C, \chi \rangle = \frac{1}{|G|}\sum_{x \in C}\overline{\chi(x)} = |C|\,\overline{\chi(h)}/|G|$.
2. İndirgenemez karakterler sınıf fonksiyonlarının bir ortonormal tabanıdır, dolayısıyla $\delta_C = \sum_\chi \langle \delta_C, \chi \rangle\chi$ olur. Bu, $g$'de şunu verir:
$$ \delta_C(g) = \frac{|C|}{|G|}\sum_\chi \overline{\chi(h)}\chi(g) . $$
Demek ki $\sum_\chi \chi(g)\overline{\chi(h)}$, $g \in C$ ise $|G|/|C| = |C_G(h)|$, değilse $0$'dır. $g \in C$ ise $|C_G(h)| = |C_G(g)|$'dir.
:::

::: solution exr:ctab-kernel-proof
1. @prop:chor-basic önermesinin 4. maddesi gereğince $|\chi(g)| = \chi(1)$ ancak ve ancak $\rho(g)$ bir skaler ise geçerlidir. $\rho(g)$'si skaler olan $g$'lerin kümesi çarpma ve ters alma altında kapalıdır; $\rho(hgh^{-1}) = \rho(h)cI\rho(h)^{-1} = cI$ olduğundan eşleme altında da kapalıdır. Skalerin $1$ olduğu $\ker\chi = \ker\rho$'yu içerir.
2. $g \in Z(\chi)$ için $\rho(g) = c(g)I$ yazalım. O zaman $c: Z(\chi) \to \mathbb{C}^\times$, çekirdeği $\ker\chi$ olan bir homomorfizmadır. Demek ki $Z(\chi)/\ker\chi$, $\mathbb{C}^\times$'ın sonlu bir alt grubuna izomorftur ve böyle bir alt grup devirlidir.
3. $D_4$ için $\psi = 2, -2, 0, 0, 0$'dır, dolayısıyla $Z(\psi) = \{1, r^2\}$ ve $\ker\psi = 1$ olur. $A_4$ için $\psi = 3, 0, -1, 0$'dır, dolayısıyla $Z(\psi) = \ker\psi = 1$ olur.
:::

::: solution exr:ctab-direct-product-proof
@prop:ctab-direct-product önermesinin ispatındaki gibi, $\chi \times \psi$, $V \otimes W$'nin karakteridir ve iç çarpım $\langle \chi, \chi' \rangle\langle \psi, \psi' \rangle$ olarak ayrılır. Demek ki $\chi \times \psi$'ler ortonormaldir, bu yüzden indirgenemez ve ikişer ikişer farklıdır. Dereceleri şunu sağlar:
$$ \sum_{\chi, \psi}(\chi(1)\psi(1))^2 = \Big(\sum_\chi \chi(1)^2\Big)\Big(\sum_\psi \psi(1)^2\Big) = |G||H| . $$
@cor:chor-sum-squares gereğince $G \times H$'nin bütün indirgenemez karakterlerinin derecelerinin karelerinin toplamı $|G||H|$'dir. Başka bir indirgenemez karakter pozitif bir kare eklerdi, bu yüzden başka karakter yoktur.

$C_2 \times S_3$ için dereceler iki kez $1, 1, 2$, yani $1, 1, 1, 1, 2, 2$'dir. $S_3 \times S_3$ için $1, 1, 2$ ile $1, 1, 2$'nin çarpımlarıdır: $1, 1, 1, 1, 2, 2, 2, 2, 4$ ve $4 + 16 + 16 = 36$.
:::

::: solution exr:ctab-d5
1. $1, 2, 2, 5$ büyüklükleriyle $\langle \psi_1, \psi_1 \rangle = \frac{1}{10}(4 + 2(2 - \varphi) + 2(\varphi + 1)) = \frac{1}{10} \cdot 10 = 1$ olur, $\psi_2$ için de aynısı. Ayrıca $\langle \psi_1, \psi_2 \rangle = \frac{1}{10}(4 + 2(\varphi - 1)(-\varphi) + 2(-\varphi)(\varphi - 1)) = \frac{1}{10}(4 - 4(\varphi^2 - \varphi)) = 0$ olur.
2. $\psi_1^2 = 4, 2 - \varphi, \varphi + 1, 0$'dır. $\chi_1 + \chi_2 + \psi_2$ toplamı $1$'de $1 + 1 + 2 = 4$, $r$'de $2 - \varphi$, $r^2$'de $1 + 1 + \varphi - 1 = \varphi + 1$ ve $s$'de $1 - 1 + 0 = 0$'dır.
3. Çekirdekler $\chi_1$ için $D_5$, $\chi_2$ için $\langle r \rangle$; $\varphi - 1 \ne 2$ ve $-\varphi \ne 2$ olduğundan $\psi_1$ ve $\psi_2$ için $1$'dir. Demek ki normal alt gruplar $1$, $\langle r \rangle$ ve $D_5$'tir.
:::

::: solution exr:ctab-commuting-proof
1. Eşleme ile etki için $g$'nin sabit noktaları $C_G(g)$, yörüngeler ise sınıflardır. Burnside lemması $k = \frac{1}{|G|}\sum_g |C_G(g)|$ verir. Toplam, $gx = xg$ olan $(g, x)$ ikililerini sayar, dolayısıyla bu ikililerin sayısı $k|G|$'dir.
2. $G/Z(G) = \langle xZ(G) \rangle$ ise her eleman, $z$ merkezî olmak üzere $x^az$ biçimindedir ve böyle iki eleman birbiriyle değişmelidir. O zaman $G$ değişmeli olurdu. Bu yüzden $G/Z(G)$ devirli değildir. Merkez, büyüklüğü $1$ olan $|Z(G)|$ sınıf verir. Öteki her sınıfın büyüklüğü en az $2$'dir, dolayısıyla bunlardan en çok $(|G| - |Z(G)|)/2$ tane vardır ve $k \le (|G| + |Z(G)|)/2$ olur.
3. Mertebesi $1$, $2$ ya da $3$ olan bir grup devirlidir, dolayısıyla $|G/Z(G)| \ge 4$ ve $|Z(G)| \le |G|/4$ olur. Olasılık $k|G|/|G|^2 = k/|G| \le \frac{1}{2}(1 + \frac{1}{4}) = \frac{5}{8}$'dir. $D_4$ için $k = 5$ ve $|G| = 8$'dir.
:::

::: solution exr:ctab-s4-products
1. $|C_t| = 6$ ile çarpan $36/24 = 3/2$'dir. $\sum_\chi \chi(t)^2\overline{\chi(g)}/\chi(1)$ toplamlarının beş satır üzerinden değerleri şunlardır: $g = 1$'de $1 + 1 + 0 + 1 + 1 = 4$; $(1\ 2)(3\ 4)$'te $1 + 1 + 0 - \frac{1}{3} - \frac{1}{3} = \frac{4}{3}$; $(1\ 2\ 3)$'te $1 + 1 + 0 + 0 + 0 = 2$; $(1\ 2)$'de ve $(1\ 2\ 3\ 4)$'te, terimler çiftler hâlinde birbirini götürdüğünden, $0$. Demek ki $z_tz_t = 6z_1 + 2z_{(1\,2)(3\,4)} + 3z_{(1\,2\,3)}$ olur.
2. $36$ çarpımın $6$'sı $x^2 = 1$'dir. Tek bir ortak noktası olan iki transpozisyon bir $3$-devir verir; böyle $24$ sıralı ikili vardır, $8$ tane $3$-devrin her biri için $3$ ikili. Ayrık iki transpozisyon, iki transpozisyonun $3$ çarpımından birini verir; $6$ sıralı ikili vardır, her çarpım için $2$ ikili. Gerçekten de $6 + 24 + 6 = 36$'dır.
3. Çarpan $6 \cdot 8/24 = 2$'dir ve $\chi(t)\chi(c)\overline{\chi((1\,2\,3\,4))}/\chi(1)$ üzerinden toplam $1 + (-1)(1)(-1) + 0 + 0 + 0 = 2$'dir. Demek ki $4$ ikili vardır. $x = (a\ b)$ ile $y = x(1\ 2\ 3\ 4)$ bir $3$-devir olmalıdır; bu, $a, b$ devirde komşu iken olur: $x = (1\ 2), (2\ 3), (3\ 4), (1\ 4)$.
:::

::: solution exr:ctab-gl2f3-compute
Test dosyası grubu `groups.Book()`'tan kurar ve `characters.ClassesOf` sınıflarını hesaplar. Sınıfları şöyle sıralayın: $1$; mertebesi $3$ olan $8$ eleman; mertebesi $2$ olan $12$ eleman; mertebesi $8$ olan $6$ eleman; mertebesi $4$ olan $6$ eleman; mertebesi $8$ olan $6$ eleman daha; mertebesi $6$ olan $8$ eleman; ve $-I$. `Table`, burada beş yükseltme başa gelecek biçimde yeniden sıralanmış olan şu satırları döndürür ve `Check` testi geçilir.

| | $1$ | $3$ | $2$ | $8$ | $4$ | $8'$ | $6$ | $-I$ |
|---|---|---|---|---|---|---|---|---|
| büyüklük | $1$ | $8$ | $12$ | $6$ | $6$ | $6$ | $8$ | $1$ |
| | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| | $1$ | $1$ | $-1$ | $-1$ | $1$ | $-1$ | $1$ | $1$ |
| | $2$ | $-1$ | $0$ | $0$ | $2$ | $0$ | $-1$ | $2$ |
| | $3$ | $0$ | $1$ | $-1$ | $-1$ | $-1$ | $0$ | $3$ |
| | $3$ | $0$ | $-1$ | $1$ | $-1$ | $1$ | $0$ | $3$ |
| | $2$ | $-1$ | $0$ | $-i\sqrt{2}$ | $0$ | $i\sqrt{2}$ | $1$ | $-2$ |
| | $2$ | $-1$ | $0$ | $i\sqrt{2}$ | $0$ | $-i\sqrt{2}$ | $1$ | $-2$ |
| | $4$ | $1$ | $0$ | $0$ | $0$ | $0$ | $-1$ | $-4$ |

İlk beş satır $-I$'da kendi derecesini alır, dolayısıyla bunlar $S_4$'ten yükseltmelerdir. $\mathrm{GL}_2(\mathbb{F}_3) \to S_4$ altında mertebesi $3$ ve $6$ olan sınıflar $3$-devirlere, mertebesi $2$ olan $12$ eleman transpozisyonlara gider. Mertebesi $4$ olan elemanlar $(1\ 2)(3\ 4)$'ün sınıfına, mertebesi $8$ olan iki sınıf da $4$-devirlere gider. Buna göre beş satır $1$, $\operatorname{sgn}$, $\chi_2$, $\chi_3$ ve $\chi_3'$ satırlarıdır. $i\sqrt{2} = \zeta_8 + \zeta_8^3$ değeri, derecesi $2$ olan iki sadık satırda, mertebesi $8$ olan elemanlarda geçer. $e = 24$ olduğundan program onu $\zeta_{24}^3 + \zeta_{24}^9$ olarak verir.
:::

::: solution exr:ctab-lean-commuting
```lean
import Mathlib

example (G : Type*) [Group G] [Finite G] :
    Nat.card {p : G × G // Commute p.1 p.2} = Nat.card (ConjClasses G) * Nat.card G :=
  card_comm_eq_card_conjClasses_mul_card G
```
İfade, Mathlib lemmasının kendisidir. Lemmanın ispatı @exr:ctab-commuting-proof alıştırmasındakidir: ikilileri merkezleyenlerin mertebelerinin toplamı olarak sayar ve yörüngeleri sınıflar olan eşleme ile etkiye Burnside lemmasını uygular.
:::

::: solution exr:ctab-normal-proof
1. @prop:ctab-lift gereğince $\operatorname{Irr}(G \mid N)$ ile $\operatorname{Irr}(G/N)$ arasında, dereceleri koruyan birebir örten bir eşleme vardır. $G/N$ için @cor:chor-sum-squares gereğince karelerin toplamı $|G/N|$'dir.
2. Aynı birebir örten eşleme altında $\theta_N$, $\operatorname{Irr}(G/N)$ üzerinden $\sum_{\psi}\psi(1)\psi$ toplamının yükseltmesidir. @cor:chor-regular gereğince bu toplam $G/N$'nin düzenli karakteridir. Düzenli karakter $N$ yan kümesinde $|G/N|$, başka her yerde $0$'dır. Demek ki $\theta_N(g)$, $g \in N$ için $|G : N|$, değilse $0$'dır.
3. 2\. madde gereğince $\ker\theta_N = \{g : \theta_N(g) = \theta_N(1)\} = N$'dir. @prop:ctab-kernel önermesinin 2. maddesi gereğince $\ker\theta_N$, $\chi \in \operatorname{Irr}(G \mid N)$ karakterlerinin çekirdeklerinin kesişimidir.
:::

::: solution exr:ctab-class-constants-proof
1. $z_t$, $C_t$'nin sınıf toplamı olsun. $z_1z_2\cdots z_m$'de $g$'nin katsayısı $N(g)$'dir. Çarpım merkezîdir, bu yüzden $N$ sınıflar üzerinde sabittir ve $z_1\cdots z_m = \sum_k N(g_k)z_k$ olur. $\omega_\chi$ merkezî karakterini uygulayalım:
$$ \prod_{t=1}^{m}\frac{|C_t|\chi(h_t)}{\chi(1)} = \sum_k N(g_k)\frac{|C_k|\chi(g_k)}{\chi(1)} . $$
$\chi(1)\overline{\chi(g)}$ ile çarpalım ve $\chi$ üzerinden toplayalım. @thm:ctab-column-orthogonality gereğince sağ taraf $N(g)|G|$ olur. $|G|$'ye bölmek formülü verir.
2. $m = 1$ için $N(g)$, $g \in C_1$ ise $1$, değilse $0$'dır. Formül $N(g) = \frac{|C_1|}{|G|}\sum_\chi \chi(h_1)\overline{\chi(g)}$ der; bu, sütun ortogonalliğidir.
3. $m = 3$, $g = 1$ ve büyüklükleri $15$, $20$, $12$ olan sınıfları alın. $\sum_\chi \chi(h_1)\chi(h_2)\chi(h_3)/\chi(1)$ toplamı, aşikâr satırdan gelen $1$'dir. $\chi_3$ ve $\chi_3'$ için $\chi(h_2)$ çarpanı, $\chi_4$ için $\chi(h_1)$ çarpanı, $\chi_5$ için $\chi(h_3)$ çarpanı $0$'dır. Demek ki $\frac{15 \cdot 20 \cdot 12}{60} \cdot 1 = 60$ üçlü vardır.
:::

::: solution exr:ctab-sl2f3
1. $|\mathrm{GL}_2(\mathbb{F}_3)| = (9 - 1)(9 - 3) = 48$'dir ve determinant bu grubu mertebesi $2$ olan $\mathbb{F}_3^\times$ üzerine götürür, dolayısıyla $|G| = 24$'tür. $A^2 = I$ ise $x^2 - 1$'in iki farklı kökü olduğundan $A$, özdeğerleri $\pm 1$'den oluşan köşegenleştirilebilir bir matristir. Determinantın $1$ olması özdeğerlerin eşit olmasını zorunlu kılar, dolayısıyla $A = \pm I$'dır. Grup, $0$'dan geçen dört doğru üzerinde etki eder. Çekirdek, determinantı $1$ olan skalerlerdir, yani $\{\pm I\}$'dır. Demek ki görüntünün mertebesi $12$'dir. $S_4$'te indeksi $2$ olan bir $H$ alt grubu normaldir ve her kareyi içerir. Her $3$-devir bir $3$-devrin karesidir ve $3$-devirler $A_4$'ü üretir. Demek ki $H = A_4$'tür.
2. $ab = \begin{pmatrix} -1 & 1 \\ 1 & 1 \end{pmatrix}$, $a^{-1} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ ve $b^2 = -I$'dır, dolayısıyla $b^{-1} = -b$ olur. O zaman $aba^{-1} = \begin{pmatrix} -1 & -1 \\ -1 & 1 \end{pmatrix} = -b$ ve $aba^{-1}b^{-1} = (-b)(-b) = b^2 = -I$ olur.
3. $A_4$'ün dört karakteri, dereceleri $1, 1, 1, 3$ olan ve çekirdekleri $-I$'yı içeren karakterlere yükseltilir. Her doğrusal karakterin çekirdeği $G'$'yü içerir ve 2. madde gereğince $-I \in G'$'dür. Demek ki her doğrusal karakter bu yükseltmelerden biridir. Öteki üç karakterin dereceleri en az $2$'dir ve karelerinin toplamı $24 - 12 = 12$'dir. Bir derece $3$ ya da daha büyük olsaydı öteki iki karenin toplamı en çok $3$ olurdu, oysa bunların her biri en az $4$'tür. Demek ki dereceler $2, 2, 2$'dir.
:::

::: solution exr:ctab-three-classes
1. @prop:act-class-size gereğince sınıfların büyüklükleri $1$, $|G|/c_2$ ve $|G|/c_3$'tür. Toplamları $|G|$'dir. $|G|$'ye bölün.
2. $n = |G|$ ve $c_2 \le c_3$ olsun. $c_2 = 1$ durumu olanaksızdır, çünkü o zaman $1/n + 1/c_3 = 0$ olurdu. $c_2 \ge 4$ ise $1/n \ge 1/2$, dolayısıyla $n \le 2 < c_2$ olur; bu olanaksızdır. $c_2 = 3$ ise $c_3 \ge 3$ olmak üzere $1/n + 1/c_3 = 2/3$'tür, dolayısıyla $1/n \ge 1/3$ ve $n = c_3 = 3$ olur. $c_2 = 2$ ise $1/c_3 = 1/2 - 1/n$, dolayısıyla $c_3 = 2n/(n - 2)$ olur. O zaman $n - 2$, $2n$'yi böler, bu yüzden $4$'ü de böler ve $n = 3, 4, 6$ olur. Burada $n = 3$, $c_3 = 6 > n$ verir. Demek ki çözümler $(n; c_2, c_3) = (3; 3, 3), (4; 2, 4), (6; 2, 3)$'tür.
3. Mertebesi $4$ olan bir grup değişmelidir ve $4$ sınıfı vardır, bu yüzden $n = 4$ elenir. Mertebesi $3$ olan bir grup $C_3$'tür. $n = 6$ için sınıf büyüklükleri $1, 3, 2$'dir, dolayısıyla $G$ değişmeli değildir. Cauchy teoremi gereğince mertebesi $2$ olan bir $s$ elemanı vardır. Merkezleyeni $\langle s \rangle$'yi içerir, dolayısıyla merkezleyenin mertebesi çift sayıdır ve $2$'dir. Demek ki $s$'nin sınıfının $3$ elemanı vardır ve $\langle s \rangle$ normal değildir. $G$'nin, $\langle s \rangle$'nin $3$ yan kümesi üzerindeki etkisinin çekirdeği $\langle s \rangle$'nin içindedir ve normaldir, dolayısıyla $1$'dir. Demek ki $G$, $S_3$'ün içine gömülür ve $G \cong S_3$ olur.
:::

::: solution exr:ctab-burnside-method
1. Sınıfların $1, r^2, r, s, rs$ tabanında
$$ M_r = \begin{pmatrix} 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 2 & 2 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 2 \\ 0 & 0 & 0 & 2 & 0 \end{pmatrix}, \qquad M_s = \begin{pmatrix} 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 2 \\ 2 & 2 & 0 & 0 & 0 \\ 0 & 0 & 2 & 0 & 0 \end{pmatrix} . $$
Örneğin $M_r$'nin $r$ satırı, $r^2 = (r^3)^2$ ve $rr^3 = r^3r = 1$ olduğundan, $z_rz_r = 2z_1 + 2z_{r^2}$ der.
2. $\alpha, \beta = \pm 1$ olmak üzere $w = (1, 1, 2\alpha, 2\beta, 2\alpha\beta)$ ve $w = (1, -1, 0, 0, 0)$ vektörleri, doğrudan bir kontrolün gösterdiği gibi, $M_rw = w_3w$ ve $M_sw = w_4w$ eşitliklerini sağlar. Bağımsızdırlar, dolayısıyla ortak özvektörlerden oluşan bir taban oluştururlar ve $M_r$'nin özdeğerleri $2\alpha$'lar, yani $2, 2, -2, -2$, ve $0$'dır.
3. $M_r$'nin $2$ için özuzayında $M_s$'nin özdeğerleri $2\beta = \pm 2$'dir; $-2$ için de aynısı geçerlidir. Demek ki $M_r$ ve $M_s$ birlikte beş doğru verir. $\chi(g_k) = \chi(1)w_k/|C_k|$ kuralı, $1, 1, 2, 2, 2$ büyüklükleriyle, $\chi(1) = 1$ olan dört $1, 1, \alpha, \beta, \alpha\beta$ satırını verir. Son vektör için $s = 1 + 1 = 2$'dir, dolayısıyla $\chi(1)^2 = 4$ ve satır $2, -2, 0, 0, 0$ olur.
4. $w^\chi$ üzerinde $M_c = \sum_i c_iM_i$ matrisinin özdeğeri $\sum_i c_iw^\chi_i$'dir. $\chi \ne \chi'$ için $w^\chi$ ve $w^{\chi'}$ vektörleri farklıdır, dolayısıyla $c \mapsto \sum_i c_i(w^\chi_i - w^{\chi'}_i)$ sıfırdan farklı bir doğrusal formdur. Çekirdeği bir hiperdüzlemdir. Sonlu sayıda hiperdüzlem $\mathbb{C}^r$'yi örtmez, bu yüzden bir $c$ bunların hiçbirinde değildir. O zaman $r$ özdeğer birbirinden farklıdır.
:::

::: solution exr:ctab-dixon-mod-p
1. Elemanların mertebeleri $1, 2, 3$'tür, dolayısıyla $e = 6$'dır. $p \equiv 1 \pmod 6$ asalları $7$ ile başlar ve $49 > 48$'dir.
2. $M_a$'nın $j$ satırı $z_az_j$'nin katsayılarını listeler. $z_az_1 = z_a$, $z_az_a = 4z_{a'}$, $z_az_b = 3z_a$ ve $z_az_{a'} = 4z_1 + 4z_b$ buluruz. Örneğin $a$'nın iki elemanının $16$ çarpımı, $a'$ sınıfının her elemanını $4$ kez verir.
3. $7$ modülünde özdeğerler $4, 1, 2, 0$, özvektörler sırasıyla $(1, 4, 3, 4)$, $(1, 1, 3, 2)$, $(1, 2, 3, 1)$ ve $(1, 0, 6, 0)$'dır. Örneğin $M_a(1, 1, 3, 2) = (1, 8, 3, 16) \equiv (1, 1, 3, 2)$ olur.
4. $1, 4, 3, 4$ büyüklükleriyle ve $k^*$, $a$ ile $a'$ sınıflarının yerlerini değiştirirken: ilk üç vektör $s \equiv 5$ ve $d^2 \equiv 12 \cdot 5^{-1} \equiv 1$, dolayısıyla $d = 1$ verir. Sonuncusu $s = 1 + 36/3 \equiv 6$ ve $d^2 \equiv 2$, dolayısıyla $7/2$'den küçük kök olan $d = 3$'ü verir. $dw_k/|C_k|$ değerleri $(1, 1, 1, 1)$, $(1, 2, 1, 4)$, $(1, 4, 1, 2)$ ve $(3, 0, 6, 0)$'dır. $z = 3$'ün mertebesi $6$ olduğundan $\theta(\omega) = z^2 = 2$'dir ve bunlar $7$ modülünde $1$, $\chi_2$, $\chi_3$ ve $\psi$ satırlarıdır.
5. $(1, 2, 1, 4)$ satırı için, $l = 0, \dots, 5$ olmak üzere $g^l$ kuvvetleri $1, a, a', 1, a, a'$ sınıflarındadır ve değerleri $1, 2, 4, 1, 2, 4$'tür. O zaman $7$ modülünde $m_t = 6^{-1}\sum_l x_lz^{-tl}$, $m_2 = 1$ ve $t \ne 2$ için $m_t = 0$ verir. Demek ki $g$'deki değer $\zeta_6^2 = \omega$'dır.
:::
