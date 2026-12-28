---
title: Özet
source: content/D14-computational-complexity/05-randomized-classes/summary.md
source_hash: "89f290f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $AB \neq C$ ise düzgün dağılımla seçilen bir $r \in \{0, 1\}^n$ en az $\frac12$ olasılıkla $A(Br) \neq Cr$ verir (@prop:bppr-freivalds).
- $\mathrm{ZPP} = \mathrm{RP} \cap \mathrm{coRP}$. Bunlar aynı zamanda hatasız bir makinenin polinom beklenen zamanda karar verdiği kümelerdir (@prop:bppr-zpp). $\mathrm{NP}$ ve $\mathrm{BPP}$, $\mathrm{PP}$ tarafından kapsanır ve $\mathrm{PP} \subseteq \mathrm{PSPACE}$ olur (@prop:bppr-pp).
- $c, d \geq 1$ olsun. Uzunluğu $n \geq 2$ olan girdilerde hata en çok $\frac12 - n^{-c}$ ise $n^{2c + d}$ bağımsız çalıştırmanın çoğunluğu $2^{-n^d}$'den küçük olasılıkla yanlıştır (@thm:bppr-amplification).
- $\mathrm{PIT} \in \mathrm{coRP}$: rastgele bir nokta ve rastgele bir modül, sıfırdan farklı bir polinomu ortaya çıkarır (@thm:bppr-pit).
- $\mathrm{BPP} \subseteq \Sigma_2^p \cap \Pi_2^p$ (@thm:bppr-sigma-two). Demek ki $\mathrm{P} = \mathrm{NP}$ ise $\mathrm{BPP} = \mathrm{P}$ olur (@cor:bppr-p-np).
- $n$ köşeli $d$-düzenli bir çizgede $t$ adımlık bir yürüyüşün herhangi bir köşede olma olasılığı $\frac1n$'den en çok $(\lambda(G)/d)^t$ farklıdır (@lem:bppr-converge). Çizge bağlantılıysa ve bir ilmeği varsa $\lambda(G)/d \leq 1 - \frac{1}{dn^2}$ olur (@lem:bppr-walk-gap).
- $\mathrm{UPATH} \in \mathrm{RL}$ (@thm:bppr-walk) ve ispatlamadığımız Reingold teoremi gereğince $\mathrm{UPATH} \in \mathrm{L}$ olur (@thm:bppr-reingold).
- $G$, $n$ köşeli $d$-düzenli bir çizge ve $\lambda = \lambda(G)$ olsun. O zaman $e(S, T)$, $\frac{d |S| |T|}{n}$'den en çok $\lambda \sqrt{|S| \, |T|}$ farklıdır (@lem:bppr-mixing). $0 < |S| \leq \frac n2$ ise $S$'den en az $\frac{d - \lambda}{2} |S|$ ayrıt çıkar (@cor:bppr-edge-expansion).
- $G_n$ Gabber-Galil çizgesi $n^2$ köşeli ve $8$-düzenlidir ve her $n \geq 1$ için $\lambda(G_n) \leq 5 \sqrt 2$ olur (@thm:bppr-gabber-galil). Demek ki her $N \geq 1$ için $N$ köşeli ve $\lambda \leq 24 + 5 \sqrt 2$ olan, $N$'ye göre polinom zamanda hesaplanabilen $32$-düzenli bir çizge vardır (@cor:bppr-expander-every-size).
- $\mathrm{BPP}$ ya da $\mathrm{PP}$ içinde olan ve, bir $c \geq 1$ tam sayısı için, en çok $c \log n + c$ para atan bir makinesi olan bir küme $\mathrm{P}$ içindedir (@prop:bppr-log-coins).
- Her $\varepsilon > 0$ için $\mathrm{PIT}$'in $\mathrm{NTIME}(2^{n^\varepsilon})$ içinde bir testinin olması, devreler için bilinmeyen bir alt sınır verirdi (@thm:bppr-kabanets-impagliazzo).
- $G$, $n \geq 2$ köşeli ve en az bir ilmeği olan bağlantılı $d$-düzenli bir çizge olsun ve $0 < \varepsilon < \frac12$ olsun. O zaman $t_{\mathrm{mix}}(\varepsilon) \leq \bigl\lceil d n^2 \ln \frac{\sqrt n}{2 \varepsilon} \bigr\rceil$ olur (@prop:bppr-mixing-time).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Pr[M(x) \text{ kabul eder}]$ | rastgele seçim kelimelerinden, $M$'nin $x$'i kabul ettiği kelimelerin oranı | @sec:bppr-classes |
| $\mathrm{RP}$, $\mathrm{coRP}$ | para atan bir makinenin polinom zamanda her elemanı en az $\frac12$ olasılıkla kabul ettiği ve başka hiçbir şeyi kabul etmediği kümeler ve $\mathrm{RP}$ içindeki kümelerin tümleyenleri | @sec:bppr-classes |
| $\mathrm{BPP}$, $\mathrm{ZPP}$ | en çok $\frac13$'lük hatalar; hata yok ama “?” cevabı var | @sec:bppr-classes |
| $\mathrm{PP}$ | para atan bir makinenin polinom zamanda $\frac12$'den büyük olasılıkla kabul ettiği kelimelerin kümeleri | @sec:bppr-classes |
| $\mathrm{prBPP}$ | $\mathrm{BPP}$ için olduğu gibi bir makinesi olan vaat problemleri | @sec:bppr-amplify |
| $\mathrm{PIT}$ | sıfır polinomunu hesaplayan aritmetik devreler | @sec:bppr-identity |
| $S \oplus u$ | $r \in S$ için $r \oplus u$ kelimeleri | @sec:bppr-sigma-two |
| $\lambda(G)$ | $G$'nin birinci dışındaki özdeğerlerinin mutlak değerlerinin en büyüğü | @sec:bppr-walks |
| $\mathrm{RL}$, $\mathrm{UPATH}$ | logaritmik alanlı $\mathrm{RP}$ ve yönsüz bir çizgede yol problemi | @sec:bppr-walks |
| $e(S, T)$ | $S$'den $T$'ye giden ayrıtların sayısı | @sec:bppr-expanders |
| $G_n$ | $n$ modülüne göre ikililer üzerindeki Gabber-Galil çizgesi | @sec:bppr-gabber-galil |
