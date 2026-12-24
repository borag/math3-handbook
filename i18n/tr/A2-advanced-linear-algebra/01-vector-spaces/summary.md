---
title: Özet
source: content/A2-advanced-linear-algebra/01-vector-spaces/summary.md
source_hash: "4900b0f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $n$ modülündeki kalanlar, ancak ve ancak $n$ asal olduğunda bir cisim oluşturur (@thm:fld-fp-field). $\mathbb{F}_p$ içindeki ters Bézout özdeşliğinden gelir ve genişletilmiş Öklid algoritmasıyla hesaplanır (@alg:fld-inverse-mod-p).
- Bir cismin karakteristiği, $m \cdot 1 = 0$ olan en küçük $m > 0$ sayısıdır. Böyle bir sayı yoksa karakteristik 0'dır. Karakteristik 0 ya da bir asal sayıdır. En küçük alt cisim olan asal cisim ise $\mathbb{Q}$'nun ya da $\mathbb{F}_p$'nin bir kopyasıdır.
- Vektör uzayları, yok etme ve rank her cisim üzerinde çalışır. Bir tam sayı matrisinin rankı, en büyük minörlerinin hepsini bölen bir asal modülünde düşebilir.
- Bir $(v_i)_{i \in I}$ ailesinin indis kümesi herhangi bir küme olabilir. Doğrusal bileşimleri sonlu destekli olur. Katsayılarının en az biri sıfırdan farklı olan hiçbir sonlu bileşim sıfır değilse aile bağımsızdır. Taban ise bağımsız ve geren bir ailedir. Tek terimliler $F[x]$ için bir taban oluşturur. $F^{\mathbb{N}}$ dizilerinin sayılabilir bir tabanı yoktur.
- Zorn lemması: her zincirin bir üst sınırı olan, boş olmayan kısmi sıralı bir kümenin bir maksimal elemanı vardır. Bu lemma her uzaya bir taban verir, her bağımsız kümeyi bir tabana genişletir ve her alt uzaya bir tümleyen verir (@thm:fld-basis-exists).
- Bir uzayın iki tabanının kardinalitesi aynıdır. Bu kardinalite boyuttur (@thm:fld-dimension-invariant). Boyut cisme bağlıdır: $\dim_{\mathbb{R}} \mathbb{C} = 2$ ve $\mathbb{R}$, $\mathbb{Q}$ üzerinde sayılamaz boyutludur.
- $\mathbb{F}_q^n$ içindeki $k$ boyutlu alt uzayların sayısı Gauss binom katsayısıdır (@eq:fld-gaussian-binomial).
- $V$'den $W$'ye giden doğrusal dönüşümler bir $\operatorname{Hom}(V, W)$ uzayı oluşturur. Bir doğrusal dönüşüm bir tabandaki değerleriyle belirlenir ve bu değerler istenildiği gibi seçilebilir (@thm:fld-free-on-basis). Sonlu boyutta $\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$ olur.
- $K$ üzerindeki bir uzay, $K$'nin her $F$ alt cismi üzerinde de bir uzaydır. Kule yasası: $\dim_F V = [K : F] \cdot \dim_K V$ (@thm:fld-tower). Bir sonlu cismin $p^n$ elemanı vardır ve buradaki $p$ cismin karakteristiğidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{F}_p$ | bir $p$ asalı modülüne göre tam sayıların oluşturduğu cisim | @sec:fld-fields |
| $\operatorname{char} F$ | bir cismin karakteristiği | @sec:fld-fields |
| $F[x]$ | katsayıları bir cisimde olan, $x$ değişkenli polinomlar | @sec:fld-spaces |
| $\dim_F V$ | bir uzayın verilen cisim üzerindeki boyutu | @sec:fld-dimension |
| $\operatorname{Hom}(V, W)$ | bir uzaydan başka bir uzaya giden doğrusal dönüşümlerin uzayı | @sec:fld-hom |
| $\operatorname{End}(V)$ | bir uzaydan kendisine giden doğrusal dönüşümlerin uzayı | @sec:fld-hom |
| $[K : F]$ | bir cisim genişlemesinin derecesi | @sec:fld-change-of-field |
