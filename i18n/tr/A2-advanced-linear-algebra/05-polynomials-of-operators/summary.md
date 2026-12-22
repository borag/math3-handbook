---
title: Özet
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/summary.md
source_hash: "88fdad00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir cisim üzerindeki polinomlar kalanlı bölünür ve kalanın derecesi bölenin derecesinden küçüktür (@prop:minp-division). Öklid algoritması, monik EBOB $g$'yi ve $s a + t b = g$ eşitliğini sağlayan $s, t$ polinomlarını hesaplar (@prop:minp-bezout). Derecesi pozitif olan her polinom, sıra ve sabit çarpanlar farkıyla tek biçimde indirgenemez polinomların çarpımıdır (@prop:minp-unique-factorization).
- Bir $T$ operatörü ve bir $p$ polinomu için $p(T)$ operatörü, $x$ yerine $T$ koyar. $p \mapsto p(T)$ dönüşümü toplamları ve çarpımları korur. Bu yüzden $T$'nin polinomları değişmelidir ve çekirdekleri ile görüntüleri $T$ altında değişmezdir. $Tv = \lambda v$ ise $p(T) v = p(\lambda) v$ olur ve $p(T)$'nin özdeğerleri $p(\lambda)$ sayılarıdır (@prop:minp-spectral-mapping).
- $T$'yi sıfırlayan polinomlar, tek bir monik $m_T$ polinomunun katlarıdır. Bu polinom minimal polinomdur (@thm:minp-minimal-polynomial). Kökleri $T$'nin özdeğerleridir. Bir vektörün minimal polinomu $m_{T,v}$, $v, Tv, T^2 v, \dots$ Krylov dizisindeki ilk doğrusal bağıntıdan gelir. $m_T$ ise bir taban üzerindeki $m_{T,v_i}$ polinomlarının en küçük ortak katıdır (@prop:minp-lcm).
- Cayley-Hamilton teoremi: $\chi_T(T) = 0$ (@thm:minp-cayley-hamilton). Bu yüzden $m_T$, $\chi_T$'yi böler ve ikisinin indirgenemez çarpanları aynıdır. Ek matris ile yapılan ispat her değişmeli halka üzerinde geçerlidir. $\det(TI - T) = 0$ biçiminde yerine koyma bir ispat değildir.
- $m_T = p_1^{e_1} \cdots p_k^{e_k}$ ise ve $p_i$ farklı monik indirgenemez polinomlarsa, $V$ uzayı $V_i = \ker p_i(T)^{e_i}$ değişmez alt uzaylarının direkt toplamıdır. Bu alt uzaylara izdüşümler, $T$'nin, Bézout'nun verdiği polinomlarıdır (@thm:minp-primary-decomposition).
- Bir operatör, ancak ve ancak minimal polinomu farklı doğrusal çarpanlara ayrılıyorsa köşegenleştirilebilirdir (@thm:minp-diagonalizable). Karesiz bir $m_T$ için $\gcd(m_T, m_T') = 1$ olur ve Öklid algoritması bunu kökleri bulmadan test eder. Köşegenleştirilebilir bir operatörün değişmez alt uzaylara kısıtlamaları köşegenleştirilebilirdir.
- $m_T$ parçalanıyorsa, $T = S + N$ yazılışı tektir. Burada $S$ köşegenleştirilebilir, $N$ nilpotenttir ve $SN = NS$ olur. $S$ ve $N$, $T$'nin polinomlarıdır (@thm:minp-jordan-chevalley). Bu durumda $e^{tT} = e^{tS} e^{tN}$ olur ve $e^{tN}$ serisi sonlu bir yerde biter.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $F[x]$ | katsayıları bir $F$ cisminde olan, $x$ değişkenli polinomlar | @sec:minp-polynomials |
| $\gcd(a, b)$ | iki polinomun monik en büyük ortak böleni | @sec:minp-polynomials |
| $m_T$ | bir $T$ operatörünün minimal polinomu | @sec:minp-minimal-polynomial |
| $m_{T,v}$ | $v$ vektörünün $T$ altındaki minimal polinomu | @sec:minp-minimal-polynomial |
