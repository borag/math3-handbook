---
title: "Özet"
source: content/N15-several-complex-variables/07-weierstrass-preparation/summary.md
source_hash: "2bac7d57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $0$'daki filizler, yakınsak kuvvet serilerinin $\mathcal{O}_n$ yerel halkasını oluşturur (@def:wprp-germ, @prop:wprp-ring). Ortak bir doğrusal koordinat değişimi sonlu sayıda filizi $z_n$'ye göre düzenli yapar (@lem:wprp-regular).
- İyi bir $P' \times D$ polidiski üzerinde, $k$. mertebeden düzenli bir filizin her $z'$ üzerinde tam olarak $k$ sıfırı vardır ve iyi polidiskler $0$'ın komşuluklarının bir tabanını oluşturur (@lem:wprp-good).
- Düzenli bir filiz, iyi her polidisk üzerinde, tersinir bir çarpan ile tam olarak bir Weierstrass polinomunun çarpımıdır (@thm:wprp-preparation). Sıfırların kuvvet toplamları integrallerdir.
- Her $g$, derecesi $k$'den küçük bir kalanla $qf + r$'dir ve $\sup|q| + \sup|r| \le C \sup|g|$ üst sınırı iyi polidiskler üzerinde ve öteki her noktanın yakınında, bütün $D$ diski üzerinde geçerlidir (@thm:wprp-division). Filizlerin formal bir bölümü yakınsar (@prop:wprp-formal).
- $\mathcal{O}_n$ bir Noether halkasıdır ve faktöriyeldir (@thm:wprp-noetherian); ayrıca düzenlidir ve boyutu $n$'dir (@cor:wprp-dimension). Ortak çarpanı olmayan filizlerin yakın noktalarda da ortak çarpanı yoktur (@prop:wprp-coprime).
- Bir filiz modülünün bir $F$ elemanı, sabit bir polidisk üzerinde, katsayıları en çok $C \sup|F|$ olan, üreteçlerin bir bileşimidir (@thm:wprp-bounds). Demek ki filiz modülleri kapalıdır (@thm:wprp-closure) ve bir ailenin sonlu sayıda üyesi hepsini üretir (@cor:wprp-families).
- Diskriminantın $0$ olmadığı yerde sıfırlar yerel olarak holomorftur (@prop:wprp-discriminant). $n = 2$ için indirgenemez bir polinomun sıfırları ortak bir $h(z^{1/d})$ serisinin değerleridir (@thm:wprp-puiseux) ve Newton çokgeni ilk terimleri verir (@prop:wprp-newton).
- $z' = 0$ üzerindeki farklı noktalarda bulunan sıfırlar çarpanlar verir (@lem:wprp-hensel). Uygun bir doğrusal koordinat değişiminden sonra $\mathcal{O}_n/I$, $d = \dim \mathcal{O}_n/I$ ile, $\mathcal{O}_d$'nin sonlu bir genişlemesidir (@thm:wprp-noether).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{O}_n$ | $n$ değişkenli holomorf fonksiyonların $0$'daki filizlerinin halkası | @sec:wprp-germs |
| $\mathcal{O}_{n, a}$ | bir $a \in \mathbb{C}^n$ noktasındaki filizlerin halkası | @sec:wprp-germs |
| $\mathfrak{m}_n$ | $\mathcal{O}_n$'nin maksimal ideali, $0$'daki değeri $0$ olan filizler | @sec:wprp-germs |
| $\operatorname{ord} f$ | bir $f$ filizinin mertebesi, bir teriminin en küçük derecesi | @sec:wprp-germs |
| $W$ | $z_n$'ye göre bir Weierstrass polinomu | @sec:wprp-preparation |
| $\hat{\mathcal{O}}_n$ | $z_1, \dots, z_n$'ye göre formal kuvvet serilerinin halkası | @sec:wprp-division |
| $\Delta$ | bir Weierstrass polinomunun diskriminantı, $z'$'nin bir fonksiyonu | @sec:wprp-puiseux |
