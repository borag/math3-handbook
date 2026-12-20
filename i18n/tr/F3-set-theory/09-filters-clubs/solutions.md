---
title: Çözümler
source: content/F3-set-theory/09-filters-clubs/solutions.md
source_hash: "9714ef38"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:club-filters
1. (a) Bir filtredir: $\langle \{0, 1\} \rangle$ filtresidir. (b) Filtre değildir: çift sayılar ve tek sayılar sonsuzdur ve kesişimleri boştur. (c) Bir filtredir: $E$ çift sayıların kümesi olmak üzere $\langle E \rangle$ filtresidir. (d) Bir filtredir: $E \setminus A$ sonlu olan $A$ kümelerinin oluşturduğu filtredir. Özellik 4, $E \setminus (A \cap B) = (E \setminus A) \cup (E \setminus B)$ olduğu için geçerlidir. Esas filtre değildir: $\langle A \rangle$ ona eşit olsaydı $A$ kümesi her $e \in E$ için $\omega \setminus \{e\}$ içinde olurdu, bu durumda $E \setminus A = E$ sonsuz olurdu.
2. İki kümenin kesişimi $\{b\}$'dir, bu yüzden filtre $\langle \{b\} \rangle = \{\{b\}, \{a, b\}, \{b, c\}, \{a, b, c\}\}$ olur.
3. Tümleyeni sayılabilir olan $A \subseteq \omega_1$ kümeleri.
:::

::: answer chk:club-ultrafilters
1. Üç tane vardır: $\langle \{a\} \rangle = \{\{a\}, \{a, b\}, \{a, c\}, \{a, b, c\}\}$ ve aynı biçimde $\langle \{b\} \rangle$ ile $\langle \{c\} \rangle$.
2. (a) ve (b) kümeleri $U$ içinde olmalıdır: bunlar sonlu tümleyenlidir ve $U$ hiçbir sonlu küme içermez. (c) ve (d) için bu gerekmez. Asal sayılar da öbür sayılar da sonsuzdur, bu yüzden esas olmayan bir ultrafiltre asal sayıları, bir başkası ise öbür sayıları içerir.
3. Çift sayılarla tek sayıların birleşimi $\omega$'dır ve bu küme Fréchet filtresindedir. İki kümenin hiçbiri sonlu tümleyenli değildir.
:::

::: answer chk:club-ultrafilter-uses
1. İlk limit $0$'dır, olağan limittir. İkincisi $1$'dir: $\varepsilon > 0$ için $|x_n - 1| < \varepsilon$ olan $n$'lerin kümesi büyük çift sayıların hepsini içerir, bu yüzden $U$ içinden bir küme içerir. Üçüncü dizide çift $n$ için, $4 \mid n$ olduğunda $1$, $n \equiv 2 \pmod 4$ olduğunda $-1$ elde edilir. Dolayısıyla limit, $U$ içinde $4$'ün katlarının bulunup bulunmamasına göre $1$ ya da $-1$'dir ve verilen bilgiler buna karar vermez.
2. Çift sayılar $0$ renginde homojen bir küme oluşturur. $1$ renginde homojen bir kümenin en çok iki elemanı vardır: üç sayıdan ikisinin paritesi aynıdır ve toplamları çifttir.
3. Her gerçek $r$ için $[n \mapsto n] > [r]$ olur, çünkü $n > r$ olan $n$'lerin kümesi sonlu tümleyenlidir. Bu sınıf sonsuz büyüktür.
:::

::: answer chk:club-clubs
1. (a) Bir club'dır: $0$ ile sayılabilir limit ordinallerin birleşimidir. (b) Club değildir: ardıl ordinallerden oluşur, bu yüzden kapalı değildir. (c) Bir club'dır: bir kuyruktur. (d) Bir club'dır: bunlar $\omega^2$'nin sıfırdan farklı katlarıdır, yani $\alpha \mapsto \omega^2 \cdot (1 + \alpha)$ normal dönüşümünün görüntü kümesidir.
2. Supremumu, sayılabilir ordinallerin sayılabilir birleşimidir. Bu yüzden @prop:cho-countable-union gereğince sayılabilirdir ve $\omega_1$'in altındadır.
3. Düzenlilik, $\lambda < \kappa$ ordinalin supremumu olan $\beta_{n+1}$'i $\kappa$'nın altında tutar. $\operatorname{cf} \kappa > \omega$ koşulu ise $\alpha = \sup_n \beta_n$'i $\kappa$'nın altında tutar.
:::

::: answer chk:club-stationary
1. Her $\alpha < \xi$ için $\xi > \alpha + 1$ ise $\xi$ noktası köşegen kesişimdedir. Bu, $\xi = 0$ için ve limit ordinaller için geçerlidir. $\xi = \beta + 1$ için $\alpha = \beta$ alındığında sağlanmaz. Cevap, $\{0\}$ ile limit ordinallerin birleşimidir.
2. Hayır. Sayılabilir limit ordinallerin club'ı ile ayrıktır.
3. Sayılabilir bir $A$ kümesi bir $\beta < \omega_1$ ile sınırlıdır. $\beta$'nın üstündeki $C$ kuyruğu bir club'dır, bu yüzden $S \cap C$ durağandır ve $S \cap C \subseteq S \setminus A$ olur.
:::

::: answer chk:club-fodor
1. Evet, çünkü her $\alpha > 0$ için $0 < \alpha$ olur. $0$ değerinin argümanları sıfırdan farklı bütün sayılabilir ordinallerdir ve bunlar bir club, dolayısıyla durağan bir küme oluşturur.
2. $\omega \cdot 5 = \omega \cdot 4 + \omega$ olduğundan $f(\omega \cdot 5) = 4$ olur. Sonra, $\omega^2 + \omega = \omega \cdot \omega + \omega$ olduğundan $f(\omega^2 + \omega) = \omega$ olur. Son olarak $\omega^2 = \omega \cdot \omega$ ve $\omega$ bir limit olduğundan $\omega \cdot \beta + \omega$ biçiminde değildir ve $f(\omega^2) = 0$ olur.
3. İspat, $S \cap C$ içinde $\alpha > 0$ olan bir $\alpha$ bulmak için $S$'nin durağan olduğunu kullanır. $\gamma = f(\alpha) < \alpha$ elde etmek için $f$'nin regresif olduğunu kullanır ve bu, $\alpha$'yı $C_\gamma$ içine koyar.
:::

::: answer chk:club-ulam
1. Özellik 3. Limit ordinaller ile ardıl ordinaller ayrıktır ve ikisinin de tümleyeni sayılamazdır, bu yüzden ikisinin de $\mu$ değeri $0$'dır. Birleşimleri $\omega_1$ eksi $\{0\}$'dır ve $\mu = 1$ olur.
2. Birleşim, $\beta > 5$ olan $\beta$'ların kümesidir. $A_{5, n}$ kümesi boş olabilir: $\beta > 5$ olan her $f_\beta$, $5$'i $0$'a gönderirse her $n \ge 1$ için $A_{5, n} = \emptyset$ olur.
3. Her $\beta < \omega_1$ için bir tane olmak üzere $f_\beta$ bire bir fonksiyonlarının seçiminde. İspatın geri kalanı en küçük elemanları alır.
:::

## Alıştırmalar

::: solution exr:club-which-filters
1. Bir filtredir: $\langle \{3\} \rangle$ esas ultrafiltresidir.
2. Bir idealdir, Fréchet filtresinin dualidir. $\emptyset$'i içerdiği için filtre değildir.
3. Bir filtredir: $10$'un katlarının kümesinin esas filtresidir.
4. İkisi de değildir. $\{0, 1\} \cap \{2, 3\} = \emptyset$ olduğu için filtre değildir. $\omega$'yı içerdiği için ideal değildir.
5. İkisi de değildir. $\omega \setminus \{0, 1, 2\}$ ve $\omega \setminus \{3, 4, 5\}$ kümeleri elemandır ve kesişimleri altı noktayı dışarıda bırakır. $\omega$'yı içerdiği için ideal değildir.
:::

::: solution exr:club-three-point
1. Ultrafiltreler $\langle \{a\} \rangle$, $\langle \{b\} \rangle$ ve $\langle \{c\} \rangle$'dir. Her birinde, noktasını içeren dört küme vardır. İlk ikisi $\{a, b\}$'yi içerir.
2. $\{a, b\} \cap \{a, c\} = \{a\}$ eleman değildir, bu yüzden özellik 4 sağlanmaz.
3. $\langle A \rangle$ filtresi $\{a, b\}$'yi ancak ve ancak $A \subseteq \{a, b\}$ ise içerir. Dolayısıyla üç tanedir: $\langle \{a\} \rangle$, $\langle \{b\} \rangle$ ve $\langle \{a, b\} \rangle$.
:::

::: solution exr:club-clubs-omega1
1. Bir club'dır: sınırsızdır ve en az $\omega^\omega$ olan ordinallerin supremumu da en az $\omega^\omega$'dır.
2. Club değildir. Elemanları ardıllardır ve $\omega^2$, $\omega \cdot n + 1$ elemanlarının supremumudur, bu yüzden küme kapalı değildir.
3. Club değildir. Küme her $\omega \cdot \beta + \omega$'yı içerir, dolayısıyla sınırsızdır. Ama $\omega^2$, $\omega \cdot (n + 1)$ elemanlarının supremumudur ve $\omega^2$ limitlerin limitidir, bu yüzden küme kapalı değildir.
4. @prop:club-fixed-points gereğince bir club'dır: bunlar $\alpha \mapsto \omega^\alpha$ normal dönüşümünün sabit noktalarıdır.
5. Club değildir. Kapalıdır ama $\omega^2 + 1$ ile sınırlıdır.
:::

::: solution exr:club-ultrafilter-char
1. $U$ bir ultrafiltre olsun. $A_i$ kümelerinin birleşimi $S \in U$'dur, bu yüzden @prop:club-ultrafilter-char önermesinin madde 3'ü ve $k$ üzerinde tümevarım gereğince bir $A_i \in U$ olur. İki ayrık kümenin ikisi birden $U$ içinde olamaz, çünkü kesişimleri boştur. Tersine, koşulu $S$'nin $A$ ve $S \setminus A$ olarak bölüntüsüne uygulayın.
2. $A \cup B \in U$ olsun. $S$'yi $A$, $B \setminus A$ ve $S \setminus (A \cup B)$ olarak bölün. Parçalardan tek biri $U$ içindedir ve bu, tümleyeni $U$ içinde olan sonuncusu değildir. Bu yüzden $A \in U$ olur ya da $B \setminus A \in U$ olur ve o zaman $B \in U$ olur.
3. $U_A = \{B \cap A : B \in U\}$ ailesi, $A$'nın $U$ içinde olan alt kümelerinin ailesidir, çünkü $B \in U$ için $B \cap A \in U$ olur. Dolayısıyla $A$'yı içerir, $\emptyset$'i içermez; $A$ içindeki üst kümeler altında ve kesişimler altında kapalıdır. $C \subseteq A$ için ya $C \in U$ olur ya da $S \setminus C \in U$ olur ve o zaman $A \setminus C = (S \setminus C) \cap A \in U_A$ olur.
:::

::: solution exr:club-finite-principal
1. $F = \langle A \rangle$ ise elemanlarının kesişimi $A$'dır ve $A$, $F$ içindedir. Tersine, $K$ kesişim olsun ve $K \in F$ olsun. Her eleman $K$'yı içerir ve $K$'nın her üst kümesi $F$ içindedir, bu yüzden $F = \langle K \rangle$ olur.
2. $E$ çift sayıların kümesi olmak üzere $E \setminus A$ sonlu olan $A$ kümeleri. @chk:club-filters gereğince esas değildir. Sonlu tümleyenli olmayan $E$'yi içerir, bu yüzden Fréchet filtresi değildir. Ultrafiltre değildir: ne $4$'ün katlarını ne de onların tümleyenini içerir, çünkü $E$ eksi iki kümeden her biri sonsuzdur.
3. $A$ sonlu tümleyenli olsun. Sonlu $S \setminus A$ kümesi, @prop:club-finite-principal gereğince $U$ içinde değildir. Bu yüzden $A \in U$ olur.
:::

::: solution exr:club-two-clubs
1. Kesişim kapalıdır, çünkü iki küme de kapalıdır. Sınırsızlık için $\beta < \omega_1$ olsun. $c_0$, $C$'nin $\beta$'nın üstündeki en küçük elemanı olsun, $d_n$, $D$'nin $c_n$'nin üstündeki en küçük elemanı olsun ve $c_{n+1}$, $C$'nin $d_n$'nin üstündeki en küçük elemanı olsun. Bu noktaların supremumu $\alpha$ sayılabilir bir limit ordinaldir. $C \cap \alpha$ ve $D \cap \alpha$ ikisi de $\alpha$'da kofinaldir, bu yüzden $\alpha \in C \cap D$ olur.
2. $C$ kapalı olduğundan $C' \subseteq C$ olur. $\sup (C' \cap \alpha) = \alpha$ olan bir limit $\alpha$ alın ve $\gamma < \alpha$ olsun. $\gamma < \delta < \alpha$ olan bir $\delta \in C'$ vardır ve $C \cap \delta$, $\delta$'da kofinaldir, bu yüzden $C$'nin bir noktası $\gamma$ ile $\delta$ arasında yer alır. Dolayısıyla $C \cap \alpha$, $\alpha$'da kofinaldir ve $\alpha \in C'$ olur. Sınırsızlık için $\beta$'nın üstünde $C$'nin $c_0 < c_1 < \dots$ noktalarını alın. Bunların supremumu $C'$ içindedir.
:::

::: solution exr:club-stationary-unbounded
1. $S$, $\beta$ ile sınırlıysa $\{\xi : \xi > \beta\}$ kuyruğu, $S$ ile ayrık bir club'dır.
2. $C$, $\omega_2$ içinde bir club olsun. $\xi < \omega_1$ için $c_\xi$, $C$'nin $\eta < \xi$ olan bütün $c_\eta$'ların üstündeki en küçük elemanı olsun. Bunlar $\aleph_2$'den az ordinaldir, bu yüzden supremumları $\omega_2$'nin altındadır ve $c_\xi$ vardır. $\alpha = \sup_{\xi < \omega_1} c_\xi$ olsun. $\omega_2$ düzenli olduğundan $\alpha < \omega_2$ olur ve $C$ kapalı olduğundan $\alpha \in C$ olur. $c_\xi$ noktaları $\alpha$'da kofinaldir, bu yüzden $\operatorname{cf} \alpha \le \omega_1$ olur. Sayılabilir bir $X$ kümesinin $\alpha$'da kofinal olduğunu varsayın. $x \in X$ için $\xi_x$, $c_\xi > x$ olan en küçük $\xi$ olsun. Sayılabilir sayıdaki $\xi_x$ değerleri bir $\eta < \omega_1$ ile sınırlıdır ve o zaman her $x \in X$ için $c_\eta > x$ olur, bu yüzden $X$ kofinal değildir. Dolayısıyla $\operatorname{cf} \alpha = \omega_1$ olur.
3. @prop:club-cof-omega-stationary önermesindeki $S$ ile madde 2'deki $T$ ayrık ve durağandır. Club filtresi $S$'yi içerseydi, $S$'nin içinde kalan ve $T$'yi ıskalayan bir club olurdu. $\omega_2 \setminus S$'yi içerseydi, bir club $S$'yi ıskalardı. İkisi de imkânsızdır.
:::

::: solution exr:club-ultralimit
1. $L = \lim_U x_n$ ve $M = \lim_U y_n$ olsun. $\varepsilon > 0$ için $|x_n - L| < \varepsilon / 2$ ve $|y_n - M| < \varepsilon / 2$ olan $n$'lerin kümesi $U$ içindedir ve bu kümede $|x_n + y_n - L - M| < \varepsilon$ olur. Çarpımlar için her $n$ için $|x_n| \le B$ olsun. O zaman $|x_n y_n - LM| \le B |y_n - M| + |M| |x_n - L|$ olur ve aynı argüman, $\varepsilon / 2$ yerine yeterince küçük bir $\delta$ ile işler.
2. $L > M$ olduğunu varsayın ve $\varepsilon = (L - M)/2$ olsun. $x_n > L - \varepsilon$ ve $y_n < M + \varepsilon$ olan $n$'lerin kümesi $U$ içindedir, bu yüzden boş değildir. Böyle bir $n$ için $y_n < x_n$ olur ve bu bir çelişkidir.
3. $|x_n - L| < \varepsilon$ olan $n$'lerin kümesi sonlu tümleyenlidir, bu yüzden @exr:club-finite-principal gereğince $U$ içindedir. $(-1)^n$ dizisi, çift sayıları içeren her $U$ boyunca $1$ limitine, diğerleri boyunca $-1$ limitine sahiptir. Kısım 9.2 iki türün de var olduğunu gösterir.
:::

::: solution exr:club-count-filters
1. Program $0, 1, 3, 7, 15$ filtre ve $0, 1, 2, 3, 4$ ultrafiltre bulur.
2. Kesişimler için yapılan test olmadan program, $S$'yi içeren, $\emptyset$'i içermeyen ve üst kümeler altında kapalı olan aileleri sayar. Bunlardan $0, 1, 4, 18$ ve $166$ tane bulur. Bunlar, boş aile ile $\mathcal{P}(S)$ dışındaki, yukarı doğru kapalı alt küme aileleridir.
3. $S = \{0, 1\}$ için aileler $\{S\}$, $\{S, \{0\}\}$, $\{S, \{1\}\}$ ve $\{S, \{0\}, \{1\}\}$'dir. Sonuncusu filtre değildir, çünkü $\{0\} \cap \{1\} = \emptyset$.
:::

::: solution exr:club-ultrafilter-exists
Bir $\mathcal{B}$ ailesi ancak ve ancak $\mathcal{B}$'nin her sonlu alt ailesi $\mathcal{T}$ içindeyse $\mathcal{T}$ içindedir: $F \cup \mathcal{B}$ için sonlu kesişim özelliği, her seferinde $\mathcal{B}$'nin yalnızca sonlu sayıda elemanıyla ilgilidir. Bu yüzden $\mathcal{T}$ sonlu karakterlidir. $F$ sonlu kesişim özelliğine sahip olduğundan $\emptyset$'i içerir. Tukey lemması gereğince maksimal bir $\mathcal{B}$ elemanı vardır.

$F$'yi, $\mathcal{B}$'nin iki elemanının kesişimini ya da bir elemanın üst kümesini eklemek, $F \cup \mathcal{B}$'nin sonlu kesişim özelliğini korur. Maksimallik gereğince $\mathcal{B}$, $F$'yi içerir ve kesişimler ile üst kümeler altında kapalıdır. $S$'yi içerir, $\emptyset$'i içermez, bu yüzden bir filtredir. $A \subseteq S$ olsun. $\mathcal{B} \cup \{A\} \notin \mathcal{T}$ ise bir $B \in \mathcal{B}$ için $B \cap A = \emptyset$ olur, yani $B \subseteq S \setminus A$ ve $S \setminus A \in \mathcal{B}$ olur. $\mathcal{B} \cup \{A\} \in \mathcal{T}$ ise maksimallik gereğince $A \in \mathcal{B}$ olur. Dolayısıyla $\mathcal{B}$ bir ultrafiltredir.
:::

::: solution exr:club-ramsey
1. $X_0 = \omega$ olsun. Sonsuz bir $X_k$ verildiğinde $h_k = \min X_k$ olsun. $i = 0, 1$ için $\{m \in X_k : m > h_k, c(h_k, m) = i\}$ kümelerinden en az biri sonsuzdur. İlki sonsuzsa $i_k = 0$, değilse $i_k = 1$ olsun ve $X_{k+1}$, $i_k$ için olan küme olsun. Hiçbir seçim yapılmaz. Bir $i$ rengi sonsuz sayıda $k$ için $i_k$'ya eşittir. $H$, $i_k = i$ olan $h_k$ değerlerinin kümesi olsun. $j < k$ ise $h_k \in X_k \subseteq X_{j+1}$ olur, bu yüzden $c(h_j, h_k) = i_j = i$ olur.
2. @thm:club-ramsey ispatında $R^0_n, \dots, R^{r-1}_n$ kümeleri $U$ içindeki bir kümenin bölüntüsünü oluşturur, bu yüzden @exr:club-ultrafilter-char gereğince tek biri $U$ içindedir. İspatın geri kalanı, $\{n : f(n) = i\}$ biçimindeki $r$ küme ile aynıdır.
3. $n < m$ ikilisini $x_n < x_m$ ise $0$ ile, $x_n > x_m$ ise $1$ ile renklendirin. Sonsuz bir homojen küme, artan ya da azalan bir alt dizinin indislerini listeler.
:::

::: solution exr:club-fodor
$C$, $S$ ile ayrık bir club olsun ve $\alpha \in S$ için $f(\alpha) = \sup (C \cap \alpha)$ olsun, burada $\sup \emptyset = 0$ alınır. O zaman $f(\alpha) \le \alpha$ olur. $f(\alpha) = \alpha > 0$ olduğunu varsayın. Bir $\gamma + 1$ ardılının altındaki ordinallerin supremumu en çok $\gamma$'dır, bu yüzden $\alpha$ bir limittir. O zaman $C$ kapalı olduğundan $\alpha \in C$ olur ama $\alpha \in S$'dir. Dolayısıyla $f$ regresiftir. $\gamma < \kappa$ olsun ve $c$, $C$'nin $\gamma$'nın üstündeki en küçük elemanı olsun. $f(\alpha) = \gamma$ ise $C$'nin hiçbir noktası $(\gamma, \alpha)$ aralığında değildir, bu yüzden $\alpha \le c$ olur. Dolayısıyla $f(\alpha) = \gamma$ olan $\alpha$'ların kümesi $c + 1$ ile sınırlıdır ve @exr:club-stationary-unbounded gereğince durağan değildir.
:::

::: solution exr:club-ulam
$U$, $\lambda^+$ üzerinde böyle bir ultrafiltre olsun. Metinde olduğu gibi $U$, büyüklüğü en çok $\lambda$ olan hiçbir küme içermez ve en çok $\lambda$ kümenin birleşimi $U$ içindeyse kümelerden biri $U$ içindedir. Her $\beta < \lambda^+$ için $|\beta| \le \lambda$ olur. Seçimle $f_\beta : \beta \to \lambda$ bire bir fonksiyonlarını sabitleyin ve $\alpha < \lambda^+$ ile $\nu < \lambda$ için $A_{\alpha, \nu} = \{\beta : \alpha < \beta, f_\beta(\alpha) = \nu\}$ olsun. Bir satırdaki kümeler ayrıktır ve bir sütunun birleşimi $\{\beta : \beta > \alpha\}$'dır; bunun tümleyeninin büyüklüğü en çok $\lambda$'dır. Bu yüzden her $\alpha$ için bir $A_{\alpha, \nu}$ kümesi $U$ içindedir; $\nu_\alpha$ böyle en küçük $\nu$ olsun. $\lambda^+$'dan $\lambda$'ya giden $\alpha \mapsto \nu_\alpha$ dönüşümü bire bir değildir. $\nu_\alpha = \nu_{\alpha'}$ olan $\alpha \ne \alpha'$ iki indisi, $U$ içinde iki ayrık küme verir ve bu bir çelişkidir.
:::

::: solution exr:club-tarski
Bu bir okuma alıştırmasıdır. Değerleri $0$ ve $1$ olan her ölçüyü, Kısım 9.7'deki gibi ölçüsü $1$ olan kümelerin ailesi olarak yazın. Sonra ispatın adımlarını @thm:club-ultrafilter-exists ispatının adımlarıyla karşılaştırın: bir filtre zincirinin nerede göründüğüne ve zincirin birleşiminin nerede üst sınır olarak kullanıldığına bakın.
:::

::: solution exr:club-fodor-paper
Bu bir okuma alıştırmasıdır. Kümeler üzerindeki her hipotezi club'lar ve @def:club-stationary diliyle ifade edin. Sonra ispatın bir köşegen kesişimi açıkça ya da başka bir biçimde nerede kullandığını bulun ve bunu @prop:club-diagonal ile karşılaştırın.
:::

::: solution exr:club-ulam-paper
Bu bir okuma alıştırmasıdır. Ölçüyü @thm:club-ulam içindeki gibi, matrisin kümelerini ise @eq:club-ulam-matrix içindeki gibi yazın. Argümanın ölçünün hangi özelliklerini kullandığını kontrol edin: sayılabilir çoklukta küme üzerinde toplamsallık, noktalar üzerindeki değerler ve $0$ ile $1$ değerleri.
:::

::: solution exr:club-ramsey-paper
Bu bir okuma alıştırmasıdır. Makaledeki renklendirmeleri, Kısım 9.3'teki gibi $[\omega]^k$ üzerinde fonksiyonlar olarak yazın. Sonra homojen kümenin kuruluşunu @thm:club-ramsey ispatıyla ve @exr:club-ramsey içindeki seçimsiz ispatla karşılaştırın.
:::
