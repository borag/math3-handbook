---
title: Kritik bir değerden geçiş
source: content/G9-differential-topology/06-morse-theory/05-mrse-cells.md
source_hash: "42cde23a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\lambda$ indeksli bir kritik noktada alt düzey manifoldu değişir. Homotopi farkıyla bu değişim, $\lambda$ boyutlu bir hücredir. Önce yapıştırma dönüşümünün homotopilerinin önemli olmadığını gösteririz, sonra hücreyi buluruz, sonra da bütün kritik değerlerden geçerek yukarı çıkarız.

## Hücreler ve homotopiler

$D = D^\lambda$ olsun ve $\varphi \colon S^{\lambda-1} \to X$ sürekli olsun. G5'teki gibi, $X$ uzayına $\varphi$ ile bir [[cell-attachment|hücre yapıştırılmış]] uzayı $X \cup_\varphi D$ ile gösteririz. $D$'nin noktalarını $0 \leq s \leq 1$ ve $u \in S^{\lambda-1}$ olmak üzere $su$ biçiminde yazarız. $\lambda = 0$ için küre boştur ve yeni uzay, $X$ ile bir noktadan daha oluşur.

::: lemma lem:mrse-attach (Yapıştırma dönüşümünü ve uzayı değiştirme) {lean="none: Mathlib has no homotopy theorem for a single attached cell with these maps"}
1. $\varphi_0$ ve $\varphi_1 \colon S^{\lambda-1} \to X$ homotop ise $X \cup_{\varphi_0} D$ ile $X \cup_{\varphi_1} D$ homotopi denktir. Homotopi $\varphi_t$ ise, denkliklerden biri, $X$ üzerinde $k(x) = x$ olan ve aşağıdaki eşitliği sağlayan $k$ dönüşümüdür:
$$ k(su) = \begin{cases} 2su & \text{eğer } s \leq \frac12 , \\ \varphi_{2-2s}(u) & \text{eğer } s \geq \frac12 . \end{cases} $$ {#eq:mrse-k}
2. $h \colon X \to Y$ bir [[homotopy-equivalence|homotopi denkliği]] ise, $X$ üzerinde $h$ ve açık hücre üzerinde özdeşlik olan $H \colon X \cup_\varphi D \to Y \cup_{h\varphi} D$ dönüşümü bir homotopi denkliğidir.
:::

::: proof
$\lambda = 0$ için yeni uzaylar, her birine bir nokta daha eklenmiş $X$ ve $Y$ uzaylarıdır ve her iki madde de doğrudur. $\lambda \geq 1$ olsun. Aşağıdaki bütün dönüşümler $X$ üzerinde ve $D$ üzerinde, $S^{\lambda-1}$ üzerinde uyuşan formüllerle verilir, bu yüzden bölüm uzayları üzerinde süreklidirler. Homotopiler @cor:htpy-quotient-homotopy gereğince süreklidir.

*Madde 1.* $k'$, $\varphi_{1-t}$ homotopisinden elde edilen, ters yöndeki dönüşüm olsun. $k'k$ dönüşümü $X$ üzerinde özdeşliktir. Disk üzerinde $s \leq \frac14$ için $4su$ olur. $\frac14 \leq s \leq \frac12$ için $t \mapsto \varphi_t(u)$ yolu boyunca $\varphi_0(u)$ noktasından $\varphi_1(u)$ noktasına gider, $s \geq \frac12$ için de aynı yol boyunca geri döner. $\tau \in [0, 1]$ için $j_\tau$ dönüşümü bu yol üzerinde yalnızca $1 - \tau$ anına kadar gitsin ve sonra geri dönsün. Bu, $X$ üzerinde özdeşlik olan bir homotopidir. Sonunda $s \leq \frac14$ için $4su$ ve $s \geq \frac14$ için $\varphi_0(u)$ olan bir dönüşüme varır. $1 \leq \rho \leq 4$ olmak üzere $su \mapsto \min(\rho s, 1)\, u$ dönüşümleri onu özdeşliğe bağlar. Demek ki $k'k \simeq \operatorname{id}$ ve simetriden dolayı $kk' \simeq \operatorname{id}$.

*Madde 2, bir sol ters.* $g \colon Y \to X$, $h$'nin bir homotopi tersi olsun ve $h_t \colon X \to X$, $h_0 = gh$ dönüşümünden $h_1 = \operatorname{id}$ dönüşümüne bir homotopi olsun. $G \colon Y \cup_{h\varphi} D \to X \cup_{gh\varphi} D$, $Y$ üzerinde $g$ ve açık hücre üzerinde özdeşlik olsun. $k \colon X \cup_{gh\varphi} D \to X \cup_\varphi D$, $gh\varphi$ dönüşümünden $\varphi$ dönüşümüne giden $h_t\varphi$ homotopisi için madde 1'deki dönüşüm olsun. O zaman $kGH$, $X$ üzerinde $gh$ olur, disk üzerinde ise $\varphi_t = h_t\varphi$ alınarak @eq:mrse-k ile verilir. $\tau \in [0, 1]$ için $q_\tau$ dönüşümünü şöyle tanımlayalım: $q_\tau(x) = h_\tau(x)$ ve
$$ q_\tau(su) = \begin{cases} \frac{2}{1+\tau} \, su & \text{eğer } s \leq \frac{1+\tau}{2} , \\ h_{2-2s+\tau}\varphi(u) & \text{eğer } s \geq \frac{1+\tau}{2} . \end{cases} $$
$s = \frac{1+\tau}{2}$ için her iki satır da $\varphi(u)$ verir, $s = 1$ için ikinci satır $h_\tau\varphi(u) = q_\tau(\varphi(u))$ verir. Demek ki bu, $q_0 = kGH$ dönüşümünden $q_1 = \operatorname{id}$ dönüşümüne bir homotopidir ve $kG$, $H$'nin bir sol homotopi tersidir.

*Madde 2, son.* Gösterdiğimiz şey her $h$ homotopi denkliği ve her $\varphi$ için geçerlidir. Bu yüzden $g$ ve $h\varphi$ için de geçerlidir: $G$'nin bir sol homotopi tersi vardır. $k'$, $k$'nin homotopi tersi olsun. $kGH \simeq \operatorname{id}$ bağıntısından $GH \simeq k'$ ve dolayısıyla $G(Hk) \simeq \operatorname{id}$ elde ederiz. Demek ki $G$'nin bir sağ homotopi tersi de vardır ve $G$ bir homotopi denkliğidir. O zaman $G'$, $G$'nin bir homotopi tersi olmak üzere $H \simeq G'k'$ olur ve $H$ bir homotopi denkliğidir.
:::

## Bir kritik düzey

::: theorem thm:mrse-cell (Bir kritik nokta bir hücre yapıştırır) {lean="none: Mathlib has no Morse functions"}
$f$, $\xi$ ve $a < c < b$, @def:mrse-discs içindeki gibi olsun ve $p_1, \dots, p_m$, $c$ düzeyi üzerindeki, indeksleri $\lambda_1, \dots, \lambda_m$ olan kritik noktalar olsun. O zaman
$$ X_a \cup D_-(p_1) \cup \dots \cup D_-(p_m) \ \subseteq \ X_b $$ {#eq:mrse-union}
içermesi bir homotopi denkliğidir. Demek ki $X_b$, her $i$ için $S_-(p_i) \subseteq f^{-1}(a)$ küresi boyunca $\lambda_i$ boyutlu bir hücre yapıştırılmış $X_a$ uzayına homotopi denktir.
:::

::: proof
$a < c - \varepsilon$ ve $c + \varepsilon < b$ olacak şekilde bir $\varepsilon > 0$ seçelim. $p_i$ noktalarında, $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$ yuvarlarını içeren ve içlerinde $\xi = (-\mathbf{x}, \mathbf{y})$ olan ayrık Morse haritaları da seçelim. $e_i$, $i$ numaralı haritadaki $\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$ diski olsun. Bu, $D_-(p_i)$ diskinin $f \geq c - \varepsilon$ olan parçasıdır. Dört uzayı karşılaştırırız:
$$ X_a \cup \bigcup D_-(p_i) , \qquad X_{c-\varepsilon} \cup \bigcup e_i , \qquad X_{c+\varepsilon} , \qquad X_b . $$
Her biri bir sonrakinin içindedir ve her içermenin bir homotopi denkliği olduğunu gösteririz.

*İkinciden üçüncüye: ikinci bir fonksiyon.* $\mu \colon [0, \infty) \to \mathbb{R}$ pürüzsüz olsun; $\mu(0) > \varepsilon$, $r \geq 2\varepsilon$ için $\mu(r) = 0$ ve $-1 < \mu' \leq 0$ olsun. Haritaların dışında $F = f$ olsun ve her haritada $F$ şu olsun:
$$ F = f - \mu\bigl( |\mathbf{x}|^2 + 2|\mathbf{y}|^2 \bigr) = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 - \mu\bigl( |\mathbf{x}|^2 + 2|\mathbf{y}|^2 \bigr) . $$
$\mu \neq 0$ olan küme $\sqrt{2\varepsilon}$ yarıçaplı yuvarın içindedir, bu yüzden $F$, $X$ üzerinde pürüzsüzdür. Aşağıdaki özelliklere sahiptir, bkz. @fig:mrse-attach.

(i) $\{ F \leq c + \varepsilon \} = X_{c+\varepsilon}$. $F \leq f$ olur. $F \neq f$ olan yerde $|\mathbf{x}|^2 + 2|\mathbf{y}|^2 < 2\varepsilon$ ve dolayısıyla $f \leq c + |\mathbf{y}|^2 < c + \varepsilon$ olur.

(ii) $F$ ile $f$ aynı kritik noktalara sahiptir. $|\mathbf{x}|^2$ ve $|\mathbf{y}|^2$ değişkenlerinin bir fonksiyonu olarak $F$'nin kısmi türevleri $-1 - \mu' < 0$ ve $1 - 2\mu' \geq 1$ olur. Demek ki haritada $dF = \mathbf{0}$ yalnızca $\mathbf{x} = \mathbf{0}$ ve $\mathbf{y} = \mathbf{0}$ olan yerde geçerlidir.

(iii) $F^{-1}([c - \varepsilon, c + \varepsilon])$ kompakttır ve hiçbir kritik nokta içermez. (i) ve $F \leq f$ gereğince bu küme $f^{-1}([c - \varepsilon, c + \varepsilon])$ kümesinin kapalı bir alt kümesidir. $F$'nin oradaki kritik noktaları yalnızca $p_i$ noktaları olabilirdi, ama $F(p_i) = c - \mu(0) < c - \varepsilon$ olur.

(i), (iii) ve @thm:mrse-regular-interval gereğince $\{ F \leq c - \varepsilon \}$ kümesi $X_{c+\varepsilon}$ uzayının bir deformasyon retraktıdır.

*Haritada bir deformasyon.* $\{ F \leq c - \varepsilon \}$ kümesi, $X_{c-\varepsilon}$ ile kapalı $B_i$ kümelerinin birleşimidir; burada $B_i$, $i$ numaralı yuvarın $F \leq c - \varepsilon \leq f$ olan bütün noktalarının kümesidir. $B_i$ üzerinde
$$ r_t(\mathbf{x}, \mathbf{y}) = \begin{cases} (\mathbf{x}, t\mathbf{y}) & \text{eğer } |\mathbf{x}|^2 \leq \varepsilon , \\ (\mathbf{x}, s_t\mathbf{y}) & \text{eğer } \varepsilon \leq |\mathbf{x}|^2 , \end{cases} \qquad s_t = t + (1 - t) \sqrt{\frac{|\mathbf{x}|^2 - \varepsilon}{|\mathbf{y}|^2}} , $$
olsun; burada $t$, $1$'den $0$'a gider. $f \geq c - \varepsilon$ eşitsizliğinden $|\mathbf{x}|^2 - \varepsilon \leq |\mathbf{y}|^2$ elde ederiz, bu yüzden $s_t \in [0, 1]$ olur. $|\mathbf{x}|^2 = \varepsilon$ için iki satır uyuşur. $\mathbf{y} = \mathbf{0}$ ve $|\mathbf{x}|^2 = \varepsilon$ olan yerde $s_t\mathbf{y} = \mathbf{0}$ alırız ve $|s_t\mathbf{y}| \leq |\mathbf{y}|$ olduğundan bu süreklidir. (ii) gereğince $F$, $|\mathbf{y}|$ ile birlikte küçülür, bu yüzden $r_t$, $\{ F \leq c - \varepsilon \}$ içinde kalır.

Sonunda, yani $t = 0$ için, $|\mathbf{x}|^2 \leq \varepsilon$ olan bir nokta $e_i$ içindedir. $|\mathbf{x}|^2 \geq \varepsilon$ olan bir nokta $f = c - \varepsilon$ düzeyi üzerindedir, çünkü o zaman $|s_0\mathbf{y}|^2 = |\mathbf{x}|^2 - \varepsilon$ olur. $e_i$ diskinin noktaları hareket etmez. $B_i$ kümesinin $f = c - \varepsilon$ olan noktaları da hareket etmez, çünkü orada $s_t = 1$ ya da $\mathbf{y} = \mathbf{0}$ olur. Demek ki $r_t$ ile $X_{c-\varepsilon}$ üzerindeki özdeşlik, her ikisinin de tanımlı olduğu yerde uyuşur. Birlikte, $X_{c-\varepsilon} \cup \bigcup e_i$ uzayının $\{ F \leq c - \varepsilon \}$ kümesinin ve dolayısıyla $X_{c+\varepsilon}$ uzayının bir deformasyon retraktı olduğunu gösterirler.

*Üçüncüden dördüncüye.* @thm:mrse-regular-interval gereğince $X_{c+\varepsilon}$, $X_b$ uzayının bir deformasyon retraktıdır.

*Birinciden ikinciye.* $\iota \colon X_a \to X_{c-\varepsilon}$ içerme dönüşümü olsun; bu, @thm:mrse-regular-interval gereğince bir homotopi denkliğidir. $j_i \colon S^{\lambda_i-1} \to X_a$, @prop:mrse-discs ile verilen, görüntüsü $S_-(p_i)$ olan gömme olsun. @lem:mrse-attach sonucunu hücrelere birbiri ardına uygulayalım. Madde 2 gereğince $\iota$, $j_i$ dönüşümleriyle hücreler yapıştırılmış $X_a$ ile $\iota j_i$ dönüşümleriyle hücreler yapıştırılmış $X_{c-\varepsilon}$ arasında bir homotopi denkliğine genişler. $D_-(p_i) \cap X_{c-\varepsilon}$ dairesel halkası, $X_{c-\varepsilon}$ içinde $\iota j_i$ dönüşümünden $e_i$ diskinin sınır dönüşümüne bir homotopidir. Demek ki lemmanın 1 numaralı maddesi $X_{c-\varepsilon} \cup \bigcup e_i$ uzayına bir denklik verir. @eq:mrse-k gereğince bu denklik $i$ numaralı hücrenin iç yarısını $e_i$ diskine, dış yarısını dairesel halkaya götürür. Demek ki bileşke, her hücre üzerinde bir $D^{\lambda_i} \to D_-(p_i)$ homeomorfizması, $X_a$ üzerinde ise içermedir. Demek ki bileşke, birinci uzayın ikinci uzaya içermesidir. Birinci uzay, $j_i$ dönüşümleriyle hücreler yapıştırılmış $X_a$ uzayıdır, çünkü $X_a$ kapalıdır ve diskler kompakttır.
:::

::: figure fig:mrse-attach {fig=g9-mrse-attach width=0.9}
@thm:mrse-cell için verilen ispat, bir eyer noktasında. (a) $X_{c-\varepsilon}$ kümesi ve iki parçanın arasına bir şerit ekleyen $\{ F \leq c - \varepsilon \}$ kümesi. Birlikte $X_{c+\varepsilon}$ uzayının bir deformasyon retraktıdırlar. (b) Şerit, düşey doğru parçaları boyunca $X_{c-\varepsilon}$ ile $e$ doğru parçasına büzülür.
:::

$f$ fonksiyonunun kendisi işe yaramazdı. $X_{c+\varepsilon}$ kümesi $p$'den uzakta da büyüktür ve orada akışın onu $X_{c-\varepsilon}$ kümesine indirmesi gerekir. $F$ fonksiyonu her ikisini aynı anda yapar, çünkü kritik değeri zaten $c - \varepsilon$ değerinin altındadır.

## Bütün kritik düzeyler

::: theorem thm:mrse-cw (Her kritik nokta için bir hücre) {lean="none: Mathlib has no Morse functions"}
$M$ sınırı olmayan bir manifold olsun ve $f \colon M \to \mathbb{R}$, alttan sınırlı olan ve sonlu sayıda kritik noktası bulunan [[proper-map|has]] bir Morse fonksiyonu olsun. O zaman $M$, her $\lambda$ için $\lambda$ boyutlu hücrelerinin sayısı tam olarak $c_\lambda$ olan sonlu bir CW kompleksine homotopi denktir; burada $c_\lambda$, $\lambda$ indeksli kritik noktaların sayısıdır. $a$ bir regüler değer ise, aynısı $M_a$ ve $M_a$ içindeki kritik noktalar için de geçerlidir.

Özel olarak her kapalı manifold, üzerindeki herhangi bir Morse fonksiyonunun her kritik noktası için bir hücresi olan sonlu bir CW kompleksinin homotopi tipine sahiptir.
:::

::: proof
$v_1 < \dots < v_m$ kritik değerler olsun. $a_0$, $f$'nin bütün değerlerinden küçük olmak üzere $a_0 < v_1 < a_1 < v_2 < \dots < v_m < a_m$ olacak şekilde regüler değerler seçelim. $f$ has olduğundan $f^{-1}([a, b])$ kümeleri kompakttır. Hücre sayıları doğru olan sonlu bir $K_j$ CW kompleksine bir $h \colon M_{a_j} \to K_j$ homotopi denkliği bulunduğunu tümevarımla gösteririz. $j = 0$ için her iki uzay da boştur.

@thm:mrse-cell gereğince $M_{a_{j+1}}$, $j_i$ dönüşümleriyle $\lambda_i$ boyutlu hücreler yapıştırılmış $M_{a_j}$ uzayına homotopi denktir. @lem:mrse-attach, madde 2 gereğince, $h j_i \colon S^{\lambda_i-1} \to K_j$ dönüşümleriyle hücreler yapıştırılmış $K_j$ uzayına homotopi denktir. Hücresel yaklaşım (@thm:cell-approximation) gereğince $h j_i$, $K_j$ kompleksinin $\lambda_i - 1$ boyutlu iskeletine giden bir dönüşüme homotoptur. Lemmanın 1 numaralı maddesi gereğince onun yerine bu dönüşümü kullanabiliriz. O zaman yeni $K_{j+1}$ uzayı bir CW kompleksidir: yeni hücrenin sınırı daha düşük boyutlu hücrelerin içindedir.

Şimdi $v_m < a \leq b$ olsun. O zaman $M_a$, $M_b$ uzayının bir deformasyon retraktıdır, bu yüzden $K_m$ her $a > v_m$ regüler değerine karşılık gelir. İki kritik değer arasındaki aynı akıl yürütme, $M_a$ hakkındaki önermeyi ispatlar. Geriye $a > v_m$ için $M_a$ ile $M$'yi karşılaştırmak kalır. $M$ kompakt ise $a$'yı $f$'nin maksimumundan büyük alalım. Genel durumda $\{ f > v_m \}$ açık kümesi üzerinde $\eta = \xi/(\xi f)$ olsun. $\eta$'nın, $a$ düzeyinin bir noktasında başlayan bir eğrisi boyunca $f$, $1$ hızıyla büyür. Eğri sonlu bir $T$ süresinden sonra bitseydi, kompakt $f^{-1}([a, a + T])$ kümesinin içinde kalırdı; bu, @prop:vff-escape ile çelişir. Demek ki eğri bütün zamanlar için vardır ve @eq:mrse-phi içindeki gibi, $f^{-1}(a) \times [a, \infty)$ uzayından $\{ f \geq a \}$ kümesine, $f$'nin ikinci koordinat olduğu bir difeomorfizma elde ederiz. Dolayısıyla $M_a$, $M$'nin bir deformasyon retraktıdır.
:::

Bu kompleks için hiçbir üçgenleme gerekmez ve hücrelerinin sayısı kritik noktaların sayısıdır, bu da küçük olabilir. Simidin bir üçgenlemesinde en az $42$ simpleks vardır, aşağıdaki kompleksin ise $4$ hücresi vardır.

::: example ex:mrse-torus-cells (Halkanın hücreleri)
Ayakta duran halka için kompleks bir noktayla başlar. $1$ indeksli iki nokta iki doğru parçası yapıştırır. Her birinin iki ucu da bağlantılı bir uzaydadır, bu yüzden iki çemberden oluşan bir buket elde ederiz. Son hücre, sınırı bukete bir ilmek boyunca yapıştırılmış bir disktir. Simidin homolojisi, bu ilmeğin $H_1$ içinde $0$ olduğunu gösterir. Teorem bunun hangi ilmek olduğunu söylemez ve onu bulmak için maksimumun $S_-(p)$ küresini daha alçak düzeylere kadar izlememiz gerekir.
:::

::: pitfall pit:mrse-homotopy (Homotopi farkıyla eşit)
$M$, $K$ kompleksine homotopi denktir, homeomorf değildir. $\mathbb{R}^n$ üzerindeki $|\mathbf{x}|^2$ fonksiyonunun bir kritik noktası vardır ve $K$ bir noktadır. Boyutların uyuştuğu kapalı $M$ için bile hücre sayıları $M$'yi belirlemez. Simidin de Klein şişesinin de sayıları $1, 2, 1$ olan bir Morse fonksiyonu vardır.
:::

Sonsuz sayıda kritik nokta hakkında bir açıklama: alttan sınırlı, has bir Morse fonksiyonunun her $M_a$ içinde sonlu sayıda kritik noktası vardır. Teorem gittikçe büyüyen $K_j$ kompleksleri verir ve bunların birleşimi, $M$'ye homotopi denk olan bir CW kompleksidir [@milnor1963, Kısım 3]. Bunu kullanmayız.

$\partial X = V \sqcup V'$ olan bir manifold üzerinde, @cor:mrse-cobordism içindeki $f$ fonksiyonu için de bir biçim vardır. Tümevarım boş kümeyle değil, $V \times [0, a]$ ile başlar. Demek ki $X$, her kritik nokta için bir tane olmak üzere hücreler yapıştırılmış $V$'ye homotopi denktir.

::: check chk:mrse-cells
1. Kapalı bağlantılı bir yüzey üzerindeki bir Morse fonksiyonunun $0$ indeksli tek bir, $1$ indeksli üç ve $2$ indeksli bir kritik noktası vardır. $a$, $1$ indeksli bütün noktaların üstünde ve maksimumun altında ise, $M_a$ homotopi farkıyla hangi uzaydır?
2. @thm:mrse-cell için verilen ispatta $\mu(0) > \varepsilon$ nerede, $\mu' > -1$ nerede kullanılır?
3. $\mathbb{R}$ üzerinde $f = x^2$ ve $c = 0$ için ispattaki dört uzay nedir?
:::
