---
title: Normal aileler ve Fatou kümesi
source: content/N10-dynamical-systems/13-julia-sets/07-jul-link-n5.md
source_hash: "0caa0376"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Normal aileler ve Fatou kümesi {#sec:jul-normal link=N5}

Bu kısım, önceki kısımlarda ifade edilenleri ispatlamak için N5'in karmaşık analizini kullanır: Fatou'nun çeken çevrimler hakkındaki teoremini (@rem:jul-one-cycle) ve geri yörüngelerin yoğunluğunu. Araç, N5, Bölüm 10'daki normal ailedir. Orada bir $U$ açık kümesi üzerindeki holomorf fonksiyonlardan oluşan bir aile, içindeki her dizinin $U$'nun kompakt alt kümelerinde düzgün yakınsayan bir alt dizisi varsa normaldir. Yinelemeler için $\infty$'a yakınsamaya da izin veririz: her kompakt $B \subseteq U$ için $\min_B |g_k| \to \infty$ ise $g_k$ dizisi yerel düzgün olarak $\infty$'a yakınsar. Bu genişletilmiş anlamla, $f^n$, $n \ge 1$, yinelemelerinin üzerinde normal bir aile oluşturduğu açık bir komşuluğu olan $z$ noktalarının $F_c$ kümesine $f_c$'nin **Fatou kümesi** (Fatou set) denir.

::: proposition prop:jul-fatou (Fatou kümesi ve Julia kümesi)
$F_c = \mathbb{C} \setminus J_c$.
:::

::: proof
$z \in A(\infty)$ olsun ve $B$, $A(\infty)$ açık kümesi içinde $z$ merkezli kapalı bir daire olsun. $B$'nin her noktasının, sabit sayıda adımdan sonra $D_R$'nin dışında kalan açık bir komşuluğu vardır. Bunların sonlu tanesi $B$'yi örter, dolayısıyla bir $f^N$, $B$'yi $D_R$'nin dışına gönderir ve @thm:jul-escape gereğince $B$ üzerinde düzgün olarak $f^n \to \infty$ olur. $z \in \operatorname{int} K_c$ olsun ve $z$ merkezli açık bir $U \subseteq K_c$ dairesi alalım. O zaman $U$ üzerinde her $n$ için $|f^n| \le R$ olur ve N5, Bölüm 10'daki Montel teoremi aileyi normal yapar. Son olarak $z \in J_c$ ve $U$, $z$ merkezli herhangi bir açık daire olsun. $|f^{n_k}(z)| \le R$ olduğundan bir $f^{n_k}$ alt dizisi $U$ üzerinde $\infty$'a ıraksayamaz. Sonlu bir fonksiyona da yakınsayamaz, çünkü $U$, $f^{n_k} \to \infty$ olan $A(\infty)$'dan bir nokta içerir. Demek ki $z \notin F_c$ olur.
:::

Önerme, yörüngeler hakkındaki bir ifadeyi dönüşüm aileleri hakkında bir ifadeye çevirir. Fatou kümesinde yakın yörüngeler, izin verilen limitler farkıyla, düzgün biçimde yakın kalır. $J_c$ üzerinde ise daire ne kadar küçük olursa olsun yinelemelerin hiçbir alt dizisi yakınsamaz. Bu, başlangıç koşullarına hassas bağımlılığın karmaşık biçimidir ve Fatou ile Julia iki kümeyi ilk kez böyle tanımlamıştır. N41'de rasyonel dönüşümlere taşınan tanım, normal ailelerle verilen tanımdır. Bu dönüşümlerde $A(\infty)$ rolünü oynayan bir $\infty$ noktası yoktur.

## Geri yörüngeler ve yalıtılmış noktalar

Montel'in daha güçlü teoremi, $U$ üzerinde $\mathbb{C}$'nin aynı iki değerini almayan holomorf fonksiyonlardan oluşan her ailenin genişletilmiş anlamda normal olduğunu söyler [@milnor2006]. N5 yalnızca sınırlı durumu ispatlar, bu yüzden bunu Milnor'dan alırız. $U$ açık bir küme olsun ve $U \cap J_c$ boş olmasın. @prop:jul-fatou gereğince yinelemeler $U$ üzerinde normal değildir, dolayısıyla $f^n(U)$, $n \ge 1$, kümelerinin birleşiminin dışında en çok bir $a$ noktası kalır. Dışarıda bir $a$ kalıyorsa $a$'nın her ters görüntüsü de dışarıda kalır, yani $f^{-1}(a) = \{a\}$ olur ve bu $a = c = 0$ olmasını zorunlu kılar. Ama $0 \notin J_0$. Demek ki her $w \in J_c$, bir $u \in U$ ve $n \ge 1$ için $f^n(u)$'dur ve @thm:jul-invariant gereğince $u \in J_c$'dir. $w$'nin geri yörüngesi, $J_c$ ile kesişen her açık kümeyle kesişir. Bu, @sec:jul-properties kısmındaki olgu 2'dir.

Olgu 1 için $z_0 \in J_c$ olsun ve $U$, $z_0$ merkezli açık bir daire olsun. Her $n \ge 1$ için $f^n(z_0) \ne w$ olacak biçimde bir $w \in J_c$ seçin. $z_0$ periyodik değilse $w = z_0$ alın. $z_0$ periyodik ise $z_0 \ne c$ olur, çünkü aksi hâlde $0$ onun çevrimi üzerinde yer alır, çevrim süperçeken olur ve $J_c$'nin dışında kalır. Bu durumda $z_0$'ın iki ters görüntüsü vardır, biri kendi çevrimi üzerindedir ve $w$'yi diğeri olarak alırız. Onun yörüngesi çevrime girer, dolayısıyla periyodik değildir ve hiçbir $f^n(z_0)$, $w$'ye eşit olmaz. Önceki paragraf gereğince $u \in U \cap J_c$ ve $n \ge 1$ için $w = f^n(u)$ olur ve $w$'nin seçimi gereğince $u \ne z_0$'dır. Demek ki $z_0$, $J_c$ içinde yalıtılmış değildir.

## Tek bir çeken çevrim

::: proposition prop:jul-one-cycle (Fatou)
$f_c$'nin çeken bir çevrimi varsa, $0$'ın yörüngesi bu çevrime yakınsar.
:::

::: proof
Çarpanı $\lambda$ olan çeken bir $z^*$ sabit noktasını ele alırız. $\lambda = 0$ ise $z^* = 0$ olur. $0 < |\lambda| < 1$ olsun ve $A$, havzanın $z^*$'ı içeren bileşeni, yani doğrudan havza olsun. O zaman $f(A) \subseteq A$ olur, çünkü $f(A)$ bağlantılıdır, $z^*$'ı içerir ve havzanın içinde yer alır. $\gamma$, $A$ içinde kapalı bir eğri ise $\gamma$ üzerinde düzgün olarak $f^n \to z^*$ olur ve $f^n - z^*$ fonksiyonuna uygulanan maksimum modül ilkesi (N5, Bölüm 4) aynı sonucu $\gamma$'nın çevrelediği bölgede de verir. Dolayısıyla $A$'nın boşluğu yoktur. $0$'ın yörüngesinin $z^*$'a yakınsamadığını varsayalım. O zaman $c \notin A$ olur, yani $z \mapsto z - c$ fonksiyonunun $A$ üzerinde sıfırı yoktur ve $A$ üzerinde holomorf bir karekökü vardır (N5, Bölüm 3). Doğru işaretle bu, $A$ üzerinde $\varphi(z)^2 + c = z$ ve $\varphi(z^*) = z^*$ koşullarını sağlayan bir $\varphi$ verir. Yukarıdaki gibi $\varphi(A) \subseteq A$ olur. O zaman $\varphi^n$, $z^*$ merkezli $r$ yarıçaplı bir daireyi $D_R$ içine gönderir, oysa $(\varphi^n)'(z^*) = \lambda^{-n}$'dir. Cauchy kestirimleri (N5, Bölüm 4) her $n$ için $|\lambda|^{-n} \le R/r$ verir ve bu yanlıştır.
:::

Periyodu $p$ olan bir çevrim için aynı ispat, $f$ yerine $f^p$ ile işler. Kritik değerleri $c, f(c), \ldots, f^{p-1}(c)$'dir. Bunların hiçbiri çevrimin bir noktasının doğrudan havzasında yer almıyorsa monodromi teoremi (N5, Bölüm 12) bu havza üzerinde $f^p$'nin bir ters dalını verir. Böylece $0$'ın yörüngesi her çeken çevrime yakınsar ve en çok bir çeken çevrim vardır.

## Newton yöntemi ve rasyonel dönüşümler

Karmaşık düzlemdeki yineleme, bir $p$ polinomu için $N(z) = z - p(z)/p'(z)$ Newton yöntemiyle başladı. Bu bir rasyonel dönüşümdür. $z^2 - 1$ için Newton dönüşümü $N(z) = (z^2 + 1)/(2z)$'dir ve $w = (z - 1)/(z + 1)$ Möbius dönüşümü şunu verir:
$$ \frac{N(z) - 1}{N(z) + 1} = \frac{(z - 1)^2}{(z + 1)^2} = w^2 . $$
Yani $N$, kare alma dönüşümüne eşleniktir ve $z_0$'dan başlayan $n$. Newton adımında $w_n = w_0^{2^n}$ olur. $1$ kökünün yakınında $w$ niceliği, $z - 1$ hatasının yaklaşık yarısıdır, dolayısıyla hatanın her adımda kabaca karesi alınır. Bu, Newton yönteminin karesel yakınsamasıdır ve burada bütün düzlemde görülür. $1$ kökünün havzası $|w| < 1$, yani $\operatorname{Re} z > 0$ yarı düzlemidir ve Julia kümesi, $J_0$ çemberinin görüntüsü olan sanal eksendir. $z^3 - 1$ için dönüşüm şudur:
$$ N(z) = z - \frac{z^3 - 1}{3z^2} = \frac{2z^3 + 1}{3z^2} , $$
$1$'in her küpkökü $N$'nin süperçeken bir sabit noktasıdır ve Cayley 1879'da yöntemin verilen bir başlangıçtan hangi kökü bulduğunu sormuştur [@cayley1879]. İkinci dereceden polinomlarda cevap, yukarıdaki gibi, her kökün tarafındaki yarı düzlemdir. Üçüncü dereceden polinom için @fig:jul-newton içindeki resim cevabı gösterir: ortak sınırı $N$'nin Julia kümesi olan üç havza. Bir havzanın sınırındaki her nokta diğer ikisinin sınırında da yer alır, çünkü bir rasyonel dönüşümde Julia kümesi, her çeken çevrimin havzasının sınırıdır [@milnor2006]. $[-2, 2]^2$ karesinin $400 \times 400$ noktalık bir ızgarasında Go paketi, $1$'in havzasında $56504$ nokta ve diğerlerinin her birinde $51748$ nokta bulur. Fatou ve Julia'nın teorisi Riemann küresi üzerindeki rasyonel dönüşümleri kapsar [@julia1918; @fatou1919] ve N41 bunu ele alır.

::: figure fig:jul-newton {fig=n10-jul-newton panels=1 width=0.8}
$z^3 = 1$ için Newton yöntemi: her havza, kendi $w$ kökü için $|N^{12}(z) - w| = 0.3$ eğrisinin içidir. $1$ için açık, $e^{2\pi i/3}$ için orta, $e^{4\pi i/3}$ için koyu renk kullanılmıştır. Ortak sınırın yakınındaki beyaz şeritler, $12$ adımdan sonra hâlâ bir köke uzak olan noktalardır.
:::
