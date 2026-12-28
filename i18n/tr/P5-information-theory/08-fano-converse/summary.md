---
title: Özet
source: content/P5-information-theory/08-fano-converse/summary.md
source_hash: "926e09e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $k$ harf arasında hatası $e$ olan bir tahmin, en çok $h(e) + e \log (k - 1)$ bit belirsizlik bırakır (@thm:cnvs-fano). Eşit olasılıklı $M$ değer için hata en az $1 - \frac{I + 1}{\log M}$'dir (@cor:cnvs-uniform-guess).
- $k$ harf üzerinde uzaklığı $t$ olan iki dağılımın entropilerinin farkı en çok $h(t) + t \log (k - 1)$'dir (@thm:cnvs-continuity). İspat bir en iyi bağlaşım kullanır (@lem:cnvs-best-coupling).
- Sabit bir kodlayıcı ve eşit olasılıklı mesajlar için en iyi çözücü, çıktıya en büyük olasılığı veren bir mesajı alır (@prop:cnvs-ml).
- *Zayıf karşıt.* Oranı $R$ ve uzunluğu $n$ olan her kodun ortalama hatası en az $1 - \frac CR - \frac1{nR}$'dir (@thm:cnvs-weak-converse). Bitlerin $b$ hatası için $R (1 - h(b)) \le C$'dir (@prop:cnvs-bit-error).
- Geri beslemeyle aynı sınır geçerlidir (@thm:cnvs-feedback). Geri besleme kodları basitleştirir ve belleği olan kanallar için kapasiteyi artırabilir.
- *Güçlü karşıt.* Kapasitenin üstünde en iyi başarı olasılığı $n$ büyürken 0'a yakınsar (@thm:cnvs-strong-converse). İspat, çıktı kelimelerinin ayrık kümelerini sayar.
- Her zaman yakın olan bir kestirici, birbirinden ayrı $M$ dağılımdan birini belirlerdi. Demek ki en kötü ortalama hatası en az $s \, (1 - \frac{I + 1}{\log M})$'dir (@thm:cnvs-minimax). Her biri $n$ kez atılan $d \ge 23$ para için hata $\frac d{\sqrt n}$ mertebesindedir (@ex:cnvs-coins).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varphi_k(e)$ | Fano sınırı $h(e) + e \log (k - 1)$ | @sec:cnvs-inequality |
| $D_m$ | çözücünün $m$'ye dönüştürdüğü çıktı kelimelerinin kümesi | @sec:cnvs-codes |
| $\lambda_m$ | $m$ mesajının hatası | @sec:cnvs-codes |
| $i(x; y)$ | $W(y \mid x) / q^*(y)$'nin logaritması | @sec:cnvs-strong-converse |
| $V$ | $x$ girdileri üzerinden $i(x; Y)$'nin en büyük varyansı | @sec:cnvs-strong-converse |
