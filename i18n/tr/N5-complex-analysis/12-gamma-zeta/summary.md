---
title: Özet
source: content/N5-complex-analysis/12-gamma-zeta/summary.md
source_hash: "873a188e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Fonksiyon elemanı, bir disk üzerinde tanımlı holomorf bir fonksiyondur. Bir yol boyunca analitik devam, yolu örten disklerdeki elemanlardan oluşan bir zincirdir ve sonu zincire bağlı değildir (@def:gz-function-element, @def:gz-continuation-path, @thm:gz-uniqueness).
- Uçları sabit homotopik yollar boyunca devamlar uyuşur. Basit bağlantılı bir bölgede, her yol boyunca devam ettirilebilen bir eleman bütün bölgeye genişletilebilir (@thm:gz-monodromy). $0$ çevresindeki yollar boyunca $\log z$ ve $\sqrt z$ değerlerini değiştirir.
- Bir serinin yakınsaklık çemberi doğal sınır olabilir. $\sum z^{2^n}$ serisi buna örnektir (@def:gz-natural-boundary, @prop:gz-lacunary). Hadamard boşluk teoremi çok daha fazla örnek verir (@thm:gz-gap).
- Euler integrali $\Gamma$ fonksiyonunu $\operatorname{Re} z > 0$ üzerinde tanımlar. $\Gamma(z + 1) = z \Gamma(z)$ bağıntısı onu, $n \le 0$ tam sayıları çıkarılmış $\mathbb{C}$ kümesine devam ettirir. Bu noktalarda $\Gamma$ basit kutuplara sahiptir ve rezidüleri $\frac{(-1)^n}{n!}$ olur (@thm:gz-gamma-continuation, @prop:gz-gamma-residues).
- Gauss limiti ve Weierstrass çarpımı $\frac1\Gamma$ fonksiyonunun bir tam fonksiyon olduğunu gösterir, bu yüzden $\Gamma$ sıfıra sahip değildir (@thm:gz-gamma-product, @cor:gz-gamma-no-zeros). Yansıma formülü $\Gamma(z) \Gamma(1 - z) = \frac{\pi}{\sin \pi z}$ ve ikileme formülü bunlardan çıkar (@thm:gz-reflection, @thm:gz-duplication). Beta fonksiyonu $\frac{\Gamma(a) \Gamma(b)}{\Gamma(a + b)}$ ifadesine eşittir (@def:gz-beta, @prop:gz-beta-gamma).
- Riemann zeta fonksiyonu olan $\sum n^{-s}$ serisi $\operatorname{Re} s > 1$ üzerinde holomorftur ve asallar üzerindeki Euler çarpımına eşittir, bu yüzden orada sıfıra sahip değildir (@def:gz-zeta, @thm:gz-euler-product). $\operatorname{Re} s > 0$ bölgesine devam ettirilebilir ve $1$ noktasında rezidüsü $1$ olan basit bir kutba sahiptir (@thm:gz-zeta-continuation).
- Teta fonksiyonu $\theta(\frac1t) = \sqrt t \, \theta(t)$ bağıntısını sağlar (@def:gz-theta, @prop:gz-theta). Riemann integraliyle birlikte, $\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$ için $\Lambda(s) = \Lambda(1 - s)$ fonksiyonel denklemini ve $\zeta$ fonksiyonunun $\mathbb{C} \setminus \{1\}$ kümesine devamını verir (@thm:gz-functional-equation).
- $\zeta$ fonksiyonunun aşikâr sıfırları $-2, -4, -6, \dots$ sayılarıdır ve $\zeta(-n) = (-1)^n \frac{B_{n + 1}}{n + 1}$ olur (@prop:gz-zeta-bernoulli). Diğer sıfırları $0 \le \operatorname{Re} s \le 1$ şeridinde, $\operatorname{Re} s = \frac12$ doğrusuna göre simetrik biçimde yer alır.
- $3 + 4 \cos \phi + \cos 2\phi \ge 0$ eşitsizliği sayesinde $\zeta(1 + it) \ne 0$ olur (@thm:gz-no-zeros-line). Bu, $\pi(x) \sim \frac{x}{\ln x}$ asal sayı teoreminin analitik girdisidir (@thm:gz-prime-number). Riemann hipotezi, şeritteki bütün sıfırların $\operatorname{Re} s = \frac12$ doğrusu üzerinde olduğunu söyler.
- Yansıma formülüyle birlikte Lanczos serisi $\Gamma$ fonksiyonunu hesaplar, Borwein ağırlıkları ise $\zeta$ fonksiyonunu hesaplar. Hardy fonksiyonunun işaret değişimleri, kritik doğru üzerindeki $14.1347$, $21.0220$ ve $25.0109$ sıfırlarını bulur (@alg:gz-lanczos, @alg:gz-zeta).
