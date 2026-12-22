---
title: "Çarpılabilen baytlar"
source: content/D5-coding-theory/05-finite-fields-coding/01-ffc-opening.md
source_hash: "d8ea7d59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Harfleri baytlar olan bir alfabe üzerindeki doğrusal bir kodun, 256 elemanlı bir cisme ihtiyacı vardır. 256 modülündeki kalanlar iş görmez, çünkü orada $2 \cdot 128 = 0$'dır. A5, $\mathbb{F}_{256}$'yı $\mathbb{F}_2$ üzerinde derecesi 8'den küçük olan polinomlardan, çarpımları derecesi 8 olan indirgenemez bir polinom modülünde indirgeyerek kurdu. Toplam bir XOR'dur ve @alg:ffld-arith bir çarpımı sekiz kaydırmayla bulur.

::: example ex:ffc-bytes (Çarpım polinoma bağlıdır)
16 tabanında yazılmış $\texttt{57}$ ve $\texttt{83}$ baytlarını alın. AES şifresinin $x^8 + x^4 + x^3 + x + 1$ polinomuyla çarpımları $\texttt{C1}$'dir. Karekodlar $x^8 + x^4 + x^3 + x^2 + 1$'i kullanır ve orada aynı baytların çarpımı $\texttt{31}$'dir. İki cisim izomorftur, ama iki taraf da aynı polinomu kullanmalıdır.
:::

## A5'ten kullandıklarımız

Bu bölümde $q$ bir asal kuvveti ve $m \ge 1$'dir. @thm:ffld-existence ve @thm:ffld-uniqueness gereğince, izomorfizma farkıyla tek bir $\mathbb{F}_{q^m}$ cismi vardır. @thm:ffld-subfields gereğince bu cismin $q$ elemanlı tek bir alt cismi vardır: $a^q = a$ olan bütün $a$'ların kümesi. Bu, $\mathbb{F}_q$'dur. Üç bilgi daha kullanıyoruz.

1. $\mathbb{F}_{q^m}[x]$'te $x^{q^m} - x$ polinomu, bütün $a \in \mathbb{F}_{q^m}$ elemanları için $x - a$'ların çarpımıdır (@prop:ffld-roots-xq).
2. $\mathbb{F}_{q^m}^\times$ grubu devirlidir ve mertebesi $q^m - 1$'dir. Bir $g$ üretecinin $g^k$ kuvveti ancak ve ancak $\gcd(k, q^m - 1) = 1$ ise bir üreteçtir. Bir $a \ne 0$ elemanı, ancak ve ancak $q^m - 1$'i bölen her $\ell$ asalı için $a^{(q^m - 1)/\ell} \ne 1$ ise bir üreteçtir (@prop:ffld-generators).
3. $a \mapsto a^q$ dönüşümü $\mathbb{F}_{q^m}$'nin bir otomorfizması, [[frobenius-automorphism|Frobenius otomorfizmasının]] bir kuvvetidir. Sabit bıraktığı elemanlar tam olarak $\mathbb{F}_q$'nun elemanlarıdır. $a, a^q, a^{q^2}, \dots$ elemanları $a$'nın $\mathbb{F}_q$ üzerindeki eşlenikleridir.

A5, $a$'nın [[element-minimal-polynomial|minimal polinomunu]] asal $q$ için eşleniklerinden buldu (@prop:ffld-conjugates). Bunu her $q$ için kullanacağız. $d \ge 1$, $a^{q^d} = a$ olan en küçük sayı olsun. O zaman $a$'nın $\mathbb{F}_q$ üzerindeki minimal polinomu şudur:
$$ (x - a)(x - a^q) \cdots (x - a^{q^{d-1}}) , \qquad \text{ve } d \text{ şunu böler: } m . $$ {#eq:ffc-minpoly}

İspat aynıdır. $d$ çarpan birbirinden farklıdır ve $a \mapsto a^q$ dönüşümü onları permüte eder. Demek ki çarpımın katsayıları $\mathbb{F}_q$'dadır. $\mathbb{F}_q$ üzerindeki bir polinomun bir kökü $a$ ise $a^q$ da bir köküdür, dolayısıyla polinom bu çarpıma bölünür. $a^{q^m} = a$ olduğu için en küçük periyot $d$, $m$'yi böler.

::: check chk:ffc-opening
1. $\mathbb{F}_{16}$'nın hangi elemanlarının $\mathbb{F}_2$ üzerinde, hangilerinin $\mathbb{F}_4$ üzerinde tam olarak iki farklı eşleniği vardır?
2. $\texttt{02}$ baytının neden $\mathbb{F}_{256}$'da bir tersi vardır da 256 modülünde yoktur?
3. $\mathbb{F}_{256}^\times$ grubunun kaç üreteci vardır?
:::
