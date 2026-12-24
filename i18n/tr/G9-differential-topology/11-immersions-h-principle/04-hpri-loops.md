---
title: Ortalaması verilmiş ilmekler
source: content/G9-differential-topology/11-immersions-h-principle/04-hpri-loops.md
source_hash: "b449b956"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir türevin bir $\Omega$ kümesinde kalmak zorunda olduğunu, bizim de onun ortalamada $\Omega$ dışındaki bir $g$ vektörü gibi görünmesini istediğimizi varsayalım. O zaman $\Omega$ içinde ortalaması $g$ olan bir ilmeğe ihtiyacımız vardır. Böyle bir ilmek ne zaman vardır ve parametrelere pürüzsüz biçimde bağlı olabilir mi?

## Bir ilmeğin ortalaması

$\mathbb{R}^n$ içinde bir *ilmek*, $\gamma(s + 1) = \gamma(s)$ koşulunu sağlayan sürekli bir $\gamma \colon \mathbb{R} \to \mathbb{R}^n$ dönüşümüdür. İlmek $\gamma(0)$ noktasında başlar ve *ortalaması* $\overline{\gamma} = \int_0^1 \gamma(s) \, ds$ olarak tanımlanır. Bir $S \subseteq \mathbb{R}^n$ kümesinin dışbükey örtüsünü $\operatorname{conv} S$ ile gösteririz.

Açık bir $\Omega$ kümesindeki bir ilmeğin ortalaması $\operatorname{conv} \Omega$ içindedir. Aksi hâlde bir hiperdüzlem onu açık dışbükey $\operatorname{conv} \Omega$ kümesinden ayırır. Yani öyle bir doğrusal $\ell$ fonksiyonu vardır ki bütün $w \in \operatorname{conv} \Omega$ için $\ell(\overline{\gamma}) \geq \ell(w)$ olur ve küme açık olduğundan burada $>$ geçerlidir. O zaman $\ell(\overline{\gamma}) - \ell(\gamma(s)) > 0$ ifadesinin $[0, 1]$ üzerindeki integrali pozitiftir, ama bu integral $0$'dır. Bir ilmek ayrıca $\Omega$ kümesinin bir bileşeninde kalır. Bu kısmın sonucu, başka hiçbir koşulun olmadığıdır.

::: example ex:hpri-line-complement (Bir doğrunun çevresinde)
$\Omega \subset \mathbb{R}^3$ üçüncü eksenin tümleyeni olsun. Şu ilmek
$$ \gamma(s) = (\cos 2\pi s, \ \sin 2\pi s, \ 5 \cos 2\pi s) $$
$\Omega$ içindedir, çünkü ilk iki koordinat birim çember üzerindedir. İlmek $(1, 0, 5)$ noktasında başlar ve ortalaması $\mathbf{0}$, yani eksenin bir noktasıdır. $\Omega$ kümesinin dışbükey örtüsü $\mathbb{R}^3$'tür. Aşağıdaki lemma gereğince $\mathbb{R}^3$'ün her noktası, $\Omega$ içinde $(1, 0, 5)$ noktasından başlayan bir ilmeğin ortalamasıdır.

$\mathbb{R}^3$ içinde bir düzlemin tümleyeni farklıdır. İki bileşeni vardır ve her biri dışbükeydir. Bu yüzden içindeki hiçbir ilmeğin ortalaması düzlem üzerinde değildir. @fig:hpri-loop, düzlemde delikleri olan bir küme gösteriyor.
:::

::: figure fig:hpri-loop {fig=g9-hpri-loop width=0.95}
Düzlemde iki deliği olan bir $\Omega$ kümesi ve deliklerden birinin içinde bir $g$ noktası. (a) $b$'den başlayıp $\Omega$ kümesinin üç noktasından geçen bir yol; $g$, bu noktaların oluşturduğu üçgenin bir iç noktasıdır. İlmek yol boyunca gider ve geri döner. (b) İlmeğin hızı değiştirilmiştir: kalın parçalar yavaştır. Şimdi ilmeğin ortalaması $g$'dir.
:::

Resim planı gösteriyor. Önce $g$'nin çevresinden dolanan bir ilmek buluruz. Sonra hızını değiştiririz: ilmek bir noktanın yakınında daha çok zaman geçirirse ortalama bu noktaya doğru kayar. $g$, $\operatorname{conv} \gamma(\mathbb{R})$ kümesinin içindeyse (iç noktasıysa) $\gamma$ ilmeği $g$'yi *kuşatır* deriz. Bir ilmek, $g$'yi kuşatan bir ilmeği parça olarak içeriyorsa kendisi de $g$'yi kuşatır. Farklı parametrelere ait ilmeklerin birbirine yapıştırılabilmesinin nedeni budur.

::: example ex:hpri-slow (Hızı değiştirmek)
$\gamma(s) = e^{2\pi i s}$ ilmeği, açık birim diskteki her $g$'yi kuşatır. $0 \leq a < 1$ ve $\varphi(s) = 1 + a \cos 2\pi s$ olsun. Bu, $[0, 1]$ üzerinde integrali $1$ olan pozitif bir yoğunluktur ve şu geçerlidir:
$$ \int_0^1 \gamma \varphi \, ds = \int_0^1 (\cos 2\pi s + i \sin 2\pi s)(1 + a \cos 2\pi s) \, ds = \frac{a}{2} . $$
$F(s) = \int_0^s \varphi$ olsun. $\gamma \circ F^{-1}$ ilmeği aynı noktalardan geçer ve $s = F(\sigma)$ değişken değiştirmesi, ortalamasının $a/2$ olduğunu gösterir. Başka yoğunluklarla diskin bütün diğer noktalarına ulaşırız.
:::

## Lemma

$\Omega \subseteq X \times \mathbb{R}^n$ ve $x \in X$ için $\Omega_x = \{w : (x, w) \in \Omega\}$ kümesi, $x$'teki *dilim* olsun.

::: lemma lem:hpri-loop (Ortalaması verilmiş ilmekler) {lean="none: Mathlib has convex hulls and integrals over an interval, but no lemma on families of loops; the Lean project on the sphere eversion has one outside of Mathlib"}
$X$ sınırı olmayan bir manifold ve $\Omega \subseteq X \times \mathbb{R}^n$ açık olsun. $b, g \colon X \to \mathbb{R}^n$ pürüzsüz dönüşümler olsun. Her $x \in X$ için $b(x) \in \Omega_x$ ve $g(x) \in \operatorname{conv} \Omega_x^b$ olsun; burada $\Omega_x^b$, $\Omega_x$ kümesinin $b(x)$'i içeren bileşenidir. $C \subseteq X$ kapalı olsun ve $C$'nin bir komşuluğunda $g = b$ olsun.

O zaman öyle bir pürüzsüz $\gamma \colon X \times \mathbb{R} \to \mathbb{R}^n$ dönüşümü vardır ki, onu $\gamma_x(s)$ diye yazarsak, her $x$ için şunlar sağlanır:

1. $\gamma_x$, $\Omega_x^b$ içinde bir ilmektir ve $\gamma_x(0) = b(x)$ ile $\overline{\gamma_x} = g(x)$ geçerlidir;
2. $C$'nin bir komşuluğundaki bütün $x$'ler için $\gamma_x$ sabittir ve $b(x)$'e eşittir.
:::

::: proof
*Plan.* Her noktanın yakınında $g(x)$'i kuşatan bir ilmek kurarız (Adım 1). Bir yapıştırma, $X$ üzerinde bir aile verir (Adım 2). Bir hız değişikliği ortalamayı düzeltir (Adım 3). $C$ yakınında ilmekler küçüktür ve en sonda onları büzeriz (Adım 4).

*$C$ yakınında hazırlık.* $V$, $C$'nin açık bir komşuluğu olsun ve $V$ üzerinde $g = b$ olsun. $C$'nin kapalı bir $C' \subseteq V$ komşuluğunu seçin.

*Adım 1, bir noktanın yakınında.* $x_0 \in X$ olsun. $x_0$'ın açık bir $U$ komşuluğunu ve pürüzsüz bir $\Gamma \colon U \times [0, 1] \times \mathbb{R} \to \mathbb{R}^n$ dönüşümünü öyle kurarız ki $\Gamma_x^\tau = \Gamma(x, \tau, \cdot)$, $\Omega_x^b$ içinde bir ilmek olur ve $\mathbb{Z}$ yakınında $b(x)$'e eşittir. $\Gamma_x^0$ ilmeği sabittir ve $\Gamma_x^1$, $g(x)$'i kuşatır.

$\Omega_{x_0}^b$ açık olduğundan dışbükey örtüsü de açıktır. Bu yüzden örtü, merkezi $g(x_0)$ olan küçük bir küp içerir. Küpün her köşesi, $\Omega_{x_0}^b$ kümesinin sonlu sayıda noktasının bir dışbükey bileşimidir. $q_1, \dots, q_r$ bu noktaların hepsi olsun. O zaman $g(x_0)$, $\operatorname{conv}\{q_1, \dots, q_r\}$ kümesinin içindedir (iç noktasıdır). $\Omega_{x_0}^b$ kümesi açık ve bağlantılıdır, bu yüzden içindeki bir çokgen çizgi $b(x_0)$'dan başlayıp $q_1, \dots, q_r$ noktalarından geçer. @eq:pou-step ile verilen $h$ basamağını kullanarak her köşede pürüzsüz biçimde durursak, çokgen çizgi pürüzsüz bir $\kappa \colon [0, 1] \to \Omega_{x_0}^b$ yoluna dönüşür. $\beta \colon \mathbb{R} \to [0, 1]$ pürüzsüz, $1$ periyotlu, $\mathbb{Z}$ yakınında $0$'a eşit ve $\beta(1/2) = 1$ olan bir fonksiyon olsun. Şunu tanımlayalım:
$$ \Gamma_x^\tau(s) = \kappa(\tau \beta(s)) + b(x) - b(x_0) . $$ {#eq:hpri-there-and-back}
$x = x_0$ ve $\tau = 1$ için bu ilmek $\kappa$ boyunca gider ve geri döner. $\kappa(\tau\beta(s))$ değerlerinin kümesi kompakttır ve $\Omega$ açıktır. Bu yüzden küçük bir $U$ komşuluğundaki $x$'ler için $\Gamma_x^\tau$ ilmeğinin bütün değerleri $\Omega_x$ içindedir. Bu değerler $\Omega_x^b$ içindedir, çünkü $\tau$'yu $0$'a kadar azaltmak onları $b(x)$'e bağlar. $\Gamma_x^1$ ilmeği $q_i + b(x) - b(x_0)$ noktalarından geçer ve $x_0$'a yakın $x$'ler için $g(x)$, bu noktaların dışbükey örtüsünün içindedir (iç noktasıdır).

$U$'yu şöyle seçeriz. $x_0 \notin V$ ise $U \cap C' = \varnothing$ olsun. $x_0 \in V$ ise $U \subseteq V$ olsun. Bu durumda $g(x_0) = b(x_0)$ olur ve $\kappa$'yı $b(x_0)$ çevresindeki küçük bir yuvarın içinde alırız. O zaman küçük bir $U$ için bütün $\Gamma_x^\tau$ ilmekleri, merkezi $b(x)$ olan ve $\Omega_x$ tarafından içerilen bir yuvarın içindedir. Bu ilmeklere *küçük* deriz.

*Adım 2, $X$ üzerinde bir aile.* Adım 1'deki $U$ komşulukları $X$'i örter. $(\psi_i)$, bu örtüye bağlı pürüzsüz bir [[smooth-partition-of-unity|birimin ayrışımı]] olsun. Destekler yerel sonludur, bu yüzden yalnızca sayılabilir sayıda $\psi_i$ $0$'dan farklıdır ve onları $i = 1, 2, \dots$ ile numaralarız. $W_i = \{x : \psi_i(x) = \max_j \psi_j(x)\}$ kümeleri kapalıdır, $X$'i örter ve $W_i$ üzerinde $\psi_i > 0$ olur. @prop:pou-cutoff gereğince, $W_i$ üzerinde $\chi_i = 1$ olan ve desteği açık $\{\psi_i > 0\} \subseteq U_i$ kümesinde bulunan pürüzsüz $\chi_i \colon X \to [0, 1]$ fonksiyonları vardır. Bunların destekleri de yerel sonludur. $\Gamma_{i,x}^\tau$, $U_i$ üzerindeki ilmekler olsun. $\gamma_x(0) = b(x)$ alalım ve şunu tanımlayalım:
$$ \gamma_x(s) = \Gamma_{i,x}^{\chi_i(x)}(2^i s - 1) \qquad \text{şu durumda: } 2^{-i} \leq s \leq 2^{1 - i} \text{ ve } x \in U_i , $$ {#eq:hpri-concatenation}
$x \notin U_i$ ise bu $s$ değerleri için $\gamma_x(s) = b(x)$ olsun. Böylece $\gamma_x$ ilmeği önce bekler, sonra sonsuz sayıda ilmek boyunca ilerler; bunların yalnızca sonlu sayıda olanı sabit değildir. İlmeği $1$ periyoduyla genişletin. Bütün parçalar uçlarının yakınında $b(x)$'tir. $X$'in bir noktasının bir komşuluğunda yalnızca sonlu sayıda $\chi_i$ $0$'dan farklıdır, bu yüzden orada $0 \leq s \leq \varepsilon$ için $\gamma_x(s) = b(x)$ olur. Demek ki $\gamma$ pürüzsüzdür. $x \in W_i$ ise $\chi_i(x) = 1$ olur ve $\gamma_x$, $\Gamma_{i,x}^1$ ilmeğini içerir. Bu yüzden $\gamma_x$, $g(x)$'i kuşatır.

*Adım 3, doğru ortalama.* $s$'ye göre $1$ periyotlu, pürüzsüz ve şu koşulları sağlayan bir $\varphi \colon X \times \mathbb{R} \to (0, \infty)$ fonksiyonu arıyoruz:
$$ \int_0^1 \varphi_x(s) \, ds = 1 \quad \text{ve} \quad \int_0^1 \gamma_x(s) \varphi_x(s) \, ds = g(x) \qquad \text{her nokta için: } x . $$ {#eq:hpri-density}
Böyle bir fonksiyonumuz olduğunu varsayalım. $F_x(s) = \int_0^s \varphi_x$ olsun. O zaman $(x, s) \mapsto (x, F_x(s))$, $X \times \mathbb{R}$'nin bir difeomorfizmasıdır ve $F_x(s + 1) = F_x(s) + 1$ ile $F_x(0) = 0$ geçerlidir. $\gamma_x$ yerine $\gamma_x \circ F_x^{-1}$ alın. Bu, aynı noktalardan geçen ve aynı başlangıcı olan bir ilmektir ve ortalaması $\int_0^1 \gamma_x \varphi_x = g(x)$ olur.

*Bir $x_0$ noktasının yakınında yoğunluk.* Adım 1'deki gibi, $g(x_0)$ noktası $\gamma_{x_0}(s_i)$ noktalarının dışbükey örtüsünün içinde (iç noktası) olacak şekilde sonlu sayıda $s_1, \dots, s_r$ sayısı vardır. Her $i$ için $1$ periyotlu, $\int_0^1 \varphi_i = 1$ koşulunu sağlayan ve kütlesinin hemen hemen tamamı $s_i$ yakınında olan pürüzsüz bir $\varphi_i > 0$ yoğunluğu alın. $z_i(x) = \int_0^1 \gamma_x \varphi_i$ olsun. Kütleler yeterince yoğunlaşmışsa $g(x_0)$ hâlâ $\operatorname{conv}\{z_1(x_0), \dots, z_r(x_0)\}$ kümesinin içindedir (iç noktasıdır). $x_0$ yakınında $\sum \lambda_i = 1$ ve $\sum \lambda_i z_i = g$ koşullarını sağlayan pürüzsüz $\lambda_i > 0$ fonksiyonlarına ihtiyacımız var. O zaman $\varphi_x = \sum \lambda_i(x) \varphi_i$, @eq:hpri-density ile verilen özellikleri taşır.

$x_0$'da böyle sayılar vardır. $e$, $z_i(x_0)$ noktalarının ortalaması olsun. Küçük $\varepsilon > 0$ için $g(x_0) + \varepsilon (g(x_0) - e)$ noktası hâlâ örtünün içindedir. Bu yüzden $g(x_0)$, bu noktanın $\frac{1}{1 + \varepsilon}$ katı artı $\frac{\varepsilon}{1 + \varepsilon} e$'dir ve bu bileşimin bütün $\lambda_i^0$ ağırlıkları pozitiftir. Şimdi $L(x)$, $r$ sütunu $(z_i(x), 1) \in \mathbb{R}^{n+1}$ olan matris olsun. $z_i(x_0)$ noktaları bir hiperdüzlemin içinde değildir, bu yüzden $L(x_0)$'ın rankı $n + 1$'dir ve $x_0$'a yakın $x$'ler için $L(x)L(x)^{\mathsf{T}}$ tersinirdir. Şu vektör
$$ \lambda(x) = \lambda^0 + L(x)^{\mathsf{T}} \bigl( L(x) L(x)^{\mathsf{T}} \bigr)^{-1} \Bigl( \bigl( g(x), 1 \bigr) - L(x) \lambda^0 \Bigr) $$ {#eq:hpri-weights}
$x$'e göre pürüzsüzdür, $L(x)\lambda(x) = (g(x), 1)$ denklemini çözer ve $\lambda(x_0) = \lambda^0$ olur. Bu yüzden elemanları $x_0$ yakınında pozitiftir.

*$X$ üzerinde yoğunluk.* @eq:hpri-density ile verilen koşullar ve $\varphi_x > 0$ koşulu dışbükeydir: iki yoğunluk bunları $x$'te sağlıyorsa bu yoğunlukların her dışbükey bileşimi de sağlar. Bu yüzden yerel yoğunlukları $X$ üzerinde pürüzsüz bir birimin ayrışımıyla yapıştırırız.

*Adım 4, $C$ yakınında.* $C'$ ile kesişen $U_i$ komşulukları $V$ içindedir. Bu yüzden $x \in C'$ için $\gamma_x$ ilmeğinin bütün parçaları küçük ilmeklerdir ve $\gamma_x$ ilmeğinin her noktası, $\Omega_x$ içinde merkezi $b(x)$ olan bir yuvarda bulunur. $\theta \colon X \to [0, 1]$ pürüzsüz, $C$ yakınında $1$'e eşit ve desteği $C'$ kümesinin içinde (iç noktalarının kümesinde) olan bir fonksiyon olsun. $\gamma_x$ yerine $b(x) + (1 - \theta(x)) (\gamma_x - b(x))$ alın. $x \notin C'$ için hiçbir şey değişmez. $x \in C'$ için yeni ilmek yuvarların içinde, dolayısıyla $\Omega_x^b$ içinde kalır. Ortalaması $b(x) + (1 - \theta(x))(g(x) - b(x)) = b(x) = g(x)$ olur. $C$ yakınında ilmek sabittir.
:::

Dışbükey koşulların rolüne bakın. Adım 2'de ilmeklerin dışbükey bileşimlerini alamadık, çünkü $\Omega_x$ dışbükey değildir. Bu yüzden ilmekleri art arda dizdik. Adım 3'te ilmekler sabit tutulur ve yalnızca hız değişir; orada ortalama almaya izin vardır.

::: check chk:hpri-loops
1. $\Omega = \mathbb{C} \setminus \{0\}$ içinde $1$'den başlayan ve ortalaması $10$ olan bir ilmek var mıdır? Bir tane verin.
2. $\Omega = \{w \in \mathbb{R}^2 : |w| > 1\}$ olsun. Hangi noktalar $\Omega$ içindeki ilmeklerin ortalamasıdır?
3. Adım 2'de @eq:hpri-concatenation ile verilen ilmek neden yalnızca $\Gamma_{i,x}^1$ ilmeklerini değil de $\chi_i(x)$ sayılarını da kullanır?
:::
