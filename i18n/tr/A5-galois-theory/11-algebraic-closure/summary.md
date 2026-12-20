---
title: Özet
source: content/A5-galois-theory/11-algebraic-closure/summary.md
source_hash: "13ab9692"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Her sabit olmayan polinomun bir cismin içinde kökü varsa bu cisme cebirsel kapalı denir (@def:aclo-closed). O zaman her polinom doğrusal çarpanlara parçalanır, indirgenemez polinomların derecesi 1 olur ve cismin has bir cebirsel genişlemesi yoktur (@thm:aclo-closed-equiv). $\mathbb{C}$ cebirsel kapalıdır, $\mathbb{R}$, $\mathbb{Q}$ ve $\mathbb{F}_p$ ise değildir.
- Cebirsel kapalı bir $L$ cisminin, bir $K$ alt cismi üzerinde cebirsel olan elemanları cebirsel kapalı bir cisim oluşturur (@prop:aclo-qbar-closed). $L = \mathbb{C}$ ve $K = \mathbb{Q}$ için bu cisim $\overline{\mathbb{Q}}$'dur, yani cebirsel sayılar cismidir.
- $K$'nin bir cebirsel kapanışı, cebirsel kapalı olan bir cebirsel genişlemedir (@def:aclo-closure). Artin'in inşası bir maksimal ideal aracılığıyla her polinomun bir kökünü aynı anda ekler ve bunu tekrarlar (@thm:aclo-existence). $K$'nin cebirsel kapalı bir cisme gömülmesi, her cebirsel genişlemeye genişletilebilir. Böylece cebirsel kapanış bir $K$-izomorfizması farkıyla tektir, ama izomorfizma tek değildir (@thm:aclo-uniqueness).
- $\overline{\mathbb{F}}_p$, $\mathbb{F}_{p^{n!}}$ cisimlerinin birleşimidir ve her $p^n$ mertebesinden tek bir alt cisim içerir (@prop:aclo-fpbar).
- Cebirsel sayılar sayılabilirdir, bu yüzden gerçek sayıların çoğu aşkındır (@prop:aclo-countable). Gerçek cebirsel sayıları aşamalar hâlinde sıralarsak 1. aşamada $-1, 0, 1$, 2. aşamada 28 sayı daha elde ederiz (@alg:aclo-enumerate). Köşegen yöntemi ise listenin dışında kalan bir sayı kurar.
- Liouville teoremi: derecesi $d \geq 1$ olan gerçek bir cebirsel $\alpha$ için, bir $c > 0$ sabitiyle $|\alpha - p/q| \geq c/q^d$ olur (@thm:aclo-liouville). Bir Liouville sayısı böyle her sınırı ihlal eder ve aşkındır (@cor:aclo-liouville-transcendental). Liouville sabiti $\sum 10^{-k!}$ bir Liouville sayısıdır (@ex:aclo-liouville-constant).
- Hermite ve Lindemann, $e$ ile $\pi$'nin aşkın olduğunu ve cebirsel $\alpha \neq 0$ için $e^\alpha$'nın da aşkın olduğunu ispatladılar (@prop:aclo-hermite-lindemann, ispatsız verilmiştir).
- Sıfırdan farklı hiçbir polinom elemanların üzerinde sıfır olmuyorsa bu elemanlara cebirsel bağımsız denir (@def:aclo-independent). $K(S)$ üzerinde aşkın bir eleman eklemek, bir kümenin bağımsız kalmasını sağlar (@lem:aclo-adjoin) ve değişim lemması geçerlidir (@prop:aclo-exchange).
- Bir aşkınlık tabanı, $L$'nin $K(B)$ üzerinde cebirsel olduğu bağımsız bir $B$ kümesidir (@def:aclo-basis). Tabanlar vardır ve hepsinin büyüklüğü aynıdır, bu sayıya aşkınlık derecesi denir (@thm:aclo-degree-invariant). $\mathbb{Q}(x, y, \sqrt{x^2 + y^2})$ cisminin derecesi 2'dir, $\mathbb{Q}(e, \pi)$ cisminin derecesi ise bilinmiyor (@ex:aclo-trdeg). Karakteristik 0'da $K(f_1, \dots, f_m)$'nin derecesi Jacobi matrisinin rankıdır (@rem:aclo-jacobian).
- Karakteristiği ve aşkınlık derecesi aynı olan cebirsel kapalı cisimler izomorftur (@prop:aclo-closed-isomorphic). Dolayısıyla $\mathbb{C}$'nin $\sigma(\pi) = e$ olan otomorfizmaları vardır.
- $B$ bağımsız olmak üzere $L = K(B)$ ise $L/K$ genişlemesine saf aşkın genişleme denir (@def:aclo-pure). En sade biçimde yazılmış $u = f/g \notin K$ için $[K(t) : K(u)] = \max(\deg f, \deg g)$ olur (@lem:aclo-rational-degree). Lüroth teoremi: $K \subsetneq M \subseteq K(t)$ olan her $M$ cismi, bir $u$ için $K(u)$'dur (@thm:aclo-luroth). $x^2 + y^2 = 1$ çemberinin fonksiyon cismi $K(t)$'dir ve $t = q/p$ seçimi $(p^2 - q^2, 2pq, p^2 + q^2)$ üçlüsünü verir (@prop:aclo-circle).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{K}$ | $K$ cisminin bir cebirsel kapanışı | @sec:aclo-closure |
| $\operatorname{trdeg}_K L$ | $L$'nin $K$ üzerindeki aşkınlık derecesi, yani bir aşkınlık tabanının büyüklüğü | @sec:aclo-bases |
