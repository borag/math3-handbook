---
title: Özet
source: content/N5-complex-analysis/11-entire/summary.md
source_hash: "579bd5f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\prod (1 + a_n)$ sonsuz çarpımı $\sum |a_n| < \infty$ olduğunda yakınsar; $\sum |a_n(z)|$ toplamı yerel düzgün sınırlı olan holomorf fonksiyonların çarpımı holomorftur ve sıfırları, çarpanlarının sıfırlarıdır (@thm:ent-product-convergence, @thm:ent-product-holomorphic).
- Sinüsün çarpımı $\sin \pi z = \pi z \prod_{n \ge 1} (1 - z^2/n^2)$ şeklindedir ve $\pi \cot \pi z$ fonksiyonunun kısmi kesirlerinden çıkar (@prop:ent-cotangent, @thm:ent-sine-product). Kısmi çarpımların hatası $1/N$ gibi azalır.
- $E_p$ temel çarpanları $|w| \le 1$ için $|1 - E_p(w)| \le |w|^{p+1}$ eşitsizliğini sağlar. Bunlarla, sonlu bir yığılma noktası olmayan her nokta dizisi bir tam fonksiyonun sıfır kümesidir ve her tam fonksiyon, $z^m e^{g}$ ile sıfırları üzerinden alınan bir çarpımın çarpımıdır (@prop:ent-elementary-bound, @thm:ent-weierstrass).
- Mittag-Leffler teoremi, verilen kutupları ve esas kısımları olan bir meromorf fonksiyon verir. $\mathbb{C}$ üzerindeki her meromorf fonksiyon iki tam fonksiyonun oranıdır (@thm:ent-mittag-leffler, @thm:ent-quotient).
- Jensen formülü, bir çember üzerinde $\log |f|$ fonksiyonunun ortalamasını $\log |f(0)|$ değerinden ve içerideki sıfırlardan verir. Sıfırların sayısını $f$'nin büyümesiyle sınırlar (@thm:ent-jensen).
- Bir tam fonksiyonun mertebesi $M(r)$'nin büyümesini ölçer. Sıfırların yakınsaklık üssü en çok mertebe kadardır (@def:ent-order, @prop:ent-zero-count).
- Hadamard teoremine göre sonlu $\rho$ mertebeli bir fonksiyon, $z^m e^{g}$ ile bir kanonik çarpımın çarpımıdır; burada $g$, derecesi en çok $\rho$ olan bir polinomdur. Mertebesi tam sayı olmayan bir fonksiyonun sonsuz sayıda sıfırı vardır (@thm:ent-hadamard, @cor:ent-noninteger-order).
- Sonlu Blaschke çarpımları, diski kendi içine gönderen, kapalı diske sürekli olarak genişletilebilen ve çember üzerinde $|B| = 1$ olan holomorf dönüşümlerdir. Diskteki bir dizi, $\sum (1 - |a_n|) < \infty$ olduğunda sınırlı bir holomorf fonksiyonun sıfır kümesidir (@cor:ent-finite-blaschke, @thm:ent-blaschke-condition).
