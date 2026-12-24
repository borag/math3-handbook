---
title: Tamamen doğrultulamaz kümeler
source: content/N20-geometric-measure-theory/04-rectifiable-sets/06-rcfb-unrectifiable.md
source_hash: "bb241fdf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rcfb-unrectifiable (Tamamen doğrultulamaz küme)
$U \subset \mathbb{R}^n$ ölçülebilir bir küme olsun. Her $f \colon \mathbb{R}^m \to \mathbb{R}^n$ Lipschitz dönüşümü için $\mathcal{H}^m(U \cap f(\mathbb{R}^m)) = 0$ ise $U$ kümesine tamamen $m$-doğrultulamaz küme ya da $m$ boyutlu **tamamen doğrultulamaz küme** (purely unrectifiable set) denir.
:::

Bu durumda $U$, her $m$-doğrultulabilir kümeyi sıfır ölçülü bir kümede keser. Bir küme ancak ve ancak sıfır ölçülü ise hem $m$-doğrultulabilir hem de tamamen $m$-doğrultulamazdır.

::: theorem thm:rcfb-decomposition (Ayrışım)
$E \subset \mathbb{R}^n$ ölçülebilir ve $\mathcal{H}^m \llcorner E$ σ-sonlu olsun. O zaman $E$, $m$-doğrultulabilir bir $R$ kümesi ile tamamen $m$-doğrultulamaz bir $U$ kümesinin $E = R \cup U$ ayrık birleşimidir. $E = R' \cup U'$ böyle başka bir birleşim ise $R$ ile $R'$ arasındaki fark $\mathcal{H}^m$ ölçüsü sıfır olan bir kümedir ve $U$ ile $U'$ için de aynısı geçerlidir.
:::

::: proof
$\mathcal{H}^m(E_i) < \infty$ olmak üzere $E = \bigcup_i E_i$ olsun. $\nu(A) = \sum_i 2^{-i} (1 + \mathcal{H}^m(E_i))^{-1} \mathcal{H}^m(A \cap E_i)$ ölçüsü sonludur ve sıfır ölçülü kümeleri $\mathcal{H}^m \llcorner E$ ölçüsününkilerle aynıdır. $f$ Lipschitz olmak üzere $f(\mathbb{R}^m)$ kümelerinin bütün sayılabilir $N$ birleşimleri üzerinden $\nu(N)$ değerlerinin supremumu $s$ olsun. Her $f(\mathbb{R}^m)$ kompakt kümelerin sayılabilir bir birleşimidir, bu yüzden $N$ bir Borel kümesidir. $\nu(N_j) \to s$ olacak şekilde $N_j$ kümeleri seçin. $N = \bigcup_j N_j$ birleşimi de izin verilen birleşimlerdendir, bu yüzden $\nu(N) = s$ olur.

$R = E \cap N$ ve $U = E \setminus N$ olsun. En az bir $f$ Lipschitz dönüşümü için $\mathcal{H}^m(U \cap f(\mathbb{R}^m)) > 0$ ise $\nu(N \cup f(\mathbb{R}^m)) > s$ olur, bu bir çelişkidir. Biriciklik için: $R \cap U'$ ve $R' \cap U$ sıfır ölçülü kümelerdir, çünkü her biri doğrultulabilir bir küme ile tamamen doğrultulamaz bir kümenin kesişimidir.
:::

Teğetler $U$ hakkında ne söyler? Bütün kompakt $K$ kümeleri için $\mathcal{H}^m(U \cap K) < \infty$ ise $U$ kümesinin hemen hiçbir noktasında yaklaşık teğet düzlemi yoktur. Çünkü @thm:rcfb-measure ispatındaki Adım 2, $\mu = \mathcal{H}^m \llcorner U$ ile, yaklaşık teğet düzlemi olan bütün $x \in U$ noktalarının kümesini sayılabilir sayıda Lipschitz grafiğin üzerine yerleştirir. Bu grafiklerin her biri $U$ kümesini sıfır ölçülü bir kümede keser.

## Sıfır ölçülü kümelerin çarpımları

::: proposition prop:rcfb-null-product (Sıfır ölçülü kümelerin çarpımları)
$A, B \subset \mathbb{R}$ doğrunun sıfır ölçülü iki kümesi olsun. O zaman $\mathcal{H}^1$-ölçülebilir her $E \subset A \times B$ kümesi tamamen $1$-doğrultulamazdır.
:::

::: proof
En az bir $f$ Lipschitz dönüşümü için $\mathcal{H}^1(E \cap f(\mathbb{R})) > 0$ olduğunu varsayalım. $E \cap f(\mathbb{R})$ kümesi $1$-doğrultulabilirdir. @thm:rcfb-c1 gereğince $C^1$ sınıfından bir eğri bu kümeyi pozitif uzunluklu bir kümede keser. Eğri, noktalarının her birinin yakınında, iki eksenden biri üzerinde eğimi en çok $2$ olan bir grafiktir. Demek ki bir $I$ aralığı üzerinde $|\psi'| \le 2$ olan öyle bir $C^1$ sınıfı $\psi$ fonksiyonu vardır ki $E$, $\{ (x, \psi(x)) : x \in I \}$ grafiğini pozitif uzunluklu bir kümede keser ya da aynısı iki eksenin yerleri değiştirilerek geçerlidir. $E$ kümesinin bu grafik üzerindeki noktaları için $x \in A$ olur. Bu yüzden bu noktalar, sıfır ölçülü $A \cap I$ kümesinin $x \mapsto (x, \psi(x))$ Lipschitz dönüşümü altındaki görüntüsünde bulunur ve bu görüntü sıfır ölçülü bir kümedir. Bu bir çelişkidir. Öbür durumda $B$ kullanılır.
:::

## Dört köşeli küme

::: theorem thm:rcfb-four-corner (Dört köşeli küme)
$F$ kümesi $\frac{3}{\sqrt5} \le \mathcal{H}^1(F) \le \sqrt2$ eşitsizliklerini sağlar ve boyutu $1$'dir. Bu küme tamamen $1$-doğrultulamazdır. Hemen her $\theta \in [0, \pi)$ için $p_\theta(F)$ izdüşümü doğrunun sıfır ölçülü bir kümesidir; burada $p_\theta(x) = x \cdot (\cos \theta, \sin \theta)$ olur.
:::

Sınırlar @ex:rcfb-two-bounds içindeki sınırlardır. $C$ sıfır ölçülü bir kümedir, çünkü her $k$ için $4^{-k}$ uzunluğunda $2^k$ aralık onu örter. Bu yüzden $F = C \times C$, @prop:rcfb-null-product gereğince tamamen doğrultulamazdır.

Son iddiayı ispatlamadan önce birkaç yöne bakalım. $p_0(F) = C$ izdüşümü sıfır ölçülü bir kümedir. $\theta = \frac\pi4$ için $\frac{1}{\sqrt2}(C + C)$ üzerine izdüşüm alırız. Basamak toplamları $\{0, 3, 6\}$ kümesindedir, bu yüzden $\sqrt2 \cdot 4^{-k}$ uzunluğunda $3^k$ aralık bu kümeyi örter ve o da sıfır ölçülü bir kümedir. Ama $\theta = \arctan 2$ için izdüşüm, @eq:rcfb-onto gereğince $\frac{1}{\sqrt5} [0, 3]$ olur. @fig:rcfb-projection, ilk aşamalar için $p_\theta(F_k)$ izdüşümünün uzunluğunu gösterir. $k$ büyüdükçe eğriler aşağı iner, ama her açıda değil.

::: figure fig:rcfb-projection {fig=n20-rcfb-projection width=0.85}
$k = 1, 2, 3, 4$ için $p_\theta(F_k)$ izdüşümünün uzunluğunun açıya göre değişimi. Eğriler $45$ dereceye göre simetriktir. Yaklaşık $63.4$ derece olan $\arctan 2$ açısında hepsinin değeri $3/\sqrt5$ olur.
:::

::: proof
Geriye hemen hemen bütün izdüşümlerin sıfır ölçülü kümeler olduğunu göstermek kalır. Fikir [@peressimonsolomyak2003] kaynağından alınmıştır. İzdüşümün pozitif uzunluklu olduğu bir yönde $F$ kümesinin iki parçasının izdüşümleri neredeyse aynı olurdu. Ama parçaların izdüşümleri yalnızca sıfır ölçülü kümelerde örtüşebilir.

$\theta \in \mathbb{R}$ için $S_\theta = p_\theta(F)$ olsun; bu kompakt bir kümedir. $|S_\theta| > 0$ olan bütün $\theta$ değerlerinin kümesi $\Lambda$ olsun. Her $\eta > 0$ için $\{ \theta : |S_\theta| < \eta \}$ kümesi açıktır, bu yüzden $\Lambda$ bir Borel kümesidir. $k$ düzeyindeki $4^k$ karenin sol alt köşelerinin kümesi $D_k$ olsun. $F$ kümesinin böyle bir karedeki kısmı, $d \in D_k$ olmak üzere $d + 4^{-k} F$ kümesidir. Bunun izdüşümü $p_\theta(d) + 4^{-k} S_\theta$ kümesidir; buna $S_\theta$ kümesinin *$k$ düzeyinde bir parçası* deriz. $D_k$ kümesinin herhangi iki noktası arasındaki uzaklık en çok $\sqrt2$ olur.

*Adım 1: aynı düzeydeki parçalar sıfır ölçülü kümelerde örtüşür.* $S_\theta$ kümesi, $k$ düzeyindeki $4^k$ parçasının birleşimidir ve her birinin ölçüsü $4^{-k} |S_\theta|$ olur. Bu ölçülerin toplamı $|S_\theta|$ olur. Bu yüzden farklı iki parçanın kesişimi sıfır ölçülü bir kümedir.

*Adım 2: $\theta \in \Lambda$ için $1$ düzeyindeki dört parçadan ikisi kesişir.* Bu parçaların ayrık olduğunu varsayalım ve aralarından ikisi arasındaki en küçük uzaklık $\delta > 0$ olsun. $k$ düzeyindeki iki parça, bir $l < k$ düzeyindeki bir parçanın farklı iki alt parçasında bulunur, bu yüzden aralarındaki uzaklık en az $4^{-l} \delta \ge 4^{1-k} \delta$ olur. $t \in S_\theta$ olsun ve $t$ noktasını içeren $k$ düzeyindeki parça $J$ olsun. $\max J$ noktasının sağındaki $4^{1-k} \delta$ uzunluğundaki açık aralık $S_\theta$ kümesinin hiçbir noktasını içermez. Bu aralık, $t$ çevresindeki $(\sqrt2 + 4\delta) 4^{-k}$ yarıçaplı aralığın içindedir ve bu aralıktaki payı $k$'ye bağlı değildir. Bu yüzden $t$, $S_\theta$ kümesinin bir yoğunluk noktası değildir. Bu, her $t \in S_\theta$ için geçerlidir ve @thm:ldiff-density gereğince $|S_\theta| = 0$ olur. Bu, $\theta \in \Lambda$ olmasıyla çelişir.

*Adım 3: neredeyse eşit olan parçalar.* $\varepsilon \in (0, 1)$ için şu kümeyi tanımlayalım:
$$ V_\varepsilon = \big\{ \theta \in \mathbb{R} : |p_\theta(d - d')| \le \varepsilon 4^{-k} \text{, şu türden en az bir seçim için: } k \ge 1 \text{ ve } d \ne d' \text{, ikisi de şu kümede: } D_k \big\} . $$
Bu, kapalı kümelerin sayılabilir bir birleşimidir. $\Lambda \setminus V_\varepsilon$ kümesinin sıfır ölçülü olduğunu gösterelim.

$\theta \in \Lambda$ olsun. Adım 2 gereğince $1$ düzeyindeki farklı iki karede $p_\theta(x) = p_\theta(x')$ olan $x, x' \in F$ noktaları vardır. $k \ge 1$ için $d, d' \in D_k$, $x$ ve $x'$ noktalarını içeren $k$ düzeyindeki karelerin köşeleri olsun ve $z = d - d'$ olsun. O zaman $|x - d| \le \sqrt2 \cdot 4^{-k}$ ve $|x' - d'| \le \sqrt2 \cdot 4^{-k}$ olur, bu yüzden $|p_\theta(z)| \le 2\sqrt2 \cdot 4^{-k}$ olur. $1$ düzeyindeki farklı iki kare arasındaki uzaklık en az $\frac12$ olduğundan $|z| \ge \frac12$ olur.

$\alpha \mapsto p_\alpha(z)$ fonksiyonu, kaydırılmış bir kosinüsün $|z|$ katıdır. Bu fonksiyonun $\theta$ değerine en yakın sıfırı $\theta_1$ olsun. O zaman $|\theta - \theta_1| \le \frac\pi2$ ve $|z| \, |\sin(\theta - \theta_1)| \le 2\sqrt2 \cdot 4^{-k}$ olur. $|\sin s| \ge \frac2\pi |s|$ eşitsizliği $|s| \le \frac\pi2$ için geçerli olduğundan, buradan $|\theta - \theta_1| \le 2\sqrt2 \, \pi \, 4^{-k} < 9 \cdot 4^{-k}$ elde edilir. $|\alpha - \theta_1| \le \frac{\varepsilon}{\sqrt2} 4^{-k}$ için $|p_\alpha(z)| \le |z| \, |\alpha - \theta_1| \le \varepsilon 4^{-k}$ ve dolayısıyla $\alpha \in V_\varepsilon$ olur.

Demek ki her $k$ için $\theta$ çevresindeki $10 \cdot 4^{-k}$ yarıçaplı aralık, $V_\varepsilon$ içinde $\sqrt2 \, \varepsilon 4^{-k}$ uzunluğunda bir aralık içerir. Buna göre hiçbir $\theta \in \Lambda$ noktası $\mathbb{R} \setminus V_\varepsilon$ kümesinin bir yoğunluk noktası değildir. @thm:ldiff-density gereğince $|\Lambda \setminus V_\varepsilon| = 0$ olur.

*Adım 4: ispatın sonu.* Adım 3 gereğince hemen her $\theta \in \Lambda$, bütün $i \ge 2$ için $V_{1/i}$ kümesindedir. Böyle bir $\theta$ bulunduğunu varsayalım. Her $i$ için öyle bir $k$ ve $D_k$ kümesinde öyle $d \ne d'$ elde ederiz ki $\tau_i = 4^k p_\theta(d - d')$ sayısı $|\tau_i| \le \frac1i$ eşitsizliğini sağlar. Adım 1 gereğince $d$ ve $d'$ köşelerine ait parçalar sıfır ölçülü bir kümede örtüşür. $-p_\theta(d')$ kadar kaydırın ve $4^k$ ile çarpın. Sonuç $|S_\theta \cap (S_\theta + \tau_i)| = 0$ olur. Öte yandan her $W \supset S_\theta$ açık kümesi için, büyük $i$ değerlerinde $S_\theta + \tau_i \subset W$ ve bu durumda $|S_\theta \cap (S_\theta + \tau_i)| \ge 2 |S_\theta| - |W|$ olur. $|W|$ değeri $|S_\theta|$ değerine istediğimiz kadar yakın olabildiğinden, bu sayı büyük $i$ değerleri için pozitiftir. Bu çelişki $|\Lambda| = 0$ olduğunu gösterir.
:::

@ex:rcfb-shadow, $F$ kümesinin tamamen doğrultulamaz olduğunun ikinci bir ispatını verir. $F$ kümesinin doğrultulabilir bir parçası pozitif uzunluklu olsaydı, $[0, \pi)$ içinde en çok bir yönde izdüşüm sıfır ölçülü olurdu; oysa $F$ için en az iki böyle yön vardır: $0$ ve $\frac\pi4$.

@fig:rcfb-corner, $F$ kümesinin neden teğeti olmadığını gösterir. $k$ düzeyindeki bir karenin dört köşesi $F$ kümesine aittir. Karenin kenarı $4^{-k}$ uzunluğundadır ve kare her yönde en az bu genişliktedir. Bu yüzden her doğrunun dört köşeden birine uzaklığı en az $\frac12 4^{-k}$ olur.

Bu, noktalar hakkında bir önermedir; bize ise uzunluklar hakkında bir önerme gerekir. $x \in F$ olsun, $T$, $0$ noktasından geçen bir doğru olsun ve $Q$, $x$ noktasını içeren $k$ düzeyindeki kare olsun. $Q$ karesinin bir köşesinin $x + T$ doğrusuna uzaklığı en az $\frac12 4^{-k}$ olur. Bu köşedeki $k + 2$ düzeyindeki karenin çapı $\sqrt2 \cdot 4^{-k-2} < 0.09 \cdot 4^{-k}$ olur ve $F$ kümesinin bu karedeki kısmının uzunluğu $4^{-k-2} \, \mathcal{H}^1(F)$ olur. $r = 4^{-k}$ alalım. O zaman $\eta_{x,r}(F)$ büyütmesinin aşağıdaki kompakt kümedeki uzunluğu en az $\frac{1}{16} \mathcal{H}^1(F)$ olur:
$$ \big\{ w : |w| \le \sqrt2 , \ |P_{T^\perp} w| \ge 0.4 \big\} . $$
Bu, her $k$ için geçerlidir ve bu küme $T$ doğrusunu kesmez. $T$, $x$ noktasındaki yaklaşık teğet doğru olsaydı, bu uzunluklar @prop:hcov-weak-limits gereğince $0$'a yakınsardı. Demek ki $F$ kümesinin hiçbir noktasında yaklaşık teğet doğrusu yoktur.

::: figure fig:rcfb-corner {fig=n20-rcfb-corner width=0.6}
$k$ düzeyinde bir kare, içinde $F$ kümesinin sonraki iki aşaması ve bir doğru. Doğrunun çevresindeki yarı genişliği $\frac12 4^{-k}$ olan şeridin içi, dört köşenin hepsini birden içeremez. Resim her $k$ için aynıdır.
:::

## İzdüşüm teoremi

Sıradaki teorem ispatsız ifade edilmiştir ve sonraki hiçbir ispat onu kullanmaz. “Hemen her düzlem” sözü, $\mathbf{G}(n, m)$ üzerindeki, dönmeler altında değişmez olan ölçüye göredir. Bu ölçü, $n = 2$ ve $m = 1$ için açılar üzerindeki $d\theta$ ölçüsüdür.

::: theorem thm:rcfb-besicovitch-federer (Besicovitch-Federer izdüşüm teoremi)
$1 \le m < n$ olsun ve $E \subset \mathbb{R}^n$, $\mathcal{H}^m(E) < \infty$ olan ölçülebilir bir küme olsun. $E$ kümesi ancak ve ancak hemen her $T \in \mathbf{G}(n, m)$ için $P_T(E)$, $T$ düzleminin sıfır ölçülü bir kümesi ise tamamen $m$-doğrultulamazdır.
:::

Bu teoremin, yani **Besicovitch-Federer izdüşüm teoremi**nin (Besicovitch-Federer projection theorem) bir ispatı [@mattila1995, Bölüm 18] içinde bulunur. $n = 2$ için teoremin bir yarısı @ex:rcfb-shadow örneğidir: $E$ kümesinin bir Lipschitz eğrisi üzerindeki pozitif uzunluklu bir parçasının izdüşümü en çok bir yönde sıfır ölçülüdür. Öbür yarı zor olandır ve onu $F$ kümesi için ispatladık.

::: check chk:rcfb-unrectifiable
1. $E = F \cup ([0, 1] \times \{0\})$ kümesinin ayrışımında $R$ ve $U$ hangi kümelerdir?
2. Tamamen doğrultulamaz bir kümenin bir alt kümesi, ölçülebilir ise, tamamen doğrultulamaz mıdır?
3. $F$ kümesinin $\arctan 2$ yönündeki izdüşümü pozitif uzunlukludur. Bu neden teoremle çelişmez?
:::
