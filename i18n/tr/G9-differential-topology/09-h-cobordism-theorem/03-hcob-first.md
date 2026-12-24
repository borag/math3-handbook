---
title: Birbirini götüren bir çift
source: content/G9-differential-topology/09-h-cobordism-theorem/03-hcob-first.md
source_hash: "79b03362"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir vadi ile yanındaki geçit birlikte yok olabilir. Vadiyi geçide kadar kumla doldurun, zemin yeniden düz bir yamaç olur. Kulplar için, bu bölümde bir şeyi kaldırmamızın tek yolu budur.

::: example ex:hcob-birth (Buluşan iki kritik nokta)
Bir $t$ gerçek sayısı için $u_t(x) = x^3 - 3tx$ olsun. O zaman $u_t'(x) = 3(x^2 - t)$ olur.

- $t = 1$ için $x = -1$ noktasında değeri $2$ olan bir yerel maksimum, $x = 1$ noktasında değeri $-2$ olan bir yerel minimum vardır.
- $t = 0$ için ikisi $x = 0$ noktasında bir araya gelmiştir. Bu kritik nokta yozlaşmıştır.
- $t = -1$ için $u_t' \geq 3$ olur ve hiçbir kritik nokta yoktur.

Şimdi bir kare ekleyin: $\mathbb{R}^2$ üzerinde $f_t(x, y) = x^3 - 3tx + y^2$. $t = 1$ için $(1, 0)$ noktasının indeksi $0$, $(-1, 0)$ noktasının indeksi $1$'dir. @fig:hcob-birth resminin alt satırı $\{ f_1 \leq c \}$ kümelerini gösterir. $c = -3$ için solda, tek bir sınır çizgisi olan bir bölge görürüz. $c = -2$ düzeyinde bir disk, yani bir 0-kulp ortaya çıkar. $c = 2$ düzeyinde bir şerit, yani bir 1-kulp, diski soldaki bölgeye bağlar. Sonuç, $c = -3$ için olan kümeye benzer. Demek ki iki kulp birlikte hiçbir şeyi değiştirmez ve $t = -1$ için ortada yokturlar.
:::

::: figure fig:hcob-birth {fig=g9-hcob-birth width=1.0}
Üst satır: $t = 1$, $t = 0$ ve $t = -1$ için $x^3 - 3tx$ fonksiyonunun grafiği. İki kritik nokta buluşur ve yok olur. Alt satır: $c = -3$, $c = 0$ ve $c = 3$ için $x^3 - 3x + y^2 \leq c$ kümeleri. Önce bir bölge vardır, sonra bir disk gelir, sonra bir şerit ikisini birleştirir.
:::

$f_1$ fonksiyonunun iki kritik noktası arasında gradyanın tek bir çizgisi vardır. Genel durumun koşulu budur. Kulpların dilinde bu çizgi, üst kulbun yapıştırma küresinin alt kulbun kuşak küresiyle kesiştiği bir noktadır.

## Teorem

::: theorem thm:hcob-first-cancellation (Birinci sadeleşme teoremi) {lean="none: Mathlib has no gluing of manifolds along a boundary and no handles"}
$Y$, sınırı kompakt olan bir $n$-manifold, $N$ de $\partial Y$ sınırının bileşenlerinin bir birleşimi olsun. $0 \leq \lambda \leq n - 1$ olmak üzere, $Y$ manifolduna $N$ boyunca bir $\lambda$-kulp $h$ yapıştırın, sonra $Y \cup h$ manifolduna yeni sınır boyunca bir $(\lambda+1)$-kulp $h'$ yapıştırın. $h'$ kulbunun yapıştırma küresi $S$'nin $h$ kulbunun kuşak küresi $B$ ile tek bir noktada kesiştiğini ve iki kürenin orada transversal olduğunu varsayalım. O hâlde şu geçerlidir:
$$ Y \cup h \cup h' \cong Y $$ {#eq:hcob-first}
Bu, $N$'nin $Y$ içinde verilen bir komşuluğunun dışında özdeşlik olan bir difeomorfizmayla sağlanır.
:::

Buna **kulpların sadeleşmesi** (cancellation of handles) deriz. @fig:hcob-field, bunun gradyan benzeri bir $\xi$ alanı için nasıl göründüğünü gösterir. Alttaki kritik nokta $p$'den üstteki $p'$ noktasına çıkan bir akış çizgisi vardır. Bu çizginin yakınında alanı, akış durmadan geçip gidecek şekilde değiştiririz. $p$'den $p'$ noktasına giden ve değiştirilen parçayla bir ilmek oluşturabilecek ikinci bir çizgi yoktur. Bu yüzden bütün çizgiler alttan üste gider ve aradaki manifold bir çarpımdır. Aşağıdaki ispat aynı işi yapıştırma dönüşümleriyle yapar. Üstünlüğü, bütün araçların Bölüm 5 ve 7'de bulunmasıdır.

::: figure fig:hcob-field {fig=g9-hcob-field width=1.0}
İndeksleri $0$ ve $1$ olan iki kritik nokta arasındaki tek akış çizgisinin yakınında gradyan benzeri bir alan. (a) Önce. $p'$ ve $p$ noktaları alanın sıfırlarıdır ve bir çizgi $p$'den $p'$ noktasına gider. (b) Kesikli eğrinin içindeki bir değişiklikten sonra. Alanın sıfırı yoktur ve her çizgi resmi terk eder.
:::

::: proof
*Plan.* $\lambda = 0$ için bu, @ex:hndl-ball-pair örneğidir, çünkü yapıştırma küresinin bir noktası $\partial h$ küresi üzerinde olan bir 1-kulbun öbür noktası $N$ üzerindedir. $\lambda \geq 1$, dolayısıyla $n \geq 2$ olsun ve $k = n - 1 - \lambda$ diyelim. İzotopilerin böyle her çifti, yalnızca $N$ içine gömülü bir yuvara bağlı olan bir normal biçime getirdiğini gösteririz. Disk teoremi böyle bütün yuvarları birbirine taşır. @prop:hndl-standard-pair önermesindeki standart çift bunlardan biridir ve hiçbir şeyi değiştirmez. İlk okumada Adım 1, 3 ve 6'yı okuyun, parametrelemelerin ve çatıların uyuştuğuna inanın.

*Koordinatlar.* $D^{n-\lambda}$ diskinin noktalarını $a \in \mathbb{R}$ ve $v \in \mathbb{R}^k$ olmak üzere $(a, v)$ biçiminde yazın. $\varphi$, $h$ kulbunun yapıştırma dönüşümü olsun ve @eq:hndl-edge-tube eşitliğindeki gibi $S^{\lambda-1} \times \{ |y| < 1 + 2\beta \}$ kümesinin bir gömmesine genişletilmiş olsun; $N'$ de yeni sınır olsun. $D^{n-\lambda}$ diskinin bir dönmesinden sonra $S$ ile $B$'nin ortak noktası, $w_0 = (1, 0)$ olmak üzere $(0, w_0)$ olur. Şöyle tanımlayalım:
$$ c \colon \{ |x| < 1 + 2\beta \} \times S^k \to N' , \qquad c(x, w) = \begin{cases} (x, w) \in h & \text{şu durumda: } |x| \leq 1 , \\ \varphi( x/|x| , |x| w ) & \text{şu durumda: } |x| \geq 1 . \end{cases} $$ {#eq:hcob-new-boundary}
Bu bir pürüzsüz gömmedir. Çünkü $N'$ manifoldunun $|x| = 1$ kenarındaki haritasında iki formülün de koordinatı $|x|^2 - 1$'dir.

*Adım 1. $S$ küresi $h$ kulbunu dümdüz geçer.* $S$, $(0, w_0)$ noktasında $B = \{ x = 0 \}$ küresine transversal olduğundan, $x$ üzerine izdüşüm orada $S$'nin bir yerel difeomorfizmasıdır. Ayrıca $S$ kompakttır ve $B$ ile başka hiçbir yerde kesişmez. Bu yüzden küçük bir $\delta > 0$ için $S$'nin $|x| < \delta$ olan parçası, $g(0) = w_0$ olmak üzere bir $\{ c(x, g(x)) \}$ grafiğidir. $S^k$ küresinin $w_0$ noktasını $0$'a gönderen bir haritasında $g(x)$'i $1 - r\chi(|x|)$ ile çarparız; burada $\chi$, $|x| \leq \delta/3$ için $1$, $|x| \geq \delta/2$ için $0$'dır. $0 \leq r \leq 1$ için bu, $S$'nin bir izotopisidir, çünkü bir grafik grafik olarak kalır. İzotopinin sonunda $S$, $|x| \leq \delta/3$ için $\{ w = w_0 \}$ olur. Sonra, @thm:hndl-rearrangement teoreminin ispatındaki gibi, $N'$ üzerinde bir $\chi_1(|x|) \, x \, \partial/\partial x$ alanının akışını izleriz. Bu akış $w$'yi korur ve $|x| = \delta/3$ olan noktaları $|x| = 1 + \beta$ olan noktalara taşır. @thm:tubn-isotopy-extension gereğince her iki izotopi $h'$ kulbunun yapıştırma dönüşümü $\psi$'yi hareket ettirir ve @prop:hndl-isotopy gereğince sonuç aynı kalır. Şimdi şu geçerlidir:
$$ S \cap c\bigl( \{ |x| \leq 1 + \beta \} \times S^k \bigr) = c\bigl( \{ |x| \leq 1 + \beta \} \times w_0 \bigr) . $$ {#eq:hcob-straight}

*Adım 2. Parametreleme.* $\sigma \colon \mathbb{R}^\lambda \to S^\lambda$, $\sigma(x) = \frac{1}{1 + |x|^2} (2x, |x|^2 - 1)$, stereografik izdüşümün tersi olsun. $D^\lambda$ diskini kürenin alt yarısının üzerine örten olarak gönderir. @eq:hcob-straight gereğince $\{ |x| \leq 1 + \beta \}$ diskinin $S^\lambda$ içine, $\psi(j(x), 0) = c(x, w_0)$ koşulunu sağlayan bir $j$ gömmesi vardır. $S^\lambda$ içinde @thm:tubn-disc gereğince, $S^\lambda$ küresinin bu disk üzerinde $\Theta \circ \sigma = j$ olan bir $\Theta$ difeomorfizması vardır ve $\Theta$ özdeşliğe ya da bir yansımaya izotoptur. $\psi$ yerine $\psi \circ (\Theta \times \mathrm{id})$ koyun. $S^\lambda$ küresinin bir izotopisi yapıştırma dönüşümlerinin bir izotopisini verir, bir yansıma da $h'$ tuğlasına genişler. Bu yüzden sonuç aynı kalır ve şimdi şu geçerlidir:
$$ \psi(\sigma(x), 0) = c(x, w_0) \qquad \text{şu durumda: } |x| \leq 1 + \beta . $$ {#eq:hcob-core-parameter}

*Adım 3. $N$ içinde bir disk.* $S$'nin geri kalanı $N$ içinde bulunur ve sınırı $\varphi(S^{\lambda-1} \times w_0)$ olan bir disktir. Bu küre ile $\varphi(S^{\lambda-1} \times 0)$ yapıştırma küresi arasındaki radyal parça onu büyütür. $r(s)$, $r' < 0$ olan, $\frac{1}{1+\beta} \leq s \leq 1$ için $r(s) = 1/s$ ve $\frac32 \leq s < 3$ için $r(s) = 2 - s$ olan bir pürüzsüz fonksiyon olsun. Şöyle tanımlayın:
$$ d(z) = \psi\bigl( \sigma( z/|z|^2 ), 0 \bigr) \ \text{ şu durumda: } |z| \leq 1 , \qquad d(z) = \varphi\bigl( z/|z| , \, r(|z|) \, w_0 \bigr) \ \text{ şu durumda: } \tfrac{1}{1 + \beta} \leq |z| < 3 . $$ {#eq:hcob-disc-map}
$z = 0$ için birinci formül kuzey kutbu anlamına gelir. Formül orada pürüzsüzdür, çünkü $\sigma(z/|z|^2) = \frac{1}{1 + |z|^2} (2z, 1 - |z|^2)$ olur. @eq:hcob-core-parameter gereğince iki formül, ikisinin de tanımlı olduğu yerde aynı değeri verir. Demek ki $d$, $|z| < 3$ açık diskinin $N$ içine bir gömmesidir ve $u \in S^{\lambda-1}$ için $d(2u) = \varphi(u, 0)$ olur. $h$ kulbunun yapıştırma küresi, @fig:hcob-normal-form içindeki gibi, $d(\{ |z| \leq 2 \})$ diskini sınırlar.

*Adım 4. Çatılar.* $k \geq 1$ olsun. $c$ içindeki $w = w_0$ küresi boyunca $c$'nin $T_{w_0}S^k$ uzayının $v_1, \dots, v_k$ yönlerindeki türevleri, $S$'nin normal demetinin bir $e$ çatısını oluşturur. $\psi$ yapıştırma dönüşümü bu demetin bütün $S$ üzerinde başka bir $f$ çatısını verir. $|x| \leq 1 + \beta$ için, $M(x) \in \mathrm{GL}_k(\mathbb{R})$ olmak üzere $f = e M(x)$ olur. $h'$ kulbunun ikinci çarpanının bir yansıması $\det M(0) > 0$ olmasını sağlar. $M(rx)$, $0 \leq r \leq 1$, yolu ve $\mathrm{GL}_k(\mathbb{R})$ içinde $M(0)$'dan $I$'ya bir yol, $M$'yi sabit $I$'ya deforme eder. $|x|$'e bağlı bir kesme fonksiyonuyla $f$ çatısının, $|x| \geq 1 + \beta$ için sabit olan bir homotopisini elde ederiz. Bu homotopi, $|x| \leq 1 + \beta/2$ için $e$'ye eşit olan bir çatıyla biter. @prop:hndl-isotopy önermesinin 2. maddesi gereğince $\psi$'nin bu çatıyı tanımladığını varsayabiliriz. $d$ diski üzerinde artık normal demetin bir $F_1, \dots, F_k$ çatısı vardır: $|z| \leq 1$ için bu, $\psi$'nin çatısıdır, $|z| \geq 1$ için ise $\partial\varphi/\partial v_i$ ile $|z|$'nin pozitif bir fonksiyonunun çarpımıdır. İkisi pürüzsüz biçimde birbirine uyar.

*Adım 5. Yuvar.* $K = \{ (z, v) \in \mathbb{R}^\lambda \times \mathbb{R}^k : \frac{4}{25}|z|^2 + |v|^2 \leq 1 \}$, $n - 1$ boyutlu bir elipsoit olsun. Şu koşulları sağlayan bir $\theta > 0$ ve bir $e \colon K \to N$ gömmesi arıyoruz:
$$ e(z, 0) = d(z) , \qquad e(su, v) = \varphi\bigl( u, (2 - s, \theta v) \bigr) \ \text{ şu durumda: } u \in S^{\lambda-1} , \ s \geq \tfrac32 , $$ {#eq:hcob-ball}
ayrıca $\partial e/\partial v_i$, $(z, 0)$ noktasında, $d$'nin teğet uzayı modülünde $F_i(z)$'nin pozitif bir katı olmalıdır. $N \subseteq \mathbb{R}^m$ olsun ve $\rho$, bir komşuluğun $N$ üzerine bir pürüzsüz retraksiyonu olsun (@lem:trnv-retraction). $|z| \geq 1$ için $E_1(z, v) = \varphi(z/|z|, (r(|z|), v))$ ve $E_2(z, v) = \rho( d(z) + \sum v_i F_i(z) )$ diyelim. $|z| \leq 1$ için $0$, $|z| \geq \frac32$ için $1$ değerini alan bir $\chi_2(|z|)$ alın. $E = \rho( \chi_2 E_1 + (1 - \chi_2) E_2 )$ dönüşümü $E(z, 0) = d(z)$ eşitliğini sağlar ve $v_i$ yönlerindeki türevleri istendiği gibidir. Bu yüzden $E$, küçük bir $\theta$ için $\{ |z| \leq \frac52, |v| \leq \theta \}$ üzerinde bir gömmedir ve $e(z, v) = E(z, \theta v)$ aradığımız dönüşümdür.

*Normal biçim.* $\Lambda(a, v) = (\frac14 a, \frac\theta4 v)$ doğrusal dönüşümü $\varphi$'yi inceltir:
$$ \varphi\bigl( u, \Lambda(a, v) \bigr) = e\bigl( (2 - \tfrac14 a) u , \tfrac14 v \bigr) =: \varphi_e(u, (a, v)) . $$ {#eq:hcob-thin}
$N$'nin $\alpha(\varphi(u, y)) = \varphi(u, m(y))$ biçiminde bir $\alpha$ difeomorfizması vardır; burada $|y| \leq 1$ yakınında $m = \Lambda$ ve $|y| \geq 1 + \beta$ için $m = \mathrm{id}$ olur. $m$ olarak, $\chi_3$ bir kesme fonksiyonu olmak üzere, $-\chi_3(|y|)( a \log 4, \, v \log \frac{4}{\theta} )$ alanının $1$ süresi sonundaki akışını alırız. Bu akış $v = 0$ eksenini, yalnızca $\chi_3$'e bağlı bir fonksiyonla kendisine gönderir. $\alpha$'yı $N$'nin bir yakasıyla $Y$'ye, özdeşlikle de $h$'ye genişletin. O zaman $Y \cup_\varphi h$, $Y \cup_{\varphi_e} h$ olur. $h'$ kulbunun yeni yapıştırma küresi, $D^\lambda \times w_0$ ile $e(\{ v = 0 \})$ diskinin noktalarından oluşur. Parametrelemesi şudur:
$$ \sigma(x) \mapsto (x, w_0) , \qquad \sigma\bigl( z/|z|^2 \bigr) \mapsto e\bigl( \mu(|z|) \, z/|z| , 0 \bigr) \qquad (|x| \leq 1 , \ |z| \leq 1) , $$ {#eq:hcob-normal-core}
burada $\mu$, $[0, 1]$ aralığından $[0, \frac74]$ aralığı üzerine örten olan ve yalnızca $\beta$, $r$ ve $\chi_3$'e bağlı bir fonksiyondur. Kürenin çatısı, pozitif çarpanlar farkıyla, kulp üzerinde $\partial/\partial v_i$, disk üzerinde $\partial e/\partial v_i$'dir. $\beta$'yı istediğimiz kadar küçük seçebiliriz, bu yüzden karşılaştırdığımız herhangi iki çift için aynı $\beta$, $r$ ve $\chi_3$'ü alırız. O zaman @prop:hndl-isotopy gereğince sonuç, difeomorfizma farkıyla, yalnızca $e$'ye bağlıdır. Ona $Y_e$ deriz.

*Adım 6. Bütün yuvarlar aynı sonucu verir.* İki kuralımız var.

1. $\Psi$, $N$'nin özdeşliğe izotop bir difeomorfizması ve $e' = \Psi \circ e$ olsun. $\Psi$'yi bir yakayla $Y$'ye, özdeşlikle de $h$'ye genişletin. Bu, $e$ için @eq:hcob-thin ve @eq:hcob-normal-core formüllerini $e'$ için aynı formüllere taşır. Demek ki $Y_e \cong Y_{e'}$ olur.
2. $R$, $K$'nin $z_1 \mapsto -z_1$ yansıması olsun. $Y$'nin özdeşliği ve $h$ üzerindeki $x \mapsto Rx$ dönüşümü, $e \circ R$ için olan formülleri, $S^\lambda$ küresinin bir yansımasıyla birlikte, $e$ için olanlara taşır. Bu yansıma $h'$ kulbuna genişler. Demek ki $Y_{e \circ R} \cong Y_e$ olur.

$N_1$, $N$'nin $e(K)$'yi içeren bileşeni olsun. $N_1$'in bir noktasının $Y$ içinde küçük bir $U$ komşuluğunu seçin. @prop:hndl-standard-pair gereğince, $U$ içinde yapıştırılmış, aynı indeksli ve $Y \cup h_0 \cup h_0' \cong Y$ olan bir $h_0$, $h_0'$ çifti vardır. Bu çift teoremin varsayımlarını sağlar. Bu yüzden Adım 1-5, $Y \cup h_0 \cup h_0' \cong Y_{e_0}$ olan bir $e_0 \colon K \to N$ gömmesi verir. $e_0(K)$ kümesi bağlantılıdır ve $h_0$ kulbunun yapıştırma küresini içerir, bu yüzden $N_1$ içinde bulunur. $K$ elipsoidi, $D^{n-1}$ yuvarının bir doğrusal görüntüsüdür. @thm:tubn-disc gereğince $N_1$'in özdeşliğe izotop olan ve $\Psi \circ e = e_0$ ya da $\Psi \circ e \circ R = e_0$ koşulunu sağlayan bir $\Psi$ difeomorfizması vardır. Buradan şu çıkar:
$$ Y \cup h \cup h' \cong Y_e \cong Y_{e_0} \cong Y \cup h_0 \cup h_0' \cong Y . $$ {#eq:hcob-first-chain}
@lem:hndl-side lemmasının 4. maddesi gereğince bu dönüşümlerin her biri, $N$'nin istediğimiz kadar küçük seçebileceğimiz bir komşuluğunun dışında, $Y$ üzerinde özdeşliktir.
:::

::: figure fig:hcob-normal-form {fig=g9-hcob-normal-form width=1.0}
Boyut $3$'te $\lambda = 1$ için normal biçimin $N$ yüzeyi içindeki görünüşü. (a) 1-kulp $h$'nin iki ayağı ve $h'$ kulbunun yapıştırma çemberinin $N$ içinden geçtiği yay. (b) Radyal parçalar yayı iki yapıştırma noktası $d(\pm 2)$'ye kadar uzatır. Çevresindeki $K$ yuvarı, önemli olan her şeyi içerir.
:::

Son adımda, bildiğimiz bir çiftle karşılaştırırız. Demek ki teorem, her bileşende, bir difeomorfizma farkıyla, böyle yalnız bir çift olduğunu söyler. $S \cap B$'nin noktası her şeyi belirler ve $h'$ kulbunun çatılamasının hiçbir etkisi yoktur.

::: example ex:hcob-solid-torus (Dolu simit üzerinde bir eğri)
$D^3$ yuvarına bir 1-kulp yapıştırın. Sonuç $D^2 \times S^1$ dolu simididir ve kulbun kuşak küresi $B = \partial D^2 \times 1$ çemberidir. Bir $m$ tam sayısı için $S_m$, simit üzerindeki $z \mapsto (z^m, z)$ eğrisi olsun. Bu eğri $B$ ile yalnızca $z = 1$ için kesişir ve orada son koordinatının hızı $1$'dir, dolayısıyla kesişme transversaldir. @thm:hcob-first-cancellation gereğince $S_m$ boyunca bir 2-kulp, her $m$ için $D^3$ yuvarını verir. $p \geq 2$ ve $m$ ile $p$ aralarında asal olmak üzere $z \mapsto (z^m, z^p)$ eğrisi $B$ ile, hepsi aynı işaretli $p$ noktada kesişir. O zaman 2-kulp, $H_1 = \mathbb{Z}/p$ olan, bir yuvarı çıkarılmış bir mercek uzayı verir ve hiçbir şey sadeleşmez.
:::

## Sonraki kulplar

$W$'nin bir ayrışımında daha fazla kulp vardır. Onlara ne olur?

::: corollary cor:hcob-remove-pair (Bir çift eksik) {lean="none: Mathlib has no handle decompositions"}
$W$'nin $V$'ye göre, $\mu$ indeksli $c_\mu$ kulbu olan sıralı bir ayrışımı bulunsun. Bir $(\lambda+1)$-kulp $h_\beta$'nın yapıştırma küresinin, bir $\lambda$-kulp $h_\alpha$'nın kuşak küresiyle tek bir noktada, transversal olarak kesiştiğini varsayalım. O hâlde $W$'nin $V$'ye göre, $\lambda$ indeksli $c_\lambda - 1$ kulbu, $\lambda + 1$ indeksli $c_{\lambda+1} - 1$ kulbu ve diğer her $\mu$ indeksinden $c_\mu$ kulbu olan sıralı bir ayrışımı vardır.
:::

::: proof
$Y$, $W_{(\lambda-1)}$ ile $h_\alpha$ dışındaki bütün $\lambda$-kulpların oluşturduğu manifold olsun. Bütün $\lambda$-kulplar aynı anda yapıştırılır, bu yüzden $W_{(\lambda)} = Y \cup h_\alpha$ olur. Bütün $(\lambda+1)$-kulplar aynı anda yapıştırılır, bu yüzden önce $h_\beta$'yı yapıştırabiliriz. @thm:hcob-first-cancellation gereğince, $V$ yakınında özdeşlik olan bir $\Omega \colon Y \cup h_\alpha \cup h_\beta \to Y$ difeomorfizması vardır. $\psi$ bir sonraki kulbun yapıştırma dönüşümüyse, $Y$'ye $\Omega \circ \psi$ ile bir kulp yapıştırın ve böyle devam edin. @lem:hndl-side lemmasının 3. maddesi $\Omega$'yı sonraki bütün kulplara genişletir. Demek ki $W$, $Y$ ile $\lambda + 1$ ve daha büyük indeksli diğer kulplardan oluşur.
:::

$S_\beta$ küresi diğer $\lambda$-kulpların kuşak küreleriyle herhangi bir biçimde kesişebilir. Bu kulplar $Y$'ye aittir ve teorem onlar hakkında hiçbir şey istemez. Ama $\lambda + 1$ indeksli diğer kulplar $h_\alpha$'nın üzerinden geçebilir. Sadeleşmeden sonra başka bir yerde bulunurlar ve kesişim sayıları değişebilir.

::: pitfall pit:hcob-number-and-point (Bir nokta, 1 sayısından fazlasıdır)
Teorem bir kesişim noktası ister. $D_{\lambda+1}$ matrisi yalnızca işaretlerin toplamını verir. İşaretleri $+$, $+$, $-$ olan üç noktanın toplamı da $1$'dir ve teorem uygulanamaz. Boyut $3$'te bu bir fark yaratır. $S^3$ küresinin homolojisine sahip olan ama basit bağlantılı olmayan bir kapalı 3-manifold alın ve bir yuvar çıkarın. 1-kulplarının ve 2-kulplarının $D_2$ matrisinin determinantı $\pm 1$'dir. Ama kulpların hepsinin birden sadeleşmesi olanaksızdır, çünkü o zaman sonuç bir yuvar olurdu. Sonraki kısım fazladan noktaları kaldırır ve bunun için yere ihtiyaç duyar.
:::

::: check chk:hcob-first
1. @fig:hcob-birth içinde 0-kulbun kuşak küresi nerededir ve 1-kulbun yapıştırma küresi onunla hangi noktada kesişir?
2. Bir 0-kulp ile bir 1-kulbun matrisi $D_1 = (1)$ ya da $D_1 = (-1)$'dir. 1-kulbun öbür ucu $V$ üzerinde olduğunda birinci sadeleşme teoremi neden her zaman uygulanır?
3. İspatın 1. adımı, $S$ ile $B$'nin transversal olduğunu nerede kullanır?
4. @cor:hcob-remove-pair sonucunda $h_\beta$'yı neden diğer $(\lambda+1)$-kulplardan önce yapıştırırız?
:::
