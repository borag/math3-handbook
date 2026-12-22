---
title: Özet
source: content/N3-real-analysis/14-stone-weierstrass/summary.md
source_hash: "1ad6e35b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $Q_n = c_n (1 - t^2)^n$ Landau çekirdekleri, integrali $1$ olan ve kütlesi $0$ noktasında toplanan polinomlardır; $c_n < \sqrt n$ olur (@lem:sw-landau-kernel). $\int f(x + t) Q_n(t) \, dt$ integralleri $f$'ye düzgün yakınsayan polinomlardır. Bu, Weierstrass teoremini bir kez daha ispatlar (@thm:sw-weierstrass).
- Bir $K$ kompakt metrik uzayı üzerindeki fonksiyon cebiri, $C(K)$'nin çarpımlar altında kapalı bir doğrusal alt uzayıdır (@def:sw-subalgebra) ve kapanışı yine bir cebirdir (@prop:sw-closure-algebra). Yoğun bir cebir noktaları ayırır ve hiçbir noktada sıfır olmaz (@def:sw-separates-points). Böyle bir cebir, herhangi iki noktada herhangi iki değeri alır (@lem:sw-two-points).
- N1'in $p_n$ polinomları $[0, 1]$ üzerinde $\sqrt t$'ye düzgün yakınsar ve sabit terimleri yoktur (@alg:sw-square-root). Bu yüzden bir cebirin kapanışı her $f$ ile birlikte $|f|$'yi (@prop:sw-square-root), onunla birlikte de $\max(f, g)$ ve $\min(f, g)$'yi içerir: kapanış bir fonksiyon kafesidir (@def:sw-lattice).
- Herhangi iki noktada herhangi iki değeri alan bir kafes, iki kompaktlık akıl yürütmesiyle $C(K)$ içinde yoğundur (@thm:sw-lattice).
- Stone-Weierstrass teoremi: $C(K)$'nin noktaları ayıran ve hiçbir noktada sıfır olmayan bir alt cebiri yoğundur (@thm:sw-stone-weierstrass). Teorem kompakt bir uzay ister (@pit:sw-compact).
- Karmaşık fonksiyonlar için cebir ayrıca eşlenik almaya göre kapalı olmalıdır (@thm:sw-complex): birim çember üzerinde $z$ cinsinden polinomlar $\bar z$'ye yaklaşamaz. Trigonometrik polinomlar (@def:sw-trigonometric-polynomial), periyodu $2\pi$ olan sürekli fonksiyonlar arasında yoğundur (@cor:sw-trigonometric).
- Uygulamalar: $\mathbb{R}^n$'nin kompakt kümeleri üzerinde çok değişkenli polinomlar (@cor:sw-several-variables), $K \times L$ üzerinde çarpımların toplamları, $C(K)$'nin ayrılabilirliği (@cor:sw-separable), sürekli bir fonksiyonun momentleri (@prop:sw-moments) ve $[0, \infty]$ üzerinde üstel toplamlar.
- $n$ dereceli bir en iyi düzgün yaklaşım vardır (@def:sw-best-approximation, @prop:sw-best-exists). Bir polinom, ancak ve ancak hatası $n + 2$ noktada eş salınım yapıyorsa en iyidir (@thm:sw-equioscillation). $n + 2$ noktada değişen işaretler ise hata için bir alt sınır verir (@prop:sw-vallee-poussin).
- Chebyshev polinomları $T_n(\cos\theta) = \cos n\theta$ eşitliğini sağlar (@def:sw-chebyshev-polynomial) ve $2^{1-n} T_n$, $[-1, 1]$ üzerinde normu en küçük olan $n$. dereceden monik polinomdur (@prop:sw-chebyshev-minimal). Remez algoritması, referans noktalarını değiş tokuş ederek en iyi yaklaşımı hesaplar (@alg:sw-remez).
