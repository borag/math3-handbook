---
title: Özet
source: content/A2-advanced-linear-algebra/12-exterior-algebra/summary.md
source_hash: "0123b991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Çok doğrusal bir dönüşüm, diğer argümanlar sabit tutulduğunda her argümanında doğrusaldır (@def:wedge-multilinear). İki argümanı eşit olduğunda her zaman 0 ise alternedir (@def:wedge-alternating). Bu durumda iki argümanın yer değiştirmesiyle işaret değiştirir ve bağımlı vektörlerde 0'dır (@prop:wedge-alternating-rules).
- $\Lambda^k V$ dış kuvveti, her alterne $k$-doğrusal dönüşümü tek bir doğrusal dönüşüme çevirir (@def:wedge-exterior-power). $V^{\otimes k}$'nın bir bölüm uzayıdır (@prop:wedge-construction).
- $e_1, \dots, e_n$ bir taban ise, $S$ $k$ elemanlı alt kümeler üzerinde değişirken $e_S$'ler bir taban oluşturur; dolayısıyla $\dim \Lambda^k V = \binom{n}{k}$'dir ve $v_1 \wedge \dots \wedge v_k$'nın katsayıları $[v_1 \; \cdots \; v_k]$'nın $k \times k$ minörleridir (@thm:wedge-basis).
- Bir $T$ doğrusal dönüşümü $\Lambda^k T$'yi verir (@prop:wedge-induced). $\Lambda^n V$ doğrusu üzerinde $T$, $\det T$ ile çarparak etki eder (@thm:wedge-det-top) ve çarpım kuralı buradan çıkar (@cor:wedge-det-rules).
- $\Lambda^k A$'nın matrisi, $k \times k$ minörlerden oluşan $C_k(A)$ bileşik matrisidir (@prop:wedge-compound); bu da Cauchy-Binet formülünü verir (@cor:wedge-cauchy-binet).
- $\Lambda^k V \times \Lambda^l V \to \Lambda^{k+l} V$ kama çarpımı (@def:wedge-exterior-product) birleşmeli ve dereceli değişmelidir: $\beta \wedge \alpha = (-1)^{kl} \alpha \wedge \beta$ (@prop:wedge-product-rules). Bu çarpımla $\Lambda V$, boyutu $2^n$ olan bir cebirdir (@def:wedge-exterior-algebra).
- Vektörler ancak ve ancak kama çarpımları 0'dan farklı ise bağımsızdır (@thm:wedge-independence); bu, bir germeye ait olmayı test etmeye yarar (@cor:wedge-span).
- $k$ boyutlu bir alt uzay, bir çarpan farkıyla bir kama çarpımı verir (@prop:wedge-subspace); bu kama çarpımının katsayıları Plücker koordinatlarıdır (@def:wedge-decomposable).
- Bir 2-vektör ancak ve ancak koordinatları $p_{ab} p_{cd} - p_{ac} p_{bd} + p_{ad} p_{bc} = 0$ Plücker bağıntılarını sağlıyorsa ayrışabilirdir; $1 + 1 \ne 0$ ise bu, ancak ve ancak $\omega \wedge \omega = 0$ ise geçerlidir (@thm:wedge-decomposable).
- $V$ üzerindeki bir iç çarpım, $\det[\langle u_i, v_j \rangle]$ ile $\Lambda^k V$ üzerinde bir iç çarpım verir (@prop:wedge-inner) ve $|v_1 \wedge \dots \wedge v_k|^2 = \det G = \sum_S \det(A_S)^2$, $v_i$'ler üzerine kurulan kutunun hacminin karesidir (@thm:wedge-gram-volume).
- $\star : \Lambda^k V \to \Lambda^{n-k} V$ Hodge yıldızı $\alpha \wedge \star \beta = \langle \alpha, \beta \rangle \mathrm{vol}$ ile belirlenir (@def:wedge-hodge-star) ve $\star e_S = \varepsilon(S) e_{S'}$'dür. $\mathbb{R}^3$ içinde $\star (u \wedge v) = u \times v$'dir (@ex:wedge-cross).
- $S^k V$ simetrik kuvveti, simetrik $k$-doğrusal dönüşümleri doğrusal dönüşümlere çevirir (@def:wedge-symmetric-power). $k$. dereceden homojen polinomların uzayıdır ve boyutu $\binom{n+k-1}{k}$'dir (@thm:wedge-symmetric-basis).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $u \wedge v$ | iki vektörün kama çarpımı ya da bir $k$-vektör ile bir $l$-vektörün kama çarpımı | @sec:wedge-powers |
| $\Lambda^{k} V$ | bir vektör uzayının ya da bir doğrusal dönüşümün $k$. dış kuvveti, $\Lambda^k V$ ve $\Lambda^k T$ biçiminde | @sec:wedge-powers |
| $C_{k}(A)$ | bir matrisin $k$. bileşik matrisi, yani boyutu $k$ olan minörlerinin matrisi | @sec:wedge-determinant |
| $\mathbb{P}(W)$ | bir $W$ vektör uzayının projektif uzayı, yani $W$ içinde 0'dan geçen doğruların kümesi | @sec:wedge-plucker |
| $\mathrm{Gr}(k, V)$ | Grassmann manifoldu, yani bir vektör uzayının $k$ boyutlu alt uzaylarının kümesi | @sec:wedge-plucker |
| $\mathrm{vol}$ | yönelimli bir iç çarpım uzayının hacim elemanı, yani pozitif bir ortonormal tabanın kama çarpımı | @sec:wedge-volume |
| $\star \alpha$ | bir $k$-vektörün Hodge yıldızı | @sec:wedge-volume |
| $S^{k} V$ | bir vektör uzayının $k$. simetrik kuvveti | @sec:wedge-symmetric |
