---
title: Özet
source: content/A4-rings/07-chinese-remainder-rings/summary.md
source_hash: "68c231ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Değişmeli bir halkanın $I$ ve $J$ idealleri, $I + J = R$ olduğunda, yani bir $a \in I$ ve bir $b \in J$ için $a + b = 1$ olduğunda aralarında asaldır (@def:rcrt-coprime). $\mathbb{Z}$ içinde bu $\gcd(m, n) = 1$ demektir, $F[x]$ içinde ise ortak çarpanın olmaması demektir. $\mathbb{Z}[x]$ içinde $2$ ve $x$ elemanlarının en büyük ortak böleni $1$'dir ama $(2)$ ve $(x)$ aralarında asal değildir.
- Farklı maksimal idealler aralarında asaldır ve $J_1, \dots, J_k$ ideallerinin her biriyle aralarında asal olan bir ideal, onların çarpımıyla da aralarında asaldır (@lem:rcrt-coprime-product). İkişer ikişer aralarında asal idealler için çarpım kesişime eşittir (@prop:rcrt-product-inter).
- Çin kalan teoremi: ikişer ikişer aralarında asal idealler için $R/(I_1 \cdots I_k) \cong R/I_1 \times \dots \times R/I_k$ olur (@thm:rcrt-crt). İspat, $I_i$ modülünde $1$ ve öbür idealler modülünde $0$ olan $e_i$ elemanlarını kurar. Bunların sınıfları, $e_i e_j = 0$ koşulunu sağlayan ve toplamı $1$ olan idempotent elemanlardır. İdeallerin aralarında asal olması koşulu olmazsa teorem geçersizdir: $\mathbb{Z}/4 \not\cong \mathbb{Z}/2 \times \mathbb{Z}/2$.
- $R = \mathbb{Z}$ için teorem, F1'deki Çin kalan teoreminin halka izomorfizması olarak yazılışıdır (@cor:rcrt-f1). $e_i = u_i M/m_i$ elemanları, aynı modüllere sahip her sistemi çözer (@alg:rcrt-integers). $3$, $5$, $7$ modülleri için bu elemanlar $70$, $21$ ve $15$'tir.
- Halkaların çarpımında tersinir elemanlar, idealler ve idempotent elemanlar, çarpanların tersinir elemanlarından, ideallerinden ve idempotent elemanlarından oluşan demetlerdir (@def:rcrt-product-ring, @prop:rcrt-units-product). $e \neq 0, 1$ olan bir idempotent eleman, bir halkayı $R \cong R/(1 - e) \times R/(e)$ biçiminde ayırır (@prop:rcrt-idempotent-split). Bir tamlık bölgesinde böyle bir idempotent eleman yoktur.
- $F[x]$ ve $(x - a_i)$ idealleri için teorem Lagrange interpolasyonudur ve $e_i$ elemanları Lagrange taban polinomlarıdır (@thm:rcrt-interpolation, @alg:rcrt-polynomials). $(x - a_i)^{m_i}$ idealleri, türevlerin önceden verilen değerlerini içeren Hermite interpolasyonunu verir (@cor:rcrt-hermite).
- $\mathbb{Z}$ içindeki bir hesap birkaç asal modülünde yürütülebilir ve sonuç $0$ ile $M$ arasında ya da $-M/2$ ile $M/2$ arasında kalıyorsa sonda geri kurulabilir. $k$ asal için geri kurma, $k^2$'nin bir katı kadar sözcük işlemine mal olur ve Garner yöntemi sayıyı basamak basamak geri kurar.
- $n = p_1^{k_1} \cdots p_r^{k_r}$ için $(\mathbb{Z}/n)^\times$, $(\mathbb{Z}/p_i^{k_i})^\times$ gruplarının çarpımıdır ve bu $\varphi(n)$ formülünü verir. $\mathbb{Z}/n$ halkasının $2^r$ idempotent elemanı vardır (@prop:rcrt-idempotents-zn). $n$ tek sayı ise $1$'in $2^r$ karekökü vardır ve $2$'nin kuvvetleri $1$, $2$ ya da $4$ çarpanı ekler (@prop:rcrt-square-roots).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I + J = R$ | $I$ ve $J$ idealleri aralarında asaldır | @sec:rcrt-coprime |
| $R_1 \times \dots \times R_k$ | $R_1, \dots, R_k$ halkalarının çarpımı; işlemler her bileşende ayrı ayrı yapılır | @sec:rcrt-products |
| $e_i$ | $I_i$ modülünde $1$, öbür idealler modülünde $0$ olan eleman | @sec:rcrt-theorem |
| $R^\times$ | bir $R$ halkasının tersinir elemanlarının grubu | @sec:rcrt-products |
| $l_i$ | $a_i$ düğümünün Lagrange taban polinomu | @sec:rcrt-interpolation |
