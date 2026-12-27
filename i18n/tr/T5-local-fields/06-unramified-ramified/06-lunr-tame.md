---
title: "Uysal genişlemeler"
source: content/T5-local-fields/06-unramified-ramified/06-lunr-tame.md
source_hash: "5f0de3e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ dereceli bir Eisenstein polinomunun $n$ katsayısı vardır. Kalan sınıfı cisminin karakteristiği $n$'yi bölmüyorsa tek bir sayı yeter.

::: definition def:lunr-tame (Uysal dallanmış genişleme)
$K$ ayrık bir değerlemeyle tam olsun ve kalan sınıfı cisminin karakteristiği $p \geq 0$ olsun. $\ell/k$ ayrılabilir ise ve $p$, $e(L/K)$'yi bölmüyorsa sonlu bir $L/K$ genişlemesine **uysal dallanmış genişleme** (tamely ramified extension) denir. $p = 0$ için ikinci koşul her zaman doğrudur.
:::

::: lean def:lunr-tame
:::

Kısaca *uysal* deriz. Her dallanmamış genişleme uysaldır. Uysal olmayan bir genişlemeye *vahşi* denir ve Bölüm 7 onun ne kadar vahşi olduğunu ölçer.

::: theorem thm:lunr-tame (Tam dallanan uysal genişlemeler) {lean="none: the proof is long and is left to a later pass"}
$K$ ayrık bir değerlemeyle tam olsun ve $e \geq 1$, kalan sınıfı cisminin karakteristiğine bölünmesin.

1. $K$'nin her $\pi'$ yerel üreteci ve $x^e - \pi'$'nün her $\Pi$ kökü için $K(\Pi)$ cismi $K$ üzerinde $e$ dereceli tam dallanan bir genişlemedir.
2. $L/K$, $e$ dereceli tam dallanan bir genişleme olsun. O zaman $K$'nin bir $\pi'$ yerel üreteci ve $L$'nin bir $\Pi$ yerel üreteci vardır ki şu geçerlidir:
$$ L = K(\Pi) , \qquad \Pi^e = \pi' . $$ {#eq:lunr-tame}
:::

::: proof
1\. madde geçerlidir, çünkü $x^e - \pi'$ bir Eisenstein polinomudur. 2\. madde için $\Pi_0$, $L$'nin herhangi bir yerel üreteci olsun. O zaman $u \in U_L$ ile $\Pi_0^e = u\pi$'dir. $L$ ve $K$'nin kalan sınıfı cisimleri eşittir, dolayısıyla $u$'nun sınıfında bir $w \in U_K$ vardır. O zaman $u/w \in U_L^{(1)}$'dir. $e$ sayısı $L$'nin bir birimidir, dolayısıyla @prop:lhen-powers gereğince $z^e = u/w$ olan bir $z \in U_L$ vardır. $\Pi = \Pi_0/z$ ve $\pi' = w\pi$ koyuyoruz. O zaman $\Pi^e = w\pi = \pi'$'dür ve @thm:lunr-eisenstein gereğince $L = K(\Pi)$'dir.
:::

Sözle: yerel üreteci, $e$-inci kuvveti $K$'de oluncaya kadar bir esas birimle çarpıyoruz. Bu işe yarar, çünkü her esas birimin bir $e$-inci kökü vardır. $p \mid e$ için bu yanlıştır ve bu yüzden teorem de orada yanlıştır: $\mathbb{Q}_2(\sqrt3)$'ü bir yerel üretecin karekökü üretmez.

::: corollary cor:lunr-tame-count (Uysal genişlemelerin sayısı) {lean="none: the proof needs the description of the tame extensions by roots of uniformizers, which this library has not stated yet"}
$K$, $k = \mathbb{F}_q$ olan bir yerel cisim ve $e$, $q$ ile aralarında asal olsun. $g = \gcd(e, q - 1)$ koyun. $e$ dereceli tam dallanan genişlemeler, $K$ üzerinde izomorfizmaya göre $g$ sınıf oluşturur. Her sınıf $\bar K$'nin $\frac eg$ alt cisminden oluşur, dolayısıyla toplam $e$ alt cisim vardır.
:::

::: proof
$w \in U_K$ ile $\pi$ ve $w\pi$ iki yerel üreteç olsun. Bunların ancak ve ancak $w \in U_K^e$ ise izomorf cisimler verdiğini ileri sürüyoruz. $w = z^e$ ise $z\sqrt[e]\pi$, $x^e - w\pi$'nin bir köküdür. Tersine, bir $L$ cismi, $\Pi^e = \pi$ ve $\Pi'^e = w\pi$ olan $\Pi$ ve $\Pi'$'yü içersin. O zaman $y = \Pi'/\Pi$, $y^e = w$ olan bir birimdir. Sınıfı $\ell = k$'dedir, dolayısıyla $w$'nin sınıfı $k^\times$'te bir $e$-inci kuvvettir. Sınıfı bir $e$-inci kuvvet olan bir birim, $x^e - w$ için @prop:lhen-newton gereğince bir $e$-inci kuvvettir. Bu, ileri sürüleni ispatlar.

Demek ki sınıfların sayısı, $k^{\times e}$'nin, mertebesi $q - 1$ olan $k^\times$ devirli grubundaki indeksidir ve bu $g$'dir. $L = K(\Pi)$'ye izomorf olan alt cisimlerin sayısı, $e$'nin, $x^e - \pi'$'nün $L$'deki köklerinin sayısına bölümüdür. Bu köklerin oranları, $L$'deki, mertebesi $e$'yi bölen birim köklerdir. $L$'nin kalan sınıfı cismi $\mathbb{F}_q$'dur, dolayısıyla bunlardan $g$ tane vardır (@prop:lhen-roots-of-unity).
:::

::: example ex:lunr-cbrt-two ($\mathbb{Q}_2$ üzerinde 2'nin küpkökü)
Burada $e = 3$, $q = 2$ ve $g = 1$'dir. Demek ki $\mathbb{Q}_2$'nin bütün tam dallanan kübik genişlemeleri izomorftur. Örneğin $x^3 + 2x + 2$'nin bir kökü $\mathbb{Q}_2(\sqrt[3]2)$'ye izomorf olan bir cisim üretir. $\bar{\mathbb{Q}}_2$'de böyle üç cisim vardır: $i = 0, 1, 2$ için $\mathbb{Q}_2(\zeta_3^i\sqrt[3]2)$. Bunların hiçbiri Galois değildir, çünkü bir Galois genişlemesi eşleniklerine eşittir. Parçalanma cismi, $e = 3$ ve $f = 2$ ile $\mathbb{Q}_2(\sqrt[3]2, \zeta_3)$'tür.
:::

## Galois grubu

::: proposition prop:lunr-tame-group (İki üreteç ve bir bağıntı) {lean="none: the proof needs the description of the tame extensions by roots of uniformizers, which this library has not stated yet"}
$K$, $k = \mathbb{F}_q$ olan bir yerel cisim ve $L/K$, $e = e(L/K)$ ve $f = f(L/K)$ olan sonlu uysal bir Galois genişlemesi olsun. $I = \operatorname{Gal}(L/L_0)$ ve $\Pi$, $L$'nin bir yerel üreteci olsun.

1. $\frac{\sigma(\Pi)}\Pi$'nin $\ell^\times$'teki sınıfı bütün $\Pi$ yerel üreteçleri için aynıdır. Bu sınıf birebir bir $\theta \colon I \to \ell^\times$ homomorfizması verir. Demek ki $I$, mertebesi $e$ olan devirli bir gruptur ve $e$, $q^f - 1$'i böler.
2. $\tau$, $I$'nın bir üreteci olsun ve $\varphi \in \operatorname{Gal}(L/K)$, $\ell$ üzerinde $\alpha \mapsto \alpha^q$ olarak etki eden herhangi bir eleman olsun. O zaman $\tau$ ve $\varphi$, $\operatorname{Gal}(L/K)$'yi üretir ve şu geçerlidir:
$$ \varphi\tau\varphi^{-1} = \tau^q . $$ {#eq:lunr-tame-relation}
:::

::: proof
*Madde 1.* Bir $\sigma \in I$ elemanı $L_0$'ı sabit bırakır ve $L_0$'ın kalan sınıfı cismi $\ell$'dir. Demek ki $\sigma$, $\ell$ üzerinde birim dönüşüm olarak etki eder ve $L$'nin her $u$ birimi için $\frac{\sigma(u)}u$'nun sınıfı $1$'dir. $\Pi$'nin yerine $u\Pi$ koyarsak sınıf değişmez. $\sigma, \sigma' \in I$ için
$$ \frac{\sigma\sigma'(\Pi)}\Pi = \frac{\sigma(\sigma'(\Pi))}{\sigma'(\Pi)} \cdot \frac{\sigma'(\Pi)}\Pi , $$
olur ve $\sigma'(\Pi)$ de bir yerel üreteçtir. Demek ki $\theta$ bir homomorfizmadır.

$L/L_0$ için @thm:lunr-tame gereğince $\Pi$'yi, $\Pi^e \in L_0$ olacak biçimde seçebiliriz. O zaman $\xi^e = 1$ ile $\sigma(\Pi) = \xi\Pi$'dir. $\theta(\sigma) = 1$ ise $\xi$, $1$'in sınıfındadır ve $x^e - 1$, $p$ modülünde ayrılabilir olduğundan $\xi = 1$'dir. Demek ki $\sigma(\Pi) = \Pi$'dir ve $\sigma$ birim dönüşümdür. $\ell^\times$ grubu, mertebesi $q^f - 1$ olan devirli bir gruptur ve $I$'nın mertebesi $[L : L_0] = e$'dir.

*Madde 2.* $L_0/K$ genişlemesi, grubu $\operatorname{Gal}(L/K)/I$ olan bir Galois genişlemesidir. Bu grubu $\varphi$'nin sınıfı üretir. Demek ki $\varphi$ ve $\tau$ bütün grubu üretir. $I$ alt grubu normaldir. Bağıntı için $\Pi' = \varphi^{-1}(\Pi)$ olsun. O zaman
$$ \frac{\varphi\tau\varphi^{-1}(\Pi)}\Pi = \varphi\Bigl( \frac{\tau(\Pi')}{\Pi'} \Bigr) , $$
olur, dolayısıyla $\theta(\varphi\tau\varphi^{-1}) = \theta(\tau)^q = \theta(\tau^q)$'dur. $\theta$ birebir olduğundan @eq:lunr-tame-relation çıkar.
:::

@fig:lunr-tame, $q = 2$ için iki üreteci de $x^5 - \pi$'nin kökleri üzerinde gösterir.

::: figure fig:lunr-tame {fig=t5-lunr-tame width=0.95}
$q = 2$ olan bir yerel cisim üzerinde $x^5 - \pi$'nin $\zeta^j\Pi$ kökleri; burada $\zeta$, mertebesi $5$ olan bir birim köktür. Bir noktadaki sayı $j$'dir. Solda: $\tau$ bir dönmedir, $j \mapsto j + 1$. Sağda: $\varphi(\Pi) = \Pi$ olan $\varphi$, $\zeta$'yı $\zeta^2$'ye gönderir, dolayısıyla $j \mapsto 2j$ dönüşümüdür. İki dönüşüm, mertebesi $20$ olan bir grup üretir.
:::

$\mathbb{Q}_2$ üzerinde $x^3 - 2$ örneğinde bağıntı $\varphi\tau\varphi^{-1} = \tau^2 = \tau^{-1}$'dir ve grup $S_3$'tür. Uysal bir genişlemenin grubu değişmeli ise $\tau^{q - 1} = 1$'dir. Demek ki $e$ yalnızca $q^f - 1$'i değil, $q - 1$'i de böler.

::: example ex:lunr-fourth-roots (Dördüncü kökler)
$M$, $x^4 - p$'nin, tek sayı olan bir $p$ asalı için $\mathbb{Q}_p$ üzerindeki parçalanma cismi olsun. $i^2 = -1$ ile $\mathbb{Q}_p(\sqrt[4]p, i)$'dir ve $\tau$, $\Pi = \sqrt[4]p$'yi $i\Pi$'ye gönderir.

$p \equiv 1 \pmod 4$ ise $i \in \mathbb{Q}_p$'dir. $\mathbb{Q}_p(\sqrt[4]p)$ cismi Galois'dır ve grubu, $\tau$'nun ürettiği, mertebesi $4$ olan devirli bir gruptur.

$p \equiv 3 \pmod 4$ ise $\mathbb{Q}_p(i)$, $2$ dereceli dallanmamış bir genişlemedir. Demek ki $e = 4$, $f = 2$'dir ve $\varphi(\Pi) = \Pi$ olan $\varphi$, $i$'yi $i^p = -i$'ye gönderir. Bağıntı $\varphi\tau\varphi^{-1} = \tau^p = \tau^{-1}$'dir ve grup, $8$ elemanlı dihedral gruptur. Bağıntı daha fazlasını gösterir: $\mathbb{Q}_p$'nin $4$ dereceli tam dallanan değişmeli bir genişlemesi yoktur, çünkü $4$, $p - 1$'i bölmez.
:::

Sonlu uysal genişlemelerin de ortak bir birleşimi vardır.

::: proposition prop:lunr-maximal-tame (Maksimal uysal genişleme) {lean="none: the proof needs the description of the tame extensions by roots of uniformizers, which this library has not stated yet"}
$K$, bir $\pi$ yerel üreteci olan bir yerel cisim olsun. $K$'nin $\bar K$'deki her sonlu uysal genişlemesi, $p \nmid m$ ve $m \mid q^r - 1$ olan bir $K_r(\sqrt[m]\pi)$ cisminin içindedir. Bu cisimler $K$ üzerinde uysal ve Galois'dır. Demek ki bütün sonlu uysal genişlemelerin birleşimi şu cisimdir:
$$ K^{ur}(\sqrt[m]\pi \text{, şu koşulu sağlayan bütün } m \text{ için: } p \nmid m) . $$ {#eq:lunr-maximal-tame}
:::

::: proof
$m \mid q^r - 1$ ile $M = K_r(\sqrt[m]\pi)$ olsun. Mertebesi $m$ olan bütün birim kökleri içerir, dolayısıyla $x^m - \pi$'nin $K_r$ üzerindeki parçalanma cismidir. $x^m - \pi$ ve $x^{q^r - 1} - 1$'in $K$ üzerindeki parçalanma cisimlerinin bileşik cismidir; bu polinomlar ayrılabilirdir, dolayısıyla $M$, $K$ üzerinde Galois'dır. $e = m$'dir, dolayısıyla uysaldır.

Şimdi $L$, $e = e(L/K)$ ile sonlu ve uysal olsun ve $L_0 = K_f$ olsun. @thm:lunr-tame gereğince $\Pi^e = u\pi$ ve $u \in U_{L_0}$ ile $L = L_0(\Pi)$'dir. $x^e - u$ polinomu $\mathfrak{m}$ modülünde ayrılabilirdir, dolayısıyla kökleri $L_0$'ın dallanmamış bir genişlemesini üretir. $r$'yi, $K_r$, $L_0$'ı ve bu kökleri içerecek ve $e \mid q^r - 1$ olacak biçimde seçin. O zaman köklerin bir seçimi için $\Pi = \sqrt[e]u\sqrt[e]\pi$'dir ve bütün seçimler $K_r(\sqrt[e]\pi)$'nin içindedir.
:::

::: check chk:lunr-tame
1. $\mathbb{Q}_3$'ün $\bar{\mathbb{Q}}_3$'te $4$ dereceli kaç tam dallanan genişlemesi vardır ve kaç sınıf oluştururlar? Bunlardan Galois olanı var mıdır?
2. $L/\mathbb{Q}_2$, $e = 7$ olan sonlu uysal bir Galois genişlemesi olsun. $f$ hakkında ne söyleyebilirsiniz?
3. @thm:lunr-tame teoreminin ispatı $f(L/K) = 1$ olduğunu nerede kullanır?
:::
