---
title: Özet
source: content/S19-trigonometry/11-inverse-trig/summary.md
source_hash: "22008376"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Sinüs, kosinüs ve tanjant bire bir değildir. Her birinin, tanım kümesinin bir parçası üzerinde bir ters fonksiyonu vardır.
2. $-1 \le y \le 1$ için $\arcsin y$, $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığında sinüsü $y$ olan açıdır. $\arccos y$ ise $[0, \pi]$ aralığında kosinüsü $y$ olan açıdır. Her gerçek $y$ için $\arctan y$, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında tanjantı $y$ olan açıdır.
3. Bir ters fonksiyonun değeri esas değerdir: $\sin x = y$ gibi bir denklemin, sabit bir kuralla seçilmiş bir çözümüdür.
4. Hesap makinesindeki $\sin^{-1}$ etiketi arksinüs demektir, $\frac{1}{\sin}$ demek değildir.
5. $[-1, 1]$ içindeki her $y$ için $\sin(\arcsin y) = y$ olur. Ama $\arcsin(\sin x) = x$ eşitliği yalnızca $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ içindeki $x$ için geçerlidir. Diğer iki fonksiyon için de kendi aralıklarıyla aynısı geçerlidir.
6. $\arcsin x + \arccos x = \frac{\pi}{2}$ ve $x > 0$ için $\arctan x + \arctan\frac1x = \frac{\pi}{2}$.
7. $\cos(\arcsin x) = \sqrt{1 - x^2}$, $\cos(\arctan x) = \frac{1}{\sqrt{1 + x^2}}$ ve $\sin(\arctan x) = \frac{x}{\sqrt{1 + x^2}}$. Kökün işaretini ters fonksiyonun görüntü kümesi belirler.
8. $xy < 1$ ise $\arctan x + \arctan y = \arctan\frac{x + y}{1 - xy}$ olur. $x, y > 0$ ve $xy > 1$ ise $\pi$ eklenir.
9. Machin formülü: $\frac{\pi}{4} = 4\arctan\frac15 - \arctan\frac{1}{239}$.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\arcsin y$ | $y$'nin arksinüsü, $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığında sinüsü $y$ olan açı | @sec:atr-arcsine |
| $\arccos y$ | $y$'nin arkkosinüsü, $[0, \pi]$ aralığında kosinüsü $y$ olan açı | @sec:atr-arccos-arctan |
| $\arctan y$ | $y$'nin arktanjantı, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında tanjantı $y$ olan açı | @sec:atr-arccos-arctan |
