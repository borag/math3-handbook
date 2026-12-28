---
title: Özet
source: content/P5-information-theory/04-equipartition/summary.md
source_hash: "6696ca36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bağımsız harfler için $1$ olasılıkla $\frac1n \log \frac1{p(X^n)} \to H(p)$ olur ve Chebyshev eşitsizliği her $n$ için hatayı sınırlar (@thm:aepr-iid).
- Tipik küme olasılığın neredeyse tamamına ve yaklaşık $2^{nH}$ kelimeye sahiptir (@thm:aepr-typical-set). Bu küme, en olası kelimelerin kümesi değildir (@pit:aepr-most-likely).
- $(0, 1)$ içindeki her sabit $\delta$ hatası için $n$ harfli bloklar $nH + o(n)$ bit gerektirir (@thm:aepr-source-coding). Sonraki terim $\sqrt{nV} \, Q^{-1}(\delta)$'dır (@thm:aepr-second-order).
- Bir tip sınıfının, $n$'nin bir kuvveti olan bir çarpan farkıyla, $2^{nH(P)}$ kelimesi vardır ve olasılığı $2^{-nD(P \,\Vert\, q)}$'dur (@lem:aepr-type-class). Böyle bir çarpan farkıyla $2^{nR}$ kelimelik tek bir liste, $H < R$ olan bütün kaynaklara hizmet eder (@thm:aepr-universal).
- Durağan bir kaynağın bir entropi oranı vardır; bu, $\frac1n H(X^n)$'nin ve $H(X_n \mid X^{n-1})$'in limitidir (@thm:aepr-rate-exists).
- Bir Markov zinciri için oran, bir satırın ortalama entropisidir (@thm:aepr-markov-rate) ve eşbölüşüm özelliği her başlangıçtan geçerlidir (@thm:aepr-markov-aep). Bir zincirin fonksiyonunun iki taraftan sınırları vardır (@prop:aepr-hidden).
- Ergodiklik olmadan limit rastgele olabilir (@ex:aepr-mixture). Ergodik kaynaklar için limit entropi oranıdır (@thm:aepr-smb, yalnızca ifade).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V(p)$, $V$ | $p$ dağılımının varentropisi | @sec:aepr-theorem |
| $T_\varepsilon^n$ | $n$ uzunluğundaki kelimelerin tipik kümesi | @sec:aepr-typical |
| $N_n(\delta)$ | toplam olasılığı en az $1 - \delta$ olan kelimelerin en küçük sayısı | @sec:aepr-typical |
| $Q(t)$, $Q^{-1}(\delta)$ | standart normal bir değişkenin $t$'yi aşması olasılığı ve bunun tersi | @sec:aepr-speed |
| $T(P)$ | $P$'nin tip sınıfı, tipi $P$ olan $n$ uzunluğundaki kelimeler | @sec:aepr-types |
| $\overline H$ | durağan bir kaynağın entropi oranı | @sec:aepr-rate |
