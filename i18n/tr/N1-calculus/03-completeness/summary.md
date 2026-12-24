---
title: Özet
source: content/N1-calculus/03-completeness/summary.md
source_hash: "7078b185"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Monoton bir dizi ancak ve ancak sınırlıysa yakınsar. Üstten sınırlı artan bir dizi, terimlerinin supremumuna yakınsar (@thm:monotone-convergence). Üstten sınırlı olmayan artan bir dizi ise sonsuza ıraksar.
- $a_{n+1} = f(a_n)$ biçimindeki bir özyineleme için önce bir sınırı ve monotonluğu ispatlayın, sonra limiti $L = f(L)$ denkleminden bulun. Denklem tek başına hiçbir şeyi ispatlamaz.
- Heron yinelemesi $x_{n+1} = \tfrac12 (x_n + c/x_n)$, ikinci adımdan itibaren $\sqrt{c}$'ye azalarak yakınsar ve her adım, bir çarpan farkıyla, hatanın karesini alır. Terimleri rasyoneldir, limiti ise rasyonel olmak zorunda değildir.
- $(1 + 1/n)^n$ artar, $(1 + 1/n)^{n+1}$ azalır ve ikisi de Euler sayısı $e \approx 2.71828$ değerine yakınsar (@prop:e-limit-exists, @def:euler-number). Her $n$ için $e_n < e < f_n$ sınırları geçerlidir.
- Bir alt dizi sırayı korur ve her terimi bir kez kullanır. Yakınsak bir dizinin alt dizileri onun limitine sahiptir, bu yüzden limitleri farklı iki alt dizi ıraksaklığı ispatlar.
- Her sınırlı dizinin yakınsak bir alt dizisi vardır (@thm:bolzano-weierstrass). Bu, aralıkları ikiye bölerek ya da tepe terimleri üzerinden monoton bir alt dizi seçerek gösterilir.
- Gerçek sayılardan oluşan bir dizi ancak ve ancak bir Cauchy dizisiyse yakınsar (@thm:cauchy-criterion). Bu test için limit gerekmez. Adımları $r < 1$ olmak üzere $C r^n$ ile sınırlı olan bir dizi Cauchy dizisidir, ama adımları yalnızca 0'a yakınsayan bir dizi Cauchy dizisi olmak zorunda değildir. $\mathbb{Q}$ içinde bu ölçüt geçerli değildir.
- Üst limit ve alt limit, kuyrukların supremumlarının ve infimumlarının limitleridir. Bunlar alt dizilerin limitlerinin en büyüğü ve en küçüğüdür ve sınırlı bir dizi ancak ve ancak ikisi eşitse yakınsar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e$ | Euler sayısı, $(1 + 1/n)^n$ ifadesinin limiti, yaklaşık 2.71828 | @sec:cpl-number-e |
| $\limsup a_n$ | bir dizinin üst limiti, kuyruklarının supremumlarının limiti | @sec:cpl-limsup |
| $\liminf a_n$ | bir dizinin alt limiti, kuyruklarının infimumlarının limiti | @sec:cpl-limsup |
