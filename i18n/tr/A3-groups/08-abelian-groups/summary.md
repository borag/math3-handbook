---
title: Özet
source: content/A3-groups/08-abelian-groups/summary.md
source_hash: "ea6be87e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir değişmeli grup, sonlu sayıda elemanın tam sayı katsayılı bileşimlerinden oluşan $\langle g_1, \dots, g_n \rangle$ kümesi olduğunda sonlu üreteçlidir (@def:fab-finitely-generated). Böyle bir grup, $\mathbb{Z}^n / K$ bölüm grubudur. Burada $K$, bağıntıların alt grubudur (@prop:fab-quotient-of-zn).
- $T(G)$ burulma alt grubu, mertebesi sonlu olan elemanların kümesidir (@def:fab-torsion) ve $G / T(G)$ burulmasızdır.
- Serbest bir Abel grubunun bir tabanı vardır ve bu grup $\mathbb{Z}^n$ ile izomorftur (@def:fab-free-abelian). Kare bir tam sayı matrisinin satırları ancak ve ancak determinantı $\pm 1$ ise $\mathbb{Z}^n$'nin bir tabanını oluşturur (@prop:fab-unimodular). Bir tabanın eleman sayısı olan rank iyi tanımlıdır (@thm:fab-rank-invariant) ve $\mathbb{Z}^n$'nin her alt grubu, rankı en çok $n$ olan serbest bir gruptur (@thm:fab-subgroup-free).
- Tam sayı satır ve sütun işlemleri her tam sayı matrisini, $d_1 \mid d_2 \mid \dots$ olacak biçimde $PAQ = \operatorname{diag}(d_1, \dots, d_r)$ olan Smith biçimine getirir (@thm:fab-smith, @alg:fab-smith). $d_1 \cdots d_k$ çarpımları, $k \times k$ minörlerin en büyük ortak bölenleridir, bu yüzden biçim tektir (@prop:fab-smith-minors).
- Her sonlu üreteçli değişmeli grup, $d_1 \mid \dots \mid d_t$ olacak biçimde $\mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ grubudur. $s$ rankı ve $d_i$ değişmez çarpanları grup tarafından belirlenir (@thm:fab-structure). Bunlar, bir bağıntı matrisinin Smith biçiminden okunur (@alg:fab-structure). $A$'nın satırlarının gerdiği alt kafesin indeksi $|\det A|$'dır (@prop:fab-index-det).
- Çin kalan teoremi her değişmez çarpanı asal kuvvetlere, yani elemanter bölenlere ayırır (@def:fab-elementary-divisors). Bunlar, $p^j$ ile sıfırlanan elemanların sayıları olan $|G[p^j]|$ sayılarıyla belirlenir (@thm:fab-uniqueness). Mertebesi $p^n$ olan $p(n)$ tane değişmeli grup vardır, $n$'nin her bölüntüsü için bir tane (@prop:fab-count-p-power).
- Sonlu bir değişmeli grubun üssü, en büyük değişmez çarpanıdır ve mertebesi bu sayı olan bir eleman vardır (@prop:fab-exponent-element). Bir cismin çarpımsal grubunun sonlu her alt grubu devirlidir (@prop:fab-field-cyclic). $p$ tek sayı ise $U(p^k)$ grubu devirlidir ve $k \geq 3$ için $U(2^k) \cong \mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$'dir (@prop:fab-units-structure).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T(G)$ | $G$ değişmeli grubunun burulma alt grubu | @sec:fab-additive |
