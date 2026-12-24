---
title: Özet
source: content/C1-numerical-analysis/12-stiffness/summary.md
source_hash: "36b9cc89"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- *Katılık.* Bir problemde açık bir yöntemin adımını doğruluk değil kararlılık sınırlıyorsa ve kapalı bir yöntem problemi çok daha az işle çözüyorsa, problem katıdır. Jacobi matrisinin, yavaş özdeğerlerin yanında gerçek kısmı büyük negatif olan özdeğerleri vardır. @eq:stf-robertson Robertson problemi bunun bir örneğidir.
- *Kararlılık fonksiyonu.* $y' = \lambda y$ test denkleminde (@def:stf-test-equation) bir Runge-Kutta yöntemi $z = h \lambda$ için $y_1 = R(z) y_0$ verir (@def:stf-stability-function). $R$, açık yöntemlerde bir polinom, kapalı yöntemlerde bir rasyonel fonksiyondur (@thm:stf-stability-function). Köşegenleştirilebilir bir doğrusal sistemde her $h \lambda_k$ bölgenin içindeyse yöntem kararlıdır (@prop:stf-linear-system).
- *Bölgeler.* Mutlak kararlılık bölgesi $\mathcal{S}$, test denkleminin çözümlerinin sınırlı kaldığı $z$ değerlerinin kümesidir (@def:stf-region). Çok adımlı bir yöntemde bu bölgenin sınırı sınır eğrisi üzerindedir (@prop:stf-boundary-locus). Adams bölgeleri küçük ve sınırlıdır, BDF bölgeleri ise sınırlı bir kümenin dışıdır.
- *A-kararlılık.* Bölgesi sol yarı düzlemi içeren yöntem A-kararlıdır (@def:stf-a-stable). Ayrıca $R(\infty) = 0$ ise yöntem L-kararlıdır (@def:stf-l-stable). Bölge negatif eksen çevresinde bir sektör içeriyorsa yöntem A($\alpha$)-kararlıdır (@def:stf-a-alpha). Açık yöntemlerin bölgeleri sınırlıdır, bu yüzden hiçbir açık yöntem A-kararlı olamaz (@thm:stf-explicit-not-a-stable). Sol yarı düzlemde kutbu olmayan bir rasyonel $R$ için kararı sanal eksen verir (@prop:stf-maximum-principle).
- *İkinci engel.* A-kararlı doğrusal çok adımlı bir yöntemin mertebesi en çok 2'dir. Mertebesi 2 olan böyle bir yöntemin hata sabiti $C \le -\frac{1}{12}$ olur ve eşitlik yamuk yönteminde sağlanır (@thm:stf-second-barrier). Mertebe yıldızları bu sonuca ikinci bir bakış sunar.
- *Kapalı Runge-Kutta yöntemleri.* Kolokasyon yöntemlerinin kararlılık fonksiyonu $N/D$'dir. $M$, derecesi $r$'den küçük polinomlara ortogonal ise mertebe $s + r$ olur (@def:stf-collocation, @thm:stf-collocation-order). Gauss yöntemlerinin mertebesi $2 s$'dir ve bu yöntemler A-kararlıdır (@thm:stf-gauss-a-stable). Radau IIA yöntemlerinin mertebesi $2 s - 1$'dir ve bu yöntemler L-kararlıdır (@prop:stf-radau-l-stable). Her adımda $s n$ boyutlu bir sistem, basitleştirilmiş Newton yöntemiyle çözülür.
- *Uygulama.* Robertson probleminde mertebesi 5 olan Radau IIA 23 adım, BDF2 393 adım, açık Dormand-Prince çifti ise 36140 adım gerektirir. Katı problemler için yazılan kodlar, mertebe değiştiren BDF yöntemlerini ya da Radau IIA gibi kapalı Runge-Kutta yöntemlerini kullanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R(z)$ | bir yöntemin kararlılık fonksiyonu; $y' = \lambda y$ test denkleminde $y_1 = R(z) y_0$ eşitliğindeki çarpan, $z = h\lambda$ | @sec:stf-regions |
| $\mathcal{S}$ | bir yöntemin mutlak kararlılık bölgesi; $h \lambda = z$ iken yöntemin $y' = \lambda y$ için verdiği çözümlerin sınırlı kaldığı, $\mathbb{C}$'deki $z$ değerlerinin kümesi | @sec:stf-regions |
