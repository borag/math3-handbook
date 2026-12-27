---
title: Bir kübik denklemi çözmek
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/03-dsun-solving.md
source_hash: "f4f6bbe1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T2'de $y^2 + 26 = x^3$ denklemi şu Thue denklemine götürdü:
$$ s^3 - 9st^2 - 2t^3 = 1 $$ {#eq:dsun-index-eq}
(@eq:idfn-thue). T2 orada durdu. Şimdi @eq:dsun-index-eq denklemini tamamen çözüyoruz. İspatsız kullandığımız tek olgu, Matveev'in ifade edilmiş teoremidir (@thm:dbak-matveev).

## Cisim

$\theta$, $f = t^3 - 9t - 2$ polinomunun bir kökü ve $K = \mathbb{Q}(\theta)$ olsun (@eq:idfn-theta). $\theta_1 = -2.88202\ldots$, $\theta_2 = -0.22346\ldots$ ve $\theta_3 = 3.10548\ldots$ kökleri gerçektir. Bu yüzden $K$ tümüyle gerçektir ve $r = 2$ temel birimi vardır. $f$'nin diskriminantı $-4(-9)^3 - 27 \cdot 2^2 = 2808 = 2^3 \cdot 3^3 \cdot 13$ sayısıdır. Bu sayı bir kare değildir, bu yüzden $f$'nin parçalanma cismi $K'$'nın derecesi $6$'dır ve bu cisim gerçektir.

*Tam sayılar halkası $\mathbb{Z}[\theta]$'dır.* @thm:nrmd-index gereğince $[\mathcal{O}_K : \mathbb{Z}[\theta]]$ indeksinin karesi $2808$'i böler, bu yüzden indeks $6$'yı böler. İndeks $3$'e bölünmez, çünkü $f(t - 1) = t^3 - 3t^2 - 6t + 6$, $3$'te bir Eisenstein polinomudur (@lem:nrmd-eisenstein). İndeks $2$'ye bölünseydi, $a, b, c \in \{0, 1\}$ hepsi birden $0$ olmamak üzere, yedi $(a + b\theta + c\theta^2)/2$ sayısından biri cebirsel tam sayı olurdu. Karakteristik polinomları, hiçbirinin cebirsel tam sayı olmadığını gösterir. Demek ki $\mathcal{O}_K = \mathbb{Z}[\theta]$ ve $d_K = 2808$.

## İki temel birim

Bir arama, normu $1$ olan $\varepsilon_1 = 1 + 9\theta - 3\theta^2$ ve $\varepsilon_2 = 1 + 4\theta - 2\theta^2$ birimlerini bulur. Bunların logaritmik vektörleri (@def:unth-log) $v_1 = (3.90915, 0.14925, -4.05840)$ ve $v_2 = (3.30101, -5.07021, 1.76919)$ vektörleridir; $\lvert v_1\rvert^2 = 31.774$ ve $\lvert v_2\rvert^2 = 39.734$ olur.

::: example ex:dsun-units (Birimler temeldir)
$K$'nin her birimi $a, b \in \mathbb{Z}$ olmak üzere $\pm\varepsilon_1^a\varepsilon_2^b$ biçimindedir ve regülatör $R_K = 20.3128560863137\ldots$ sayısıdır.

Birincisi, eksiksiz bir arama $\lvert\operatorname{Log}_K(\varepsilon)\rvert^2 \leq 45$ olan bütün $\varepsilon$ birimlerini listeler. Koordinatların toplamı $0$ olduğundan her koordinat $l_i^2 \leq \frac23 \cdot 45 = 30$ eşitsizliğini sağlar, bu yüzden $\lvert\sigma_i(\varepsilon)\rvert \leq e^{\sqrt{30}} < 240$. Bu, $\varepsilon = x_0 + x_1\theta + x_2\theta^2$ yazılışındaki $x_i$ tam sayılarını sınırlar ve kutuda yapılan bir arama yalnızca on birim bulur: $\pm1$, $\pm\varepsilon_1^{\pm1}$ ve $\pm\varepsilon_2^{\pm1}$.

İkincisi, $v_1$ ve $v_2$'nin kafesi $\Lambda'$ olsun. $s$ ve $t$ yuvarlanarak görülür ki $H$ düzleminin her $w = sv_1 + tv_2$ noktasına en çok $\frac12(\lvert v_1\rvert + \lvert v_2\rvert) = 5.97$ uzaklıkta bir $\Lambda'$ noktası vardır. $w \notin \Lambda'$ bir birimin vektörü ise fark, uzunluğunun karesi en çok $5.97^2 < 35.7$ olan ve listede bulunmayan bir birime aittir; bu bir çelişkidir. $K$ gerçek olduğundan birim kökler $\pm1$'dir ve $R_K$, satırları $v_1$, $v_2$ olan matrisin bir $2 \times 2$ minörüdür (@def:unth-regulator).
:::

@fig:dsun-units kafesi gösteriyor.

::: figure fig:dsun-units {fig=t8-dsun-units width=0.8}
$\lvert a\rvert, \lvert b\rvert \leq 3$ için $\varepsilon_1^a\varepsilon_2^b$ birimlerinin logaritmik vektörleri, ilk iki koordinatla çizilen $H$ düzleminde. @eq:dsun-index-eq denkleminin bir çözümünün $0$'a yakın bir $\beta_{i_0}$ eşleniği ve büyüklüğü en az $1.659$ olan iki eşleniği vardır. Bu yüzden vektörü boyalı üç dilimden birinde yer alır. $0$ noktası $(1, 0)$ çözümüdür.
:::

## Doğrusal form

$(s, t)$, $t \neq 0$ olan bir çözüm olsun. $\beta_i = s - t\theta_i$ koyalım; böylece $\beta_1\beta_2\beta_3 = 1$ olur ve @ex:dsun-units gereğince $\beta = s - t\theta = \pm\varepsilon_1^a\varepsilon_2^b$ olur. $\lvert\beta_{i_0}\rvert$ en küçükleri ve $\{i_0, j, k\} = \{1, 2, 3\}$ olsun. @prop:dsun-to-logarithms önermesini mutlak değerlerle ve açık sabitlerle izliyoruz.

*Büyüklükler.* İki kök arasındaki en küçük boşluk $g = \lvert\theta_1 - \theta_2\rvert = 2.65856$ sayısıdır. $\lvert\beta_{i_0}\rvert \leq 1$ olduğundan $l \neq i_0$ için $\lvert\beta_l\rvert \geq g\lvert t\rvert - 1 \geq 1.659$ elde ederiz. Bu yüzden $\lvert\beta_{i_0}\rvert \leq 1/1.659^2 < 0.364$. $L = -\log\lvert\beta_{i_0}\rvert > 0$ koyalım. Öbür iki logaritma pozitiftir ve toplamları $L$'dir. Demek ki üçü de mutlak değerce en çok $L$'dir.

*Üsler.* $(\log\lvert\beta_1\rvert, \log\lvert\beta_2\rvert, \log\lvert\beta_3\rvert)$ vektörü $av_1 + bv_2$'ye eşittir. İki koordinat ve bir ters matris $\lvert a\rvert \leq \mu_aL$ ve $\lvert b\rvert \leq \mu_bL$ verir; burada $\mu_a = 0.249606$ ve $\mu_b = 0.199794$, üç ters matristeki mutlak değerlerin en küçük satır toplamlarıdır.

*Küçük sayı.* @eq:dsun-gamma gereğince, $i = i_0$ alınırsa, şu sayı
$$ \Gamma = \delta\frac{\beta_j}{\beta_k} - 1 = \frac{(\theta_j - \theta_k)\beta_{i_0}}{(\theta_{i_0} - \theta_j)\beta_k}, \qquad \delta = \frac{\theta_{i_0} - \theta_k}{\theta_{i_0} - \theta_j}, $$
$0$ değildir ve $\lvert\Gamma\rvert \leq K_0e^{-L}$ olur; burada $K_0 = 1.35790$, $\lvert\theta_j - \theta_k\rvert/(\lvert\theta_{i_0} - \theta_j\rvert(g - 1))$ ifadesinin indislerin altı sıralanışı üzerindeki maksimumudur. Bu yüzden $\lvert\Gamma\rvert < \frac12$. O hâlde $\delta\beta_j/\beta_k > 0$ olur, $\beta$'nın işaretleri bölümde sadeleşir ve şu form
$$ \Lambda = a\log\alpha_1 + b\log\alpha_2 + \log\alpha_3, \qquad \alpha_1 = \Bigl\lvert\frac{\sigma_j(\varepsilon_1)}{\sigma_k(\varepsilon_1)}\Bigr\rvert,\ \alpha_2 = \Bigl\lvert\frac{\sigma_j(\varepsilon_2)}{\sigma_k(\varepsilon_2)}\Bigr\rvert,\ \alpha_3 = \lvert\delta\rvert , $$ {#eq:dsun-cubic-form}
$\lvert\Lambda\rvert \leq 2\lvert\Gamma\rvert < 2K_0e^{-L}$ eşitsizliğini sağlar.

## İlk sınır

Bütün $\alpha_l$'ler, derecesi $d = 6$ olan gerçek $K'$ cisminin pozitif sayılarıdır. Derecesi $3$ olan bir $\varepsilon$ birimi için yükseklik $h(\varepsilon) = \frac16\lVert\operatorname{Log}_K(\varepsilon)\rVert_1$ olur ve $h(\alpha_1) \leq 2h(\varepsilon_1)$ (@prop:dbak-height-rules). Bu yüzden $A_1 = 2\lVert v_1\rVert_1 = 16.2336$, $A_2 = 2\lVert v_2\rVert_1 = 20.2808$ ve $A_3 = 6 \cdot 2(2h(\theta) + \log2) = 25.8511$ alabiliriz; burada $h(\theta) = \frac13\log\lvert\theta_1\theta_3\rvert = 0.730554$. Bunlar ayrıca en az $\lvert\log\alpha_l\rvert$ kadardır. $B = \max(\lvert a\rvert, \lvert b\rvert, 1)$ olsun. @thm:dbak-matveev, $n = 3$ ile şunu verir:
$$ \log\lvert\Gamma\rvert > -1.4 \cdot 30^6 \cdot 3^{4.5} \cdot 6^2(1 + \log6)(1 + \log B)A_1A_2A_3 = -1.22479 \cdot 10^{17}(1 + \log B) . $$
Ama $\mu = \max(\mu_a, \mu_b)$ olmak üzere $\log\lvert\Gamma\rvert \leq \log K_0 - L \leq \log K_0 - B/\mu$ olur. Bu, $B \geq 2 \cdot 10^{18}$ için bir çelişkidir. Dolayısıyla $\lvert a\rvert, \lvert b\rvert < 2 \cdot 10^{18}$.

## İki indirgeme

@eq:dsun-cubic-form formunu $\log\alpha_2$'ye bölün. $\tau = \log\alpha_1/\log\alpha_2$ ve $\nu = \log\alpha_3/\log\alpha_2$ ile $\lvert a\tau + b + \nu\rvert$, $2K_0e^{-\lvert a\rvert/\mu_a}/\lvert\log\alpha_2\rvert$'den küçüktür, çünkü $L \geq \lvert a\rvert/\mu_a$. Bu, $n = \lvert a\rvert$ ve $\pm\tau$ sayısı ile @eq:dbak-reduction eşitsizliğidir. Aynı şekilde, $\log\alpha_1$'e bölmek $\lvert b\rvert$'yi sınırlar.

$i_0$'ın üç seçiminin her biri için ve $a$ ile $b$ için program, $\tau$'nun $q > 6M$ olan ve $\varepsilon = \lVert\nu q\rVert - M\lVert\tau q\rVert > 0$ koşulunu sağlayan ilk yakınsayan paydasını alır (@lem:dbak-reduction). $M = 2 \cdot 10^{18}$ ile bu $q$'lar $1.4 \cdot 10^{19}$ ile $2.6 \cdot 10^{20}$ arasındadır, $\varepsilon$ ise $0.083$ ile $0.363$ arasındadır. Yeni sınırlar $\lvert a\rvert \leq 12$ ve $\lvert b\rvert \leq 9$ olur. $M = 12$ ile yapılan ikinci tur $434$, $267$, $144$, $749$, $118$ ve $499$ paydalarını kullanır ve $\lvert a\rvert \leq 2$ ve $\lvert b\rvert \leq 1$ verir.

::: algorithm alg:dsun-solve (Üç gerçek kökü olan bir kübik Thue denklemi) {lean="none: an algorithm with interval arithmetic, not a theorem"}
Girdi: tam sayı katsayılı ve üç gerçek köklü, monik, indirgenemez bir kübik $f$ ve $\mathbb{Z}[\theta]$'nın birimlerini işaret farkıyla üreten iki birim. Çıktı: $\operatorname{N}(s - t\theta) = 1$ denkleminin bütün tam sayı çözümleri.

1. Kökleri ve $\mu_a$, $\mu_b$, $A_1$, $A_2$, $A_3$ sayılarını aralık aritmetiğiyle hesaplayın. $T_0 \geq 0$ ve $K_0$ sayılarını, $\lvert\Gamma\rvert \leq K_0e^{-L} < \frac12$ ve $L > 0$ eşitsizlikleri $\lvert t\rvert > T_0$ olan bütün çözümler için sağlanacak şekilde seçin. Yukarıda $T_0 = 0$.
2. İlk $M$ sınırı için $B/\mu < \log K_0 + C(1 + \log B)$ eşitsizliğini çözün.
3. Her $i_0$ için ve $a$ ile $b$ için, sınırı @lem:dbak-reduction ile indirgeyin. Bunu iki kez yapın.
4. Son kutudaki bütün $(a, b)$ için $\pm\varepsilon_1^a\varepsilon_2^b$ sayısını kesin olarak hesaplayın ve normu $1$ olup $\theta^2$ terimi içermeyenleri tutun.
5. $\lvert t\rvert \leq T_0$ olan çözümleri, her $t$ için $s$'ye ilişkin bir kübik denklemden bulup ekleyin.
:::

Bu bölümün programı, uç noktaları paydası $2^{320}$ olan kesin kesirler olan aralıklarla çalışır; bu yaklaşık $96$ ondalık basamak demektir. Program yukarıdaki her eşitsizliği aralıklar üzerinde kontrol eder, bu yüzden hesap bir ispattır. @fig:dsun-pipeline adımları gösteriyor.

::: figure fig:dsun-pipeline {fig=t8-dsun-pipeline width=0.9}
@eq:dsun-index-eq denkleminin çözümünün adımları ve her adımdan sonra $\max(\lvert a\rvert, \lvert b\rvert)$ için sınır.
:::

## Cevap

::: proposition prop:dsun-index-equation (Biricik çözüm) {lean="none: rests on the stated theorem of Matveev and on a computation with intervals"}
@thm:dbak-matveev teoremini varsayalım. $s^3 - 9st^2 - 2t^3 = 1$ denkleminin biricik tam sayı çözümü $(s, t) = (1, 0)$'dır.
:::

::: proof
$t = 0$ için $s^3 = 1$ gerekir, bu yüzden $s = 1$. $t \neq 0$ için sınır ve iki indirgeme $\lvert a\rvert \leq 2$ ve $\lvert b\rvert \leq 1$ verir. Bu kutudaki $30$ tane $\pm\varepsilon_1^a\varepsilon_2^b$ sayısından yalnızca $\pm1$ sayılarında $\theta^2$ terimi yoktur ve bunlar $t = 0$ verir. Demek ki $t \neq 0$ olan bir çözüm yoktur.
:::

*T2'ye dönüş.* T2'deki hesapla birlikte bu, @rem:idfn-all-solutions açıklamasını ispatlar: $y^2 + 26 = x^3$ denkleminin tam sayı çözümleri yalnızca $(3, \pm1)$ ve $(35, \pm207)$'dir. T2'nin kaynak gösterdiği ispat eliptik eğriler kullanır [@gebelpethozimmer1998].

*Tam sayılar halkasının üreteçleri.* $\mathcal{O}_K$'nin bir $\alpha = c + x\theta + y\theta^2$ elemanı, indeksi $1$ olduğunda halkayı üretir, yani $\mathbb{Z}[\alpha] = \mathcal{O}_K$ olur (@def:nrmd-index). $\theta_1 + \theta_2 + \theta_3 = 0$ olduğundan, $\sigma_i(\alpha) - \sigma_j(\alpha) = (\theta_i - \theta_j)(x - y\theta_k)$ eşitliği $\{i, j, k\} = \{1, 2, 3\}$ için geçerlidir. Dolayısıyla @thm:nrmd-index gereğince $\alpha$'nın indeksi $\lvert x^3 - 9xy^2 - 2y^3\rvert$ sayısıdır. Demek ki @prop:dsun-index-equation gereğince $\mathcal{O}_K$'nin üreteçleri, $c \in \mathbb{Z}$ olmak üzere $c \pm \theta$ sayılarıdır ve başka üreteç yoktur: işaret ve öteleme farkıyla $\theta$ biricik üreteçtir.

::: check chk:dsun-solving
1. $\operatorname{N}(\varepsilon_2) = 1$ olduğunu üç $\sigma_i(\varepsilon_2) = 1 + 4\theta_i - 2\theta_i^2$ eşleniğinden kontrol edin.
2. $\lvert\Gamma\rvert < \frac12$ olması neden $\delta\beta_j/\beta_k$'nin pozitif olmasını gerektirir?
3. Son arama kaç $(a, b)$ üs ikilisini ve kaç $\pm\varepsilon_1^a\varepsilon_2^b$ sayısını dener?
:::
