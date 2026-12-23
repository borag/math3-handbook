---
title: "Yerel kompakt değişmeli gruplar"
source: content/N8-fourier-analysis/10-pontryagin-duality/02-pont-lca.md
source_hash: "baa00824"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Grup işlemleri sürekli olan bir topolojiye sahip bir gruba [[topological-group|topolojik grup]] denir (@def:spq-topological-group). İntegral almak için kompakt destekli birçok fonksiyon gerekir, dolayısıyla uzayın [[locally-compact|yerel kompakt]] olmasını isteriz.

::: definition def:pont-lca (LCA grubu)
Topolojisi Hausdorff ve yerel kompakt olan değişmeli bir topolojik gruba **yerel kompakt değişmeli grup** (locally compact abelian group) ya da LCA grubu denir.
:::

::: lean def:pont-lca
:::

$G$'yi toplamsal olarak, $0$ etkisiz elemanıyla yazarız. $G$ üzerindeki bir $f$ fonksiyonunun $h \in G$ ile ötelemesi $\tau_h f(x) = f(x - h)$'dir.

Bölüm topolojisiyle birlikte $\mathbb{R}/2\pi\mathbb{Z}$ grubuna $\mathbb{T}$ **çember grubu** (circle group) denir. $\theta \mapsto e^{i\theta}$ dönüşümü onu, modülü $1$ olan karmaşık sayıların çarpma altındaki grubuyla özdeşleştirir; bu, A3 ve N6'daki çember grubudur. $\mathbb{T}$'nin noktaları için açıları toplarız. Bir dalganın değerleri için karmaşık sayıyı kullanırız, dolayısıyla $\mathbb{T}$'ye bir dönüşüm, değerlerinin modülü $1$ olan bir fonksiyondur.

::: example ex:pont-groups (Örnekler)
1. $\mathbb{R}^n$, $\mathbb{T}$ ve $\mathbb{Z}$ grupları LCA gruplarıdır. Ayrık topolojiyle her değişmeli grup da, örneğin sonlu bir değişmeli grup, bir LCA grubudur.
2. $G$ ve $H$ LCA grupları ise $G \times H$ de bir LCA grubudur. Bir örnek $\mathbb{T}^m$ torudur.
3. $\mathbb{T}^{\mathbb{N}}$ gibi, kompakt değişmeli grupların herhangi bir çarpımı, Tychonoff teoremi (@thm:tych-tychonoff) gereğince kompakt bir değişmeli gruptur.
4. Alışılmış topolojileriyle $\mathbb{R}^{\mathbb{N}}$ ve $\mathbb{Q}$ grupları yerel kompakt değildir. Ayrık topolojiyle $\mathbb{Q}$ bir LCA grubudur.
5. Sayı teorisi her $p$ asalı için $p$-adik sayıların $\mathbb{Q}_p$ cismini kullanır. Bu cismin toplamsal grubu bir LCA grubudur. Burada hiçbir şey ona bağlı değildir.
:::

@fig:pont-groups içindeki resim Kısım 10.1'in dört grubunu gösteriyor.

::: figure fig:pont-groups {fig=n8-pont-groups width=0.95}
$\mathbb{R}$ ve $\mathbb{Z}$ grupları (solda), $\mathbb{T}$ ve $\mathbb{Z}/8\mathbb{Z}$ grupları (sağda); $0$'ın bir komşuluğu vurgu rengindedir. $\mathbb{R}$ ve $\mathbb{T}$'de bu komşuluk, $0$'a uzaklığı $\frac12$'den küçük olan noktalardan oluşur. Ayrık gruplarda $0$ noktası açıktır.
:::

## Haar ölçüsü

@thm:rmk-haar gereğince her $G$ LCA grubunun bir $\mu$ [[haar-measure|Haar ölçüsü]], yani $\mu(h + E) = \mu(E)$ olan bir $\mu \ne 0$ Radon ölçüsü vardır. Öbür her Haar ölçüsü, $c > 0$ olmak üzere $c\mu$'dür. N6 bu teoremi ispatsız ifade eder [@haar1933; @weil1940], biz de öyle yaparız. Örneklerimizde ölçü açıkça yazılabilir. Aksini söylemedikçe $\mathbb{R}^n$ üzerinde Lebesgue ölçüsünü, $\mathbb{T}$ üzerinde $\frac{d\theta}{2\pi}$ ölçüsünü ve ayrık bir grup üzerinde sayma ölçüsünü alırız. $G$'nin seçilip sabit tutulan bir Haar ölçüsü için $dx$, karmaşık $L^p$ uzayları için $L^p(G)$ yazarız.

Bundan üç olgu çıkar.

- Boş olmayan açık bir $U$ kümesi için $\mu(U) > 0$'dır. Yoksa, $U$'nun sonlu sayıda ötelemesi her kompakt kümeyi örttüğünden, her kompakt kümenin ölçüsü $0$ ve düzenlilik gereğince $\mu = 0$ olurdu. Demek ki hemen her yerde çakışan iki sürekli fonksiyon eşittir.
- Ölçü $x \mapsto -x$ altında değişmez. Gerçekten $E \mapsto \mu(-E)$ bir Haar ölçüsüdür, dolayısıyla $c\mu$'dür. $K$, $0$'ın kompakt bir komşuluğu ise $E = K \cup (-K)$ için $0 < \mu(E) = \mu(-E) = c\mu(E) < \infty$ ve $c = 1$ olur.
- Bir noktanın ölçüsü pozitifse $G$ ayrıktır. O zaman bütün noktaların kütlesi aynıdır, dolayısıyla her kompakt küme, ölçüsü sonlu olduğundan, sonlu bir kümedir. O zaman $0$'ın bir komşuluğu sonlu bir Hausdorff uzayıdır ve $\{0\}$ açıktır.

$f, g$ kompakt destekli sürekli fonksiyonlar olmak üzere karmaşık $f + ig$ fonksiyonlarının kümesi için $C_c(G)$ yazarız. Bunlar @thm:rmk-cc-dense gereğince $L^1(G)$'de yoğundur.

::: lemma lem:pont-translation (Öteleme süreklidir) {lean="none: Mathlib has no continuity of translation in L1 of a locally compact group"}
1. $f \in C_c(G)$ ve $\varepsilon > 0$ olsun. $0$'ın, bütün $x \in G$ ve $h \in U$ için $|f(x - h) - f(x)| < \varepsilon$ olan bir $U$ komşuluğu vardır.
2. $f \in L^1(G)$ olsun. O zaman $h \mapsto \tau_h f$, $G$'den $L^1(G)$'ye sürekli bir dönüşümdür ve $\lVert \tau_h f \rVert_1 = \lVert f \rVert_1$ olur.
:::

::: proof
1. $A = \operatorname{supp} f$ ve $W$, $0$'ın kompakt bir komşuluğu olsun. $h \in W$ için, $x$ kompakt $A' = A \cup (A + W)$ kümesinde olmadıkça fark sıfırdır. $|f(x - h) - f(x)| < \varepsilon$ olan $(x, h)$ çiftlerinin kümesi açıktır ve $A' \times \{0\}$'ı içerir. Tüp lemması (@thm:tcpt-tube) gereğince bu küme, $0$'ın bir $U \subseteq W$ komşuluğu için $A' \times U$'yu içerir.
2. Ölçü değişmez olduğundan normlar eşittir. $f \in C_c(G)$ ise 1. madde $h \in U$ için $\lVert \tau_h f - f \rVert_1 \le \varepsilon \mu(A')$ verir. Genel bir $f$ için $\lVert f - g \rVert_1 < \varepsilon$ olan bir $g \in C_c(G)$ vardır ve o zaman $\lVert \tau_h f - f \rVert_1 \le 2\varepsilon + \lVert \tau_h g - g \rVert_1$ olur. Herhangi bir $h_0$'daki süreklilik $\lVert \tau_h f - \tau_{h_0} f \rVert_1 = \lVert \tau_{h - h_0} f - f \rVert_1$ eşitliğinden çıkar.
:::

## Evrişim

$\mathbb{R}^n$ üzerinde integrallenebilir iki fonksiyonun evrişimi Fubini teoremiyle (@thm:fub-fubini) tanımlanır. Bu teorem σ-sonlu ölçüler ister ve bu koşul örneğin ayrık topolojili $\mathbb{R}$ üzerinde bozulur. Bu yüzden, integralin sonlu toplamların limiti olduğu $C_c(G)$ ile başlar ve yoğunlukla genişletiriz.

::: lemma lem:pont-sums (Toplamların limiti olarak evrişim) {lean="none: Mathlib has no approximation of a convolution by sums on a locally compact group"}
$f, g \in C_c(G)$ olsun. O zaman $(f * g)(x) = \int_G f(x - y) g(y) \, dy$ bir $f * g \in C_c(G)$ fonksiyonu tanımlar. Her $\varepsilon > 0$ ve $0$'ın her $V$ komşuluğu için, $h_j \ge 0$, $\operatorname{supp} h_j \subseteq y_j + V$ ve $\operatorname{supp} g$ üzerinde $\sum_j h_j = 1$ olan $y_1, \dots, y_m$ noktaları ve $h_1, \dots, h_m \in C_c(G)$ fonksiyonları vardır; bunlar şunu sağlar:
$$ \Big\lVert f * g - \sum_{j=1}^m c_j \, \tau_{y_j} f \Big\rVert_1 \le \varepsilon , \qquad c_j = \int_G g h_j \, dy . $$ {#eq:pont-sums}
:::

::: proof
$A$ ve $B$, sırasıyla $f$ ve $g$'nin destekleri ve $\delta > 0$ olsun. $f$ ve $\delta$ için $U$'yu @lem:pont-translation lemmasının 1. maddesinden alın. O zaman $h \in U$ için $|f(x - h - y) - f(x - y)| < \delta$ olur, dolayısıyla $f * g$ süreklidir. Kompakt $A + B$ kümesinin dışında sıfırdır. $W$, $0$'ın $U \cap V$ içinde kompakt bir komşuluğu olsun. $y \in B$ için $y + W$ kümelerinin içlerinden sonlu sayıda olanı $B$'yi örter ve @prop:rmk-partition-unity, $B$ üzerinde toplamı $1$ olan ve destekleri $y_j + W$ içinde bulunan $h_j$ fonksiyonlarını verir. $y \in y_j + W$ için $|f(x - y) - f(x - y_j)| < \delta$'dır. Demek ki her $x$ için şu geçerlidir:
$$ \Big| (f * g)(x) - \sum_j c_j f(x - y_j) \Big| \le \sum_j \int_G |f(x - y) - f(x - y_j)| \, |g(y)| \, h_j(y) \, dy \le \delta \lVert g \rVert_1 $$
$y_j \in B$ olduğundan soldaki iki fonksiyon da $A + B$ dışında sıfırdır. Demek ki @eq:pont-sums içindeki norm en çok $\delta \lVert g \rVert_1 \, \mu(A + B)$'dir ve $\delta$'yı küçük seçeriz.
:::

::: proposition prop:pont-l1-algebra ($L^1(G)$ cebiri) {lean="none: Mathlib has no convolution algebra L1 of a locally compact group"}
1. $f, g \in C_c(G)$ için $f * g = g * f$ ve $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ olur. Çarpım, $L^1(G)$ üzerinde sürekli bir çarpıma tek bir biçimde genişler ve $L^1(G)$ o zaman değişmeli bir [[banach-algebra|Banach cebiri]] olur.
2. $f \in L^1(G)$ ve $g \in C_c(G)$ ise $f * g$, sürekli $x \mapsto \int_G f(y) g(x - y) \, dy$ fonksiyonudur.
3. $L^1(G)$ cebirinin birimi ancak ve ancak $G$ ayrık ise vardır.
:::

::: proof
1. $y \mapsto x - y$ değişken değişikliği $f * g = g * f$ verir. @eq:pont-sums içinde $\sum_j |c_j| \le \int |g| \sum_j h_j = \lVert g \rVert_1$'dir, dolayısıyla her $\varepsilon$ için $\lVert f * g \rVert_1 \le \varepsilon + \lVert g \rVert_1 \lVert f \rVert_1$ olur. Yoğun $C_c(G)$ alt uzayı üzerindeki sınırlı bir çift doğrusal dönüşüm $L^1(G)$'ye genişler; sınır ve değişme özelliği limite geçer. $f, g, k \in C_c(G)$ olsun. @lem:pont-sums lemmasının ispatı, hem $(f * g) * k$ hem $g * k$ için işe yarayan $z_l$ noktaları ve $d_l$ sayıları verir. $f * \tau_z g = \tau_z (f * g)$ olduğundan hem $(f * g) * k$ hem $f * (g * k)$, $\sum_l d_l \tau_{z_l} (f * g)$ toplamlarının limitidir. Demek ki çarpım birleşmelidir.
2. $f_n \in C_c(G)$ ve $L^1(G)$'de $f_n \to f$ olsun. $f_n * g$ fonksiyonları $L^1(G)$'de $f * g$'ye yakınsar. İddiadaki integrale ise, en çok $\lVert f_n - f \rVert_1 \sup |g|$ hatayla, düzgün yakınsarlar. Demek ki iki limit çakışır.
3. $G$ ayrık ve her noktanın kütlesi $m$ ise, $0$'da $\frac1m$ ve başka yerlerde $0$ olan fonksiyon bir birimdir. Şimdi $G$'nin ayrık olmadığını ve $u$'nun bir birim olduğunu varsayalım. Noktaların ölçüsü $0$'dır, dolayısıyla düzenlilik gereğince $\int_V |u| < 1$ olan açık bir $V \ni 0$ vardır. @thm:rmk-urysohn-lch gereğince $g(0) = 1$, $0 \le g \le 1$ olan ve kompakt desteği $V \cap (-V)$ içinde bulunan sürekli bir $g$ vardır. 2\. madde gereğince her yerde $u * g = g$ olur, ama $|(u * g)(0)| = \big| \int u(y) g(-y) \, dy \big| \le \int_V |u| < 1$'dir; bu bir çelişkidir.
:::

$G$'nin sayılabilir bir tabanı olduğunda Fubini teoremi uygulanır ve $f * g$, N6'daki gibi, hemen her $x$ için integralle verilir. $\mathbb{T}$ üzerinde $\frac{d\theta}{2\pi}$ ölçüsü Bölüm 1'in evrişimini verir. $\mathbb{Z}/N\mathbb{Z}$ üzerinde sayma ölçüsüyle $f * g$ bir toplamdır, dolayısıyla @def:fagr-convolution tanımındaki, bir ortalama olan evrişimin $N$ katıdır.

::: check chk:pont-lca
1. $\mathbb{Z}$, $\mathbb{T}^2$, $\mathbb{R} \times \mathbb{Z}/2\mathbb{Z}$ gruplarından hangileri kompakt, hangileri ayrıktır?
2. Her noktanın kütlesi $\frac1N$ olduğunda $L^1(\mathbb{Z}/N\mathbb{Z})$'nin birimi nedir?
3. $\mathbb{R}$ üzerinde, $[0, 1]$'de $1$, başka yerlerde $0$ olan $f$ için $f * f$'yi hesaplayın.
:::
