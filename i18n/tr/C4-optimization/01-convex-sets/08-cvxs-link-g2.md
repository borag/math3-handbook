---
title: "Bağlantı: afin geometri ve Farkas lemmasının cebiri"
source: content/C4-optimization/01-convex-sets/08-cvxs-link-g2.md
source_hash: "89ae818b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Başka iki cilt, bu bölümün fikirleriyle başka yönlerden karşılaşır. G2, bir iç çarpım olmadan, bir afin uzaydaki dışbükey kümeleri inceler. F4 ise Farkas lemmasını hiç limit kullanmadan ispatlar. Bu kısım üç bakış açısını karşılaştırır. Sonraki bölümler ona dayanmaz.

## İç çarpım olmadan dışbükeylik ve limit olmadan Farkas {#sec:cvxs-link-affine link=G2,F4}

G2, Bölüm 5, $\mathbb{R}$ üzerinde $n$ boyutlu bir $\mathcal{A}$ afin uzayında çalışır. Burada noktalar yalnızca [[affine-combination|afin kombinasyonlar]] ile birleştirilebilir. Onun [[convex-hull|dışbükey örtüsü]] (@def:afg-convex-hull) ve [[affine-span|afin germesi]], @sec:cvxs-hulls kısmındaki $\operatorname{conv} X$ ve $\operatorname{aff} X$ kümeleridir. G2, Radon ve Helly teoremlerini (@thm:afg-radon, @thm:afg-helly), @thm:cvxs-caratheodory ispatındaki afin bağımlılıkla ispatlar. Carathéodory teoremini (@thm:afg-caratheodory) ifade eder ve ispatını, yani aynı argümanı, @exr:afg-caratheodory alıştırmasına bırakır. Bu ifadeler yalnızca afin kombinasyonları ve $\mathbb{R}$'nin sıralamasını kullanır. Bu yüzden bir $f$ afin dönüşümü onları korur: $f(\operatorname{conv} X) = \operatorname{conv} f(X)$ olur, tersinir bir afin dönüşüm de uç noktaları uç noktalara, çokyüzlüleri çokyüzlülere götürür.

Bu bölümün geri kalanı afin değildir. $P_C$ izdüşümü, $K^*$ dual konisi ve ayıran bir hiperdüzlemin normal vektörü iç çarpımı kullanır. Bir afin dönüşüm bunları korumaz. Yine de ayırma teoreminin ve Farkas lemmasının afin biçimleri vardır: ayıran hiperdüzlem bir afin fonksiyonun düzey kümesidir, $y$ sertifikası ise bir doğrusal fonksiyoneldir, yani @def:dual-space içindeki dual uzayın bir elemanıdır.

F4, Kısım 7.4, [[farkas-lemma|Farkas lemmasını]] @thm:auto-farkas biçiminde ispatlar. İspat limit de en yakın nokta da kullanmaz: Fourier-Motzkin yok etmesiyle (@alg:auto-fourier-motzkin) her seferinde bir değişkeni ortadan kaldırır. Bu yüzden $\mathbb{Q}$ gibi her sıralı cisim üzerinde çalışır. @thm:cvxs-farkas bundan çıkar. $Ax = b$, $x \ge 0$ sistemini $Ax \le b$, $-Ax \le -b$ ve $-x \le 0$ eşitsizlikleri olarak yazın. Hiçbiri kesin değildir. Sistemin çözümü yoksa @thm:auto-farkas, hepsi negatif olmayan ve şu koşulları sağlayan $u, v \in \mathbb{R}^m$ ve $w \in \mathbb{R}^k$ çarpanlarını verir:
$$ A^{\mathsf T} u - A^{\mathsf T} v - w = 0 , \qquad b^{\mathsf T} u - b^{\mathsf T} v < 0 . $$
$y = u - v$ ile bu, $A^{\mathsf T} y = w \ge 0$ ve $b^{\mathsf T} y < 0$ demektir. Bu da @thm:cvxs-farkas içindeki ikinci sistemdir. Cebirsel ispat, @sec:cvxs-farkas kısmındaki ispattan daha fazlasını verir: $A$ ve $b$'nin elemanları rasyonel ise $y$ sertifikası rasyonel seçilebilir ve kesin olarak hesaplanabilir. Bunun bedeli işlem yüküdür. Her yok etme adımı eşitsizliklerin sayısının karesini doğurabilir. @alg:cvxs-nnls-cone ise her adımda bir en küçük kareler problemi çözer.

F4'ün `linarith` taktiği tam da bu sertifikaları arar. @eq:cvxs-diet içindeki diyet için $3x + 2y \ge 7$ eşitsizliğini $(1, 1, 0, 0, 0)$ çarpanlarıyla ispatlar.
