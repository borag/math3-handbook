---
title: "Eksizyon"
source: content/G5-algebraic-topology/07-exact-sequences-excision/03-exc-excision.md
source_hash: "743a4bd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bağıl homoloji, alt uzayın çok içinde olanları görmez. $A$'nın iyice içindeki bir küme, $H_n(X, A)$ değişmeden hem $X$'ten hem $A$'dan kesilip çıkarılabilir. Homolojiyi parçalardan hesaplayan araç budur. İspatı tekil simpleksleri küçük parçalara böler; bu, Kısım 7.1'in birinci boşluğudur.

## Teorem

::: theorem thm:exc-excision (Eksizyon) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$Z \subseteq A \subseteq X$ olsun ve $Z$'nin kapanışı $A$'nın içinin içinde olsun. O zaman $(X \setminus Z, A \setminus Z) \to (X, A)$ içerme dönüşümü bütün $n$ için $H_n(X \setminus Z, A \setminus Z) \to H_n(X, A)$ izomorfizmalarını indükler. Buna denk olarak, $A, B \subseteq X$ ise ve $A$ ile $B$'nin içleri $X$'i örtüyorsa $(B, A \cap B) \to (X, A)$ içerme dönüşümü bütün $H_n$'ler üzerinde izomorfizmalar indükler.
:::

Buna **eksizyon teoremi** (excision theorem) denir (@fig:exc-excision). $B = X \setminus Z$ alındığında iki biçim aynıdır. $X \setminus Z$'nin içi, $Z$'nin kapanışının tümleyenidir, dolayısıyla $A$ ile $B$'nin içleri, ancak ve ancak $Z$'nin kapanışı $A$'nın içinin içindeyse $X$'i örter. Ayrıca $A \cap B = A \setminus Z$'dir. İspat, küçük zincirler hakkındaki alt kısmın sonundadır.

::: figure fig:exc-excision {fig=g5-exc-excision width=0.7}
Eksizyon. $X$ uzayı büyük bölge, $A$ alt uzayı boyalı bölge ve $Z$ onun içindeki koyu kümedir. $Z$'nin kapanışı $A$'nın içinin içindedir, dolayısıyla $Z$, bağıl homoloji değişmeden hem $X$'ten hem $A$'dan kesilip çıkarılabilir.
:::

## Barisentrik altbölüntü

$\mathbb{R}^N$'de bir $[v_0, \dots, v_n]$ *simpleksi*, afin bağımsız $n + 1$ noktanın dışbükey örtüsüdür. *Ağırlık merkezi* $b = \frac{1}{n + 1} (v_0 + \dots + v_n)$'dir ve yüzleri, köşelerin boş olmayan alt kümelerinin gerdiği simplekslerdir.

::: definition def:exc-subdivision (Barisentrik altbölüntü) {lean="none: Mathlib has no barycentric subdivision of singular chains"}
Bir $\Delta = [v_0, \dots, v_n]$ simpleksinin **barisentrik altbölüntü**sü (barycentric subdivision), $F_0 \subsetneq F_1 \subsetneq \dots \subsetneq F_k$, $\Delta$'nın yüzlerinin bir zinciri ve $b(F)$, $F$'nin ağırlık merkezi olmak üzere, $[b(F_0), b(F_1), \dots, b(F_k)]$ simplekslerinin kümesidir. Bir simpleksel kompleksin barisentrik altbölüntüsü, simplekslerininkilerin birleşimidir.
:::

$\Delta$'nın altbölüntüsünün $n$-simpleksleri, $F_n = \Delta$ ve $F_i$'nin boyutu $i$ olan zincirlerdir, dolayısıyla köşelerin her sırası için bir tane olmak üzere $(n + 1)!$ tanedirler. $\Delta$'yı örterler ve herhangi ikisi ortak bir yüzde kesişir. Bir üçgenin altbölüntüsünün $7$ köşesi, $12$ ayrıtı ve $6$ üçgeni vardır; ikinci altbölüntüde bu sayılar $25$, $60$ ve $36$'dır (@fig:exc-subdivision). $\Delta$'nın ağırlık merkezi, her $n$-simpleksin $b(\Delta)$ köşesidir. Böyle bir simpleksin öteki köşeleri, bir yüzün altbölüntüsünün bir $(n - 1)$-simpleksini gerer. Demek ki $\Delta$'nın altbölüntüsü, sınırının altbölüntüsü üzerinde tepesi $b$ olan konidir.

::: figure fig:exc-subdivision {fig=g5-exc-subdivision width=0.95}
Bir üçgenin $1$, $2$ ve $3$ düzeylerindeki barisentrik altbölüntüleri. Düzey $1$'in $7$ köşesi, $12$ ayrıtı ve $6$ üçgeni, düzey $2$'nin $25$, $60$ ve $36$, düzey $3$'ün $121$, $336$ ve $216$'sı vardır. Her sayım $V - E + F = 1$ verir. Üçgenler incelir, ama her çap bir öncekinin en çok $\frac{2}{3}$'ü kadardır.
:::

::: lemma lem:exc-diameter (Küçük simpleksler) {lean="none: the statement uses barycentric subdivision, which Mathlib does not have"}
Bir $\Delta$ $n$-simpleksinin barisentrik altbölüntüsünün her simpleksinin çapı, $\Delta$'nın çapının en çok $\frac{n}{n + 1}$ katıdır.
:::

::: proof
Bir $x$ noktası için, $x$'ten bir simpleksin bir noktasına olan uzaklık dışbükey bir fonksiyondur, dolayısıyla en büyük değerini bir köşede alır. Demek ki bir simpleksin çapı, iki köşesi arasındaki en büyük uzaklıktır. Altbölüntünün bir simpleksinin iki köşesi, $F \subseteq G$ olmak üzere $b(F)$ ve $b(G)$ ağırlık merkezleridir ve $b(F)$, $G$'dedir. Demek ki $G$'nin bir $v$ köşesi için $|b(G) - b(F)| \le |b(G) - v|$ olur. $G$'nin $m + 1$ köşesi $w_0 = v, w_1, \dots, w_m$ ise
$$ |b(G) - v| = \Big| \frac{1}{m + 1} \sum_{i = 1}^{m} (w_i - v) \Big| \le \frac{m}{m + 1} \operatorname{diam} G \le \frac{n}{n + 1} \operatorname{diam} \Delta . $$
:::

$m$ altbölüntüden sonra simplekslerin çapı en çok $(\frac{n}{n + 1})^m \operatorname{diam} \Delta$'dır ve bu $0$'a yakınsar.

## Küçük zincirler

$\mathcal{U}$, $X$'in, içleri $X$'i örten alt uzaylarından oluşan bir aile olsun. $C_n^{\mathcal{U}}(X)$, $C_n(X)$'in, görüntüsü $\mathcal{U}$'nun bir kümesinde bulunan tekil simplekslerin gerdiği alt grubu olsun. Sınır bu zincirleri küçük tutar, dolayısıyla homolojisi $H_n^{\mathcal{U}}(X)$ olan bir alt kompleks oluştururlar. Altbölüntü bir simpleksi küçük simplekslere böler (@fig:exc-small-simplices).

::: proposition prop:exc-small-chains (Küçük zincirler yeter) {lean="none: the proof needs barycentric subdivision, which Mathlib does not have"}
$\iota \colon C_\bullet^{\mathcal{U}}(X) \to C_\bullet(X)$ içerme dönüşümü $H_n^{\mathcal{U}}(X) \to H_n(X)$ izomorfizmalarını indükler. $\rho \iota = \mathrm{id}$ ve $\partial D + D \partial = \mathrm{id} - \iota \rho$ olan bir $\rho \colon C_\bullet(X) \to C_\bullet^{\mathcal{U}}(X)$ zincir dönüşümü ve $D \colon C_n(X) \to C_{n+1}(X)$ dönüşümleri vardır. Hem $\rho$ hem $D$, $X$'in her alt uzayının zincirlerini o alt uzayın zincirlerine gönderir.
:::

::: proof
Planın üç adımı vardır: doğrusal simplekslerin altbölüntüsünü almak, altbölüntüyü tekil simplekslere taşımak ve her simpleksi parçaları küçük olana kadar altbölüntülere ayırmak.

1. $Y \subseteq \mathbb{R}^N$ dışbükey olsun. Bir $\lambda \colon \Delta^n \to Y$ tekil simpleksi, $w_i$ noktaları için $\lambda(\sum t_i e_i) = \sum t_i w_i$ ise *doğrusaldır* ve $\lambda = [w_0, \dots, w_n]$ yazarız. Doğrusal zincirler bir alt kompleks oluşturur; onu $-1$ derecesinde, $\partial [w_0] = [\varnothing]$ olmak üzere $[\varnothing]$'nin ürettiği $\mathbb{Z}$ ile genişletiriz. $b \in Y$ için, $b [\varnothing] = [b]$ ile doğrusal olarak genişletilen $b [w_0, \dots, w_n] = [b, w_0, \dots, w_n]$ konisi $\partial (b \alpha) = \alpha - b \, \partial \alpha$ eşitliğini sağlar. $b_\lambda$, $\Delta^n$'nin ağırlık merkezinin görüntüsü olsun. $\operatorname{Sd}$ ve $T$'yi doğrusal zincirler üzerinde, $n$ üzerinden tümevarımla tanımlayın:
$$ \operatorname{Sd} [\varnothing] = [\varnothing], \quad \operatorname{Sd} \lambda = b_\lambda (\operatorname{Sd} \partial \lambda), \qquad T [\varnothing] = 0, \quad T \lambda = b_\lambda (\lambda - T \partial \lambda) . $$
$\Delta^n$'nin birim dönüşümü için $\operatorname{Sd}$, barisentrik altbölüntünün $n$-simplekslerini işaretlerle verir. Tümevarımla $\partial \operatorname{Sd} \lambda = \operatorname{Sd} \partial \lambda - b_\lambda (\operatorname{Sd} \partial \partial \lambda) = \operatorname{Sd} \partial \lambda$ olur. Ayrıca tümevarımla $\partial (\lambda - T \partial \lambda) = \operatorname{Sd} \partial \lambda$ olur, dolayısıyla $\partial T \lambda = \lambda - T \partial \lambda - \operatorname{Sd} \lambda$'dır. Böylece $\partial T + T \partial = \mathrm{id} - \operatorname{Sd}$ olur.
2. Bir $\sigma \colon \Delta^n \to X$ tekil simpleksi için $\operatorname{Sd} \sigma = \sigma_\# \operatorname{Sd}(\mathrm{id}_{\Delta^n})$ ve $T \sigma = \sigma_\# T(\mathrm{id}_{\Delta^n})$ olsun. Doğrusal bir dönüşüm ağırlık merkezlerini ağırlık merkezlerine taşır, dolayısıyla bu formüller doğrusal simpleksler üzerinde adım 1 ile uyuşur ve her $f$ dönüşümü için $f_\#$ ile değişmelidir. Demek ki $C_\bullet(X)$ üzerinde $\partial \operatorname{Sd} = \operatorname{Sd} \partial$ ve $\partial T + T \partial = \mathrm{id} - \operatorname{Sd}$ olur. $\operatorname{Sd}^m \sigma$'nın ve $T \sigma$'nın simplekslerinin görüntüleri $\sigma$'nınkinin içindedir. $D_m = \sum_{0 \le i < m} T \operatorname{Sd}^i$ olsun. O zaman $\partial D_m + D_m \partial = \sum_{i < m} (\operatorname{Sd}^i - \operatorname{Sd}^{i+1}) = \mathrm{id} - \operatorname{Sd}^m$ olur.
3. $\sigma \colon \Delta^n \to X$ olsun. $U \in \mathcal{U}$ için $\sigma^{-1}(\operatorname{int} U)$ kümeleri $\Delta^n$'nin bir açık örtüsüdür ve bu örtünün bir Lebesgue sayısı vardır (@thm:cpt-lebesgue-number). @lem:exc-diameter gereğince, $\sigma$'nın, $\Delta^n$'nin $m(\sigma)$ düzeyindeki altbölüntüsünün her simpleksini $\mathcal{U}$'nun bir kümesinin içine gönderdiği en küçük bir $m(\sigma)$ vardır. O zaman $m \ge m(\sigma)$ için $\operatorname{Sd}^m \sigma$, $C^{\mathcal{U}}_n(X)$'tedir. Bir yüzün altbölüntüsü altbölüntünün bir yüzüdür, dolayısıyla $\sigma$'nın her $\tau$ yüzü için $m(\tau) \le m(\sigma)$ olur. $D \sigma = D_{m(\sigma)} \sigma$ ve $\rho = \mathrm{id} - \partial D - D \partial$ olsun. O zaman $\rho$ bir zincir dönüşümüdür ve
$$ \rho \sigma = \operatorname{Sd}^{m(\sigma)} \sigma + D_{m(\sigma)} \partial \sigma - D \partial \sigma . $$
$\partial \sigma$'daki her $\tau$ yüzü için $D_{m(\sigma)} \tau - D_{m(\tau)} \tau$ terimi, $m(\tau) \le i < m(\sigma)$ olan $T \operatorname{Sd}^i \tau$'ların toplamıdır. $\operatorname{Sd}^i \tau$ küçük olduğundan ve $T$ görüntüleri koruduğundan bunlar küçüktür. Demek ki $\rho \sigma$ küçüktür. $\sigma$ küçükse $m(\sigma) = 0$ ve yüzleri için $m(\tau) = 0$'dır, dolayısıyla $\rho \sigma = \sigma$ olur.

Demek ki $\rho \iota = \mathrm{id}$'dir ve $\iota \rho$, $\mathrm{id}$'ye zincir homotoptur. @prop:shom-chain-homotopy gereğince $\iota_*$ ve $\rho_*$ birbirinin tersi olan izomorfizmalardır. $\sigma$'dan kurulan bütün zincirlerin simpleksleri $\sigma$'nın görüntüsünün içindedir; bu, son iddiayı verir.
:::

::: figure fig:exc-small-simplices {fig=g5-exc-small-simplices width=0.9}
Küçük zincirler. (a) Görüntüsü bir açık örtünün hem $U$ hem $V$ kümesiyle kesişen bir tekil $2$-simpleks. (b) İki barisentrik altbölüntüden sonra her küçük üçgen $U$'da ya da $V$'dedir. $\operatorname{Sd}^2 \sigma$ zinciri bu küçük üçgenlerin işaretli toplamıdır.
:::

::: proof
@thm:exc-excision teoreminin ispatı. İkinci biçimi kullanın ve $\mathcal{U} = \{ A, B \}$ olsun. O zaman $C^{\mathcal{U}}_n(X) = C_n(A) + C_n(B)$'dir. İçerme dönüşümü şu izomorfizmayı indükler:
$$ C_n(B) / C_n(A \cap B) \to (C_n(A) + C_n(B)) / C_n(A) , $$
çünkü iki grup da $B$'de bulunan ama $A$'da bulunmayan simpleksler üzerinde serbesttir. Demek ki $H_n(B, A \cap B)$, $C^{\mathcal{U}}_\bullet(X) / C_\bullet(A)$'nın homolojisidir. $C^{\mathcal{U}}_\bullet(X) / C_\bullet(A)$'nın $C_\bullet(X) / C_\bullet(A)$'ya içerme dönüşümünün izomorfizmalar indüklediğini görmek kalır. İçerme dönüşümleri $0 \to C_\bullet(A) \to C^{\mathcal{U}}_\bullet(X) \to C^{\mathcal{U}}_\bullet(X) / C_\bullet(A) \to 0$ kısa tam dizisini $(X, A)$ çiftinin dizisine gönderir. @thm:exc-long-exact teoreminin 2. maddesi gereğince uzun tam dizilerin bir dönüşümünü elde ederiz. Bu, $H_n(A)$ üzerinde birim dönüşümdür ve $H^{\mathcal{U}}_n(X)$ üzerinde @prop:exc-small-chains gereğince bir izomorfizmadır. Gerisini beş lemması (@prop:exc-five-lemma) verir.
:::

## İyi çiftler

::: definition def:exc-good-pair (İyi çift)
$A$, $X$'in boş olmayan kapalı bir alt uzayı ise ve içi $A$'yı içeren kapalı bir $V$ kümesinin bir deformasyon retraktı ise $(X, A)$ çiftine **iyi çift** (good pair) denir.
:::

::: lean def:exc-good-pair
:::

Örneğin $(D^n, S^{n-1})$, $V = \{ x : \frac{1}{2} \le |x| \le 1 \}$ ile bir iyi çifttir. Kapalı bir diske homeomorf kapalı bir komşuluğu olan bir $x$ noktası bir $(X, \{ x \})$ iyi çifti verir.

::: proposition prop:exc-good-pair-quotient (İyi çiftler ve bölüm uzayları) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Bir $(X, A)$ iyi çifti için $q \colon (X, A) \to (X / A, A / A)$ bölüm dönüşümü, bütün $n$ için $H_n(X, A) \to H_n(X / A, A / A) \cong \tilde{H}_n(X / A)$ izomorfizmalarını indükler.
:::

::: proof
Bir $Y$ kümesinin $q(Y)$ görüntüsü için $\bar{Y}$ yazın; yani $\bar{A}$ bir noktadır. İçerme dönüşümlerinin ve $q$'nun indüklediği dönüşümler değişmeli bir diyagram oluşturur:
$$ \begin{array}{ccccc} H_n(X, A) & \to & H_n(X, V) & \leftarrow & H_n(X \setminus A, V \setminus A) \\ \downarrow & & \downarrow & & \downarrow \\ H_n(\bar{X}, \bar{A}) & \to & H_n(\bar{X}, \bar{V}) & \leftarrow & H_n(\bar{X} \setminus \bar{A}, \bar{V} \setminus \bar{A}) \end{array} $$
$A \to V$ içerme dönüşümü bir homotopi denkliğidir, dolayısıyla Kısım 7.2'nin 2. durumu gereğince $H_n(V, A) = 0$'dır. O zaman $(X, V, A)$ üçlüsünün dizisi, sol üstteki dönüşümün bir izomorfizma olduğunu gösterir. $V$ kümesi kapalı ve doymuştur, dolayısıyla $q$'nun kısıtlaması bir $V \to \bar{V}$ bölüm dönüşümüdür. $V$'nin deformasyon retraksiyonu $A$'yı sabit tutar, dolayısıyla @cor:htpy-quotient-homotopy gereğince $\bar{V}$'ye geçer ve sol alttaki dönüşüm de bir izomorfizmadır. Sağdaki iki dönüşüm, $A$'nın ve $\bar{A}$'nın eksizyonu gereğince izomorfizmadır. Son olarak $q$, $X \setminus A$ açık doymuş kümesinden $\bar{X} \setminus \bar{A}$ üzerine bir homeomorfizmadır, dolayısıyla sağdaki düşey dönüşüm bir izomorfizmadır. Demek ki soldaki de öyledir. Nihayet Kısım 7.2'nin 1. durumu gereğince $H_n(\bar{X}, \bar{A}) \cong \tilde{H}_n(\bar{X})$'tir.
:::

## Simpleksel ve tekil homoloji

Kısım 6.7, @thm:shom-simplicial-singular teoreminde, simpleksel ve tekil homolojinin aynı olduğunu ifade etti. İspatın ilk adımı bir simpleks ile sınırının oluşturduğu çifttir. $\mathrm{id}_k$, $\Delta^k$'nin birim dönüşümü olsun; bu bir tekil $k$-simplekstir. $(\Delta^k, \partial \Delta^k)$'nin bir bağıl çevrimidir.

::: lemma lem:exc-simplex-pair (Bir simpleks ve sınırı) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$H_n(\Delta^k, \partial \Delta^k)$ grubu, $n = k$ için $[\mathrm{id}_k]$'nin ürettiği sonsuz devirli gruptur, $n \ne k$ için $0$'dır.
:::

::: proof
$k$ üzerinden tümevarım. $k = 0$ için çift bir nokta ve boş kümedir, dolayısıyla bu @thm:shom-point teoremidir. $k = 1$ için $(I, \partial I)$'dır; bu, @prop:exc-pair-sequence önermesinden sonraki listenin 3. durumudur. $k \ge 2$ olsun. $F$, $\Delta^k$'nin $e_0$'ın karşısındaki yüzü ve $\Lambda$ öteki yüzlerin birleşimi olsun. $\Delta^k$ ve $\Lambda$ kümeleri $e_0$'a göre yıldız biçimlidir, dolayısıyla büzülebilirdirler ve $H_n(\Delta^k, \Lambda) = 0$'dır. O zaman $(\Delta^k, \partial \Delta^k, \Lambda)$ üçlüsünün dizisi bir $\partial \colon H_n(\Delta^k, \partial \Delta^k) \to H_{n-1}(\partial \Delta^k, \Lambda)$ izomorfizması verir.

$(F, \partial F) \to (\partial \Delta^k, \Lambda)$ içerme dönüşümü, deformasyon retraksiyonu $F$'nin ağırlık merkezinden radyal izdüşüm olan iyi çiftlerin bir dönüşümüdür. Kompakt bir uzaydan bir Hausdorff uzayı üzerine sürekli ve birebir örten bir dönüşüm olan bir $F / \partial F \to \partial \Delta^k / \Lambda$ homeomorfizması indükler. Demek ki @prop:exc-good-pair-quotient gereğince homolojide izomorfizmalar indükler. Son olarak $(F, \partial F)$, doğrusal bir dönüşümle $(\Delta^{k-1}, \partial \Delta^{k-1})$'dir ve bu, grupları verir.

Üreteç için, $\partial \, \mathrm{id}_k$, $\Delta^k$'nin yüzlerinin işaretli toplamıdır ve $F$ dışındakilerin hepsi $\Lambda$'dadır. Demek ki $\partial [\mathrm{id}_k]$, $F$'nin sınıfıdır ve bu, $[\mathrm{id}_{k-1}]$'in görüntüsüdür.
:::

Şimdi @thm:shom-simplicial-singular teoremini ispatlıyoruz. $X$ bir Delta kompleksi olsun ve $X^k$, $|X|$'teki, boyutu en çok $k$ olan simplekslerin birleşimi olsun. Bu, $|X|$ CW kompleksinin $k$-iskeletidir ve boyutu en çok $k$ olan simplekslerin Delta kompleksinin uzayıdır.

::: proof (@thm:shom-simplicial-singular teoreminin ispatı)
İlk olarak, $k \ge 1$ için $(X^k, X^{k-1})$ bir iyi çifttir. $X^k$'den, her $k$-simpleksin ağırlık merkezinin çevresinde küçük bir açık yuvar çıkarın. Ağırlık merkezlerinden radyal izdüşüm, geri kalanın $X^{k-1}$ üzerine bir deformasyon retraksiyonunu verir. Her simpleksin sınırını sabit tuttuğundan @cor:htpy-quotient-homotopy gereğince süreklidir. Karakteristik dönüşümler, her $x \in X_k$ için bir tane olmak üzere $(\Delta^k_x, \partial \Delta^k_x)$ çiftlerinin ayrık birleşiminden $(X^k, X^{k-1})$'e giden bir $\Phi$ çiftler dönüşümünü verir.

İki bölüm uzayı da, bütün sınırları tek bir noktaya çökertilmiş $\Delta^k_x$'lerin ayrık birleşimidir. Demek ki @prop:exc-good-pair-quotient gereğince $\Phi_*$ bir izomorfizmadır. $\Delta^n$ bağlantılı olduğundan bir ayrık birleşimin tekil zincirleri parçalarınkinin direkt toplamıdır. @lem:exc-simplex-pair gereğince $H_n(X^k, X^{k-1})$, $n = k$ olduğunda $x \in X_k$ için $[\sigma_x]$ sınıfları üzerinde serbesttir, $n \ne k$ için $0$'dır. Çiftin simpleksel zincir kompleksi $k$ derecesinde $X_k$ üzerinde serbesttir, öteki derecelerde $0$'dır. Demek ki $\theta_*$ bir tabanı bir tabana gönderir ve bu çiftler üzerinde bir izomorfizmadır.

İkinci olarak, $k$ üzerinden tümevarımla, $\theta_*$ her $X^k$ üzerinde bir izomorfizmadır. Ayrık topolojili bir nokta kümesi olan $X^0$ üzerinde iki homoloji de $0$ derecesinde noktalar üzerinde serbesttir, öteki derecelerde $0$'dır (@thm:shom-h0, @thm:shom-point). $\theta$ dönüşümü içerme dönüşümleriyle ve bölüm dönüşümleriyle değişmelidir. @thm:exc-long-exact teoreminin 2. maddesi gereğince, $(X^k, X^{k-1})$ çiftinin simpleksel homolojideki dizisini tekil homolojideki dizisine gönderir. Şu dizide
$$ H_{n+1}(X^k, X^{k-1}) \to H_n(X^{k-1}) \to H_n(X^k) \to H_n(X^k, X^{k-1}) \to H_{n-1}(X^{k-1}) , $$
dıştaki dört dönüşüm izomorfizmadır, dolayısıyla ortadaki @prop:exc-five-lemma gereğince bir izomorfizmadır.

Üçüncü olarak, $X$'in boyutu keyfî olsun. $k > n + 1$ için $(X^k, X^{k-1})$ çiftlerinin dizileri, iki teori için de $H_n(X^{n+1}) \to H_n(X^k)$'nin bir izomorfizma olduğunu gösterir. Bir tekil zincir, görüntüleri kompakt olan simplekslerin sonlu bir toplamıdır, dolayısıyla @thm:cw-compact-finite gereğince bir $X^k$ iskeletinde bulunur. Demek ki $H_n(|X|)$'in her sınıfı bir $H_n(X^k)$'den gelir ve $X^{n+1}$'in $|X|$'te bir sınır olan bir çevrimi bir $X^k$'de bir sınırdır. Demek ki $H_n(X^{n+1}) \to H_n(|X|)$ bir izomorfizmadır. Aynısı simpleksel zincirler için geçerlidir ve $\theta_*$ bu dönüşümlerle değişmelidir.
:::

Bir $X$ Delta kompleksinin bir $A$ alt kompleksi, yüz dönüşümlerinin birbirinin içine gönderdiği $A_n \subseteq X_n$ alt kümelerinden oluşan bir ailedir. $|A|$ uzayı $|X|$'in kapalı bir alt uzayı, kapalı hücrelerin bir birleşimidir. $A$'nın simpleksel zincirleri $X$'inkilerin bir alt kompleksini oluşturur ve bölüm kompleksi, çiftin $H^\Delta_n(X, A)$ simpleksel homolojisini verir.

::: proposition prop:exc-simplicial-singular (Çiftler için karşılaştırma) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$A$, bir $X$ Delta kompleksinin bir alt kompleksi olsun. O zaman $\theta$ bütün $n$ için $H^\Delta_n(X, A) \to H_n(|X|, |A|)$ izomorfizmalarını indükler. Bunlar çiftin dizilerinin dönüşümleriyle değişmelidir.
:::

::: proof
$\theta$ dönüşümü $A$'nın simpleksel zincirlerini $|A|$'nın tekil zincirlerine gönderir. Demek ki çiftin simpleksel zincirlerinin kısa tam dizisini tekil olanına gönderir ve @thm:exc-long-exact teoreminin 2. maddesi uzun tam dizilerin bir dönüşümünü verir. Beş terimli her blokta, $A$'nın ve $X$'in homolojisi üzerindeki dönüşümler @thm:shom-simplicial-singular gereğince izomorfizmadır. Demek ki ortadaki $H_n(X, A)$ terimi üzerindeki dönüşüm @prop:exc-five-lemma gereğince bir izomorfizmadır.
:::

Demek ki sonlu bir Delta kompleksinin, Bölüm 6'da sınır matrislerinden hesaplanan Betti sayıları, tekil homoloji gruplarının ranklarıdır. Delta kompleksine değil, yalnızca uzaya bağlıdırlar.

::: check chk:exc-excision
1. $X = S^1$, $A$ kapalı üst yarım çember ve $Z$ kuzey kutbu olsun. @thm:exc-excision uygulanır mı? $(X \setminus Z, A \setminus Z)$ nedir?
2. Bir dörtyüzlünün barisentrik altbölüntüsünün $3$ boyutlu kaç simpleksi vardır?
3. $(\mathbb{R}, \mathbb{Q})$ bir iyi çift midir?
:::
