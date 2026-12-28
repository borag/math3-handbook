---
title: Özet
source: content/D14-computational-complexity/08-quantum/summary.md
source_hash: "1841abc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $m$ kübitin bir durumu, uzunluğu $m$ olan her kelime için gerçek bir genliği olan, uzunluğu $1$ olan bir vektördür. Bir ölçüm bir kelimeyi, genliğinin karesi olan olasılıkla verir. Aynı kelimeye giden yollar işaretleriyle toplanır ve birbirini götürebilir.
- Bir ortogonal dönüşüm iki durumu birden, yalnızca bunlar ortogonalse ya da işaret farkıyla eşitse kopyalar (@prop:bqpc-no-cloning).
- $s$ kapılı ve $l$ çıktılı bir Boole devresi, çıktıları $l$ kübite ekleyen ve çalışma kübitlerini temizleyen, en çok $8s + l$ Toffoli kapılı bir devre olur (@lem:bqpc-reversible).
- $\mathrm{BPP} \subseteq \mathrm{BQP}$ (@thm:bqpc-bpp). Hata, her $q$ polinomu için en çok $2^{-q(n)}$ yapılabilir (@prop:bqpc-amplify).
- Ortogonal kapıların hataları normda toplanır. İki durum en çok $\varepsilon$ kadar farklıysa, bir sonuç kümesinin olasılıkları en çok $2 \varepsilon$ kadar farklıdır (@lem:bqpc-errors).
- $h$ Hadamard kapısıyla $1$ sonucunun olasılığı $2^{-h} (E - O)$'dur; burada $E$ ve $O$ yol çiftlerini sayar (@lem:bqpc-paths). Demek ki $\mathrm{BQP} \subseteq \mathrm{PP} \subseteq \mathrm{PSPACE}$ olur (@thm:bqpc-pp).
- Simon algoritması, $\{0, 1\}^n$ üzerindeki bir fonksiyonun gizli kelimesini $n + 2$ soruyla ve $\frac34$'ten büyük olasılıkla bulur. Gizli kelimenin $0^n$ olup olmadığına en az $\frac23$ olasılıkla karar veren rastgele bir algoritma, $q (q-1) \geq \frac23 (2^n - 1)$ olmak üzere $q$ soru gerektirir (@thm:bqpc-simon). $\mathrm{BQP}^A \not\subseteq \mathrm{BPP}^A$ olan bir $A$ kâhini vardır (@cor:bqpc-simon-oracle).
- $N$ yerden birinin işaretlenmiş olup olmadığına en çok $\frac13$ hatayla karar veren bir devre en az $\frac{1}{12} \sqrt N$ soru gerektirir (@thm:bqpc-bbbv). $\mathrm{NP}^A \not\subseteq \mathrm{BQP}^A$ olan bir $A$ kâhini vardır (@cor:bqpc-np-oracle).
- $f$'ye bir ve $g$'ye bir soru soran bir devre, $0$ sonucunu $\frac12 (1 + \Phi(f, g))$ olasılıkla verir (@prop:bqpc-forrelation).
- İspatsız ifade edilenler: Hadamard ve Toffoli kapıları, başka kübitlerle birlikte, her ortogonal kapıya yaklaşır (@thm:bqpc-shi), $\mathrm{FACTOR} \in \mathrm{BQP}$ olur (@thm:bqpc-shor) ve $\mathrm{BQP}^A \not\subseteq \mathrm{PH}^A$ olan bir $A$ kâhini vardır (@thm:bqpc-raz-tal).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lvert \psi \rangle$ | bazı kübitlerin bir durumu | @sec:bqpc-qubits |
| $\lvert x \rangle$ | $x$ kelimesinin taban durumu | @sec:bqpc-qubits |
| $H$ | Hadamard kapısı | @sec:bqpc-circuits |
| $X$ | bir harfi tersine çeviren Pauli kapısı | @sec:bqpc-circuits |
| $Z$ | $1$ harfi için işareti değiştiren Pauli kapısı | @sec:bqpc-circuits |
| $x \oplus y$ | iki kelimenin, her yerde $2$ modülüne göre toplamı | @sec:bqpc-circuits |
| $\mathrm{BQP}$ | kuantum devrelerinin polinom zamanda küçük hatayla karar verdiği kümeler | @sec:bqpc-class |
| $E$ | varışları aynı ve işaretleri eşit olan yol çiftlerinin sayısı | @sec:bqpc-simulation |
| $O$ | varışları aynı ve işaretleri farklı olan yol çiftlerinin sayısı | @sec:bqpc-simulation |
| $x \cdot y$ | kelimeler için, $2$ modülüne göre $x_1 y_1 + \dots + x_n y_n$ | @sec:bqpc-simon |
| $V_s$ | $s \cdot y = 0$ olan $y$ kelimelerinin uzayı | @sec:bqpc-simon |
| $\mathrm{BQP}^A$ | $A$'ya soruları olan devreler için $\mathrm{BQP}$ sınıfı | @sec:bqpc-simon |
| $\Phi(f, g)$ | $f$ ile $g$'nin forrelation değeri | @sec:bqpc-beyond |
