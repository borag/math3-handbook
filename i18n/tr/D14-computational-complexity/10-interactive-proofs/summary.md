---
title: Özet
source: content/D14-computational-complexity/10-interactive-proofs/summary.md
source_hash: "9b6512c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathrm{IP}$, polinom zamanda ve gizli paralı bir doğrulayıcısı olan kümelerden oluşur: elemanlar için bir ispatlayıcı en az $\frac23$ olasılıkla, eleman olmayanlar için her ispatlayıcı en çok $\frac13$ olasılıkla kabul edilir. Paralar olmadan sınıf $\mathrm{NP}$'dir (@prop:ipsp-deterministic). Hata, her $q$ polinomu için en çok $2^{-q(n)}$ yapılabilir (@prop:ipsp-repeat).
- En iyi ispatlayıcı, sorular üzerinden toplamlarla ve cevaplar üzerinden en büyük değerlerle bulunur. Demek ki $\mathrm{IP} \subseteq \mathrm{PSPACE}$ olur (@prop:ipsp-in-pspace).
- $\mathrm{GNI}$'nin en çok iki turlu ve tamlığı $1$ olan bir protokolü vardır (@thm:ipsp-gni) ve $\mathrm{GNI}$, $\mathrm{AM}$ içindedir (@cor:ipsp-gni-am).
- $\mathrm{MA} \subseteq \mathrm{AM} \subseteq \Pi_2^p$ olur (@thm:ipsp-am-pi-two). Açık paralı, sabit sayıda mesaj yalnızca $\mathrm{AM}$ içindeki kümeleri verir (@thm:ipsp-babai-moran).
- $S$'nin elemanı olmanın sertifikaları varsa bir AM protokolü $|S| \geq K$ ile $|S| \leq \frac K2$'yi ayırt eder (@thm:ipsp-set-lower-bound). $\mathrm{GI}$ $\mathrm{NP}$-tam ise $\mathrm{PH} = \Sigma_2^p$ olur (@thm:ipsp-gi-not-complete).
- $n$ değişkeninin her birine göre derecesi en çok $d$ olan bir polinomun $\{0, 1\}^n$ üzerinden toplamının; $n$ turlu, tamlığı $1$ ve $\mathbb{F}_p$ içinde hatası en çok $\frac{nd}{p}$ olan bir protokolü vardır (@thm:ipsp-sum-check). Demek ki sağlayan atamaların sayısının bir etkileşimli ispatı vardır (@thm:ipsp-sharp-sat) ve $\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{\#P}} \subseteq \mathrm{IP}$ olur (@cor:ipsp-ph).
- Açık paralarla ve $1$ tamlığıyla $\mathrm{IP} = \mathrm{PSPACE}$ olur (@thm:ipsp-shamir). $A$'nın her $\tilde{A}$ genişletmesi için $\mathrm{PSPACE}^A \subseteq \mathrm{IP}^{\tilde{A}}$ olur (@prop:ipsp-algebrizes).
- $\mathrm{PSPACE} \subseteq \mathrm{P/poly}$ ise $\mathrm{PSPACE} = \mathrm{MA}$ olur (@thm:ipsp-pspace-ma). $\mathrm{coNP}^A \not\subseteq \mathrm{IP}^A$ olan bir $A$ kâhini vardır (@thm:ipsp-fortnow-sipser).
- İspatsız ifade edilenler: $\mathrm{MIP} = \mathrm{NEXP}$ (@thm:ipsp-mip); ayrıca logaritmik alanda bir makinenin yazdığı, polinom büyüklükte ve küçük derinlikte devreleri olan kümelerin, ispatlayıcısı polinom zamanda çalışan etkileşimli ispatları vardır (@thm:ipsp-delegation).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{IP}$ | etkileşimli ispatları olan kümeler | @sec:ipsp-protocols |
| $N(h)$ | $h$ geçmişinden sonra en iyi ispatlayıcının kazandığı rastgele seçim kelimelerinin sayısı | @sec:ipsp-protocols |
| $\mathrm{GI}$ | izomorf çizge ikilileri | @sec:ipsp-non-isomorphism |
| $\mathrm{GNI}$ | izomorf olmayan çizge ikilileri | @sec:ipsp-non-isomorphism |
| $\mathrm{MA}$ | Merlin'in yazdığı ve Arthur'un paralarla test ettiği bir protokolü olan kümeler | @sec:ipsp-public-coins |
| $\mathrm{AM}$ | Arthur'un para gönderdiği ve Merlin'in cevap verdiği bir protokolü olan kümeler | @sec:ipsp-public-coins |
| $\hat\varphi$ | $\varphi$ formülünün polinomu | @sec:ipsp-sum-check |
| $\forall_i, \exists_i$ | niceleyicilerin polinomlar üzerindeki operatörleri | @sec:ipsp-shamir |
| $\Lambda_i$ | $x_i$'ye göre doğrusallaştırma | @sec:ipsp-shamir |
| $\tilde{A}$ | $A$ kümesinin bir genişletmesi | @sec:ipsp-shamir |
| $\mathrm{MIP}$ | birkaç ispatlayıcılı etkileşimli ispatları olan kümeler | @sec:ipsp-many-provers |
