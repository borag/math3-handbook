---
title: Stone-Weierstrass teoremi
source: content/N3-real-analysis/14-stone-weierstrass/index.md
source_hash: "1e7c4023"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi sürekli fonksiyonlara polinomlarla yaklaşılabilir ve bu hangi uzaylarda mümkündür? Weierstrass 1885'te, $[a, b]$ üzerindeki her sürekli fonksiyona polinomlarla düzgün biçimde yaklaşılabildiğini ispatladı. N1 bunun Bernstein polinomlarıyla bir ispatını verdi. Henri Lebesgue 1898'de bütün zorluğun tek bir fonksiyonda toplandığını fark etti: $[-1, 1]$ üzerindeki $|x|$ mutlak değeri. $[a, b]$ üzerindeki bir sürekli fonksiyon bir kırık doğruya yakındır ve bir kırık doğru, bir doğrusal fonksiyonla $|x - c|$ ifadelerinin katlarının toplamıdır. @fig:sw-opening içindeki resim, $|x|$'e yaklaşan ve $x^2$ cinsinden yazılan polinomları gösterir. Bu polinomlar N1'deki $\sqrt t$ yinelemesinden gelir.

::: figure fig:sw-opening {fig=n3-sw-opening width=0.85}
$[-1, 1]$ üzerinde $|x|$ fonksiyonu (gri) ve $n = 1$, $2$ ve $3$ için $p_n(x^2)$ polinomları. Dereceleri $2$, $4$ ve $8$'dir. Burada $p_n$, $[0, 1]$ üzerinde $\sqrt t$'ye yaklaşan N1 polinomlarıdır. En büyük hatalar $0.5$, $0.2590$ ve $0.1761$'dir ve sırasıyla $x = \pm 1$, $x = \pm 0.539$ ve $x = \pm 0.376$ noktalarında oluşur.
:::

Marshall Stone 1937'de bu fikri, herhangi bir kompakt metrik uzay $K$ hakkında bir teoreme dönüştürdü. $K$ üzerindeki sürekli fonksiyonlardan oluşan, toplamlar, çarpımlar ve skaler katlar altında kapalı bir küme, noktaları ayırır ve hiçbir noktada sıfır olmazsa $C(K)$ içinde yoğundur. İspat, fonksiyonların maksimumlarını ve minimumlarını elde etmek için $|x|$'i, bunlardan sonlu tanesinin yetmesi için de kompaktlığı kullanır. Teorem, çok değişkenli polinomları, çember üzerindeki trigonometrik polinomları ve başka pek çok fonksiyon cebirini kapsar.

Bölümün son kısmı daha keskin bir soru sorar. Sabit bir $n$ derecesi için $f$'ye en yakın polinom hangisidir? Chebyshev 1854'te yanıtladı: en iyi polinomun hatası, en büyük mutlak değerini sırayla işaret değiştirerek $n + 2$ kez alır. Bu, Chebyshev polinomlarına ve en iyi yaklaşımı hesaplayan Remez değiş tokuş algoritmasına götürür. Bölüm, kitaba geriye dönük bir bakışla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Weierstrass teoremini Landau çekirdekleriyle ispatlamak ve bu ispatı N1'deki Bernstein ispatıyla karşılaştırmak;
- bir fonksiyon cebirinin noktaları ayırıp ayırmadığına ve hiçbir noktada sıfır olmama koşulunu sağlayıp sağlamadığına karar vermek;
- bir fonksiyon cebirinin kapanışının bir kafes olduğunu, $\sqrt t$'ye yaklaşan polinomlarla ispatlamak;
- Stone-Weierstrass teoremini gerçek ve karmaşık biçimleriyle ispatlamak ve çok değişkenli polinomlara ve trigonometrik polinomlara uygulamak;
- kompakt bir metrik uzay $K$ için $C(K)$'nin ayrılabilir olduğunu ispatlamak;
- verilen bir dereceden en iyi düzgün yaklaşımı eş salınımla karakterize etmek ve Remez algoritmasıyla hesaplamak.

## Ön koşullar

N1'den Bernstein polinomlarını ve Weierstrass teoremini (@def:bernstein-polynomial, @thm:weierstrass-approximation), $\sqrt t$ yinelemesini ve hata sınırını (@eq:fs-sqrt-iteration, @exr:fs-sqrt-bound), Bernoulli eşitsizliğini (@ex:mvt-bernoulli) ve ara değer teoremini (@thm:intermediate-value) bilmeniz gerekir. Bu kitaptan kompakt metrik uzayları ve sonuçlarını (@thm:mcont-extreme-value, @thm:mcont-heine-cantor, @prop:cpt-separable, @prop:cpt-product-two) bilmeniz gerekir. Ayrıca $C(K)$ Banach uzayını (@thm:nsp-ck-banach), Dini teoremini (@prop:fs-dini, @prop:nsp-dini) ve sonlu boyutta kapalı sınırlı kümelerin kompaktlığını (@cor:nsp-finite-dim) bilmeniz gerekir. @sec:sw-complex, karmaşık sayıları ve $e^{i\theta} = \cos\theta + i \sin\theta$ formülünü kullanır.
