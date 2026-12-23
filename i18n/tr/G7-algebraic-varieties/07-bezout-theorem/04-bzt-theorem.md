---
title: "Teorem"
source: content/G7-algebraic-varieties/07-bezout-theorem/04-bzt-theorem.md
source_hash: "f23320d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dereceli bir halka

$i_p(F, G)$ sayıları yerel halkalardan gelir. Toplamları, bütün düzlem için tek bir halkadan, $S = k[x, y, z]$ olmak üzere $S/(F, G)$ dereceli halkasından gelir. Derecesi $m$ olan formlar için, $0$ ile birlikte, $S_m$ yazarız ve $m < 0$ için $S_m = 0$ yazarız.

::: lemma lem:bzt-graded (İki eğrinin dereceli halkası) {lean="none: the dimensions of the graded pieces of S/(F, G) need the Koszul exact sequence of two forms without a common factor, which Mathlib does not give for graded pieces"}
$F, G \in S$, dereceleri $d, e \ge 1$ olan ve ortak çarpanı olmayan formlar ve $A = S/(F, G)$ olsun.

1. Bütün $m \ge d + e - 2$ için $\dim_k A_m = de$'dir.
2. $L$ bir doğrusal form olsun ve $F$, $G$ ve $L$'nin $\mathbb{P}^2$'de ortak sıfırı olmasın. $H \in S$ ve $LH \in (F, G)$ ise $H \in (F, G)$'dir.
:::

::: proof
*Madde 1.* $C \in S_{m - d - e}$ ve $(P, Q) \in S_{m - d} \times S_{m - e}$ için şu dönüşümleri ele alın:
$$ 0 \longrightarrow S_{m - d - e} \xrightarrow{\ C \,\mapsto\, (CG, -CF)\ } S_{m - d} \times S_{m - e} \xrightarrow{\ (P, Q) \,\mapsto\, PF + QG\ } S_m \longrightarrow A_m \longrightarrow 0 . $$ {#eq:bzt-koszul}
Bu dizi tamdır. $PF + QG = 0$ ise $G$, $PF$'yi böler, dolayısıyla $G$, $P$'yi böler. $P = CG$ ile $Q = -CF$ elde ederiz. Öteki yerler tanımlardan çıkar.

$D(j) = \frac{1}{2}(j + 1)(j + 2)$ koyun. $D(-1) = D(-2) = 0$ olduğundan bütün $j \ge -2$ için $\dim S_j = D(j)$'dir. $m \ge d + e - 2$ için dört derecenin hepsi en az $-2$'dir, dolayısıyla
$$ \dim A_m = D(m) - D(m - d) - D(m - e) + D(m - d - e) . $$
Bu ifadede $D$'nin sabit ve doğrusal kısımları birbirini götürür. $\frac{1}{2}j^2$ kısmı $\frac{1}{2}\bigl(m^2 - (m - d)^2 - (m - e)^2 + (m - d - e)^2\bigr) = de$ verir.

*Madde 2.* $L = z$ olan koordinatlar seçin ve $P \in S$ için $P_0 = P(x, y, 0)$ yazın. $zH = PF + QG$ olsun. O zaman $k[x, y]$'de $P_0F_0 + Q_0G_0 = 0$'dır. $F_0$ ve $G_0$ formlarının $\mathbb{P}^1$'de ortak sıfırı yoktur. Demek ki ikisi de sıfırdan farklıdır, çünkü ötekinin bir sıfırı vardır; ortak çarpanları da yoktur. Bu nedenle bir $C \in k[x, y]$ için $P_0 = CG_0$ ve $Q_0 = -CF_0$'dır. $P' = P - CG$ ve $Q' = Q + CF$ koyun. O zaman $P'F + Q'G = zH$ ve $P'_0 = Q'_0 = 0$'dır. Demek ki $z$, $P'$ ve $Q'$'yü böler ve $H = (P'/z)F + (Q'/z)G$'dir.
:::

İki kübik için $\dim A_m$, $m = 0, 1, 2, \dots$ iken $1, 3, 6, 8, 9, 9, 9, \dots$'dur. $9$ sayısı $m = 4 = d + e - 2$'de ortaya çıkar ve kalır.

## Sayım

Bu bölümün ana sonucu **projektif düzlem eğrileri için Bézout teoremi**dir (Bézout's theorem for projective plane curves).

::: theorem thm:bzt-bezout (Bézout) {lean="none: Mathlib has no intersection numbers of plane curves with their sum over the points of P^2, so Bezout's theorem has no statement there"}
$F, G \in k[x, y, z]$, dereceleri $d, e \ge 1$ olan ve ortak çarpanı olmayan formlar olsun. Katlı çarpanlara izin verilir ve karakteristik keyfîdir. O zaman $F$ ve $G$'nin $\mathbb{P}^2$'de yalnızca sonlu sayıda ortak noktası vardır ve
$$ \sum_{p \in \mathbb{P}^2} i_p(F, G) = de . $$
:::

İspat için, bütün ortak noktaları ıskalayan bir sonsuzdaki doğru seçeriz. O zaman $k[x, y]/(f, g)$ afin halkası onların hepsini görür. Onu $A_m$ parçalarıyla karşılaştırır ve yerel halkalara ayırırız.

::: proof
*Ortak noktalar sonlu sayıdadır.* Homojenlikten çıkarılmış $f$ ve $g$ hâllerinin ortak çarpanı yoktur (@lem:pvar-homogenization), dolayısıyla $V(f, g)$ sonludur (@prop:avar-plane-closed). Aynısı öteki iki afin parçada da geçerlidir.

*Onları ıskalayan bir doğru.* Verilen bir noktada sıfır olan doğrusal formlar, doğrusal formların $k^3$ uzayında bir düzlem oluşturur. $k$ cismi sonsuzdur, dolayısıyla sonlu sayıda düzlem $k^3$'ü örtmez. Bu nedenle bir $L$ doğrusal formu hiçbir ortak noktada sıfır olmaz. Formülün iki tarafı da koordinatlara bağlı değildir, dolayısıyla $L = z$ varsayabiliriz.

*Afin halka.* $B = k[x, y]/(f, g)$ koyun. $m \ge d + e - 2$ için şu doğrusal dönüşümü ele alın:
$$ \varphi_m : A_m \to B , \qquad H \mapsto H(x, y, 1) . $$
Bu dönüşüm birebirdir. Çünkü $H(x, y, 1) = af + bg$ ise, $z$'nin yüksek bir kuvvetiyle çarpma, $P, Q \in S$ ile $z^rH = PF + QG$ verir. @lem:bzt-graded lemmasının $r$ kez kullanılan 2. maddesi gereğince $H \in (F, G)$'dir. Demek ki $\varphi_m$'nin $B_m$ görüntüsünün boyutu $de$'dir. $H$ ve $zH$'nin görüntüsü aynı olduğundan $B_m \subseteq B_{m + 1}$'dir, dolayısıyla bütün $B_m$'ler eşittir. Her polinom, derecesi yüksek bir $H$ formu için $H(x, y, 1)$'dir. Demek ki $B = B_m$ ve $\dim_k B = de$'dir.

*Yerel halkalar.* $\dim_k B$ sonlu olduğundan $B$ bir Artin halkasıdır (@prop:nart-finite-algebra) ve maksimal ideallerindeki yerelleştirmelerinin çarpımıdır (@thm:nart-structure). $B$'nin maksimal idealleri $p \in V(f, g)$ noktalarına aittir (@thm:avar-dictionary). Yerelleştirme bölüm halkası almayla değişmelidir, dolayısıyla
$$ k[x, y]/(f, g) \;\cong\; \prod_{p \in V(f, g)} \mathcal{O}_p/(f, g)\mathcal{O}_p . $$ {#eq:bzt-product}
Soldaki boyut $de$'dir. Sağda boyut, $i_p(F, G)$ sayılarının toplamıdır. Öteki bütün noktalarda sayı $0$'dır.
:::

Demek ki iki eğri her zaman ve en çok $de$ noktada kesişir. Dereceleri $d$ ve $e$ olan ve $de$'den çok ortak noktası bulunan iki eğrinin ortak bir bileşeni vardır.

@eq:bzt-product çarpımı, hiçbir ortak noktası sonsuzdaki doğru üzerinde olmayan her $f, g$ çifti için geçerlidir. Bir sayımdan fazlasını söyler: her ortak noktada $(f, g)$ modülünde bir değer seçebiliriz ve bu değerlerin hepsini alan bir polinom vardır. Bunu @sec:bzt-noether kısmında kullanırız.

::: pitfall pit:bzt-points (Çarpımdan az nokta)
Teorem katlılıkla sayar ve noktalar sonsuzda olabilir. $yz^3 = x^4$ ve $yz^3 = x^4 + y^4$ eğrilerinin derecesi $4$'tür. Ortak bir noktada $y = 0$ ve sonra $x = 0$'dır. Demek ki yalnızca bir ortak nokta vardır ve bu noktanın sayısı $16$'dır.
:::

## Resültantlarla ispat

Daha eski ispatlar bir değişkeni yok eder ve noktaların nasıl bulunacağını gösterir. $[0 : 1 : 0]$ noktası ne $F$ ne de $G$ üzerinde olsun. Sonlu sayıda eğri $\mathbb{P}^2$'yi örtmediğinden buna bir koordinat değişikliğiyle ulaşabiliriz. O zaman
$$ F = \alpha y^d + a_1y^{d - 1} + \dots + a_d , \qquad G = \beta y^e + b_1y^{e - 1} + \dots + b_e , $$
ve burada $\alpha, \beta \in k$ sıfırdan farklıdır, $a_i, b_i \in k[x, z]$ derecesi $i$ olan formlardır ya da $0$'dır. $R(x, z) = \operatorname{Res}_y(F, G)$, $y$'ye göre resültant olsun (A5, @def:splf-resultant). Bu, Sylvester matrisinin determinantıdır (A5, @exr:splf-sylvester), dolayısıyla $a_i$ ve $b_i$ katsayılarının bir polinomudur. $[0 : 1 : 0]$'dan geçen doğrular $[a : c] \in \mathbb{P}^1$ olan $cx = az$ doğrularıdır.

::: proposition prop:bzt-resultant (Resültantın kökleri) {lean="none: Mathlib has the resultant of two polynomials, but not its homogeneous form in two variables with the orders of its zeros as sums of intersection numbers"}
$F, G \in k[x, y, z]$, dereceleri $d, e \ge 1$ olan ve ortak çarpanı olmayan formlar olsun ve $[0 : 1 : 0]$ hiçbirinin üzerinde olmasın. O zaman $R = \operatorname{Res}_y(F, G)$, $x$ ve $z$'nin derecesi $de$ olan, sıfırdan farklı bir formudur. $[a : c]$'deki sıfırının mertebesi, $p$, $cx = az$ doğrusunun noktalarını dolaşmak üzere, $\sum_p i_p(F, G)$'dir.
:::

::: proof
*Derece.* $k(x, z)$ üzerinde $y$'ye göre derecesi pozitif olan ortak bir çarpan, $k[x, z][y]$'de ilkel olarak alınabilir. O zaman $k[x, y, z]$'de $F$ ve $G$'yi böler (A4, @lem:pring-divides-primitive) ve bu dışlanmıştır. Demek ki $F$ ve $G$'nin $y$'ye göre ortak kökü yoktur ve $R \ne 0$'dır. $k(x, z)$'nin bir genişleme cisminde $\xi_1, \dots, \xi_d$, $F$'nin kökleri ve $\eta_1, \dots, \eta_e$, $G$'ninkiler olsun. Yeni bir $t$ değişkeni için $F(tx, y, tz) = t^dF(x, y/t, z)$'dir. Demek ki $F(tx, y, tz)$'nin kökleri $t\xi_i$'lerdir ve aynı biçimde $t\eta_j$'leri elde ederiz. Bu nedenle
$$ R(tx, tz) = \alpha^e\beta^d\prod_{i, j}(t\xi_i - t\eta_j) = t^{de}R(x, z) . $$

*Mertebe.* $c \ne 0$ olsun; $a \ne 0$ durumu, $x$ ile $z$ yer değiştirdiğinde aynıdır. $c = 1$ alabiliriz. $x$'in $x + az$'ye değişmesi $[0 : 1 : 0]$'ı sabit bırakır ve doğruyu $x = 0$'a taşır. Bu yüzden $a = 0$ olsun, $z = 1$ koyun ve $f, g \in k[x][y]$ homojenlikten çıkarılmış hâller olsun. $\Lambda = k[x]_{(x)}$ olsun; bu, asalı $x$ olan bir esas ideal bölgesidir. $\alpha$ bir tersinir eleman olduğundan $M = \Lambda[y]/(f)$, tabanı $1, y, \dots, y^{d - 1}$ olan serbest bir $\Lambda$-modüldür. $\mu : M \to M$, $g$ ile çarpma olsun. $y$ ile çarpmanın karakteristik polinomu, $z = 1$'de kökleri $\xi_i$ olan $f/\alpha$'dır. Demek ki $\det \mu = \prod_i g(\xi_i)$ ve
$$ R(x, 1) = \alpha^e \det \mu . $$

Smith normal biçimi gereğince (A4, @thm:snf-smith) $M$'nin, $\mu$'yü köşegen yapan tabanları vardır; elemanlar $u_i$ tersinir elemanlarıyla $u_ix^{n_i}$'dir. $\det \mu \ne 0$ olduğundan hiçbir eleman $0$ değildir. Demek ki $R(x, 1)$'in $0$'daki mertebesi $\sum n_i$'dir. Bu aynı zamanda, $\Lambda/(x^{n_i})$ uzaylarının bir toplamı olan $M/gM$'nin boyutudur.

$M/gM = \Lambda[y]/(f, g)$ halkasının boyutu sonludur ve bu halkada $x$'in bir kuvveti $0$'dır. Demek ki maksimal idealleri, $f$ ve $g$'nin $x = 0$ doğrusu üzerindeki $p$ ortak noktalarına aittir ve oradaki yerelleştirmesi $\mathcal{O}_p/(f, g)$'dir. @thm:nart-structure gereğince boyutu, bu doğru üzerindeki $i_p(f, g)$ sayılarının toplamıdır.
:::

Derecesi $de$ olan bir formun sıfırlarının mertebelerinin toplamı $de$'dir. Bu, @thm:bzt-bezout teoremini ikinci bir kez ispatlar.

::: example ex:bzt-ellipses (İki elips)
$k = \mathbb{C}$ olsun ve @ex:pvar-two-ellipses örneğinin $F = x^2 + 4y^2 - 4z^2$ ve $G = 4x^2 + y^2 - 4z^2$ koniklerini alın. $y$'ye göre bunlar, $a = x^2 - 4z^2$ ve $b = 4x^2 - 4z^2$ ile $4y^2 + a$ ve $y^2 + b$'dir. Birincinin kökleri $\eta^2 = -a/4$ olan $\pm\eta$'dır. Demek ki resültant şudur:
$$ R = 4^2\,(\eta^2 + b)^2 = (4b - a)^2 = 9(5x^2 - 4z^2)^2 . $$
$x = \pm 2/\sqrt{5}$'teki sıfırlarının mertebesi $2$'dir. Bunların her birinin üzerinde, her birinin sayısı $1$ olan iki ortak nokta vardır (@fig:bzt-resultant). Karakteristik $5$'te resültant $9 \cdot 16z^4$'tür ve bütün ortak noktalar $z = 0$ doğrusu üzerindedir.
:::

::: figure fig:bzt-resultant {fig=g7-bzt-resultant width=0.66}
İki elips ve altlarında, kendi ekseni üzerinde, resültantları $9(5x^2 - 4)^2$'nin grafiği. Çift katlı iki kökünün her biri iki ortak noktanın altındadır.
:::

::: check chk:bzt-theorem
1. Ortak çarpanı olmayan iki kuartiğin aynı $p$ noktasında, dört farklı teğetle, birer düğümü vardır. En çok kaç başka noktada kesişebilirler?
2. @thm:bzt-bezout teoreminin ispatı, $F$ ve $G$'nin ortak çarpanı olmadığını nerede kullanır?
3. $y - x^2$ ve $y^2 - x^3$'ün $\operatorname{Res}_y$ resültantını hesaplayın. Derecesi neden $2 \cdot 3$ vermez? Hangi nokta eksiktir?
:::
