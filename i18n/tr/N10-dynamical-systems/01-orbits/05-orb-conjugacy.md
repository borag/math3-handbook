---
title: Eşleniklik
source: content/N10-dynamical-systems/01-orbits/05-orb-conjugacy.md
source_hash: "e45f0516"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki dönüşüm, farklı koordinatlardan bakılan aynı dönüşüm olabilir. O zaman birinin yörüngeleri hakkındaki her önerme, ötekinin yörüngeleri hakkında da bir önermedir. Bu kısım fikri kesinleştirir ve çadır dönüşümünün, $\mu = 4$ için lojistik dönüşümün ve ikiye katlama dönüşümünün bu anlamda neredeyse aynı dönüşüm olduğunu gösterir.

## Eşlenik dönüşümler

::: definition def:orb-conjugacy (Eşleniklik)
$f \colon X \to X$ ve $g \colon Y \to Y$ metrik uzayların sürekli dönüşümleri olsun. Şu eşitliği sağlayan bir $h \colon X \to Y$ homeomorfizmasına $f$'den $g$'ye bir eşleniklik denir:
$$ h \circ f = g \circ h $$ {#eq:orb-conjugacy}
**Dönüşümlerin eşlenikliği** (conjugacy of maps) budur ve bu durumda $f$ ile $g$ eşlenik dönüşümlerdir. $X$'ten $Y$ üzerine giden ve @eq:orb-conjugacy eşitliğini sağlayan sürekli bir $h$ dönüşümüne $f$'den $g$'ye bir **yarı eşleniklik** (semiconjugacy) denir.
:::

@eq:orb-conjugacy eşitliği, dönüşümlerden oluşan karenin değişmeli olduğunu söyler: $h$ ile $X$'ten $Y$'ye gidip sonra $g$ ile bir adım atmak, $f$ ile bir adım atıp sonra $h$ uygulamakla aynıdır. Yani $g = h \circ f \circ h^{-1}$ olur ve $g$, $f$'nin $y = h(x)$ koordinatında yazılmış hâlidir. Tümevarımla, her $n \ge 0$ için $h \circ f^n = g^n \circ h$ olur, çünkü $h \circ f^{n+1} = h \circ f \circ f^n = g \circ h \circ f^n$. N4 aynı fikri akışlar için, bir akışın yörüngelerini ötekinin yörüngelerine gönderen topolojik bir eşleniklikle kullanır. $f$'den $g$'ye bir yarı eşleniklik varsa $g$'ye $f$'nin bir faktörü denir. O zaman $g$, $f$'nin sadeleştirilmiş bir kopyasıdır ve $X$'in bazı noktaları bu kopyada birleştirilmiştir.

::: theorem thm:orb-conjugacy-keeps (Eşleniklik neyi korur)
$h$, $f \colon X \to X$'ten $g \colon Y \to Y$'ye bir eşleniklik olsun ve $x \in X$ olsun. O zaman:

1. $h$, $x$'in ileri yörüngesini $h(x)$'in ileri yörüngesi üzerine gönderir;
2. ancak ve ancak $h(x)$, $g$'nin asal periyodu $n$ olan bir periyodik noktasıysa $x$, $f$'nin asal periyodu $n$ olan bir periyodik noktasıdır; ayrıca $h$, $\operatorname{Per}_n(f)$ kümesini $\operatorname{Per}_n(g)$ kümesi üzerine bire bir gönderir;
3. $h(\omega(x)) = \omega(h(x))$;
4. ancak ve ancak $h(p)$, $g$ için çeken (ya da iten) bir noktaysa $f$'nin bir $p$ sabit noktası çeken (ya da iten) bir noktadır;
5. ancak ve ancak $h(x)$'in ileri yörüngesi $Y$'de yoğunsa $x$'in ileri yörüngesi $X$'te yoğundur.
:::

::: proof
Madde 1 için: her $n$ için $h(f^n(x)) = g^n(h(x))$ olur. Madde 2 için: $h$ bire bir olduğundan, ancak ve ancak $h(f^n(x)) = h(x)$, yani $g^n(h(x)) = h(x)$ ise $f^n(x) = x$ olur. Böylece $x$ ve $h(x)$ aynı periyotlara ve aynı en küçük periyoda sahiptir. Madde 5 için: bir homeomorfizma bir kümenin kapanışını görüntüsünün kapanışı üzerine gönderir. Bu yüzden yoğun kümeleri yoğun kümelere gönderir ve tersi de öyle yapar. Madde 3 ve 4 @exr:orb-conjugacy-keeps alıştırmasındadır.
:::

Bir eşleniklik yalnızca bir homeomorfizmadır ve türevleri korumak zorunda değildir. $(0, \infty)$ üzerindeki $x \mapsto 2x$ ve $x \mapsto 3x$ dönüşümleri, türevleri farklı olduğu hâlde bir kuvvet dönüşümüyle eşleniktir (@exr:orb-power-conjugacy). $h$ bir difeomorfizma ise çevrimlerin çarpanları korunur. Gerçekten de, periyodu $n$ olan bir $x$ noktasında $h \circ f^n = g^n \circ h$ eşitliğinin türevini almak şunu verir:
$$ h'(x) \, (f^n)'(x) = (g^n)'(h(x)) \, h'(x) , $$
ve burada $h'(x) \ne 0$ olur. Demek ki pürüzsüz bir eşleniklik daha güçlü bir bağıntıdır ve bir çarpan gibi tek bir sayı, iki dönüşümün pürüzsüz biçimde eşlenik olmadığını ispatlayabilir.

Yarı eşleniklik daha azını korur. Yörüngeleri yörüngelere, periyodik noktaları periyodik noktalara gönderir ama asal periyot düşebilir, çünkü bir yörüngenin iki noktasının görüntüsü aynı olabilir. Yoğun bir yörüngeyi yoğun bir yörünge üzerine gönderir, çünkü $h(\overline{A}) \subseteq \overline{h(A)}$ ve $h$ örtendir.

## Çadır dönüşümü ve lojistik dönüşüm

::: proposition prop:orb-tent-logistic (Çadır ve lojistik)
$h(x) = \sin^2(\pi x / 2)$ dönüşümü, $[0, 1]$ üzerinde $T$ çadır dönüşümünden $L(x) = 4x(1 - x)$ lojistik dönüşümüne bir eşleniklik oluşturur.
:::

::: proof
$h$ fonksiyonu $h(0) = 0$ değerinden $h(1) = 1$ değerine artar, bu yüzden $[0, 1]$'in bir homeomorfizmasıdır. Her $\theta$ için şu eşitlik geçerlidir:
$$ L(\sin^2 \theta) = 4 \sin^2 \theta \cos^2 \theta = \sin^2(2\theta) . $$
$\theta = \pi x / 2$ alınca $L(h(x)) = \sin^2(\pi x)$ olur. $x \le \frac12$ için $h(T(x)) = \sin^2(\pi x)$ olur. $x \ge \frac12$ için $h(T(x)) = \sin^2(\pi (1 - x)) = \sin^2(\pi x)$ olur. Böylece $h \circ T = L \circ h$ olur.
:::

@fig:orb-tent-logistic içindeki resim üç dönüşümü çizer ve bir noktayı kare boyunca izler. @thm:orb-conjugacy-keeps ile çadır dönüşümü hakkında bildiğimiz her şey $L$'ye taşınır. @sec:orb-periodic kısmındaki sonuçlara göre $L$'nin periyodu $n$ olan tam olarak $2^n$ periyodik noktası vardır; asal periyodu $n$ olan noktaların sayıları da aynıdır: $2, 2, 6, 12, 30, 54, \ldots$. Bu noktalar $[0, 1]$'de yoğundur. Bunlar, $T$'nin $x$ periyodik noktaları için $h(x)$ noktalarıdır. Örneğin $T$'nin $\frac23$ sabit noktası $h(\frac23) = \sin^2(\pi/3) = \frac34$ noktasına gider ve bu, $L$'nin $1 - 1/\mu$ sabit noktasıdır. $T$'nin $\{ \frac25, \frac45 \}$ $2$-çevrimi, $L$'nin $\{ \sin^2(\pi/5), \sin^2(2\pi/5) \} = \{ 0.3455, 0.9045 \}$ $2$-çevrimine gider. Dördüncü dereceden $L^2(x) = x$ denklemini hiç çözmedik.

::: figure fig:orb-tent-logistic {fig=n10-orb-tent-logistic panels=3 width=1.0}
@prop:orb-tent-logistic önermesindeki eşleniklik. (a) $T$ çadır dönüşümü. (b) $h(x) = \sin^2(\pi x / 2)$ homeomorfizması. (c) $L(x) = 4x(1 - x)$ lojistik dönüşümü. $x = 0.3$ noktası $T(x) = 0.6$ noktasına ve $h(x) = 0.2061$ noktasına gider; sonra $L(h(x)) = h(T(x)) = 0.6545$ olur.
:::

$L$'nin yörüngeleri çadır dönüşümünün kararsızlığını da devralır. Çadır dönüşümü küçük uzaklıkları ikiye katlar ve $h$ uçlardan uzakta bunları sınırlı bir çarpanla değiştirir. Bu yüzden $L$'nin birbirine yakın iki yörüngesi hızla ayrılır, tıpkı @fig:orb-opening içindeki (c) resminde olduğu gibi; orada $\mu = 3.9$ değeri $4$'e yakındır.

## Örtü olarak ikiye katlama dönüşümü

Çadır dönüşümü, çemberin ikiye katlama dönüşümünün bir faktörüdür. $k(x) = 1 - |2x - 1|$ olsun; bu $T$'nin formülüdür ve şimdi $\mathbb{R}/\mathbb{Z}$ çemberinden $[0, 1]$'e bir dönüşüm olarak okunur. Çember üzerinde süreklidir, çünkü $x \to 1$ iken $k(x) \to 0 = k(0)$ olur ve $k(x) = k(1 - x)$ olduğundan $0$ ve $\frac12$ dışında ikiye birdir.

::: example ex:orb-tent-factor
$[0, 1)$ üzerinde $k \circ D = T \circ k$ olduğunu kontrol ederiz. $x \le \frac12$ için iki taraf da $T(2x)$ olur. $x > \frac12$ için $D(x) = 2x - 1$ ve $k(x) = 2 - 2x = 1 - (2x - 1)$ olur ve $T(1 - y) = T(y)$ eşitliği geçerlidir. Böylece $k$, $D$'den $T$'ye, $x$ ve $1 - x$ noktalarını birleştiren bir yarı eşleniklik olur. $h$ ile bileşkesi, $D$'den $L$'ye $x \mapsto h(k(x)) = \sin^2(\pi x)$ yarı eşlenikliğini verir.
:::

Düzlemde çember birim çemberdir ve ikiye katlama dönüşümü açıyı ikiye katlayan $z \mapsto z^2$ dönüşümüdür. $\sin^2(\pi x) = \frac12 (1 - \cos 2\pi x)$ dönüşümü, açısı $2\pi x$ olan noktayı yatay eksen üzerine izdüşürür ve yeniden ölçekler. O zaman $\cos 2\phi = 2 \cos^2 \phi - 1$ özdeşliği, $z^2$'nin izdüşümünün yalnızca $z$'nin izdüşümüne bağlı olduğunu söyler ve yarı eşleniklik budur. İkiye katlama dönüşümünü incelemek $L$'yi incelemekten kolaydır, çünkü ikili rakamları kayar (@eq:orb-doubling-binary). Bölüm 8 bunu sembolik dinamikle kesinleştirir.

$x^2 + 1$ için Newton yöntemi de gizlenmiş bir ikiye katlama dönüşümüdür. Dönüşümü $N(x) = \frac12 (x - 1/x)$ biçimindedir ve şu özdeşlik geçerlidir:
$$ N(\cot \theta) = \frac{\cot^2 \theta - 1}{2 \cot \theta} = \cot 2\theta $$
Bu özdeşlik, $x = \cot(\pi \theta)$ değişken değişiminin $N$'yi $\theta$'nın ikiye katlanmasına dönüştürdüğünü söyler. @fig:orb-newton içindeki (b) resmi, doğru üzerinde hiçbir yere yerleşmeden dolaşan bir yörünge gösterir. @exr:orb-newton-doubling alıştırması bu özdeşliği bir eşlenikliğe dönüştürür.

::: check chk:orb-conjugacy
1. $T$'nin $0$ ve $\frac23$ sabit noktalarından ve $h$'den yararlanarak $L$'nin sabit noktalarını bulun.
2. $\mathbb{R}$ üzerinde $x \mapsto 2x$ dönüşümü, $x \mapsto x/2$ dönüşümüne eşlenik midir? (İpucu: iki dönüşümün $0$ sabit noktasını karşılaştırın.)
3. $[0, 1]$'in iki eşlenik dönüşümünün sabit nokta sayısı aynıdır. Bir yarı eşleniklikle ilişkili iki dönüşüm için de aynısı doğru mudur?
:::
