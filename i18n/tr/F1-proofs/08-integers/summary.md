---
title: Özet
source: content/F1-proofs/08-integers/summary.md
source_hash: "2eb615f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbb{Z}$ tam sayıları, aritmetik kurallarına (@def:integers) ve sıralama kurallarına (@def:int-order) uyar ve iyi sıralama ilkesini sağlar. Bu kurallardan $a \cdot 0 = 0$, $(-a)(-b) = ab$, sıfırdan farklı bir çarpanın sadeleşmesi ve eşitsizlik kuralları çıkar.
- $b = ak$ olacak şekilde bir $k$ tam sayısı varsa $a$ tam sayısı $b$'yi böler ve bu $a \mid b$ diye yazılır (@def:divides). $b$ ile $c$'nin bir ortak böleni, her $bx + cy$ tam sayı bileşimini böler (@prop:divides-rules).
- $b > 0$ için her $a$ tam sayısı, $0 \leq r < b$ olmak üzere tek bir biçimde $a = qb + r$ olarak yazılır (@thm:division-algorithm). Varlığı iyi sıralama ilkesi ispatlar, tekliği ise $r$ üzerindeki sınır verir.
- $a$ ile $b$'nin en büyük ortak böleni, ortak bölenlerinin en büyüğüdür (@def:gcd). $\gcd(a, b) = \gcd(b, a \bmod b)$ olduğundan (@lem:gcd-step) Öklid algoritması onu bulur (@thm:euclid-algorithm) ve iki tur sayıları yarıya indirir (@prop:div-euclid-halving).
- Bézout özdeşliği: $ax + by = \gcd(a, b)$ olacak şekilde $x$ ve $y$ tam sayıları vardır ve en büyük ortak bölen, tam sayı bileşimlerinin en küçük pozitif olanıdır (@thm:bezout). Genişletilmiş algoritma $x$ ile $y$'yi bulur (@alg:extended-euclid).
- $ax + by = c$ denkleminin ancak ve ancak $\gcd(a, b) \mid c$ ise tam sayı çözümleri vardır (@prop:div-linear-solvable).
- Aralarında asal tam sayıların en büyük ortak böleni 1'dir (@def:coprime). $a \mid bc$ ve $\gcd(a, b) = 1$ ise $a \mid c$ olur (@lem:div-coprime-divides).
- Her ortak kat, en küçük ortak katın bir katıdır (@prop:div-lcm-divides) ve $a, b > 0$ için $\gcd(a, b) \operatorname{lcm}(a, b) = ab$ olur (@prop:gcd-times-lcm).
- $b \geq 2$ tabanı için her $n \geq 1$ sayısının tek bir taban gösterimi vardır: $n = (d_k \dots d_0)_b$ (@prop:base-representation-unique). Ardışık bölme basamakları sağdan başlayarak bulur, Horner kuralı ise basamakları sayıya dönüştürür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Z}$ | tam sayılar kümesi | @sec:integer-rules |
| $a \mid b$ | $a$, $b$'yi böler | @sec:divisibility |
| $a \nmid b$ | $a$, $b$'yi bölmez | @sec:divisibility |
| $a \bmod b$ | $a$'nın $b$'ye bölümünden kalan | @sec:division-algorithm |
| $\gcd(a, b)$ | $a$ ile $b$'nin en büyük ortak böleni | @sec:gcd |
| $\operatorname{lcm}(a, b)$ | $a$ ile $b$'nin en küçük ortak katı | @sec:bezout |
| $(d_k \dots d_0)_b$ | $b$ tabanında $d_k, \dots, d_0$ basamaklarına sahip sayı | @sec:base-representation |
