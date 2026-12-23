---
title: "Dual grup"
source: content/N8-fourier-analysis/10-pontryagin-duality/03-pont-dual.md
source_hash: "b46868c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karakterler

::: definition def:pont-character (Bir LCA grubunun karakteri)
Bir $G$ LCA grubunun bir karakteri, sürekli bir $\chi \colon G \to \mathbb{T}$ homomorfizmasıdır. Karmaşık değerli bir fonksiyon olarak süreklidir ve @eq:pont-wave denklemini sağlar.
:::

::: lean def:pont-character
:::

Sonlu bir grup üzerinde her homomorfizma süreklidir ve bunlar A5'teki ve @def:fagr-character tanımındaki karakterlerdir. $\mathbb{R}$ grubunun $\mathbb{T}$'ye sürekli olmayan homomorfizmaları da vardır (@exr:pont-dual-examples).

İki karakterin $(\chi \psi)(x) = \chi(x) \psi(x)$ çarpımı bir karakterdir. $1$ sabit fonksiyonu etkisiz elemandır ve $\chi$'nin tersi $\overline{\chi}$'dir. Demek ki karakterler değişmeli bir grup oluşturur ve bu gruba bir topoloji veririz. Kompakt bir $K \subseteq G$ kümesi ve $\varepsilon > 0$ için şöyle olsun:
$$ W(K, \varepsilon) = \{ \chi : |\chi(x) - 1| < \varepsilon \text{ şu noktaların hepsinde: } x \in K \} . $$ {#eq:pont-neighbourhood}

::: definition def:pont-dual (Dual grup)
Bir $G$ LCA grubunun $\hat G$ **Pontryagin duali** (Pontryagin dual), $G$'nin karakterlerinin [[compact-open-topology|kompakt-açık topolojiyle]] (@def:fsp-compact-open) birlikte oluşturduğu gruptur.
:::

::: lean def:pont-dual
:::

@thm:fsp-compact-open-metric gereğince bu, kompakt kümeler üzerinde düzgün yakınsaklığın topolojisidir. $|\chi \psi - \chi| = |\psi - 1|$ olduğundan $\chi \, W(K, \varepsilon)$ kümeleri $\chi$'nin bir komşuluk tabanını oluşturur. Grup işlemleri süreklidir, çünkü $|\chi \psi - \chi' \psi'| \le |\chi - \chi'| + |\psi - \psi'|$ ve $|\overline{\chi} - \overline{\chi'}| = |\chi - \chi'|$'dür. Demek ki $\hat G$ bir topolojik gruptur ve @prop:fsp-hausdorff gereğince Hausdorff'tur.

@fig:pont-compact-open içindeki resim $G = \mathbb{R}$ için böyle bir komşuluğu gösteriyor. Komşuluktaki bir karakter $K$ üzerinde $1$'e yakın kalmak zorundadır, $K$ dışında ise çemberin çevresinde dolanabilir.

::: figure fig:pont-compact-open {fig=n8-pont-compact-open width=0.95}
$K = [-1, 1]$ ve $\varepsilon = \frac12$ için $\mathbb{R}$'nin aşikâr karakterinin $W(K, \varepsilon)$ komşuluğu. Eğriler, $e^{2\pi i x \xi}$'nin $(-\pi, \pi]$'ye indirgenmiş $2\pi x \xi$ açılarıdır. Kutu, $K$ ile $|e^{i\alpha} - 1| < \frac12$, yani $|\alpha| < 0.5054$ olan açıların kümesinin çarpımıdır. $\xi = 0.06$ olan karakter (düz çizgi) $K$ üzerinde kutuda kalır, $\xi = 0.3$ olan (kesikli çizgi) ise kutudan çıkar. Komşuluk $|\xi| < 0.0804$ aralığıdır.
:::

## Doğrunun, çemberin ve tam sayıların dualleri

::: theorem thm:pont-dual-examples (Dört dual) {lean="none: Mathlib has no identification of the duals of R, Z, the circle and Z/n as topological groups"}
1. $\mathbb{R}$'nin karakterleri, $\xi \in \mathbb{R}$ olmak üzere $\chi_\xi(x) = e^{2\pi i x\xi}$'lerdir ve $\xi \mapsto \chi_\xi$, topolojik grupların bir $\mathbb{R} \cong \hat{\mathbb{R}}$ izomorfizmasıdır.
2. $\mathbb{T}$'nin karakterleri, $n \in \mathbb{Z}$ olmak üzere $e_n(\theta) = e^{in\theta}$'lardır ve $n \mapsto e_n$, topolojik grupların bir $\mathbb{Z} \cong \hat{\mathbb{T}}$ izomorfizmasıdır.
3. $\mathbb{Z}$'nin karakterleri, $\theta \in \mathbb{T}$ olmak üzere $n \mapsto e^{in\theta}$'lardır ve bu, topolojik grupların bir $\mathbb{T} \cong \hat{\mathbb{Z}}$ izomorfizmasını verir.
4. $\mathbb{Z}/N\mathbb{Z}$'nin karakterleri, $k \in \mathbb{Z}/N\mathbb{Z}$ olmak üzere $\chi_k(j) = e^{2\pi i jk/N}$'lerdir ve $k \mapsto \chi_k$ bir $\mathbb{Z}/N\mathbb{Z} \cong \widehat{\mathbb{Z}/N\mathbb{Z}}$ izomorfizmasıdır.
:::

::: proof
1. Her $\chi_\xi$ bir karakterdir ve $\xi \mapsto \chi_\xi$ birebir bir homomorfizmadır. $\chi$, $\mathbb{R}$'nin bir karakteri olsun. $\chi(0) = 1$ ve $\chi$ sürekli olduğundan bir $a > 0$ için $c = \int_0^a \chi(t) \, dt \ne 0$ olur. O zaman şu geçerlidir:
$$ c \, \chi(x) = \int_0^a \chi(x + t) \, dt = \int_x^{x + a} \chi(t) \, dt . $$
Sağ taraf türevlenebilirdir, dolayısıyla $\chi$ de öyledir. $\chi(x + y) = \chi(x) \chi(y)$ eşitliğinin $y$'ye göre $0$'da türevini almak $\lambda = \chi'(0)$ ile $\chi' = \lambda \chi$ verir, dolayısıyla $\chi(x) = e^{\lambda x}$ olur. $|\chi| = 1$ olduğundan $\lambda$ sanaldır ve $\lambda = 2\pi i \xi$ ile $\chi = \chi_\xi$'dir. Topoloji için $K = [-R, R]$ olsun. $|\xi| < \frac{\varepsilon}{2\pi R}$ ise $K$ üzerinde $|e^{2\pi i x \xi} - 1| \le 2\pi |x| |\xi| < \varepsilon$'dur, dolayısıyla $\chi_\xi \in W(K, \varepsilon)$ olur ve dönüşüm süreklidir. Tersine, $\varepsilon \le 2$ ile $\chi_\xi \in W([-1, 1], \varepsilon)$ olsun. O zaman $|\xi| < \frac12$'dir, yoksa $x = \frac{1}{2\xi}$ noktası $[-1, 1]$'de olur ve $\chi_\xi(x) = -1$ olurdu. $x = 1$ ile $\varepsilon > |e^{2\pi i \xi} - 1| = 2 \sin \pi |\xi| \ge 4 |\xi|$ elde ederiz. Demek ki ters dönüşüm süreklidir.
2. $\chi$, $\mathbb{T}$'nin bir karakteri olsun. O zaman $\theta \mapsto \chi(\theta)$, $\mathbb{R}$'nin bir karakteridir, dolayısıyla 1. madde gereğince $\lambda \in \mathbb{R}$ olmak üzere $e^{i\lambda\theta}$'dır. $\theta = 2\pi$'de $1$'dir, dolayısıyla $\lambda \in \mathbb{Z}$'dir. $n \ne 0$ için $e_n(\frac{\pi}{n}) = -1$'dir, dolayısıyla $W(\mathbb{T}, 1) = \{1\}$ olur. Demek ki $\hat{\mathbb{T}}$, $\mathbb{Z}$ gibi, ayrıktır.
3. $\mathbb{Z}$'nin bir karakteri $\chi(1) = e^{i\theta}$ ile belirlenir ve her $\theta$ ortaya çıkar. $\mathbb{Z}$'nin kompakt alt kümeleri sonludur. Demek ki $\hat{\mathbb{Z}}$'nin topolojisi, her $n$'deki yakınsaklığın topolojisidir. $e^{in\theta}$, $\theta$'ya göre sürekli ve $\chi \mapsto \chi(1)$, $\hat{\mathbb{Z}}$ üzerinde sürekli olduğundan, bu birebir örten dönüşüm bir homeomorfizmadır.
4. Burada $\chi(1)$, $N$. dereceden bir $e^{2\pi i k/N}$ birim köküdür ve $\chi$'yi belirler. İki grup da sonlu ve Hausdorff'tur, dolayısıyla ayrıktır.
:::

@fig:pont-dual-pairs içindeki resmin gösterdiği gibi dualler çiftler hâlinde gelir. İzomorfizmalar birer koordinat seçimidir. $\mathbb{R}$ üzerinde karakterler $e^{ix\xi}$ olarak da yazılabilir (Kısım 10.6).

::: figure fig:pont-dual-pairs {fig=n8-pont-dual-pairs width=0.8}
Dört grup ve dualleri. Bir ok, bir gruptan onun dualine gider. Kompakt gruplar vurgu rengindedir, ayrık grupların ise çift çerçevesi vardır. Oklar iki özelliğin yerini değiştirir.
:::

## $L^1(G)$ cebirinin karakterleri

N7, $\ell^1(\mathbb{Z})$ için, Banach cebirinin karakterlerinin çemberin noktaları olduğunu buldu (@prop:gelf-l1-characters). Çember orada $\mathbb{Z}$'nin duali olarak bulunur ve aynı şey her $G$ için geçerlidir. $L^1(G)$ üzerinde $\varphi(f * g) = \varphi(f) \varphi(g)$ olan bir $\varphi \ne 0$ doğrusal fonksiyoneline $L^1(G)$ [[banach-algebra-character|cebirinin karakteri]] deriz. N7 burada bir birim bulunduğunu varsayar. Bizde yalnızca ayrık $G$ için bir birim vardır, dolayısıyla gerekeni doğrudan ispatlarız.

::: proposition prop:pont-gelfand ($G$'nin ve $L^1(G)$'nin karakterleri) {lean="none: Mathlib has no characters of the algebra L1 of a group and no Gelfand transform for it"}
1. $\chi \in \hat G$ için $\varphi_\chi(f) = \int_G f(x) \overline{\chi(x)} \, dx$ dönüşümü $L^1(G)$ cebirinin bir karakteridir. $L^1(G)$'nin her karakteri, tek bir $\chi \in \hat G$ için $\varphi_\chi$'dir.
2. $\hat G$'nin kompakt-açık topolojisi, $\varphi_\chi$ fonksiyonellerinin zayıf-yıldız topolojisidir.
3. $\hat G$ duali bir LCA grubudur.
:::

::: proof
Madde 1. $|\varphi_\chi(f)| \le \lVert f \rVert_1$'dir. $f, g \in C_c(G)$ olsun. $\varphi_\chi(\tau_y f) = \overline{\chi(y)} \, \varphi_\chi(f)$ olduğundan @eq:pont-sums, $\varphi_\chi(f * g)$'yi $\sum_j c_j \overline{\chi(y_j)} \, \varphi_\chi(f)$ toplamlarının limiti olarak verir. Burada $\sum_j c_j \overline{\chi(y_j)} = \int g \sum_j h_j \overline{\chi(y_j)}$'dir. $V$ üzerinde $|\chi - 1| < \varepsilon$ ise bunun $\int g \overline{\chi} = \varphi_\chi(g)$'den farkı en çok $\varepsilon \lVert g \rVert_1$'dir. Demek ki
$$ \varphi_\chi(f * g) = \varphi_\chi(f) \varphi_\chi(g) , $$ {#eq:pont-multiplicative}
olur ve yoğunluk gereğince bu, $L^1(G)$ üzerinde geçerlidir. Fonksiyonel $0$ değildir, çünkü $C_c(G)$'deki bir $g \ge 0$ için $\varphi_\chi(g\chi) = \int g > 0$'dır. $\varphi_\chi = \varphi_\psi$ ise bütün $f \in C_c(G)$'ler için $\int f (\overline{\chi} - \overline{\psi}) = 0$ ve $\chi = \psi$ olur.

$\varphi$, $L^1(G)$'nin bir karakteri olsun. O zaman $|\varphi(f)| \le \lVert f \rVert_1$'dir. Yoksa $\lVert f \rVert_1 < 1$ ve $\varphi(f) = 1$ olan bir $f$ vardır. $f, f * f, \dots$ kuvvetlerinin $g$ toplamı yakınsar ve $g = f + f * g$ eşitliğini sağlar, dolayısıyla $\varphi(g) = 1 + \varphi(g)$ olur; bu olanaksızdır. $\varphi(f) \ne 0$ olan bir $f \in C_c(G)$ seçin ve $\chi$'yi $\overline{\chi(y)} = \varphi(\tau_y f) / \varphi(f)$ ile tanımlayın. Bu fonksiyon @lem:pont-translation gereğince süreklidir. $\tau_y f * g = f * \tau_y g$ eşitliğinden $\varphi(\tau_y f) \varphi(g) = \varphi(f) \varphi(\tau_y g)$ elde ederiz, dolayısıyla şu geçerlidir:
$$ \varphi(\tau_y g) = \overline{\chi(y)} \, \varphi(g) \qquad \text{her fonksiyon için: } g \in L^1(G) . $$ {#eq:pont-translate-character}
$g = \tau_z f$ ile bu, $\chi(y + z) = \chi(y) \chi(z)$ verir. Ayrıca $|\chi| \le \lVert f \rVert_1 / |\varphi(f)|$'dir. Sıfırdan farklı karmaşık sayılara giden sınırlı bir homomorfizma için $|\chi| = 1$'dir, çünkü $\chi(y)$ ve $\chi(-y)$'nin kuvvetleri sınırlıdır. Demek ki $\chi \in \hat G$'dir. Birinci paragraftaki hesap, @eq:pont-translate-character ile, $g \in C_c(G)$ için $\varphi(f * g) = \varphi(f) \varphi_\chi(g)$ verir. Demek ki $\varphi = \varphi_\chi$ olur.

Madde 2. $f \in L^1(G)$ ve $\varepsilon > 0$ olsun. $\lVert f - g \rVert_1 < \varepsilon$ olan bir $g \in C_c(G)$ seçin ve $K = \operatorname{supp} g$ olsun. $\psi \in \chi W(K, \varepsilon)$ ise $|\varphi_\psi(f) - \varphi_\chi(f)| \le 2\varepsilon + \varepsilon \lVert g \rVert_1$ olur. Demek ki $\chi \mapsto \varphi_\chi(f)$, $\hat G$ üzerinde süreklidir ve zayıf-yıldız topolojisi kompakt-açık topolojinin içindedir.

Ters kapsama için $\hat G$'ye zayıf-yıldız topolojisini verin. Şu geçerlidir:
$$ |\varphi_\psi(\tau_y f) - \varphi_\chi(\tau_x f)| \le \lVert \tau_y f - \tau_x f \rVert_1 + |\varphi_\psi(\tau_x f) - \varphi_\chi(\tau_x f)| , $$
dolayısıyla $(\psi, y) \mapsto \varphi_\psi(\tau_y f)$, $\hat G \times G$ üzerinde süreklidir. Bir $\chi \in \hat G$ ve $\varphi_\chi(f) \ne 0$ olan bir $f$ alın. @eq:pont-translate-character gereğince $(\psi, y) \mapsto \psi(y)$ fonksiyonu $\varphi_\psi(f) \ne 0$ olan yerde süreklidir ve bu yer $\{\chi\} \times G$'nin bir komşuluğudur. $K \subseteq G$ kompakt olsun. $|\psi(y) - \chi(y)| < \varepsilon$ olan $(\psi, y)$'lerin açık kümesi $\{\chi\} \times K$'yi içerir. @thm:tcpt-tube gereğince bu küme, $\chi$'nin zayıf-yıldız topolojisindeki bir $U$ komşuluğu için $U \times K$'yi içerir ve $U \subseteq \chi W(K, \varepsilon)$ olur.

Madde 3. $D$, $L^1(G)$ üzerinde, normu en çok $1$ olan ve bütün $f, g$ için $\varphi(f * g) = \varphi(f) \varphi(g)$ eşitliğini sağlayan bütün $\varphi$ doğrusal fonksiyonellerinin kümesi olsun. 1\. madde gereğince $D$, $0$'dan ve $\varphi_\chi$'lerden oluşur. Koşullar zayıf-yıldız kapalıdır, dolayısıyla $D$, Banach-Alaoglu teoremi (@thm:wtop-alaoglu) gereğince kompakt olan birim yuvarın kapalı bir alt kümesidir. 2\. madde gereğince $\hat G$, kompakt bir Hausdorff uzayının açık $D \setminus \{0\}$ alt kümesine homeomorftur, dolayısıyla yerel kompakttır. Onun Hausdorff bir topolojik grup olduğunu yukarıda gördük.
:::

$G = \mathbb{Z}$ için N7'nin $\varphi_w(x) = \sum_n x_n w^n$ karakteri, $\chi(1) = \overline{w}$ olan $\chi$'ye aittir. Her zaman yeterince karakter vardır: bir LCA grubundaki her $x \ne 0$ için $\chi(x) \ne 1$ olan bir $\chi \in \hat G$ vardır. Bu, Gelfand ve Raikov'un bütün yerel kompakt gruplar üzerine, ispatlamadığımız bir teoreminden çıkar [@gelfandraikov1943]. @thm:pont-dual-examples teoreminin grupları için bu, listeden görülür.

::: check chk:pont-dual
1. $\mathbb{R}$'nin $\chi_\xi$ karakteri hangi $\xi$'ler için $\mathbb{Z}$'nin tamamında $1$'e eşittir?
2. $W(K, \varepsilon)$, $\hat{\mathbb{Z}} = \mathbb{T}$'nin $|\theta| < \frac{\pi}{6}$ yayı olacak biçimde kompakt bir $K \subseteq \mathbb{Z}$ ve bir $\varepsilon > 0$ bulun.
3. $f \mapsto \int f$ dönüşümü neden $L^1(G)$ cebirinin bir karakteridir ve hangi $\chi$'ye aittir?
:::
