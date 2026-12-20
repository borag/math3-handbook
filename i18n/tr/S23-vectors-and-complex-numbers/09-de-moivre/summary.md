---
title: Özet
source: content/S23-vectors-and-complex-numbers/09-de-moivre/summary.md
source_hash: "2cc73ebd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. De Moivre formülü: $z = r(\cos\theta + i\sin\theta)$ ve $r > 0$ ise her $n$ tam sayısı için $z^n = r^n(\cos n\theta + i\sin n\theta)$ olur.
2. $z^n$ sayısını hesaplamak için $|z|$'nin $n$. kuvvetini alın ve bir argümanı $n$ ile çarpın. Elde edilen $n\theta$, $z^n$ sayısının bir argümanıdır ve çoğu zaman esas argüman değildir.
3. Formül yalnızca $n$ tam sayıları içindir. Aynı sayıyı veren açılar, $2$'ye bölündükten sonra farklı sayılar verir.
4. $(\cos\theta + i\sin\theta)^n$ ifadesini açıp kısımları karşılaştırmak $\cos n\theta$ ve $\sin n\theta$ değerlerini verir, örneğin $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$.
5. $|z| = 1$ için $z^n + z^{-n} = 2\cos n\theta$ ve $z^n - z^{-n} = 2i\sin n\theta$ olur. $(z + z^{-1})^n$ ifadesini açmak, $\cos^n\theta$'yı $\theta$'nın katlarının kosinüsleriyle yazmayı sağlar.
6. $\sum_{k = 0}^{n - 1} \cos k\theta$ toplamı bir geometrik serinin gerçek kısmıdır. $\theta$, $2\pi$'nin katı değilse bu toplam $\frac{\sin(n\theta/2)}{\sin(\theta/2)} \cos\frac{(n - 1)\theta}{2}$ değerine eşittir.
7. $\theta = 2\pi/n$ için $\cos k\theta$ ve $\sin k\theta$ toplamları $0$'dır: oklar kapanarak düzgün bir çokgen oluşturur.
8. Tanım gereği $e^{i\theta} = \cos\theta + i\sin\theta$ olur ve $z = re^{i\theta}$ ifadesi $z$ sayısının üstel biçimidir. O zaman $e^{i\alpha}e^{i\beta} = e^{i(\alpha + \beta)}$ ve $(e^{i\theta})^n = e^{in\theta}$ olur.
9. Ancak ve ancak $\alpha - \beta$ farkı $2\pi$'nin bir katı ise $e^{i\alpha} = e^{i\beta}$ olur.
10. $\cos\theta = \frac{1}{2}(e^{i\theta} + e^{-i\theta})$ ve $\sin\theta = \frac{1}{2i}(e^{i\theta} - e^{-i\theta})$ olur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e^{i\theta}$ | birim çember üzerindeki $\cos\theta + i\sin\theta$ sayısı | @sec:exponential-form |
