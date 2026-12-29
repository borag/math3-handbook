---
title: "Kendini kapatan bir delik"
source: content/N15-several-complex-variables/02-hartogs-extension/01-hart-opening.md
source_hash: "e1ea8dfb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega \ne \mathbb{C}$ düzlemde bir bölge ve $a$, sınırının bir noktası olsun. O zaman $\frac{1}{z - a}$, $\Omega$ üzerinde holomorftur ve $a$'ya genişlemesi yoktur. Demek ki tek değişkenli bir fonksiyon herhangi bir noktada durabilir.

## Üç deneme

İki değişken için, $B_2$ birim yuvarı üzerinde yalnızca orijinde kötü olan bir fonksiyon arayalım.

*Bir oran.* $g(0, 0) = 0$ ise $\frac1g$ orijinde kötüdür. Ama $g$'nin yakında başka sıfırları vardır. Örneğin $g = z^2 + w^3$ için küçük her $w$, $z = \pm \sqrt{-w^3}$ gibi iki sıfır verir. @exr:hsev-hurwitz bunun her zaman olduğunu gösterir: $n \ge 2$ için holomorf bir fonksiyonun sıfırı hiçbir zaman yalıtılmış değildir.

*Bir esaslı tekil nokta.* $e^{1/z}$ fonksiyonu bir kutuptan daha kötüdür, ama aynı $z = 0$ doğrusu üzerinde kötüdür.

*Bir seri.* $\sum_{k \ge 1} 2^{-k} \frac{1}{z - k w}$ toplamının sonsuz çoklukta kutup doğrusu vardır ve bunların hepsi orijinden geçer.

Bu fonksiyonlar oranlardır ya da oranlardan kurulmuştur. Başka bir kuruluş, bir kötü noktası olan bir fonksiyon verebilir mi?

## Dilimlerin söylediği

$f$'nin, orijini çıkarılmış $B_2$ üzerinde holomorf olduğunu varsayın. $z$'yi sabitleyin ve tek değişkenli $w \mapsto f(z, w)$ fonksiyonuna bakın. $z \ne 0$ için bu $z$'nin doğrusu orijinle karşılaşmaz. Demek ki $f(z, \cdot)$, bütün $\lvert w \rvert^2 < 1 - \lvert z \rvert^2$ diski üzerinde holomorftur ve bir kuvvet serisi vardır:
$$ f(z, w) = \sum_{k \ge 0} a_k(z) w^k , \qquad a_k(z) = \frac{1}{2\pi i} \int_{\lvert \zeta \rvert = 1/2} \frac{f(z, \zeta)}{\zeta^{k+1}} \, d\zeta , \qquad 0 < \lvert z \rvert < \tfrac12 . $$ {#eq:hart-slices}
Yalnızca $z = 0$ doğrusu kötü noktayla karşılaşır.

Şimdi integrale bakın. $\lvert \zeta \rvert = \frac12$ çemberi orijinden uzak kalır. Demek ki integral $z = 0$ için de anlamlıdır ve bütün $\lvert z \rvert < \frac12$ için $z$'ye holomorf olarak bağlıdır. İyi doğrular $a_k$ katsayılarını kötü doğruya taşır.

Düzlemdeki $\frac1z$ için buna benzer bir şey olanaksızdır. Yalnızca bir doğru vardır ve o da kötü noktayı içerir.

İspat kısaca budur. Yalnızca bir şey ister: kötü doğruda, $f$'nin verildiği kümenin içinde kalarak iyi doğrulara taşınabilen bir çember. Sonraki kısım bundan, bir noktadan çok daha büyük kümeler için bir teorem çıkarır.

::: check chk:hart-opening
1. $\frac{1}{z^2 - w^2}$ fonksiyonu $B_2$ yuvarının neresinde tanımlı değildir?
2. $z \ne 0$ için $f(z, w) = \frac{\sin z}{z}$ olsun. @eq:hart-slices içindeki $a_k(z)$ katsayısı hangi $k$'ler için 0 değildir? $z \to 0$ için limiti nedir?
3. @eq:hart-slices ile yapılan akıl yürütme, $z = 0$ doğrusu çıkarılmış $B_2$ üzerindeki bir fonksiyon için neden işlemez?
:::
