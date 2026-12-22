---
title: "Özet"
source: content/D5-coding-theory/08-berlekamp-welch/summary.md
source_hash: "751ced38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Reed-Solomon kodunu sınırlı uzaklıkla çözme, uzaklığı en çok $t = \lfloor (n - k)/2 \rfloor$ olan tek bir kod kelimesini ya da bir başarısızlık döndürür.
- Berlekamp-Welch: $E$ monik ve derecesi $t$, $\deg N < t + k$ olmak üzere $N(\alpha_i) = y_i E(\alpha_i)$'yi çözün. En çok $t$ hatayla her çözüm için $N/E = f$'dir ve $E$ yanlış noktalarda sıfırdır.
- Sendromlar $S_j = \sum_l Y_l X_l^j$'dir. Hata yeri polinomu ve hata değeri polinomu $\Lambda S \equiv \Omega \pmod{x^{2t}}$ kongrüansını sağlar.
- $\Lambda$'ya üç yol götürür: en büyük tersinir Hankel matrisi, $x^{2t}$ ve $S$ üzerinde Öklid algoritması ve sendromlar için en kısa yazmaç.
- Forney formülü: $Y_l = -\Omega(X_l^{-1})/\Lambda'(X_l^{-1})$.
- $s_M$ teriminde bozulan, uzunluğu $L$ olan bir yazmaç, uzunluğun $M + 1 - L$ ya da daha çok olmasını zorunlu kılar. Doğrusal karmaşıklığı en çok $L$ olan bir diziyi ilk $2L$ terimi belirler.
- Bir Reed-Solomon kodu, $2e + s \le n - k$ ise $e$ hatayı ve $s$ silintiyi düzeltir. Aynı çözücüler BCH kodları için $\lfloor (\delta - 1)/2 \rfloor$ hataya kadar işler.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $t$, $w$ | tek türlü çözme yarıçapı ve hataların sayısı | @sec:bwd-opening |
| $E$, $N$ | Berlekamp-Welch algoritmasının bilinmeyen polinomları | @sec:bwd-welch |
| $X_l$, $Y_l$ | bir hatanın yeri ve değeri | @sec:bwd-syndromes |
| $S_j$, $S(x)$ | bir sendrom ve sendromların polinomu | @sec:bwd-syndromes |
| $\Lambda$, $\Omega$ | hata yeri polinomu ve hata değeri polinomu | @sec:bwd-syndromes |
| $H_\nu$ | $S_1, \dots, S_{2\nu-1}$ sendromlarının Hankel matrisi | @sec:bwd-pgz |
| $C(x)$, $L$ | bir yazmacın bağlantı polinomu ve uzunluğu | @sec:bwd-massey |
