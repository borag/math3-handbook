---
title: Özet
source: content/A2-advanced-linear-algebra/10-forms/summary.md
source_hash: "9e41cd1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir çift doğrusal formun matrisi, $a_{ij} = B(v_i, v_j)$ olan $A$ matrisidir ve $B(u, v) = x^{\mathsf T}Ay$ olur. Taban değişimi $A$ matrisini kongrüent $P^{\mathsf T}AP$ matrisiyle değiştirir. Rank değişmez, determinant sıfırdan farklı bir kareyle çarpılır.
- $B$ formunun radikali, $V$'nin tüm vektörlerine ortogonal olan vektörlerin kümesidir. Radikal 0 ise form dejenere olmayan bir formdur ve bu, ancak ve ancak $\det A \neq 0$ ise gerçekleşir.
- $1 + 1 \neq 0$ olduğunda her simetrik formun bir ortogonal tabanı vardır. Simetrik yok etme bu tabanı $O(n^3)$ işlemle bulur ve $\mathbb{C}$ üzerinde tek değişmez ranktır.
- Bir cisim üzerinde kuadratik formda $Q(av) = a^2Q(v)$ olur ve formun bir $B_Q(u, v) = Q(u + v) - Q(u) - Q(v)$ çift doğrusal formu vardır. $1 + 1 \neq 0$ olduğunda polarizasyon, kuadratik formlarla simetrik çift doğrusal formları bire bir eşleştirir.
- Sylvester'ın eylemsizlik yasası: pozitif, negatif ve sıfır karelerin $n_+$, $n_-$ ve $n_0$ sayıları ortogonal tabana bağlı değildir. İki gerçek simetrik matris, ancak ve ancak imzaları aynıysa kongrüenttir.
- İmza; özdeğerlerin işaretlerinden, simetrik yok etmenin pivotlarının işaretlerinden ya da öncü esas minörlerin işaret değişimlerinden bulunabilir.
- İmza konikleri ve kuadrik yüzeyleri adlandırır. Hesse matrisi dejenere değilse, Hesse matrisinin imzası bir kritik noktayı sınıflandırır.
- Bir alterne formda $B(v, v) = 0$ olur. Alterne formun bir simplektik tabanı vardır, bu yüzden rankı çifttir ve tek değişmezi rankıdır. Bir alterne matrisin determinantı, Pfaffian'ının karesidir.
- Bir Hermitsel form $P^*AP$ ile değişir. $1$, $-1$ ve $0$ değerlerini alan bir ortogonal tabanı vardır ve imzası, matrisinin özdeğerlerinin işaretlerini sayar.
- Bir Hermitsel formun gerçek kısmı simetrik bir form, sanal kısmı alterne bir formdur. Hermitsel bir $2 \times 2$ matrisin determinantı, imzası $(1, 3)$ olan gerçek bir kuadratik formdur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{rad} B$ | bir çift doğrusal formun radikali | @sec:form-bilinear |
| $(n_+, n_-)$ | gerçek bir kuadratik formun imzası | @sec:form-inertia |
| $J_m$ | $F^{2m}$ üzerindeki standart alterne formun matrisi | @sec:form-alternating |
| $\operatorname{Pf}(A)$ | çift mertebeli bir alterne matrisin Pfaffian'ı | @sec:form-alternating |
