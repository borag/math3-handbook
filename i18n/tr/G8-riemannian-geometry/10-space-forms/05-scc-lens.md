---
title: "Mercek uzayları ve Poincaré küresi"
source: content/G8-riemannian-geometry/10-space-forms/05-scc-lens.md
source_hash: "30a9292e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Mercek uzayları

$p \ge 1$ ve $q$, $p$ ile aralarında asal olsun. $\zeta = e^{2\pi i/p}$ ile, $O(4)$'ün
$$ T_q(z_1, z_2) = (\zeta z_1, \zeta^q z_2) $$ {#eq:scc-lens}
matrisi $p$ mertebeli devirli bir grup üretir. Bu, @eq:covr-lens-action etkisidir. Hiçbir $T_q^j \ne 1$ kuvvetinin $1$ özdeğeri yoktur, dolayısıyla $L(p, q) = S^3/\langle T_q\rangle$ [[lens-space|mercek uzayı]], $\pi_1 \cong \mathbb{Z}/p$ olan (@prop:covr-lens) ve hacmi $2\pi^2/p$ olan bir küresel uzay formudur. $L(1, 1)$, $S^3$'tür ve $L(2, 1)$, $\mathbb{R}P^3$'tür. @fig:scc-lens, $L(5, 2)$'nin bir hücresini gösterir.

::: figure fig:scc-lens {fig=g8-scc-lens width=0.9}
(a) $L(5, 2)$'nin bir hücresi: $S^3$'ün $|\arg z_1| \le \frac{\pi}{5}$ olan noktaları, $(-1, 0)$'dan stereografik izdüşümde. İki kalotu yarım büyük kürelerdir. $z_1 = 0$ çemberinde $\frac{2\pi}{5}$ açısıyla karşılaşırlar. (b) Üst kalot ve (c) alt kalot, ikisi de yukarıdan bakıldığında. $T_2$ dönüşümü, tam turun $\frac{2}{5}$'si ile bir dönmeden sonra alt kalotu üst kalota götürür, dolayısıyla sayıları eşit olan dilimler yapıştırılır.
:::

$T_q$, $\arg z_1$'e $\frac{2\pi}{p}$ ekler, dolayısıyla $|\arg z_1| \le \frac{\pi}{p}$ hücresinin $p$ görüntüsü, ortak bir iç noktaları olmadan $S^3$'ü doldurur.

::: proposition prop:scc-lens-isometry (İzometrik mercek uzayları)
$q$ ve $q'$, $p$ ile aralarında asal olsun. O zaman $L(p, q)$ ve $L(p, q')$, ancak ve ancak $p$ modülünde $q' \equiv \pm q$ ya da $qq' \equiv \pm 1$ ise izometriktir.
:::

::: proof
*Yeterlilik.* $S^3$'ün $(z_1, z_2) \mapsto (z_1, \bar{z}_2)$ izometrisi $T_q$'yu eşlenikle $T_{-q}$'ya götürür. $qq' \equiv 1$ olsun. $(z_1, z_2) \mapsto (z_2, z_1)$ izometrisi $T_q$'yu eşlenikle $(z_1, z_2) \mapsto (\zeta^q z_1, \zeta z_2)$'ye götürür ve bu dönüşümün $q'$ kuvveti $T_{q'}$'dür. $q'$, $p$ ile aralarında asal olduğundan kuvvet aynı grubu üretir. Demek ki gruplar eşleniktir ve @thm:scc-killing-hopf uygulanır. $qq' \equiv -1$ durumu ikisini birleştirir.

*Gereklilik.* @thm:scc-killing-hopf gereğince iki grubu eşlenikle birbirine götüren bir $\psi \in O(4)$ vardır. Dolayısıyla $j$, $p$ ile aralarında asal olmak üzere $\psi T_q \psi^{-1} = T_{q'}^j$'dir. Gerçek bir matris olarak $T_q$'nun karmaşık özdeğerleri $\zeta^{\pm 1}$ ve $\zeta^{\pm q}$'dur. Dolayısıyla, katlılıklarıyla ve $p$ modülünde,
$$ \{1, -1, q, -q\} = \{j, -j, jq', -jq'\} . $$
$j \equiv \pm 1$ ise iki taraftan $1$ ve $-1$'i çıkarın. Geriye $\{q, -q\} = \{q', -q'\}$ kalır, dolayısıyla $q' \equiv \pm q$'dur. Değilse $1 \equiv \pm jq'$'dür. Yine bunları çıkarın: $\{q, -q\} = \{j, -j\}$, dolayısıyla $j \equiv \pm q$ ve $qq' \equiv \pm jq' \equiv \pm 1$'dir.
:::

İspat, yönü değiştiren izometrilere izin verir. İşaretlerin nedeni bunlardır.

::: example ex:scc-lens-five (L(5, 1) ve L(5, 2))
$5$ modülünde $2 \not\equiv \pm 1$ ve $1 \cdot 2 \not\equiv \pm 1$'dir. Demek ki $L(5, 1)$ ve $L(5, 2)$, eğrilikleri, hacimleri ve temel grupları aynı olduğu hâlde, izometrik değildir. Ama $L(7, 2)$ ve $L(7, 4)$ izometriktir, çünkü $7$ modülünde $2 \cdot 4 = 8 \equiv 1$'dir.

Fark uzunluklarda görülür. $T_1$ vektörün tamamını $\zeta$ ile çarpar. Demek ki her noktayı $\frac{2\pi}{5}$ uzaklığına götürür ve $L(5, 1)$'in her noktasından bu uzunlukta bir kapalı jeodezik geçer. $L(5, 2)$'de $T_2$'nin kuvvetleri bir noktayı $\cos t = |z_1|^2\cos\frac{2\pi j}{5} + |z_2|^2\cos\frac{4\pi j}{5}$ olan $t$ uzaklığına götürür. $t = \frac{2\pi}{5}$ değeri yalnızca $z_2 = 0$ ya da $z_1 = 0$ için ortaya çıkar. Demek ki tam olarak iki kapalı jeodeziğin uzunluğu budur. @fig:scc-clifford bunların arasındaki bir simidi gösterir.
:::

::: figure fig:scc-clifford {fig=g8-scc-clifford width=1.0}
$S^3$'teki $|z_1| = |z_2| = \frac{1}{\sqrt{2}}$ simidi, karşılıklı kenarları yapıştırılmış düz bir karedir. Eksenleri, tam turun kesirleri olarak $\arg z_1$ ve $\arg z_2$'dir. Noktalar köşenin yörüngesidir. (a) $L(5, 1)$'in grubu her noktayı köşegen boyunca, $S^3$'te $\frac{2\pi}{5} = 1.2566$ uzaklığına götürür. (b) $L(5, 2)$ için noktalar kare bir desen oluşturur ve komşuların $S^3$'teki uzaklığı $1.8235$'tir.
:::

## Küre olmayan bir homoloji küresi

@ex:rmet-su2 gereğince birim kuaterniyonların $SU(2)$ grubu $S^3$'tür ve bir elemanla soldan çarpma bir izometridir. Eleman $1$ değilse bunun sabit noktası yoktur. Demek ki $SU(2)$'nin her sonlu $G$ alt grubu için $S^3/G$ bölüm uzayı bir küresel uzay formudur.

$\mathcal{I} \subset SO(3)$, yirmiyüzlünün $60$ dönmesinin grubu ve $\rho \colon SU(2) \to SO(3)$, @thm:lgp-su2-so3 içindeki çift örtü olsun. $\mathcal{I}^* = \rho^{-1}(\mathcal{I})$ grubunun $120$ elemanı vardır. $S^3/\mathcal{I}^*$ uzayına **Poincaré küresi** (Poincaré sphere) denir.

::: proposition prop:scc-poincare (Poincaré küresi)
1. $S^3/\mathcal{I}^*$'ın homoloji grupları $S^3$'ünkilerdir, ama temel grubunun mertebesi $120$'dir. Hacmi $\frac{\pi^2}{60} = 0.164493$'tür.
2. $S^3$'ün, dihedral açıları $120°$ olan düzgün onikiyüzlüsünde her yüz, tam turun $\frac{1}{10}$'u ile bir dönmeden sonra karşıt yüze yapıştırıldığında elde edilen uzaya izometriktir.
:::

::: proof
*Madde 1.* @thm:covr-deck-group gereğince mertebe $\mathcal{I}^*$'ınkidir ve hacim $\frac{2\pi^2}{120}$'dir. $\mathcal{I}^*$'ın kendi $C$ komütatör alt grubuna eşit olduğunu gösteriyoruz. $\mathcal{I} \cong A_5$ grubu (@thm:isp-icosahedral) basittir ve değişmeli değildir (@thm:alt-a5-simple), dolayısıyla kendi komütatör alt grubudur ve $\rho(C) = \mathcal{I}$'dır. Demek ki $C$'nin mertebesi $120$ ya da $60$'tır. Mertebesi $60$ olsaydı $\rho$, $C$'den $A_5$'e bir izomorfizma olurdu ve $C$'nin mertebesi $2$ olan bir elemanı olurdu. @thm:scc-cyclic gereğince bu $-1$'dir. Ama $\rho(-1) = 1$'dir; bu bir çelişkidir. Demek ki $C = \mathcal{I}^*$'dır ve @thm:shom-hurewicz gereğince $H_1 = 0$'dır. Soldan çarpmalar bağlantılı bir gruba aittir, dolayısıyla yönü korurlar ve $X$ bölüm uzayı yönlendirilmiştir. @thm:pdual-closed gereğince $H_3(X) \cong \mathbb{Z}$ ve $H_2(X) \cong H^1(X) \cong \mathrm{Hom}(H_1(X), \mathbb{Z}) = 0$'dır.

*Madde 2.* $\rho(g)$ bir $\theta$ dönmesi ise $g$'nin $1$'e uzaklığı $\frac{\theta}{2}$ ya da $\pi - \frac{\theta}{2}$'dir. $\mathcal{I}$'daki açılar $0°$, $72°$, $144°$, $120°$ ve $180°$'dir. Demek ki $\mathcal{I}^*$'ın $1$ dışındaki elemanlarından $1$'e en yakın olanlar, $\mathbf{n}$ yirmiyüzlünün bir köşesi olmak üzere, on iki $g_{\mathbf{n}} = \cos 36° + \sin 36°\,\mathbf{n}$'dir. Öbürlerinin hepsinin uzaklığı en az $60°$'dir. $P$, $|\mathbf{v}| = 1$ olan $x = \cos r + \sin r\,\mathbf{v}$ noktalarından, $1$'e uzaklığı her $g_{\mathbf{n}}$'ye uzaklığından büyük olmayanların kümesi olsun. Koşul $\cos r \ge \cos r\cos 36° + \sin r\sin 36°\,\mathbf{v} \cdot \mathbf{n}$'dir. Bir $\mathbf{n}$ için $\mathbf{v} \cdot \mathbf{n} > 0$'dır, dolayısıyla $P$ üzerinde $\cos r > 0$'dır ve koşul şudur:
$$ (\tan r\,\mathbf{v}) \cdot \mathbf{n} \le \tan 18° \quad \text{her köşe için: } \mathbf{n} . $$
Demek ki kürenin merkezinden $x \mapsto \tan r\,\mathbf{v}$ izdüşümünde $P$, $\mathbb{R}^3$'ün, iç yarıçapı $\tan 18°$ olan düzgün bir onikiyüzlüsüdür. $\mathbb{R}^3$'ün düzgün bir onikiyüzlüsünde iç yarıçap, çevrel yarıçapın $0.794654$ katıdır, dolayısıyla $P$ üzerinde $\tan r \le 0.40888$ ve $r \le 22.3° < 30°$'dir. Demek ki $P$'nin noktaları $1$'e, $\mathcal{I}^*$'ın öbür elemanlarına olduğundan daha yakındır. Demek ki $P$, $1$'in bir en yakın eleman olduğu noktalardan oluşur. $g$ ile soldan çarpma $P$'yi, $g$ için aynı kümeye götürür. Demek ki $P$'nin $120$ görüntüsü, ortak iç noktaları olmadan $S^3$'ü doldurur ve bölüm uzayı, yüzleri yapıştırılmış $P$'dir.

$P$'nin $-\mathbf{n}$ yönündeki yüzü $P \cap g_{\mathbf{n}}^{-1}P$'dir. $g_{\mathbf{n}}$ elemanı onu $g_{\mathbf{n}}P \cap P$'ye, yani $\mathbf{n}$ yönündeki yüze götürür. $h = \cos 18° + \sin 18°\,\mathbf{n}$ ile $g_{\mathbf{n}}x = h(hxh^{-1})h$'dir. $x \mapsto hxh^{-1}$ dönüşümü $\mathbf{n}$ ekseni çevresinde $36°$'lik dönmedir. $x \mapsto hxh$ dönüşümü $1$'i $g_{\mathbf{n}}$'ye götürür ve $1$'e ve $\mathbf{n}$'ye ortogonal olan her vektörü sabit bırakır. Demek ki bu, eksen boyunca dönmesiz ötelemedir.

$\mathbf{n}$ ve $\mathbf{n}'$ komşu olsun, yani $\mathbf{n} \cdot \mathbf{n}' = \frac{1}{\sqrt{5}}$ olsun. $1$, $g_{\mathbf{n}}$ ve $g_{\mathbf{n}'}$'nün standart iç çarpımlarının hepsi $\cos 36°$'dir, çünkü $\cos^2 36° + \frac{1}{\sqrt{5}}\sin^2 36° = \cos 36°$'dir. Demek ki ortak ayrıttaki üç hücre simetrik olarak yerleşmiştir ve her birinin açısı $120°$'dir.
:::

Grubun bu hücresini Threlfall ve Seifert buldu [@seifertthrelfall1931], Weber ve Seifert ise onikiyüzlüleri $\frac{1}{10}$ ve $\frac{3}{10}$ dönmeleriyle yapıştırdı [@weberseifert1933].

::: check chk:scc-lens
1. $L(8, 3)$, $L(8, 5)$'e izometrik midir? $L(8, 1)$'e izometrik midir?
2. $S^3 \to S^3/\mathcal{I}^*$'ın yaprak sayısı $120$'dir. Hücrelerin deseninin her köşesinde kaç hücre buluşur?
3. Aynı akıl yürütme neden $S^3/Q_8$ için $H_1 = 0$ olduğunu göstermez?
:::
