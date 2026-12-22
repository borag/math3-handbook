---
title: "Özet"
source: content/A7-commutative-algebra/06-nullstellensatz/summary.md
source_hash: "eb38886a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $k$ üzerinde afin cebir olan bir cisim, $k$'nin sonlu bir genişlemesidir (@thm:nlst-zariski). Demek ki afin cebirlerin maksimal idealleri maksimal ideallere geri çekilir (@prop:nlst-residue-fields).
- Cebirsel kapalı bir cisim üzerinde $k[x_1, \dots, x_n]$'nin maksimal idealleri $\mathfrak{m}_a$ idealleridir ve sıfırı olmayan bir sistemin bir $1 = \sum g_i f_i$ sertifikası vardır (@thm:nlst-weak). Herhangi bir cisim üzerinde sıfırlar $\overline{k}^n$ içindedir, sertifikanın katsayıları ise $k$ içindedir (@cor:nlst-any-field).
- Rabinowitsch hilesi gereğince ancak ve ancak $1 \in (J, 1 - tf)$ ise $f \in \operatorname{rad}(J)$ olur (@lem:nlst-rabinowitsch). Demek ki cebirsel kapalı bir cisim üzerinde $I(V(J)) = \operatorname{rad}(J)$ olur (@thm:nlst-strong).
- Radikal idealler afin varyetelere, asal idealler indirgenemez varyetelere, maksimal idealler noktalara karşılık gelir (@prop:nlst-varieties).
- Her $A \neq 0$ afin cebiri bir $k[y_1, \dots, y_d]$ polinom halkası üzerinde sonludur (@prop:nlst-finite-field-normalization). Sonsuz $k$ için $y_j$'ler üreteçlerin doğrusal bileşimleri olabilir (@thm:nlst-noether-normalization).
- Bir afin bölgenin boyutu, kesirler cisminin aşkınlık derecesidir ve asalların bütün maksimal zincirlerinin uzunluğu budur (@thm:nlst-dimension). Özel olarak $\dim k[x_1, \dots, x_n] = n$'dir (@cor:nlst-polynomial-dimension).
- Bir afin bölgede $\operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A$ olur (@prop:nlst-catenary).
- Bir Jacobson halkasında her asal, maksimal ideallerin bir kesişimidir. Bir Jacobson halkası üzerinde sonlu sayıda üreteci olan bir cebir bir Jacobson halkasıdır (@prop:nlst-jacobson) ve $\mathbb{Z}[x_1, \dots, x_n]$'nin kalan sınıfı cisimleri sonludur (@prop:nlst-z-residue).
- $n \geq 2$ için, $n$ değişkenli, derecesi en çok $d$ olan ve $\overline{k}^n$ içinde ortak sıfırı bulunmayan polinomların, $\deg(g_i f_i) \leq \max(3, d)^n$ olan bir sertifikası vardır (@eq:nlst-kollar). $d^n$ büyüklüğünde dereceler gerekebilir (@ex:nlst-degree, @exr:nlst-degree-three).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V(J)$ | $J$'deki polinomların $k^n$ içindeki ortak sıfırları | @sec:nlst-opening |
| $k[a_1, \dots, a_n]$ | $k$ üzerinde $a_1, \dots, a_n$ tarafından üretilen afin cebir | @sec:nlst-zariski |
| $\mathfrak{m}_a$ | $a$ noktasının $(x_1 - a_1, \dots, x_n - a_n)$ maksimal ideali | @sec:nlst-weak |
| $\overline{k}$ | $k$'nin bir cebirsel kapanışı | @sec:nlst-weak |
| $I(X)$ | $X$ üzerinde sıfır olan polinomların ideali | @sec:nlst-strong |
| $k[X]$ | bir $X$ afin varyetesinin koordinat halkası | @sec:nlst-strong |
