---
title: Özet
source: content/S17-functions-and-graphs/04-absolute-value-functions/summary.md
source_hash: "2d6e7fc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $a \ge 0$ için $|a| = a$, $a < 0$ için $|a| = -a$ olur. $|a - b| = |b - a|$ sayısı, sayı doğrusunda $a$ ile $b$ arasındaki uzaklıktır.
2. $|ab| = |a| \cdot |b|$ ve $b \ne 0$ için $\left|\frac ab\right| = \frac{|a|}{|b|}$ olur. Bir çarpan, mutlak değerin dışına kendi mutlak değeri olarak çıkar: $|2x - 6| = 2|x - 3|$.
3. Üçgen eşitsizliği: $|a + b| \le |a| + |b|$. Eşitlik ancak ve ancak $a$ ile $b$ zıt işaretli değilse sağlanır.
4. $y = |x|$ grafiği, köşesi orijinde olan bir V biçimindedir. $y = a|x - h| + k$ grafiği, köşesi $(h, k)$ olan, eğimleri $\pm a$ olan ve simetri doğrusu $x = h$ olan bir V biçimindedir.
5. $|f(x)|$ grafiği, $f$ grafiğinin $x$ ekseninin altında kalan parçalarını yukarı katlar. $f(|x|)$ grafiği, $f$ grafiğinin sağ yarısını korur ve bu yarının $y$ eksenine göre simetriğini sol yarıya koyar.
6. $c > 0$ için: $|u| = c$ demek $u = \pm c$ demektir; $|u| < c$ demek $-c < u < c$ demektir; $|u| > c$ demek $u < -c$ ya da $u > c$ demektir. Ayrıca $|u| = |v|$ demek $u = \pm v$ demektir.
7. Durumlara ayırarak çözmek için sayı doğrusunu mutlak değerlerin içindeki ifadelerin köklerinde bölün, her parçada mutlak değer işaretlerini kaldırın ve bir çözümü yalnızca kendi parçasında kalıyorsa tutun.
8. Parçalı fonksiyonun tanım kümesinin her parçasında ayrı bir formülü vardır. Parçalar çakışmamalıdır. İçi boş noktalar, bir parçanın içermediği noktaları gösterir.
9. $c|x - a|$ biçimindeki terimlerin ve doğrusal bir terimin toplamı bir parçalı fonksiyondur. Bu fonksiyon, kırılma noktaları arasındaki her parçada doğrusaldır.
10. $\max(a, b) = \frac{a + b + |a - b|}{2}$ ve $\min(a, b) = \frac{a + b - |a - b|}{2}$ olur.
11. $\lfloor x \rfloor$ tam değeri, $x$'ten büyük olmayan en büyük tam sayıdır. $\lfloor x \rfloor = n$ eşitliği ancak ve ancak $n \le x < n + 1$ ise sağlanır. Tam sayı olan her $m$ için $\lfloor x + m \rfloor = \lfloor x \rfloor + m$ olur.
12. $N$ ve $d$ pozitif tam sayı ise $1, 2, \dots, N$ sayıları arasında $d$'nin $\left\lfloor \frac Nd \right\rfloor$ tane katı vardır.
13. Basamak fonksiyonları, aralıklarının her birinde sabittir. Tam değer fonksiyonu, tavan fonksiyonu ve başlanan birime göre alınan ücretler basamak fonksiyonlarıdır. Kesirli kısım $x - \lfloor x \rfloor$, $[0, 1)$ aralığında kalır ve her 1 birimlik adımdan sonra tekrar eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lvert x \rvert$ | $x$'in mutlak değeri, yani 0'a uzaklığı | @sec:abs-distance |
| $\lfloor x \rfloor$ | $x$'in tam değeri, yani $x$'ten büyük olmayan en büyük tam sayı | @sec:abs-steps |
| $\lceil x \rceil$ | $x$'in tavanı, yani $x$'ten küçük olmayan en küçük tam sayı | @sec:abs-steps |
