---
title: Maxwell denklemleri
source: content/G4-manifolds/08-forms-on-manifolds/07-dfm-maxwell.md
source_hash: "c2897134"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzayda bir elektrik alanı $E$ ve bir manyetik alan $B$, $\mathbb{R}^3$ üzerinde $t$ zamanıyla değişen iki vektör alanıdır. Maxwell'in dört denklemi bunları, $\rho$ yük yoğunluğunu ve $J$ akım yoğunluğunu birbirine bağlar. Vektör analizinde bu dört denklem birbirinden farklı görünür. Formlar dilinde ise $E$ ve $B$, $\mathbb{R}^4$ üzerinde tek bir $2$-formdur ve dört denklem ikiye iner: $dF = 0$ ve $d{\star}F = j$. @fig:dfm-maxwell formu bir tablo olarak ve türevini gösterir.

Işık hızının ve boşluk sabitlerinin $1$ olduğu birimleri kullanırız. $\mathbb{R}^4$ uzayının koordinatları $(t, x, y, z)$'dir ve $E \cdot dx$, $E_x \, dx + E_y \, dy + E_z \, dz$ ifadesini gösterir.

::: figure fig:dfm-maxwell {fig=g4-dfm-maxwell width=1.0}
Elektromanyetik alan formu. (a) @eq:dfm-maxwell-form içindeki $F$'nin $F_{\mu\nu} = F(e_\mu, e_\nu)$ bileşenleri, $(t, x, y, z)$ sırasıyla antisimetrik bir $4 \times 4$ tablo olarak. $t$ satırı ve sütunu elektrik alanı $E$'yi, $x$, $y$, $z$ bloğu manyetik alan $B$'yi içerir. (b) $3$-form $dF$'nin dört bileşeni. $dx \wedge dy \wedge dz$ katsayısı $\operatorname{div} B$'dir. $dy \wedge dz \wedge dt$, $dz \wedge dx \wedge dt$ ve $dx \wedge dy \wedge dt$ katsayıları ise $\operatorname{curl} E + \partial_t B$ ifadesinin bileşenleridir.
:::

## 2-form olarak alan

@sec:dfm-exterior-derivative kısmında $\mathbb{R}^3$ üzerindeki bir $B$ vektör alanı akı formu $\Phi_B$'yi, bir $E$ vektör alanı ise iş formu $\omega_E = E \cdot dx$'i vermişti. $B$'nin küçük bir yüzeyden akısı ve $E$'nin küçük bir yol boyunca işi, aletlerin ölçtüğü niceliklerdir. $\mathbb{R}^4$ üzerinde bu ikisi tek bir formda birleşir.

$\mathbb{R}^4$ üzerindeki şu $2$-forma $E$ ve $B$ alanlarının **elektromanyetik alan formu** (electromagnetic field form) denir:
$$ F = B_x \, dy \wedge dz + B_y \, dz \wedge dx + B_z \, dx \wedge dy + (E \cdot dx) \wedge dt . $$ {#eq:dfm-maxwell-form}
Altı bileşeni, @fig:dfm-maxwell içindeki (a) panelinde olduğu gibi, $B$'nin üç ve $E$'nin üç bileşenidir. @prop:dfm-wedge-basis gereğince $\Lambda^2((\mathbb{R}^4)^*)$ uzayının boyutu $\binom{4}{2} = 6$'dır. Bu yüzden $\mathbb{R}^4$ üzerindeki her $2$-form, tek bir $(E, B)$ ikilisinin alan formudur. Uzay ve zaman koordinatlarının değişimi $F$ üzerinde geri çekmeyle etki eder ve $E$ ile $B$'yi karıştırır. Hareket eden bir gözlemci, saf bir elektrik alanın bir kısmını manyetik alan olarak görür.

::: proposition prop:dfm-maxwell (Homojen Maxwell denklemleri)
$E$ ve $B$, $\mathbb{R}^4$'ün bir açık kümesi üzerinde pürüzsüz alanlar olsun ve $F$ onların alan formu olsun. O zaman şu eşitlik geçerlidir:
$$ dF = (\operatorname{div} B) \, dx \wedge dy \wedge dz + \sum_{\mathrm{cyc}} (\operatorname{curl} E + \partial_t B)_x \, dy \wedge dz \wedge dt , $$ {#eq:dfm-maxwell-df}
burada toplam $(x, y, z)$, $(y, z, x)$ ve $(z, x, y)$ devirli sıraları üzerinden alınır. Dolayısıyla $dF = 0$ olması, ancak ve ancak şu eşitlikler sağlanıyorsa geçerlidir:
$$ \operatorname{div} B = 0 , \qquad \operatorname{curl} E + \partial_t B = 0 . $$
:::

::: proof
$d(B_x \, dy \wedge dz)$ ifadesinde $dB_x$'ten yalnızca $\partial_x B_x \, dx$ ve $\partial_t B_x \, dt$ kalır. Birincisi $\partial_x B_x \, dx \wedge dy \wedge dz$ verir. İkincisi $\partial_t B_x \, dt \wedge dy \wedge dz = \partial_t B_x \, dy \wedge dz \wedge dt$ verir, çünkü $dt$'yi iki çarpanın ötesine taşımak işaret değiştirmez. $d(E_x \, dx \wedge dt)$ ifadesinde yalnızca $\partial_y E_x$ ve $\partial_z E_x$ kalır. Bunlar $-\partial_y E_x \, dx \wedge dy \wedge dt$ ve $\partial_z E_x \, dz \wedge dx \wedge dt$ verir. Aynısı devirli sıralarda da geçerlidir. $dy \wedge dz \wedge dt$ katsayısını toplarsak $\partial_y E_z - \partial_z E_y + \partial_t B_x$ buluruz. Bu, $\operatorname{curl} E + \partial_t B$ ifadesinin $x$ bileşenidir. Öbür katsayılar da aynı biçimde çıkar. Dört taban $3$-formu bağımsızdır, bu da son iddiayı verir.
:::

Birinci denklem manyetik yük olmadığını söyler. İkincisi Faraday yasasıdır: zamanla değişen bir manyetik alan, bir çevrim boyunca bir elektrik alanı doğurur. İspat, @eq:dfm-grad-curl-div eşitliğinin dört boyuttaki hâlidir.

## Yıldız ve kaynaklar

Öbür iki denklem uzay ve zamanın metriğini gerektirir. $-dt^2 + dx^2 + dy^2 + dz^2$ Minkowski metriğinin kendi Hodge yıldızı vardır. Bu yıldız, $\mathrm{vol} = dt \wedge dx \wedge dy \wedge dz$ ve $\langle dt, dt \rangle = -1$ olmak üzere, $\alpha \wedge \star\beta = \langle \alpha, \beta \rangle \, \mathrm{vol}$ ile tanımlanır. Metrik pozitif tanımlı değildir, bu yüzden bu tanım A2'deki iç çarpım için verilen @def:wedge-hodge-star tanımını genişletir. $\mathbb{R}^4$'ün $2$-formları üzerinde yıldız, şu şartları sağlayan doğrusal dönüşümdür:
$$ {\star}(dy \wedge dz) = -\, dx \wedge dt , \qquad {\star}(dx \wedge dt) = dy \wedge dz , $$ {#eq:dfm-minkowski-star}
ve devirli sıralarda da aynısı geçerlidir. Böylece ${\star}F$, $F$'de $E$'nin yerine $-B$, $B$'nin yerine $E$ konularak elde edilir ve ${\star}{\star}F = -F$ olur. Yük ve akım şu $3$-formda birleşir:
$$ j = \rho \, dx \wedge dy \wedge dz - (J_x \, dy \wedge dz + J_y \, dz \wedge dx + J_z \, dx \wedge dy) \wedge dt . $$
@eq:dfm-maxwell-df eşitliğinde $E$ ve $B$ değiştirilirse, $d{\star}F$ ifadesinin $dx \wedge dy \wedge dz$ katsayısı $\operatorname{div} E$ olur. Öbür üç katsayı ise $\partial_t E - \operatorname{curl} B$ ifadesinin bileşenleridir. Dolayısıyla $d{\star}F = j$ denklemi şu ikilidir:
$$ \operatorname{div} E = \rho , \qquad \operatorname{curl} B - \partial_t E = J . $$
Bunlar Gauss yasası ve Maxwell düzeltmesiyle Ampère yasasıdır. $d^2 = 0$ olduğundan $d{\star}F = j$ denklemi $dj = 0$ olmasını gerektirir. Kısa bir hesap şunu verir:
$$ dj = -(\partial_t \rho + \operatorname{div} J) \, dx \wedge dy \wedge dz \wedge dt , $$ {#eq:dfm-charge}
yani $dj = 0$, yükün korunumudur: $\partial_t \rho + \operatorname{div} J = 0$. Maxwell'in yer değiştirme akımı olan $\partial_t E$ terimi, denklemleri bu yasayla tutarlı kılar. Maxwell bu terimi 1861 ve 1862'de, “On Physical Lines of Force” çalışmasının III. kısmında, ortamın mekanik bir modelinden hareketle ortaya koymuştur.

Orijindeki durağan bir $q$ nokta yükünün alanı $E = q \, p / (4\pi r^3)$ ve $B = 0$'dır. Sabit bir zamanda ${\star}F$'nin uzay üzerindeki kısmı $E$'nin akı formudur ve bu form $q \sigma / 4\pi$'ye eşittir. Burada $\sigma$, @prop:dfm-area-form-closed önermesindeki kapalı formdur. Bu formun orijin çevresindeki her küre üzerindeki integrali, $S^2$'nin alanı $4\pi$ olduğundan $q$'dur.

## Potansiyeller {#sec:dfm-maxwell-link-n2 link=N2}

Yıldız biçimli olan $\mathbb{R}^4$'ün tamamında, kapalı $F$ formu @thm:poincare-lemma-forms gereğince tamdır. Yani bir $1$-form $A$ için $F = dA$ olur. $A$ potansiyeldir. $A = -\phi \, dt + A_x \, dx + A_y \, dy + A_z \, dz$ yazalım. Burada $\phi$ bir fonksiyon, $\vec{A} = (A_x, A_y, A_z)$ bir alandır. O zaman şu bulunur:
$$ dA = \Phi_{\operatorname{curl} \vec{A}} + \big( (-\nabla\phi - \partial_t \vec{A}) \cdot dx \big) \wedge dt , $$
dolayısıyla $B = \operatorname{curl} \vec{A}$ ve $E = -\nabla\phi - \partial_t \vec{A}$ bulunur. Bunlar N2'deki skaler potansiyel ile [[vector-potential|vektör potansiyelidir]]. Potansiyel tek değildir. $\mathbb{R}^4$ üzerindeki her $f$ fonksiyonu için $A + df$ potansiyeli aynı alanı verir, çünkü $d(df) = 0$. $A$'daki bu değişime ayar dönüşümü denir. Paket, $F = dA$ için hem $dF = 0$ eşitliğini hem de ayar serbestliğini $20$ denemede kontrol eder.

Yıldız biçimli olmayan bir açık kümede kapalı bir $F$'nin potansiyeli olmayabilir. Orijinde $g$ şiddetinde bir manyetik monopol, $B = g \, p / r^3$ ve $E = 0$ alanına sahip olurdu. O zaman $(\mathbb{R}^3 \setminus \{0\}) \times \mathbb{R}$ üzerinde $F = g \sigma$ olur. Bu form kapalıdır ve @sec:dfm-closed-exact gereğince tam değildir. Fizikte böyle bir alan, her biri $z$ ekseninin bir yarısı dışında tanımlı iki potansiyelle anlatılır. Bu potansiyeller kesişimde bir ayar dönüşümüyle yapıştırılır.

::: check chk:dfm-maxwell
1. $E = (0, 0, 1)$ ve $B = (0, 0, 2)$ sabit alanlarının $F$ alan formunu yazın. $dF = 0$ mıdır?
2. $B = (0, 0, 2)$ sabit manyetik alanına karşılık gelen $F = 2 \, dx \wedge dy$ için bir $A$ potansiyeli bulun.
3. @eq:dfm-minkowski-star eşitliğinden ${\star}{\star}(dx \wedge dt)$ ifadesini hesaplayın.
:::
