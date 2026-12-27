---
title: Özet
source: content/T8-diophantine-approximation/01-dirichlet/summary.md
source_hash: "a2a55cfb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Gerçek bir $n \times m$ matrisi $A$ ve $Q \geq 1$ için, $|q|_\infty \leq Q$ ve $|Aq - p|_\infty < Q^{-m/n}$ olacak şekilde $q \neq 0$ ve $p$ tam sayı vektörleri vardır (@thm:dgeo-dirichlet).
- $1, \alpha_1, \dots, \alpha_n$ gerçek bir sayı cisminin tabanı ise $n$ üssü, $q \cdot \alpha - p$ formu için iyileştirilemez (@thm:dgeo-perron). Aynısı, bir ortak paydanın $\frac1n$ üssü için de geçerlidir (@cor:dgeo-bad-transpose).
- Ardışık minimumların çarpımı ile cismin hacminin çarpımı, yalnızca $n$'ye bağlı bir sabit farkıyla eş hacimdir (@thm:dgeo-second-theorem, @cor:dgeo-second-general).
- Minimumlara ulaşan vektörler bir taban olmak zorunda değildir (@ex:dgeo-not-a-basis).
- Kutupsal cismin dual kafes üzerindeki minimumları, bir sabit farkıyla, ters sırada çarpmaya göre terslerdir (@thm:dgeo-dual-minima).
- $\omega$ ve $\lambda$ üsleri birbirini sınırlar (@thm:dgeo-khinchin-transference).
- $1, \alpha_1, \dots, \alpha_n$ sayıları $\mathbb{Q}$ üzerinde bağımsız ise $\alpha$'nın katları modulo $1$ her noktanın yakınına gelir (@thm:dgeo-kronecker). Genel olarak hangi noktalara yaklaşıldığını $\alpha$'nın tam sayı bağıntıları belirler (@cor:dgeo-kronecker-relations).
- LLL algoritması, uzunluğu en çok $2^{(n-1)/2}\lambda_1$ olan bir vektörü az sayıda adımda bulur (@thm:dgeo-lll). Ortak paydalar ve tam sayı bağıntıları verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert x \rVert$ | $x$ gerçek sayısının en yakın tam sayıya uzaklığı | @sec:dgeo-opening |
| $\lvert x \rvert_\infty$ | bir $x$ vektörünün koordinatlarının mutlak değerlerinin en büyüğü | @sec:dgeo-opening |
| $\omega(\alpha)$ | katsayıları $\alpha$ olan doğrusal formun üssü | @sec:dgeo-systems |
| $\lambda(\alpha)$ | $\alpha$ sayıları için bir ortak paydanın üssü | @sec:dgeo-systems |
| $\lvert x \rvert_K$ | birim yuvarı $K$ olan norm | @sec:dgeo-minima |
| $\lambda_i(K, \Lambda)$ | $i$'inci ardışık minimum | @sec:dgeo-minima |
| $K^*$ | $K$ dışbükey cisminin kutupsal cismi | @sec:dgeo-transference |
| $\Lambda^*$ | $\Lambda$'nın dual kafesi | @sec:dgeo-transference |
