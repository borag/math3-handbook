---
title: Özet
source: content/D14-computational-complexity/06-circuits/summary.md
source_hash: "df974b01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $A \subseteq \{0, 1\}^*$ için şunlar denktir: polinom büyüklükte devreler $A$'ya karar verir; bir makine $A$'ya polinom zamanda, yalnızca $|x|$'e bağlı, polinom uzunlukta bir tavsiye kelimesiyle karar verir (@thm:ckts-advice). Bu kümelerin sınıfı $\mathrm{P/poly}$'dir.
- $T(n) \geq n + 1$ ise $\mathrm{DTIME}(T)$ içindeki her kümenin $O(T \log T)$ kapılı devreleri vardır (@thm:ckts-from-machines). $\mathrm{CVP}$ P-tamdır (@thm:ckts-cvp).
- $\mathrm{E}$, bir $\varepsilon > 0$ ve bütün büyük $n$'ler için $2^{\varepsilon n}$'den fazla kapı gerektiren bir küme içeriyorsa $\mathrm{BPP} = \mathrm{P}$ olur (@thm:ckts-impagliazzo-wigderson, ispatsız).
- $n \geq 6$ için $n$ değişkenli bütün fonksiyonların yarısından fazlasına $2^n / (2n)$'den fazla kapı gerekir (@thm:ckts-shannon). $n \geq 1$ için her birinin en çok $13 \cdot 2^n / n$ kapılı bir devresi vardır (@prop:ckts-upper).
- $\mathrm{BPP} \subseteq \mathrm{P/poly}$ (@thm:ckts-adleman). $\mathrm{NP} \subseteq \mathrm{P/poly}$ ise $\mathrm{PH} = \Sigma_2^p$ olur (@thm:ckts-karp-lipton). $\mathrm{EXP} \subseteq \mathrm{P/poly}$ ise $\mathrm{EXP} = \Sigma_2^p$ olur (@thm:ckts-meyer).
- Her $k \geq 1$ için $\Sigma_2^p$ içindeki en az bir kümenin, hiçbir $c$ için, en çok $c \, n^k + c$ kapılı devreleri yoktur (@thm:ckts-kannan).
- $\mathrm{NC}^1 \subseteq \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{AC}^1 \subseteq \mathrm{NC}^2$ (@thm:ckts-nl-nc). Bir P-tam küme $\mathrm{NC}$ içindeyse $\mathrm{P} = \mathrm{NC}$ olur (@prop:ckts-p-complete).
- $\oplus$ ve $\leftrightarrow$ kapısı olmayan, derinliği $D$ olan bir devrenin, genişliği $5$ ve uzunluğu en çok $4^D$ olan bir dallanma programı vardır (@thm:ckts-barrington). Çözülebilir bir gruptaki permütasyonlar böyle bir ispat vermez (@prop:ckts-solvable).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C(x)$ | $C$ devresinin çıktısının $x$ kelimesi için değeri | @sec:ckts-classes |
| $u \oplus v$ | iki bitinden tam olarak biri $1$ ise $1$ veren kapı | @sec:ckts-opening |
| $u \leftrightarrow v$ | iki biti eşitse $1$ veren kapı | @sec:ckts-opening |
| $\mathrm{P/poly}$ | polinom büyüklükte devrelerin karar verdiği kümeler | @sec:ckts-classes |
| $\mathrm{CVP}$ | $C(x) = 1$ olan bir $C$ devresi ile bir $x$ kelimesinden oluşan ikililer | @sec:ckts-machines |
| $G_n$ | $n$ uzunluğunda kelimeler veren bir üretecin fonksiyonu | @sec:ckts-machines |
| $N(n, S)$ | $n$ girdi için $S$ kapılık listelerin sayısı | @sec:ckts-counting |
| $S_n$ | $n$ değişkenli bir fonksiyonun en büyük büyüklüğü | @sec:ckts-counting |
| $L_k$ | $k$ üssü için Kannan'ın kümesi | @sec:ckts-kannan |
| $\mathrm{NC}^i$ | derinliği $O((\log n)^i)$ olan, logaritmik alanda düzgün devreleri olan kümeler | @sec:ckts-depth |
| $\mathrm{NC}$ | $i \geq 1$ için $\mathrm{NC}^i$ sınıflarının birleşimi | @sec:ckts-depth |
| $\mathrm{AC}^i$ | derinliği $O((\log n)^i)$ olan, herhangi sayıda düğümü olan $\wedge$ ve $\vee$ kapılı, logaritmik alanda düzgün devreleri olan kümeler | @sec:ckts-depth |
| $M_j$ | aralarında en çok $2^j$ adımlı bir yol olan konfigürasyon ikililerinin tablosu | @sec:ckts-depth |
| $(v_t, g_t, h_t)$ | bir dallanma programının bir komutu: $v_t = 1$ ise $g_t$'yi, $v_t = 0$ ise $h_t$'yi uygulayın | @sec:ckts-barrington |
| $A_5$ | beş noktanın $60$ çift permütasyonunun grubu | @sec:ckts-barrington |
