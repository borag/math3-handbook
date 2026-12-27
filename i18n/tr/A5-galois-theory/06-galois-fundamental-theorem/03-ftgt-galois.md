---
title: Galois genişlemeleri
source: content/A5-galois-theory/06-galois-fundamental-theorem/03-ftgt-galois.md
source_hash: "d21f6462"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, sonlu bir genişleme normal ve ayrılabilir olduğunda tam olarak $[L : K]$ tane otomorfizması olduğunu buldu (@prop:sepn-aut-equality). Artin teoremiyle listeye iki koşul daha ekleyebiliriz ve dördü de aynı şeyi söyler.

::: definition def:ftgt-galois-extension (Galois genişlemesi)
Normal ve ayrılabilir olan sonlu bir $L/K$ genişlemesine **Galois genişlemesi** (Galois extension) denir. Bu durumda $L$, $K$ üzerinde Galois'dır da denir.
:::

::: lean def:ftgt-galois-extension
:::

## Dört denk koşul

::: theorem thm:ftgt-galois-equiv (Galois genişlemelerinin karakterizasyonları)
$L/K$ sonlu bir genişleme olsun ve $G = \operatorname{Aut}(L/K)$ olsun. Aşağıdakiler denktir.

- (a) $L$, $K$ üzerinde ayrılabilir bir polinomun parçalanma cismidir.
- (b) $L/K$ normal ve ayrılabilirdir, yani Galois'dır.
- (c) $\lvert G\rvert = [L : K]$.
- (d) $L^G = K$.
:::

::: proof
@fig:ftgt-galois-diamond içindeki çevrimi, yani (a) ⇒ (c) ⇒ (d) ⇒ (b) ⇒ (a) çevrimini ispatlarız.

(a) ⇒ (c). Polinomun kökleri farklıdır, bu yüzden @thm:splf-aut-bound teoremi $\lvert G\rvert = [L : K]$ verir.

(c) ⇒ (d). $F = L^G$ olsun. O zaman $K \subseteq F$ ve @thm:ftgt-artin gereğince $[L : F] = \lvert G\rvert = [L : K]$ olur. Kule yasasına göre $[F : K] = 1$, yani $F = K$.

(d) ⇒ (b). $\alpha \in L$ olsun ve $\alpha_1 = \alpha, \alpha_2, \dots, \alpha_r$, yörüngesi $\{\sigma(\alpha) : \sigma \in G\}$ içindeki farklı elemanlar olsun. Şunu tanımlayın:
$$ g = (x - \alpha_1)(x - \alpha_2)\cdots(x - \alpha_r) . $$
Her $\sigma \in G$, $\alpha_i$ elemanlarını permüte eder. Bu yüzden $g$'nin çarpanlarını permüte eder ve katsayılarını sabit bırakır. Dolayısıyla $g \in L^G[x] = K[x]$. $g(\alpha) = 0$ olduğundan minimal polinom $m_\alpha$, $g$'yi böler. @prop:splf-roots-permuted gereğince her $\alpha_i = \sigma(\alpha)$, $m_\alpha$'nın bir köküdür, bu yüzden $g$, $m_\alpha$'yı böler. İkisi de moniktir, dolayısıyla $m_\alpha = g$. Kökleri farklıdır, bu yüzden $\alpha$ ayrılabilirdir ve $L$ üzerinde parçalanır. Bu her $\alpha \in L$ için geçerlidir, bu yüzden $L/K$ ayrılabilir ve normaldir.

(b) ⇒ (a). $L = K(\alpha_1, \dots, \alpha_n)$ yazın ve $f$, $m_{\alpha_1}, \dots, m_{\alpha_n}$ arasındaki farklı polinomların çarpımı olsun. Her çarpan ayrılabilirdir ve iki farklı monik indirgenemez polinomun ortak kökü yoktur, bu yüzden $f$ ayrılabilirdir. $L/K$ normal olduğundan her çarpan $L$ üzerinde parçalanır. $f$'nin kökleri $\alpha_1, \dots, \alpha_n$ elemanlarını içerir, bu yüzden bu kökler $L$'yi $K$ üzerinde üretir. Böylece $L$, $f$'nin bir parçalanma cismidir.
:::

::: lean thm:ftgt-galois-equiv
:::

::: figure fig:ftgt-galois-diamond {fig=a5-ftgt-galois-diamond width=0.95}
@thm:ftgt-galois-equiv teoremindeki dört koşul ve ispatındaki gerektirme çevrimi. Her ok daha önceki bir sonucu kullanır. Otomorfizmalar üzerindeki sınır (a) ⇒ (c) verir, Artin teoremi (c) ⇒ (d) verir. Bir yörünge üzerindeki çarpım (d) ⇒ (b) verir, minimal polinomların çarpımı ise (b) ⇒ (a) verir.
:::

Her koşulun bir kullanımı vardır. (a) koşulu, Galois genişlemelerinin nasıl kurulduğunu gösterir: kökleri farklı bir polinom alın ve bu kökleri ekleyin. (c) koşulu bir sayımdır ve örneklerde kontrol etmesi en kolay olandır. (d) koşulu, her otomorfizmanın sabit bıraktığı bir elemanın $K$ içinde olduğunu söyler. Bir sayının rasyonel olduğu böyle ispatlanır. Karakteristik 0'da her genişleme ayrılabilirdir, bu yüzden orada “Galois” demek “normal” demektir.

\(d) ⇒ (b) ispatı, teoremin söylediğinden fazlasını verir ve bunu sık kullanırız.

::: proposition prop:ftgt-orbit-minpoly (Yörüngelerden minimal polinomlar)
$L/K$, grubu $G$ olan bir Galois genişlemesi olsun ve $\alpha \in L$ olsun. O zaman
$$ m_\alpha = \prod_{\beta}\,(x - \beta) , $$
burada $\beta$, $\sigma \in G$ için farklı $\sigma(\alpha)$ elemanları üzerinde dolaşır. Böylece $\alpha$'nın $K$ üzerindeki derecesi yörüngesinin büyüklüğüdür. Bu büyüklük, $G_\alpha = \{\sigma \in G : \sigma(\alpha) = \alpha\}$ sabitleyeni için $[G : G_\alpha]$'dır.
:::

::: proof
İlk iddia yukarıdaki (d) ⇒ (b) adımıdır, çünkü $L^G = K$. İkincisi yörünge-sabitleyen teoremidir (A3, @thm:act-orbit-stabilizer).
:::

::: lean prop:ftgt-orbit-minpoly
:::

$\alpha$'nın $K$ üzerindeki eşlenikleri, yani $m_\alpha$'nın kökleri, böylece Galois grubu altındaki görüntüleridir. Örneğin $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $\sqrt 2 + \sqrt 3$'ün $V_4$ altındaki yörüngesi $\{\pm\sqrt 2 \pm \sqrt 3\}$ kümesidir. Bu dört elemandır ve dört çarpanın çarpımı $x^4 - 10x^2 + 1$ olur.

## Örnekler ve örnek olmayanlar

::: example ex:ftgt-galois-examples (Hangi genişlemeler Galois'dır)
1. @ex:ftgt-four-groups örneğindeki dört genişleme Galois'dır. Her biri ayrılabilir bir polinomun parçalanma cismidir: $(x^2 - 2)(x^2 - 3)$, $x^3 - 2$, $x^{p^n} - x$ ve $x^7 - 1$.
2. Karakteristiği 2 olmayan cisimlerde 2. dereceden her genişleme Galois'dır. Bu genişleme $K(\sqrt d)$'dir, yani $x^2 - d$ polinomunun parçalanma cismidir ve $\pm\sqrt d$ kökleri farklıdır.
3. $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ Galois değildir ve her koşul bunu gösterir. Normal değildir. Grubu aşikârdır, mertebesi $1 \neq 3$'tür. Aşikâr grubun sabit cismi $\mathbb{Q}$ değil, $\mathbb{Q}(\sqrt[3]{2})$'nin tamamıdır.
4. $K = \mathbb{F}_p(t)$ olsun ve @ex:sepn-xp-t örneğindeki gibi $\beta^p = t$ olmak üzere $L = K(\beta)$ olsun. O zaman $L/K$ normaldir ama ayrılabilir değildir. Grubu aşikârdır ve $L^G = L \neq K$.
:::

Son iki örnek farklı biçimlerde başarısız olur: ilki kökleri eksik bırakır, ikincisinin yeterince farklı kökü yoktur. Teorem, başarısızlığın yalnızca bu iki yolu olduğunu söyler.

Galois genişlemeleri tabandan yukarı çıkarken iyi davranır ama aşağı inerken iyi davranmaz.

::: proposition prop:ftgt-galois-over-intermediate (Ara cisim üzerinde Galois)
$L/K$ Galois olsun ve $E$ bir ara cisim olsun. O zaman $L/E$ Galois'dır ve $\operatorname{Gal}(L/E)$, $\operatorname{Gal}(L/K)$'nın mertebesi $[L : E]$ olan bir alt grubudur.
:::

::: proof
\(a) koşuluna göre $L$, $K$ üzerinde ayrılabilir bir $f \in K[x]$ polinomunun parçalanma cismidir. O zaman $L$, $E$ üzerinde de $f$'nin kökleriyle üretilir, yani $f$'nin $E$ üzerindeki parçalanma cismidir. Böylece (a) koşuluna göre $L/E$ Galois'dır ve (c) koşuluna göre $\lvert\operatorname{Gal}(L/E)\rvert = [L : E]$. $E$'yi sabit bırakan bir otomorfizma $K$'yı da sabit bırakır, bu yüzden $\operatorname{Gal}(L/E) \subseteq \operatorname{Gal}(L/K)$.
:::

::: lean prop:ftgt-galois-over-intermediate
:::

$E$ cisminin kendisinin $K$ üzerinde Galois olması gerekmez: $\mathbb{Q}(\sqrt[3]{2})$, $\mathbb{Q}$'nun Galois genişlemesi olan $\mathbb{Q}(\sqrt[3]{2}, \omega)$ içinde yer alır. Hangi ara cisimlerin $K$ üzerinde Galois olduğu, temel teoremin 3. maddesinin konusudur.

::: pitfall pit:ftgt-not-transitive (Galois olmak geçişken değildir)
$L/E$ ve $E/K$ Galois ise $L/K$'nın Galois olması gerekmez. $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$ dizisinde iki adımın da derecesi 2'dir ve bu yüzden Galois'dır, ama $\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q}$ normal değildir (@ex:sepn-not-transitive). Yalnızca iki otomorfizması vardır, $\sqrt[4]{2} \mapsto \pm\sqrt[4]{2}$, oysa derecesi 4'tür.
:::

Her sonlu ayrılabilir $L/K$ genişlemesi bir Galois genişlemesi içinde yer alır. Normal kapanışı $M$ (@def:sepn-normal-closure), üreteçlerin farklı minimal polinomlarının çarpımının parçalanma cismidir ve bu çarpım ayrılabilirdir. Böylece (a) koşuluna göre $M/K$ Galois'dır. $\mathbb{Q}(\sqrt[3]{2})$ gibi bir cisimle ilgili sorular böyle yanıtlanır: $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cismine geçer ve onun grubunu kullanırız.

::: check chk:ftgt-galois
1. $\mathbb{Q}(\sqrt 2, i)/\mathbb{Q}$ Galois mıdır? Parçalanma cismi olduğu bir polinom verin.
2. \(d) koşulunu ve $\sigma \colon \sqrt 2 \mapsto -\sqrt 2$, $\sqrt 3 \mapsto \sqrt 3$ otomorfizmasını kullanarak $\sqrt 2 + \sqrt 3 + \sqrt 6$ sayısının rasyonel olmadığını gösterin.
3. $\theta = \sqrt[3]{2}$ olmak üzere, $\omega\theta$ sayısının $\mathbb{Q}$ üzerindeki minimal polinomunu $S_3$ altındaki yörüngesinden bulun.
:::
