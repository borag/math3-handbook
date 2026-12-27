---
title: Özet
source: content/F14-monoidal-categories/01-monoidal-categories/summary.md
source_hash: "8cfe9d7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir monoidal kategorinin bir $\otimes$ çarpımı, bir $I$ birimi ve beşgen ile üçgeni sağlayan $\alpha$, $\lambda$ ve $\rho$ izomorfizmaları vardır. Örnekler arasında temsiller (@def:mnct-rep) ve dereceli uzaylar (@def:mnct-graded) bulunur. Bir doğrusal monoidal kategoride $\otimes$ morfizmalar üzerinde çift doğrusaldır (@def:mnct-linear).
- $I \otimes -$ ve $- \otimes I$ funktörleri sadıktır (@lem:mnct-cancel). Bu yüzden $\lambda_{A \otimes B} \circ \alpha_{I, A, B} = \lambda_A \otimes 1_B$, bunun ayna görüntüsü ve $\lambda_I = \rho_I$ aksiyomlardan çıkar (@thm:mnct-kelly). İki birim, $\lambda$ ile uyumlu olan yalnız bir dönüşümle izomorftur (@prop:mnct-unit-unique).
- Birimleri olan ve yer değiştirme kuralını sağlayan iki çarpım eşittir, değişmelidir ve birleşmelidir (@thm:mnct-eckmann-hilton). Bu yüzden $\operatorname{End}(I)$ skalerleri birbiriyle değişmelidir (@cor:mnct-scalars). Bunlar morfizmalar üzerinde her iki yandan etki eder ve bu iki etki farklı olabilir (@prop:mnct-two-actions).
- Gevşek, oplax (@def:mnct-oplax) ve güçlü monoidal funktörler çarpımı bir yöndeki bir dönüşümle, öbür yöndeki bir dönüşümle ya da bir izomorfizmayla korur. Bileşkeler aynı türdendir (@prop:mnct-compose) ve $\operatorname{Hom}(I, -)$ gevşektir (@prop:mnct-points). Bir monoidal doğal dönüşüm bu dönüşümlerle uyumludur (@def:mnct-monoidal-transformation).
- $L \dashv R$ için $L$ üzerindeki oplax yapılar $R$ üzerindeki gevşek yapılara karşılık gelir (@thm:mnct-adjoint). Bir monoidal denkliğin eşlenik kuazi tersinin, uyan yalnız bir güçlü monoidal yapısı vardır (@thm:mnct-equivalence). Bir monoidal yapı bir denklik boyunca taşınabilir (@prop:mnct-transport).
- $G$-dereceli uzaylar üzerindeki $\omega(a, b, c)$ skalerleri ancak ve ancak $\omega$ bir 3-koçevrim ise bir birleştirici verir ve alışılmış birim dönüşümleri ancak ve ancak $\omega$ normalleştirilmiş ise uyar (@thm:mnct-vec-omega). Çarpım dönüşümleri tam olarak eş sınırları giderebilir (@prop:mnct-coboundary).
- $\mathbb{Z}/2$ için $\omega(1, 1, 1) = -1$ işareti bir koçevrimdir ve $-1 \neq 1$ ise bir eş sınır değildir (@prop:mnct-z2).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I$ | bir monoidal kategorinin birim nesnesi | @sec:mnct-examples |
| $A \otimes B$ | bir monoidal kategorinin iki nesnesinin ya da iki morfizmasının çarpımı | @sec:mnct-examples |
| $\alpha_{A, B, C}$ | birleştirici, $(A \otimes B) \otimes C$ nesnesinden $A \otimes (B \otimes C)$ nesnesine | @sec:mnct-examples |
| $\lambda_A$ | sol birim dönüşümü, $I \otimes A$ nesnesinden $A$ nesnesine | @sec:mnct-examples |
| $\rho_A$ | sağ birim dönüşümü, $A \otimes I$ nesnesinden $A$ nesnesine | @sec:mnct-examples |
| $\operatorname{Rep}_K(G)$ | $G$ grubunun $K$ üzerindeki sonlu boyutlu temsillerinin kategorisi | @sec:mnct-examples |
| $\mathsf{Vect}_K(G)$ | $K$ üzerindeki $G$-dereceli vektör uzaylarının kategorisi | @sec:mnct-examples |
| $K_a$ | $a$ derecesinde dereceli uzay olarak $K$ cismi | @sec:mnct-examples |
| $\operatorname{End}(I)$ | birim nesnenin endomorfizmaları, yani bir monoidal kategorinin skalerleri | @sec:mnct-scalars |
| $\varphi_{A, B}$ | bir gevşek monoidal funktörün $F(A) \otimes F(B) \to F(A \otimes B)$ dönüşümü | @sec:mnct-functors |
| $\psi_{A, B}$ | bir oplax monoidal funktörün $F(A \otimes B) \to F(A) \otimes F(B)$ dönüşümü | @sec:mnct-functors |
| $\omega(a, b, c)$ | bir $\omega$ 3-koçevriminin değeri, $K$ cisminin sıfırdan farklı bir elemanı | @sec:mnct-cocycle |
| $\partial \beta$ | bir $\beta$ dönüşümünün eş sınırı; $\beta$, $G^2$ kümesinden $K^\times$ kümesine gider | @sec:mnct-cocycle |
| $\mathsf{Vect}_K(G, \omega)$ | $\alpha^\omega$ birleştiricisiyle $G$-dereceli uzaylar | @sec:mnct-cocycle |
