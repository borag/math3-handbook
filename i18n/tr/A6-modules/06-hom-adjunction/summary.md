---
title: Özet
source: content/A6-modules/06-hom-adjunction/summary.md
source_hash: "70d6a213"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\operatorname{Hom}_R(M, N)$ bir değişmeli gruptur ve $R$ değişmeli olduğunda bir modüldür. $\operatorname{Hom}_R(R/I, N) \cong N[I]$ olur. Esas ideal bölgesi üzerinde, sıfırdan farklı $a$ ve $b$ için $\operatorname{Hom}(R/(a), R/(b)) \cong R/(\gcd(a, b))$ eşitliği geçerlidir (@prop:hadj-cyclic-hom). Bir direkt toplamdan çıkan ve bir çarpıma giren dönüşümler dönüşüm ailesidir. Sonlu toplamlar arasındaki dönüşümler ise matrislerdir (@prop:hadj-sums-products). Böylece sonlu değişmeli gruplar için $\operatorname{Hom}(A, B)$ grubunun mertebesi, en büyük ortak bölenlerin çarpımıdır (@alg:hadj-hom-groups).
- $\operatorname{Hom}_R(M, -)$ ve $\operatorname{Hom}_R(-, N)$ soldan tamdır ama tam değildir (@thm:hadj-left-exact). $P$ ancak ve ancak $\operatorname{Hom}_R(P, -)$ tam ise projektif modüldür (@thm:hadj-projective).
- Dual modül $M^* = \operatorname{Hom}_R(M, R)$ burulmayı unutur: $(\mathbb{Z}/n)^* = 0$ ve $\mathbb{Q}^* = 0$ olur. $M \to M^{**}$ dönüşümü doğaldır ve sonlu üreteçli projektif $M$ için bir izomorfizmadır (@prop:hadj-double-dual). Böyle bir $M$ için $M^* \otimes N \cong \operatorname{Hom}(M, N)$ olur (@thm:hadj-dual-tensor).
- Tensör-Hom eşlenikliği: bir $(S, R)$-çift modül $M$ için $\operatorname{Hom}_S(M \otimes_R N, P) \cong \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$ izomorfizması $f \mapsto (n \mapsto f(- \otimes n))$ ile verilir ve bu izomorfizma dönüşümlerle uyumludur (@thm:hadj-adjunction).
- $R \to S$ için, bir $S$-modüle giden her $R$-doğrusal $M \to N$ dönüşümü, tek bir $S$-doğrusal $S \otimes_R M \to N$ dönüşümüne genişler (@thm:hadj-scalars). Gruplar için bu, $[G : H] \dim V$ boyutlu indüklenmiş modül $k[G] \otimes_{k[H]} V$ için Frobenius karşılıklılığıdır (@def:hadj-induced-module, @prop:hadj-frobenius-reciprocity).
- $XA = BX$ koşulunu sağlayan $X$ matrisleri, değişmez çarpanlar üzerinden $\sum_{i, j} \deg \gcd(d_i, e_j)$ boyutlu bir uzay oluşturur (@thm:hadj-commuting-dimension). $A$ ile değişmeli olan matrislerin uzayının boyutu en az $n$'dir. Eşitlik ancak ve ancak $A$'nın tek bir değişmez çarpanı varsa sağlanır (@exr:hadj-frobenius1910). Minimal polinomlar aralarında asal olduğunda $XA - BX = C$ denkleminin her zaman tek bir çözümü vardır.
- Eşleniklik, başka hiçbir girdi olmadan, tensör çarpımının sağdan tam olduğunu ve direkt toplamları koruduğunu ispatlar (@prop:hadj-left-adjoint).
