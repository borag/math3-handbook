---
title: Özet
source: content/D14-computational-complexity/07-counting-complexity/summary.md
source_hash: "9ec17b6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir matrisin permanentı, çizgesinin döngü örtülerinin ağırlıklarının toplamıdır (@prop:shrp-covers). $0$ ve $1$ elemanları için, iki parçalı bir çizgenin mükemmel eşlemelerinin sayısıdır.
- $\mathrm{\#3SAT}$ ve $\mathrm{\#SAT}$ #P-tamdır; $\mathrm{\#3SAT}$ fonksiyonuna sayıyı koruyan indirgemeler vardır (@thm:shrp-sharp-sat).
- $m \geq 1$ tümcesi ve sağlayan $s$ ataması olan bir $\varphi$ 3-CNF'si için, $\operatorname{perm} M_\varphi = 4^{3m} s$ olan bir $M_\varphi$ matrisi polinom zamanda hesaplanabilir (@thm:shrp-valiant). $0$ ve $1$ elemanları için permanent #P-tamdır (@thm:shrp-zero-one).
- $p > n + 1$ bir asal olsun ve $\beta$, $\mathbb{F}_p$ üzerindeki $n \times n$ matrislerin $\delta$ oranındaki bir kısmı dışında hepsinde permanent olsun. O zaman $\beta$'nın $n + 1$ değeri, her $A$ için $\operatorname{perm} A$ değerini en az $1 - (n + 1) \delta$ olasılıkla verir (@thm:shrp-lipton).
- Olasılıksal bir makine, $n$ değişkenli sağlanabilir her 3-CNF'yi, en az $\frac{1}{8n}$ olasılıkla, sağlayan tam olarak bir ataması olan bir 3-CNF'ye dönüştürür. Öbür her 3-CNF'yi sağlanabilir olmayan bir 3-CNF'ye dönüştürür (@thm:shrp-valiant-vazirani).
- $\mathrm{PH} \subseteq \mathrm{BPP}^{\mathrm{\oplus P}}$ (@thm:shrp-ph-parity) ve bir soruyla $\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{\#P}}$ olur (@thm:shrp-toda). $\mathrm{P}^{\mathrm{\#P}} \subseteq \mathrm{PH}$ ise bir $k$ için $\mathrm{PH} = \Sigma_k^p$ olur (@cor:shrp-above).
- $\mathrm{NP}$ içindeki bir kâhinle olasılıksal bir makine, her $f \in \mathrm{\#P}$ fonksiyonunu $1 \pm \frac{1}{p(n)}$ çarpanları farkıyla, en az $1 - 2^{-n}$ olasılıkla bulur (@thm:shrp-stockmeyer).
- $\mathrm{\#SAT}$ fonksiyonunun tam polinom zamanlı rastgele bir yaklaşım şeması varsa $\mathrm{NP} = \mathrm{RP}$ olur (@prop:shrp-no-scheme). Bir disjonktif normal biçimin sayımının böyle bir şeması vardır (@thm:shrp-karp-luby), $0$ ve $1$ elemanları için permanentın da vardır (@thm:shrp-permanent-scheme, yalnızca ifade).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{perm} M$ | $M$ matrisinin permanentı | @sec:shrp-opening |
| $\mathrm{\#P}$ | polinom uzunluktaki sertifikaları sayan fonksiyonlar | @sec:shrp-class |
| $\mathrm{\#SAT}$, $\mathrm{\#3SAT}$ | bir CNF'yi, bir 3-CNF'yi sağlayan atamaların sayısı | @sec:shrp-class |
| $\mathrm{P}^{\mathrm{\#P}}$ | bir makinenin, $\mathrm{\#P}$ içindeki bir fonksiyon için bir kâhinle polinom zamanda karar verdiği kümeler | @sec:shrp-class |
| $M_\varphi$ | $\varphi$ formülü için Valiant'ın matrisi | @sec:shrp-valiant |
| $X(O; I)$ | $O$ içindeki satırları ve $I$ içindeki sütunları çıkarılmış $X$ matrisi | @sec:shrp-valiant |
| $\mathrm{\oplus P}$ | tam olarak kendi elemanlarında tek sayı olan bir $f \in \mathrm{\#P}$ bulunan kümeler | @sec:shrp-parity |
| $\mathrm{BPP}^{\mathrm{\oplus P}}$ | rastgele seçimler yapan bir makinenin, $\mathrm{\oplus P}$ içindeki bir kâhinle ve en çok $\frac13$ hatayla polinom zamanda karar verdiği kümeler | @sec:shrp-parity |
| $g^{(i)}$ | $i$ kez uygulanan $g(t) = 4t^3 + 3t^4$ polinomu | @sec:shrp-toda |
