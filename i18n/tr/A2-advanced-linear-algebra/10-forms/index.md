---
title: Çift doğrusal ve kuadratik formlar
source: content/A2-advanced-linear-algebra/10-forms/index.md
source_hash: "12bd7793"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:form-opening içindeki üç eğri, $x^2 + y^2 = 1$, $x^2 - y^2 = 1$ ve $2xy = 1$ denklemlerinin çözümleridir. Her sol taraf, $(x, y)$ değişkenlerinde bir kuadratik formdur. İkinci ve üçüncü eğrinin şekli aynıdır, çünkü $u = (x + y)/\sqrt2$ ve $v = (x - y)/\sqrt2$ için $2xy = u^2 - v^2$ olur. Birincisi farklıdır ve hiçbir koordinat değişimi onu ikincisine çeviremez. Bu bölüm bunun nedenini açıklar.

::: figure fig:form-opening {fig=a2-form-opening width=0.95}
Üç kuadratik formun $Q = 1$ (renkli) ve $Q = -1$ (siyah, kesikli) seviye eğrileri. Solda: $x^2 + y^2$, $Q = -1$ eğrisi yok. Ortada: $x^2 - y^2$. Sağda: $2xy$, yani ortadaki formun 45 derece döndürülmüş hâli. Gri doğrular: $Q = 0$ olan vektörler.
:::

A1'de kuadratik form, gerçek simetrik bir $A$ matrisi için $x^{\mathsf T}Ax$ idi ve spektral teorem esas eksenleri verdi. Burada bu varsayımlardan ikisini bırakıyoruz. Cisim herhangi bir cisim olabilir ve taban değişimlerinin ortogonal olması gerekmez. $P$ matrisiyle yapılan bir taban değişimi $A$'yı $P^{-1}AP$ ile değil, $P^{\mathsf T}AP$ ile değiştirir. Dolayısıyla soru, hangi matrislerin kongrüent olduğu ve kongrüentlik altında nelerin değişmediğidir. $\mathbb{R}$ üzerinde cevap Sylvester'ın eylemsizlik yasasıdır: pozitif, negatif ve sıfır karelerin sayıları. Bölüm, $u_1v_2 - u_2v_1$ işaretli alanı gibi alterne formları ve karmaşık uzayların Hermitsel formlarını da ele alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çift doğrusal formun bir tabandaki matrisini yazmak ve onu kongrüent bir matrise dönüştürmek;
- simetrik yok etmeyle bir simetrik form için ortogonal bir taban bulmak;
- $1 + 1 \neq 0$ olduğunda bir kuadratik form ile onun simetrik çift doğrusal formu arasında geçiş yapmak;
- gerçek bir kuadratik formun rankını ve imzasını bulmak ve Sylvester'ın eylemsizlik yasasını kullanmak;
- bir koniği ya da bir kuadrik yüzeyi imzasından adlandırmak ve bir kritik noktayı Hesse matrisiyle sınıflandırmak;
- bir alterne form için simplektik bir taban bulmak;
- bu olguları Hermitsel formlara genişletmek.

## Ön koşullar

A1'den [[quadratic-form|kuadratik formlar]], [[positive-definite|pozitif tanımlı]] matrisler ve simetrik matrisler için [[spectral-decomposition|spektral teorem]] gerekir. Bu kitaptan cisimler ve karakteristikleri (Bölüm 1), dual uzay (Bölüm 3) ve imza ile özdeğerler arasındaki bağ için Bölüm 9'daki spektral teorem gerekir.
