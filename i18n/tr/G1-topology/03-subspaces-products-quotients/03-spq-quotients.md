---
title: Bölüm uzayları
source: content/G1-topology/03-subspaces-products-quotients/03-spq-quotients.md
source_hash: "98316c8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$ kümesi üzerinde bir $\sim$ denklik bağıntısı, sınıflarından oluşan $X/{\sim}$ bölüm kümesini ve her noktayı kendi sınıfına gönderen $q \colon X \to X/{\sim}$ dönüşümünü verir (@def:quotient-set). $X$ bir uzaysa, $X/{\sim}$ kümesine $q$'yu sürekli yapan en ince topolojiyi veririz.

::: definition def:spq-quotient (Bölüm topolojisi)
$X$, üzerinde bir $\sim$ denklik bağıntısı bulunan bir topolojik uzay olsun ve $q \colon X \to X/{\sim}$ bölüm dönüşümü olsun. $X/{\sim}$ üzerindeki **bölüm topolojisi** (quotient topology), $q$'nun varış topolojisidir: sınıflardan oluşan bir $V$ kümesi, ancak ve ancak $q^{-1}(V)$ kümesi $X$'te açıksa açıktır.
:::

::: lean def:spq-quotient
:::

$q^{-1}(V)$ kümesi, $V$ içindeki sınıfların birleşimidir. Yani $X/{\sim}$ uzayının bir açık kümesi, birleşimi $X$'te açık olan bir sınıf ailesidir. Çoğu zaman bir $Y$ uzayı ve ona giden bir dönüşüm zaten verilmiştir ve $Y$'nin böyle bir bölüm uzayı olup olmadığını bilmek isteriz.

::: definition def:spq-quotient-map (Bölüm dönüşümü)
Her $V \subseteq Y$ için, $V$ kümesi ancak ve ancak $f^{-1}(V)$ kümesi $X$'te açık ise $Y$'de açık oluyorsa, topolojik uzaylar arasındaki örten bir $f \colon X \to Y$ dönüşümüne **bölüm dönüşümü** (quotient map) denir.
:::

::: lean def:spq-quotient-map
:::

Bir bölüm dönüşümü süreklidir ve $Y$, $f$'nin varış topolojisine sahiptir. $f$ bir bölüm dönüşümüyse ve $x \sim x'$, $f(x) = f(x')$ anlamına geliyorsa, $x$'in sınıfını $f(x)$'e gönderen $X/{\sim} \to Y$ birebir örten dönüşümü bir homeomorfizmadır. Yani $Y$, $X$'in “aynı görüntü” bağıntısına göre bölüm uzayıdır. Varış topolojisi evrensel özelliği de verir, bu kez sınıflar üzerinde sabit olan dönüşümler için.

::: theorem thm:spq-quotient-universal (Bölüm uzayından çıkan dönüşümler)
$f \colon X \to Y$ bir bölüm dönüşümü olsun ve $g \colon X \to Z$ sürekli olsun, ayrıca her $f^{-1}(y)$ kümesi üzerinde sabit olsun. O zaman $h \circ f = g$ koşulunu sağlayan tek bir $h \colon Y \to Z$ dönüşümü vardır ve $h$ süreklidir. $g$ de bir bölüm dönüşümüyse ve ancak ve ancak $f(x) = f(x')$ ise $g(x) = g(x')$ oluyorsa, $h$ bir homeomorfizmadır.
:::

::: lean thm:spq-quotient-universal
:::

@exr:spq-quotient-universal alıştırması teoremi ispatlar. Teoremi kullanmak için bir dönüşümün bölüm dönüşümü olduğunu göstermenin yollarına ihtiyacımız var; sıradaki test birçok durumu kapsar.

::: proposition prop:spq-closed-surjection (Açık ya da kapalı örten dönüşümler)
Açık dönüşüm ya da kapalı dönüşüm olan sürekli bir $f \colon X \to Y$ örten dönüşümü bir bölüm dönüşümüdür.
:::

::: proof
$f^{-1}(V)$ açık olsun. $f$ örten olduğu için $f(f^{-1}(V)) = V$ olur. $f$ açıksa $V$ açıktır. $f$ kapalıysa $f(X \setminus f^{-1}(V)) = Y \setminus V$ kapalıdır, dolayısıyla yine $V$ açıktır. Öteki yön, $f$ sürekli olduğu için geçerlidir.
:::

::: lean prop:spq-closed-surjection
:::

N3'te, kompakt bir $K$ metrik uzayından bir metrik uzaya giden sürekli bir dönüşüm kapalıdır. $K$'nin kapalı bir alt kümesi kompakttır (@prop:cpt-closed-subset), görüntüsü kompakttır (@thm:mcont-compact-image) ve kompakt kümeler kapalıdır (@prop:cpt-closed-bounded). Bölüm 5 aynısını genel olarak kompakt uzaylar için ispatlar.

::: proposition prop:spq-circle (Bölüm uzayı olarak çember)
$[0, 1]$ üzerindeki $\sim$ bağıntısı $0$'ı $1$'e yapıştırsın ve başka hiçbir noktayı yapıştırmasın. O zaman $[0, 1]/{\sim}$, $S^1$ çemberine homeomorftur.
:::

::: proof
$[0, 1]$'den $S^1$ üzerine giden $w(t) = (\cos 2\pi t, \sin 2\pi t)$ dönüşümü süreklidir ve ancak ve ancak $t = t'$ ya da $\{ t, t' \} = \{ 0, 1 \}$ ise $w(t) = w(t')$ olur. $[0, 1]$ aralığı kompakttır (@thm:cpt-heine-borel), dolayısıyla $w$ kapalıdır ve @prop:spq-closed-surjection gereğince bir bölüm dönüşümüdür. @thm:spq-quotient-universal sonucunu $q$ ve $w$'ye uygulayın.
:::

Aynı ispat kare için de işler. $\sim$ bağıntısı $(s, 0)$'ı $(s, 1)$'e ve $(0, t)$'yi $(1, t)$'ye yapıştırsın. O zaman dört köşe tek bir sınıf oluşturur. $[0, 1]^2$'den $S^1 \times S^1 \subseteq \mathbb{R}^4$ üzerine giden $(s, t) \mapsto (w(s), w(t))$ dönüşümü sürekli ve kapalıdır ve tam da bu noktaları yapıştırır. Dolayısıyla $[0, 1]^2/{\sim}$, $S^1 \times S^1$'e homeomorftur. Bu, $T^2$ simididir. @fig:spq-torus içindeki resimde uzayda duran simit, resimdeki dönüşümle aynı ispat yoluyla onun bir başka kopyasıdır.

::: figure fig:spq-torus {fig=g1-spq-torus width=0.95}
İki adımda simit. (a) $a$ kenarlarını yapıştırmak kareyi bir tüpe sarar; üstte $a$ dikişi, iki uçta $b$ vardır. (b) İki uç çemberini yapıştırmak tüpü simit olacak şekilde büker.
:::

Bir karenin kenarlarının başka biçimlerde yapıştırılması, @fig:spq-gluing-words içindeki resimde olduğu gibi başka yüzeyler verir. Kenarları kareyi bir kez dolaşarak okuruz ve $a b a^{-1} b^{-1}$ gibi bir kenar kelimesi yapıştırmayı kaydeder. Bir harf, okları örtüşecek biçimde yapıştırılan bir kenar çiftini belirtir; $-1$ üssü de okuma yönüne ters bakan bir oku belirtir. $a b a^{-1} b$ kelimesi Klein şişesini, $a b a b$ kelimesi projektif düzlemi verir. Yalnızca iki karşılıklı kenar çevrilerek yapıştırılırsa, @fig:spq-mobius içindeki resimde gösterilen Möbius şeridi elde edilir. Bu şeridin tek yüzü ve tek kenarı vardır.

::: figure fig:spq-gluing-words {fig=g1-spq-gluing-words width=1}
Kenar kelimeleriyle dört kare; sol alt köşeden başlayarak kareyi dolaşacak biçimde okunur. Aynı harfli kenarlar okları örtüşecek biçimde yapıştırılır; gri kenarlar serbest kalır. (a) Simit, $a b a^{-1} b^{-1}$. (b) Klein şişesi, $a b a^{-1} b$. (c) Projektif düzlem, $a b a b$. (d) Möbius şeridi.
:::

::: figure fig:spq-mobius {fig=g1-spq-mobius width=0.6}
Uzayda Möbius şeridi. Kalın çizilen kenarı, kapanmadan önce iki kez dolanan tek bir çemberdir. İnce çember şeridin ortasından geçer.
:::

Möbius şeridi ve simit $\mathbb{R}^3$ içinde durur. Klein şişesi ve projektif düzlem $\mathbb{R}^3$ içine gömülmez, ama bunun ispatı bu cildin ötesinde araçlar ister. Her biri $\mathbb{R}^4$ içine gömülür.

İkinci tür yapıştırma, bütün bir kümeyi bir noktaya büzer. $A \subseteq X$ için, $A$'nın bütün noktalarını tek bir sınıfa ve öteki her noktayı ayrı bir sınıfa koyan bağıntı $X/A$ uzayını verir. $[0, 1]/\{ 0, 1 \}$ aralığı, @prop:spq-circle içindeki çemberdir. Aynı biçimde, sınır çemberi büzülmüş kapalı $D^2$ diski küredir: şu dönüşüm
$$ g(r \cos\theta, r \sin\theta) = (\sin \pi r \cos\theta, \sin \pi r \sin\theta, -\cos \pi r) $$
$D^2$'yi $S^2$ üzerine gönderir, sınır çemberini kuzey kutbuna gönderir ve açık disk üzerinde birebirdir. Dönüşüm sürekli ve kapalıdır, dolayısıyla $D^2/S^1 \cong S^2$ olur (@fig:spq-collapse).

::: figure fig:spq-collapse {fig=g1-spq-collapse width=0.85}
(a) Sınır çemberi $S^1$ kalın çizilmiş kapalı $D^2$ diski. (b) $g$ dönüşümü merkez etrafındaki çemberleri enlem çemberlerine, bütün sınır çemberini ise kuzey kutbu $N$'ye gönderir. Böylece $D^2/S^1$ küredir.
:::

Bölüm uzayları kötü davranabilir. $\mathbb{R}$'nin bir bölüm uzayı aşikâr topolojiye sahip olabilir (@exr:spq-r-mod-q) ve iki bölüm dönüşümünün çarpımının bir bölüm dönüşümü olması gerekmez. Bir bölüm uzayının bir alt uzayının da bölüm topolojisine sahip olması gerekmez. Evrensel özellik her durumda geçerlidir ve asıl iş, verilen bir dönüşümün bölüm dönüşümü olduğunu ispatlamaktır.

::: check chk:spq-quotients
1. $f \colon \mathbb{R} \to \{ 0, 1 \}$, $x < 0$ ise $x$'i $0$'a, $x \ge 0$ ise $1$'e göndersin. $f$'yi bir bölüm dönüşümü yapan, $\{ 0, 1 \}$ üzerindeki topolojiyi bulun.
2. $Y$ boş değilken $p_1 \colon X \times Y \to X$ izdüşümünün bir bölüm dönüşümü olduğunu gösterin.
3. $[0, 1]/[0, \tfrac12]$ hangi uzaydır?
:::
