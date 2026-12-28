---
title: "Üç modelin bölüm uzayları"
source: content/G6-riemann-surfaces/09-uniformization/06-unfm-quotients.md
source_hash: "c73086a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Basit bağlantılı olmayan bir Riemann yüzeyinin basit bağlantılı bir örtü uzayı vardır ve bu, üç modelden biridir. Demek ki her Riemann yüzeyi $\mathbb{P}^1$'in, $\mathbb{C}$'nin ya da $\mathbb{D}$'nin bir otomorfizmalar grubuna göre bölüm uzayıdır.

## Bir modelle örtme

::: lemma lem:unfm-cover (Riemann yüzeylerinin örtüleri) {lean="none: Mathlib has covering maps but does not lift a complex manifold structure along them"}
$X$ bir Riemann yüzeyi ve $\pi \colon Y \to X$, $Y$ bağlantılı olmak üzere, bir örtü dönüşümü olsun. O zaman $Y$'nin, $\pi$'yi holomorf yapan yalnız bir karmaşık yapısı vardır. Bu yapıyla $Y$ bir Riemann yüzeyidir, $\pi$ yerel olarak biholomorftur ve $X$'e giden holomorf bir dönüşümün $Y$'ye her sürekli yükseltmesi holomorftur.
:::

::: proof
$U_1, U_2, \dots$, $X$'i örten, düzgün örtülen sayılabilir sayıda koordinat diski, $z_n$'ler de haritaları olsun. $U_n$'nin üzerindeki her $V$ yaprağında $z_n \circ \pi$ haritasını alın. Bir harita değişimi yerel olarak $z_m \circ z_n^{-1}$'dir, dolayısıyla holomorftur. $\pi$ bu haritalarda yerel olarak birim dönüşüm olduğundan son iki iddia buradan çıkar. Yapı biriciktir: $\pi$ bir yapı için holomorf ise yerel olarak birebirdir, dolayısıyla $z_n \circ \pi$ dönüşümleri bu yapının haritalarıdır.

$X$ Hausdorff olduğundan $Y$'nin görüntüleri farklı olan iki noktasının ayrık komşulukları vardır; görüntüsü aynı olan iki nokta ise ayrık yapraklardadır. Geriye sayılabilir bir taban bulmak kalır. Her yaprağın böyle bir tabanı vardır, dolayısıyla yalnızca sayılabilir sayıda yaprak olması yeter. Verilen bir $V$ yaprağı $U_m$'nin üzerindeki en çok sayılabilir sayıda yaprakla kesişir, çünkü bunlar $V$'den ayrık açık kümeler keser. Demek ki bir yapraktan, komşuları kesişen sonlu bir zincirle ulaşılabilen yapraklar sayılabilir sayıdadır. Bunların birleşimi açıktır, öteki yaprakların birleşimi de açıktır. $Y$ bağlantılı olduğundan başka yaprak yoktur.
:::

::: theorem thm:unfm-quotients (Bölüm uzayı olarak Riemann yüzeyleri) {lean="none: the proof uses the uniformization theorem and the lifted structure on a covering, which Mathlib does not have"}
$X$ bir Riemann yüzeyi olsun.

1. $M$, $\mathbb{P}^1$, $\mathbb{C}$ ve $\mathbb{D}$'den biri olmak üzere, bir $\pi \colon M \to X$ holomorf örtü dönüşümü vardır. $M$ modelini $X$ belirler.
2. $\Gamma$, $M$'nin $\pi \circ g = \pi$ olan $g$ otomorfizmalarının grubu olsun. Bir örtü uzayı etkisiyle etki eder, dolayısıyla $\Gamma$'daki hiçbir $g \neq 1$'in sabit noktası yoktur. $\pi$ dönüşümü bir $M/\Gamma \to X$ homeomorfizması verir ve $\Gamma \cong \pi_1(X)$'tir.
3. $\pi' \colon M' \to X'$ ve $\Gamma'$, ikinci bir $X'$ Riemann yüzeyine ait olsun. O zaman $X$ ile $X'$ ancak ve ancak $M = M'$ ve bir $g \in \operatorname{Aut}(M)$ için $\Gamma' = g \Gamma g^{-1}$ ise biholomorftur.
:::

::: proof
1. Bir yüzey yerel olarak bir disktir, dolayısıyla $X$'in basit bağlantılı bir örtü uzayı vardır (@thm:covr-universal). @lem:unfm-cover gereğince bu, basit bağlantılı bir Riemann yüzeyidir ve @thm:unfm-uniformization gereğince bir modele biholomorftur. @thm:covr-universal gereğince $X$'in herhangi iki basit bağlantılı örtü uzayı izomorftur. İzomorfizma bir yükseltmedir, dolayısıyla @lem:unfm-cover gereğince biholomorftur. Demek ki $M$ belirlenmiştir.
2. Bir güverte dönüşümü $\pi$'nin bir yükseltmesidir, dolayısıyla holomorftur ve $\Gamma$ güverte grubudur. Demek ki @thm:covr-deck-group gereğince $\Gamma \cong \pi_1(X)$'tir. $\pi(y) = \pi(y')$ olsun. @cor:covr-simply-connected-lift gereğince $\pi$'nin, $g(y) = y'$ olan bir $g \colon M \to M$ yükseltmesi vardır. $y' \mapsto y$ olan yükseltme @prop:covr-unique-lift gereğince onun tersidir. Demek ki $\Gamma$ her lif üzerinde geçişli etki eder. $\pi$ örtü dönüşümü açık ve örtendir, dolayısıyla bir $M/\Gamma \to X$ homeomorfizması verir. $V$, düzgün örtülen bir kümenin üzerindeki bağlantılı bir yaprak olsun. $gV$, $V$ ile kesişirse $\pi$, $V$ üzerinde birebir olduğundan $g$, $V$'nin bir noktasını sabit bırakır ve @prop:covr-unique-lift gereğince $g = 1$'dir. Demek ki etki bir örtü uzayı etkisidir.
3. $F \colon X \to X'$ biholomorf olsun. @cor:covr-simply-connected-lift gereğince $F \circ \pi$ ve $F^{-1} \circ \pi'$ dönüşümlerinin, taban noktalarını uyumlu seçersek birbirinin tersi olan $g \colon M \to M'$ ve $g' \colon M' \to M$ yükseltmeleri vardır. Bunlar holomorftur. Demek ki $M = M'$'dir ve $g$, $\pi' \circ g = F \circ \pi$ olan bir otomorfizmadır. Demek ki $g \Gamma g^{-1} = \Gamma'$'dır. Tersine, $g \Gamma g^{-1} = \Gamma'$ ise $g$, $\Gamma$'nın yörüngelerini $\Gamma'$'nın yörüngeleri üzerine gönderir. Demek ki birebir örten bir $X \to X'$ dönüşümü verir ve yerel yapraklarda bu dönüşüm $\pi' \circ g \circ \pi^{-1}$'dir; bu holomorftur, tersi de öyledir.
:::

::: definition def:unfm-hyperbolic-surface (Hiperbolik Riemann yüzeyi)
Basit bağlantılı örtü uzayı $\mathbb{D}$'ye biholomorf olan bir Riemann yüzeyine **hiperbolik Riemann yüzeyi** (hyperbolic Riemann surface) denir.
:::

::: lean def:unfm-hyperbolic-surface
:::

## Liste

::: proposition prop:unfm-list (Riemann yüzeylerinin listesi) {lean="none: the proof uses that each Riemann surface is a quotient of its universal cover, which rests on the uniformization theorem that Mathlib does not have"}
$X$ bir Riemann yüzeyi olsun.

1. $X$ hiperbolik değilse $\mathbb{P}^1$'e, $\mathbb{C}$'ye, $\mathbb{C} \setminus \{ 0 \}$'a ya da bir $\mathbb{C}/\Lambda$ simidine biholomorftur.
2. $X$ hiperbolik ve $\pi_1(X)$ değişmeli ise $\pi_1(X)$ aşikârdır ya da sonsuz devirlidir.
3. $X$, cinsi $g$ olan kompakt bir yüzey ise $g = 0$ için $X \cong \mathbb{P}^1$'dir, $g = 1$ için $X$ bir $\mathbb{C}/\Lambda$ simididir ve $g \geq 2$ için $X$ hiperboliktir.
4. $\mathbb{C} \setminus \{ 0, 1 \}$ yüzeyi hiperboliktir.
:::

::: proof
@thm:unfm-quotients teoremindeki $\pi \colon M \to X$'i ve $\Gamma$'yı kullanırız.

1. $M = \mathbb{P}^1$ ise @prop:unfm-models gereğince $\Gamma$ aşikârdır ve $X \cong \mathbb{P}^1$'dir. $M = \mathbb{C}$ olsun. Aynı önerme gereğince $\Gamma$, $z \mapsto z + b$ ötelemelerinden oluşur. $b$ sayıları $\mathbb{C}$'nin bir alt grubunu oluşturur. $\Gamma$ bir örtü uzayı etkisiyle etki ettiğinden $0$'ın yakınında $b \neq 0$ olan bir $b$ yoktur, dolayısıyla alt grup ayrıktır. Bu alt grup $\{ 0 \}$, bir $\mathbb{Z} b$ grubu ya da bir $\Lambda$ kafesidir (@exr:ell-period-group). Birinci durumda $X \cong \mathbb{C}$'dir. İkinci durumda $z \mapsto e^{2 \pi i z / b}$, @ex:rsurf-cylinder örneğindeki gibi $X \cong \mathbb{C} \setminus \{ 0 \}$ verir. Üçüncü durumda $X \cong \mathbb{C}/\Lambda$'dır.
2. $\mathbb{D}$ yerine $H$ alın. @prop:conf-half-plane-automorphisms gereğince $\Gamma$'nın elemanları, katsayıları gerçek ve $ad - bc = 1$ olan $T(z) = \frac{az + b}{cz + d}$ dönüşümleridir. $T \in \Gamma$, $T \neq 1$ olsun. Bir sabit nokta $c z^2 + (d - a) z - b = 0$'ı sağlar. Bu denklemin $H$'de çözümü yoktur, dolayısıyla birbirinin eşleniği olan iki çözümü yoktur. Demek ki $T$'nin $\mathbb{R} \cup \{ \infty \}$ üzerinde bir ya da iki sabit noktası vardır, başka yerde yoktur. $\operatorname{Aut}(H)$'de bir eşlemeden sonra bunlar $\infty$'dur ya da $0$ ile $\infty$'dur. Her $S \in \Gamma$, $T$ ile değişmelidir, dolayısıyla $T$'nin sabit noktalarını kendi aralarında permüte eder.

   $T$ yalnızca $\infty$'u sabit bırakıyorsa gerçek bir $b \neq 0$ ile $T(z) = z + b$ ve $\lambda > 0$ ile $S(z) = \lambda z + \mu$'dür. $ST = TS$'den $\lambda b = b$ elde ederiz, dolayısıyla $S$ gerçek bir ötelemedir. $T$, $0$'ı ve $\infty$'u sabit bırakıyorsa $\kappa > 0$ ve $\kappa \neq 1$ ile $T(z) = \kappa z$'dir. $S$, $0$ ile $\infty$'un yerini değiştirseydi $\mu > 0$ ile $- \mu / z$ olurdu ve $i \sqrt{\mu}$'yü sabit bırakırdı. Demek ki $\mu > 0$ ile $S(z) = \mu z$'dir. Her iki durumda $\Gamma$, $\mathbb{R}$'nin bir alt grubuna izomorftur; ikinci durumda $\mu \mapsto \log \mu$ ile. $\Gamma$ bir örtü uzayı etkisiyle etki ettiğinden bu alt grup ayrıktır. Demek ki $\mathbb{Z} b$'dir (@exr:ell-period-group).
3. $g = 0$ ise $X$, $S^2$'ye homeomorftur, dolayısıyla basit bağlantılı ve kompakttır ve @thm:unfm-uniformization gereğince $X \cong \mathbb{P}^1$'dir. $g = 1$ ise $\pi_1(X) \cong \mathbb{Z}^2$'dir (@prop:svk-surfaces). Madde 2 gereğince $X$ hiperbolik değildir ve madde 1'in listesinde bu grubu olan yalnızca simittir. $g \geq 2$ ise $\pi_1(X)$ değişmeli değildir (@exr:svk-genus-onto-free), ama madde 1'in bütün yüzeylerinin grupları değişmelidir.
4. $\pi_1(\mathbb{C} \setminus \{ 0, 1 \})$ grubu iki üreteç üzerinde serbesttir (@ex:svk-figure-eight), dolayısıyla değişmeli değildir. Şimdi madde 3'teki gibi akıl yürütün.
:::

Demek ki Riemann yüzeylerinin çoğu hiperboliktir. @fig:unfm-quotient-list listeyi gösterir.

::: figure fig:unfm-quotient-list {fig=g6-unfm-quotient-list width=1.0}
Basit bağlantılı örtü uzaylarına göre Riemann yüzeyleri. Üst satır: küre yalnızca kendisini örter. Orta satır: düzlem kendisini, delinmiş düzlemi ve simitleri örter. Alt satır: disk kendisini, halkaları ve, başka birçok yüzeyin yanında, iki noktası çıkarılmış düzlemi ve cinsi $g \geq 2$ olan her kompakt yüzeyi örter. Burada cins $2$ çizilmiştir.
:::

::: example ex:unfm-running (Listedeki ana örnek yüzeyler)
$\mathbb{P}^1$ küresi kendi örtü uzayıdır ve bir $\mathbb{C}/\Lambda$ simidi $\mathbb{C}$ tarafından örtülür. $y^2 = x^5 - 1$ yüzeyinin cinsi $2$, Klein kuartiğinin cinsi $3$'tür (@prop:brc-klein-automorphisms), dolayısıyla ikisi de $\mathbb{D}/\Gamma$'dır. Derecesi $d$ olan Fermat eğrisinin cinsi $\frac{(d - 1)(d - 2)}{2}$'dir (@prop:brc-plane-curve-genus). Demek ki $d = 1$ ve $d = 2$ için $\mathbb{P}^1$, $d = 3$ için bir simittir ve $d \geq 4$ için hiperboliktir. Teorem, bir $\Gamma$ grubunun var olduğunu söyler. Üreteçlerinin adını vermez. Bölüm 10 böyle grupları diskin döşemelerinden bulur.
:::

::: example ex:unfm-rings (Dairesel halkalar)
$\lambda > 1$ için $\Gamma$, $H$'nin $z \mapsto \lambda^n z$ dönüşümlerinin grubu olsun. $\log$, $H$ üzerinde $0 < \operatorname{Im} \log z < \pi$ olan dal olsun ve şunu koyun:
$$ w = \exp \Big( \! - \frac{2 \pi i}{\log \lambda} \log z \Big) , \qquad |w| = \exp \Big( \frac{2 \pi \arg z}{\log \lambda} \Big) . $$ {#eq:unfm-ring}
İki noktanın $w$'si, ancak ve ancak logaritmaları $\log \lambda$'nın bir katı kadar farklıysa, yani noktalar aynı yörüngedeyse aynıdır. Demek ki $H/\Gamma$, $R = e^{2 \pi^2 / \log \lambda}$ ile $1 < |w| < R$ halkasıdır. Eşlenik grupların üreteçlerinin izi, $\sqrt{\lambda} + 1/\sqrt{\lambda}$, işaret farkıyla aynıdır, dolayısıyla $\lambda$'yı $\Gamma$ belirler. @thm:unfm-quotients teoreminin 3. maddesi gereğince farklı $R$'leri olan halkalar biholomorf değildir. $z \mapsto z + n$ dönüşümlerinin grubu, $w = e^{2 \pi i z}$'yi ve $0 < |w| < 1$ delinmiş diskini verir.
:::

::: check chk:unfm-quotients
1. Üç noktası çıkarılmış $\mathbb{C}$'yi hangi model örter? Bir noktası çıkarılmış bir simidi hangisi örter?
2. Neden $\pi_1(X) \cong \mathbb{Z}/2$ olan bir Riemann yüzeyi yoktur?
3. $1 < |w| < 2$ halkası için $\lambda$'yı bulun.
:::
