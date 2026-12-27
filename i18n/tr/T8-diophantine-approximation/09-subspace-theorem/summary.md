---
title: Özet
source: content/T8-diophantine-approximation/09-subspace-theorem/summary.md
source_hash: "7f3f6432"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Cebirsel katsayılı bağımsız formlar için, $\lvert L_1(x)\cdots L_n(x)\rvert < \lvert x\rvert^{-\delta}$ koşulunu sağlayan sıfırdan farklı tam sayı noktaları sonlu sayıda öz alt uzayda bulunur (@thm:dsub-subspace). Bunu $n = 2$ ve $n = 3$ için ispatlarız.
- Bu teorem, Dirichlet teoremindeki üslerin cebirsel noktalar için en iyi üsler olduğunu verir (@cor:dsub-simultaneous, @cor:dsub-linear-form).
- $\Pi_c(Q)$'nun minimumlarının çarpımının iki yandan da sınırları vardır (@eq:dsub-product) ve teorem, parametrik biçiminden çıkar (@prop:dsub-reduction).
- Yardımcı polinom, ilk $n - 1$ minimumun düzlemleri üzerinde sıfır olur (@lem:dsub-vanishing); bu düzlemler ya sabittir ya da büyük yüksekliktedir (@prop:dsub-dichotomy) ve hiperdüzlemler için Roth lemması mertebeyi sınırlar (@thm:dsub-roth-lemma).
- Böylece ilk $n - 1$ minimumun düzlemi sonlu sayıda değer alır (@thm:dsub-penultimate). Davenport lemması ve duallik $n = 3$ durumunu verir (@thm:dsub-three).
- Üç değişkenli norm formu denklemlerinin, derece en az $5$ olduğunda, eşlenik formların herhangi üçü bağımsızsa sonlu sayıda çözümü vardır (@cor:dsub-norm-form). Başlangıca yakın yerde tekrarlanan basamak blokları olan sayılar aşkındır (@prop:dsub-repetitions).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Pi_c(Q)$ | parametrik cisim $\lvert L_i(x)\rvert \leq Q^{c_i}$ | @sec:dsub-parametric |
| $\lambda_i(Q)$ | $\Pi_c(Q)$'nun $\mathbb{Z}^n$ için ardışık minimumları | @sec:dsub-parametric |
| $H(S)$ | bir rasyonel alt uzay $S$'nin yüksekliği, yani $S \cap \mathbb{Z}^n$ kafesinin eş hacmi | @sec:dsub-heights |
| $\mathcal{O}_S$ | bütün $v \notin S$ yerleri için $\lvert x\rvert_v \leq 1$ olan $x \in K$ elemanlarının halkası | @sec:dsub-general |
