---
title: Özet
source: content/D1-discrete-mathematics/06-recurrence-relations/summary.md
source_hash: "f1bb8c98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Birçok sayım bir indirgeme bağıntısına uyar: $n$ büyüklüğündeki bir nesneyi daha küçük bir nesneye ve küçük bir parçaya ayırın. Hanoi kuleleri $T_n = 2T_{n-1} + 1 = 2^n - 1$ hamle ister (@prop:hanoi-moves), genel konumdaki $n$ doğru $L_n = L_{n-1} + n = 1 + n(n+1)/2$ bölge oluşturur (@prop:lines-regions) ve $1 \times n$ şeridin karelerle ve dominolarla döşemelerinin sayısı $F_{n+1}$'dir (@prop:rec-square-domino).
- Sabit katsayılı, $k$. mertebeden bir doğrusal indirgeme bağıntısı $a_n$'yi $c_1 a_{n-1} + \dots + c_k a_{n-k} + f(n)$ olarak verir (@def:linear-recurrence). İlk $k$ terim çözümü belirler ve $f = 0$ için çözümlerin toplamları ve katları da çözümdür (@prop:rec-solutions).
- Karakteristik polinom $x^k - c_1 x^{k-1} - \dots - c_k$ polinomudur (@def:recurrence-characteristic-polynomial) ve $r^n$, ancak ve ancak $r$ bir kökse bir çözümdür (@prop:rec-geometric-solution). $k$ farklı kök varsa çözümler $b_1 r_1^n + \dots + b_k r_k^n$ dizileridir (@thm:distinct-roots-solution); kökler karmaşık olabilir.
- Katlılığı $m$ olan bir $r$ kökü, derecesi $m$'den küçük bir $q$ polinomuyla bir $q(n) r^n$ terimi katar (@thm:repeated-roots-solution). İspat, $(\Delta_r a)_n = a_{n+1} - r a_n$ ile kökleri birer birer ayırır (@lem:rec-peel, @lem:rec-step).
- Fazladan bir $f(n)$ terimi varsa her çözüm, bir özel çözümle bir homojen çözümün toplamıdır (@thm:inhomogeneous-solution). $f(n) = Q(n) s^n$ için, $m$ $s$'nin bir kök olarak katlılığı olmak üzere $n^m q(n) s^n$ biçimini deneyin (@prop:rec-particular). Başlangıç değerlerini en son uydurun.
- $\phi = (1 + \sqrt{5})/2$ altın oranı ve $\psi = (1 - \sqrt{5})/2$, $x^2 - x - 1$ polinomunun kökleridir (@def:golden-ratio). Binet formülü $F_n = (\phi^n - \psi^n)/\sqrt{5}$ biçimindedir (@thm:binet), bu yüzden $F_n$, $\phi^n/\sqrt{5}$'e en yakın tam sayıdır ve $F_{n+1}/F_n - \phi = \psi^n / F_n$ olur.
- Hızlı ikiye katlama, $F_{2k} = F_k(2F_{k+1} - F_k)$ ve $F_{2k+1} = F_k^2 + F_{k+1}^2$ eşitliklerinden $F_n$'yi yaklaşık $\log_2 n$ turda hesaplar (@prop:rec-doubling, @alg:fast-doubling). `float64` ile Binet formülü ilk kez $n = 76$'da bozulur.
- Doğrusal olmayan bazı kurallar, dizinin $b_n = \log a_n$ ya da $b_n = 1/a_n$ gibi bir değişikliğiyle ya da indisin, böl ve yönet için $n = 2^j$ gibi bir değişikliğiyle doğrusal olur. İlk terimlerden yapılan bir tahminin ispata ihtiyacı vardır (@pit:rec-guess).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\phi$ | altın oran $(1 + \sqrt{5})/2$ | @sec:binet |
| $\psi$ | $x^2 - x - 1$ polinomunun öbür kökü $(1 - \sqrt{5})/2$ | @sec:binet |
