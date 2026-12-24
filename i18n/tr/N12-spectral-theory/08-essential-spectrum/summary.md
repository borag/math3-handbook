---
title: "Özet"
source: content/N12-spectral-theory/08-essential-spectrum/summary.md
source_hash: "eb93797d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Ayrık spektrum, sonlu katlı yalıtılmış özdeğerlerin kümesidir; esas spektrum geri kalandır (@def:essp-discrete, @def:essp-essential). $\lambda \in \sigma_{ess}$, ancak ve ancak her $E((\lambda - \varepsilon, \lambda + \varepsilon))$ sonsuz ranklı ise geçerlidir (@prop:essp-characterization).
- Weyl ölçütü: $\lambda \in \sigma_{ess}$, ancak ve ancak bir Weyl dizisi, ya da tekil bir Weyl dizisi, varsa geçerlidir (@thm:essp-weyl-criterion). Gittikçe büyük ölçeklerde kesilen dalgalar $\sigma_{ess}(H_0) = [0, \infty)$ verir (@ex:essp-cutoff-waves).
- Weyl teoremi: rezolventlerin kompakt bir farkı ya da göreli kompakt bir pertürbasyon $\sigma_{ess}$'i değiştirmez (@thm:essp-weyl). Kompakt rezolvent, $\sigma_{ess} = \emptyset$ demektir (@cor:essp-compact-resolvent).
- $n \le 3$ boyutunda $V \in L^2 + L^\infty_\varepsilon$ için $\sigma_{ess}(-\Delta + V) = [0, \infty)$'dur ve negatif spektrum, yalnızca $0$'da yığılabilen özdeğerlerin bir kümesidir (@thm:essp-schrodinger). $\infty$'a giden bir potansiyel kompakt rezolvent verir (@thm:essp-confining).
- $\lambda \notin \sigma_{ess}(A)$, ancak ve ancak $A - \lambda$, $D_A$'dan bir Fredholm operatörüyse geçerlidir (@prop:essp-fredholm); bu, Weyl teoreminin ikinci bir ispatını verir.
- Periyodik bir Jacobi matrisi, Floquet-Bloch ayrışımından sonra $H(\theta)$ ile çarpmadır ve spektrumu en çok $p$ bandın birleşimidir, yani $|\Delta(E)| \le 2$ kümesidir (@thm:essp-floquet-bloch, @eq:essp-discriminant). Kronig-Penney modelinin bant koşulu @eq:essp-kronig-penney eşitliğidir.
- $0$'ın aşağısındaki kutu özdeğerleri oturur, yukarısındakiler $L^{-2}$ gibi $[0, \infty)$'un içine düşer; bunları Sturm ikiye bölmesi, bantları ise diskriminant bulur (@alg:essp-box-eigenvalues, @alg:essp-bands).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\sigma_d(A)$ | $A$'nın ayrık spektrumu | @sec:essp-parts |
| $\sigma_{ess}(A)$ | $A$'nın esas spektrumu | @sec:essp-parts |
| $L^2 + L^\infty_\varepsilon$ | bir $L^2$ fonksiyonu ile, verilen herhangi bir $\varepsilon$ ile sınırlı bir fonksiyonun toplamı olan $V$'ler | @sec:essp-schrodinger |
| $H(\theta)$ | periyodik bir Jacobi operatörünün $\theta$ yarı momentumundaki $p \times p$ matrisi | @sec:essp-periodic |
| $\Delta(E)$ | periyodik bir Jacobi operatörünün diskriminantı, bir periyot üzerindeki monodrominin izi | @sec:essp-periodic |
